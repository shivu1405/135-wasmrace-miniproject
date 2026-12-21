# WasmRace: Testing Asynchronous Capability-Revocation Races at WebAssembly Host Interfaces

A research prototype that studies what a WebAssembly host should do when a capability is revoked
while an asynchronous host operation using that capability is still in flight, and a test harness
that detects when that behaviour contradicts a declared revocation policy.

## About

WasmRace is a prototype test harness designed to separate three events that are usually treated as one:
operation completion, guest-visible result delivery, and external side effects. When a host revokes a
capability, an operation may already be running. The question is whether it should be cancelled, allowed
to finish, or allowed to finish but blocked from returning its result to the guest. Conventional runtime
testing does not model a capability whose validity changes mid-operation, so this race is rarely examined.

The project implements a Python reference simulator with 100 generatable scenarios and three revocation
policies (Immediate, Completion, Epoch-based), a Rust replay that executes the same scenarios through
Wasmtime v51.0.0 with a guest return-code check, and an asynchronous sweep that races a revoke controller
against a real async host function at 31 revoke times. A policy oracle, a schedule shrinker, fault
injection and a run-by-run comparator complete the harness. All 900 replay runs agreed with the simulator,
and the async sweep exposed a case where every outcome is correct but the side effect still occurs after
revocation, which only a side-effect log can see.

## Features

- Separates operation completion, result delivery and external side effects as independent observables.
- Three configurable revocation policies: Immediate, Completion and Epoch-based.
- 100 multi-capability scenarios across ten event-ordering categories.
- Rust replay on Wasmtime with a guest return-code check (`guest_code_mismatch` detection).
- Real asynchronous host function driven by a tokio revoke controller at 31 revoke times per policy.
- Deterministic timing through tokio's paused virtual clock, so results do not depend on machine load.
- Policy-based oracle plus a differential oracle comparing Python and Rust run by run.
- Schedule shrinker that reduces a failing run to a minimal counterexample.
- Five injected faults (two in the replay, four in the sweep) with per-signal detection counts.
- One-command automation that regenerates every result into a single audit log.

## Requirements

- **Operating System:** 64-bit Windows 10/11 (documented target) or Linux/macOS with the shell script.
- **Python:** 3.13 or later for the simulator, shrinker and comparator.
- **Rust Toolchain:** Rust and Cargo 1.100 or later.
- **Runtime Under Test:** Wasmtime 51.0.0, pinned through `Cargo.lock`.
- **Async Runtime:** Tokio 1.54.1 with the `full` and `test-util` features.
- **Serialization:** serde 1.0.229 and serde_json 1.0.154.
- **Testing:** Python `unittest` (bundled), 13 simulator tests and 9 shrinker tests.
- **Version Control:** Git for reproducible artifact history.
- **IDE:** VS Code or any editor with Rust and Python support.

## System Architecture

The harness is a layered pipeline. The Model and Generator produce valid schedules, the Executor drives
either the Python simulator or Wasmtime, the Oracle judges the trace, the Shrinker reduces failures, and
the artifact writer persists JSON evidence.

```
Python simulator (wasmrace.py)  --scenarios-->  Rust replay (replay.rs)  -->  Wasmtime v51.0.0
        |                                              |
        |                                              +--> async sweep (async_sweep.rs)
        v                                              v
   results.json  <---- compare.py (run-by-run) ---->  results_wasmtime/out_async
```

Event sequence studied: **Start -> Revoke -> Complete -> Deliver**, with revoke windows A (during
operation), B (after completion, before delivery) and C (after delivery).

## Output

**Output 1 - Simulator and replay agreement.** 100 scenarios x 3 policies, 900 runs. Baseline produced
0 flagged runs and 0 mismatches; `skip_delivery_check` produced 79 flagged runs on both sides and
`accept_revoked_start` produced 69, with 0 mismatching runs in each mode.

**Output 2 - Asynchronous policy trade-off.** 31 revoke times x 3 policies.

| Policy | Delivered | Discarded | Cancelled | Effects after revoke | Deliveries after revoke |
|---|---|---|---|---|---|
| Immediate | 11 | 10 | 10 | 0 | 0 |
| Completion | 31 | 0 | 0 | 10 | 20 |
| Epoch-based | 11 | 20 | 0 | 10 | 0 |

**Output 3 - Fault detection.** All four async faults detected, with 0 expected-outcome mismatches on the
baseline.

| Fault | Outcome mismatches | Extra deliveries after revoke | Extra effects after revoke |
|---|---|---|---|
| skip_delivery_check | 30 | 30 | 0 |
| ignore_cancel | 10 | 0 | 10 |
| no_epoch_bump | 20 | 20 | 0 |
| effect_on_cancel | 0 | 0 | 10 |

**Detection accuracy:** 100% of injected faults were detected once the side-effect log was included;
`effect_on_cancel` would have been missed entirely by an outcome-only oracle.

## Results and Impact

WasmRace shows that the three observables genuinely diverge. Only Immediate prevents a side effect from
occurring after a revoke. Completion delivers results after revocation by design. Epoch-based never
delivers after a revoke yet still allows the effect, which demonstrates that discarding a result does not
undo an action that already happened.

The harness gives runtime and host-interface designers a structured way to describe, test and compare
revocation behaviour under asynchronous conditions, and it produces reproducible JSON evidence for each
run. The design is extensible to other runtimes such as WAMR and WasmEdge through adapters, and to real
I/O side effects in future work.

This is a research prototype. It does not claim a defect in Wasmtime, does not implement runtime-level
revocation, and models external side effects as logged events rather than real I/O.

## Articles Published / References

1. "Towards Least-Privilege WebAssembly Applications: Transparent Interposition for WebAssembly Components," ACM, 2026, doi: 10.1145/3801119.3801125.
2. OWASP, "WebAssembly Host Boundary and WASI Misconfigurations," OWASP Web Security Testing Guide.
3. "Cyber-physical WebAssembly: Secure Hardware Interfaces," arXiv:2410.22919.
4. "Consequence-Bound Execution Authority for Autonomous Systems," IETF Internet-Draft draft-das-consequence-bound-execution-authority-00, work in progress.
5. "Agent Interaction & Delegation Protocol (AIDP)," IETF Internet-Draft draft-vandoulas-aidp-03, 2026, work in progress.
6. Bytecode Alliance, "Wasmtime." [Online]. Available: https://wasmtime.dev

## Authors

Developed by Shivasri S [212224220098] and Yashaswini S [2122242200123], [Department, Institution].

## Licence

MIT Licence. See `LICENSE`.
