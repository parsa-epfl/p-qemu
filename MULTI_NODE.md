# MULTI_NODE.md — fw-qemu/

This file documents what *fw-qemu* contributes to QFlex multi-node and how it relies on the other submodules. The cross-cutting overview (PDES wire, WWT, virtual-time sourcing, sampling-unit alignment, distributed snapshots) is in [../MULTI_NODE.md](../MULTI_NODE.md). Read that first if you haven't.

For this submodule's general context (role, build, layout) see [CLAUDE.md](CLAUDE.md).

## What this submodule contributes to PDES

- **Compiles the PDES code from [../qemu-pdes/](../qemu-pdes/).** The six `net/pdes-*.c` files live there, once, and are built into this fork and into [../timing-qemu/](../timing-qemu/):
  - `net/pdes-netdev.c` — `NET_CLIENT_DRIVER_PDES` registration.
  - `net/pdes-engine.c` — singleton `PDESEngine`.
  - `net/pdes-wwt.c` — Wisconsin Wind Tunnel quantum sync.
  - `net/pdes-communicator.c` — POSIX-shm rings.
  - `net/pdes-checkpoint.c` — distributed snapshot drain / in-flight message persistence.
  - `net/pdes-utility.c` — helpers.
  Headers in `qemu-pdes/include/net/pdes-*.h`.

- **Provides virtual time during phases 1–3 (emulation, FW, sample selection).** The clock comes from QEMU's icount machinery, surfaced via `-icount shift=…,q=<quantum_size>,…` (built by `quantum_args()` in [../commands/qemu.py](../commands/qemu.py)). PDES queries this clock to decide WWT quantum boundaries and to timestamp outgoing messages.

- **Hosts the singleton `PDESEngine` and `PDESWWT`** during FW. Same singleton-per-process model as the timing fork.

- **Gets distributed-snapshot drain right for FW checkpoints.** When [WormCache](../WormCache/) fires `savevm_cb`, the PDES engine drains in-flight messages (`DRAIN_START` / `DRAIN_END` exchange) and persists them to JSON before the FW checkpoint lands. This is what guarantees the per-sampling-unit checkpoints are coherent across nodes.

## How this submodule uses the other submodules

- **[../WormCache/](../WormCache/)** — loaded as `-plugin lib/libworm_cache.so,…` during FW. Multi-node-relevant: WormCache's `savevm_cb` is the trigger for the distributed-snapshot drain machinery in `qemu-pdes/net/pdes-checkpoint.c`. WormCache itself doesn't know about PDES; it just signals "snapshot now" and the engine handles cross-node coherence.

- **[../timing-qemu/](../timing-qemu/)** — compiles the same [../qemu-pdes/](../qemu-pdes/) sources, so the FW and timing phases cannot drift apart on the wire format or sync protocol.

- **[../timing-qemu/middleware/](../timing-qemu/middleware/)** and **[../flexus/](../flexus/)** — not used during phases 1–3. They only matter once the run hands off to the timing phase (different binary, different clock source).

## Phase-specific PDES invocation

Multi-node runs are any phase command with a multi-node YAML (`./qflex boot|load|fw|… -c <yaml>`): the parent's executor starts one fw-qemu per leaf, master first — it is the one that clears stale `/dev/shm/pdes*` rings (`setup_nic_args()` in [../commands/config.py](../commands/config.py)). `./qflex multi` ([../commands/multinode.py](../commands/multinode.py)) is a single-node `gdb --args ./qemu-system-aarch64 …` wrapper kept for one-off debugging.

The PDES backend is wired in by `setup_nic_args()`, which builds, per NIC, a QEMU CLI fragment like:

```
-netdev pdes,id=net<i>,shm-send=/<send>,shm-recv=/<recv>,latencyns=<L>,sync=<true|false>,master=<true|false>
-device <e1000|virtio-net-pci>,netdev=net<i>,mac=52:54:00:aa:bb:<node*10+i>
```

That `pdes` netdev type is the QFlex-only `NET_CLIENT_DRIVER_PDES` registered in `qemu-pdes/net/pdes-netdev.c`.

## See also

- [../MULTI_NODE.md](../MULTI_NODE.md) — the comprehensive cross-cutting overview.
- [../qemu-pdes/](../qemu-pdes/) — the PDES sources both forks compile.
- [../timing-qemu/MULTI_NODE.md](../timing-qemu/MULTI_NODE.md) — the *other* QEMU fork (timing). Same PDES code; clock source differs.
- [../timing-qemu/middleware/MULTI_NODE.md](../timing-qemu/middleware/MULTI_NODE.md) — pause handshake and Flexus tick → virtual time (timing phase only; not used here).
- [../flexus/MULTI_NODE.md](../flexus/MULTI_NODE.md) — cycle-count clock for the timing phase.
- [../WormCache/MULTI_NODE.md](../WormCache/MULTI_NODE.md) — fires `savevm_cb` which triggers the distributed-snapshot drain that this fork runs.
