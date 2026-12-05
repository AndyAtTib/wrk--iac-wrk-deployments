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

## To make it deployable

1. Create the real files from the templates and encrypt them: `cloud-init.sops.txt`,
   `manifest.sops.yml`, and in `docker/envs/`: `values.sops.yaml`, `secrets.sops.yaml`,
   `redis.sops.conf`, `redis_users.sops.yaml`, `registries.sops.yaml`. The first two have no
   placeholders: they are copies.
2. Create the GitLab deploy token: see `docker/envs/registries.tmpl.yaml`.
3. Add these to the layout file:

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
