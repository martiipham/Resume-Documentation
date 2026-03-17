# Sanitized Metrics & Evidence Pack

## Scope
- [VERIFIED] Source: repository structure, git history, local runtime artifacts, and direct command outputs from this environment.
- [VERIFIED] Time window for concentrated build/activity claims: 2026-03-11 through 2026-03-17.
- [VERIFIED] This pack excludes proprietary code excerpts, credentials, prompts, and internal heuristics.

## 1) Verified Repository Stats

| Metric | Value | Tag | Why It Matters |
|---|---:|---|---|
| Code files (selected executable/web languages) | 381 | VERIFIED | Indicates non-trivial implementation surface |
| Code lines (same scope) | 140,826 | VERIFIED | Shows engineering volume; still requires quality context |
| Language mix (top by lines) | JS 77,031; Python 17,269; MJS 14,779; TSX 12,244; TS 3,748 | VERIFIED | Confirms multi-language stack complexity |
| Test-like files discovered | 21 | VERIFIED | Indicates non-zero test investment |
| Spot test runs | 36/36 + 7/7 + 8/8 passing (sample suites) | VERIFIED | Demonstrates some executable validation, not full coverage |
| Dependencies across manifests | 61 | VERIFIED | Proxy for integration/maintenance complexity |

- [INFERRED] The codebase is technically broad for a solo-led rapid build.
- [INFERRED] Test maturity is partial and likely uneven across components.

## 2) Verified Runtime / Telemetry Stats

| Artifact Family (current + archived shards) | Entries | First Timestamp | Last Timestamp | Tag |
|---|---:|---|---|---|
| Task execution events | 2,019 | 2026-03-11T20:03:43.775Z | 2026-03-17T16:32:18.435Z | VERIFIED |
| Spend/inference events | 1,990 | 2026-03-11T05:54:51.453Z | 2026-03-17T16:32:18.432Z | VERIFIED |
| Routing decision events | 1,985 | 2026-03-11T19:00:00.662Z | 2026-03-17T16:32:18.435Z | VERIFIED |
| Job events | 661 | 2026-03-11T05:32:16.487Z | 2026-03-17T16:31:46.272Z | VERIFIED |
| Handoff queue events | 1,945 | 2026-03-12T06:34:19.248Z | 2026-03-17T16:41:19.669Z | VERIFIED |

- [INFERRED] Event volume supports that this was exercised as a live system, not only static code.

## 3) Deployable Service Summary

| Runtime Surface | Evidence | Tag |
|---|---|---|
| Orchestrator process | dedicated entry script present | VERIFIED |
| Control plane server | dedicated board/API server script present | VERIFIED |
| Bot interface | dedicated bot entry script present | VERIFIED |
| Web app A | standalone app package present | VERIFIED |
| Web app B | standalone app package present | VERIFIED |
| Python backend | backend service entry file present | VERIFIED |
| Python app frontend | separate frontend package present | VERIFIED |

- [ESTIMATED] Deployable runtime surfaces: ~7 primary entry surfaces.

## 4) API Surface Summary (High-Level)

| Surface | Count Basis | Value | Tag |
|---|---|---:|---|
| Control plane API branches | route-condition scan in control server | 64 | VERIFIED |
| Python backend route decorators | Flask-style route scan | 111 | VERIFIED |
| Next-style API route files | file count under app API directory | 7 | VERIFIED |
| Combined high-level route units | sum of heterogeneous route indicators | ~182 | ESTIMATED |

- [INFERRED] API scope is meaningful, but endpoint semantics and auth posture require deeper review before external claims.

## 5) Persistence / Storage Summary

| Storage Area | Observed Size | Tag | Notes |
|---|---:|---|---|
| `state` directory | 80MB | VERIFIED | Heavy operational logs and model/state artifacts |
| `data` directory | 4.7MB | VERIFIED | Supporting analytics/report artifacts |
| SQLite analytics DB | 1.5MB | VERIFIED | Token/analytics style persistence |
| SQLite ledger DB | 508KB | VERIFIED | Additional ledger/state persistence |
| App SQLite DB | 12KB | VERIFIED | App-level DB artifact present |

- [INFERRED] Persistence design prioritizes traceability/replay over distributed scalability.

## 6) Scheduling / Automation Summary

| Automation Mechanism | Evidence | Tag |
|---|---|---|
| Health workflow | scheduled + manual CI workflow present | VERIFIED |
| Daily pulse workflow | scheduled + manual CI workflow present | VERIFIED |
| Deploy workflow | push/manual workflow with health check step | VERIFIED |
| Process supervision config | process manager config present | VERIFIED |

- [INFERRED] Automation maturity is solid for rapid-build stage, but not equivalent to regulated production controls.

## 7) Observability and Fault-Tolerance Patterns

- [VERIFIED] Append-only telemetry logs for execution, routing, spend, and jobs.
- [VERIFIED] Health snapshots and periodic health-check automation.
- [VERIFIED] Rate limiting and process-level crash-handling patterns present in control-plane server.
- [VERIFIED] Retry/timeout patterns exist in task execution stack (from module structure and test context).
- [INFERRED] Strong introspection capability; resilience under sustained high load remains uncertain.

## 8) Safe Reproducible Tables (No Code Exposure)

### Table A: Build Window Evidence
| Metric | Value | Tag |
|---|---|---|
| Commits in week window | 39 | VERIFIED |
| Founder-attributed commits | 37 (94.9%) | VERIFIED |
| Window elapsed time | 6.65 days | VERIFIED |

### Table B: Runtime Activity Evidence
| Stream | Count | Tag |
|---|---:|---|
| Task executions | 2,019 | VERIFIED |
| Routing decisions | 1,985 | VERIFIED |
| Spend events | 1,990 | VERIFIED |
| Jobs | 661 | VERIFIED |

### Table C: Technical Scope Evidence
| Dimension | Value | Tag |
|---|---:|---|
| Code files (scoped) | 381 | VERIFIED |
| Code lines (scoped) | 140,826 | VERIFIED |
| Dependency entries | 61 | VERIFIED |

- [INFERRED] These tables are suitable for external technical screening because they are reproducible and avoid proprietary implementation detail.
