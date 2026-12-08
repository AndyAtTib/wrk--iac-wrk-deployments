# cirrus-swarm assets

VM init files for a c-cirrus-docker-vm deployment that runs the Cirrus services as a one-node Docker
swarm. The mechanism (cloud-init, run-ansible.sh, the two playbooks, the manifest, the locked-down
storage account) is that of the root module: see "VM init files" in its README and
`samples/assets/cloud-init-README.md`. This file covers only what is specific to this deployment.

## Files

| File | What it is | Reaches the VM as |
|---|---|---|
| `cloud-init.tmpl.txt` | first-boot bootstrap (Terraform template) | custom_data |
| `manifest.tmpl.yml` | list of init files and their destinations (Terraform template) | rendered, uploaded |
| `ansible/site.yml` | first playbook: installs the init files | init file `ansible_site` |
| `ansible/stage2/site.yml` | second playbook: swarm, secrets, stacks | init file |
| `docker/lb.yaml`, `docker/backend.yaml` | the two stack files | init files |
| `docker/envs/values.tmpl.yaml` | plain stack values | init file |
| `docker/envs/secrets.tmpl.yaml` | secret stack values, one swarm secret per key | init file |
| `docker/envs/redis.tmpl.conf` | Redis config (a swarm secret) | init file |
| `docker/envs/redis_users.tmpl.yaml`, `redis_users.acl.j2` | Redis users and the template of their ACL file | init files |
| `docker/envs/registries.tmpl.yaml` | image registry logins | init file |
| `docker/envs/traefik.yaml` | Traefik TLS options (a swarm config) | init file |
| `docker/acme/acme-*.sops.json` | ACME account files, one per CA | init files |

A `*.tmpl.*` file is the readable template of the encrypted `*.sops.*` file beside it, with `{{NAME}}`
where a real value goes. The layout file and the manifest name the decrypted file: the same name
without `.sops`.

## Release checklist

Work through it top to bottom, once per environment. A `{{NAME}}` is a placeholder of a template file.

### 1. Decide

- [ ] **Hostnames** (values group "hostnames"). None is a record this deployment creates: each is a
      name elsewhere that points at one (step 2). The design behind the frontends, hostnames and DNS
      records: `docker/README-network-traffic-routing.md`.

  | Value | Used for | Served on |
  |---|---|---|
  | `HOSTNAME_CIRRUS_EXTERNAL` | the API, for outside clients: through the WAF where there is one | public frontend 1 |
  | `HOSTNAME_CIRRUS_EXTERNAL_CERT_CN` | the certificate for the external hostname: the value of `HOSTNAME_CIRRUS_EXTERNAL` (its own certificate) or of `HOSTNAME_CERT_DEFAULT` (Traefik's default certificate) | |
  | `HOSTNAME_CIRRUS_INTERNAL` | the API, for the worker and the inside clients; the API's own certificate | internal load balancer; public frontend 3 until the inside clients use the internal load balancer (the cutover, step 7) |
  | `HOSTNAME_CIRRUS_LB_SWARM` | the Traefik dashboard | public frontend 2 |
  | `HOSTNAME_CERT_DEFAULT` | the name on Traefik's default certificate (no SNI, or an SNI without a certificate) | |
  | `HOSTNAME_CIRRUS_REDIS` | the temporary Redis admin route (TLS) | public frontend 2 |

- [ ] **Certificate authority**: `ACME_CA_SERVER` with its `ACME_STORAGE_FILE` (the pairs are in
      `values.tmpl.yaml`), and `ACME_EMAIL`. Use a staging CA for the first deploy.
- [ ] **Image versions**: the five `IMAGE_*` names. Check that each exists:
      `docker manifest inspect <image>` (after `docker login` for a private one).
- [ ] **Ports**: `REDIS_INTERNAL_PORT` (Redis itself) and `REDIS_TRAEFIK_PORT` (Traefik's port for the Redis
      admin route). The port an admin's client uses is a third one, set in the layout file (step 2, "Inbound").

### 2. External preparation

- [ ] **DNS records of this deployment**: in the layout file, `public_dns_config.record_names` (one
      alias record per public frontend: three) and `private_dns_config.record_name` (the internal load
      balancer; its zone is the private zone of the switch domain, below). After the apply the
      outputs `public_dns` and `private_dns` list them.
- [ ] **DNS names that point at those records**, set by whoever owns their zones:
  - `HOSTNAME_CIRRUS_LB_SWARM` and `HOSTNAME_CIRRUS_REDIS`: a CNAME to the record of frontend 2.
  - `HOSTNAME_CIRRUS_INTERNAL`: a CNAME to its switch record, a name in the switch domain (a subdomain
    of its zone) that exists twice:
    - in public DNS, a CNAME to the record of frontend 1. Frontend 1 does not serve the internal
      hostname: the name is the origin address of the WAF.
    - in the private zone of the switch domain, a CNAME to the record of frontend 3 and, from the
      cutover, to that of the internal load balancer. The vnet of the inside clients is linked to
      this zone, so they alone are sent there.
  - `HOSTNAME_CIRRUS_EXTERNAL`: where a WAF fronts it, it points at the WAF; elsewhere a CNAME to
    `HOSTNAME_CIRRUS_INTERNAL`.

  The switch records are created and changed in step 7.
- [ ] **WAF**, where one fronts `HOSTNAME_CIRRUS_EXTERNAL`: its origin address is the name
      `HOSTNAME_CIRRUS_INTERNAL`, which leads it to public frontend 1. Have its owner confirm that it
  - forwards the visitor's `Host` header unchanged. Any other name, the internal hostname included,
    gets a 404 on frontend 1.
  - accepts an origin certificate with another name: it is served Traefik's default certificate, or
    that of the name it sends as SNI.
- [ ] **Certificates (DNS-01)**: Traefik asks for a certificate for `HOSTNAME_CIRRUS_INTERNAL`,
      `HOSTNAME_CIRRUS_LB_SWARM`, `HOSTNAME_CERT_DEFAULT`, `HOSTNAME_CIRRUS_EXTERNAL_CERT_CN`, and `HOSTNAME_CIRRUS_REDIS` while its
      route is enabled. For each, `_acme-challenge.<name>` is a CNAME into the ACME zone
      (`AZURE_ZONE_NAME`), a zone of its own for these deployments (not tested here).
- [ ] **ACME zone access**: the VM's identity is in a group that holds DNS Zone Contributor on the
      ACME zone (`vm_identity_group_ids` in the layout file).
- [ ] **Outbound allowlists**: the VM's only outbound address is the output `nat_gateway_public_ip`.
      Have it allowed where needed: the database, the Dart API, Service Bus, Graylog, InfluxDB.
- [ ] **Inbound**: load balancer rules and NSG rules in the layout file. Each frontend maps its
      clients' ports to ports of its own at Traefik, so that an NSG rule can name one frontend:

  | Frontend | Clients' port -> Traefik's port | Serves | NSG: allowed sources |
  |---|---|---|---|
  | internal load balancer | 80 -> 80, 443 -> 443 | `HOSTNAME_CIRRUS_INTERNAL` | the peered subnet of the inside clients |
  | public frontend 1 | 80 -> 81, 443 -> 941 | `HOSTNAME_CIRRUS_EXTERNAL` | the WAF, scanners |
  | public frontend 2 | 80 -> 82, 443 -> 942 | `HOSTNAME_CIRRUS_LB_SWARM` | admins |
  | public frontend 2 | a port of choice -> `REDIS_TRAEFIK_PORT` | `HOSTNAME_CIRRUS_REDIS` | admins, only during an admin session |
  | public frontend 2 | a port of choice -> 22 (`ssh_nat_config`) | SSH | admins, only on demand |
  | public frontend 3 | 80 -> 83, 443 -> 943 | `HOSTNAME_CIRRUS_INTERNAL` | the inside clients' public address, until the cutover (step 7) |

  An NSG rule names Traefik's port: the NSG sees a packet after the load balancer has mapped the
  port. The rules are the same in every environment, also where no WAF is in front.
  A frontend answers only for its hostname: any other gets a 404, with the default certificate or
  that of the name sent as SNI.
- [ ] **GitLab deploy token**, to pull the private images:
  1. GitLab, the group that holds the cirrus projects > Settings > Repository > Deploy tokens.
  2. New token: named after the environment, an expiry date, scope `read_registry` only.
  3. Note the username and the token: GitLab shows the token once.
  4. Check it with the `docker login` line of `docker/envs/registries.tmpl.yaml`.

### 3. Generate the secrets made here

Run these on a trusted machine and put the output straight into the encrypted files.

- [ ] **Redis users**: four names (`{{REDIS_USERNAME__ADMIN}}`, `__API`, `__QUEUE`, `__WORKER`), and
      for each a password and its SHA-256. Hex passwords need no URL encoding:

  ```bash
  for u in ADMIN API QUEUE WORKER; do
    p=$(openssl rand -hex 32)
    h=$(printf '%s' "$p" | sha256sum | cut -d' ' -f1)
    printf 'REDIS_PASSWORD__%s: %s\nREDIS_PASSWORD_SHA256__%s: %s\n' "$u" "$p" "$u" "$h"
  done
  ```

  The password goes into the `HUEY_REDIS_URL*` values of `secrets.sops.yaml`, the hash into
  `redis_users.sops.yaml`. The admin password is not in any file: keep it in the password store.
- [ ] **Django key** (`SECRET_KEY`): 64 characters, none of them `$`, `"` or `\`:

  ```bash
  openssl rand -base64 48
  ```

- [ ] **Traefik dashboard user** (`TRAEFIK_DASHBOARD_USERS`, one `user:hash` line):

  ```bash
  printf '%s:%s\n' '<user>' "$(openssl passwd -apr1)"
  ```

### 4. Create the files

Copy each template to its `*.sops.*` name, replace every `{{NAME}}`, and encrypt it.

- [ ] **`docker/envs/values.sops.yaml`** from `values.tmpl.yaml`:

  | Group | Keys | Source |
  |---|---|---|
  | ACME zone | `AZURE_SUBSCRIPTION_ID`, `AZURE_RESOURCE_GROUP`, `AZURE_ZONE_NAME` | the ACME zone of step 2 (not the zone of `public_dns_config`, which the output `acme_dns_env` names) |
  | Certificates | `ACME_EMAIL`, `ACME_CA_SERVER`, `ACME_STORAGE_FILE` | step 1 |
  | Images | `IMAGE_TRAEFIK`, `IMAGE_CIRRUS_API__A`, `IMAGE_CIRRUS_API__Q`, `IMAGE_CIRRUS_WORKER`, `IMAGE_REDIS` | step 1 |
  | Hostnames | `HOSTNAME_CIRRUS_EXTERNAL`, `HOSTNAME_CIRRUS_EXTERNAL_CERT_CN`, `HOSTNAME_CIRRUS_INTERNAL`, `HOSTNAME_CIRRUS_LB_SWARM`, `HOSTNAME_CERT_DEFAULT`, `HOSTNAME_CIRRUS_REDIS` | step 1 |
  | Ports | `REDIS_INTERNAL_PORT`, `REDIS_TRAEFIK_PORT` | step 1 |
  | Shared by API and worker | `PYTHONUNBUFFERED`, `RAVEN_ENV`, `DART_API_URL` | the environment's Sentry name and Dart API |
  | API | `DJANGO_SETTINGS_MODULE`, `BUILD_LABEL`, `DART_FRONT_URL`, `SITE_URL`, `CORS_ORIGIN_ALLOW_ALL` | the image (settings module), the release, the environment's URLs |
  | Monitoring | `GRAYLOG_URL`, `INFLUXDB_DATABASE`, `INFLUXDB_DISABLED`, `INFLUXDB_HOST`, `INFLUXDB_PORT`, `INFLUXDB_USER`, `VIGIL_NODE_ID_QUEUE_STUCK`, `VIGIL_NODE_ID_ZOMBIES`, `VIGIL_PROBE_ID`, `VIGIL_URL` | the Graylog, InfluxDB and Vigil set-up of the environment |
  | Logging | `GELF_ADDRESS`, `GELF_ENV`, `GRAYLOG_HOST`, `GRAYLOG_PORT` | the Graylog GELF input |
  | Worker | `PROCESSING_QUEUE`, `SHARED_DIR`, `WORK_DIR` (optional), `STATUS_UPDATE_MODE`, `SBS_QUEUE_OUTGOING` | the worker's role; the Service Bus queue |

- [ ] **`docker/envs/secrets.sops.yaml`** from `secrets.tmpl.yaml`:

  | Group | Keys | Source |
  |---|---|---|
  | Made here | `SECRET_KEY`, `TRAEFIK_DASHBOARD_USERS` | step 3 |
  | Redis URLs | `HUEY_REDIS_URL__API`, `__QUEUE`, `__WORKER`, `HUEY_REDIS_URL_SPECIAL__API`, `__QUEUE` | step 3 (user names, passwords) and `REDIS_INTERNAL_PORT` |
  | Sentry | `RAVEN_DSN` (API), `RAVEN_DSN__WORKER` (worker) | the Sentry project of each |
  | Shared by API and worker | `DART_API_KEY` | the Dart API |
  | API | `DATABASE_URL`, `SLACK_HOOK_URL`, `GRAYLOG_AUTH`, `INFLUXDB_PASSWORD`, `VIGIL_TOKEN` | the database; Slack; Graylog; InfluxDB; Vigil |
  | Worker | `CIRRUS_API_TOKEN`, `SBS_CONN_EXTERNAL` | an API key of the Cirrus API (a row in its database); the Service Bus namespace |

- [ ] **`docker/envs/redis_users.sops.yaml`** from `redis_users.tmpl.yaml`: the four user names and
      the four `REDIS_PASSWORD_SHA256__*` hashes of step 3. The user names are the ones in the URLs.
- [ ] **`docker/envs/redis.sops.conf`** from `redis.tmpl.conf`: `REDIS_INTERNAL_PORT`.
- [ ] **`docker/envs/registries.sops.yaml`** from `registries.tmpl.yaml`: the deploy token of step 2.
- [ ] **`cloud-init.sops.txt`** and **`manifest.sops.yml`**: copies of their templates, no values.
- [ ] **`docker/acme/acme-*.sops.json`**: present. Each must hold its account under the resolver
      name `dnsresolver`, or Traefik registers a new account.

### 5. Layout file

- [ ] The VM image is an Ubuntu release that has the packages of `cloud-init.tmpl.txt`.
- [ ] `vm_identity_group_ids`, `public_dns_config`, `private_dns_config` as in step 2.
- [ ] These entries:

```yaml
cloud_init_file: <layout>/assets/cloud-init.txt
vm_init_manifest_file: <layout>/assets/manifest.yml
vm_init_files:
  - key: ansible_site
    path: <layout>/assets/ansible/site.yml
  - key: ansible_stage2
    path: <layout>/assets/ansible/stage2/site.yml
  - key: stack_lb
    path: <layout>/assets/docker/lb.yaml
  - key: stack_backend
    path: <layout>/assets/docker/backend.yaml
  - key: stack_values
    path: <layout>/assets/docker/envs/values.yaml
  - key: stack_secrets
    path: <layout>/assets/docker/envs/secrets.yaml
  - key: redis_users
    path: <layout>/assets/docker/envs/redis_users.yaml
  - key: registries
    path: <layout>/assets/docker/envs/registries.yaml
  - key: redis_users_acl_j2
    path: <layout>/assets/docker/envs/redis_users.acl.j2
  - key: redis_conf
    path: <layout>/assets/docker/envs/redis.conf
  - key: traefik_conf
    path: <layout>/assets/docker/envs/traefik.yaml
  - key: acme_le_staging
    path: <layout>/assets/docker/acme/acme-le-staging.json
  - key: acme_le
    path: <layout>/assets/docker/acme/acme-le.json
  - key: acme_gts_staging
    path: <layout>/assets/docker/acme/acme-gts-staging.json
  - key: acme_gts
    path: <layout>/assets/docker/acme/acme-gts.json
```

The keys are the ones the manifest uses; a key missing on either side fails the plan.

### 6. Deploy and check

- [ ] Apply. On the VM, `/var/log/cloud-init-output.log` ends with the second playbook's recap and
      no failed task.
- [ ] `sudo docker service ls`: every service has its replicas.
- [ ] Each hostname of step 1 that points here already (the dashboard; the others from step 7) resolves
      as planned and serves a certificate of the staging CA.
- [ ] Switch `ACME_CA_SERVER` and `ACME_STORAGE_FILE` to the production CA, apply, and run
      `sudo /opt/cirrus/bin/run-ansible.sh` on the VM.
- [ ] A thumbnail task goes through: the API accepts it, the worker reports back.

### 7. Migrate

The hostnames move here from the old Docker host by changes to the switch records of step 2 alone.
Steps 1 to 6 are done, with the production CA.

Migration step 1, prepare (nothing changes for a client):

- [ ] create the public and the private switch record, both pointing at the old Docker host
- [ ] make `HOSTNAME_CIRRUS_INTERNAL` a CNAME to the public switch record
- [ ] link the drtmvc vnet to the private zone of the switch domain, once the private switch record
      is there; check that drtmvc still reaches the old host
- [ ] add the outbound pip for cdvm to the drtmvc inbound allowlist

Migration step 2, move to this VM:

- [ ] point the public switch record at the record of frontend 1: the WAF, and where there is none
      the external hostname, now lead here
- [ ] point the private switch record at the record of frontend 3: drtmvc now reaches cdvm, from its
      public address
- [ ] test public comms in each direction

Migration step 3, the cutover to private networking:

- [ ] peer the cdvm and drtmvc vnets
- [ ] point the private switch record at the record of the internal load balancer, check
      drtmvc->cdvm private flow

Clean up:

- [ ] remove the drtmvc pip from the cdvm nsgs, and frontend 3 from the layout file
      (`public_lb_rules`, `public_dns_config.record_names`)
- [ ] take frontend 3 out of the stack files: in `docker/lb.yaml` the entry points
      `http-internal-public` and `https-internal-public`, their `certResolver` line and their two
      ports; in `docker/backend.yaml` `https-internal-public` from the entry points of the
      `backend-app` router. Then as in "Changing a value".

The public records stay as they are: the WAF finds its origin by them.

## cloud-init

The root module's sample, with one change: the packages. `docker-compose-v2` is left out, and added
are `docker-buildx` (builds the Ansible image) and `python3-docker`, `python3-jsondiff`,
`python3-yaml` (the Docker modules of the second playbook run with the VM's Python).

## Manifest

Paths on the VM, all root-only:

- `/opt/cirrus-ansible/stage2/`: what Ansible reads (the second playbook, `vars/`, `templates/`).
  The Ansible container sees this folder as `/ansible/stage2/`.
- `/opt/cirrus/stacks/`: the stack files, and `envs/` with the Redis and Traefik config content.
- `/opt/cirrus/acme-seed/`: the ACME account files as shipped.

The second playbook finds every file through its manifest key, so a path is changed in the manifest
only. The secret files stay on the VM's disk in plain text, as in the storage account.

## Second playbook

In order:

1. Loads and checks `values.yaml`, `secrets.yaml`, `redis_users.yaml`, `registries.yaml`.
2. Makes the VM a swarm manager and creates the three networks the stacks share.
3. Logs Docker in to the registries and pulls every `IMAGE_*` of the values file.
4. Creates `/opt/cirrus/acme` (Traefik's `/data`) and copies in each account file that is not there
   yet. A file that exists is never replaced: it holds the certificates issued since.
5. Creates or updates the swarm secrets and the Traefik config: one secret per key of
   `secrets.yaml`, `secfile_redis` from `redis.conf`, and `secfile_redis_users`, which is
   `redis_users.acl` rendered from `redis_users.yaml` (not written to disk).
6. Deploys `lb`, then `backend`, with the values file and the current secret names as environment.
7. Waits up to 10 minutes for every service to have its replicas running, and fails if they do not.

### Changing a value

Edit the file, apply (the changed blob is uploaded), then on the VM:

```sh
sudo /opt/cirrus/bin/run-ansible.sh
```

- A plain value: the deploy updates the services that use it.
- A secret, the Redis config, the Redis users or the Traefik config: a swarm secret or config cannot
  be changed, so the playbook creates the next version (`SECRET_KEY_v2`) and the deploy moves the
  services to it. The last three versions are kept. The stack files take the current names from
  `SWARM_SECRET__<name>` and `SWARM_CONFIG__<name>`, which the playbook sets.
- A key taken out of `secrets.yaml` stays on the swarm: `sudo docker secret rm <name>_v<n>`.
- An ACME account file: not copied again once it exists. Remove it from `/opt/cirrus/acme` first.

### If it fails

- Output of the first boot: `/var/log/cloud-init-output.log`. Errors of run-ansible.sh:
  `journalctl -t run-ansible`.
- A service that does not start: `sudo docker service ps --no-trunc <service>` and
  `sudo docker service logs <service>`.
- Secret values and registry tokens are hidden in the output (`no_log`); the task that follows a
  failure names the key and the error.
