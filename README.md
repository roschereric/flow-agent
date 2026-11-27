# flow-agent

A lightweight flow exporter for Linux hosts. It observes the host's own network traffic, summarizes it into flows
and exports them as **IPFIX** over UDP to any collector.

It only observes. It never filters, changes or delays traffic, and it never changes the host: no kernel modules,
no sysctl, no firewall rules, no interface settings.

> **Status: pre-release.** No binaries are published yet. They will appear under `releases/` once version 0.1.0
> passes its test gates.

## What it is for

Hosts where no other flow source exists, or where the network devices that export flows cannot see what happens
inside the host.

## Design in short

- **One static binary** per architecture (x86_64 and aarch64), about 0.5 MB, no dependencies.
- **Passive capture** with a packet socket and a kernel-side filter, plus a periodic snapshot of established
  connections. It does not depend on firewall rules that someone else may change.
- **One flow per conversation, always client -> server**, so the collector sees the service port where it belongs.
- **Self-limiting**: a hard CPU budget, a bounded flow table, a memory limit, and automatic degradation under
  load. When it cannot keep up it drops in its own queue, never in the traffic path.
- **Runs as a service** under systemd or SysV init, restarts with a growing delay, and can run unprivileged after
  start.
- **Bounded logs**: location and size are configurable, rotation is built in.
- **Configurable scope**: the host's own addresses only (default), local containers too, or everything the host
  forwards.

## Formats

IPFIX in the first release. NetFlow v9 and sFlow are planned for the second.

## Commands

```
flow-agent check                  read-only: what works on this host; captures nothing
flow-agent probe --seconds 60     observe and print flows; exports nothing; prints its own cost
flow-agent run --config FILE      the service
```

## License

Not chosen yet. All rights reserved until a license file is added.
