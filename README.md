<p align="center">
  <img src="assets/seabox_logo.jpg" width="120" height="120" alt="Seabox — Pixel Swimmer logo">
</p>

<h1 align="center">Seabox</h1>

<p align="center">
  <strong>Capability-bounded autonomous ML caretaker (<em>Swimmer</em>) written in <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.5.1</code>).</strong>
</p>

Inside Seabox, a lightweight ML caretaker called **Swimmer** swims across every channel you explicitly open via Yant's `uses [...]` capabilities — inspecting telemetry, detecting anomalies, handling safe actions autonomously, and escalating uncertain or high-impact events to humans.

> *"Like a fish in water: Swimmer can swim anywhere a channel exists, and the compiler mathematically guarantees it can never cross into any channel that isn't open."*

---

## Architecture

| Layer | File | Guarantee |
| :--- | :--- | :--- |
| **Pure ML Brain** | [`src/brain.yant`](src/brain.yant) | `uses []` (`pure module` verified by `yant audit`) — deterministic anomaly scoring, `uncertain[SwimmerAction]` confidence gating (`E248`), BLAKE2b-256 observation seals, and `yant prove`-verifiable budget contracts |
| **Swimmer Patrol** | [`src/main.yant`](src/main.yant) | Swims real scoped `FS.Read("./channels/*")` JSON telemetry files + scoped `Net.Https("raw.githubusercontent.com")` remote metrics; `yant.toml` enforces `allow_paths`, `allow_hosts`, and denies `Proc`, `FS.Write`, `FFI` |
| **Capability Ratchet** | Compiler (`E247`) | After `AI.Infer`, any high-impact mutation sink statically requires `Human.Approve` |
| **Black-Box Replay** | `yant run --record` / `yant replay` | Every `Clock` and `AI.Infer` boundary is recorded into `.ytrace` and replayed offline at zero API cost |

---

## Quick Start

Requires [`yant`](https://github.com/yantna/yant/releases/latest) (`v2.5.1+`) and a C99 compiler (`cc`, `clang`, `gcc`, or `zig cc`).

```sh
# 1. Check types, capabilities, and deny policy (yant.toml)
yant check --manifest yant.toml

# 2. Confirm the ML Swimmer brain is 100% pure (zero side effects)
yant audit src/brain.yant

# 3. Run unit tests (healthy, borderline uncertainty, critical escalation, BLAKE2b seal)
yant test --ai src/brain.yant

# 4. Formally emit SMT-LIB2 proof obligation for clamp_budget
yant prove --emit-smt2 src/brain.yant

# 5. Run a live Swimmer patrol and record its capability trace
YANT_AI_MOCK="drain node & rotate pool" YANT_AUTO_APPROVE=1 yant run --record swim.ytrace --manifest yant.toml

# 6. Replay the exact patrol offline with ZERO AI API calls
YANT_AUTO_APPROVE=1 yant replay swim.ytrace --manifest yant.toml
```

## License

MIT
