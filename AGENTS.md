# AGENTS.md — Working Guide for AI Agents on `seabox`

`seabox` (`v0.8.0`) is a living, capability-bounded autonomous ML ecosystem written in **[Isurus](https://github.com/__ORG_ISURUSNA__/isurus)** (`v2.6+`), coordinating **Scout**, **Healer**, and **Guardian** swimmers across a Multi-Pod Ocean with Sonar, Dream Mode, Multi-Model Consensus, and a live SVG Aquarium Dashboard.

## Core Invariants (Never Violate)

1. **Pure organ modules**: Keep core logic modules pure (`uses []`, zero ambient I/O/network/clock side effects): `life.isr`, `brain.isr`, `evolve.isr`, `school.isr`, `immune.isr`, `lure.isr`, `sonar.isr`, `ocean.isr`, `consensus.isr`, `healer.isr`.
2. **Respect `isurus.toml` policy boundaries**:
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
| `src/life.isr` | Heartbeat, vitals, mood, and adaptive interval (provable via `isurus prove`) |
| `src/brain.isr` | Online SGD (`SwimmerGenome`), `uncertain[SwimmerAction]`, BLAKE2b sealing |
| `src/evolve.isr` | Genome evolution, Dream Mode, BLAKE2b hash chain, rollback |
| `src/school.isr` | Multi-swimmer coordination (Scout, Healer, Guardian) |
| `src/immune.isr`, `src/lure.isr` | Payload scanner, antibody memory, air-gapped honeypot lure |
| `src/aquarium.isr`, `src/serve.isr`, `src/websocket.isr` | Inline SVG Aquarium Dashboard renderer, `:8787` HTTP server, and WebSocket framing |
| `src/daemon.isr` | Long-running autonomous patrol daemon loop |
| `src/sonar.isr` | Private generation-mutating Sonar dialect integration |
| `src/ocean.isr` | Multi-Pod Herd Immunity signature sharing |
| `src/consensus.isr` | Multi-Model Consensus (`local` + `llama3`) with escalation |
| `src/healer.isr` | Verifiable self-healing playbooks with `linear struct HealTicket` |
| `src/main.isr` | Entrypoint orchestrating patrol ticks and capabilities |

## Verification Commands

```bash
isurus check --manifest isurus.toml
isurus audit src/main.isr
isurus test
isurus fmt --check src/*.isr
```

## Git & Pull Request Workflow

- Always work on a branch (`feat/...`, `fix/...`, `docs/...`), open a Pull Request against `main`, and squash-merge once verified.
