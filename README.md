<p align="center">
  <img src="assets/seabox_banner.jpg" width="100%" alt="Seabox — Living Autonomous ML Ecosystem">
</p>

<h1 align="center">Seabox (<code>v0.8.0</code>)</h1>

<p align="center">
  <strong>Living, capability-bounded autonomous ML ecosystem (<em>Multi-Pod Ocean + Multi-Model Consensus + Sonar Dialect + Dream Mode + Live Aquarium</em>) written in <a href="https://github.com/__ORG_ISURUSNA__/isurus">Isurus</a> (<code>v2.6+</code>).</strong>
</p>

Inside Seabox, a living school of capability-bounded ML caretakers (**Scout**, **Healer**, and **Guardian**) breathes in ticks, swims across every channel you explicitly open via Isurus's `uses [...]` capabilities (`FS.Read("./channels/*")` and `Net.Https("raw.githubusercontent.com")`), consolidates experience offline in **Dream Mode**, chains every evolved genome with **BLAKE2b-256** + automatic regression rollback, quarantines injection probes and shares **Multi-Pod Herd Immunity** over **Sonar**, and renders a live **SVG Aquarium Dashboard**. v0.8 adds a persistent, gracefully stoppable channel patrol daemon and a live HTTP/WebSocket feed.

## v0.9 Production Deception Sensor & Active Tarpit

Seabox v0.9 layers an air-gapped honeypot sensor, adaptive non-blocking tarpit scheduler, `sonar` PQC/Ratchet threat pulse broadcaster, and SQLite WAL sink formatter on top of v0.8:

- **`src/sensor.isr` (pure `uses []`)**: Detects high-signal honeypot routes (`/.env`, `/wp-login.php`, `/admin/keys`, `/api/v1/secrets`), plants compiler-tracked `canary[str]` decoy tokens, scores scanner aggressiveness (`0..10000` bps), and computes non-blocking adaptive tarpit drip schedules.
- **`src/tarpit_alert.isr` (`Deception.Alert`, `Crypto.Rng`)**: Fires `deception_alert(...)` on tripped canary probes and seals a forward-secret `sonar` threat pulse with `X-Wing` KEM + Honey Encryption + `ML-DSA-65` signature + acoustic ratchet rotation.
- **`src/sqlite_sink.isr` (pure `uses []`)**: Emits SQLite WAL PRAGMAs, `CREATE TABLE IF NOT EXISTS sensor_events`, parameterized `INSERT` templates for direct `FFI("sqlite")` binding, SQL-injection-proof escaped `INSERT` rows (for `./memory/sensor_events.sql`), and structured JSONL telemetry.
- **`src/sensor_demo.isr`**: Runnable end-to-end demo keeping `Deception.Alert` strictly air-gapped from `FS.Write` (`E226`):
  ```bash
  isurus run --manifest isurus.toml src/sensor_demo.isr
  ```

## v0.8 Daemon and Live Aquarium

Run a bounded daemon patrol for local verification, or omit `--ticks` for continuous operation. The daemon discovers channel files with `fs_list_dir("./channels/")`, ignores non-JSON/path-traversal entries, reports quarantined channels, and supports SIGINT shutdown. `--leak-check` prints the remaining Perceus RC string count and exits nonzero if it is not zero.

```sh
# Three patrol ticks, 250 ms apart, with an explicit RC leak gate
isurus run --manifest isurus.toml src/main.isr -- --daemon --ticks 3 --interval 250 --leak-check

# Continuous daemon; stop with Ctrl-C
isurus run --manifest isurus.toml src/main.isr -- --daemon --interval 5000

# Live dashboard, status endpoint, and WebSocket status stream
isurus run src/serve.isr -- --port 8787
```

The server exposes `GET /` (dashboard), `GET /status` (JSON snapshot), and `GET /ws` (RFC 6455 text frames). The browser dashboard reconnects to `/ws` and updates its live status. Optional server flags `--max-conns N` and `--max-frames N` bound smoke-test sessions; defaults keep the server running and send up to 120 frames per WebSocket client. `--pod <name>` sets this pod's identity and `--host <ipv4>` selects the bind address (default `127.0.0.1`; use `0.0.0.0` to accept pods from other machines).

## Multi-Pod Sonar Mesh (real pod-to-pod transport)

The Sonar path is no longer in-memory. Each pod persists its own hybrid PQC KEM keypair and a separate ML-DSA signing keypair under `./memory/pod_<name>.{kem,sig}.key`, and `src/serve.isr` exposes:

- `GET /sonar/hello` → `{"pod","kem_pk","sig_pk"}` (this pod's public identity)
- `POST /sonar/pulse` → accepts a JSON envelope (`from`, `sig_pk`, `ct`, `honey`, `sig`, `gen`, `code`)

A sender (`src/sonar_mesh.isr`) fetches the peer's public key, encapsulates a fresh shared secret, derives the Honey key plus a KEM-ciphertext-bound nonce, signs `gen|code|honey_ct`, and POSTs the envelope. The receiver decapsulates with **its own** secret key, verifies the signature, Honey-decrypts the pulse, verifies the Sonar dialect token, and records the antibody for herd immunity. A pod holding the wrong key gets no error oracle: it returns a deterministic plausible decoy (`~0000.00120.…`) and never records the antibody.

```sh
# Terminal A: two pods on separate ports (add --host 0.0.0.0 for cross-machine)
isurus run --manifest isurus.toml src/serve.isr -- --port 9102 --pod beta
isurus run --manifest isurus.toml src/serve.isr -- --port 9103 --pod gamma

# Terminal B: alpha sends to beta, and replays the SAME envelope to gamma (decoy)
isurus run --manifest isurus.toml src/sonar_mesh.isr -- \
  --from alpha --peer http://127.0.0.1:9102 --decoy-peer http://127.0.0.1:9103

# Run it again: beta answers herd_block=true for the repeat pulse
```

Cross-machine pods bind a routable address (`--host 0.0.0.0`) and list each peer in `[policy].allow_hosts` (e.g. `allow_hosts = ["127.0.0.1", "10.0.0.12"]`); the envelope itself never carries a plaintext secret.


---

## Living Ecosystem Architecture (12 Pure Organs + Aquarium Server)

| Organ | Module | Role & Compiler Guarantee |
| :--- | :--- | :--- |
| **1. Heartbeat & Vitals** | [`src/life.isr`](src/life.isr) | Pure `uses []` (`pure module`) — tracks `energy`, `stress`, `health`, `age_ticks`, `mood` (`CALM`/`ALERT`/`STRESSED`/`EXHAUSTED`), and adaptive `heartbeat_interval_ms`; `clamp_pct` & `interval_from_stress` formally provable via `isurus prove --emit-smt2` |
| **2. Plastic Brain (Online ML)** | [`src/brain.isr`](src/brain.isr) | Pure `uses []` (`pure module`) — `SwimmerGenome` adapts via deterministic SGD (`learn`), gates decisions with `uncertain[SwimmerAction]` (`E248`), seals observations with **BLAKE2b-256**, and proves `clamp_budget` & `clamp_weight_bps` |
| **3. Genome Evolution & Dream Mode** | [`src/evolve.isr`](src/evolve.isr) | Pure `uses []` (`pure module`) — computes `dream_fitness_bps`, links generations into a tamper-evident **BLAKE2b-256 hash chain**, enforces automatic rollback on regression (`should_rollback`), and proves `clamp_fitness` |
| **4. Multi-Swimmer School** | [`src/school.isr`](src/school.isr) | Pure `uses []` (`pure module`) — coordinates **Scout** (`SCOUT_THROTTLE`), **Healer** (`HEALER_ESCALATE`), and **Guardian** (`GUARDIAN_QUARANTINE`) |
| **5. Immune System & Lure** | [`src/immune.isr`](src/immune.isr) + [`src/lure.isr`](src/lure.isr) | Pure `uses []` payload scanner + BLAKE2b antibody memory (`ct_eq`) paired with an air-gapped `Deception.Alert` honeypot lure (`E225`/`E226`) |
| **6. Live Aquarium Dashboard** | [`src/aquarium.isr`](src/aquarium.isr) + [`src/serve.isr`](src/serve.isr) | Pure HTML5 + inline `<svg>` aquarium renderer (`./memory/aquarium.html` snapshot on every patrol, or live HTTP server on `:8787` via `uses [Net.Listen]`) |
| **7. Sonar Bridge (`__ORG_ISURUSNA__/sonar` dependency)** | [`src/sonar_bridge.isr`](src/sonar_bridge.isr) ([`__ORG_ISURUSNA__/sonar`](https://github.com/__ORG_ISURUSNA__/sonar)) | Pure `uses []` (`pure module`) — Swimmer School speaks compact generation-mutating pulses (`#a331.09800.intruder` → `#80c7...`) sealed with **PQC KEM/Sign** & **Honey Encryption** (`decoy_ok=true`, 10% Rosetta Stone) and delegates the dialect to the signed `sonar` package (`make_frame`/`encode_pulse`/`check_intent_match`) |
| **8. Multi-Pod Ocean (Herd Immunity)** | [`src/ocean.isr`](src/ocean.isr) | Pure `uses []` (`pure module`) — `PodNode` shares quarantined antibody signatures from `seabox-pod-alpha` to `seabox-pod-beta` over Sonar for constant-time (`ct_eq`) zero-day blocking, and proves `oc_clamp_pods` (`1..=64`) |
| **9. Multi-Model Consensus** | [`src/consensus.isr`](src/consensus.isr) | Pure `uses []` (`pure module`) — `cs_judge_consensus` cross-checks `ai_infer("local", ...)` against `ai_infer("llama3", ...)`; agreement settles at `0.95` (`>= 0.80`), while disagreement drops to `0.45` so `settle` returns `None` and escalates to `Human.Approve` |
| **10. Verifiable Self-Healing Playbooks** | [`src/healer.isr`](src/healer.isr) | Pure `uses []` (`pure module`) — issues single-use `linear struct HealTicket` (`E219_USE_AFTER_MOVE`), executes & verifies post-heal stress vitals, triggers automatic rollback if stress does not drop within 3 ticks, and proves `hl_clamp_ticks` (`1..=10`) |
| **11. 24/7 Daemon Helpers** | [`src/daemon.isr`](src/daemon.isr) | Pure `uses []` helpers for safe channel-name filtering, JSON metric extraction, tick scheduling, and leak-free parser tests |
| **12. Live WebSocket Protocol** | [`src/websocket.isr`](src/websocket.isr) | Pure `uses []` HTTP routing, upgrade/header parsing, handshake, and text-frame helpers used by the live server |
| **13. Pod-to-Pod Sonar Transport** | [`src/sonar_mesh.isr`](src/sonar_mesh.isr) + [`src/serve.isr`](src/serve.isr) | Real HTTP envelope transport (`/sonar/hello`, `/sonar/pulse`) over persistent PQC pod identities ([`src/pod.isr`](src/pod.isr)) with pure wire helpers ([`src/sonar_wire.isr`](src/sonar_wire.isr)); a wrong-key pod receives a deterministic Honey decoy instead of an error oracle |

---

## Live Output (Multi-Pod Ocean, Consensus & Hash-Chained Evolution)

```text
=== Run 1 (Fresh Birth -> Dream Consolidation -> Herd Immunity -> Consensus -> Gen 1) ===
=== Seabox v0.6 — Multi-Pod Ocean & Consensus ===
born gen=0
swim[fs:metrics.api] ts=1797866956000 score=0.09415 school=SCHOOL_HEALTHY
  result: AUTONOMOUS: channel healthy — continue swimming
swim[fs:auth.gateway] ts=1797866956001 score=0.361774 school=HEALER_ESCALATE
  result: UNCERTAIN_ESCALATED: drain node & rotate pool
swim[fs:storage.node] ts=1797866956001 score=1 school=HEALER_ESCALATE
  result: APPROVED_REMEDIATION: drain node & rotate pool
IMMUNE[GUARDIAN_QUARANTINE]: quarantined fs:intruder.probe reason=detected marker: ;
heartbeat tick=0 mood=ALERT energy=85 stress=50 health=72 next_ms=2550
...
dream: consolidated memory fitness_bps=6934
swim[https:raw.githubusercontent.com] ts=1797866956403 score=0.1403987 school=SCHOOL_HEALTHY
sonar_tx: #a331.09800.intruder pqc_sig=true peer_ok=true decoy_ok=true
sonar_rosetta: [gen=1] QUARANTINE score=9800bps tag=intruder
HERD_IMMUNITY[seabox-pod-beta]: instant zero-day block via Sonar antibody (pods=2 blocks=1)
consensus: AGREED -> drain node & rotate pool
memory saved gen=1 seal=fc58a1a7d56059deb874d203d409eb718996ffc32d18cc24e584d4b35720bced chain=603dfce0c997eb09cb933647e4dce16a85c5f7707d8fe124d20c0dddacf4d1c5
aquarium snapshot saved: ./memory/aquarium.html

=== Run 2 (Wakes Gen 1 -> Dream Fitness 7319 -> Scout Auto-Throttles -> Sonar Mutates Gen 2) ===
woke gen=1 antibodies=3
...
swim[fs:auth.gateway] ts=1797866959562 score=0.550183 school=SCOUT_THROTTLE
  result: AUTONOMOUS: applied rate-limit throttle
dream: consolidated memory fitness_bps=7319
sonar_tx: #80c7.09800.intruder pqc_sig=true peer_ok=true decoy_ok=true
sonar_rosetta: [gen=2] QUARANTINE score=9800bps tag=intruder
HERD_IMMUNITY[seabox-pod-beta]: instant zero-day block via Sonar antibody (pods=2 blocks=1)
consensus: AGREED -> drain node & rotate pool
memory saved gen=2 seal=46622fee21026d6d1a7cad16dfe116fdbbce52b97ba6c0d053811b33f529e1c8 chain=7e493f5f68f3b6f432b0b02976c4aa4d0072339a0437becc22d9337c58e37433
aquarium snapshot saved: ./memory/aquarium.html
```

---

## Quick Start

Requires [`isurus`](https://github.com/__ORG_ISURUSNA__/isurus/releases/latest) (`v2.6.0+`) and a C99 compiler (`cc`, `clang`, `gcc`, or `zig cc`).

```sh
# 1. Check manifest policy and live Aquarium server
isurus check --manifest isurus.toml
isurus check src/serve.isr

# 2. Confirm all pure organs are 100% pure (zero side effects)
for f in src/brain.isr src/life.isr src/immune.isr src/evolve.isr src/school.isr src/aquarium.isr src/sonar_bridge.isr src/ocean.isr src/consensus.isr src/healer.isr src/daemon.isr src/websocket.isr; do
  isurus audit "$f"
done

# 3. Run unit tests across all 12 pure organs
for f in src/brain.isr src/life.isr src/immune.isr src/evolve.isr src/school.isr src/aquarium.isr src/sonar_bridge.isr src/ocean.isr src/consensus.isr src/healer.isr src/daemon.isr src/websocket.isr; do
  isurus test --ai "$f"
done

# 4. Formally emit SMT-LIB2 proof obligations
for f in src/brain.isr src/life.isr src/evolve.isr src/sonar_bridge.isr src/ocean.isr src/healer.isr src/daemon.isr; do
  isurus prove --emit-smt2 "$f"
done

# 5. Run live patrol, record trace, replay offline (RECORD_EQ_REPLAY=True), and inspect ./memory/aquarium.html
ISURUS_AI_MOCK="drain node & rotate pool" ISURUS_AUTO_APPROVE=1 isurus run --record swim.ytrace --manifest isurus.toml
rm -f memory/genome.json memory/aquarium.html
ISURUS_AUTO_APPROVE=1 isurus replay swim.ytrace --manifest isurus.toml

# 6. Verify the daemon has no live RC strings after a bounded run
isurus run --manifest isurus.toml src/main.isr -- --daemon --ticks 3 --interval 10 --leak-check

# 7. Serve the live Aquarium Dashboard on http://127.0.0.1:8787
isurus run src/serve.isr -- --port 8787
```

## __ORG_ISURUSNA_CAP__ Ecosystem

<p align="center">
  <a href="https://github.com/__ORG_ISURUSNA__">
    <img src="https://raw.githubusercontent.com/__ORG_ISURUSNA__/.github/main/profile/assets/ecosystem_map.svg" alt="__ORG_ISURUSNA_CAP__ Ecosystem Architecture" width="100%">
  </a>
</p>

| Repository | Role |
| :--- | :--- |
| **[`__ORG_ISURUSNA__/isurus`](https://github.com/__ORG_ISURUSNA__/isurus)** | Core AI-native (90/10) systems language — zero-dep Rust, ISO C99 + Cranelift JIT, closures/traits, `uses [...]`, PQC, `isurus prove`, 12-tool MCP |
| **[`__ORG_ISURUSNA__/shoal`](https://github.com/__ORG_ISURUSNA__/shoal)** | Deterministic, verifiable ML engine (`uses []` kernels, `pre`/`post` SGD contracts, BLAKE2b-256 checkpoints) |
| **[`__ORG_ISURUSNA__/sonar`](https://github.com/__ORG_ISURUSNA__/sonar)** | Private evolving acoustic dialect (`X-Wing` + `ML-DSA-65` envelopes, Honey Encryption decoys, forward-secrecy ratchet) |
| **[`__ORG_ISURUSNA__/seabox`](https://github.com/__ORG_ISURUSNA__/seabox)** | Living autonomous ML ecosystem (Scout/Healer/Guardian, Dream Mode, Multi-Pod Ocean, Live Aquarium WS) |
| **[`__ORG_ISURUSNA__/glassbox`](https://github.com/__ORG_ISURUSNA__/glassbox)** | AI Prompt Firewall & Honey Deception Lab (`untrusted[str]` taint gates, `secret[str]` canary, `linear AuditReceipt`, Honey Tarpit, X-Ray SVG) |
| **[`__ORG_ISURUSNA__/veil`](https://github.com/__ORG_ISURUSNA__/veil)** | Zero-Oracle Secrets & Lease Broker replacing `.env` (`HardwareKey` sealing, time-bounded `linear` leases, Honey Encryption decoys) |
| **[`__ORG_ISURUSNA__/terrarium`](https://github.com/__ORG_ISURUSNA__/terrarium)** | Living Ecosystem & Conservation Arena (`linear EnergyPacket` conservation, `trait CreatureBrain`, pure capturing closures) |
| **[`__ORG_ISURUSNA__/mycelium`](https://github.com/__ORG_ISURUSNA__/mycelium)** | Zero-Trust Capability-Market Agent Swarm (least-privilege `AgentNode` isolation, `linear TaskToken`, quorum closures) |
| **[`__ORG_ISURUSNA__/amber`](https://github.com/__ORG_ISURUSNA__/amber)** | Deterministic Time-Travel Replay Engine (BLAKE2b `AmberBlock` + `ct_eq`, `linear ReplayTicket`, What-If replay, SVG diff) |

## License

MIT
