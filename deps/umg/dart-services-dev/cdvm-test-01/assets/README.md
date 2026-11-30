# cloud-init

First-boot bootstrap for cdvm-test-01. Rendered by Terraform as a template (c-cirrus-docker-vm
cloud_init_file - see "VM init files" in that config's README):
- `${ST_NAME}`, `${ST_CON_NAME}`, `${SUB_ID}` and `${RG_NAME}` are the init-files storage account's
  name, container, subscription and resource group;
- `${ansible_site}` is the uploaded path of the layout file's vm_init_files entry with that key,
  the first playbook;
- `${MANIFEST_BLOB}` is the uploaded path of the rendered manifest (the layout file's
  vm_init_manifest_file);
- the other vm_init_files keys (`${ansible_stage2}`, `${compose_file}`, `${acme_gts_staging}`,
  `${acme_gts}`, `${acme_le_staging}` and `${acme_le}`) are not used here: the manifest uses
  them. A key referenced here or in the manifest but missing from the layout file fails the
  plan;
- a literal `$${` or `%%{` must be written `$$${` / `%%%{`. Plain `$var` shell variables need
  nothing (the script below only uses that form) and Jinja's `{{ }}` passes through untouched.

Note:
- Machine setup is done by Ansible, run as a one-off Docker container instead of being installed
on the VM.
- The image is built here from python:3.13-slim with pinned ansible-core and
community.docker, and the container runs with `--pid=host --privileged` so that the
community.docker.nsenter connection executes every task inside the host's namespaces - the
host's python (Ubuntu 26.04's 3.14 is within ansible-core 2.21's target range), filesystem,
network and systemd - exactly as a locally installed Ansible would.
- ansible-pull was not used: it needs a git remote reachable from the VM, whereas the
storage account is already the file channel, and the playbook travels through it as the
`ansible_site` init file.

Setup is split over two playbooks. The first (`ansible/site.yml`) downloads the manifest and
then the init files it lists, as the VM's managed identity, straight to their final paths: each
manifest entry gives the blob, its `dest` and its `mode`, and optionally an owner, a group and a
directory mode (by default owner root, with missing parent directories created root 0700). It
does nothing else, so it can be the same for every deployment. The second
(`ansible/stage2/site.yml`), one of the files just installed, holds what is specific to this
deployment: for now it starts the compose stack (see "Files written"). The downloads are plain
Blob REST with an IMDS bearer token (uri + get_url), which needs nothing but the identity's
Storage Blob Data Reader role.

NOTE: azure.azcollection's azure_rm_storageblob also reads the account through ARM, which that role
does not allow, and needs the Azure SDK in the image.

custom_data size: custom_data is size-limited (see the `cloud_init_file` input of the
c-cirrus-docker-vm config, in its variables.tf). The cloud-init file therefore carries no
explanatory comments - they all live in this README - so the limit is spent on configuration
only.

ufw is deliberately NOT configured: Docker publishes container ports through iptables' nat
table ahead of the filter chain, so a ufw rule would not gate them; the subnet NSG is the gate.

Re-run after boot with `sudo /opt/cirrus/bin/run-ansible.sh` (extra arguments go to ansible-playbook,
e.g. -v, to both playbooks); the image is reused, `docker rmi cirrus-ansible:local` forces a
rebuild. Each run downloads the first playbook again, and that playbook downloads the manifest,
the second playbook and the other files again, so anything changed and uploaded by an apply
takes effect on the next run without rebuilding the VM. The list of init files is in the
manifest, not in custom_data, so a file is added the same way: add it to the layout file's
vm_init_files and to the manifest, apply, and re-run. Output goes to
`/var/log/cloud-init-output.log` at first boot.

## site.yml

The playbooks are kept out of custom_data to save space. `ansible/site.yml` in this folder, the
first playbook, ships as the `ansible_site` init file, uploaded verbatim to the locked-down
init-files storage account like the other init files. `ansible/stage2/site.yml`, the second
playbook, ships as `ansible_stage2`. The layout file therefore needs these vm_init_files
entries, and the manifest (see "Manifest"):

```yaml
  - key: ansible_site
    path: <layout>/assets/ansible/site.yml
  - key: ansible_stage2
    path: <layout>/assets/ansible/stage2/site.yml
```

```yaml
vm_init_manifest_file: <layout>/assets/manifest.yml
```

The first playbook uploads as `assets/ansible/site.yml`, which is what `${ansible_site}` renders
to. It is not in the manifest: run-ansible.sh downloads it before Ansible runs, and it
downloads everything else, the second playbook included.

## Manifest

`manifest.yml` in this folder is the list of files the first playbook installs: per file its
uploaded path (`blob`), destination (`dest`) and `mode`, and optionally its `owner`, `group` and
the mode of its directory (`dir_mode`) - see "Permissions". It is the layout file's
vm_init_manifest_file, and must not also be listed in vm_init_files: Terraform renders it as a
template, with the same variables as the cloud-init file, and uploads the result with the init
files (as `assets/manifest.yml`). Each `blob` is the `${<key>}` of a vm_init_files entry, so a
key that is misspelt in the manifest, or missing from the layout file, fails the plan. The same
escaping applies as in the cloud-init file. Like the cloud-init file it carries no comments.
`vm_init_final_compose` in it is the compose file the second playbook starts.

Two limits: a file taken out of the list is no longer downloaded but is not deleted from the
VM, and the rendered manifest is kept in Terraform state, unlike the init files, so nothing
secret belongs in it.

The storage account replaces the earlier public snippet and its hash pin: only the uploaders and
the VM's identity can reach the blob, so there is nothing to verify, and a changed playbook
replaces its blob on the next apply instead of changing custom_data.

## Files written

`path: /opt/cirrus-ansible/image/Dockerfile`

One-off Ansible controller image, built at first boot by run-ansible.sh. python:3.13-slim is
Debian trixie, whose util-linux provides the nsenter binary the community.docker.nsenter
connection plugin runs. ansible-core 2.21: controller python 3.12-3.14, target 3.9-3.14.

`path: /opt/cirrus-ansible/ansible.cfg`

Settings for the controller container, selected through ANSIBLE_CONFIG in run-ansible.sh.

`path: /opt/cirrus-ansible/inventory.yml`

The one managed host is the VM itself, reached through community.docker.nsenter: the
controller container runs with `--pid=host --privileged` and nsenter enters pid 1's
namespaces, so modules run as root with the host's python on the host's filesystem.

`path: /opt/cirrus-ansible/vars/vm-init-files.yml`

The only Terraform-rendered Ansible file that cloud-init writes: the init-files storage account
and the manifest's uploaded path (`vm_init_manifest_blob`). Both playbooks read it. It does not
list the init files, so it stays the same when one is added or removed.

`/opt/cirrus-ansible/site.yml` (not written by cloud-init: run-ansible.sh downloads it)

The first playbook: it installs the init files. Every task runs on the host (see inventory.yml).

- `vm_init_blob_base` is the public-cloud blob endpoint of the init-files storage account, and
  `vm_init_blob_headers` the bearer token and the storage API version, for both downloads.
- The IMDS token task gets a storage access token for the VM's single user-assigned identity,
  which IMDS serves by default, so no client id is needed. It is retried because IMDS can lag
  a few seconds after boot.
- The manifest is downloaded to `/opt/cirrus-ansible/vars/manifest.yml` and loaded from
  `/ansible/vars/manifest.yml`: one file under two paths, because the download runs on the
  host and `include_vars` reads on the controller, where the container mounts that directory
  as `/ansible`.
- The manifest is then checked: every entry has `blob`, `dest` and `mode`, the modes are quoted
  strings, and entries that share a directory agree on its owner, group and mode. Terraform
  checks the template variables in the manifest, not its shape.
- Each file's directory is created with the file's owner and group and its `dir_mode`.
- The downloads use Blob REST with the bearer token, which needs only Storage Blob Data Reader
  on the account. They are retried because the identity's role assignment can take minutes to
  propagate after a from-scratch apply. `no_log` keeps the Authorization header out of the
  output, and the rescue blocks report what failed.

`/opt/cirrus-ansible/stage2/site.yml` (installed by the first playbook, as `ansible_stage2`)

The second playbook: what is specific to this deployment. It reads the vars file and the
manifest the first playbook downloaded. Setup that must come before the stack starts, such as
loading images or creating networks, goes in tasks ahead of its last one.

- The last task starts the stack from `vm_init_final_compose` with
  `community.docker.docker_compose_v2` (`state: present`). That is the module's equivalent of
  `docker compose -f <file> up -d`: it runs `docker compose up --detach` in the file's
  directory, so the project name is the directory name, as with the plain command. It runs on
  the host through nsenter, so it uses the host's docker CLI and compose plugin from the
  `docker.io` and `docker-compose-v2` packages; the module needs compose plugin 2.18.0 or later.

`path: /opt/cirrus/bin/run-ansible.sh`

Before anything else it downloads the playbook, the `ansible_site` blob, to
/opt/cirrus-ansible/site.yml as the VM's managed identity, the same way the playbook downloads
the other init files: a storage token from IMDS (`curl`, read with `jq`), then a Blob REST GET
with the token. The blob path is URL-encoded segment by segment with jq's `@uri`. The download
goes to `site.yml.part` and replaces site.yml only when it completes, so a failed re-run keeps the
last playbook. Token and download are retried together, 20 times 15 s, because IMDS can lag at
boot and the identity's Storage Blob Data Reader assignment can take minutes to propagate after a
from-scratch apply. When the retries run out, the script stops with an error before the image is
built.

Both calls have a time limit (`--connect-timeout 10 --max-time 60`), so a stalled connection
cannot hang the first boot. A timeout is retried like any other failure, and curl names the
cause on stderr. When the retries run out, `fail` ends the script with the error on stderr,
which is `/var/log/cloud-init-output.log` at first boot, and in the journal
(`journalctl -t run-ansible`).

Build the controller image on first use, then run the playbooks against this VM. The build is
retried, 5 times 30 s apart, because it pulls the base image from Docker Hub and installs
Ansible from PyPI, and a brief failure of either would otherwise end the first boot; when the
retries run out, `fail` ends the script with a logged error.

The playbooks are two ansible-playbook runs, each in a new container: site.yml, then
`/opt/cirrus-ansible/stage2/site.yml` (`/ansible/stage2/site.yml` in the container) when that
file exists after the first run. The script removes an earlier copy before the first run, so
the second playbook only runs when the manifest of this run lists it. A failed playbook ends
the script through `fail`, so the second does not run after a failed first.
`--pid=host --privileged` are what the nsenter connection needs to enter the host's
namespaces; the default bridge network is enough for the controller side, since every task
runs in the host's network namespace.

Permissions: everything runs as root, so the files are root-only. cloud-init writes the
Ansible files 0600 and run-ansible.sh 0700; the script runs with `umask 077`, so the playbook it
writes is 0600, and makes `/opt/cirrus-ansible` and `/opt/cirrus/bin` 0700; the first playbook
downloads the manifest 0600 and creates the init files' directories 0700. The init files get
their modes from the manifest: the ACME stores and the second playbook 0600, the compose file
0400. The directory task also sets `/opt/cirrus` itself to 0700, as
the compose file's directory, so reading anything under it, or re-running run-ansible.sh, needs
`sudo`.

Non-root containers: the 0700 directories work because every container that bind-mounts them
runs as root, as Traefik's official image does. A container that runs as a non-root user cannot
use a root-only directory (tusd and mailhog run as non-root users). If such a container
bind-mounts a host directory, the directory and its files must belong to the UID (and GID) the
container runs as, with at least r-x on the directory (0500; 0700 to write) and r on the files
(0400; 0600 to write), or 0750 / 0640 through a shared group. Directories above the mount point
do not matter: the Docker daemon sets up the mount as root. The first playbook installs a file
owned by root unless its manifest entry says otherwise: give the entry an `owner` and a `group`,
each a name or a quoted number, and a `dir_mode` when 0700 is not right for the directory. The
file's directory takes the same owner and group, so entries that share a directory must agree
on the three; the playbook refuses a manifest in which they do not.
`docker run --rm --entrypoint id <image>` shows the UID and GID an image runs as, but
fails if the image has no `id` command; then use `docker image inspect --format
'{{.Config.User}}' <image>`, which works on any image: an empty result means root, and a user
name rather than a number is resolved through the image's `/etc/passwd`. Named volumes are not
affected, and swarm configs and secrets take their own uid, gid and mode in the stack file.

## runcmd

Enable docker at boot and start it now, then run run-ansible.sh: the first playbook installs the
init files and the second starts the compose stack.


## using azcollection

This is an alternative, but the docker container size is 1.6 GB instead of ~100MB, and the build is slow.

```yaml

write_files:
  - path: /opt/cirrus-ansible/image/Dockerfile
    permissions: "0644"
    content: |
      FROM python:3.13-slim
      ENV PIP_NO_CACHE_DIR=1 \
          PIP_DISABLE_PIP_VERSION_CHECK=1 \
          PIP_ROOT_USER_ACTION=ignore
      RUN pip install ansible-core==2.21.5 \
       && ansible-galaxy collection install community.docker:==5.4.0 azure.azcollection:==4.1.0 \
       && pip install -r /root/.ansible/collections/ansible_collections/azure/azcollection/requirements.txt

  - path: /opt/cirrus-ansible/ansible.cfg
    permissions: "0644"
    content: |
      # Settings for the controller container (ANSIBLE_CONFIG in run-ansible.sh).
      [defaults]
      inventory = /ansible/inventory.yml
      # The container's python, for tasks delegated to localhost; the vm host sets its own in
      # inventory.yml.
      interpreter_python = /usr/local/bin/python3
      nocolor = true
      callback_result_format = yaml
      retry_files_enabled = false

  - path: /opt/cirrus-ansible/inventory.yml
    permissions: "0644"
    content: |
      ---
      all:
        hosts:
          vm:
            ansible_connection: community.docker.nsenter
            ansible_python_interpreter: /usr/bin/python3

  - path: /opt/cirrus-ansible/vars/vm-init-files.yml
    permissions: "0644"
    content: |
      ---
      vm_init_storage_account: "${ST_NAME}"
      vm_init_storage_container: "${ST_CON_NAME}"
      vm_init_subscription_id: "${SUB_ID}"
      vm_init_resource_group: "${RG_NAME}"
      vm_init_files:
        compose_file: "${compose_file}"
        acme_gts_staging: "${acme_gts_staging}"
        acme_gts: "${acme_gts}"
        acme_le_staging: "${acme_le_staging}"
        acme_le: "${acme_le}"

  # First-boot configuration of the VM. Every task runs on the host (see inventory.yml) except
  # the blob downloads, which tasks/download-init-file.yml delegates to the container.
  - path: /opt/cirrus-ansible/site.yml
    permissions: "0644"
    content: |
      ---
      - name: Configure the Cirrus Docker VM
        hosts: all
        gather_facts: false
        vars_files:
          - /ansible/vars/vm-init-files.yml
        vars:
          # Bind-mounted from the host at the same path by run-ansible.sh, so downloads made
          # inside the container land on the host.
          vm_init_files_dir: /tmp/vm-init-files
        tasks:
          - name: Create the init files directories
            ansible.builtin.file:
              path: "{{ vm_init_files_dir }}/{{ item }}"
              state: directory
              owner: root
              group: root
              mode: "0755"
            loop: "{{ ([''] + (vm_init_files | dict2items | map(attribute='value') | map('dirname') | list)) | unique }}"

          - name: Download the init files one by one as the VM's managed identity
            ansible.builtin.include_tasks: /ansible/tasks/download-init-file.yml
            loop: "{{ vm_init_files | dict2items }}"
            loop_control:
              loop_var: init_file
              label: "{{ init_file.key }}"

          - name: Report the downloaded init files
            ansible.builtin.debug:
              msg: "{{ item.key }}: {{ vm_init_files_dir }}/{{ item.value }}"
            loop: "{{ vm_init_files | dict2items }}"
            loop_control:
              label: "{{ item.key }}"

  # One init file: download it, then set its mode. azure_rm_storageblob needs the Azure SDK,
  # which is in the controller container and not on the host, so the download is delegated to
  # localhost (the container) and writes through the vm_init_files_dir bind mount; the chmod
  # runs on the host like every other task. Retried: IMDS can lag at boot and the identity's
  # role assignments can take minutes to propagate after a from-scratch apply.
  - path: /opt/cirrus-ansible/tasks/download-init-file.yml
    permissions: "0644"
    content: |
      ---
      - name: "Download {{ init_file.key }}"
        azure.azcollection.azure_rm_storageblob:
          auth_source: msi
          subscription_id: "{{ vm_init_subscription_id }}"
          resource_group: "{{ vm_init_resource_group }}"
          storage_account_name: "{{ vm_init_storage_account }}"
          container: "{{ vm_init_storage_container }}"
          blob: "{{ init_file.value }}"
          dest: "{{ vm_init_files_dir }}/{{ init_file.value }}"
          auth_mode: login
          force: true
        delegate_to: localhost
        register: vm_init_download
        retries: 20
        delay: 15
        until: vm_init_download is succeeded

      - name: "Set the mode of {{ init_file.key }}"
        ansible.builtin.file:
          path: "{{ vm_init_files_dir }}/{{ init_file.value }}"
          owner: root
          group: root
          mode: "0644"

  - path: /opt/cirrus/bin/run-ansible.sh
    permissions: "0755"
    content: |
      #!/usr/bin/env bash
      set -euo pipefail

      dir=/opt/cirrus-ansible
      image=cirrus-ansible:local
      # Where the playbook puts the init files (vm_init_files_dir in site.yml), bind-mounted at
      # the same path so the downloads the container makes land on the host.
      init_files_dir=/tmp/vm-init-files

      if ! docker image inspect "$image" >/dev/null 2>&1; then
        docker build --pull -t "$image" "$dir/image"
      fi

      mkdir -p "$init_files_dir"
      exec docker run --rm --name cirrus-ansible \
        --pid=host --privileged \
        -v "$dir":/ansible:ro \
        -v "$init_files_dir":"$init_files_dir" \
        -e ANSIBLE_CONFIG=/ansible/ansible.cfg \
        "$image" ansible-playbook /ansible/site.yml "$@"
```
