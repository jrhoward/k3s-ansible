# addon_firewalld

Starts and enables firewalld, then opens `addon_firewalld_ports` in the default zone. The K3s and Calico rules come from `prereq` and `addon_calico`, which add them only when firewalld is already running, so this role runs in `cluster.yml` before `site.yml`.

## Usage

```yaml
k3s_cluster:
  vars:
    manage_firewall: true
    addon_firewalld_enabled: true
```

```bash
ansible-playbook playbooks/cluster.yml -i inventory.yml
```

`addons.yml` alone doesn't start firewalld or add the `prereq` rules. It only removes `addon_firewalld_closed` and adds `addon_firewalld_opened`.

## Zones

| Zone | Sources | Opened by |
|---|---|---|
| `internal` | each node's `default_ipv4` address | `prereq`: 6443, 10250, 5001, 8472, 51820-51821 (and 2379-2381 on HA). `addon_calico`: 4789, 5473 (179 with BGP) |
| `trusted` | `cluster-cidr`, `service-cidr` | `prereq` |
| default (`FedoraServer` on Fedora Server) | everyone else | this role: `addon_firewalld_ports` |

`addon_firewalld_opened` can add rules to any of these zones.

`prereq` keys `internal` on `default_ipv4`. If a node's default route is Wi-Fi, its wired address isn't added and traffic between nodes is dropped.

Traefik's ServiceLB hostPorts (80/443) are DNAT'd to a pod IP and forwarded into `trusted`, so they need no port in the default zone.

## Variables

| Name | Default | Description |
|---|---|---|
| `addon_firewalld_enabled` | `false` | Run the role. Needs `manage_firewall: true`. |
| `addon_firewalld_ports` | `["6443/tcp"]` | `port/proto` entries to open in the default zone. |
| `addon_firewalld_closed` | `[]` | Rules to remove, each `{zone, service}` or `{zone, port}`, with no `zone` meaning the default zone. `addons.yml` removes them, after `site.yml`, because `prereq` adds its ports back on every run. A plain `site.yml` run reopens the Flannel ports until the next `addons.yml`. |
| `addon_firewalld_opened` | `[]` | Rules to add, each `{zone, service}` or `{zone, port}`, with no `zone` meaning the default zone. `addons.yml` adds them, after `site.yml`. |

To close Fedora's zone defaults and the Flannel ports, which Calico doesn't use, while keeping SSH from the default zone:

```yaml
addon_firewalld_closed:
  - {zone: internal, service: ssh}
  - {zone: internal, service: mdns}
  - {zone: internal, service: samba-client}
  - {zone: internal, service: dhcpv6-client}
  - {zone: internal, port: 8472/udp}
  - {zone: internal, port: 51820/udp}
  - {zone: internal, port: 51821/udp}
  - {service: cockpit}
```

To open a port between nodes that `prereq` doesn't, such as node-exporter's, which a metrics server on another node scrapes from that node's address:

```yaml
addon_firewalld_opened:
  - {zone: internal, port: 9100/tcp}
```

To apply only the firewalld rules on a running cluster, without the other add-ons:

```bash
ansible-playbook playbooks/addons.yml -i inventory.yml --tags firewalld
```

## Rollout and rollback

Turning it on for a running cluster drops cross-node traffic until `addon_calico` opens VXLAN and Typha, which takes about as long as `site.yml`. To roll back:

```bash
ansible k3s_cluster -i inventory.yml -b -m ansible.builtin.systemd_service -a 'name=firewalld state=stopped enabled=false'
```

The permanent rules stay, and do nothing while firewalld is stopped.
