# Five-Minute Peak Load Verification

## Table of Contents

- [Overview and Architectural Context](#overview-and-architectural-context)
- [Layered Architecture](#layered-architecture)
- [Request and Data Lifecycle](#request-and-data-lifecycle)
- [Schemas and Models Reference](#schemas-and-models-reference)
- [Testing and Quality Verification](#testing-and-quality-verification)
- [Troubleshooting](#troubleshooting)

## Overview and Architectural Context

US-15 exercises the student-facing weekly schedule and task board during a
five-minute period at a population of 1,000 concurrent synthetic users. Locust
issues authenticated reads at a five-second per-user cadence. The weekly
schedule receives 40 percent of requests. The Classroom, DUTIC, and unified task
routes receive 20 percent each. The route uses an explicit 07:45 Lima timestamp
to exercise the same next-class calculation regardless of when CI runs.

The benchmark reuses the CR-01 fixture and Compose topology. Each peak-profile
account has two classes and three assignments, including a manual assignment.
Startup assigns a different JWT to each synthetic account. No ports are
published, and the fixture and credentials are confined to a disposable
Compose network and volume.

## Layered Architecture

- The runner creates the network, migrates PostgreSQL, seeds students, starts
  the four FastAPI replicas and the database observer, and starts Locust after
  the services report ready.
- The NGINX gateway balances requests across FastAPI replicas. The router
  resolves the institutional student identity and validates query parameters.
- The schedule calculator builds the weekly response and next-class countdown.
  The academic repository opens a SQLAlchemy session and queries the student's
  enrollment, course blocks, and assignments.
- PostgreSQL stores the synthetic dataset, and the independent observer samples
  database connections, active queries, lock waits, and deadlocks once per
  second. The host runner combines those samples with Locust evidence and cgroup
  memory peaks to evaluate the run.

## Request and Data Lifecycle

```mermaid
sequenceDiagram
    participant Runner as Host Runner
    participant Load as Locust
    participant API as NGINX and FastAPI
    participant DB as PostgreSQL
    participant Observer as Database Observer
    Runner->>DB: Apply migrations and seed synthetic students
    Runner->>Load: Spawn 1,000 authenticated sessions
    loop At least 300 seconds at full population
        Load->>API: Read schedule or task data using a student JWT
        API->>DB: Query the student's enrollment or assignments
        DB-->>API: Return matching rows
        API-->>Load: Return a validated response
        Observer->>DB: Sample connections, lock waits, and deadlocks
    end
    Load-->>Runner: Return raw latency and request evidence
    Observer-->>Runner: Return timestamped connection evidence
    Runner->>Runner: Evaluate the thresholds and preserve the report
```

## Schemas and Models Reference

| Structure | Source | Purpose |
| --- | --- | --- |
| Scenario | `backend/tests/load/scenarios.py` | Read route, expected status, and participant role |
| Student fixture | `backend/tests/load/seed_load_users.py` | Synthetic identity, enrollment, and isolated JWT |
| WeeklyScheduleResponse | `backend/app/schemas/academic.py` | Seven days, enrolled sessions, and next-class data |
| summary.json | `scripts/run_load_tests.py` | Per-route p95 and p99, aggregate failures, connection peak, and verdict |
| resources.jsonl | `backend/tests/load/monitor.py` | Timestamp, total and active connections, waiting locks, and deadlocks |

## Testing and Quality Verification

```bash
python3 scripts/run_load_tests.py --profile peak --output perf-results/us15
docker compose exec -T backend python -m pytest tests/load/test_peak_load.py -q
```

CI runs the standard CR-01 gate and the US-15 peak workload and preserves both
sets of artifacts. US-15 expects per-route p95 and p99 below 500 ms, a combined
HTTP and response-contract failure rate below 0.5 percent, and zero database
deadlocks or pool exhaustion errors. CR-01 has its own route mix and thresholds.

## Troubleshooting

> [!NOTE]
> Compare results on the same runner with the same CPU allocation and fixture
> version. The evidence covers the Docker benchmark topology.

- For high endpoint latency, compare end-to-end latency with the API processing
  times and look at the per-worker request counts in the report.
- For missing resource samples, inspect the observer health check and
  `resources.jsonl` before changing thresholds.
- For an early stop, inspect the ramp, the population count, and
  `orchestration.log` before reading percentile results.

See the [US-15 runbook](https://github.com/MarcoXMarquez/CampusUNSA/blob/main/docs/testing/us15-peak-load-verification.md)
and [issue #15](https://github.com/MarcoXMarquez/CampusUNSA/issues/15).
