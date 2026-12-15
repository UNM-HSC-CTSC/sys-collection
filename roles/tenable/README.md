# ctsc.sys.tenable

Installs the [Tenable Nessus Agent](https://docs.tenable.com/nessus-agent/)
on Ubuntu and links it to a Tenable server (Tenable Vulnerability Management
by default). The `.deb` is downloaded from
[Tenable's downloads API](https://www.tenable.com/downloads/nessus-agents)
and installed only if the agent isn't already present, the `nessusagent`
service is enabled/started, and the agent is linked with
`nessuscli agent link` unless it is already linked to `tenable_server`. An
agent linked to a different server is unlinked first.

Once linked, the agent updates itself from the server, so this role doesn't
upgrade it. `tenable_groups` is only applied at link time; move an
already-linked agent between groups from the server instead.

To check an agent by hand:

```shell
systemctl status nessusagent
sudo /opt/nessus_agent/sbin/nessuscli agent status
```

## Variables

| Variable                 | Default                                                 | Description                                                                     |
| ------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `tenable_link`           | `true`                                                  | Link the agent after installing it. Set to `false` to only install it.          |
| `tenable_server`         | `sensor.cloud.tenable.com:443`                          | Server the agent links to, as `host:port`.                                      |
| `tenable_license_key`    | _(none, required)_                                      | Agent linking key. Required when `tenable_link` is true. Store it in vault.     |
| `tenable_groups`         | `[Default]`                                             | Agent groups to join when linking. Each must already exist on the server.       |
| `tenable_agent_deb_url`  | latest `ubuntu1604_amd64` / `ubuntu1804_aarch64` `.deb` | Nessus Agent package download URL. Override to pin a version or use a mirror.   |
| `tenable_agent_deb_dest` | `/tmp/NessusAgent.deb`                                  | Local path the package is downloaded to before installing (removed afterwards). |

## Example

```yaml
- hosts: all
  become: true
  roles:
    - role: ctsc.sys.tenable
      vars:
        tenable_license_key: "{{ vault_tenable_license_key }}"
        tenable_groups:
          - Default
          - Linux
```

## Testing

The molecule scenario sets `tenable_link: false`, so it installs the agent and
checks the service but never links it. This is intentional: the tests
shouldn't need a real linking key, or register throwaway agents with a
Tenable account. Linking is only exercised when the role runs against a real
host.

```shell
molecule test -s tenable
```
