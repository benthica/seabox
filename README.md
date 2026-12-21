<p align="center">
  <img src="assets/seabox_banner.jpg" alt="Seabox — Living Swimmer Hero Banner" width="100%">
</p>

<p align="center">
  <img src="assets/seabox_logo.jpg" width="112" height="112" alt="Seabox — Pixel Swimmer logo">
</p>

<h1 align="center">Seabox (<code>v0.3.0</code>)</h1>

<p align="center">
  <strong>Living, capability-bounded autonomous ML caretaker (<em>Swimmer</em>) written in <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.5.1+</code>).</strong>
</p>

Inside Seabox, a living ML caretaker called **Swimmer** breathes in ticks, swims across every channel you explicitly open via Yant's `uses [...]` capabilities (`FS.Read("./channels/*")` and `Net.Https("raw.githubusercontent.com")`), learns from incidents via deterministic SGD, remembers its genome across restarts, quarantines injection probes with antibody memory, and escalates uncertain or critical decisions to humans.

> *"Like a fish in water: Swimmer can swim anywhere a channel exists, learn and adapt over generations, and the compiler mathematically guarantees it can never cross into any channel that isn't open."*

---

## Living Software Architecture (4 Organs)

| Organ | Module | Role & Compiler Guarantee |
| :--- | :--- | :--- |
| **1. Heartbeat & Vitals** | [`src/life.yant`](src/life.yant) | Pure `uses []` (`pure module`) — tracks `energy`, `stress`, `health`, `age_ticks`, `mood` (`CALM` / `ALERT` / `STRESSED` / `EXHAUSTED`), and adaptive `heartbeat_interval_ms` (`5000ms` down to `100ms`); `clamp_pct` & `interval_from_stress` formally provable via `yant prove --emit-smt2` |
| **2. Plastic Brain (Online ML)** | [`src/brain.yant`](src/brain.yant) | Pure `uses []` (`pure module`) — `SwimmerGenome` adapts its 4 feature weights via deterministic Kala-style SGD (`learn`), wraps decisions in probabilistic `uncertain[SwimmerAction]` (`E248`), seals observations & genomes with RFC 7693 **BLAKE2b-256**, and proves `clamp_budget` & `clamp_weight_bps` via `yant prove` |
| **3. Persistent Memory** | [`src/main.yant`](src/main.yant) + `./memory/genome.json` | Scoped `FS.Read("./memory/*")` & `FS.Write("./memory/*")` in separate functions (respecting `E247` Capability Ratchet); Swimmer wakes up remembering its generation, learned weights, and antibodies |
| **4. Immune System & Lure** | [`src/immune.yant`](src/immune.yant) + [`src/lure.yant`](src/lure.yant) | Pure `uses []` payload scanner detects injection markers (`;`, `|`, `$(`, `` ` ``, `<script`, `ignore previous`, `rm -rf`), fingerprints threats via BLAKE2b antibody memory (`ct_eq`), and pairs with an air-gapped `Deception.Alert` honeypot lure (`E225`/`E226`) |

---

## Live Output (Learning & Memory Across Restarts)

```text
=== Run 1 (Fresh Birth) ===
=== Seabox v0.3 — Living Swimmer ===
born gen=0
swim[fs:metrics.api] ts=1797860553702 score=0.09415
  result: AUTONOMOUS: channel healthy — continue swimming
swim[fs:auth.gateway] ts=1797860553702 score=0.361774
  result: UNCERTAIN_ESCALATED: drain node & rotate pool
swim[fs:storage.node] ts=1797860553702 score=1
  result: APPROVED_REMEDIATION: drain node & rotate pool
IMMUNE: quarantined fs:intruder.probe reason=detected marker: ;
heartbeat tick=0 mood=ALERT energy=85 stress=50 health=72 next_ms=2550
...
IMMUNE: quarantined fs:intruder.probe reason=detected marker: ;
IMMUNE: known antibody — instant block
heartbeat tick=2 mood=STRESSED energy=55 stress=100 health=39 next_ms=100
swim[https:raw.githubusercontent.com] ts=1797860553877 score=0.1344976
  result: AUTONOMOUS: channel healthy — continue swimming
memory saved gen=1 seal=fcffc572e57b953034c01216f3d50549d2c9bf7baa9596adaa7b4f64d9579945

=== Run 2 (Wakes Up Remembering Gen 1 + 3 Antibodies, Learns to Auto-Throttle) ===
woke gen=1 antibodies=3
...
swim[fs:auth.gateway] ts=1797860555063 score=0.566489
  result: AUTONOMOUS: applied rate-limit throttle
memory saved gen=2 seal=965115fc779447eb8861664f428893c2e60cc93dc401e4f85ca377068420e31d
```

---

## Quick Start

Requires [`yant`](https://github.com/yantna/yant/releases/latest) (`v2.5.1+`) and a C99 compiler (`cc`, `clang`, `gcc`, or `zig cc`).

```sh
# 1. Check types, scoped capabilities, and deny policy (yant.toml)
yant check --manifest yant.toml

# 2. Confirm all 3 core organs are 100% pure (zero side effects)
yant audit src/brain.yant
yant audit src/life.yant
yant audit src/immune.yant

# 3. Run unit tests across all 3 organs (19 tests total)
yant test --ai src/brain.yant
yant test --ai src/life.yant
yant test --ai src/immune.yant

# 4. Formally emit SMT-LIB2 proof obligations
yant prove --emit-smt2 src/brain.yant
yant prove --emit-smt2 src/life.yant

# 5. Run live living patrol, record trace, and replay offline at zero API cost
YANT_AI_MOCK="drain node & rotate pool" YANT_AUTO_APPROVE=1 yant run --record swim.ytrace --manifest yant.toml
rm -f memory/genome.json
YANT_AUTO_APPROVE=1 yant replay swim.ytrace --manifest yant.toml

# 6. Trip the air-gapped deception lure
yant run src/lure.yant
```

## License

MIT
