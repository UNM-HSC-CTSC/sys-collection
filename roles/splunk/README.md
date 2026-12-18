# ctsc.sys.splunk

Installs the [Splunk Universal Forwarder](https://docs.splunk.com/Documentation/Forwarder)
on Ubuntu and points it at a deployment server:

- The `.tgz` is downloaded from Splunk (or a mirror) with TLS verified, and
  optionally checked against `splunk_forwarder_checksum`.
- The admin password comes from `splunk_admin_password` and is seeded through
  `user-seed.conf` (consumed and deleted by Splunk on first start), so it
  never appears on the command line.
- The deployment server is written to
  `etc/system/local/deploymentclient.conf` (the same file `splunk set
  deploy-poll` writes), so changing `splunk_deployment_server` later updates it
  and restarts the forwarder.
- splunkd runs as a dedicated non-root user and group (`splunkfwd` by
  default; see `splunk_user` / `splunk_group`), per Splunk's
  [least-privileged user](https://help.splunk.com/en/splunk-cloud-platform/forward-and-process-data/universal-forwarder-manual/10.6/install-the-universal-forwarder/install-a-nix-universal-forwarder)
  guidance, and owns `/opt/splunkforwarder`. The user and group are created
  if missing; existing ones are used as they are. Splunk's unit grants it
  `CAP_DAC_READ_SEARCH`, so it can still read any file on the host (e.g.
  logs under `/var/log`) without being root. An install that runs as another
  account (e.g. root, from an earlier version of this role) is moved over.
- splunkd runs under a native systemd unit (`SplunkForwarder.service`) by
  default instead of a SysV init script; see `splunk_systemd_managed`.

The forwarder itself is free and needs no license key. What it collects and
where it sends it come from the deployment server, so on a host that can't
reach `splunk_deployment_server` the forwarder runs but forwards nothing.

Versions: if the forwarder isn't installed, or an older version is, the role
installs or upgrades to `splunk_forwarder_version`. If a newer version is
installed it fails rather than downgrade. After it runs, it checks that
`splunk version` reports `splunk_forwarder_version`.

Run the `splunk` CLI as the forwarder's user (`sudo -u splunkfwd …`), not as
root, and start/stop it with `systemctl`. The forwarder's user owns
`/opt/splunkforwarder`, including `bin/` (Splunk requires this: splunkd won't
start without write access there, and Splunk chowns the whole tree back on
every start), so it can change any program in it. Running those programs as
root would let a compromised forwarder, or anything the deployment server
pushes to it, become root. The role itself only runs `splunk` as root for
`enable`/`disable boot-start` while installing, upgrading or changing
`splunk_user`/`splunk_group`. With `splunk_systemd_managed: false`, the init
script runs `splunk` as root at every boot, so prefer the systemd default.
It also has no way to set splunkd's group: splunkd runs with `splunk_user`'s
primary group, so if `splunk_user` already exists its primary group must be
`splunk_group`, and the role fails before changing anything if it isn't.

To check a forwarder by hand:

```shell
systemctl status SplunkForwarder
sudo -u splunkfwd /opt/splunkforwarder/bin/splunk version
sudo -u splunkfwd /opt/splunkforwarder/bin/splunk show deploy-poll -auth admin:<password>
sudo tail /opt/splunkforwarder/var/log/splunk/splunkd.log  # look for DC:PhonehomeThread / DeploymentClient
```

## Variables

| Variable                    | Default                                      | Description                                                                                       |
| --------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `splunk_admin_password`     | _(none, required)_                           | Local `admin` password (min. 8 characters), set on first install only. Store it in vault.         |
| `splunk_forwarder_version`  | `10.0.9`                                     | Version to install/upgrade to.                                                                    |
| `splunk_forwarder_build`    | `580016365a30`                               | Build hash for that version, as in Splunk's download filenames.                                   |
| `splunk_forwarder_url`      | Splunk's `linux-amd64.tgz` for that version  | `.tgz` download URL. Override to use a mirror or another architecture.                             |
| `splunk_forwarder_checksum` | `""`                                         | Optional `get_url` checksum, e.g. `sha512:<digest>`. Empty skips the check.                       |
| `splunk_forwarder_tgz_dest` | `/tmp/splunkforwarder.tgz`                   | Local path the `.tgz` is downloaded to before extracting (removed afterwards).                    |
| `splunk_deployment_server`  | _(none, required)_                           | Deployment server to poll, as `host:port`.                                                        |
| `splunk_user`               | `splunkfwd`                                  | User splunkd runs as and that owns `/opt/splunkforwarder`. Created if missing.                    |
| `splunk_group`              | `splunkfwd`                                  | Group splunkd runs as and that owns `/opt/splunkforwarder`. Created if missing.                   |
| `splunk_systemd_managed`    | `true`                                       | Use a systemd unit (`SplunkForwarder`) rather than an init script (`splunk`), which runs `splunk` as root at boot. |

## Example

```yaml
- hosts: all
  become: true
  roles:
    - role: ctsc.sys.splunk
      vars:
        splunk_admin_password: "{{ vault_splunk_admin_password }}"
        splunk_deployment_server: deploy.example.com:8089
```

## Testing

The molecule scenario sets `splunk_deployment_server` to `deploy.invalid:8089`
(a reserved name that never resolves), so it never registers with a real
deployment server or gets pushed a real `outputs.conf`. Its platforms start
from different states:

- `ubuntu2204`, `ubuntu2404`: a fresh install with the defaults.
- `ubuntu2404-initd`: an existing `svcsplunk` user with its own home and
  shell, custom `splunk_user`/`splunk_group`, and the init script. It also
  checks that the role refuses a `splunk_group` that isn't that user's primary
  group, before changing anything.
- `ubuntu2204-upgrade`: a root-owned 9.4.3 install, as the role left hosts
  before splunkd ran as a non-root user, which converge moves to `splunkfwd`
  and upgrades in the same run.

The side effect switches every host to the other service manager, checks
it and switches back. Each check covers the service and boot-start setup,
version, config, admin password, ownership of `/opt/splunkforwarder` and the
account splunkd runs as, but not that data is forwarded. It downloads the
forwarders from `download.splunk.com`.

```shell
molecule test -s splunk
```
