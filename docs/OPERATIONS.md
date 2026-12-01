# flow-agent 0.4.0: operations reference

A precise description of what flow-agent does and how to operate it, written to be processed by a program or an
automated operator as much as by a person. Every value here was checked against the source code of version 0.4.0.
Where the sample configuration or another document says something different, this file follows the code.

Conventions: `$PKG` is the unpacked package directory (for example `/opt/flow-agent-0.4.0`); the install directory
is always `/opt/flow-agent`. All commands run as root unless stated otherwise.

## 1. What it does and what it never does

flow-agent observes the TCP and UDP traffic of the host it runs on, aggregates it into one record per conversation
(client -> server:port/protocol) and exports the records over UDP to 1 to 4 collectors as IPFIX, NetFlow v9 or
sFlow v5. One static binary (musl libc linked in), one process, one thread.

It never: loads kernel modules; changes sysctl settings (one opt-in exception below); changes firewall rules,
interfaces, routes or users; enables promiscuous mode; filters, delays or modifies traffic; opens an inbound port;
stores packet contents; writes outside the paths listed below; holds flows for a collector that is down.

The one exception: connection accounting, `net.netfilter.nf_conntrack_acct`, set to 1 only when the operator runs
`flow-agent accounting enable` or sets `conntrack.accounting = enable`. The previous value is saved and restored by
`flow-agent accounting restore` or `install.sh --uninstall`.

### Everything it touches

| Path / object | Written by | Owner, mode | Content |
|---|---|---|---|
| `/opt/flow-agent/flow-agent` | installer, console update | root, 755 | agent binary |
| `/opt/flow-agent/flow-agent.prev` | installer (upgrade), console update | root | previous agent binary |
| `/opt/flow-agent/flow-agent-tui` | installer, console update | root, 755 | console binary |
| `/opt/flow-agent/flow-agent.conf` | installer (only if absent), console save | root, 644 | configuration |
| `/opt/flow-agent/log/` | installer creates; agent writes | the `user` account (root if none), 755 | `flow-agent.log`, `flow-agent.log.1`..`.N`, `status` |
| `/opt/flow-agent/run/` (`state.dir`) | installer, agent as root | root, 0700 when the agent creates it | `accounting.previous`; `flow-agent.pid` (SysV script) |
| `/opt/flow-agent/updates/` | installer | root, 700 | where new packages are unpacked for the console |
| `/opt/flow-agent/backup/` | console | root, 700 | `flow-agent.conf.<UTC time>`, last 10 |
| `/opt/flow-agent/diag/` | console | root; files 600 | diagnostic bundles, last 5 |
| `/etc/systemd/system/flow-agent.service` | installer (systemd hosts) | root, 644 | unit |
| `/etc/init.d/flow-agent` + boot links | installer (SysV hosts), via `chkconfig`, `insserv` or `update-rc.d` | root, 755 | init script |
| `/etc/systemd/system/flow-agent.service.d/ebpf.conf` | never written by the installer; the operator may add it (section 3.6); removed by `--uninstall` | root | capability drop-in |
| `net.netfilter.nf_conntrack_acct` | agent, only on request | kernel setting | 0 -> 1 |

No user is created. No cron, logrotate, syslog or `/etc/inittab` entry is added.

## 2. Platforms and requirements

| Item | Requirement |
|---|---|
| Architecture | `x86_64` or `aarch64` (`uname -m`); others: installer exits 3, nothing changed |
| Kernel | Linux; check C01 warns below 3.2. Ran on 2.6.32, 3.0, 3.10, 3.13, 4.4, 4.9, 4.19, 5.10, 5.14, 5.15, 6.1, 6.4, 6.6, 6.8 |
| Init | systemd (unit written for 219+) or SysV `/etc/init.d` with `chkconfig`, `insserv` or `update-rc.d` for boot start |
| Installer | bash 3.2+; `sha256sum` optional |
| Libraries, interpreters | none |
| Network | outbound UDP to each collector; nothing inbound |
| Disk | ~0.6 MB per binary; log at most `log.max_kb` x (`log.keep` + 1) (4 MB by default) |
| Mount | the package must be unpacked on an exec-capable file system (`/opt`) |

### Per source

| Source | Reads | Needs | Counts packets/bytes | Check |
|---|---|---|---|---|
| `sockets` | `/proc/net/tcp` every `capture.snapshot_interval` | `/proc` | no; established TCP only | C04 |
| `conntrack` | `/proc/net/nf_conntrack` or `/proc/net/ip_conntrack` every `capture.conntrack_interval` | host already tracks connections; root at start (file opened before the privilege drop) | only with `nf_conntrack_acct = 1` | C15 |
| `packets` | AF_PACKET socket with a classic BPF filter, first 128 bytes per packet | root at start (CAP_NET_RAW) | `profile = full`: yes; `light`: TCP openings and UDP only | C02, C03 |
| `ebpf` | eBPF socket filter on the agent's own socket, map read once per cycle | kernel with eBPF socket filters (loaded on 4.4+ in tests; not on CentOS 7 3.10); root at start; CAP_BPF (5.8+) or CAP_SYS_ADMIN under systemd (section 3.6); IPv4 only | yes, exact | C16 |

Selection is by trial, never by distribution name: each listed source is opened; failures are reported by their
check. If none opens, the agent exits 2 (`no capture source available`). When `ebpf` loads, a listed `packets` source
is not used and `conntrack` reports presence only; when `packets` is open, `conntrack` reports presence only.

### Sampling support (`capture.sampling` > 1, experimental)

| Source | Mechanism | Kernel |
|---|---|---|
| `packets` | classic BPF `SKF_AD_RANDOM`, tested at start on a private local socket pair | 3.16+ |
| `ebpf` | `bpf_get_prandom_u32`; if refused, the program loads unsampled | 4.1+ |
| `sockets`, `conntrack` | not applicable (tables) | - |

Without support the agent starts anyway with every packet counted and C18 warns.

## 3. Installation, upgrade and uninstall (`install.sh`)

### 3.1 Options

```
bash install.sh [--check | --install [--collector HOST:PORT] [--sources LIST] [--no-start] | --uninstall | --status]
```

| Option | Effect | Changes the host |
|---|---|---|
| `--check` (default) | read-only report: arch, kernel, init, install state, free space, `flow-agent check` with the installed config if present, else the package's; detects a noexec package directory | no |
| `--install` | install or upgrade | yes |
| `--collector HOST:PORT` | with `--install`: sets `collector` in a **new** config only. Must match `^([A-Za-z0-9._-]+\|\[[0-9A-Fa-f:.]+\]):[0-9]{1,5}$` | new config only |
| `--sources LIST` | with `--install`: sets `capture.sources` in a **new** config only. Accepts `packets`, `sockets`, `conntrack` (comma separated); `ebpf` is rejected (rc 2) | new config only |
| `--no-start` | with `--install`: install and enable, do not start | yes |
| `--status` | service status, `flow-agent status`, counters line, last 5 log lines | no |
| `--uninstall` | remove everything | yes |
| `-h`, `--help` | usage, exit 0 | no |

`--collector`, `--sources` or `--no-start` without `--install`: usage error, rc 2.

### 3.2 `--install`, step by step

1. Require root; detect init (`systemd` if systemd runs, else `sysv` if `/etc/init.d` exists, else `unknown` -> rc 3).
2. Check that the package files exist; verify them against `SHA256SUMS` (if `sha256sum` is missing: warn and go on).
   Any mismatch: rc 2, nothing changed.
3. If `/opt/flow-agent/flow-agent` exists (upgrade): note whether the service runs; copy it to `flow-agent.prev`.
4. Create `/opt/flow-agent/log` and `/opt/flow-agent/run`; install the agent (copy then rename) and, if present,
   the console; create `/opt/flow-agent/updates` (700).
5. Configuration: if `/opt/flow-agent/flow-agent.conf` exists it is **kept unchanged** (`--collector`/`--sources`
   ignored with a message). Otherwise the package's file is copied, `--collector`/`--sources` applied, and the
   `user = ...` line commented out if that user does not exist.
6. `chown` the `log/` directory (not recursively) to `user`, or to root if there is none.
7. Install the unit (`systemctl daemon-reload`) or the init script.
8. Run `flow-agent check --config /opt/flow-agent/flow-agent.conf`. Any `FAIL`: stop and disable, rc 4.
9. If neither `collector` nor any `exporter.<name>.collector` is set: print how to start, rc 0 (not started).
10. Enable at boot (systemd, or the first of `chkconfig`, `insserv`, `update-rc.d`); none or failure: rc 5 at the end.
11. Unless `--no-start`: remove a stale status file, start (or restart on upgrade), wait for a fresh status file,
    print the verdict.

### 3.3 Upgrade

Same command (`bash install.sh --install`). Preserved: `flow-agent.conf` (byte for byte), `log/`, `run/`
(including `accounting.previous`), `backup/`, `diag/`, the `ebpf.conf` drop-in. Replaced: agent, console, unit or
init script. The previous agent stays as `flow-agent.prev`. A 0.1.x, 0.2 or 0.3 configuration is valid in 0.4,
reads the same and exports the same bytes. Keys new in 0.4 are absent from an upgraded file and take their
built-in values (`capture.sampling = 1`, `export.ifindex = no`, `export.source` empty).

Console path (agent and console only, automatic roll back):

```
tar -xzf flow-agent-0.4.0.tar.gz -C /opt/flow-agent/updates/
/opt/flow-agent/flow-agent-tui update /opt/flow-agent/updates/flow-agent-0.4.0/flow-agent-$(uname -m)        # verify only
/opt/flow-agent/flow-agent-tui update /opt/flow-agent/updates/flow-agent-0.4.0/flow-agent-$(uname -m) --yes  # install
```

### 3.4 Uninstall

`bash install.sh --uninstall` (run from the package directory: the installer is not copied into
`/opt/flow-agent`): removes the `ebpf.conf` drop-in; stops, disables and removes the unit or the init script and its
boot links; stops a process started by hand through `run/flow-agent.pid`; runs `flow-agent accounting restore` if a
saved value exists; deletes `/opt/flow-agent` entirely. Success line: `uninstalled: no process, no file left`, rc 0.
If accounting cannot be restored, `/opt/flow-agent` is kept, rc 1, and this command is printed:

```
echo 0 > /proc/sys/net/netfilter/nf_conntrack_acct && rm -f /opt/flow-agent/run/accounting.previous && bash install.sh --uninstall
```

### 3.5 Exit codes and machine-readable lines

| rc | Meaning |
|---|---|
| 0 | ok (`--install` with no collector: installed, not started) |
| 1 | uninstall left something (or kept `/opt/flow-agent` because accounting could not be restored) |
| 2 | usage, not root, package file missing or not matching `SHA256SUMS`: nothing changed |
| 3 | unsupported architecture or init system: nothing changed |
| 4 | did not start, or a startup check FAILed: installed, stopped, not enabled |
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

Example: `FLOW-AGENT-INVENTORY version=1 hostname=web01 kernel=5.14.0-427.el9.x86_64 arch=x86_64 bridges= interfaces=lo=127.0.0.1/8,::1/128;eth0=192.0.2.50/24 os=Rocky Linux 9.4 (Blue Onyx)`

The verdict printed after a successful `--install` has the lines `running`, `exports to`, `source address`,
`collector state`, one `exporter [<name>]` line per exporter (only when an exporter has a name or there are
several), every C10 line of the last start, `start at boot`, and `counters:`.

### 3.6 SHA256SUMS, noexec, systemd and SysV

- `SHA256SUMS` lists the 9 package files. Verify with `sha256sum -c SHA256SUMS`; the installer does the same before
  installing. A checksum proves integrity, not origin: compare the `.tar.gz` checksum with the published one.
- noexec: binaries in a package unpacked on a noexec mount fail with code 126. `--check` detects it and prints
  `cp -pR <pkg> /opt/ && cd /opt/<name> && bash install.sh --check` (or the `tar` equivalent). `--install` from a
  noexec directory still works (it copies the binaries to `/opt/flow-agent`).
- systemd unit: `ExecStart=/opt/flow-agent/flow-agent run --config /opt/flow-agent/flow-agent.conf`,
  `Restart=on-failure`, `RestartSec=60`, `RestartPreventExitStatus=78`, `StartLimitInterval=600`,
  `StartLimitBurst=5`, `Nice=10`, `OOMScoreAdjust=500`, `CPUQuota=10%`, `MemoryLimit=64M`, `MemoryMax=64M`,
  `TasksMax=16`, `NoNewPrivileges=yes`, `ProtectSystem=full`, `ProtectHome=yes`, `PrivateTmp=yes`,
  `CapabilityBoundingSet=CAP_NET_RAW CAP_SETUID CAP_SETGID CAP_CHOWN CAP_DAC_OVERRIDE`.
- The unit lacks CAP_BPF, so the `ebpf` source does not load under systemd until this drop-in is added:

```
mkdir -p /etc/systemd/system/flow-agent.service.d
cat > /etc/systemd/system/flow-agent.service.d/ebpf.conf <<'EOF'
[Service]
CapabilityBoundingSet=CAP_BPF CAP_PERFMON CAP_SYS_ADMIN
EOF
systemctl daemon-reload
systemctl restart flow-agent
```

- SysV script: `start|stop|restart|force-reload|status`; runs `flow-agent run --daemon --supervise --pidfile
  /opt/flow-agent/run/flow-agent.pid` as root; the supervisor restarts the worker with a delay of 60 s doubling to
  3600 s (reset to 60 s after a run longer than an hour), never after exit 0 or 78.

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

### 4.2 Global keys (34)

"Default" is the built-in value in the code. The sample file uses the same values except `user = nobody`.

| Key | Type | Default | Range / values | Effect |
|---|---|---|---|---|
| `collector` | host:port | empty | name, IPv4 or `[IPv6]`, port 1-65535 | collector of exporter `default`; empty and no named exporter: `run` exits 78 |
| `export.format` | enum | `ipfix` | `ipfix`, `netflow9`, `sflow` | format; inherited |
| `export.interval` | int s | 60 | 10-3600 | export cycle for all exporters; active timeout |
| `export.max_datagram` | int bytes | 1400 | 256-1472 | largest datagram; inherited |
| `export.observation_domain` | u32 | 1 | 0-4294967295 | IPFIX observation domain / NetFlow v9 source ID; inherited |
| `export.presence_packets` | int | 0 | 0, 1 | packets reported for a record with no counts; inherited |
| `export.ifindex` | bool | no | | interface indexes in records (templates 258/259); inherited |
| `export.source` | IP | empty | an address of this host | datagram source address; inherited |
| `capture.sources` | list | `sockets,conntrack` | `packets`, `sockets`, `conntrack`, `ebpf`; at least one | sources |
| `capture.profile` | enum | `light` | `light`, `full` | `packets`: light = TCP openings + UDP; full = all TCP/UDP headers |
| `capture.direction` | enum | `both` | `both`, `in` | `in`: incoming packets only (`packets`, `ebpf`) |
| `capture.udp` | bool | yes | | observe UDP |
| `capture.ipv6` | bool | no | | observe IPv6 (not with `ebpf`) |
| `capture.scope` | enum | `host` | `host`, `containers`, `all` | which flows are in scope |
| `capture.loopback` | bool | no | | include loopback |
| `capture.rcvbuf_kb` | int KB | 1024 | 64-16384 | packet socket receive buffer |
| `capture.snapshot_interval` | int s | 60 | 30-86400 | `sockets` read period |
| `capture.conntrack_interval` | int s | 20 | 5-3600 | `conntrack` pass period |
| `capture.conntrack_max_lines` | int | 50000 | 1000-1000000 | lines read per pass |
| `capture.sampling` | int | 1 | 1-65535 | experimental: keep 1 in N packets (section 4.5) |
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

Note: the sample file's comment on `limit.cooldown` describes it as the calm time before the capture level goes
back up; in the code, going up needs a fixed 10 minutes of calm, and `limit.cooldown` is the pause length.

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
| at most 4 including `collector` | `5 exporters ('collector' counts as one): at most 4` |
| no two with the same collector **string** and format | `exporters 'a' and 'b' both send ipfix to host:port` |
| `source` is an IP | `exporter.x.source: '<v>' is not an IP address` |
| at `run`: collector is host:port | `exporter.x.collector '<v>': expected host:port` |
| at `run`: `source` is local and of the collector's family | C08 FAIL, then `exporter.x.source: source <ip> is not an address of this host` |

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

### 4.5 Sampling (optional, experimental)

`capture.sampling = N` (default 1: every packet reported). The kernel keeps 1 in N packets at random for the
`packets` and `ebpf` sources; packets and bytes are multiplied by N when they enter the table.

- The rate is **not** carried in the protocol: no `samplingInterval` (IPFIX 305/306), no `SAMPLING_INTERVAL`
  (NetFlow v9 34), no options template; sFlow `sampling_rate` is the record's packet count, not N.
- Whole short conversations are lost: a k-packet conversation is missed with probability (1 - 1/N)^k. With N = 10,
  about 81 % of 2-packet conversations are missed.
- Do not use it when every conversation must be seen.
- A future version will report the rate in the protocol.

## 5. CLI

```
flow-agent run    [--config FILE] [--daemon] [--supervise] [--pidfile FILE]
flow-agent probe  [--config FILE] [--seconds N]
flow-agent check  [--config FILE] [--send-test]
flow-agent status [--config FILE]
flow-agent inventory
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
| `run --pidfile FILE` | writes the pid; removed at exit. **A relative path writes nothing and gives no error** (after `--daemon` the cwd is `/`): use an absolute path | - | - |
| `check` | read-only checks; captures nothing | header (`flow-agent <v> check on <kernel>`, `config: ...`, the configuration summary) then one line per check | 1 if any FAIL, else 0; 78 config error |
| `check --send-test` | also sends one template datagram per exporter and waits 1 s for an error (C10) | same | same |
| `probe` | observes N s (5-3600, default 60; out-of-range values are clamped), exports nothing | flow table (`proto client server:port packets bytes`), then `observed ...`, `own cost: ...`, `conntrack source: ...`, `ebpf source: ...`, `sampling: ...` when relevant; log lines on stderr | 0 |
| `status` | prints the status file (first 64 lines, control characters replaced by `?`) then `fresh: updated N s ago, limit M s` or `stale: ...` / `not running (state=...)` | key=value lines | 0 running and fresh (updated within 2 x `log.stats_interval`); 3 otherwise or no file |
| `inventory` | no config, no root | `version=1`, `hostname`, `os`, `kernel`, `arch`, `bridges`, `interfaces`, `ifindex=<name>:<index>,...` | 0 |
| `accounting status` | | `available`, `current`, `previous`, connection count, table size, cost in KB | 0 |
| `accounting enable` | 0 -> 1 after saving 0 in `state.dir/accounting.previous`; no-op if already 1 | message | 0 ok; 1 failed; 2 not root; 3 host does not track connections |
| `accounting restore` | writes the saved value, deletes the file | message | 0 ok; nonzero on failure |
| `version` | | `flow-agent 0.4.0` | 0 |

## 6. Startup checks

Line format: `check <ID> <ok|info|warn|FAIL> <name>[ [<exporter>]]: <message>[ | do: <action>]`. Printed by `check`
and logged at every start (FAIL as ERROR, warn as WARN). C07-C10 repeat per exporter, tagged when there are several
or a named one.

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
| C16 | ebpf source | cannot load (reason given, e.g. `lacks CAP_BPF`) | warn (not configured: info) | systemd drop-in; add `packets` |
| C17 | counters | `counters=none` | warn (`partial`: info) | accounting, `ebpf`, or `packets` + `full` |
| C18 | sampling | `capture.sampling` > 1 not applicable in the kernel | warn (1, or table sources only: info; applied: ok); never FAIL | none needed; needs 3.16 (`packets`) / 4.1 (`ebpf`) |

Note: `flow-agent check` run by hand as root outside the systemd unit has every capability and may report C16 ok
although the service cannot load `ebpf`. Trust the C16 line in the service's log.

## 7. Machine-readable output

### 7.1 Status file

`<log.dir>/status`, `key=value`, rewritten atomically at start, every `log.stats_interval`, when local addresses
change and at stop. Look keys up by name. Order:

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
| `datagrams`, `send_errors` | totals (several exporters: sums) |
| `queue_drops`, `table_full`, `out_of_scope` | drops in the agent's queue, flows dropped (table full), packets out of scope |
| `cpu_pct`, `rss_kb` | own CPU (% of one core, last interval), resident memory |
| `checks_fail`, `checks_warn` | counts at the last start |
| `conntrack_lines`, `counters`, `ebpf_flows` | last conntrack pass lines; `ebpf`/`packets`/`conntrack`/`partial`/`none`; last eBPF map entries |
| `exporter.<name>` | one per exporter incl. `default`: `<host:port> format=<f> ifindex=<yes\|no> state=<s> source=<ip> datagrams=<n> send_errors=<n> exported=<n> interval_datagrams=<n> interval_send_errors=<n> interval_exported=<n>` (interval = last complete `log.stats_interval`, 0 before the first) |
| `sampling` | `<applied> requested=<N> source=<packets\|ebpf\|none> reason=<text, may be empty>` |
| `bridges`, `interfaces` | as in `flow-agent inventory` |

### 7.2 Log

`<log.dir>/flow-agent.log`, rotated to `.1`..`.<log.keep>` at `log.max_kb`. Line: `<UTC timestamp> <LEVEL padded
to 5> <message>`, levels `ERROR`, `WARN`, `INFO`, `DEBUG`. Newlines in messages are replaced by spaces.

| Line | When |
|---|---|
| `flow-agent 0.4.0 starting on <kernel>: collector=... sources=...[ sampling=1/N] ... format=...` | start |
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
| `flow-agent stopped: packets=.. exported=.. send_errors=..` | stop |

### 7.3 Exported records

One record per (client, server, server port, protocol) per export cycle; client = initiator. Source port = last
client ephemeral port seen. TCP and UDP only. Each exporter sends its templates before its data every cycle.

| Field | IPFIX IE (bytes) | NetFlow v9 type (bytes) | sFlow v5 (`flow_sample` + `sampled_ipv4`/`sampled_ipv6`) |
|---|---|---|---|
| client address | 8 sourceIPv4Address (4) / 27 sourceIPv6Address (16) | 8 / 27 | src_ip |
| server address | 12 / 28 | 12 / 28 | dst_ip |
| client port | 7 (2) | 7 (2) | src_port |
| server port | 11 (2) | 11 (2) | dst_port |
| protocol | 4 (1) | 4 (1) | protocol |
| bytes | 1 octetDeltaCount (8) | 1 IN_BYTES (8) | length = average packet size |
| packets | 2 packetDeltaCount (8) | 2 IN_PKTS (8) | `sampling_rate` = `sample_pool` = packets (min 1) |
| start, end | 152, 153 milliseconds since epoch (8 each) | 22 FIRST_SWITCHED, 21 LAST_SWITCHED, sysUptime ms (4 each) | not carried |
| with ifindex | 10 ingressInterface, 14 egressInterface (4 each), appended | 10, 14 (4 each), appended | `input`, `output`, `source_id` = type 0 + index |

| Template ID (IPFIX and NetFlow v9) | Layout |
|---|---|
| 256 | IPv4 |
| 257 | IPv6 (only with `capture.ipv6 = yes`) |
| 258 | IPv4 + ifindex |
| 259 | IPv6 + ifindex |

IPFIX: no padding, no options templates, sequence number counts records, observation domain =
`observation_domain`. NetFlow v9: source ID = `observation_domain`; sysUptime wraps every 49.7 days. ifindex
direction: host is server -> ingress = interface, egress = 0; host is client -> ingress = 0, egress = interface;
neither local -> ingress. Records without counts: 0 packets, 0 bytes (`presence_packets = 1`: 1 packet).

## 8. Runtime behaviour

- **Start:** apply nice, `oom_score_adj` 500, address space cap; open `ebpf`, `packets`, `conntrack` as root;
  apply `conntrack.accounting = enable`; switch to `user` (setgroups, setgid, setuid; no capabilities kept);
  open exporters; run checks (C10 sends one template message per exporter); write the status file. A configured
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

| Console action | Agent command or file it uses |
|---|---|
| Status, scripted `report` | status file; `flow-agent version` |
| Troubleshoot `c` / `t` | `flow-agent check` / `flow-agent check --send-test` |
| Troubleshoot `p` | `flow-agent probe --seconds N` (5-600) |
| Troubleshoot `I` | `flow-agent inventory` |
| Troubleshoot `a` / `A` | `flow-agent accounting status`, `enable` / `restore` |
| Config save | writes `flow-agent.conf.new`, validates with `flow-agent check --config`, backup, atomic replace |
| Update | `SHA256SUMS` next to the binary, `<new> version`, `<new> check --config`, replace, restart, wait up to 45 s for `state=running` with the new version, roll back otherwise |
| Service keys `s`/`S`/`r` | `systemctl` or `/etc/init.d/flow-agent` |

Scripted: `flow-agent-tui report` (exit 0 running and fresh, 3 otherwise), `bundle`, `update FILE [--yes]`,
`rollback [--yes]`, `version`; option `--dir DIR`. Exit codes: 0 ok, 1 failed, 2 usage, 3 not running, 4 root
needed. The Config screen lists only keys present in the file: on a host upgraded from 0.3, add
`capture.sampling`, `export.ifindex` or `export.source` by hand before the console can edit them.

## 10. Recipes

### Install with two collectors

```
tar -xzf flow-agent-0.4.0.tar.gz -C /opt && cd /opt/flow-agent-0.4.0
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
```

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
3. `flow-agent check --send-test`: read C07 (resolution), C08 (route and source IP), C09 (MTU), C10 (rejection).
4. `state=ok` but nothing arrives: the collector filters exporters by source IP (register the `source=` value or set
   `export.source`), a firewall drops silently, or the collector's format or port differs from `format`.
5. Records arrive with 0 packets: C17 `none`; enable accounting, add `ebpf`, or use `packets` with
   `capture.profile = full`; or set `presence_packets = 1` if the collector drops zero-packet records.

### Upgrade

```
tar -xzf flow-agent-0.4.0.tar.gz -C /opt && cd /opt/flow-agent-0.4.0
sha256sum -c SHA256SUMS
bash install.sh --install
bash install.sh --status | tail -1
```

### Uninstall leaving the host clean

```
cd /opt/flow-agent-0.4.0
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

- TCP and UDP only; IPv6 implemented but off by default and not tested end to end; `ebpf` is IPv4 only.
- At most 4 exporters and a single `export.interval`. No retention for a collector that is down.
- No encryption or authentication to the collector (UDP).
- No options templates; interface indexes are not named in the records (`flow-agent inventory` lists them).
- `capture.sampling` is experimental: the rate is not carried in the protocol and short conversations are lost.
- The systemd unit lacks CAP_BPF: `ebpf` needs the drop-in under systemd.
- `install.sh --sources` rejects `ebpf`.
- `run --pidfile` with a relative path writes nothing and gives no error.
- A file planted in `log/` that the agent rejects (a link as `flow-agent.log`, a `status.tmp`) is moved aside or
  makes status writes fail without a warning; `flow-agent status` then reports stale while the agent runs.
- On kernels with 64 KB pages, resident memory may be under-reported, so `limit.rss_mb` may see less than the real
  usage; the systemd `MemoryMax` still applies.
- A collector with an out-of-range port passes `flow-agent check` validation (C07 FAIL, exit 1, not 78), so the
  console can save it; `run` then exits 78.
- A connection that connection tracking picked up halfway may be reported reversed by the `conntrack` source.
- Binaries are not position independent (no PIE).
- Not tested: real production hosts, native x86_64 on kernels other than 5.14 (the old-kernel x86_64 systems of the
  matrix ran emulated), sampling on kernels 3.16-4.0. Native x86_64 was tested on Rocky 9 (kernel 5.14, KVM):
  end-to-end tests, installer, upgrade from 0.3.0 and cost. 0.4.0 was also tested in a lab against a real
  commercial flow collector.
