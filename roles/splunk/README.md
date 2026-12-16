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
- splunkd runs under a native systemd unit (`SplunkForwarder.service`) by
  default instead of a SysV init script; see `splunk_systemd_managed`.

The forwarder itself is free and needs no license key. What it collects and
where it sends it come from the deployment server, so on a host that can't
reach `splunk_deployment_server` the forwarder runs but forwards nothing.

Versions: if the forwarder isn't installed, or an older version is, the role
installs or upgrades to `splunk_forwarder_version`. If a newer version is
installed it fails rather than downgrade. After it runs, it checks that
`splunk version` reports `splunk_forwarder_version`.

To check a forwarder by hand:

```shell
systemctl status SplunkForwarder
sudo /opt/splunkforwarder/bin/splunk version
sudo /opt/splunkforwarder/bin/splunk show deploy-poll -auth admin:<password>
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
| `splunk_systemd_managed`    | `true`                                       | Use a systemd unit (`SplunkForwarder`) rather than an init script (`splunk`). First install only. |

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
deployment server or gets pushed a real `outputs.conf`. It checks the install, service, version,
config and admin password, but not that data is forwarded. It downloads the
forwarder from `download.splunk.com`.

```shell
molecule test -s splunk
```
