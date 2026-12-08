# addon_smartd

Sends smartd's disk warnings to Apprise, so a failing SMART health check, pending or offline-uncorrectable sectors, or a rising error count notify you, not only the journal.

The role does three things:
- installs `smartmontools`;
- installs `/usr/local/libexec/smartd-apprise`;
- changes the `-M exec` target on Fedora's `DEVICESCAN` line in `/etc/smartmontools/smartd.conf` to that script, then restarts smartd.

smartd's own checks and schedule stay as they are.

## Usage

```yaml
k3s_cluster:
  vars:
    addon_smartd_enabled: true
    addon_smartd_apprise_url: http://10.43.110.44:8000/notify
```

```bash
ansible-playbook playbooks/addons.yml -i inventory.yml --tags smartd
```

## Variables

| Name | Default | Description |
|---|---|---|
| `addon_smartd_enabled` | `false` | Run the role. |
| `addon_smartd_apprise_url` | `""` | Apprise's stateless `/notify` endpoint, as hosts reach it. |

The URL uses the Service's ClusterIP, because hosts can't resolve cluster DNS. Pin that IP in the Service so a re-create can't change it.

## Notes

- **How often it alerts:** smartd's default `-M` behaviour applies, so it sends once per problem type per device. It logs the warning on every check, every 30 minutes on Fedora, so the journal and VictoriaLogs keep the full history.
- **Network:** the script runs on the host. Traffic to a pod on another node arrives from that node's Calico VXLAN tunnel address, not its node IP. Apprise's ingress policy has to allow those addresses.
- **SELinux:** on Fedora, smartd runs as `unconfined_service_t`, so the script can reach the network with no policy change.
- **Failure:** if the post fails, the script logs `smartd-apprise` to the journal.

## Test

This sends a real notification:

```bash
sudo env SMARTD_DEVICE=/dev/test SMARTD_MESSAGE="test from $(hostname -s)" /usr/local/libexec/smartd-apprise
```
