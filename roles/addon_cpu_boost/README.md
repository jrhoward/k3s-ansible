# addon_cpu_boost

Turns CPU boost off on a host, so it runs at most at its base clock. That keeps
a host that overheats under sustained load cooler, for a small loss of peak
single-thread speed.

node-1 (Ryzen 5 3600) reached 95 °C within four minutes of long-context vLLM
load with boost on, and has hung from heat. With boost off it peaked at 80–81 °C
on the same load, and vLLM's decode speed didn't drop.

## Usage

Set it per host:

```yaml
node-1:
  addon_cpu_boost_enabled: true
```

```bash
ansible-playbook playbooks/addons.yml -i inventory.yml --tags cpu_boost
```

## What it does

1. Fails if `/sys/devices/system/cpu/cpufreq/boost` is missing. That file comes
   from the CPU frequency driver, such as `amd-pstate-epp` or `acpi-cpufreq`.
2. Writes `/etc/tmpfiles.d/addon-cpu-boost.conf`, which `systemd-tmpfiles` applies
   at every boot.
3. Applies it straight away if the file changed. No reboot is needed.

## Undo

Delete `/etc/tmpfiles.d/addon-cpu-boost.conf`, then run
`echo 1 > /sys/devices/system/cpu/cpufreq/boost` or reboot.
