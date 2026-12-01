# flow-agent 0.5.1: operations reference

A precise description of what flow-agent does and how to operate it, written to be processed by a program or an
automated operator as much as by a person. Every value here was checked against the source code of version 0.5.0 (`v0.5-update`, commit 9a4ada56).
Where the sample configuration or another document says something different, this file follows the code.
Startup checks are named by what they look at; their identifier (C01 to C20), the one every `check` line carries, is
given in parentheses for searching, and section 6 lists them all.

Conventions: `$PKG` is the unpacked package directory (for example `/opt/flow-agent-0.5.0`); the install directory
is always `/opt/flow-agent`. All commands run as root unless stated otherwise.

## 1. What it does and what it never does

flow-agent observes the TCP, UDP and ICMP traffic of the host it runs on (multicast and broadcast included, from
0.5), aggregates it into one record per conversation (client -> server:port/protocol) and exports the records over UDP to 1 to 4 collectors as IPFIX, NetFlow v9 or
sFlow v5. One static binary (musl libc linked in), one process, one thread.

It never: loads kernel modules; changes sysctl settings (one opt-in exception below); changes firewall rules,
interfaces, routes or users; enables promiscuous mode; filters, delays or modifies traffic; opens an inbound port;
stores packet contents; writes outside the paths listed below; holds flows for a collector that is down.

The one exception: connection accounting, `net.netfilter.nf_conntrack_acct`, set to 1 only when the operator runs
`flow-agent accounting enable` or sets `conntrack.accounting = enable`. The previous value is saved and restored by
`flow-agent accounting restore` or `install.sh --uninstall`.

One read from another device (0.5.1, owner's decision): `flow-agent inventory --format ...` run as root, on a host
whose kernel already has an IPMI device (`/sys/class/ipmi/ipmi<N>` and its node in `/dev`), asks the out-of-band
management controller (BMC) for its own LAN settings with "Get LAN Configuration Parameters" (IP address, its source,
MAC, mask, gateway; LAN channels 1 to 11, nothing else), at most 1 s per request and 3 s in all, no retries. It only
reads. Without root, without that device, or from the resident agent: nothing is asked.

### Everything it touches

| Path / object | Written by | Owner, mode | Content |
|---|---|---|---|
| `/opt/flow-agent/flow-agent` | installer, console update | root, 755 | agent binary |
| `/opt/flow-agent/flow-agent.prev` | installer (upgrade), console update | root | previous agent binary |
| `/opt/flow-agent/flow-agent-tui` | installer, console update | root, 755 | console binary |
| `/opt/flow-agent/flow-agent-fetch` | installer, console update | root, 755 | downloader of updates for the console (0.5); never run as root |
| `/opt/flow-agent/install.sh` | installer, console update | root, 755 | the installer, to operate without the package (0.5.1, section 3.8) |
| `/opt/flow-agent/run/installed-from` | installer, console update | root, 644 | version, package directory, by whom and when it was installed (0.5.1) |
| `/opt/flow-agent/run/flow-agent.service.prev`, `flow-agent.init.prev` | installer (upgrade) | root | the unit or init script before the upgrade, put back if the upgrade rolls back |
| `/opt/flow-agent/flow-agent.conf` | installer (only if absent), console save | root, 644 | configuration |
| `/opt/flow-agent/log/` | installer creates; agent writes | the `user` account (root if none), 755 | `flow-agent.log`, `flow-agent.log.1`..`.N`, `status` |
| `/opt/flow-agent/run/` (`state.dir`) | installer, agent as root | root, 0700 when the agent creates it | `accounting.previous`; `flow-agent.pid` (SysV script) |
| `/opt/flow-agent/updates/` | installer | root, 700 | where new packages are unpacked for the console; `update fetch` leaves verified ones there (`.incoming/` while it downloads) |
| `/opt/flow-agent/update.conf` | installer (when missing), console `proxy set/reset` | root, 644 | update source, proxy, `ca_file` (0.5; the agent never reads it) |
| `/opt/flow-agent/tui.conf` | the operator, by hand (optional) | root, 644 | `lang = en \| es \| auto`: language of the interactive console (0.6); the agent and the console's scripted commands never read it |
| `<state.dir>/update-status` | console `update check` | root, 644 | result of the last search, read by the startup check of updates (C19) and the status key `update` (0.5) |
| `<state.dir>/revoked-keys` | console (`update check/fetch`, `update FILE`, `revoked import`) | root, 644 | release keys revoked by a signed list; only grows (0.5) |
| `/opt/flow-agent/backup/` | console | root, 700 | `flow-agent.conf.<UTC time>`, last 10 |
| `/opt/flow-agent/diag/` | console | root; files 600 | diagnostic bundles, last 5; `inventory-<host>.csv` (key `w`, 0.5.1) |
| `/etc/systemd/system/flow-agent.service` | installer (systemd hosts) | root, 644 | unit |
| `/etc/init.d/flow-agent` + boot links | installer (SysV hosts), via `chkconfig`, `insserv` or `update-rc.d` | root, 755 | init script |
| `/etc/systemd/system/flow-agent.service.d/ebpf.conf` | installer (systemd hosts), only when `capture.sources` includes `ebpf` (0.5; section 3.6); removed by a later `--install` without `ebpf` if the installer wrote it, and by `--uninstall` | root, 644 | capability drop-in for the `ebpf` source |
| `net.netfilter.nf_conntrack_acct` | agent, only on request | kernel setting | 0 -> 1 |

No user is created. No cron, logrotate, syslog or `/etc/inittab` entry is added.

## 2. Platforms and requirements

| Item | Requirement |
|---|---|
| Architecture | `x86_64` or `aarch64` (`uname -m`); others: installer exits 3, nothing changed |
| Kernel | Linux; the kernel check (C01) warns below 3.2. The 0.4.0 matrix ran on 2.6.32, 3.0, 3.10, 3.13, 4.4, 4.9, 4.19, 5.10, 5.14, 5.15, 6.1, 6.4, 6.6, 6.8 (the 0.5.0 matrix is in its release gate) |
| Init | systemd (unit written for 219+) or SysV `/etc/init.d` with `chkconfig`, `insserv` or `update-rc.d` for boot start |
| Installer | bash 3.2+; `sha256sum` optional |
| Libraries, interpreters | none |
| Network | outbound UDP to each collector; nothing inbound. Only for the console's search for updates, on request: outbound HTTPS to the `source` of `update.conf` (default `raw.githubusercontent.com:443`), directly or only through the configured HTTP proxy |
| Disk | agent and console 0.7-0.8 MB each, `flow-agent-fetch` 1.2-1.4 MB; log at most `log.max_kb` x (`log.keep` + 1) (4 MB by default) |
| Mount | the package must be unpacked on an exec-capable file system (`/opt`) |

### Per source

| Source | Reads | Needs | Counts packets/bytes | Startup check |
|---|---|---|---|---|
| `sockets` | `/proc/net/tcp` every `capture.snapshot_interval` | `/proc` | no; established TCP only (no UDP, no ICMP) | sockets source (C04) |
| `conntrack` | `/proc/net/nf_conntrack` or `/proc/net/ip_conntrack` every `capture.conntrack_interval` | host already tracks connections; root at start (file opened before the privilege drop) | only with `nf_conntrack_acct = 1`; sees TCP, UDP and the ICMP echoes the kernel tracks | conntrack source (C15) |
| `packets` | AF_PACKET socket with a classic BPF filter, first 128 bytes per packet | root at start (CAP_NET_RAW) | `profile = full`: yes; `light`: TCP openings, UDP and ICMP only | privileges (C02), packets source (C03) |
| `ebpf` | eBPF socket filter on the agent's own socket, map read once per cycle | kernel with eBPF socket filters (loaded on 4.4+ in tests; not on CentOS 7 3.10); root at start; under systemd CAP_BPF and CAP_PERFMON (5.8+) or CAP_SYS_ADMIN, from the drop-in of section 3.6; IPv4 only (no ICMPv6) | yes, exact; never sampled | ebpf source (C16) |

Selection is by trial, never by distribution name: each listed source is opened; failures are reported by their
check. If none opens, the agent exits 2 (`no capture source available`). When `ebpf` loads, a listed `packets` source
is not used and `conntrack` reports presence only; when `packets` is open, `conntrack` reports presence only.

### Sampling support (`capture.sampling` > 1)

| Source | Mechanism | Kernel |
|---|---|---|
| `packets` with `capture.profile = full` | classic BPF `SKF_AD_RANDOM`, tested at start on a private local socket pair | 3.16+ |
| `packets` with `light` | not applied: light reads only TCP openings, UDP and ICMP, never sampled | - |
| `ebpf` | not applied (0.5): it counts every packet in the kernel without copying it | - |
| `sockets`, `conntrack` | not applicable (tables) | - |

Where it is not applied the agent counts every packet; the startup check of sampling (C18) says why: a warning when
the kernel lacks the extension or the test could not run (it names the real cause), information otherwise.

## 3. Installation, upgrade and uninstall (`install.sh`)

### 3.1 Options

```
bash install.sh [--check | --install [--collector HOST:PORT] [--sources LIST] [--proxy-server [http://]HOST:PORT] [--no-start] | --uninstall | --status]
```

| Option | Effect | Changes the host |
|---|---|---|
| `--check` (default) | read-only report: arch, kernel, init, install state, free space, `flow-agent check` with the installed config if present, else the package's; detects a noexec package directory | no |
| `--install` | install or upgrade | yes |
| `--collector HOST:PORT` | with `--install`: sets `collector` in a **new** config only. Must match `^([A-Za-z0-9._-]+\|\[[0-9A-Fa-f:.]+\]):[0-9]{1,5}$` | new config only |
| `--sources LIST` | with `--install`: sets `capture.sources` in a **new** config only. Accepts `packets`, `sockets`, `conntrack`, `ebpf` (comma separated; `ebpf` since 0.5, with the drop-in of section 3.6); anything else: rc 2 | new config only |
| `--proxy-server [http://]HOST:PORT` | with `--install` (0.5): writes `proxy` in a **new** `update.conf` only (an existing one: `--proxy-server ignored: ... use flow-agent-tui proxy set`). Port required; `https://` and `user:password@` rejected (rc 2) | new `update.conf` only |
| `--no-start` | with `--install`: install and enable, do not start | yes |
| `--status` | service status, installed version and where it came from (0.5.1: `installed:` and `from:` lines), `flow-agent status`, counters line, `update:` line (0.5: the last `update check`, from `<state.dir>/update-status`), last 5 log lines | no |
| `--uninstall` | remove everything | yes |
| `-h`, `--help` | usage, exit 0 | no |

`--collector`, `--sources` or `--no-start` without `--install`: usage error, rc 2.

### 3.2 `--install`, step by step

1. Require root; detect init (`systemd` if systemd runs, else `sysv` if `/etc/init.d` exists, else `unknown` -> rc 3).
2. Check that the package files exist; copy them once into a directory only root can write
   (`/opt/flow-agent/run/pkg.XXXXXX`, mode 700, removed at the end; it prints `package copied to ... (root
   only)`) and use only that copy from then on: the signature, `SHA256SUMS`, the trial run and the installation read
   the same bytes, even if the unpacked package is changed meanwhile (0.5). Refuse (rc 2, nothing changed) when
   `/opt/flow-agent` or its `run/` is a link, not root's or writable by others. Verify the copy against `SHA256SUMS`
   (if `sha256sum` is missing: warn and go on). Any mismatch: rc 2, nothing changed.
3. If `/opt/flow-agent/flow-agent` exists (upgrade): note whether the service runs; have the installed console
   verify the package signature (`flow-agent-tui verify $PKG`: refused -> rc 2, nothing changed; a console older
   than 0.5, or none, cannot verify: say so and rely on `SHA256SUMS`); copy the new binary to a new temporary name
   next to the installed one (`flow-agent.new.XXXXXX`, made by `mktemp`, 0.6) and run its `check --config` on the
   existing configuration (exit 78 -> rc 2, nothing changed); copy the installed binary to `flow-agent.prev`. First installation: say that the signature is not verified on the host
   (verify it on a workstation, section 3.6).
4. Create `/opt/flow-agent/log` and `/opt/flow-agent/run`; install the agent (copy to a new `mktemp` name next to it,
   then rename: a link left at a fixed name is never written through, 0.6; the same for every file below) and, if present,
   the console and the downloader; copy the installer itself to `/opt/flow-agent/install.sh` (755, 0.5.1, section
   3.8); record where this version came from in `run/installed-from` (`version=`, `from=`, `by=`, `at=`); create
   `/opt/flow-agent/updates` (700).
5. Configuration: if `/opt/flow-agent/flow-agent.conf` exists it is **kept unchanged** (`--collector`/`--sources`
   ignored with a message). Otherwise the package's file is copied, `--collector`/`--sources` applied, and the
   `user = ...` line commented out if that user does not exist.
6. `chown` the `log/` directory (not recursively) to `user`, or to root if there is none.
7. Install the unit (`systemctl daemon-reload`) or the init script; on an upgrade the previous one is kept first as
   `run/flow-agent.service.prev` or `run/flow-agent.init.prev`. systemd and a `capture.sources` with `ebpf`: write
   the drop-in `ebpf.conf` of section 3.6 when there is none (an existing one is kept); without `ebpf`: remove a
   drop-in the installer wrote (first line `# Written by install.sh ...`), never one the operator wrote.
8. Run `flow-agent check --config /opt/flow-agent/flow-agent.conf`. Any `FAIL`: stop and disable, rc 4.
9. If neither `collector` nor any `exporter.<name>.collector` is set: print how to start, rc 0 (not started).
10. Enable at boot (systemd, or the first of `chkconfig`, `insserv`, `update-rc.d`); none or failure: rc 5 at the end.
11. Unless `--no-start`: remove a stale status file, start (or restart on upgrade), wait for a fresh status file,
    print the verdict. Upgrade of a running service that does not come up: put `flow-agent.prev` and the kept unit
    or script back, restart, print the verdict, rc 4 (`rolled back to <version>`). The console and the downloader
    are not put back (they have no previous copy).

### 3.3 Upgrade

Same command (`bash install.sh --install`). Preserved: `flow-agent.conf` (byte for byte), `log/`, `run/`
(including `accounting.previous`), `backup/`, `diag/`, an `ebpf.conf` drop-in the operator wrote (the installer's
own follows `capture.sources`, step 7). Replaced: agent, console, unit or
init script. The previous agent stays as `flow-agent.prev`. A 0.1.x, 0.2, 0.3 or 0.4 configuration is valid in 0.5
and reads the same (unit tests with the frozen sample configuration of each version). Keys newer than the file are
absent and take their built-in values (`capture.sampling = 1`, `export.ifindex = no`, `export.source` empty,
`capture.protocols = tcp,udp,icmp`, `capture.multicast = yes`): **an upgraded 0.4 file therefore reports ICMP,
multicast and broadcast too**. To export exactly what 0.4 exported, add `capture.protocols = tcp,udp` and
`capture.multicast = no` (section 4.2). The console's Config screen lists the missing keys and adds one on Enter.

Console path (agent, console and downloader; automatic roll back; signed packages only, from 0.5):

```
tar -xzf flow-agent-0.5.0.tar.gz -C /opt/flow-agent/updates/
/opt/flow-agent/flow-agent-tui verify /opt/flow-agent/updates/flow-agent-0.5.0                                 # signature and checksums
/opt/flow-agent/flow-agent-tui update /opt/flow-agent/updates/flow-agent-0.5.0/flow-agent-$(uname -m)        # verify only
/opt/flow-agent/flow-agent-tui update /opt/flow-agent/updates/flow-agent-0.5.0/flow-agent-$(uname -m) --yes  # install
```

A console older than 0.5 does not verify signatures and does not install the downloader: the first step to 0.5 is
`bash install.sh --install` from a package verified on a workstation (section 3.6), or the console path followed by
the same command again with the 0.5 console, which then installs only what is missing (the agent and
`flow-agent.prev` are left alone when the same version is installed). An unsigned package (every one published
before 0.5) is refused by a 0.5 console and installer with nothing changed. `rollback` refuses when the previous
version rejects the current configuration.

Since 0.5.1 the installer's copy (`/opt/flow-agent/install.sh`) and `run/installed-from` go with each binary: when
`flow-agent.prev` is written (by the installer or the console) they are kept as `run/install.sh.prev` and
`run/installed-from.prev` (or removed there, if the previous version had none). An upgrade that does not come up, by
the installer or the console, puts them back with the previous agent, and `flow-agent-tui rollback` swaps them with
it, so `--status` always shows the copy and the origin of the version that runs.

### 3.4 Uninstall

`bash install.sh --uninstall`, from the package directory or, since 0.5.1, from the copy
`/opt/flow-agent/install.sh` (section 3.8; it deletes itself with the directory and still prints its result line):
removes the `ebpf.conf` drop-in; stops, disables and removes the unit or the init script and its
boot links; stops a process started by hand through `run/flow-agent.pid`; runs `flow-agent accounting restore` if a
saved value exists; waits up to 15 s for the agent's process to end; gives `log/` back to root (mode 700), so that the
unprivileged account can no longer create files in it; deletes everything in `/opt/flow-agent` and, last, only if
nothing else is left, the copy of the installer and the directory. If something is left behind (rc 1), the copy stays
and `bash /opt/flow-agent/install.sh --uninstall` can be run again. Success line: `uninstalled: no process, no file left`, rc 0.
If accounting cannot be restored, `/opt/flow-agent` is kept, rc 1, and this command is printed:

```
echo 0 > /proc/sys/net/netfilter/nf_conntrack_acct && rm -f /opt/flow-agent/run/accounting.previous && bash install.sh --uninstall
```

### 3.5 Exit codes and machine-readable lines

| rc | Meaning |
|---|---|
| 0 | ok (`--install` with no collector: installed, not started) |
| 1 | uninstall left something (or kept `/opt/flow-agent` because accounting could not be restored) |
| 2 | usage, not root, package file missing or not matching `SHA256SUMS`, or (upgrade) the package signature refused by the installed console or the new version rejecting the configuration: nothing changed |
| 3 | unsupported architecture or init system: nothing changed |
| 4 | did not start, or a startup check FAILed: installed, stopped, not enabled; upgrade of a running service that did not come up: rolled back to the previous version |
| 5 | installed (and started unless `--no-start`) but not enabled at boot |

`--check` exits 0 even when checks FAIL (it only reports); 3 for an unsupported architecture.

Last line of every run:

```
FLOW-AGENT-RESULT action=<check|install|uninstall|status> init=<systemd|sysv|unknown> arch=<uname -m> state=<running|stopped|not-installed> rc=<n>[ collector=<ok|refused|unreachable|blocked|error>]
```

`collector=` appears only when a fresh status file of the running agent is known; with several exporters it is
the worst state. `ok` means "not rejected": UDP cannot confirm delivery. Example:

```
FLOW-AGENT-RESULT action=install init=systemd arch=aarch64 state=running rc=0 collector=ok
```

With `--check`, `--install` and `--status`, the line before it (keys in this order, `os` last because it may contain
spaces; printed only if a binary can run):

```
FLOW-AGENT-INVENTORY version=1 hostname=<h> kernel=<uname -r> arch=<a> bridges=<b> interfaces=<if>=<addr/len>,...;<if>=... os=<PRETTY_NAME>
```

Since 0.5.1 the line before that one is this host's row of `flow-agent inventory --format csv-row` (section 10,
"Register the host in the central console"), printed only by a binary that knows `--format`:

```
FLOW-AGENT-INVENTORY-CSV "web01","web01","eth0:192.0.2.50/24",...,"0.5.1"
```

Example: `FLOW-AGENT-INVENTORY version=1 hostname=web01 kernel=5.14.0-427.el9.x86_64 arch=x86_64 bridges= interfaces=lo=127.0.0.1/8,::1/128;eth0=192.0.2.50/24 os=Rocky Linux 9.4 (Blue Onyx)`

The verdict printed after a successful `--install` has the lines `running`, `exports to`, `source address`,
`collector state`, one `exporter [<name>]` line per exporter (only when an exporter has a name or there are
several), every line of the check of the collector's answer (C10) of the last start, `start at boot`, and `counters:`.
`--status` adds an `update:` line (never looked / `X is available, installed Y` / the latest published / last search
failed), from `<state.dir>/update-status`.

### 3.6 SHA256SUMS, noexec, systemd and SysV

- `SHA256SUMS` lists the 12 package files (agent, console and downloader for each architecture, `flow-agent.conf`,
  `update.conf`, `flow-agent.service`, `flow-agent.init`, `install.sh`, `README.txt`). Verify with `sha256sum -c SHA256SUMS`; the installer does the same before
  installing. A checksum proves integrity, not origin.
- From 0.5, `SHA256SUMS.minisig` signs that list (minisign, Ed25519, signed comment `flow-agent package <version>`).
  Verify it on a workstation with minisign and the published public keys (`releases/minisign.pub` of the public
  repository; the console embeds the same two), in the package directory:
  `minisign -Vm SHA256SUMS -P RWRTZZKovOx/OCi1LNqKkk3vVdcUmncmm9e8uRq16V+yQOBTySNI6bwT` (current key
  387FECBCA8926553; if minisign says the signature is by another key, use the next key 22DC25A9C2B390B0,
  `RWSwkLPCqSXcInIFQe73wK3Csc89sFAywQBGoLyju/utl3W7QoGIci5a`); it must print
  `Trusted comment: flow-agent package <version>`; then `sha256sum -c SHA256SUMS`. On an upgrade the installed console (0.5 or later) does it by itself; on a first
  installation nothing on the host can, so verify the package before copying it.
- noexec: binaries in a package unpacked on a noexec mount fail with code 126. `--check` detects it and prints
  `cp -pR <pkg> /opt/ && cd /opt/<name> && bash install.sh --check` (or the `tar` equivalent). `--install` from a
  noexec directory still works (it copies the binaries to `/opt/flow-agent`).
- systemd unit: `ExecStart=/opt/flow-agent/flow-agent run --config /opt/flow-agent/flow-agent.conf`,
  `Restart=on-failure`, `RestartSec=60`, `RestartPreventExitStatus=78`, `StartLimitInterval=600`,
  `StartLimitBurst=5`, `Nice=10`, `OOMScoreAdjust=500`, `CPUQuota=10%`, `MemoryLimit=64M`, `MemoryMax=64M`,
  `TasksMax=16`, `NoNewPrivileges=yes`, `ProtectSystem=full`, `ProtectHome=yes`, `PrivateTmp=yes`,
  `CapabilityBoundingSet=CAP_NET_RAW CAP_SETUID CAP_SETGID CAP_CHOWN CAP_DAC_OVERRIDE`.
- The unit's bounding set has no eBPF capability: a host that does not use `ebpf` never gives the agent
  CAP_SYS_ADMIN. Loading the program needs CAP_BPF and CAP_PERFMON (kernel 5.8+) or CAP_SYS_ADMIN (before 5.8).
  Since 0.5 `install.sh --install` writes this drop-in when `capture.sources` includes `ebpf`
  (`--sources ebpf,...` on a new configuration, or an existing configuration that lists it). After adding `ebpf`
  later (by hand or in the console), run `bash install.sh --install` from the package again, or write it by hand,
  as root (the same text README.txt gives):

```
mkdir -p /etc/systemd/system/flow-agent.service.d
cat > /etc/systemd/system/flow-agent.service.d/ebpf.conf <<'EOF'
[Service]
# Added to the unit's CapabilityBoundingSet (a second non-empty line adds, it does not replace).
# CAP_BPF and CAP_PERFMON: kernel 5.8 and later. CAP_SYS_ADMIN: kernels before 5.8.
CapabilityBoundingSet=CAP_BPF CAP_PERFMON CAP_SYS_ADMIN
EOF
systemctl daemon-reload
systemctl restart flow-agent
```

  The program is loaded as root before the switch to `user`; the worker keeps no capability. On 5.8+
  `CAP_SYS_ADMIN` can be left out of the line. SysV hosts need nothing (the script starts the agent as root).

- SysV script: `start|stop|restart|force-reload|status`; runs `flow-agent run --daemon --supervise --pidfile
  /opt/flow-agent/run/flow-agent.pid` as root; the supervisor restarts the worker with a delay of 60 s doubling to
  3600 s (reset to 60 s after a run longer than an hour), never after exit 0 or 78.

### 3.7 Deployment order, and registering the host in the central console

On every host, in this order (the commands are in section 10):

1. Verify the package on a workstation (section 3.6) and unpack it in `/opt`.
2. Read-only first run: `bash install.sh --check`, and optionally `./flow-agent-$(uname -m) probe --seconds 60`.
3. Install: `bash install.sh --install --collector HOST:PORT` (section 3.2). Expect `state=running rc=0` in the last
   line.
4. Verify that it exports (section 10, "Verify that it exports") and that the records reach the collector.
5. **Register the host in the central console. This step is mandatory.** Some visibility or microsegmentation
   consoles behind the collector record only the flows of IP addresses that already exist in their inventory of
   hosts ("workloads", managed or not). For such a console, the flows of a host that is not registered reach the
   collector and are then dropped or not shown. Register the host there as an unmanaged workload (a host without
   an agent of its own, registered by hand) with its real data: host name, operating system, and every interface
   with its addresses. **flow-agent never writes to that console**: a person or a separate script does the
   registration, with the console's own tools. The recipe "Register the host in the central console" (section 10)
   has the commands, for one host and for many.

Where the data comes from (all read-only, the same values):

| Source | Root | Output |
|---|---|---|
| `/opt/flow-agent/flow-agent inventory --format text` (0.5.1; or `./flow-agent-$(uname -m) inventory --format text` from the package) | no (root adds the controller's address) | a block for people: identity, default route and management IP, controller, the addresses to register (`interface:address/prefix`) and what is left out |
| `/opt/flow-agent/flow-agent inventory --format csv` or `csv-row` (0.5.1) | no | one CSV row per host (with or without its header): the columns a workload import tool takes first, then facts (section 10) |
| `/opt/flow-agent/flow-agent inventory --format json` (0.5.1) | no | one JSON line with every fact (`docs/SPEC-0.5.1.md`) |
| line `FLOW-AGENT-INVENTORY-CSV` of `install.sh --check`, `--install` and `--status` (0.5.1, before `FLOW-AGENT-INVENTORY`) | `--install` yes; `--check` and `--status` no | the CSV row |
| line `FLOW-AGENT-INVENTORY` of the same runs (the line before the last) | as above | one line, format 1 (section 3.5) |
| `/opt/flow-agent/flow-agent inventory` | no | format 1: `key=value` lines (section 5), plus `ifindex` |
| console, screen 3 (Troubleshoot), key `I`; `w` writes the CSV to `diag/` | `I` no; `w` yes | the `text` format |

What goes where:

| In the console | Key | Notes |
|---|---|---|
| host name | `hostname` | as the host reports it (`gethostname`); it may be a short name: use the form the console expects |
| operating system | `os` | `PRETTY_NAME` of `/etc/os-release`, else the first line of `/etc/SuSE-release`, `/etc/redhat-release` or `/etc/issue`; `unknown` if none |
| interfaces and addresses | `interfaces` (CSV column; `ADDRESSES TO REGISTER` in the text) | `<if>:<addr>/<len>;...` with the base interface name (an alias label such as `eth0:1` goes under `eth0`), loopback and link-local already left out. Bridges stay in the list with their type in `INTERFACES` (`bridge without ports` for one such as `docker0`): decide whether such an address belongs to the host; the same address on many hosts (`172.17.0.1`) is ambiguous for any console |
| management IP | `management_ip`, `management_interface`, `default_gateway` | the address of the IPv4 default route's interface in the gateway's subnet: usually the management one, a fact about the route, not a guess. Empty when there is no default route or several share the lowest metric (the text says which) |
| out-of-band controller (BMC) | `controller_presence`, `controller_ip`, `controller_mac` | not an address of this host: its own network stack. Register it separately if the console must see it |
| (optional, descriptive) | `kernel`, `arch` | |

- Flows sent before the host's addresses existed in that console may never appear, not even after registering
  them (observed in a lab with a commercial collector and its console). To lose nothing, register before
  installing: `bash install.sh --check` prints the same line and changes nothing.
- The other end of each conversation may have to be registered too. Hosts without flow-agent are registered with
  the data their owners give.
- An address added later (a new interface or IP) is added in the console too: run `flow-agent inventory --format csv-row` again.
- This is not the collector's list of accepted exporters: a collector that filters exporters needs the source
  address of the agent (`source address` in the verdict, section 3.5; step 4 of "Diagnose" in section 10).

### 3.8 Operating without the package

Since 0.5.1 `--install` copies `install.sh` to `/opt/flow-agent/install.sh` (755, root) and replaces it on every
update, by the installer or by the console (which installs it with the agent, the console and the downloader, from
the same signed package). If the unpacked package and its `.tar.gz` are deleted, the host is still operated from
`/opt/flow-agent`, as root:

| Task | Command |
|---|---|
| state, installed version and its origin | `bash /opt/flow-agent/install.sh --status` (or `/opt/flow-agent/flow-agent-tui`, screen 1) |
| read-only checks | `bash /opt/flow-agent/install.sh --check` (uses the installed binary and configuration) |
| restart | `systemctl restart flow-agent` (SysV: `/etc/init.d/flow-agent restart`, or `service flow-agent restart`) |
| reconfigure | `/opt/flow-agent/flow-agent-tui`, screen 4 (validates, keeps a backup, offers a restart); or edit `/opt/flow-agent/flow-agent.conf`, run `/opt/flow-agent/flow-agent check --config /opt/flow-agent/flow-agent.conf` and restart |
| update | `/opt/flow-agent/flow-agent-tui update fetch`, then screen 5 or `/opt/flow-agent/flow-agent-tui update FILE --yes` (section 9.1); or a package unpacked again and its `install.sh --install` |
| roll back | `/opt/flow-agent/flow-agent-tui rollback --yes` |
| uninstall | `bash /opt/flow-agent/install.sh --uninstall` (removes the copy too; same result line as from the package) |

`/opt/flow-agent/install.sh --install` installs nothing: it says that it needs an unpacked package and where to get
one, and ends with rc 2. `--status` prints, before the agent's status:

```
installed: flow-agent 0.5.1 (/opt/flow-agent/flow-agent)
  from: /opt/flow-agent-0.5.1 (flow-agent 0.5.1, by install.sh, 2026-12-01T14:03:22Z)
  installer: /opt/flow-agent/install.sh (--status, --check, --uninstall without the package)
```

`from:` is the package directory of the last installation (`by install.sh` or `by flow-agent-tui`); a host installed
before 0.5.1 says `not recorded` and has no copy of the installer until its next `--install` or console update.

**After updating with a console older than 0.5.1** (for example a 0.5.0 console installing the 0.5.1 package), the
host has the 0.5.1 agent and console but neither the installer's copy nor `run/installed-from`: that console does not
know them. Run once, as root, either the 0.5.1 console with the same package (same version: only the missing copy is
installed and the origin recorded; the agent and the service are left alone) or the package's installer:

```
/opt/flow-agent/flow-agent-tui update /opt/flow-agent/updates/flow-agent-0.5.1/flow-agent-$(uname -m) --yes
# or
cd /opt/flow-agent/updates/flow-agent-0.5.1 && bash install.sh --install
```

## 4. Configuration

### 4.1 Grammar

- File: `/opt/flow-agent/flow-agent.conf` (or `--config FILE`).
- One `key = value` per line; spaces around key and value are trimmed. `#` starts a comment anywhere on the line,
  so a value cannot contain `#`. Empty lines ignored. A line without `=`: `line N: expected 'key = value'`.
- Unknown key, bad value or out-of-range number: error. Repeated key: the last wins. Missing key: built-in default.
- Booleans: `yes|true|on|1` and `no|false|off|0`.
- Any error: `flow-agent: configuration error: <path>: line N: <message>` on stderr, exit 78. Messages:
  `<key>: '<v>' is not a number`, `<key>: <v> is outside <min>..<max>`, `<key>: expected yes or no, got '<v>'`,
  `unknown key '<key>'`.

### 4.2 Global keys (36)

"Default" is the built-in value in the code. The sample file uses the same values except `user = nobody`.

| Key | Type | Default | Range / values | Effect |
|---|---|---|---|---|
| `collector` | host:port | empty | name, IPv4 or `[IPv6]`, port 1-65535 (another port, or none: exit 78) | collector of exporter `default`; empty and no named exporter: `run` exits 78 |
| `export.format` | enum | `ipfix` | `ipfix`, `netflow9`, `sflow` | format; inherited |
| `export.interval` | int s | 60 | 10-3600 | export cycle for all exporters; active timeout |
| `export.max_datagram` | int bytes | 1400 | 256-1472 | largest datagram; inherited |
| `export.observation_domain` | u32 | 1 | 0-4294967295 | IPFIX observation domain / NetFlow v9 source ID; inherited |
| `export.presence_packets` | int | 0 | 0, 1 | packets reported for a record with no counts; inherited |
| `export.ifindex` | bool | no | | interface indexes in records (templates 258/259); inherited |
| `export.source` | IP | empty | an address of this host | datagram source address; inherited |
| `capture.sources` | list | `sockets,conntrack` | `packets`, `sockets`, `conntrack`, `ebpf`; at least one | sources |
| `capture.profile` | enum | `light` | `light`, `full` | `packets`: light = TCP openings + UDP + ICMP; full = all TCP headers + UDP + ICMP |
| `capture.direction` | enum | `both` | `both`, `in` | `in`: incoming packets only (`packets`, `ebpf`) |
| `capture.udp` | bool | yes | | observe UDP (also needs `udp` in `capture.protocols`) |
| `capture.protocols` | list | `tcp,udp,icmp` | `tcp`, `udp`, `icmp`; at least one | 0.5: protocols reported; `icmp` is ICMP and ICMPv6 (section 7.3). `tcp,udp` reports what 0.4 reported. Commented out in the sample file |
| `capture.multicast` | bool | yes | | 0.5: multicast and broadcast, sent or received, as conversations from the sender to the group; `no`: only what this host sends, as any UDP (as 0.4). Commented out in the sample file |
| `capture.ipv6` | bool | no | | observe IPv6 (not with `ebpf`) |
| `capture.scope` | enum | `host` | `host`, `containers`, `all` | which flows are in scope |
| `capture.loopback` | bool | no | | include loopback |
| `capture.rcvbuf_kb` | int KB | 1024 | 64-16384 | packet socket receive buffer |
| `capture.snapshot_interval` | int s | 60 | 30-86400 | `sockets` read period |
| `capture.conntrack_interval` | int s | 20 | 5-3600 | `conntrack` pass period |
| `capture.conntrack_max_lines` | int | 50000 | 1000-1000000 | lines read per pass |
| `capture.sampling` | int | 1 | 1-65535 | count 1 in N TCP packets, switch-style (section 4.5) |
| `conntrack.accounting` | enum | `keep` | `keep`, `enable` | `enable`: set `nf_conntrack_acct` to 1 at every start |
| `flows.max` | int | 8192 | 64-1000000 | flow table size; overflow counted in `table_full` |
| `limit.cpu_percent` | float | 5 | 0.5-50 | CPU budget, % of one core per 1 s window |
| `limit.rss_mb` | int MB | 32 | 8-1024 | resident memory limit; above it exit 3 |
| `limit.cooldown` | int s | 300 | 30-86400 | level 3 pause and `ebpf` unhook duration |
| `limit.nice` | int | 10 | 0-19 | nice value |
| `limit.packets_per_second` | int | 100000 | 0 or 1000-10000000 | `ebpf` ceiling; 0 = none |
| `user` | string | empty (stay root) | user name | account the worker switches to |
| `state.dir` | abs path | `/opt/flow-agent/run` | absolute | root-only state (`accounting.previous`) |
| `log.dir` | path | `/opt/flow-agent/log` | path or `stderr` | log and status file; `stderr`: no status file |
| `log.max_kb` | int KB | 1024 | 16-1048576 | size before rotation |
| `log.keep` | int | 3 | 0-20 | rotated files kept |
| `log.level` | enum | `info` | `error`, `warn`, `info`, `debug` | log level |
| `log.stats_interval` | int s | 300 | 10-86400 | statistics and status file period |

Notes: from 0.5 a configuration without `capture.protocols` and `capture.multicast` reports ICMP, multicast and
broadcast too (owner's decision: by default everything is reported). To keep exactly what 0.4 reported, set
`capture.protocols = tcp,udp` and `capture.multicast = no`. The sample file ships both keys commented out, so a
fresh 0.5 configuration still validates with the 0.4 binary (the console's `rollback` runs that check); once the
operator writes either key, 0.4 refuses the file and `rollback` says so before changing anything.

`limit.cooldown` is the length of the pause at the guard's last level (and of the `ebpf` unhooking); every
other step back toward full capture needs a fixed 10 minutes of calm. The sample file sets `user = nobody`, the
recommended account; without the line the agent stays root (the installer comments it out when the host has no
such user).

### 4.3 Exporters

`collector` defines exporter `default`. Up to 3 more: `exporter.<name>.<key>`.

| Key | Default (inherited from) | Values |
|---|---|---|
| `exporter.<name>.collector` | required | host:port |
| `exporter.<name>.format` | `export.format` | `ipfix`, `netflow9`, `sflow` |
| `exporter.<name>.observation_domain` | `export.observation_domain` | 0-4294967295 |
| `exporter.<name>.max_datagram` | `export.max_datagram` | 256-1472 |
| `exporter.<name>.presence_packets` | `export.presence_packets` | 0, 1 |
| `exporter.<name>.ifindex` | `export.ifindex` | bool |
| `exporter.<name>.source` | `export.source` | IP address |

Rules (all exit 78):

| Rule | Message |
|---|---|
| name is 1-16 of `[a-z0-9_]` | `exporter names are 1 to 16 of a-z, 0-9 and _` |
| `default` is reserved | `the name 'default' is reserved for the 'collector' key` |
| known sub-key | `unknown key 'exporter.x.y' (collector, format, observation_domain, max_datagram, presence_packets, ifindex, source)` |
| `.collector` present | `exporter.x: no exporter.x.collector (host:port): every exporter needs one` |
| at most 4 including `collector` | `5 exporters ('collector' counts as one): at most 4`; a fifth `exporter.<name>` stops the reading at its line (0.5): `line N: exporter.e.collector: more than 4 exporters ('collector' counts as one): at most 4` |
| no two with the same collector **string** and format | `exporters 'a' and 'b' both send ipfix to host:port` |
| `source` is an IP | `exporter.x.source: '<v>' is not an IP address` |
| `collector` and `.collector` are host:port with a port 1-65535 (0.5: for every command; before, only `run` refused it and `check` gave a FAIL on the collector address) | `line N: exporter.x.collector: '<v>' is not host:port with a port 1..65535` |
| at `run`: `source` is local and of the collector's family | FAIL in the check of the route to the collector (C08), then `exporter.x.source: source <ip> is not an address of this host` |

Inheritance is resolved after the whole file is read. Order: `default` first, then named exporters in order of
first appearance. One flow table and one `export.interval` for all; each exporter has its own socket, encoder,
sequence numbers and collector state.

### 4.4 Examples (valid)

Three collectors, three formats:

```
collector = 192.0.2.10:4739
export.format = ipfix
exporter.nf.collector = 192.0.2.20:2055
exporter.nf.format = netflow9
exporter.nf.observation_domain = 42
exporter.sf.collector = 192.0.2.30:6343
exporter.sf.format = sflow
```

Two IPFIX collectors, fixed source address, interface indexes on one:

```
collector = 192.0.2.10:4739
export.source = 192.0.2.50
exporter.lab.collector = 198.51.100.40:4739
exporter.lab.ifindex = yes
```

Named exporters only, counts from connection tracking, evidence every 10 minutes:

```
collector =
exporter.prod.collector = 192.0.2.10:4739
exporter.backup.collector = 192.0.2.11:4739
conntrack.accounting = enable
log.stats_interval = 600
```

### 4.5 Sampling (optional, switch-style)

`capture.sampling = N` (default 1: every packet counted, the templates and records of 0.4). From 0.5 it works as on
a switch, without hiding any conversation:

- **Where:** only the `packets` source with `capture.profile = full`, on Linux 3.16 or later. With `light` (which
  reads only TCP openings, UDP and ICMP), with `ebpf`, `sockets` or `conntrack`, nothing is sampled and every packet
  is counted.
- **What:** 1 in N TCP packets, at random. The kernel always passes TCP openings (SYN and SYN-ACK), UDP, ICMP,
  multicast and broadcast, so every conversation is seen and oriented exactly; an opening is then counted only if
  it wins its own draw in the agent, so every TCP packet counts with the same probability 1/N.
- **How it is reported** (as the standards define it, the way a switch does): counters are raw (as counted). In IPFIX
  and NetFlow v9 every record names its sampler in its last field (templates 260-263, used only while sampling is
  applied): IPFIX selectorId (302), NetFlow v9 FLOW_SAMPLER_ID (48), 4 bytes. Sampler 1 is TCP, sampled at random
  1 in N; sampler 2 is the rest (UDP, ICMP, groups and presence records), 1 in 1: exact. The sampler table travels
  with the templates at every export, in the same datagram, as options template 264 with two records:
  - IPFIX (RFC 7011, RFC 5476 section 6.5.2): Options Template Set (3), scope selectorId (302, 4 bytes), then
    selectorAlgorithm (304, 2 bytes) = 4 (uniform probabilistic sampling) and samplingProbability (311, 8 bytes,
    float64) = 1/N for sampler 1 and 1.0 for sampler 2.
  - NetFlow v9 (RFC 3954 sections 6.1 and 6.2): Options Template FlowSet (1), scope System (type 1, 4 bytes, the
    source ID), then FLOW_SAMPLER_ID (48, 4), FLOW_SAMPLER_MODE (49, 1) = 2 (random) and
    FLOW_SAMPLER_RANDOM_INTERVAL (50, 4) = N for sampler 1 and 1 for sampler 2; 2 bytes of padding.
  The collector looks up the record's sampler and multiplies. NetFlow v9 has no mode more precise than "random";
  IANA equates it with IPFIX algorithm 3, while IPFIX uses 4, the exact one for a per-packet draw.
- **sFlow (a limit):** sFlow has no sampler table and cannot be standard here: it carries packet samples, and the
  table has already aggregated them into one record per conversation. It keeps `sampling_rate` = packets x N, one
  sample per record (a record counted with 0 packets goes with rate 1 and length 0): totals come out right, but N
  does not travel on its own and the rate changes from sample to sample. Whoever needs the standard report uses
  IPFIX or NetFlow v9.
- **Zero-packet records:** with N = 10 a TCP connection of 12 packets is counted with 0 packets about 28 % of the
  time (0.9^12); the record is still sent. Set `export.presence_packets = 1` alongside (the startup check of sampling
  suggests it): such a record then says 1 packet with sampler 2 (1 in 1). Some collectors drop records of 0 packets.
- **Without `sockets` or `conntrack`:** an established TCP connection with few packets in an interval may be missing
  from that interval (as with `light`); the startup check says so.
- **Savings:** CPU is saved only on TCP data with the full profile; UDP, ICMP and openings cost as before, so the
  default `light` profile gains nearly nothing.
- **IPFIX sequence:** the two records of the sampler table are data records, so while sampling is applied the
  sequence number advances by 2 more at every head and no longer matches `exported=` in the statistics line.
  NetFlow v9 still counts datagrams (its header `count` includes the options template and its records).
- **Accuracy measured** (`tests/e2e/run-sampling-lima.sh`, N = 10, x86_64 emulated, four saved runs in
  `tests/e2e/results/0.5.0/e2e-sampling-x86_64-{1..4}`, of an earlier build that carried the rate in each record
  instead of the sampler table; the draw and the counters are the same): 0 of 1000 conversations lost in the three
  formats; a transfer of 165 000 to 214 000 packets within 1.8 % in packets and 2.2 % in bytes; the sum of 500 short
  connections within 6.5 %. The layout with the sampler table was decoded by tshark without a VM
  (`tests/e2e/sampler-tshark.sh`: 0 malformed, 0 sequence warnings, the table in every head, sampler 1 or 2 on every
  record; `tests/e2e/results/0.5.0/sampler/`); the release gate runs with it are in the 0.5.0 validation report.
- **Bursts above the receive queue (a limit, not a sampling error):** the counts are exact for what the agent
  reads. A burst that arrives faster than the kernel receive queue of the agent's socket can hold is dropped by the
  kernel in that queue, after the sampling filter, and the counters of that interval come out low. The queue is
  capped by `net.core.rmem_max` (about 208 KB by default, whatever `capture.rcvbuf_kb` asks for); the startup check
  of the packets source already warns when the kernel gave less than half of what was asked. The drops are counted
  in `queue_drops` (stats line, stop line and status file, including the last partial interval) and the log warns
  "packets are being dropped in the agent's own queue". It is the same guard as without sampling: raising
  `net.core.rmem_max` is the administrator's decision (the agent never changes sysctl). A measurement of accuracy
  with `queue_drops` above 0 is not valid: `tests/e2e/run-sampling-lima.sh` reports such a phase as "not valid for
  measuring accuracy" instead of a sampling failure.
- A collector that ignores the sampler table sees TCP counters N times lower. A collector that keeps a single rate
  per exporter scales either UDP or TCP wrong, depending on which sampler record it takes.
- **The collector of reference:** it accepted templates 260-263 when they carried the old per-record sampling
  interval; the layout with the sampler id and options template 264 has **not been tested against it yet** (it is
  the kind of template its parser had trouble with). With N = 1, the default, it receives nothing new.

## 5. CLI

```
flow-agent run    [--config FILE] [--daemon] [--supervise] [--pidfile FILE]
flow-agent probe  [--config FILE] [--seconds N]
flow-agent check  [--config FILE] [--send-test]
flow-agent status [--config FILE]
flow-agent inventory [--format text|json|csv|csv-row]
flow-agent accounting status|enable|restore [--config FILE]
flow-agent version            (also --version, -V)
```

Default config: `/opt/flow-agent/flow-agent.conf`. If it does not exist and `--config` was not given, `probe`,
`check` and `status` use built-in defaults; `run` fails. Unknown argument: usage on stderr, exit 64 (`-h`/`--help`:
exit 0).

| Command | Behaviour | Output | Exit |
|---|---|---|---|
| `run` | the agent (log to `log.dir`) | log only | 0 clean stop; 78 config error; 2 no source; 3 RSS over `limit.rss_mb`; 1 daemonize failure |
| `run --daemon` | forks, `setsid`, `chdir /` before running | - | as above |
| `run --supervise` | parent restarts the worker (60 s doubling to 3600 s); stops on 0, 78 or a stop signal | - | worker's |
| `run --pidfile FILE` | writes the pid; removed at exit. A relative path is made absolute against the current directory before `--daemon` changes to `/` (0.5; before, it wrote nothing and said nothing). A pid file that cannot be written: `cannot write the pid file <path>: <error>` in the log (and on stderr without `--daemon`), and the agent does not start. Without `--supervise` the worker, once it switched to `user`, may not be allowed to remove the pid file at exit (a root directory); the SysV script uses `--supervise`, whose root supervisor removes it | - | 1 when the pid file cannot be written (with `--daemon` the command itself has already returned 0); 64 when a relative path has no current directory |
| `check` | read-only checks; captures nothing | header (`flow-agent <v> check on <kernel>`, `config: ...`, the configuration summary) then one line per check | 1 if any FAIL, else 0; 78 config error |
| `check --send-test` | also sends one template datagram per exporter and waits 1 s for an error (the check of the collector's answer, C10) | same | same |
| `probe` | observes N s (5-3600, default 60; out-of-range values are clamped), exports nothing | flow table (`proto client server:port packets bytes`; ICMP shown as `echo 8/0`, `unreachable 3/3`, `type T/C`), then `observed ...`, `own cost: ...`, `conntrack source: ...`, `ebpf source: ...`, `sampling: ...` when relevant; log lines on stderr | 0 |
| `status` | prints the status file (first 64 lines, control characters replaced by `?`) then `fresh: updated N s ago, limit M s` or `stale: ...` / `not running (state=...)` | key=value lines | 0 running and fresh (updated within 2 x `log.stats_interval`); 3 otherwise or no file |
| `inventory` | no config, no root; format 1, unchanged since 0.1.1 (the installer and scripts parse it) | `version=1`, `hostname`, `os`, `kernel`, `arch`, `bridges`, `interfaces`, `ifindex=<name>:<index>,...` | 0 |
| `inventory --format text\|json\|csv\|csv-row` | (0.5.1, `docs/SPEC-0.5.1.md`) what this host is, to register it in a central console: identity, IPv4 default route and the management IP, out-of-band management controller (BMC), interfaces and addresses, what is left out (loopback, link-local). No config, no root; as root, on a host whose kernel already has an IPMI device, it also reads the controller's own address over IPMI (read-only, at most 3 s, section 1). Writes nothing | `text`: a block for people; `json`: one line; `csv`: header and one row; `csv-row`: the row alone | 0; 64 unknown format, or `--format` with another command |
| `accounting status` | | `available`, `current`, `previous`, connection count, table size, cost in KB | 0 |
| `accounting enable` | 0 -> 1 after saving 0 in `state.dir/accounting.previous`; no-op if already 1 | message | 0 ok; 1 failed; 2 not root; 3 host does not track connections |
| `accounting restore` | writes the saved value, deletes the file | message | 0 ok; nonzero on failure |
| `version` | | `flow-agent 0.5.0` | 0 |

## 6. Startup checks

Line format: `check <ID> <ok|info|warn|FAIL> <name>[ [<exporter>]]: <message>[ | do: <action>]`. Printed by `check`
and logged at every start (FAIL as ERROR, warn as WARN). The four collector checks (C07 to C10) repeat per exporter,
tagged when there are several or a named one. The ID column is the identifier printed in each line.

| ID | Name | Condition | Level | Action |
|---|---|---|---|---|
| C01 | kernel | kernel below 3.2 | warn (else info) | none |
| C02 | privileges | packet socket cannot open | warn; FAIL if `packets` is the only source; info if not configured | run as root or add a source |
| C03 | packets source | receive buffer below half of `capture.rcvbuf_kb` | warn | raise `net.core.rmem_max` (administrator) if `queue_drops` grow |
| C04 | sockets source | `/proc/net/tcp` unreadable | warn | mount `/proc` |
| C05 | scope | no non-loopback address | FAIL (bridges: info) | configure an address; `capture.scope = containers` |
| C06 | interfaces | report only | info | - |
| C07 | collector address | collector does not resolve | FAIL | fix the named key or DNS |
| C08 | collector route | no route; bad `source` | FAIL | add a route; fix `source`; register the reported source IP at the collector |
| C09 | mtu | largest datagram > MTU | warn | set the named `max_datagram` to the suggested value |
| C10 | collector answer | refused, ICMP unreachable, local firewall, no ARP answer (only at service start or `--send-test`) | warn (not run: info) | start the collector / fix port, route, firewall, VLAN |
| C11 | clock | year < 2024 or kernel unsynchronized | warn | enable NTP |
| C12 | log | log dir not writable, or free < 2 x cap | warn (never FAIL) | fix permissions or space |
| C13 | limits | a limit could not be applied | warn | read the message |
| C14 | user | `user` does not exist | FAIL | create the user or remove `user` |
| C15 | conntrack source | table unreadable, or larger than `capture.conntrack_max_lines` | warn (not configured / not tracked: info) | run as root; raise the limit |
| C16 | ebpf source | cannot load (reason given, e.g. `lacks CAP_BPF`) | warn (not configured: info) | systemd: the drop-in of section 3.6 (`bash install.sh --install` writes it); add `packets` |
| C17 | counters | `counters=none` | warn (`partial`: info) | accounting, `ebpf`, or `packets` + `full` |
| C18 | sampling | `capture.sampling` > 1: applied to TCP by the `packets` source (ok, with the advice to set `export.presence_packets = 1`); not applied with `light` or `ebpf` or table sources (info, with the reason); the kernel lacks the extension (one reason for every kernel older than 3.16, however the test sees it; 0.6), or the test on a local socket pair could not run (warn, naming the real cause) | never FAIL | none needed to keep running; Linux 3.16 or later for sampling; if the test could not run, look for a security policy (seccomp, SELinux, AppArmor) |
| C19 | update | what the last `flow-agent-tui update check` found, read from `<state.dir>/update-status` (no network; 1 KB at most, strict) | ok: installed is the latest published; info: never looked, a newer version (`X is available, installed Y`), last search failed, file not readable; never warn or FAIL | `flow-agent-tui update check` / `update fetch` |
| C20 | protocols | what is reported (`capture.protocols`, `capture.multicast`) and which of the sources in use see ICMP (`packets` and `ebpf`: every message; `conntrack`: the echo requests the kernel tracks; `sockets`: none) | info; warn when ICMP is listed and no source in use sees it | add `conntrack`, `packets` or `ebpf`, or leave `icmp` out |

Note: `flow-agent check` run by hand as root outside the systemd unit has every capability and may report the check
of the ebpf source as ok although the service cannot load `ebpf`. Trust that line (`check C16`) in the service's log.

## 7. Machine-readable output

### 7.1 Status file

`<log.dir>/status`, `key=value`, rewritten atomically (`status.tmp`, then a rename) at start, every
`log.stats_interval`, when local addresses change, when the state of a collector changes (0.5: right after the export
cycle that changed it, only on the transition, so `collector_state` is never older than one `export.interval`) and at
stop. A write that fails removes `status.tmp` (a full disk used to leave one of 0 bytes) and logs one WARN per cause
(`cannot write the status file: ...`), then `the status file is written again` when it works. Look keys up by name.
Order:

| Key | Value |
|---|---|
| `version` | agent version |
| `pid` | worker pid |
| `started`, `updated` | UTC `YYYY-MM-DDThh:mm:ssZ` |
| `state` | `running` or `stopped` |
| `level` | guard level 0-3 |
| `collector` | destination; several: comma separated, exporter order |
| `collector_state` | `ok`, `refused`, `unreachable`, `blocked`, `error`; several: the worst (error > blocked > unreachable > refused > ok) |
| `source_address` | source IP of the first exporter |
| `last_export` | last cycle in which some datagram left, or `never` |
| `flows` | flows in the table |
| `packets` | packets read |
| `exported` | records exported (several exporters: per cycle, the maximum over exporters, summed) |
| `datagrams`, `send_errors` | totals (several exporters: sums). `send_errors`: every error the kernel reported for the exporter's socket, on a send or afterwards (an ICMP rejection that arrived after the send returned, 0.6); `datagrams`: sends that the kernel accepted, delivered or not |
| `queue_drops`, `table_full`, `out_of_scope` | drops in the agent's queue (0.5: the final status written at stop includes those of the last partial interval), flows dropped (table full), packets out of scope |
| `cpu_pct`, `rss_kb` | own CPU (% of one core, last interval), resident memory |
| `checks_fail`, `checks_warn` | counts at the last start |
| `conntrack_lines`, `counters`, `ebpf_flows` | last conntrack pass lines; `ebpf`/`packets`/`conntrack`/`partial`/`none`; last eBPF map entries |
| `exporter.<name>` | one per exporter incl. `default`: `<host:port> format=<f> ifindex=<yes\|no> state=<s> source=<ip> datagrams=<n> send_errors=<n> exported=<n> interval_datagrams=<n> interval_send_errors=<n> interval_exported=<n>` (interval = last complete `log.stats_interval`, 0 before the first) |
| `sampling` | `<applied> requested=<N> source=<packets\|ebpf\|none> reason=<text, may be empty>`; 0.5 reasons: `the ebpf source counts every packet in the kernel and does not sample`, `capture.profile = light reads only TCP openings, UDP and ICMP, which are never sampled`, `the sources in use read tables and do not see packets`, or why the kernel test failed |
| `protocols` | 0.5: `<capture.protocols as applied> multicast=<yes\|no>`, e.g. `tcp,udp,icmp multicast=yes` (UDP is left out when `capture.udp = no`) |
| `bridges`, `interfaces` | as in `flow-agent inventory` |
| `update` | 0.5, last key: `unknown` (no `update-status`, or no version in it), `current`, or the newer published version; read again at every write. A change to a newer version is also logged once: `update: X is available (installed Y)` |

### 7.2 Log

`<log.dir>/flow-agent.log`, rotated to `.1`..`.<log.keep>` at `log.max_kb`. Line: `<UTC timestamp> <LEVEL padded
to 5> <message>`, levels `ERROR`, `WARN`, `INFO`, `DEBUG`. Newlines in messages are replaced by spaces.

| Line | When |
|---|---|
| `flow-agent 0.5.0 starting on <kernel>: collector=... sources=...[ sampling=1/N] ... udp=.. ipv6=.. protocols=tcp,udp,icmp multicast=yes ... format=...` | start |
| `check C..` | start |
| `stats level=.. packets=.. unparsed=.. out_of_scope=.. flows=.. exported=.. datagrams=.. send_errors=.. queue_drops=.. table_full=.. throttled_s=.. cpu_pct=.. rss_kb=.. conntrack_lines=.. counters=.. ebpf_flows=..` | every `log.stats_interval` |
| `stats collector[ [<name>]] state=<s> datagrams=<n> send_errors=<n> exported=<n> interval_s=<n> interval_datagrams=<n> interval_send_errors=<n> interval_exported=<n>` | every `log.stats_interval`, one per exporter, after the line above; no tag when `collector` is the only exporter |
| `collector[ [<name>]] state <old> -> <new>: <why>` | WARN, on change |
| `collector[ [<name>]] accepting again after <s> s; <n> datagrams were not delivered` | INFO, back to ok |
| `collector[ [<name>]] socket recreated: <route>` | after 3 error cycles or a source address that moved |
| `capture level is now <n> ...` | guard change |
| `counters=<new> (was <old>): ...` | counter capability change |
| `local addresses changed: ...` | address change |
| `the flow table is full (...)` / `the flow table has room again` | table full |
| `resident memory <kb> KB is over the limit of <mb> MB: ...` | before exit 3 |
| `flow-agent stopped: packets=.. exported=.. send_errors=.. queue_drops=..` | stop; `queue_drops` is the total since start, including the last partial interval (also in the final status file, 0.5) |
| `log file <path> refused (<type>, <n> links, owner uid <uid>): moved to <path>.1 and a new log started; ...` | WARN, when the current log is not a plain file of the agent's (a link or a hard link planted there): set aside, never written into (0.5) |
| `cannot write the status file: <error>; 'flow-agent status' reads it as stale until it can (said once per cause)` | WARN, once per cause (0.5) |
| `the status file is written again` | INFO, after the line above |
| `cannot write the pid file <path>: <error>; not started` | ERROR, `run --pidfile`, then exit 1 (0.5) |

### 7.3 Exported records

One record per (client, server, server port, protocol) per export cycle; client = initiator. Source port = last
client ephemeral port seen. TCP, UDP and, from 0.5, ICMP and ICMPv6, multicast and broadcast (`capture.protocols`,
`capture.multicast`). Each exporter sends its templates before its data every cycle; ICMP needs no other template.

- **ICMP** (protocol 1, ICMPv6 58): source port 0; the destination port carries type x 256 + code, the convention of
  network equipment. An echo request and its reply are one conversation from who asks: port 2048 (type 8) or, in
  ICMPv6, 32768 (type 128); so are the old timestamp, information and address-mask pairs. Any other message
  (destination unreachable, time exceeded, neighbor discovery ...) goes from who sends it to whom it is sent, with
  its type and code, e.g. port unreachable = 771 (3 x 256 + 3). `flow-agent probe` shows them as `echo 8/0`,
  `unreachable 3/3`. Never sampled.
- **Multicast and broadcast** (224.0.0.0/4, ff00::/8, 255.255.255.255 and the broadcast address of each local IPv4
  subnet): client = the sender, server = the group or broadcast address, server port = the UDP destination port.
  In scope when this host sent it or received it on one of its interfaces (promiscuous mode is never on). A busy
  segment adds one record per sender and group. Never sampled.
- **Anycast** cannot be told from unicast on the host: an anycast address is reported as any other address.
- **Several agents on one segment:** each agent reports the broadcasts and multicasts it receives (also groups it
  did not join, when their datagrams reach its interfaces), so **the same conversation reaches the
  collector once per agent of the segment**. The collector cannot tell they are the same. Where that is a nuisance,
  `capture.multicast = no` on the hosts that need not report received groups (they still report what they send, as
  any UDP).
- **A collector that drops ICMP:** some collectors treat ICMP records (source port 0, type x 256 + code as the
  destination port) as invalid data and **write a line in their log for every such record they receive**. For
  such a collector set `capture.protocols = tcp,udp`.

| Field | IPFIX IE (bytes) | NetFlow v9 type (bytes) | sFlow v5 (`flow_sample` + `sampled_ipv4`/`sampled_ipv6`) |
|---|---|---|---|
| client address | 8 sourceIPv4Address (4) / 27 sourceIPv6Address (16) | 8 / 27 | src_ip |
| server address | 12 / 28 | 12 / 28 | dst_ip |
| client port | 7 (2) | 7 (2) | src_port |
| server port | 11 (2) | 11 (2) | dst_port |
| protocol | 4 (1) | 4 (1) | protocol |
| bytes | 1 octetDeltaCount (8) | 1 IN_BYTES (8) | length = average packet size |
| packets | 2 packetDeltaCount (8) | 2 IN_PKTS (8) | `sampling_rate` = `sample_pool` = packets x the record's sampling N (min 1) |
| start, end | 152, 153 milliseconds since epoch (8 each) | 22 FIRST_SWITCHED, 21 LAST_SWITCHED, sysUptime ms (4 each) | not carried |
| with ifindex | 10 ingressInterface, 14 egressInterface (4 each), appended | 10, 14 (4 each), appended | `input`, `output`, `source_id` = type 0 + index |
| with sampling applied (0.5) | 302 selectorId (4), last: 1 or 2 | 48 FLOW_SAMPLER_ID (4), last: 1 or 2 | in `sampling_rate` (above) |

| Template ID (IPFIX and NetFlow v9) | Layout |
|---|---|
| 256 | IPv4 |
| 257 | IPv6 (only with `capture.ipv6 = yes`) |
| 258 | IPv4 + ifindex |
| 259 | IPv6 + ifindex |
| 260-263 | 256-259 + the sampler id (IPFIX 302, NetFlow v9 48) last; only while sampling is applied, for every record of the exporter |
| 264 | options template of the sampler table (section 4.5); only while sampling is applied, with the templates, in every head (each export cycle, the collector answer check and `check --send-test`) |

IPFIX: no padding; no options templates except 264 while sampling is applied; the sequence number counts data
records, and the 2 records of the sampler table are data records, so while sampling is applied it advances by 2 at
every template message (also those of the collector check C10 and `check --send-test`) and no longer matches the
`exported=` count of the statistics line. Observation domain = `observation_domain`. NetFlow v9: source ID = `observation_domain`; sysUptime wraps every 49.7 days. ifindex
direction: host is server -> ingress = interface, egress = 0; host is client -> ingress = 0, egress = interface;
neither local -> ingress. Records without counts: 0 packets, 0 bytes (`presence_packets = 1`: 1 packet).

## 8. Runtime behaviour

- **Start:** apply nice, `oom_score_adj` 500, address space cap; open `ebpf`, `packets`, `conntrack` as root;
  apply `conntrack.accounting = enable`; switch to `user` (setgroups, setgid, setuid; no capabilities kept);
  open exporters; run checks (the check of the collector's answer, C10, sends one template message per exporter);
  write the status file. A configured
  `source` that is not local: exit 78.
- **Export cycle** (every `export.interval`): drain the table; build the records once; for each exporter, send
  templates then data (paced: 1 ms pause every 20 datagrams); update per-exporter counters and collector state from
  send errors and pending ICMP errors. **No retention:** nothing is kept for a collector that is down; its records of
  that cycle are lost; the other exporters are unaffected. A silently dropping collector looks `ok`.
- **Final flush:** at stop, one last export cycle.
- **Guard:** CPU budget per 1 s window (`limit.cpu_percent`): reading stops when spent. `packets` levels: 0
  configured profile, 1 light, 2 TCP openings + incoming only, 3 paused for `limit.cooldown`. Down one level when the
  budget is spent in 3 of the last 10 windows; up one level after 10 minutes using less than half; after a pause,
  back to level 2. `ebpf` ceiling: estimated map rate over `limit.packets_per_second` for 3 cycles -> incoming only;
  over 4x for 3 cycles -> unhooked for `limit.cooldown`; one step back after 10 calm cycles.
- **Memory:** table capped by `flows.max` (88 bytes per entry); RSS over `limit.rss_mb` -> exit 3 (the service
  restarts it). systemd adds `MemoryMax=64M`, `CPUQuota=10%`, `TasksMax=16`.
- **Signals:** SIGTERM, SIGINT -> clean stop (final flush, status `state=stopped`); SIGHUP and SIGPIPE ignored (no
  reload: restart to apply a new configuration).
- **Restart:** systemd `Restart=on-failure` every 60 s, not after 78, at most 5 starts in 600 s. SysV: the
  supervisor (section 3.6).

## 9. Console (`flow-agent-tui`)

Terminal UI over SSH, no curses. Read-only without root. Reads the status file, the log and `flow-agent.conf`;
never talks to the agent process. Screens: 1 Status, 2 Logs, 3 Troubleshoot, 4 Config (edit; `+`/`-` add or delete
an exporter), 5 Update.

Language (0.6): English or Spanish. `--lang en|es`, then `lang =` in `/opt/flow-agent/tui.conf`, then the session
(`LC_ALL`, `LC_MESSAGES`, `LANG` = `es_...` gives Spanish), then English; `L` switches for the session. Only the
console's own words are translated: keys, values, check and log lines, the output of the agent's commands, the
configuration comments, update steps and everything written to files stay in English. Without UTF-8 in `LC_ALL`,
`LC_CTYPE` or `LANG` the screens are plain ASCII. The scripted commands print English whatever the session says;
`report --lang es` is the only exception. Details: `docs/TUI.md`, Language.

```
echo 'lang = es' > /opt/flow-agent/tui.conf && chmod 644 /opt/flow-agent/tui.conf   # Spanish console on this host
LC_ALL=C.UTF-8 /opt/flow-agent/flow-agent-tui --lang es                              # accents over a POSIX session
```

| Console action | Agent command or file it uses |
|---|---|
| Status, scripted `report` | status file; `flow-agent version` |
| Troubleshoot `c` / `t` | `flow-agent check` / `flow-agent check --send-test` |
| Troubleshoot `p` | `flow-agent probe --seconds N` (5-600) |
| Troubleshoot `I` | `flow-agent inventory` |
| Troubleshoot `a` / `A` | `flow-agent accounting status`, `enable` / `restore` |
| Config save | writes `flow-agent.conf.new`, validates with `flow-agent check --config`, backup, atomic replace |
| Update | signed `SHA256SUMS` next to the binary (`SHA256SUMS.minisig`, release keys built into the console), `<new> version` (must be the signed version), `<new> check --config`, replace, restart, wait up to 45 s for `state=running` with the new version, roll back otherwise |
| Roll back | `<prev> check --config` (refused on 78), swap, restart, verify |
| Service keys `s`/`S`/`r` | `systemctl` or `/etc/init.d/flow-agent` |

Scripted: `flow-agent-tui report` (exit 0 running and fresh, 3 otherwise), `bundle`, `update FILE [--yes]`,
`verify PACKAGE_DIR`, `update check` (exit 5: a newer version), `update fetch [VERSION]`, `proxy show|set|reset`, `revoked show|import DIR`,
`rollback [--yes]`, `version`; options `--dir DIR` and, for the interactive console and `report`, `--lang en|es`. Exit codes: 0 ok (or up to date), 1 failed, 2 usage, 3 not
running, 4 root needed, 5 a newer version is available (`update check`). A file named `check` or `fetch` is given as
`./check` or `./fetch`. Everything the console's commands print goes through the same filter of control characters
as its screens (0.5): an escape sequence in `update.conf` or in a server's answer never reaches the terminal. A
package without a signature is refused with "nothing changed" on the second line, the commands to verify it by hand
and the public keys the console trusts (docs/SPEC-0.5.md 6.3). Status screen rows added in 0.5: Protocols (from the status key `protocols`) and Update
(`current`, `unknown`, or the newer version, with "5 Update, d: download it"); the title bar of every screen shows
`update X available` when the last search found one. Sampling row, when applied: `1 in N TCP packets counted, source
packets` and underneath, in the words of the startup check of sampling, `TCP openings, UDP, ICMP, multicast and
broadcast are always read` and `TCP exported as counted: sampler 1 = 1 in N (sFlow: in sampling_rate)`. Update
screen (5): Source and, on the row underneath, Via (from `update.conf`: the source; `direct` or the proxy, and
`ca_file`; two rows so that they fit 120 columns), Last search
(when, via, result), keys `c` (`update check`, up to 40 s) and `d` (`update fetch`, asks for a version; empty = the
newest), besides Enter, `f`, `b`, `R`. Config screen: `z` discards the working copy and reads the file again. The Config screen also lists the keys of this version that the file lacks (on a host upgraded from 0.3:
`capture.sampling`, `export.ifindex`, `export.source`) with their built-in value; Enter adds one (0.5). A change
made on disk while the screen has unsaved edits is never overwritten without asking (0.5).

### 9.1 Updates over the network (0.5)

Only on an operator command (`update check`, `update fetch`, keys `c` and `d` of screen 5): nothing is scheduled.
A cron line for whoever wants a daily search (exit 5 = a newer version; the agent then shows it in its startup check of updates (C19), its status
`update=` and one log line):

```
17 6 * * * root /opt/flow-agent/flow-agent-tui update check >/dev/null 2>&1
```

`/opt/flow-agent/update.conf` (root, 644, read by the console only; missing file = these defaults):

```
source  = https://raw.githubusercontent.com/roschereric/flow-agent/main    # or http(s)://mirror/path with the same tree
proxy   =      # [http://]host:port; empty = direct; with a proxy, every connection goes through it, never directly
ca_file =      # extra PEM roots (a proxy that inspects TLS); readable by the agent's user
```

Unknown keys are warned about and ignored. Change the proxy with `flow-agent-tui proxy set http://10.0.0.1:3128`,
remove it with `flow-agent-tui proxy reset`, show everything with `flow-agent-tui proxy show`.

The published tree: `releases/LATEST` (`version=`, `date=`) and `LATEST.minisig`; `releases/<v>/flow-agent-<v>.tar.gz`,
`SHA256SUMS`, `SHA256SUMS.minisig`; `releases/minisign.pub`. An internal mirror copies that tree as it is: the
signatures give the trust, so plain `http://` is enough.

The downloader `/opt/flow-agent/flow-agent-fetch` runs as the agent's `user` (else `nobody`), never as root, with an
empty environment (`http_proxy` and the like are ignored): HTTP/1.0 GET, `CONNECT` through the proxy for https, TLS
1.2/1.3 validated against roots built into it plus `ca_file`. Exit codes: 0 ok, 2 usage or root, 3 connection or
time, 4 proxy (refused, 407: no proxy authentication, allow this host's address on the proxy), 5 TLS (with a
message about the clock when the certificate is not yet or no longer valid at this host's time: see the clock check, C11), 6 HTTP
status other than 200, 7 too large. The proxy must allow this host to `raw.githubusercontent.com:443` (or the
mirror). Tell the security team: a new binary that opens HTTPS from this host, on request.

**Revoked keys.** `releases/REVOKED` (+ `.minisig`) lists release keys that must not be trusted any more; the
console downloads and verifies it before `LATEST`, stores what it learns in `<state.dir>/revoked-keys` (it only
grows) and refuses every signature by a revoked key, also for local packages. Without network: copy `REVOKED` and
`REVOKED.minisig` next to the package (`update FILE` stores them first) or run `flow-agent-tui revoked import DIR`.
`flow-agent-tui revoked show` lists the keys and their state. Key rotation and what happens if both keys are lost:
`docs/SPEC-0.5.md` 4.6 (both lost: reinstall every host with `install.sh` from a package verified by other means).

`update check` writes `<state.dir>/update-status` (`checked`, `result=available|current|failed`, `installed`,
`latest`, `index_date`, `source`, `via`, `error`); a failure keeps the last `latest`. `update fetch [VERSION]`
leaves `updates/flow-agent-<v>/`, verified, and prints the `update FILE --yes` command; it installs nothing.

## 10. Recipes

### Install with two collectors

```
tar -xzf flow-agent-0.5.0.tar.gz -C /opt && cd /opt/flow-agent-0.5.0
sha256sum -c SHA256SUMS
bash install.sh --check
bash install.sh --install --collector 192.0.2.10:4739 --no-start
cat >> /opt/flow-agent/flow-agent.conf <<'EOF'
exporter.second.collector = 192.0.2.20:2055
exporter.second.format = netflow9
EOF
/opt/flow-agent/flow-agent check --config /opt/flow-agent/flow-agent.conf --send-test
systemctl start flow-agent            # SysV: /etc/init.d/flow-agent start
bash install.sh --status | tail -1    # expect: FLOW-AGENT-RESULT ... state=running rc=0 collector=ok
bash install.sh --status | grep '^FLOW-AGENT-INVENTORY'   # register the host in the central console (section 3.7)
```

### Register the host in the central console

Mandatory after installing and verifying (section 3.7). On the host (no root needed; as root the controller's
address is read too):

```
/opt/flow-agent/flow-agent inventory --format text       # to read and copy by hand
/opt/flow-agent/flow-agent inventory --format csv        # header and this host's row
/opt/flow-agent/flow-agent inventory --format csv-row    # the row alone
/opt/flow-agent/flow-agent inventory --format json       # every fact, one line
```

The CSV always has the same 18 columns in the same order, every field quoted, one line per host:

```
hostname,name,interfaces,description,os_id,os_detail,external_data_set,external_data_reference,management_ip,management_interface,default_gateway,controller_presence,controller_ip,controller_mac,machine_vendor,machine_product,read_at,agent
"web01","web01","eth0:192.0.2.50/24;eth0:192.0.2.51/32;eth0:2001:db8::50/64;bond0.100:198.51.100.10/24","Unmanaged. Facts read on the host by flow-agent 0.5.1 at 2026-12-01T14:03:22Z.","SUSE Linux Enterprise Server 11 (x86_64) SP3","3.0.101-0.47.71-default x86_64","flow-agent","web01/00:11:22:33:44:55","192.0.2.50","eth0","192.0.2.1","present","192.0.2.200","00:11:22:33:44:77","Example Corp","Server X1","2026-12-01T14:03:22Z","0.5.1"
```

The first eight columns are the ones workload import tools of central consoles commonly take (`interfaces` as
`name:address/prefix;...`, base interface names only: an alias such as `eth0:1:192.0.2.51/24` makes such tools drop
every interface of the row). The other ten are facts those tools ignore. `external_data_reference` is
`hostname/MAC` of the default route's interface: unique even when two hosts share a host name.

Many hosts: one header, then one row per host. From a workstation with `ssh` access to each (one host per line in
`hosts.txt`; no root needed on the hosts), the loop names on stderr the hosts it could not read:

```
/opt/flow-agent/flow-agent inventory --format csv | head -1 > inventory.csv     # the header, from any 0.5.1 host or package
while read -r h; do
  ssh -n -o BatchMode=yes -o ConnectTimeout=10 "$h" /opt/flow-agent/flow-agent inventory --format csv-row >> inventory.csv || echo "$h: no inventory" >&2
done < hosts.txt
```

If the hosts were installed with their output saved, the rows are already there (`--check`, `--install` and
`--status` print them):

```
{ /opt/flow-agent/flow-agent inventory --format csv | head -1; grep -h '^FLOW-AGENT-INVENTORY-CSV ' install-*.log | sed 's/^FLOW-AGENT-INVENTORY-CSV //'; } > inventory.csv
```

Rows pasted by hand from `w` files of the console (`/opt/flow-agent/diag/inventory-<host>.csv`) go under the same
header: skip the first line of each file. Before importing, look for: the same host name twice, the same address on
several hosts (`172.17.0.1` of a container bridge, a cluster address), hosts with an empty `management_ip` (no
default route or several with the same metric) and controllers to register as hosts of their own. flow-agent does
not register anything: it never writes to that console.

### Verify that it exports

```
/opt/flow-agent/flow-agent status; echo "rc=$?"                     # rc=0 and "fresh"
grep '^exporter\.' /opt/flow-agent/log/status                        # state=ok, datagrams growing
grep 'stats collector' /opt/flow-agent/log/flow-agent.log | tail -4  # interval_datagrams > 0, interval_send_errors=0
```

Then confirm arrival at the collector (UDP gives no acknowledgement).

### Diagnose "nothing reaches the collector"

1. `flow-agent status`: rc 3 -> agent not running or stale; read the log and `journalctl -u flow-agent`.
2. `grep '^exporter\.' /opt/flow-agent/log/status`: `state=refused` (nothing listens on that port),
   `unreachable` (route/firewall on the path), `blocked` (local OUTPUT rule), `error` (other send error).
3. `flow-agent check --send-test`: read the checks of the collector address (C07, resolution), of the route (C08,
   route and source IP), of the MTU (C09) and of the collector's answer (C10, rejection).
4. `state=ok` but nothing arrives: the collector filters exporters by source IP (register the `source=` value or set
   `export.source`), a firewall drops silently, or the collector's format or port differs from `format`.
5. Records arrive with 0 packets: the check of counters (C17) says `none`; enable accounting, add `ebpf`, or use
   `packets` with `capture.profile = full`; or set `presence_packets = 1` if the collector drops zero-packet records.
6. The collector logs a discarded record for every ICMP record: set `capture.protocols = tcp,udp` (section 7.3).
7. The same multicast or broadcast conversation arrives from several hosts: expected, one per agent of the segment
   (section 7.3); `capture.multicast = no` where it is not wanted.

### Upgrade

```
tar -xzf flow-agent-0.5.0.tar.gz -C /opt && cd /opt/flow-agent-0.5.0
sha256sum -c SHA256SUMS
/opt/flow-agent/flow-agent-tui verify /opt/flow-agent-0.5.0     # from a 0.5 console; the installer runs it too
bash install.sh --install
bash install.sh --status | tail -1
```

### Look for an update, download it and install it (root)

```
/opt/flow-agent/flow-agent-tui proxy set http://10.0.0.1:3128      # only if the host goes out through a proxy
/opt/flow-agent/flow-agent-tui update check; echo "rc=$?"          # rc=5: a newer signed version; 0: up to date; 1: failed
/opt/flow-agent/flow-agent-tui update fetch                         # verified, unpacked in /opt/flow-agent/updates/flow-agent-<v>/
/opt/flow-agent/flow-agent-tui update /opt/flow-agent/updates/flow-agent-<v>/flow-agent-$(uname -m) --yes
/opt/flow-agent/flow-agent status; echo "rc=$?"                     # rc=0 and "fresh", version=<v>
```

Replace `<v>` with the version `update fetch` printed (it prints the complete command). If the unit or the init
script of the package differ from the installed ones, the console prints the `install.sh` command that installs
them.

### Report exactly what 0.4 reported

```
cat >> /opt/flow-agent/flow-agent.conf <<'EOF'
capture.protocols = tcp,udp
capture.multicast = no
EOF
/opt/flow-agent/flow-agent check --config /opt/flow-agent/flow-agent.conf
systemctl restart flow-agent            # SysV: /etc/init.d/flow-agent restart
```

After this the 0.4 binary refuses the file, so `flow-agent-tui rollback` to 0.4 refuses too (it says so before
changing anything).

### Uninstall leaving the host clean

```
cd /opt/flow-agent-0.5.0
bash install.sh --uninstall | tail -1        # expect rc=0; rc=1: run the printed restore command
test ! -e /opt/flow-agent && test ! -e /etc/systemd/system/flow-agent.service && test ! -e /etc/init.d/flow-agent && echo clean
```

### Read the evidence of collector outages

```
grep -E 'collector( \[[a-z0-9_]+\])? (state|accepting again)' /opt/flow-agent/log/flow-agent.log*
grep 'stats collector' /opt/flow-agent/log/flow-agent.log* | grep -v 'interval_send_errors=0 '
```

An outage shows as a `state ok -> <s>` line, statistics lines with `interval_send_errors` > 0 or
`interval_exported=0`, and an `accepting again after N s; M datagrams were not delivered` line. With
`log.stats_interval = 600` there is one statistics line per exporter every 10 minutes. Records of those intervals
were not kept.

## 11. Known limits

- TCP, UDP and ICMP; other protocols (SCTP, GRE ...) are not reported. IPv6 implemented but off by default; `ebpf`
  is IPv4 only (no ICMPv6 there). The `sockets` source sees no ICMP; `conntrack` sees only the echo requests the
  kernel tracks, not error messages, and not multicast the host did not join.
- Some collectors drop multicast records or treat ICMP records as invalid data: such records may be discarded
  there. `capture.protocols = tcp,udp` with `capture.multicast = no` sends only what 0.4 sent.
- At most 4 exporters and a single `export.interval`. No retention for a collector that is down.
- No encryption or authentication to the collector (UDP).
- No options templates except the sampler table (264) while sampling is applied; interface indexes are not named in
  the records (`flow-agent inventory` lists them).
- Sampling (TCP only, `packets` with `full`) saves little CPU, and its records need a collector that reads the
  sampler table (IPFIX and NetFlow v9) and multiplies; sFlow carries only the product (no sampler table); a
  collector with one rate per exporter scales UDP or TCP wrong. The sampler table has not been tested against the
  collector of reference. Not tested on kernels 3.16-4.0.
- The systemd unit itself has no eBPF capability: `ebpf` needs the drop-in that `install.sh --install` writes
  when `capture.sources` lists it (section 3.6). After adding `ebpf` in the console, run the installer again or
  write the drop-in by hand; `flow-agent check` run by hand as root cannot tell (it has every capability).
- Resident memory (`rss_kb`, `limit.rss_mb`) is read from `/proc/self/smaps_rollup` (Linux 4.14 and later, 0.6) and
  from `VmRSS` on older kernels. Before 0.6, kernels with 64 KB pages (openEuler 20.03 on aarch64) showed 64 KB; 0.6 has
  not been run on such a kernel yet. The systemd `MemoryMax` applies in any case.
- A connection that connection tracking picked up halfway may be reported reversed by the `conntrack` source.
- Binaries are not position independent (no PIE).
- The installer's roll back puts the previous agent and unit or script back, and the installer's copy and
  `run/installed-from` (0.5.1), not the console or the downloader (there is no previous copy of them).
- The `FLOW-AGENT-INVENTORY` line (format 1) prints the host name as the system gives it, control characters
  included: format 1 is kept byte for byte. Only root sets the host name; the `FLOW-AGENT-INVENTORY-CSV` line and the
  other formats are filtered.
- The CSV formats (`flow-agent inventory --format csv|csv-row`, the installer's `FLOW-AGENT-INVENTORY-CSV` line, the
  console's `w`) quote every field but do not neutralise spreadsheet formulas: a host name, system name or vendor
  string that starts with `=`, `+`, `-` or `@` is read as a formula if the file is opened in a spreadsheet. The
  values are kept as they are because import tools receive them; open the file as text, or import it with every
  column as text.
- The network update has no proxy authentication and never goes direct when a proxy is set; nothing is scheduled.
- Not tested: real production hosts; the 0.5.0 package against a real collector (only intermediate 0.5 builds, in a
  lab: template 260 accepted, ICMP dropped with one log line per record, subnet broadcast shown, 255.255.255.255
  and multicast not shown; those builds carried the rate in each record, not the sampler table); the sampler
  table and the per-record sampler against a real collector, and whether it multiplies; native x86_64 performance;
  sampling on kernels 3.16-4.0; the search for updates through a customer's real proxy (only a test proxy).

---

<sub>flow-agent is an independent open-source project, offered as is under the Apache License 2.0. It is not a product of the vendors of the collectors or consoles it works with, and they do not provide support for it.</sub>
