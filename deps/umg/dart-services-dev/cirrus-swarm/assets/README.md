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
  | Replicas | `REPLICA_COUNT__TRAEFIK`, `REPLICA_COUNT__API`, `REPLICA_COUNT__QUEUE`, `REPLICA_COUNT__WORKER`, `REPLICA_COUNT__REDIS` | `"1"` each; the worker more for load; traefik, queue and Redis 0 or 1 (`values.tmpl.yaml` says why) |
  | Shared by API and worker | `PYTHONUNBUFFERED`, `RAVEN_ENV`, `DART_API_URL` | the environment's Sentry name and Dart API |
  | API | `DJANGO_SETTINGS_MODULE`, `BUILD_LABEL`, `DART_FRONT_URL`, `SITE_URL`, `CORS_ORIGIN_ALLOW_ALL` | the image (settings module), the release, the environment's URLs |
  | Monitoring | `GRAYLOG_URL`, `INFLUXDB_DATABASE`, `INFLUXDB_DISABLED`, `INFLUXDB_HOST`, `INFLUXDB_PORT`, `INFLUXDB_USER`, `VIGIL_NODE_ID_QUEUE_STUCK`, `VIGIL_NODE_ID_ZOMBIES`, `VIGIL_PROBE_ID`, `VIGIL_URL` | the Graylog, InfluxDB and Vigil set-up of the environment |
  | Logging | `GELF_ADDRESS`, `GELF_ENV`, `GRAYLOG_HOST`, `GRAYLOG_PORT` | the Graylog GELF input |
  | Traefik | `TRAEFIK_LOG_LEVEL` | `ERROR`; `DEBUG` for a while to follow the ACME steps |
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

The long form of these checks: "Checking a deployment", at the end of this file.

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
  `sudo docker service logs --raw <service>`.
- Secret values and registry tokens are hidden in the output (`no_log`); the task that follows a
  failure names the key and the error.

## Checking a deployment

seven parts:

1. **First boot and first playbook:** cloud-init status, both play recaps, Docker enabled, every manifest file installed root-only.
2. **Second playbook:** swarm, the three shared networks, registry logins and pulled images, the ACME folder, and swarm secrets compared with the keys of the secrets file.
3. **Stacks:** five services at `1/1` and staying up, each service's value count and secret list (tables derived from the two stack files), the secrets loader's exports, and network membership.
4. **Traefik:** log, published ports, which hostname answers on which port pair, redirects, routers through the dashboard API, certificates per SNI, the ACME account file, TLS options.
5. **Redis:** start-up, not published, reachable by its three clients, users and rights (`ACL GETUSER`, `ACL DRYRUN`), and services logged in as their own users (`CLIENT LIST`, `ACL LOG`).
6. **Cirrus services:** logs, worker-to-API path, the worker's folders, a table of every outbound dependency by the variables that set it, and a thumbnail task traced end to end.
7. **From outside:** DNS, each audience against its frontend, the NSG refusals, the outbound address.

I also added one line under step 6 ("Deploy and check") pointing to the new section; say if you want it out.

Assumptions behind the checks:

- **Images:** the cirrus images have `bash` with `/dev/tcp` and `timeout`. `manage.py` is in the working folder (database check). The Redis image has `redis-cli` and is version 7 or later (`ACL DRYRUN`).
- **Traefik:** version 3 behaviour is assumed for the log levels (`ERR`, `WRN`), the fields of `/api/http/routers`, the 19-byte 404 and the `301` redirect.
- **Staging CA:** the checklist says the worker's calls to the API fail on a staging certificate unless the worker skips verification. I do not know which the worker does.
- **`ACL LOG`:** the allowance for `client` command entries is my guess that the Redis client library sends one on connect.
- **Thin proofs:** for the Dart API and Graylog search the only proof beyond a TCP test is "no error that names it in the logs", and for Slack "the next task alert arrives". The stack files do not show what the code does with them.
- **Network listing:** `docker network inspect -v` may also print a nameless entry for a network's own load balancer endpoint; the expected lists name only the services.

This is the long form of step 6: what to run after an apply or a `run-ansible.sh`, what to expect, and what
each result confirms. Parts 1 to 6 are run on the VM as root (`sudo -i`) and need no hostname to
point here; part 7 is run from outside. Only the last check of part 6 changes anything.

Helpers. They read names and ports from the values file on the VM, and use `sudo` for the root-only
files and for Docker, so they work in the admin user's shell as well as in a root shell:

```sh
V=/opt/cirrus-ansible/stage2/vars
# a value of the values file; the keys of values.yaml or secrets.yaml
val() { sudo python3 -c 'import sys, yaml; print(yaml.safe_load(open(sys.argv[1]))[sys.argv[2]])' "$V/values.yaml" "$1"; }
keys() { sudo python3 -c 'import sys, yaml; print("\n".join(sorted(yaml.safe_load(open(sys.argv[1])))))' "$V/$1.yaml"; }
# the container of a service
ctr() { sudo docker ps -q -f "name=$1" | head -n 1; }
# the VM's own address: where the load balancers send to
IP=$(ip route get 1.1.1.1 | sed -n 's/.* src \([0-9.]*\).*/\1/p')
INT=$(val HOSTNAME_CIRRUS_INTERNAL) EXT=$(val HOSTNAME_CIRRUS_EXTERNAL) DASH=$(val HOSTNAME_CIRRUS_LB_SWARM)
echo " IP=\"$IP\""
echo " INT=\"$INT\""
echo " EXT=\"$EXT\""
echo " DASH=\"$DASH\""
# hit <host> <port> [<path> [<curl options>]]: status, body size and type, asked of Traefik's port directly
hit() { curl -sk -m 10 -o /dev/null -w '%{http_code} %{size_download} %{content_type}\n' --resolve "$1:$2:$IP" "https://$1:$2${3:-/}" "${@:4}"; }
# cert <host> <port>: the certificate served for that SNI; '' as host sends none
cert() { openssl s_client -connect "$IP:$2" $([ -n "$1" ] && echo "-servername $1" || echo -noservername) </dev/null 2>/dev/null | openssl x509 -noout -issuer -enddate -ext subjectAltName; }
# tcp <service> <host> <port>: a TCP connection from the service's container (its DNS, networks and route)
tcp() { sudo docker exec "$(ctr "$1")" bash -c 'timeout 5 bash -c "</dev/tcp/$0/$1" 2>/dev/null && echo open || echo "closed, or no such name"' "$2" "$3"; }
# withenv <service> <command>: a command in the service's container with its secrets as env vars
# (`docker exec` alone has the plain values only)
withenv() { local s=$1; shift; sudo docker exec "$(ctr "$s")" bash -c 'for f in /run/secrets/*; do n=${f##*/}; case "$n" in *[!A-Z0-9_]*) continue ;; esac; export "$n=$(cat "$f")"; done; exec "$@"' load-secrets "$@"; }
```

### 1. First boot and the first playbook

- [ ] **cloud-init** (packages, files, `run-ansible.sh`) ran to its end: `status: done`, no error.

  ```sh
  cloud-init status --long
  ```

- [ ] **Both playbooks** ran without a failed task: two recaps, the first playbook's and the
      second's, each with `unreachable=0` and `failed=0`. The second line prints nothing (it holds
      only the errors of `run-ansible.sh`). After a later `run-ansible.sh` the recaps are on the
      terminal.

  ```sh
  grep -A 1 'PLAY RECAP' /var/log/cloud-init-output.log
  journalctl -t run-ansible --no-pager -q
  ```

  The second recap also confirms step 1 of "Second playbook": the four files loaded and passed
  their checks.
- [ ] **Docker** starts at boot and the Ansible image is built: `enabled`, `active`, an image id.

  ```sh
  systemctl is-enabled docker; systemctl is-active docker
  docker image inspect -f '{{.Id}}' cirrus-ansible:local
  ```

- [ ] **Init files** are all installed, root-only: one `root:root 600` line per manifest entry (14),
      and the second command prints nothing.

  ```sh
  sudo awk '$1 == "dest:" {print $2}' /opt/cirrus-ansible/vars/manifest.yml | sudo xargs stat -c '%U:%G %a %n'
  sudo find /opt/cirrus /opt/cirrus-ansible -type f -perm /077
  ```

  After a change: `sha256sum <dest>` is that of the decrypted file on the machine that applied.

### 2. Second playbook: swarm, networks, images, ACME folder, secrets

- [ ] **Swarm** (step 2): `active true 1`.

  ```sh
  docker info -f '{{.Swarm.LocalNodeState}} {{.Swarm.ControlAvailable}} {{.Swarm.Nodes}}'
  ```

- [ ] **Shared networks** (step 2): three `overlay swarm` lines; `internal=` is `false`, `true`, `true`.

  ```sh
  docker network inspect -f '{{.Name}} {{.Driver}} {{.Scope}} internal={{.Internal}}' \
    web-backend-app internal-backend-worker web-backend-redis
  ```

- [ ] **Registry logins and images** (step 3): each `registry` of `registries.yaml`, then one image id
      per `IMAGE_*` key.

  ```sh
  sudo jq -r '.auths | keys[]' /root/.docker/config.json
  for k in $(keys values | grep '^IMAGE_'); do
    docker image inspect -f "$k {{.Id}}" "$(val "$k")" || echo "$k MISSING"
  done
  ```

- [ ] **ACME folder** (step 4): the folder `root:root 700`, the four account files `root:root 600`.

  ```sh
  sudo stat -c '%U:%G %a %n' /opt/cirrus/acme
  sudo find /opt/cirrus/acme/ -type f | sudo xargs stat -c '%U:%G %a %n'
  ```

- [ ] **Swarm secrets and config** (step 5): the `diff` prints nothing (a `>` line is a key that was
      taken out of the file); then `secfile_redis_v<n>`, `secfile_redis_users_v<n>` and
      `conf_traefik_v<n>`.

  ```sh
  diff <(keys secrets) \
       <(docker secret ls --format '{{.Name}}' | sed 's/_v[0-9]*$//' | grep -v '^secfile_' | LC_ALL=C sort -u)
  docker secret ls --format '{{.Name}}' | grep '^secfile_'; docker config ls --format '{{.Name}}'
  ```

  A secret's content cannot be read back from the swarm: part 3 shows which version each service
  has, parts 4 to 6 that the values work.

### 3. The stacks (steps 6 and 7)

- [ ] **Services**: five lines, each `1/1`, each with the image of its key (table below).

  ```sh
  docker service ls --format '{{.Name}} {{.Replicas}} {{.Image}}'
  ```

- [ ] **They stay up**: per service one task that has been `Running` for longer than a few minutes, no
      task `Failed` or `Rejected`, the `ERROR` column empty. The playbook's wait ends the moment
      every service is at `1/1`; a container that stops later is seen only here.

  ```sh
  docker stack ps lb; docker stack ps backend
  ```

- [ ] **Each service has its values, secrets and config**: per service the number of plain values,
      then `<swarm name>-><file>` per secret and config.

  ```sh
  for s in $(docker service ls --format '{{.Name}}'); do
    docker service inspect "$s" -f '{{.Spec.Name}}: {{len .Spec.TaskTemplate.ContainerSpec.Env}} values;{{range .Spec.TaskTemplate.ContainerSpec.Secrets}} {{.SecretName}}->{{.File.Name}}{{end}}{{range .Spec.TaskTemplate.ContainerSpec.Configs}} {{.ConfigName}}->{{.File.Name}}{{end}}'
  done
  ```

  | Service | Image | Plain values | Secrets and config, by file name |
  |---|---|---|---|
  | `lb_traefik` | `IMAGE_TRAEFIK` | 4 | `TRAEFIK_DASHBOARD_USERS`; `conf_traefik` as `/etc/traefik/dynamic/tls.yaml` |
  | `backend_backend-app` | `IMAGE_CIRRUS_API__A` | 14 | `RAVEN_DSN`, `DART_API_KEY`, `DATABASE_URL`, `SECRET_KEY`, `SLACK_HOOK_URL`, `GRAYLOG_AUTH`, `INFLUXDB_PASSWORD`; `HUEY_REDIS_URL__API` as `HUEY_REDIS_URL`, `HUEY_REDIS_URL_SPECIAL__API` as `HUEY_REDIS_URL_SPECIAL` |
  | `backend_backend-queue` | `IMAGE_CIRRUS_API__Q` | 17 | those of backend-app, with `__QUEUE` for `__API`, and `VIGIL_TOKEN` |
  | `backend_worker-thumb` | `IMAGE_CIRRUS_WORKER` | 11 | `DART_API_KEY`, `CIRRUS_API_TOKEN`, `SBS_CONN_EXTERNAL`; `HUEY_REDIS_URL__WORKER` as `HUEY_REDIS_URL`, `RAVEN_DSN__WORKER` as `RAVEN_DSN` |
  | `backend_backend-redis` | `IMAGE_REDIS` | 0 | `secfile_redis`; `secfile_redis_users` as `redis_users.acl` |

  Every swarm name ends in the highest `_v<n>` that `docker secret ls` has for it. The values
  themselves, to read through (no secret is among them):
  `docker service inspect <service> -f '{{range .Spec.TaskTemplate.ContainerSpec.Env}}{{println .}}{{end}}'`.
- [ ] **The secrets loader** exported them: the env var names of a cirrus container's main process
      are its plain values and its secret file names (`HUEY_REDIS_URL` and `RAVEN_DSN`, no name
      with `__`). The same for `backend_backend-app` and `backend_backend-queue`.

  ```sh
  docker exec "$(ctr backend_worker-thumb)" bash -c 'tr "\0" "\n" </proc/1/environ | cut -d= -f1 | sort'
  ```

- [ ] **Networks**: one line per network, with these services and no other.

  ```sh
  for n in web-backend-app internal-backend-worker web-backend-redis \
           $(docker network ls -q -f label=com.docker.stack.namespace=backend); do
    docker network inspect -v -f '{{.Name}} internal={{.Internal}}:{{range $s, $x := .Services}} {{$s}}{{end}}' "$n"
  done
  ```

  | Network | Internal | Services |
  |---|---|---|
  | `web-backend-app` | false | `lb_traefik`, `backend_backend-app` |
  | `internal-backend-worker` | true | `lb_traefik`, `backend_worker-thumb` |
  | `web-backend-redis` | true | `lb_traefik`, `backend_backend-redis` |
  | `backend_internal-backend-redis-app` | true | `backend_backend-app`, `backend_backend-redis` |
  | `backend_internal-backend-redis-queue` | true | `backend_backend-queue`, `backend_backend-redis` |
  | `backend_internal-backend-redis-thumb` | true | `backend_worker-thumb`, `backend_backend-redis` |
  | `backend_egress-backend-queue` | false | `backend_backend-queue` |
  | `backend_egress-backend-thumb` | false | `backend_worker-thumb` |

### 4. Traefik

- [ ] **Log**: no line. An error names what failed: a certificate (`acme`, `azuredns`), a router, the
      users file, `tls.yaml`. At `TRAEFIK_LOG_LEVEL` `ERROR` an issued certificate leaves no line; to
      follow the ACME steps set it to `DEBUG` for a while and filter with
      `grep -iE 'acme|lego|certif|resolver|azuredns|challenge'`.

  ```sh
  docker service logs --since 30m lb_traefik 2>&1 | grep -E '(ERR|WRN)'
  ```

- [ ] **Ports**: `80 443 81 941 82 942 83 943` and `REDIS_TRAEFIK_PORT`.

  ```sh
  docker service inspect lb_traefik -f '{{range .Endpoint.Ports}}{{.PublishedPort}} {{end}}'
  ```

- [ ] **Each hostname is served on its own ports only.** Traefik's own 404 (no router) is
      `404 19 text/plain; charset=utf-8`. "The API" is any other answer except 502, 503 and 504
      (Traefik reached no container); give a path that the API serves as third argument for a clear
      result.

  One line per request: `PASS` or `FAIL`, the request, the response; after a `FAIL` the expected
  response. The last request asks for the dashboard password. The expected responses are those of
  this deployment: the API answers `/` with a redirect, and the dashboard page's size is that of the
  Traefik version of `IMAGE_TRAEFIK`.

  ```sh
  read -rp 'dashboard user: ' dash_user
  fails=0
  # check <expected response> <hit arguments>
  check() {
    local want=$1 got r=PASS; shift
    got=$(hit "$@")
    [ "$got" = "$want" ] || { r=FAIL; fails=$((fails + 1)); }
    printf '%s  hit %-40s %s\n' "$r" "$*" "$got"
    if [ "$r" = FAIL ]; then printf '      %-44s %s\n' 'expected:' "$want"; fi
  }
  api='302 0 text/html; charset=utf-8'
  traefik404='404 19 text/plain; charset=utf-8'
  check "$api"                           "$INT" 443
  check "$api"                           "$INT" 943
  check "$api"                           "$EXT" 941
  check "$traefik404"                    "$EXT" 443
  check "$traefik404"                    "$EXT" 943
  check "$traefik404"                    "$INT" 941
  check "$traefik404"                    "$INT" 942
  check "$traefik404"                    "$DASH" 443
  check '401 17 text/plain'              "$DASH" 942 /dashboard/
  check '200 689 text/html; charset=utf-8' "$DASH" 942 /dashboard/ -u "$dash_user"
  echo "failed: $fails of 10"
  ```

  | Command | Expect |
  |---|---|
  | `hit $INT 443`, `hit $INT 943` | the API |
  | `hit $EXT 941` | the API |
  | `hit $EXT 443`, `hit $EXT 943`, `hit $INT 941`, `hit $INT 942`, `hit $DASH 443` | Traefik's own 404 |
  | `hit $DASH 942 /dashboard/` | `401` |
  | `hit $DASH 942 /dashboard/ -u <user>` | `200` (the dashboard user and password of step 3) |

- [ ] **Redirects**: each HTTP port answers `301 https://<external hostname>/`, with no port. The
      redirect is set on the entry points, so it does not depend on the hostname asked for. One line
      per port: `PASS` or `FAIL`, the port, the response; after a `FAIL` the expected response.

  ```sh
  fails=0
  want="301 https://$EXT/"
  for p in 80 81 82 83; do
    got=$(curl -s -m 10 -o /dev/null -w '%{http_code} %{redirect_url}' --resolve "$EXT:$p:$IP" "http://$EXT:$p/")
    r=PASS; [ "$got" = "$want" ] || { r=FAIL; fails=$((fails + 1)); }
    printf '%s  http %-10s %s\n' "$r" "$p" "$got"
    if [ "$r" = FAIL ]; then printf '      %-15s %s\n' 'expected:' "$want"; fi
  done
  echo "failed: $fails of 4"
  ```

- [ ] **Routers**: three lines, each `enabled`: `backend-app@swarm` on `https,https-internal-public`,
      `backend-app-external@swarm` on `https-external`, `traefik-dashboard@swarm` on
      `dashboard-https`, each with the `Host` rule of its hostname. The second command prints `[]`:
      the Redis admin route is closed.

  ```sh
  curl -sk -u "${dash_user}" --resolve "$DASH:942:$IP" "https://$DASH:942/api/http/routers" \
    | jq -r '.[] | select(.provider == "swarm") | "\(.name) \(.status) \(.entryPoints | join(",")) \(.rule)"'
  curl -sk -u "${dash_user}" --resolve "$DASH:942:$IP" "https://$DASH:942/api/tcp/routers"
  ```

- [ ] **Certificates**: the issuer is the CA of `ACME_CA_SERVER`. The issuer `TRAEFIK DEFAULT CERT`
      means none was issued (yet): see the log. This also confirms the ACME zone values
      (`AZURE_*`), the VM identity's rights on the zone and the `_acme-challenge` records.

  Per request: `PASS` or `FAIL`, the request, the expected name, then the certificate's issuer,
  end date and names. `PASS`: one of the names is `DNS:<expected name>`.

  ```sh
  fails=0
  # certcheck <expected name> <cert arguments>
  certcheck() {
    local want=$1 got r=PASS; shift
    got=$(cert "$@")
    printf '%s\n' "$got" | tr ',' '\n' | sed 's/^ *//' | grep -qxF "DNS:$want" || { r=FAIL; fails=$((fails + 1)); }
    printf '%s  cert %-30s expected DNS:%s\n' "$r" "$*" "$want"
    printf '%s\n' "$got" | sed 's/^/      /'
  }
  certcheck "$INT"  "$INT" 443
  certcheck "$INT"  "$INT" 943
  certcheck "$DASH" "$DASH" 942
  certcheck "$(val HOSTNAME_CIRRUS_EXTERNAL_CERT_CN)" "$EXT" 941
  certcheck "$(val HOSTNAME_CERT_DEFAULT)" '' 443
  echo "failed: $fails of 5"
  ```

  | Command | Name on the certificate |
  |---|---|
  | `cert $INT 443`, `cert $INT 943` | `HOSTNAME_CIRRUS_INTERNAL` |
  | `cert $DASH 942` | `HOSTNAME_CIRRUS_LB_SWARM` |
  | `cert $EXT 941` | the value of `HOSTNAME_CIRRUS_EXTERNAL_CERT_CN` |
  | `cert '' 443` | `HOSTNAME_CERT_DEFAULT` |

- [ ] **ACME account file**: the same account line twice (Traefik used the shipped account and did
      not register a new one), then the names of the certificates above.

  ```sh
  f=$(val ACME_STORAGE_FILE)
  sudo jq -r '.dnsresolver.Account.Registration.uri' "/opt/cirrus/acme-seed/$f" "/opt/cirrus/acme/$f"
  sudo jq -r '.dnsresolver.Certificates[].domain.main' "/opt/cirrus/acme/$f"
  ```

- [ ] **TLS options**: the config in the container is the shipped file (no output), and the log
      check above has no error for it.

  ```sh
  docker exec "$(ctr lb_traefik)" cat /etc/traefik/dynamic/tls.yaml | sudo diff - /opt/cirrus/stacks/envs/traefik.yaml
  ```

### 5. Redis

- [ ] **Started with its config and users file**: `Ready to accept connections`, and no line about
      the ACL file. (Redis does not start on a bad one, so `1/1` in part 3 says the same.)

  ```sh
  docker service logs --raw backend_backend-redis 2>&1 | head -n 200 | less
  docker service logs --raw backend_backend-redis 2>&1 | tail -n 20
  ```

  example head output:

  ```
  1:C 10 Dec 2026 20:16:46.822 # oO0OoO0OoO0Oo Redis is starting oO0OoO0OoO0Oo
  1:C 10 Dec 2026 20:16:46.822 # Redis version=6.2.6, bits=64, commit=00000000, modified=0, pid=1, just started
  1:C 10 Dec 2026 20:16:46.822 # Configuration loaded
  1:M 10 Dec 2026 20:16:46.827 * Increased maximum number of open files to 10032 (it was originally set to 1024).
  1:M 10 Dec 2026 20:16:46.827 * monotonic clock: POSIX clock_gettime
  1:M 10 Dec 2026 20:16:46.829 # Server initialized
  1:M 10 Dec 2026 20:16:46.829 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
  1:M 10 Dec 2026 20:16:46.834 * Ready to accept connections
  ...
  ```

- [ ] **Not published, and no login without a user name**: `0`, then `NOAUTH Authentication required.`

  ```sh
  docker service inspect backend_backend-redis -f '{{len .Endpoint.Ports}}'
  docker exec "$(ctr backend_backend-redis)" redis-cli -p "$(val REDIS_INTERNAL_PORT)" ping
  ```

- [ ] **Reachable by its three clients, each over its own network**: `open` three times.

  ```sh
  for s in backend_backend-app backend_backend-queue backend_worker-thumb; do
    tcp "$s" backend-redis "$(val REDIS_INTERNAL_PORT)"
  done
  ```

- [ ] **Users and their rights**, in an admin session (the admin user of `redis_users.yaml`, its
      password from the password store):

  ```sh
  read redis_admin_user
  docker exec -it "$(ctr backend_backend-redis)" redis-cli -p "$(val REDIS_INTERNAL_PORT)" --user $redis_admin_user --askpass
  ```

  The same checks as a script, with the admin password asked once. It reads the user names from
  the files on the VM (the API and worker users from their `HUEY_REDIS_URL*`, the admin user as the
  one with `@all`) and runs one `redis-cli` per check, the password passed in its environment
  (`REDISCLI_AUTH`), not on a command line. One `PASS` or `FAIL` per check, the reply, and after a
  `FAIL` what was expected. `ACL GETUSER` compares the flags, the password hash, and the keys,
  channels and commands as sets, so their order does not matter. It needs Redis 7 (`ACL DRYRUN`,
  `redis-cli --json`). Not as a Lua script: Redis refuses `CONFIG` and `ACL` inside a script.

  ```sh
  # To use, this script MUST be copied from a rendered README, not the raw md file
  # requires: redis 7+
  sudo python3 - <<'EOF'
  import getpass, json, os, subprocess, yaml
  from urllib.parse import urlparse, unquote
  V = '/opt/cirrus-ansible/stage2/vars'
  port = yaml.safe_load(open(f'{V}/values.yaml'))['REDIS_INTERNAL_PORT']
  users = {u['name']: u for u in yaml.safe_load(open(f'{V}/redis_users.yaml'))['redis_users']}
  # the API and worker user names, from their URLs; the admin user: the one with @all
  urls = yaml.safe_load(open(f'{V}/secrets.yaml'))
  api, worker = (unquote(urlparse(urls[k]).username or '') for k in ('HUEY_REDIS_URL__API', 'HUEY_REDIS_URL__WORKER'))
  del urls
  admins = [n for n, u in users.items() if '@all' in u.get('commands', [])]
  admin = admins[0] if len(admins) == 1 else input('admin user: ')
  ctr = subprocess.run(['docker', 'ps', '-q', '-f', 'name=backend_backend-redis'],
                       capture_output=True, text=True).stdout.split()[0]
  # the password goes to redis-cli in its environment (REDISCLI_AUTH), not on a command line
  env = dict(os.environ, REDISCLI_AUTH=getpass.getpass(f'password of {admin}: '))
  fails = total = 0

  def cli(*args, fmt='--raw'):
      p = subprocess.run(['docker', 'exec', '-e', 'REDISCLI_AUTH', ctr, 'redis-cli', '-p', port, '--user', admin,
                          fmt, *args], env=env, capture_output=True, text=True)
      return (p.stdout + p.stderr).strip()

  def check(cmd, ok, want, fmt='--raw'):
      global fails, total
      got = cli(*cmd.split(), fmt=fmt)
      passed = ok(got)
      total += 1
      fails += not passed
      print(f"{'PASS' if passed else 'FAIL'}  {cmd}")
      print('\n'.join('      ' + line for line in got.splitlines()))
      if not passed:
          print(f'      expected: {want}')

  check('CONFIG GET aclfile', lambda g: g.splitlines()[-1:] == ['/run/secrets/redis_users.acl'],
        '/run/secrets/redis_users.acl')
  check('CONFIG GET port', lambda g: g.splitlines()[-1:] == [port], port)
  check('ACL USERS', lambda g: sorted(g.splitlines()) == sorted(users), ' '.join(sorted(users)))

  # Rules compared as sets, without the `-@all` and reset words that Redis adds or drops
  def rules(s):
      return set((s or '').split()) - {'-@all', 'resetchannels', 'resetkeys'}

  def user_ok(u):
      def ok(got):
          try:
              d = json.loads(got)
          except ValueError:
              return False
          return (('on' if u['enabled'] else 'off') in d.get('flags', [])
                  and d.get('passwords') == ([u['password_sha256']] if 'password_sha256' in u else [])
                  and rules(d.get('keys')) == {'~' + k for k in u.get('keys', [])}
                  and rules(d.get('channels')) == {'&' + c for c in u.get('channels', [])}
                  and rules(d.get('commands')) == {'+' + c for c in u.get('commands', [])})
      return ok

  for name, u in users.items():
      check(f'ACL GETUSER {name}', user_ok(u),
            f"{'on' if u['enabled'] else 'off'}, the password_sha256, keys, channels and commands of redis_users.yaml",
            fmt='--json')

  check(f'ACL DRYRUN {api} ZADD huey.redis.thumbnailqueue 1 x', lambda g: g == 'OK', 'OK')
  check(f'ACL DRYRUN {api} BZPOPMIN huey.redis.thumbnailqueue 1', lambda g: "'bzpopmin' command" in g,
        "refused: the 'bzpopmin' command")
  check(f'ACL DRYRUN {worker} ZADD huey.redis.thumbnailqueue 1 x', lambda g: "'zadd' command" in g,
        "refused: the 'zadd' command")
  check(f'ACL DRYRUN {worker} BZPOPMIN huey.redis.masterqueue 1', lambda g: "'huey.redis.masterqueue' key" in g,
        "refused: the 'huey.redis.masterqueue' key")
  print(f'failed: {fails} of {total}')
  EOF
  ```

  | At the prompt | Expect |
  |---|---|
  | `CONFIG GET aclfile` | `/run/secrets/redis_users.acl` |
  | `CONFIG GET port` | `REDIS_INTERNAL_PORT` |
  | `ACL USERS` | `default` and the four names of `redis_users.yaml` |
  | `ACL GETUSER <name>`, for each | `on` (`default`: `off`); `passwords` holds the user's `password_sha256`; keys and commands as in the file |
  | `ACL DRYRUN <API user> ZADD huey.redis.thumbnailqueue 1 x` | `OK` (`ACL DRYRUN` needs Redis 7; it runs nothing) |
  | `ACL DRYRUN <API user> BZPOPMIN huey.redis.thumbnailqueue 1` | refused: the command |
  | `ACL DRYRUN <worker user> ZADD huey.redis.thumbnailqueue 1 x` | refused: the command |
  | `ACL DRYRUN <worker user> BZPOPMIN huey.redis.masterqueue 1` | refused: the key |

- [ ] **The services are logged in as their own users**, in the same session. This confirms each
      `HUEY_REDIS_URL*` (user name, password, port, database) against `redis_users.yaml`.

  | At the prompt | Expect |
  |---|---|
  | `CLIENT LIST` | connections with `user=<queue user>` and with `user=<worker user>`, each `db=1`, last command `bzpopmin` or `evalsha`; `user=<API user>` once the API has added a task |
  | `ACL LOG` | no entry with reason `auth` (a wrong user name or password in a URL); none with reason `command` or `key`, other than for the `client` command that a client library may send when it connects |

### 6. The cirrus services and what they call

- [ ] **Logs**: each service shows its start (the web server; the huey consumers of queue and
      worker) and no error that repeats.

  ```sh
  for s in backend-app backend-queue worker-thumb; do
    echo "=== $s"
    docker service logs --raw --since 30h "backend_$s" 2>&1 | head -n 300 | grep -iE 'error|exception|traceback|refused|denied|timed out'
  done
  ```

- [ ] **The worker reaches the API through Traefik only**: `open` (Traefik, by its alias on
      `internal-backend-worker`), then `closed, or no such name`.

  ```sh
  tcp backend_worker-thumb "$INT" 443
  tcp backend_worker-thumb backend-app 9050
  ```

- [ ] **The worker's folders**: `SHARED_DIR` and `WORK_DIR` as the container sees them, and room on
      the VM's `/mnt`, which the stack mounts into it. WARNING: this needs a thumbs task to be run first,
      so do this check at the end after prod certs mounted and thumbs tested.

  ```sh
  docker exec "$(ctr backend_worker-thumb)" bash -c 'ls -ld "$SHARED_DIR" "$WORK_DIR"; df -h /mnt'
  ```

- [ ] **Outbound**: each called service from every service of its row of the table below (each has
      its own outbound network). The script prints, in order:
  1. the targets: each key, its file and the host and port it leads to (of a secret, only these),
     then the plain values that the checks by hand use.
  2. a TCP test per target and service: `PASS` or `FAIL`, the service, the target, the reply
     (`open`, `no such name`, `closed or timed out`), and after a `FAIL` the expected `open`. `open`
     confirms the name, the route and the remote allowlist for `nat_gateway_public_ip`, not the
     credentials. Service Bus is tested only when `STATUS_UPDATE_MODE` is `combined`.
  3. the database credentials: `manage.py showmigrations` in backend-app with its secrets (Django
     connects, so `PASS` confirms `DATABASE_URL`), and the migrations not applied, if any.
  4. the checks by hand of the last column, with the values filled in.

  ```sh
  # To use, this script MUST be copied from a rendered README, not the raw md file
  sudo python3 - <<'EOF'
  import os, subprocess, yaml
  from urllib.parse import urlparse
  V = '/opt/cirrus-ansible/stage2/vars'
  vals = yaml.safe_load(open(f'{V}/values.yaml'))
  secs = yaml.safe_load(open(f'{V}/secrets.yaml'))
  PORTS = {'http': 80, 'https': 443, 'postgres': 5432, 'postgresql': 5432, 'mysql': 3306, 'sb': 5671, 'amqps': 5671}
  SVC = {'app': 'backend_backend-app', 'queue': 'backend_backend-queue', 'worker': 'backend_worker-thumb'}

  def from_url(v):
      u = urlparse(v)
      return u.hostname, u.port or PORTS.get(u.scheme)

  def from_sbs(v):
      # Endpoint=sb://<namespace host>/;SharedAccessKeyName=...;SharedAccessKey=...
      parts = dict(p.split('=', 1) for p in v.split(';') if '=' in p)
      return from_url(parts.get('Endpoint', ''))[0], 5671

  # (what, source file, key, services, host, port); a secret shows only its host and port
  combined = vals['STATUS_UPDATE_MODE'] == 'combined'
  targets = [
      ('Database', 'secrets.yaml', 'DATABASE_URL', 'app queue', *from_url(secs['DATABASE_URL'])),
      ('Dart API', 'values.yaml', 'DART_API_URL', 'app queue worker', *from_url(vals['DART_API_URL'])),
      ('Sentry', 'secrets.yaml', 'RAVEN_DSN', 'app queue', *from_url(secs['RAVEN_DSN'])),
      ('Sentry', 'secrets.yaml', 'RAVEN_DSN__WORKER', 'worker', *from_url(secs['RAVEN_DSN__WORKER'])),
      ('Slack', 'secrets.yaml', 'SLACK_HOOK_URL', 'app queue', *from_url(secs['SLACK_HOOK_URL'])),
      ('Graylog search', 'values.yaml', 'GRAYLOG_URL', 'app queue', *from_url(vals['GRAYLOG_URL'])),
      ('InfluxDB', 'values.yaml', 'INFLUXDB_HOST, INFLUXDB_PORT', 'app queue',
       vals['INFLUXDB_HOST'], vals['INFLUXDB_PORT']),
      ('Vigil', 'values.yaml', 'VIGIL_URL', 'queue', *from_url(vals['VIGIL_URL'])),
      ('Cirrus API', 'values.yaml', 'HOSTNAME_CIRRUS_INTERNAL', 'worker', vals['HOSTNAME_CIRRUS_INTERNAL'], 443),
      ('Service Bus', 'secrets.yaml', 'SBS_CONN_EXTERNAL', 'worker' if combined else '', *from_sbs(secs['SBS_CONN_EXTERNAL'])),
  ]
  del secs

  print('== Targets (a secret shows only its host and port)')
  for what, src, key, svcs, host, port in targets:
      note = '' if svcs else f"   not tested: STATUS_UPDATE_MODE is {vals['STATUS_UPDATE_MODE']!r}"
      print(f'  {src:<13} {key:<29} {host}:{port}{note}')
  for key in ('GRAYLOG_HOST', 'GRAYLOG_PORT', 'GELF_ADDRESS', 'GELF_ENV', 'RAVEN_ENV', 'INFLUXDB_DATABASE',
              'INFLUXDB_DISABLED', 'VIGIL_PROBE_ID', 'STATUS_UPDATE_MODE', 'SBS_QUEUE_OUTGOING'):
      print(f'  {"values.yaml":<13} {key:<29} {vals[key]}')

  def ctr(svc):
      out = subprocess.run(['docker', 'ps', '-q', '-f', f'name={svc}'], capture_output=True, text=True).stdout.split()
      return out[0] if out else None

  # In the container: its DNS, its networks, its route out
  PROBE = ('if command -v getent >/dev/null && ! getent hosts "$0" >/dev/null; then echo "no such name"; '
           'elif timeout 5 bash -c "</dev/tcp/$0/$1" 2>/dev/null; then echo open; else echo "closed or timed out"; fi')
  fails = total = 0
  print('\n== TCP from each service (open: name, route and the remote allowlist; not the credentials)')
  for what, src, key, svcs, host, port in targets:
      for s in svcs.split():
          c = ctr(SVC[s])
          got = (subprocess.run(['docker', 'exec', c, 'bash', '-c', PROBE, str(host), str(port)],
                                capture_output=True, text=True).stdout.strip() if c else f'no container of {SVC[s]}')
          ok = got == 'open'
          total += 1
          fails += not ok
          print(f"{'PASS' if ok else 'FAIL'}  {s:<7} {what:<15} {f'{host}:{port}':<45} {got}")
          if not ok:
              print(f"      {'expected:':<69} open")
  print(f'failed: {fails} of {total}')

  # The database credentials: Django connects and lists the migrations, `[ ]` = not applied
  print('\n== Database credentials: manage.py showmigrations in backend-app, with its secrets')
  LOADER = ('for f in /run/secrets/*; do n=${f##*/}; case "$n" in *[!A-Z0-9_]*) continue ;; esac; '
            'export "$n=$(cat "$f")"; done; exec "$@"')
  c = ctr(SVC['app'])
  p = subprocess.run(['docker', 'exec', c, 'bash', '-c', LOADER, 'load-secrets', 'python', 'manage.py', 'showmigrations'],
                     capture_output=True, text=True) if c else None
  if p and p.returncode == 0:
      lines = p.stdout.splitlines()
      todo = [l.strip() for l in lines if l.strip().startswith('[ ]')]
      print(f"PASS  connected: {sum(l.strip().startswith('[X]') for l in lines)} migrations applied, {len(todo)} not")
      print('\n'.join(f'      not applied: {l}' for l in todo))
  else:
      print('FAIL  ' + (p.stderr.strip().splitlines() or ['no output'])[-1] if p else f"FAIL  no container of {SVC['app']}")

  g = vals['GELF_ENV']
  print(f'''
  == By hand: what the checks above cannot see
    - Sentry: a test event from the API and one from the worker, environment {vals['RAVEN_ENV']!r}:
      "Sentry events", after the table
    - Slack: the next task alert arrives (SLACK_HOOK_URL)
    - Dart API, Graylog search: no error that names them in the logs (Logs, above); the thumbnail task below
    - InfluxDB: new points in {vals['INFLUXDB_DATABASE']!r} (INFLUXDB_DISABLED is {vals['INFLUXDB_DISABLED']!r})
    - Vigil: fresh reports for the nodes of probe {vals['VIGIL_PROBE_ID']!r}
    - Graylog, the worker's own messages: from {vals['GRAYLOG_HOST']}:{vals['GRAYLOG_PORT']} (UDP: no TCP test)
    - Graylog, container output via {vals['GELF_ADDRESS']} (UDP: no TCP test): messages tagged
      backend_backend-app/{g}, backend_backend-queue/{g}, backend_worker-thumb/{g}, backend_backend-redis/{g}
    - Service Bus: the status update of the thumbnail task on {vals['SBS_QUEUE_OUTGOING']!r}, when
      STATUS_UPDATE_MODE is 'combined' (it is {vals['STATUS_UPDATE_MODE']!r})''')
  EOF
  ```

  | Called | Set by | Services | `tcp` target | Confirms the credentials |
  |---|---|---|---|---|
  | Database | `DATABASE_URL` | app, queue | host and port of the URL | `withenv backend_backend-app python manage.py showmigrations` lists the migrations (Django's own command; `manage.py` is taken to be in the image's working folder) |
  | Dart API | `DART_API_URL`, `DART_API_KEY` | app, queue, worker | host and port of the URL | no error that names it in the logs; the task below |
  | Sentry | `RAVEN_DSN`, `RAVEN_DSN__WORKER`, `RAVEN_ENV` | app, queue; worker | host of each DSN, 443 | a test event arrives with the environment `RAVEN_ENV`, the API's in its project, the worker's in its own: "Sentry events", below |
  | Slack | `SLACK_HOOK_URL` | app, queue | host of the hook, 443 | the next task alert arrives |
  | Graylog search | `GRAYLOG_URL`, `GRAYLOG_AUTH` | app, queue | host and port of the URL | no error that names it in the logs |
  | InfluxDB | `INFLUXDB_*` | app, queue | `INFLUXDB_HOST`, `INFLUXDB_PORT` | new points in `INFLUXDB_DATABASE`, unless `INFLUXDB_DISABLED` turns it off |
  | Vigil | `VIGIL_*` | queue | host and port of `VIGIL_URL` | Vigil shows fresh reports for the nodes of `VIGIL_PROBE_ID` |
  | Cirrus API | `HOSTNAME_CIRRUS_INTERNAL`, `CIRRUS_API_TOKEN` | worker | the check above | the task below |
  | Service Bus | `SBS_CONN_EXTERNAL`, `SBS_QUEUE_OUTGOING` | worker, when `STATUS_UPDATE_MODE` is `combined` | the namespace's host, 5671 (443 if the client uses WebSockets) | the task below |
  | Graylog, the worker's own messages | `GRAYLOG_HOST`, `GRAYLOG_PORT` | worker | none for a UDP input | the worker's messages in Graylog |
  | Graylog, container output | `GELF_ADDRESS`, `GELF_ENV` | the Docker daemon, for the four backend services | none for a UDP input | messages with the tag `<service>/<GELF_ENV>` for each of the four, e.g. `backend_backend-app/<GELF_ENV>` |

- [ ] **Sentry events**: a TCP test sends nothing to Sentry. This sends one test event from
      backend-app (`RAVEN_DSN`, which backend-queue shares) and one from worker-thumb
      (`RAVEN_DSN__WORKER`, its `RAVEN_DSN`), each with the container's own DSN and `RAVEN_ENV`,
      without printing the DSN. Each prints an event ID: the SDK built the event, not that Sentry took
      it. The SDK reports no sending error of its own accord, so whether it arrived is seen in Sentry.

  ```sh
  for s in backend_backend-app backend_worker-thumb; do
    echo "== $s"
    withenv "$s" python -c '
  import os, socket, sentry_sdk
  sentry_sdk.init(os.environ["RAVEN_DSN"], environment=os.environ["RAVEN_ENV"])
  print("event id:", sentry_sdk.capture_message("cirrus-swarm check from " + socket.gethostname(), level="error"))
  sentry_sdk.flush(timeout=10)'
  done
  ```

  Then in Sentry (SaaS; the labels of its UI change from time to time):
  1. Paste each event ID into the search of the Issues page: Sentry opens the event if it arrived.
  2. Or: Issues, the project of the DSN, the environment `RAVEN_ENV`, the last hour: a new issue
     `cirrus-swarm check from backend-app-1` (`worker-thumb-1`). The level is `error` because the
     "Prioritized" view hides the low priority that an info message gets.
  3. Nothing there: the project's usage stats for the last hour. Accepted: the view's filters.
     Filtered: an inbound filter. Rate limited or invalid: quota or event. Not counted at all: the
     key or project ID of the DSN is not this project's (Settings, Client Keys (DSN)).

  Resolve or delete the two issues afterwards.

- [ ] **A thumbnail task, end to end.** With a staging CA the worker's calls to the API fail on the
      certificate unless the worker does not verify it: run this after the switch to the
      production CA. In order:
  1. The API accepts the task: the database, and `zadd` as the API's Redis user.
  2. In the Redis admin session, `SELECT 1` then `ZCARD huey.redis.thumbnailqueue`: back to `0`
     once the worker has taken the task.
  3. The worker's log shows the task, without an error for the Dart API or its folders.
  4. The API shows the task's new status: the worker reported through Traefik with
     `CIRRUS_API_TOKEN`.
  5. `STATUS_UPDATE_MODE` `combined`: the status update is also on `SBS_QUEUE_OUTGOING`, or seen
     by its reader.
  6. `ZCARD huey.redis.masterqueue` is back to `0`: backend-queue consumes its queue (the InfluxDB
     writes).

  This test needs the checks:
    - submit
      - `https://dartdev.umusic.com/Fert/Edit/<id>?territoryId=<tid>`
      - Select something in the Pdf Print Files (pdf, so can have thumbails)
      - Process print pdf files
      - Select "thumbnail"
    - check: hover over thumbnail after 60 seconds
    - graylog:
      - `message:()` with
        - "Cirrus task ID request failed"
        - "Cirrus/Preflight/SendRequest"
        - "Telemachus/Asset/Staging/Cirrus"
        - "WcfRole.CirrusWebHook.CirrusTaskService.TaskUpdate"
      - should see:
        - "Cirrus/Preflight/SendRequest" - start of it all, where DART requests the task
        - "WcfRole.CirrusWebHook.CirrusTaskService.TaskUpdate", per the below - these are status updates
        - "Telemachus/Asset/Staging/Cirrus" - calls into api from cirrus when complete. `TaskStatus: processed` marks completion
      - should not see:
        - "Cirrus task ID request failed"
      - no db checks needed (graylog is sufficient)

### 7. From outside

Until a hostname points here (step 7 of the checklist), reach its frontend by the frontend's own
record: `curl --connect-to <hostname>:443:<record of the frontend>:443 https://<hostname>/`, with `-k`
while the certificate is a staging one.

- [ ] **DNS**: `dig +short <name>` for each hostname of step 1 ends where step 2 planned, seen from
      the place of its clients (the internal hostname: once from public DNS, once from the inside
      clients' vnet). `dig +short CNAME _acme-challenge.<name>` leads into the ACME zone for each
      name with a certificate.
- [ ] **Each audience reaches its frontend, and only that one**:

  | From | Request | Expect |
  |---|---|---|
  | an admin address | `https://<HOSTNAME_CIRRUS_LB_SWARM>/dashboard/` | `401`; with the dashboard user the dashboard, on a valid certificate |
  | an address frontend 1 allows (the WAF, a scanner) | `https://<HOSTNAME_CIRRUS_EXTERNAL>/` at frontend 1 | the API |
  | the same | `https://<HOSTNAME_CIRRUS_INTERNAL>/` at frontend 1 | Traefik's own 404 |
  | a visitor, where a WAF is in front | `https://<HOSTNAME_CIRRUS_EXTERNAL>/` | the API, on the WAF's certificate |
  | an inside client | `https://<HOSTNAME_CIRRUS_INTERNAL>/` | the API, on a valid certificate: through frontend 3 before the cutover, the internal load balancer after it |
  | any of these | the same with `http://` | a redirect to `https://`, same hostname, no port |
  | any other address | ports 80 and 443 of each public frontend | no answer (`curl -m 10` times out): the NSG |
  | any address | the SSH and Redis ports of frontend 2 | no answer, unless an admin session has opened them |

- [ ] **Outbound address**: a remote service that logs its clients (the database, the Dart API)
      shows the address of the output `nat_gateway_public_ip`.

### 8. Update password stores

| Item name                | URL                                             | User                    | Where the value comes from                     |
| ------------------------ | ----------------------------------------------- | ----------------------- | ---------------------------------------------- |
| `TRAEFIK_PASSWORD_PLAIN` | `https://<HOSTNAME_CIRRUS_LB_SWARM>/dashboard/` | `TRAEFIK_USER`          | `secrets.yaml.sops.txt`                        |
| `REDIS_PASSWORD__ADMIN`  | `rediss://<HOSTNAME_CIRRUS_REDIS>`              | `REDIS_USERNAME__ADMIN` | `redis_users.yaml.sops.txt`, the `inputs` list |
| cirrus swarm ssh key     | `<HOSTNAME_CIRRUS_LB_SWARM>`                    | `admin_username`        | tfvars file for username and public key,<br /> disk for private key |
Hostnames are in `values.yaml.sops.txt`
