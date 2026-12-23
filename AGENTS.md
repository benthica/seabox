# AGENTS.md — Working Guide for AI Agents on `seabox`

`seabox` (`v0.8.0`) is a living, capability-bounded autonomous ML ecosystem written in **[Yant](https://github.com/yantna/yant)** (`v2.6+`), coordinating **Scout**, **Healer**, and **Guardian** swimmers across a Multi-Pod Ocean with Sonar, Dream Mode, Multi-Model Consensus, and a live SVG Aquarium Dashboard.

## Core Invariants (Never Violate)

1. **Pure organ modules**: Keep core logic modules pure (`uses []`, zero ambient I/O/network/clock side effects): `life.yant`, `brain.yant`, `evolve.yant`, `school.yant`, `immune.yant`, `lure.yant`, `sonar.yant`, `ocean.yant`, `consensus.yant`, `healer.yant`.
2. **Respect `yant.toml` policy boundaries**:
   - `[policy]` denies `Proc` and `FFI`.
   - `allow_paths = ["./channels/", "./memory/"]` and `allow_hosts = ["raw.githubusercontent.com"]`.
   - `[ai]` enforces `allow_models = ["local", "llama3"]`, `local_only = true`, and `max_steps = 50`.
3. **Crypto & safety guarantees**:
   - Seal evolved genomes and antibody memory with BLAKE2b-256 and constant-time comparison (`ct_eq`).
   - Keep `Deception.Alert` honeypot lures air-gapped from real secrets (`E225`/`E226`).
   - Gate autonomous decisions through `uncertain[T]` (`E248`) and single-use `linear struct HealTicket` (`E219`).
4. **Preserve visual assets**: Keep `assets/seabox_banner.jpg` as the `README.md` hero banner (21:9, Capability Keystone blueprint) and retain `assets/seabox_logo.jpg` for square icon usage.

## Module Map

| File | Responsibility |
| --- | --- |
| `src/life.yant` | Heartbeat, vitals, mood, and adaptive interval (provable via `yant prove`) |
| `src/brain.yant` | Online SGD (`SwimmerGenome`), `uncertain[SwimmerAction]`, BLAKE2b sealing |
| `src/evolve.yant` | Genome evolution, Dream Mode, BLAKE2b hash chain, rollback |
| `src/school.yant` | Multi-swimmer coordination (Scout, Healer, Guardian) |
| `src/immune.yant`, `src/lure.yant` | Payload scanner, antibody memory, air-gapped honeypot lure |
| `src/aquarium.yant`, `src/serve.yant`, `src/websocket.yant` | Inline SVG Aquarium Dashboard renderer, `:8787` HTTP server, and WebSocket framing |
| `src/daemon.yant` | Long-running autonomous patrol daemon loop |
| `src/sonar.yant` | Private generation-mutating Sonar dialect integration |
| `src/ocean.yant` | Multi-Pod Herd Immunity signature sharing |
| `src/consensus.yant` | Multi-Model Consensus (`local` + `llama3`) with escalation |
| `src/healer.yant` | Verifiable self-healing playbooks with `linear struct HealTicket` |
| `src/main.yant` | Entrypoint orchestrating patrol ticks and capabilities |

## Verification Commands

```bash
yant check --manifest yant.toml
yant audit src/main.yant
yant test
yant fmt --check src/*.yant
```

## Git & Pull Request Workflow

- Always work on a branch (`feat/...`, `fix/...`, `docs/...`), open a Pull Request against `main`, and squash-merge once verified.
