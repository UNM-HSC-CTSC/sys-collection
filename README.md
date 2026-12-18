# Ansible Collection - ctsc.sys

Host-agnostic Ansible roles for use with CTSC infrastructure (servers, VMs, etc).

Please note that these roles have only been tested on Ubuntu 22 and Ubuntu 24.

## Roles

| Role                                               | Description                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------- |
| [`certbot`](roles/certbot)                         | Register TLS certificates and setup renewals using an ACME account with Certbot |
| [`conda`](roles/conda)                             | Install a system-wide Miniconda for a multi-user environment                    |
| [`docker`](roles/docker)                           | Install Docker Engine and (optionally) fix ufw for containers                   |
| [`fail2ban`](roles/fail2ban)                       | Install and enable fail2ban with distro defaults                                |
| [`splunk`](roles/splunk)                           | Install the Splunk Universal Forwarder and point it at a deployment server      |
| [`tenable`](roles/tenable)                         | Install the Tenable Nessus Agent and link it to a Tenable server                |
| [`ufw`](roles/ufw)                                 | Install UFW and apply an allowlist                                              |
| [`unattended_upgrades`](roles/unattended_upgrades) | Configure unattended-upgrades and periodic APT timers                           |
| [`xrdp`](roles/xrdp)                               | Install Xfce and xrdp for remote desktop access                                 |

## Using this collection from another repo

```yaml
# requirements.yml
collections:
  - name: https://github.com/UNM-HSC-CTSC/sys-collection.git
    type: git
    version: main
```

```shell
ansible-galaxy collection install -r requirements.yml
# or if already installed
ansible-galaxy collection install -r requirements.yml --force
```

```yaml
# a playbook
- hosts: all
  become: true
  roles:
    - role: ctsc.sys.fail2ban
    - role: ctsc.sys.ufw
      vars:
        ufw_allow_rules: "{{ my_hosts_allow_rules }}"
    - role: ctsc.sys.unattended_upgrades
      vars:
        unattended_upgrades_package_blacklist_content: "{{ my_hosts_blacklist }}"
```

## Development

```shell
uv venv && source .venv/bin/activate
uv pip sync requirements.txt
ansible-galaxy collection install -r requirements.yml 
# if using docker in a rootless context
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock
```

(any other `requirements.txt`-compatible tool works too, e.g. `pip install -r requirements.txt`)

Then, from the repo root:

```shell
molecule test -s certbot
molecule test -s conda
molecule test -s docker
molecule test -s fail2ban
molecule test -s splunk
molecule test -s tenable
molecule test -s ufw
molecule test -s unattended_upgrades
molecule test -s xrdp
ansible-lint
yamllint .
```

Each role gets its own scenario under `extensions/molecule/<role_name>/`.
Scenarios share a single base image, `extensions/molecule/Dockerfile`, which
each scenario's `molecule.yml` points to via `dockerfile: ../Dockerfile` —
add packages there only if a new scenario actually needs them. Every
scenario builds that Dockerfile twice, once per platform entry, passing
`UBUNTU_VERSION` (`22.04` / `24.04`) as a docker build arg, so a single
`molecule test -s <role_name>` verifies the role against both supported
Ubuntu releases.
