# CLAUDE.md — fw-qemu/

@MULTI_NODE.md

This is a **submodule** of the QFlex simulator. The parent repo is at `..`; its [CLAUDE.md](../CLAUDE.md) explains the four-phase pipeline, sampling vocabulary, and how the binaries are wired into per-experiment `run/` directories. Read it for the full picture; this file documents only what's specific to *fw-qemu/*.

## What this submodule is

A **PARSA-EPFL fork of upstream QEMU** (aarch64-softmmu target). Built **without** `--enable-libqflex` — this is the "fast" QEMU, distinct from the timing fork at [../timing-qemu/](../timing-qemu/).

> **Important: this file documents only the QFlex-specific delta from upstream QEMU.** Upstream QEMU is a huge project with its own docs at `docs/` and `README.rst`; do not re-document it here. If you need to know upstream behaviour, read those — but for QFlex-specific concerns, this file is the entry point.

## Role in QFlex

Used in the first three phases:

- **Phase 1 (emulation):** boot Alpine guest, install/configure workload, `savevm base`.
- **Phase 2 (functional warming):** replay workload with [WormCache](../WormCache/) attached as a `-plugin`. WormCache models long-term µarch state.
- **Phase 3 (sample selection on FW):** emit one checkpoint per sampling unit along the FW timeline.

After build, the parent stages this binary at `<parent>/fw-qemu-saved/build/qemu-system-aarch64` and `set_up_folders()` copies it into per-experiment `run/` as the **unprefixed** `qemu-system-aarch64` (see [../commands/config.py](../commands/config.py)). The `vanilla-` prefixed binary in `run/` is the *other* fork ([../timing-qemu/](../timing-qemu/)).

## What's QFlex-specific (the only thing this file documents)

### `net/pdes-*.c` — multi-node PDES networking

The entire **PDES (Parallel Discrete Event Simulation)** stack is QFlex-only. Its sources live in the sibling submodule [../qemu-pdes/](../qemu-pdes/) (`net/pdes-*.c`, `include/net/pdes-*.h`) and are pulled into this fork's build by `net/meson.build`:

| File | Role |
|---|---|
| `net/pdes-netdev.c` | Registers the `NET_CLIENT_DRIVER_PDES` network backend. Also added to `qapi/net.json`. |
| `net/pdes-engine.c` | Singleton engine — virtual-time tracking, pause/play, quantum scheduling across neighbours. |
| `net/pdes-wwt.c` | Wisconsin Wind Tunnel (WWT) synchronisation protocol for cross-node message ordering. |
| `net/pdes-communicator.c` | POSIX shared-memory ring buffers via `shm_open()`. Send/recv rings named `/dev/shm/pdes_<from>_to_<to>`. |
| `net/pdes-checkpoint.c` | Drains in-flight messages before savevm so distributed snapshots stay consistent. |
| `net/pdes-utility.c` | Helpers. |

The parent's `ExperimentContext.nics` (`NicLink`: `peer_node`, `peer_nic`, `dev`, `latency_ns`, `sync`) configures the topology; `dev` selects between `e1000` and `virtio-net-pci` as the **guest-facing** NIC, the host side always speaks PDES via shm.

The same sources are compiled into [../timing-qemu/](../timing-qemu/) — there is one copy, in `qemu-pdes/`.

### Snapshot integration

Standard `savevm`/`loadvm` HMP commands work as-is, but `pdes_drain()` in `qemu-pdes/net/pdes-checkpoint.c` is invoked to drain pending PDES messages first, so distributed snapshots are coherent.

### What's NOT QFlex-specific

- **No `--enable-libqflex` or `--enable-pdes` configure flag.** PDES is unconditionally compiled in (it's just normal QEMU source files). This fork's QFlex configure line is `./configure --target-list=aarch64-softmmu --disable-gtk --enable-capstone` — purely upstream knobs.
- **Plugin loading is the standard QEMU `-plugin` API.** No QFlex-private plugin extension here. WormCache is loaded via the unmodified upstream plugin mechanism.

## Build

From the parent repo:

```sh
make fw-qemu-config MODE=release        # or MODE=debug
make fw-qemu-build MODE=release
```

Output: `build/qemu-system-aarch64`. The parent then `cp`s `build/` to `<parent>/fw-qemu-saved/build/`.

## Public interface to the rest of QFlex

- **WormCache loading:** `-plugin lib/libworm_cache.so,mode=...,...` — see [../WormCache/CLAUDE.md](../WormCache/CLAUDE.md) for the arg format.
- **Multi-node shm:** `/dev/shm/pdes_<from>_to_<to>` ring buffers. The **master node (node 0)** is responsible for clearing stale shm files before launch; non-master nodes don't. After a crashed run, use [../clean_up.sh](../clean_up.sh) to remove `/dev/shm/pdes*` and kill lingering qemu processes before retrying.
- **Snapshots:** unmodified `savevm` / `loadvm` HMP commands; PDES-aware via `pdes_drain()`.

## Conventions and gotchas

- **All recent commits are PARSA-specific.** Don't `git pull --rebase` from upstream-qemu without expecting conflicts in `net/`. Check `git log --oneline -20` to see the QFlex history.
- **Multi-node needs real shared memory.** The parent's docker invocation uses `--shm-size=128g` and `--pid=host` for a reason — small shm = silent multi-node breakage.
- **No QFlex-specific docs in this repo** — `README.rst` and `docs/` are upstream QEMU. The PDES headers (`../qemu-pdes/include/net/pdes-*.h`) have inline comments on message format and virtual time, which is the closest thing to architecture docs.
- **One PDES source for two forks.** `net/pdes-*.c` is not in this tree — change it in [../qemu-pdes/](../qemu-pdes/) and rebuild both forks.

## See also

- [../CORE_CLOCKS.md](../CORE_CLOCKS.md) — intra-node clocks, the polling barrier (`util/dynamic_barrier.c`), MTTCG vs RR mode, `quantum_size` / `check_period`, per-core `ip100ns`, the three wait blocks in `accel/tcg/tcg-accel-ops-quantum.c`, and the `stop_request ∈ {0,1,2}` snapshot/pause path. **Read this when debugging anything time-related in this fork.** Surfaced as the `core-clocks` skill.
- [../CLAUDE.md](../CLAUDE.md) — qflex root: four-phase pipeline, multi-node config (`nics`), `ExperimentContext`.
- [../qemu-pdes/](../qemu-pdes/) — the PDES networking sources this fork compiles.
- [../WormCache/CLAUDE.md](../WormCache/CLAUDE.md) — the Rust plugin this QEMU loads via `-plugin` during functional warming.
- [../timing-qemu/CLAUDE.md](../timing-qemu/CLAUDE.md) — the *other* QEMU fork (timing). Compiles the same PDES sources; libqflex is built into that one only.
- [../timing-qemu/middleware/CLAUDE.md](../timing-qemu/middleware/CLAUDE.md) — the QEMU↔Flexus shim used by the timing fork (not embedded here).
- [../flexus/CLAUDE.md](../flexus/CLAUDE.md) — the timing model. Not loaded here; this fork only does emulation, FW, and sample selection.
