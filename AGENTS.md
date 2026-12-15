# AGENTS.md

This repo is `jrhoward/k3s-ansible`, a fork of [`k3s-io/k3s-ansible`](https://github.com/k3s-io/k3s-ansible) (Ansible collection `k3s.orchestration`). Upstream deliberately stays a vanilla K3s install. This fork adds cluster add-ons (Calico) and bootstrapped services (Argo CD) on top of it.

## The main rule: add files, don't edit upstream ones

Every upstream file stays byte-identical to `upstream/main`, so that syncing with upstream never conflicts. This covers:

- `roles/{prereq,airgap,raspberrypi,k3s_server,k3s_agent,k3s_upgrade}/`
- `playbooks/{site,upgrade,reset,reboot}.yml`
- `tests/*.yml` and `.github/` files that already exist
- `README.md`, `CHANGELOG.md`, `inventory-sample.yml`, `Vagrantfile`, `galaxy.yml`, `ansible.cfg`, `.ansible-lint`, `.yamllint`, `collections/requirements.yml`, `meta/`

Before changing behaviour, check the existing hooks, in this order:

1. **Inventory variables** the roles already read: `server_config_yaml`, `agent_config_yaml`, `extra_server_args`, `extra_agent_args`, `extra_install_envs`, `extra_service_envs`, `extra_manifests`, `registries_config_yaml`.
2. **A new role or playbook** that runs before or after the upstream ones through `import_playbook`.
3. **Overriding an upstream role's defaults** from inventory.

If none of these can do it, stop and ask the user. Don't patch an upstream file on your own initiative. If the user agrees to a change, keep it small and generic enough to offer upstream, and list it under "Upstream deviations" at the end of this file.

To check that the rule held, run `git diff --stat upstream/main...HEAD --diff-filter=MD`. It should list only entries from "Upstream deviations".

## Layout for fork code

The workflow and any later add-ons don't exist yet. Create them as needed, using these names:

```text
roles/addon_calico/             # one role per add-on: defaults/, tasks/, templates/, README.md
roles/addon_longhorn/
roles/addon_argocd/
roles/addon_nvidia/             # host driver and toolkit, per host, not a HelmChart
roles/addon_gvisor/             # runsc runtime per host, plus the gvisor RuntimeClass
roles/addon_kata/               # Kata runtime per host (upstream release), plus the kata RuntimeClass
roles/addon_oidc_discovery/     # anonymous read of the SA issuer discovery paths, per server
roles/addon_audit/              # API audit policy and log file, per server
roles/addon_firewalld/          # starts firewalld before site.yml, opens non-node client ports
roles/addon_cpu_boost/          # CPU boost off per host, via tmpfiles.d (node-1 overheats)
playbooks/addons.yml            # add-ons only, for an existing cluster
playbooks/cluster.yml           # import_playbook site.yml, then addons.yml
playbooks/cluster-reset.yml     # import_playbook reset.yml, then add-on host cleanup
playbooks/os-upgrade.yml        # rolling dnf upgrade or Fedora release upgrade: drain, reboot, uncordon per node
inventory-addons-sample.yml     # sample vars, since inventory-sample.yml is upstream's
tests/addons.yml                # inventory for a new workflow
.github/workflows/addons.yml    # a new workflow; don't edit integration.yml
```

`roles_path` is `./roles`, so new roles are found automatically, and they ship in the collection as `k3s.orchestration.addon_*`. Keep the upstream namespace, because changing it means editing `galaxy.yml`.

Document add-ons in each role's `README.md`, not the top-level one.

## How add-ons are installed

Prefer K3s's own deploy controller: template a `HelmChart` CR or plain manifest into `/var/lib/rancher/k3s/server/manifests/` on the `server` group.

- This needs no new collections and no `helm` or `kubectl` on the control node.
- Name files `addon-<name>.yaml` so they can't collide with K3s's packaged manifests.
- Use directory mode `0700` and file mode `0600`, as `prereq` does.
- That path is correct even with a custom `k3s_server_location`, because `prereq` symlinks it.
- Deleting a file from that directory doesn't delete its resources from the cluster. Removing an add-on needs an explicit delete.
- Pin every chart and image version in role defaults. Never use `latest`.
- Use `extra_manifests` only for static files. It is a plain `copy` with no templating, it runs in `prereq` on every node, and relative paths resolve from the playbook directory.
- For cluster commands and waits, run `k3s kubectl` on a server with `become: true` and `run_once: true`, the way `k3s_server` does.

## Behaviour of the upstream code to design around

- **Admin access is already part of the install.** On a new cluster, `site.yml` merges a `system:admin` kubeconfig into `~/.kube/config` on the control node as context `k3s-ansible`, and makes it current. Don't build a role for this. Set `kubeconfig` for test clusters, or they overwrite the context in the user's real config.
- **`--tags kubeconfig` doesn't refresh it,** despite the README: the tasks that fetch and merge aren't tagged. On an existing cluster, merge `/etc/rancher/k3s/k3s.yaml` by hand.
- **`~/.kube/config.new` stays behind with mode `0644`.** It holds the admin key, so `cluster.yml` deletes it. A plain `site.yml` run doesn't.
- **`site.yml` restarts every K3s server on each run.** Iterate on add-ons with `addons.yml`, not `cluster.yml`.
- **`k3s_server_serial`:** on HA clusters pass `-e k3s_server_serial=1`. It is a play keyword, so inventory values are ignored.
- **`site.yml` finishes with nodes `NotReady` when there's no CNI.** Its checks look at node listing and `EtcdIsVoter`, never `Ready`, so add-on roles must do their own waiting.
- **Upstream role defaults aren't visible to other roles.** `api_port`, `server_group` and `agent_group` live in `roles/*/defaults`, so a new role must define its own or read them from inventory.
- **Facts aren't available when `addons.yml` runs alone.** `prereq` gathers them in `site.yml`. Set `gather_facts: true` and call `ansible.builtin.service_facts` before any firewall logic.
- **`k3s_upgrade` rewrites `config.yaml`** from the same `server_config_yaml`, so keep those settings in inventory rather than editing nodes by hand.

## firewalld

- **Ordering:** `prereq` and `addon_calico` add rules only when firewalld is running, so `addon_firewalld` starts it in a play before `site.yml` in `cluster.yml`.
- **Zones:** `prereq` adds the nodes' `default_ipv4` addresses to `internal` and opens K3s ports there, and adds the pod and service CIDRs to `trusted`. Clients that aren't nodes, such as the workstation on `192.168.8.0/24`, land in the default zone, so their ports (6443) go in `addon_firewalld_ports`.
- **Wi-Fi:** a node whose default route is Wi-Fi gets the wrong address in `internal`. Keep the wired route as default.
- **Ingress:** ServiceLB hostPorts are forwarded to pod IPs in `trusted`, so 80/443 need no INPUT rule.
- **Closing rules:** `prereq` reopens Flannel's ports on every `site.yml` run, so `addon_firewalld_closed` is applied in `addons.yml`, after it. Don't close `ssh` in the default zone: Ansible connects through it.

## Calico

- **Server config has to come from inventory.** The server role runs before any add-on role, so `addon_calico` can't set these, and K3s can't switch CNI on a live cluster. Changing CNI means `reset` and rebuild. Assert these values at the start of the role and fail with a clear message if they're wrong:

  ```yaml
  server_config_yaml: |
    flannel-backend: none
    disable-network-policy: true
    cluster-cidr: 10.42.0.0/16
  ```

- **CIDR:** the Calico IP pool must equal `cluster-cidr`. Calico's own default is `192.168.0.0/16` and K3s's is `10.42.0.0/16`. Derive the pool from `server_config_yaml` rather than setting it twice. `prereq` already reads `cluster-cidr` from there for its firewall rules.
- **Install:** since v3.32 the `tigera-operator` chart doesn't ship CRDs, so they go in first, and the role waits for `installations.operator.tigera.io` to be `Established`. Use the `projectcalico.org.v3` CRDs, as Calico's K3s and Helm docs do, from the release's `manifests/v3_projectcalico_org.yaml`. Don't install them as a `HelmChart`: the release is over Helm's 1 MiB Secret limit. The operator is a `HelmChart` with `spec.bootstrap: true`, because its install job has to run before a CNI exists.
- **Versions:** the role needs K3s v1.36 or later. The operator crashes in v3 CRD mode without `MutatingAdmissionPolicy`, which Kubernetes 1.34 and 1.35 leave off by default, even though Calico's docs list a manifest for them. `inventory-sample.yml` pins an older K3s, so don't copy its `k3s_version`.
- **IP forwarding:** K3s requires it in the CNI config. With the operator, set `calicoNetwork.containerIPForwarding: Enabled`.
- **Encapsulation:** set it explicitly on the IP pool rather than relying on the default. BGP is off for `VXLAN` and on for everything else.
- **Firewall:** `prereq` opens only Flannel's ports. When `manage_firewall` is true and ufw or firewalld is active, `addon_calico` must open what the chosen mode needs: `179/tcp` for BGP, `4789/udp` for VXLAN, and `5473/tcp` for Typha. IP-in-IP isn't supported, because the ufw module can't open IP protocol 4. Follow the ufw and firewalld blocks in `roles/prereq/tasks/main.yml`.
- **CNI paths:** leave them at Calico's defaults, `/etc/cni/net.d` and `/opt/cni/bin`. A previous working K3s and Calico cluster on these nodes used them, so don't set `cni.binDir` or `cni.confDir`.
- **MTU:** leave it on auto-detect. That cluster got `1450` on a 1500 NIC with VXLAN.
- **Stale CNI config:** these files survive `reset.yml`. A leftover `10-calico.conflist` can make a node report `Ready` before Calico runs, so `Ready` alone doesn't prove Calico is up, which is why the role also waits for `tigerastatus/calico`. The file can also chain plugins from the old cluster, such as `istio-cni`.
- **SELinux:** with K3s's `--selinux`, the operator runs as `container_t` and can't read `/var/lib/calico/mtu` unless it's labelled `container_file_t`. Calico then stays `Degraded` while every pod looks healthy. No denial is logged, so check `tigerastatus`, not `ausearch`.
- **NetworkManager:** on hosts that run it, configure it to ignore `cali*` and `vxlan.calico` interfaces.
- **Finish:** wait for all nodes to be `Ready` before the role ends. Everything after it depends on that.
- **Felix settings:** set them in `addon_calico_felix_config`, which the role merges into FelixConfiguration `default` after Calico is up. The chart's `defaultFelixConfiguration` is deprecated. The lab repo's `baseline-deny` `Log` rules rely on `logPrefix` and `logActionRateLimit`.
- **Reset:** `reset.yml` doesn't know about Calico. `cluster-reset.yml` must also clear `/etc/cni/net.d/*calico*`, `/var/lib/calico`, and Calico's interfaces and iptables rules.

## Longhorn

- **Install:** a `HelmChart` with the chart's defaults, after the CNI, in `addons.yml`. The one exception is `persistence.defaultClass: false`: Longhorn is a special case for distributed storage, so `local-path` stays the default class. The K3s docs pin an old `longhorn.yaml`, so check the version against `k3s_version` rather than copying theirs.
- **Hosts:** every node needs `iscsid` running with `iscsi_tcp` loaded. On Fedora, starting `iscsid` also generates `/etc/iscsi/initiatorname.iscsi`.
- **Testing:** a `Bound` PVC or a running pod doesn't prove the data path. Write data, then compare checksums after moving the pod and after a replica rebuild, and treat an empty checksum as a failure.
- **SELinux:** Fedora 44 with `--selinux` needed no workaround. Only add the `iscsid_t` `dac_override` policy from Longhorn's KB if the denial actually appears.

## Argo CD

- **Ordering:** run it after Calico, in `addons.yml`, so pods have a network.
- **Install:** use the `argo-cd` chart through a `HelmChart`, with `targetNamespace: argocd` and `createNamespace: true`. Its release fits Helm's limit, so its CRDs stay in the chart.
- **Versions:** the chart version isn't the Argo CD version: chart `10.18.0` is v3.6.1. Avoid brand-new minor releases for a bootstrap tool.
- **Root app and values:** these come from files on the control node (`addon_argocd_root_app_file`, `addon_argocd_values_file`), so the GitOps repo stays the one source. Don't template them in this repo. The root app auto-syncs (no prune, no selfHeal), so merging to the GitOps repo's main is the release, and applying it on a new cluster starts everything in `apps/installed/`. Apply it after Argo CD is `Available`, which also means its CRDs exist.
- **Ownership boundary:** Ansible owns the nodes, K3s, Calico, Argo CD and one root `Application`. Argo CD owns everything else. Don't add workloads to this repo, and don't have Argo CD manage what the `HelmChart` CRs manage.
- **Secrets:** repo credentials come from a local key file or ansible-vault, never from a committed file. They're written as an `argocd.argoproj.io/secret-type: repository` Secret over stdin, so they don't land in the manifests directory, and any task handling them uses `no_log: true`.
- **Ingress:** if Argo CD will manage ingress or the load balancer, disable Traefik or ServiceLB with `disable:` in `server_config_yaml`.

## NVIDIA

- **Scope:** `addon_nvidia` is a host role, enabled per host on GPU nodes. It runs in its own `serial: 1` play at the end of `addons.yml`, so nodes reboot one at a time. The GPU Operator and device plugin belong to Argo CD, with the operator's driver and toolkit turned off.
- **Unpinned on purpose:** the user wants the whole host upgraded on each run, so the role runs `dnf upgrade '*'` and reboots for a new driver or kernel. Don't add versionlock or pins.
- **Partial kernels:** `akmod-nvidia` pulls `kernel-devel-matched` for the newest kernel, which brings only `kernel-core` and `kernel-modules-core`. grubby makes that kernel the default, and it boots without `kernel-modules`, which holds most NIC drivers. node-3 came up with no network. The full upgrade installs the `kernel` package, which fixes it. Upgrading only `kernel` by name isn't enough, because `kernel-devel` stays behind and `akmods` fails.
- **Branches:** Maxwell, Pascal and Volta GPUs need `addon_nvidia_driver_branch: 580xx`, and CUDA 12 images.
- **Runtime:** K3s adds the `nvidia` runtime to containerd when it finds `nvidia-container-runtime` at startup, and ships the `nvidia` RuntimeClass. Don't run `nvidia-ctk runtime configure`.
- **SELinux:** a GPU pod ran under enforcing with `--selinux` and no boolean or policy change.
- **Falco false positive:** at GPU-pod start `nvidia-ctk` runs `ldconfig` through runc's memfd self-clone (its CVE-2019-5736 hardening), which trips Falco's Critical "Fileless execution via memfd_create" rule on every restart. The lab repo's Falco values (`values/falco/values.yaml`, `memfd.yaml`) scope an exception to that exact `proc.exepath` (`memfd:runc_cloned:ldconfig`) and parent (`nvidia-ctk`), so other memfd execs still alert. It's benign, not an escape.
- **Falco false positive (dnf):** Fedora's `dnf5 makecache` timer truncates its own rotated log `/var/log/dnf5.log*` on the host, tripping Falco's "Clear Log Activities" rule. The lab repo's Falco values (`values/falco/values.yaml`, `clearlog.yaml`) append only `dnf5` clearing its own log to the `allowed_clear_log_files` macro, so any other log truncation still alerts. Host maintenance, not tampering.

## gVisor

- **Install:** gVisor isn't packaged for Fedora, so `addon_gvisor` downloads the release tarball, checks it against the release's `SHA256SUMS`, and installs `runsc` and `containerd-shim-runsc-v1` to `/usr/local/bin`.
- **Runtime:** K3s doesn't detect `runsc` the way it detects `nvidia` or `crun`, but its containerd config imports `config-v3.toml.d/*.toml`. The role adds a drop-in there rather than overriding `config.toml.tmpl`, then restarts K3s. It runs in its own `serial: 1` play.
- **Cgroups:** K3s's kubelet uses the systemd cgroup driver, so `runsc.toml` sets `systemd-cgroup`.
- **SELinux:** `runsc` rejects any spec with a process SELinux label, and K3s's `--selinux` gives every container one. There's no flag to allow it (google/gvisor#511). The shim calls `runsc-strip-selinux` through `binary_name` in `runsc.toml`, which removes `selinuxLabel` from the spec and then runs `runsc`. Sandbox processes therefore run as `container_runtime_t`, not `container_t`. The user chose this over Kata or turning off `--selinux`, so SELinux still confines every other pod. Don't remove the wrapper while K3s runs with `--selinux`.
- **No custom SELinux policy:** confining `runsc` with a policy module of its own is out of scope, because the user won't maintain one. A `container_runtime_t` process can read `/etc/shadow` and write to `/root`, so gVisor's own isolation is the only barrier for these pods. Keep pods that need SELinux confinement on runc.
- **No Falco inside sandboxes:** Falco dropped its gVisor engine in 0.44, so nothing can read gVisor's own syscall stream (`pod-init-config`), and this role doesn't set one up. Falco's eBPF driver still sees the sentry and gofer as host processes, so an escape shows up once it makes host syscalls, but activity that stays inside a sandbox doesn't. gVisor's systrap ptraces on every sandbox start, so the lab repo's Falco values allow ptrace from `gvisor_sentry`. Don't propose an old Falco for the gVisor engine.
- **Install path:** the tarball also has `gvisor-bin/`, which `runsc` runs its sentry from, so unpack all of it. The shim matches Fedora's `/usr/local/bin/containerd.*` rule and is labelled `container_runtime_exec_t`. Tested with no AVC denials.

## Kata

- **Install:** use the upstream `kata-static` release, not Fedora's `kata-containers` package. Fedora's package builds the guest from the host kernel with dracut. On Fedora 44 it needed `dbus-daemon`, left `libseccomp` out of the guest (so `kata-agent` exited 127 and the VM powered off, which shows up as "timed out connecting to vsock"), and its builder unit is `WantedBy=kubelet.service`, which K3s doesn't have. Even with those fixed, sandboxes stalled at `update_interface`. The release has no checksum file, so `addon_kata_sha256` comes from GitHub's asset digest.
- **Runtime:** it's the release's Rust shim, `/opt/kata/runtime-rs/bin/containerd-shim-kata-v2`, with the release's default QEMU config. K3s doesn't detect Kata, so the role adds a `config-v3.toml.d` drop-in, as `addon_gvisor` does. Don't set `pod_annotations` on it: pods would then be able to change hypervisor settings.
- **SELinux:** QEMU and virtiofsd run as `container_kvm_t` with per-pod MCS categories, with no relabelling or policy module. The one AVC, `io_uring` `{ create }` from QEMU, isn't fatal. Kata is the sandbox option that keeps SELinux confinement, unlike gVisor's `runsc-strip-selinux`.
- **KVM:** node-2, node-3 and node-4 have VT-x. node-1 (Ryzen 3600) has SVM off in the BIOS: there's no `svm` flag, and `modprobe kvm_amd` returns "Operation not supported". The role fails there with a message. Because of `serial: 1`, that failure also stops the play for any host after it in the run.
- **Scheduling:** the RuntimeClass has a `katacontainers.io/kata-runtime=true` node selector and a pod overhead of `250m`/`160Mi`. Each VM gets 1 vCPU and 2 GiB of guest memory by default.
- **Falco:** starting a Kata pod raises no Falco alerts. No escape rule covers Kata yet.

## Conventions

- Prefix new variables with the role name, for example `addon_calico_version`. Upstream's unprefixed variables are legacy, marked with `# noqa var-naming[no-role-prefix]`. Don't copy that in new roles.
- Use FQCN modules (`ansible.builtin.*`), and give every task a `name`.
- Start YAML files with `---`, use only `true`/`false` for booleans, and quote file modes (`"0600"`). `.yamllint` forbids octal values.
- Make tasks idempotent and set `changed_when` on commands. Waits use `until`/`retries`/`delay` with `changed_when: false`.
- Keep check mode working: guard tasks that can't run in it with `when: not ansible_check_mode`.
- Each add-on has an enable flag, for example `addon_calico_enabled`, defaulting to `false` so that `cluster.yml` on a vanilla inventory matches `site.yml`.
- Don't add collection dependencies. That would mean editing `galaxy.yml` and `collections/requirements.yml`.
- Airgap isn't supported for add-ons yet, because `HelmChart` pulls from the network. Raise it with the user if an airgapped cluster needs add-ons.
- Pin actions by commit SHA in new workflows, as the existing ones do.

## Commands

```bash
# Tooling, same as CI. Not installed by default on this machine.
pip install ansible ansible-lint yamllint netaddr
ansible-galaxy collection install -r collections/requirements.yml

# Required before calling a change done
yamllint .
ansible-lint

# Run
ansible-playbook playbooks/cluster.yml -i inventory.yml   # new cluster
ansible-playbook playbooks/addons.yml -i inventory.yml    # add-ons only
```

`inventory.yml` is gitignored, so it can hold real hosts. Vault-encrypt any secrets in it anyway.

`tests/*.yml` are inventories for CI's privileged Docker nodes, not unit tests. They can check install order and role logic for Calico, if you run `mount --make-rshared /` in each container first, but not real networking: test that on real nodes. For Vagrant, use a separate file through `VAGRANT_VAGRANTFILE` instead of editing `Vagrantfile`, whose `extra_vars` are hardcoded.

Don't run playbooks against a real inventory without being asked, especially `reset.yml` or `cluster-reset.yml`, which destroy the cluster.

## Syncing and git

Upstream isn't configured as a remote yet:

```bash
git remote add upstream https://github.com/k3s-io/k3s-ansible.git
git fetch upstream
git merge upstream/main   # merge, don't rebase: main is published
```

After a sync, re-read the "Behaviour of the upstream code" section against what changed.

By default this fork only pulls from upstream. All commits, branches and PRs go to `jrhoward/k3s-ansible`. The user may contribute back later, but don't open PRs or issues on `k3s-io/k3s-ansible`, or push to the `upstream` remote, without their explicit instruction.

Pass the repo explicitly when opening a PR, because `gh` can default to the parent repo: `gh pr create --repo jrhoward/k3s-ansible`.

## Upstream deviations

None.
