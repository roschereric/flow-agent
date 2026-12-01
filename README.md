<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/wordmark-on-dark.svg">
    <img alt="flow-agent" src="assets/brand/wordmark.svg" width="282" height="48">
  </picture>
</p>

# flow-agent

A lightweight flow exporter for Linux servers. It watches the host's own network traffic, summarizes it into one
record per conversation (client → server) and exports the records over UDP, as **IPFIX**, **NetFlow v9** or
**sFlow**, to any flow collector.

**Current version: 0.6.0** · [package](releases/0.6.0/) · [user guide (EN)](docs/user-guide-0.6.0_en.html) ·
[guía de usuario (ES)](docs/user-guide-0.6.0_es.html) · [operations reference for automation](docs/OPERATIONS.md) ·
[Apache-2.0](LICENSE)

Website: [roschereric.github.io/flow-agent](https://roschereric.github.io/flow-agent/), in English and in Spanish
([sitio en español](https://roschereric.github.io/flow-agent/site/es/)).

## Why it exists

Flow-based visibility and segmentation tools usually get their data from an agent on each server, or from the
network devices that export flows. Some servers can take neither:

- the usual agent **cannot be installed**: old kernels and C libraries, no modern TLS, or a platform vendor that has
  to approve every package added to the system;
- the switches and routers that export flows **cannot see** the segment where those servers live.

The result is a blind spot exactly where visibility matters most. flow-agent fills it by generating the flows
**from the server itself**, with the smallest possible footprint, and sending them to the collector you already
have.

## Principles

In this order, without exception:

1. **Harmless.** It only observes: it never filters, changes or delays traffic, and it never changes the system
   (no kernel modules, sysctl, firewall rules, interfaces or users). The only exception is off by default and
   needs an explicit operator command: turning on connection accounting so conntrack has byte counts.
2. **Stable.** Hard CPU budget, bounded flow table and memory, automatic degradation under load, bounded and
   rotating logs. When it cannot keep up it drops in its own queue, never in the traffic path.
3. **Portable.** One static binary per architecture (x86_64 and aarch64, about 0.7 MB). No interpreter, no
   library, nothing to install besides the package. One process, one thread.
4. **Small.** About 0.8 MB of resident memory at rest, well under 0.1 % of one core with the default sources.

## What it does

| | |
|---|---|
| **Sources** | `sockets` (established TCP connections), `conntrack` (the kernel's connection table), `packets` (packet headers through a kernel-side filter, opt-in), `ebpf` (per-flow counters in the kernel on the agent's own socket, opt-in, experimental). The default `sockets,conntrack` copies no traffic. |
| **Records** | One per conversation, always client → server (the service port is the destination port), aggregated by client, server, service port and protocol. TCP, UDP and ICMP (type and code in the destination port), plus multicast and broadcast; each can be turned off. |
| **Formats** | IPFIX (default, absolute millisecond timestamps, fixed templates with standard IANA elements only), NetFlow v9, sFlow v5. |
| **Exporters** | Up to 4 collectors at once, each with its own address, port, format, source address and options (`exporter.<name>.*`). |
| **Optional** | Input/output interface index (`ifindex`), presence records, packet sampling in the kernel (`capture.sampling`, off by default): only TCP data packets are drawn 1 in N, so no conversation is lost, and IPFIX and NetFlow v9 carry a sampler table in an options template, as the standard defines. |
| **Signed updates** | The console accepts only packages signed with a key it trusts, and can look for and download new versions from `releases/` here or from a mirror, directly or only through a proxy. Keys can be revoked through a signed list. Nothing happens without an operator command. |
| **Startup checks** | What works on this host, which source address reaches each collector, what to do when something is missing. |
| **Operator console** | `flow-agent-tui`, in English or Spanish: status, configuration (including exporters), troubleshooting, inventory and in-place upgrade. |
| **Installer** | `install.sh`: install, upgrade (configuration kept byte for byte), status and clean uninstall, with checksum verification and a machine-readable verdict line. systemd or SysV (chkconfig, insserv, update-rc.d). |

When a collector is down, flows are **not** held back: UDP gives no acknowledgement, so every export cycle the
table is emptied and sent to every exporter, the way a switch exports. The evidence of an outage is in the log:
one statistics line per exporter per interval (`log.stats_interval = 600` gives one every 10 minutes).

## Tested on

Kernels 2.6.32 to 6.8 in virtual machines: SLES 11 SP3 and SP4 (kernel 3.0, SysV), CentOS 6 and 7, openEuler
20.03, 22.03 and 24.03 (including aarch64 with 64 KB pages), openSUSE Leap 15, Rocky 9, Ubuntu 14.04 to 24.04,
Debian 9 and 12. Not yet verified on physical production hosts, nor end to end with IPv6. The user guide lists what
was and was not tested.

## Quick start

As root, on the server. Unpack in `/opt`, not in `/tmp`, `/var` or `/home`: hardened hosts mount those `noexec`.

```
tar -xzf flow-agent-0.6.0.tar.gz -C /opt && cd /opt/flow-agent-0.6.0
sha256sum -c SHA256SUMS

./install.sh --check                                   # read-only: what works here; sends nothing
./flow-agent-$(uname -m) probe --seconds 60            # prints the flows it would export; exports nothing
./install.sh --install --collector 192.0.2.10:4739     # installs, checks, starts; prints the verdict
./install.sh --status                                  # service state, status file, last log lines
./install.sh --status | grep '^FLOW-AGENT-INVENTORY'   # then register the host in the central console (below)
/opt/flow-agent/flow-agent-tui                         # operator console

/opt/flow-agent/install.sh --uninstall                 # stops and removes everything; works after the package is deleted
```

The last line of every `install.sh` run is machine-readable:

```
FLOW-AGENT-RESULT action=install init=systemd arch=x86_64 state=running rc=0 collector=ok
```

**Then register the host in the central console. This step is mandatory.** Some visibility or microsegmentation
consoles behind the collector record only the flows of IP addresses that already exist in their inventory of hosts
("workloads", managed or not): the flows of a host that is not registered reach the collector, but that console drops
them or does not show them, and flows sent before the registration may never appear. Register the host there as an
unmanaged workload (a host without an agent of its own, registered by hand) with its real host name, operating
system, and interfaces with their IP addresses. The installer prints the CSV row near the end (`--check`
prints it too, so the host can be registered before installing); `/opt/flow-agent/flow-agent inventory --format text` gives a readable block, and `--format csv-row` one
CSV line per host that can be pasted under one header (`--format csv` prints it) and imported at once:

```
/opt/flow-agent/flow-agent inventory --format csv
hostname,name,interfaces,description,os_id,os_detail,external_data_set,external_data_reference,management_ip,management_interface,default_gateway,controller_presence,controller_ip,controller_mac,machine_vendor,machine_product,read_at,agent
"web01","web01","eth0:192.0.2.50/24;eth1:198.51.100.50/24","Unmanaged. Facts read on the host by flow-agent 0.6.0 at 2026-12-01T15:00:00Z.","Rocky Linux 9.4 (Blue Onyx)","5.14.0-427.el9.x86_64 x86_64","flow-agent","web01/52:54:00:12:34:56","192.0.2.50","eth0","192.0.2.1","present","198.51.100.200","52:54:00:aa:bb:cc","Example","Server X1","2026-12-01T15:00:00Z","0.6.0"
```

flow-agent never writes to that console: a person or a separate script does the registration. What goes in each
field, and a loop that collects the line from many hosts over ssh: [user guide, 3.5](docs/user-guide-0.6.0_en.html#register)
and [operations reference, 3.7](docs/OPERATIONS.md#37-deployment-order-and-registering-the-host-in-the-central-console).

Configuration is a flat `key = value` file, `/opt/flow-agent/flow-agent.conf`, with every key and its default
commented. Three collectors in three formats:

```
exporter.a.collector = 192.0.2.10:4739
exporter.b.collector = 192.0.2.11:2055
exporter.b.format    = netflow9
exporter.c.collector = 192.0.2.12:6343
exporter.c.format    = sflow
```

## Package contents

`releases/0.6.0/flow-agent-0.6.0.tar.gz` (sha256 in `releases/0.6.0/SHA256SUMS`, signed in `SHA256SUMS.minisig` with the key in `releases/minisign.pub`). Earlier versions stay in their own `releases/<version>/` folder; `releases/LATEST` names the current one.

| File | |
|---|---|
| `flow-agent-x86_64`, `flow-agent-aarch64` | the agent, static |
| `flow-agent-tui-x86_64`, `flow-agent-tui-aarch64` | the operator console, static |
| `flow-agent-fetch-x86_64`, `flow-agent-fetch-aarch64` | the downloader the console uses for updates (TLS built in), static |
| `install.sh` | installer (bash 3.2 or later) |
| `flow-agent.conf`, `update.conf` | configuration with every default, commented; where updates come from and the proxy |
| `flow-agent.service`, `flow-agent.init` | systemd unit and SysV init script |
| `README.txt`, `SHA256SUMS`, `SHA256SUMS.minisig` | short instructions, per-file checksums and their signature |

## Documentation

- [User guide, English](docs/user-guide-0.6.0_en.html) and [Spanish](docs/user-guide-0.6.0_es.html):
  requirements, installation, every configuration key, formats, commands, startup checks, console, security,
  troubleshooting and known limits. Self-contained HTML: download and open it.
- [Operations reference](docs/OPERATIONS.md): the complete behaviour in a precise, structured form for people and
  automation tools that install, configure, verify or remove the agent.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

<sub>flow-agent is an independent open-source project, offered as is under the Apache License 2.0. It is not a product of the vendors of the collectors or consoles it works with, and they do not provide support for it.</sub>
