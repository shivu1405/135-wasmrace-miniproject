# WasmRace

**Testing asynchronous capability-revocation races at WebAssembly host interfaces**

A research prototype that checks what a WebAssembly host does when a capability is revoked while an
asynchronous operation that uses it is still running.

> **Status:** research prototype. It does not claim a defect in Wasmtime, does not implement runtime-level
> revocation, and models external side effects as logged events rather than real I/O.

---

## About

A WebAssembly host gives a guest module access to resources through capabilities. A capability can be revoked
at any moment, including while an asynchronous host operation that depends on it is still in flight. The host
must then decide whether to cancel the operation, let it complete, or let it complete but withhold the result.
Conventional runtime testing does not examine this window.

WasmRace treats three events as separate observables:

| Observable | Meaning |
|---|---|
| Completion | the host finished the operation |
| Delivery | the result reached the guest module |
| Side effect | the externally visible action took place |

The event sequence studied is **Start -> Revoke -> Complete -> Deliver**.

![Event sequence](docs/images/event-sequence.png)

## Features

- Separates completion, delivery and side effects as independent observables.
- Three revocation policies: Immediate, Completion and Epoch-based.
- 100 generated scenarios across ten event-ordering categories.
- Rust replay on Wasmtime v51.0.0 with a guest return-code check (`guest_code_mismatch`).
- Real asynchronous host function raced against a revoke controller at 31 revoke times per policy.
- Deterministic timing through tokio's paused virtual clock.
- Policy oracle plus a run-by-run differential comparison between Python and Rust.
- Schedule shrinker that reduces a failing run to a minimal counterexample.
- Injected faults to prove the oracles can detect violations.
- One script that regenerates every result into a single audit log.

## System Architecture

A Python reference simulator generates and judges scenarios. Two Rust executors run the same logic on
Wasmtime: a synchronous replay and an asynchronous sweep. A comparator ties the two sides together.

![System architecture](docs/images/architecture.png)

### Data flow

![DFD level 0](docs/images/dfd-level0.png)

![DFD level 1](docs/images/dfd-level1.png)

### Use cases

![Use case diagram](docs/images/use-case.png)

### Class diagram

![Class diagram](docs/images/class-diagram.png)

### Sequence of one asynchronous run

![Sequence diagram](docs/images/sequence-diagram.png)

### Flowcharts

![Replay flowchart](docs/images/flowchart-replay.png)

![Async sweep flowchart](docs/images/flowchart-async.png)

### Result data model

![ER diagram](docs/images/er-diagram.png)

## Requirements

- **Operating system:** 64-bit Windows 10/11 (documented target); Linux and macOS via `run_all.sh`
- **Python:** 3.13 or later
- **Rust and Cargo:** 1.100 or later
- **Runtime under test:** Wasmtime 51.0.0 (pinned by `Cargo.lock`)
- **Async runtime:** Tokio 1.54.1
- **Serialization:** serde 1.0.229, serde_json 1.0.154
- **Tests:** Python `unittest` (13 simulator tests and 9 shrinker tests)
- **Version control:** Git
- **Editor:** VS Code or any editor with Python and Rust support

Reference machine: Windows 11, Intel Core i5-1335U.

## Installation and Usage

```bash
git clone https://github.com/<your-username>/wasmrace.git
cd wasmrace
```

Run the tests:

```bash
python -m unittest -v test_wasmrace test_shrinker
```

Run the simulator and the Wasmtime replay, then compare them:

```bash
python wasmrace.py --outdir results
cargo run --bin replay
python compare.py results/results.json results_wasmtime/results.json
```

Run the asynchronous sweep, including one injected fault:

```bash
cargo run --bin async_sweep
cargo run --bin async_sweep -- effect_on_cancel
```

Run everything and write one audit log:

```bat
scripts\run_all.bat
```

Example console output (illustrative layout):

![Console output](docs/images/console.png)

## Output

### 1. Simulator and replay agreement

100 scenarios x 3 policies = 300 runs per mode, 900 runs in total.

| Mode | Runs | Flagged | Mismatches vs simulator |
|---|---|---|---|
| Baseline | 300 | 0 | 0 |
| `skip_delivery_check` | 300 | 79 | 0 |
| `accept_revoked_start` | 300 | 69 | 0 |

### 2. Asynchronous policy trade-off

31 revoke times per policy.

| Policy | Delivered | Discarded | Cancelled | Effects after revoke | Deliveries after revoke |
|---|---|---|---|---|---|
| Immediate | 11 | 10 | 10 | 0 | 0 |
| Completion | 31 | 0 | 0 | 10 | 20 |
| Epoch-based | 11 | 20 | 0 | 10 | 0 |

![Policy trade-off](docs/images/policy-tradeoff.png)

### 3. Fault detection

| Fault | Outcome mismatches | Extra deliveries after revoke | Extra effects after revoke |
|---|---|---|---|
| `skip_delivery_check` | 30 | 30 | 0 |
| `ignore_cancel` | 10 | 0 | 10 |
| `no_epoch_bump` | 20 | 20 | 0 |
| `effect_on_cancel` | 0 | 0 | 10 |

![Fault detection](docs/images/fault-detection.png)

`effect_on_cancel` leaves every outcome correct. Only the side-effect log shows the ten effects that happened
after revocation, so an outcome-only check would report that run set as clean.

## Results and Impact

The three observables genuinely diverge. Only Immediate prevents a side effect after a revoke. Completion
delivers results after revocation by design. Epoch-based never delivers a late result, yet the effect still
occurs, because discarding a result does not undo an action that already happened.

The harness gives runtime and host-interface designers a structured way to describe, test and compare
revocation behaviour under asynchronous conditions, with reproducible JSON evidence for every run.

## Limitations

1. The replay is a port of the simulator, so agreement shows consistency, not independent verification.
2. The replay's host functions are synchronous; only the sweep uses a real asynchronous host function.
3. The sweep covers one operation shape with fixed durations under a paused virtual clock.
4. Expected outcomes come from the authors' own timeline model.
5. Side effects are logged events, not real file or network I/O.
6. Only Wasmtime on one Windows machine was evaluated.

## Repository Layout

```
wasmrace/
  README.md   LICENSE   CITATION.cff   .gitignore
  wasmrace.py   shrinker.py   compare.py
  test_wasmrace.py   test_shrinker.py
  scenarios.json   Cargo.toml   Cargo.lock
  src/bin/replay.rs   src/bin/async_sweep.rs
  scripts/run_all.bat   scripts/run_all.sh
  docs/images/        figures used in this README
```

## Authors

Developed by **Shivasri S(212224220098)** and **Yashaswini S(212224220123)**, Information Technology , Saveetha Engineering College.

## References

1. WebAssembly Core Specification, W3C.
2. WebAssembly System Interface (WASI), design principles. https://github.com/WebAssembly/WASI
3. Bytecode Alliance, Wasmtime. https://wasmtime.dev
4. Tokio, an asynchronous Rust runtime. https://tokio.rs
5. OWASP, WebAssembly Host Boundary and WASI Misconfigurations, Web Security Testing Guide.

## Licence

MIT. See [LICENSE](LICENSE).
