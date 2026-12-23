# Forge --- Distributed AI Agent Runtime

> **Project plan and implementation roadmap**\
> A Go-based runtime for executing AI agents with isolated tools,
> persistent sessions, scheduling, and operational observability.

## 1. Project overview

Forge is a self-hostable AI agent runtime. It provides the
infrastructure around an agent rather than focusing on a chat interface:
session lifecycle, model-provider integration, tool execution,
sandboxing, persistence, task scheduling, and monitoring.

A user submits a task through an API. Forge creates or resumes an agent
session, runs the agent loop, dispatches tool calls to controlled
execution backends, persists events and results, and exposes status and
telemetry.

The project should demonstrate practical infrastructure engineering:
Linux systems knowledge, Go concurrency, networking, distributed task
processing, container isolation, reliability, and observability.

### Goals

-   Provide a clean API for creating, running, inspecting, and
    cancelling agent sessions.
-   Support pluggable LLM providers and tools.
-   Execute tools through isolated workers rather than inside the API
    process.
-   Persist session state and execution events.
-   Handle worker failures, timeouts, retries, and cancellation.
-   Expose metrics, structured logs, and traces.
-   Run locally with Docker Compose, then support multiple worker
    machines.

### Non-goals for the first release

-   Recreating every feature of Hermes Agent.
-   Training or hosting an LLM.
-   Building a polished consumer chat application.
-   Supporting arbitrary untrusted code without a sandbox.
-   Implementing a full Kubernetes replacement.
-   Claiming exactly-once execution for external side effects.

## 2. Target architecture

``` text
                         Client / CLI
                              |
                       HTTP API Gateway
                              |
                      Agent Controller
                       /            \
              Session Store      Scheduler
                                    |
                               Job Queue
                                    |
                         +----------+----------+
                         |                     |
                    Agent Worker          Agent Worker
                         |                     |
                    Agent Loop             Agent Loop
                         |                     |
                     Tool Router           Tool Router
                         |                     |
                   Execution Backend     Execution Backend
                         |                     |
                    Sandbox Runtime      Sandbox Runtime
                         |                     |
                   Shell / Files / MCP / HTTP tools

              PostgreSQL: sessions, events, task state
              Redis: queue, leases, transient coordination
              Prometheus + Grafana: metrics and dashboards
```

### Core design principles

1.  **Separate control plane and execution plane.** The API and
    scheduler coordinate work; workers execute agent tasks and tools.
2.  **Keep the API process out of the sandbox.** Tool execution happens
    in a separate process or container with explicit limits.
3.  **Persist before acknowledging important state changes.** Session
    events and task transitions must survive process restarts.
4.  **Make execution state explicit.** Use documented state machines
    rather than implicit goroutine state.
5.  **Design for at-least-once delivery.** Use idempotency keys and
    deduplication where possible; document side-effect limitations.
6.  **Make resource and security boundaries visible.** Timeouts,
    permissions, quotas, and network policy should be configurable and
    testable.

## 3. Technology choices

  -----------------------------------------------------------------------
  Area                    Initial choice          Reason
  ----------------------- ----------------------- -----------------------
  Main language           Go                      Concurrency,
                                                  networking, deployment
                                                  simplicity

  API                     `net/http` or Chi       Small HTTP control
                                                  plane

  Internal RPC            gRPC, introduced when   Typed worker
                          needed                  communication

  Database                PostgreSQL              Durable sessions,
                                                  events, and task state

  Queue                   Redis Streams or a      Initial job dispatch
                          Redis-backed queue      and consumer groups

  Container runtime       Docker initially;       Isolated tool execution
                          Podman-compatible       
                          design where practical  

  Sandbox controls        Linux namespaces,       Defense in depth
                          cgroups v2, seccomp,    
                          capability dropping     

  Model integration       Provider adapter        Avoid coupling runtime
                          interface               to one vendor

  Metrics                 Prometheus              Runtime and worker
                                                  metrics

  Dashboards              Grafana                 Operational visibility

  Logs                    Structured JSON logs    Searchable diagnostics

  Tracing                 OpenTelemetry           Cross-service request
                                                  and task traces

  Local environment       Docker Compose          Reproducible
                                                  development
  -----------------------------------------------------------------------

Keep the first version small. Do not introduce Kubernetes, Kafka, etcd,
or a complex plugin system until a concrete requirement justifies them.

## 4. Repository structure

``` text
forge/
├── cmd/
│   ├── forge-api/
│   ├── forge-worker/
│   └── forge-cli/
├── internal/
│   ├── api/
│   ├── agent/
│   ├── provider/
│   ├── tools/
│   ├── scheduler/
│   ├── queue/
│   ├── sessions/
│   ├── store/
│   ├── worker/
│   ├── sandbox/
│   ├── config/
│   └── telemetry/
├── migrations/
├── deployments/
│   ├── compose/
│   └── systemd/
├── configs/
├── scripts/
├── docs/
│   ├── architecture.md
│   ├── threat-model.md
│   ├── operations.md
│   └── benchmarks.md
├── test/
│   ├── integration/
│   └── load/
├── Dockerfile
├── compose.yaml
├── Makefile
└── README.md
```

Keep packages organized around responsibilities. Avoid turning every
directory into a separate service before the boundaries are understood.

## 5. Functional requirements

### 5.1 Agent runtime

-   Implement an agent execution loop: receive task, request model
    response, inspect response, dispatch tool calls, append results, and
    continue until completion or a configured limit.
-   Define provider interfaces so the runtime can support more than one
    model provider.
-   Support tool-call and text responses.
-   Enforce maximum steps, wall-clock duration, and token budgets where
    provider usage data is available.
-   Support cancellation through Go contexts.
-   Store each model request, tool call, tool result, and final response
    as an ordered session event.
-   Make model errors, tool errors, timeouts, and budget exhaustion
    distinct outcomes.

### 5.2 Tool system

Start with a small set of tools:

-   `shell`: run an allowlisted command in a sandbox.
-   `file_read`: read files from an explicitly mounted workspace.
-   `file_write`: write files within that workspace.
-   `http_request`: make constrained outbound HTTP requests.
-   `time`: return the current time.

Each tool definition should include a name, description, input schema,
execution timeout, and permission requirements.

Tool execution must validate inputs and outputs. Do not pass
model-generated strings to a host shell without controlled argument
handling. Never mount host credentials or the Docker socket into an
agent sandbox.

### 5.3 Session management

Suggested session states:

``` text
CREATED -> QUEUED -> RUNNING -> COMPLETED
                       |  |
                       |  +-> FAILED
                       +----> CANCELLED
                       +----> TIMED_OUT
```

-   Create, retrieve, list, and cancel sessions.
-   Resume a session from persisted events.
-   Store session ownership and enforce access checks.
-   Use optimistic versioning or row locking for concurrent updates.
-   Keep an audit trail of state transitions.

### 5.4 Worker management

-   Workers register with a unique worker ID and supported capabilities.
-   Workers periodically send heartbeats.
-   Scheduler dispatches tasks to eligible workers.
-   Workers advertise capacity and current load.
-   Expired leases make unfinished jobs eligible for recovery.
-   Graceful shutdown stops accepting new jobs and allows active jobs to
    finish within a deadline.

### 5.5 Scheduling and queue semantics

-   Support FIFO scheduling initially.
-   Add priority classes after the basic queue is reliable.
-   Use leases with expiry and renewal.
-   Retry transient failures with exponential backoff and jitter.
-   Move repeatedly failing jobs to a dead-letter state.
-   Use idempotency keys to prevent duplicate submission.
-   Record attempts and failure reasons.

Do not assume that a worker crash means a tool had no effect. External
side effects may have happened before the worker lost its lease.

## 6. Implementation roadmap

### Phase 0 --- Design and repository foundation

**Deliverables**

-   Architecture diagram and component responsibilities.
-   API contract and initial data model.
-   Threat model for model-generated tool calls.
-   Go module, configuration loader, structured logging, linting, and
    test setup.
-   Local development environment.

**Acceptance criteria**

-   `go test ./...` passes.
-   API and worker binaries start with validated configuration.
-   Logs include service name, request ID, and timestamp.
-   README explains how to run the empty skeleton.

### Phase 1 --- Single-process agent runtime

**Deliverables**

-   Provider interface and one working provider adapter.
-   Agent loop with bounded steps.
-   Tool registry and schema validation.
-   Basic tools: time and workspace file read/write.
-   In-memory session implementation for development.
-   CLI command to submit a task.

**Acceptance criteria**

-   A task can invoke a tool and use its result in a subsequent model
    turn.
-   Invalid tool arguments are rejected.
-   Context cancellation stops the loop.
-   Step and time limits are enforced.
-   Unit tests cover the agent loop and tool dispatch.

### Phase 2 --- Durable sessions and HTTP API

**Deliverables**

-   PostgreSQL schema and migrations.
-   Persistent sessions and append-only event records.
-   HTTP endpoints for creating, inspecting, and cancelling sessions.
-   API authentication for non-local deployments.
-   Request validation and consistent error responses.

**Initial API**

  Method   Endpoint                     Purpose
  -------- ---------------------------- ----------------------------
  POST     `/v1/sessions`               Create and start a session
  GET      `/v1/sessions/{id}`          Get session status
  GET      `/v1/sessions/{id}/events`   Read session events
  POST     `/v1/sessions/{id}/cancel`   Request cancellation
  GET      `/healthz`                   Liveness check
  GET      `/readyz`                    Readiness check
  GET      `/metrics`                   Prometheus metrics

**Acceptance criteria**

-   Sessions and events survive API restarts.
-   Repeated client submissions with the same idempotency key do not
    create duplicate sessions.
-   Unauthorized users cannot access another user's sessions.
-   Database migrations can be applied from a clean database.

### Phase 3 --- Separate workers and distributed queue

**Deliverables**

-   Redis-backed task queue.
-   Separate worker binary.
-   Worker registration and heartbeat.
-   Job leases and lease renewal.
-   Retry policy and dead-letter state.
-   Graceful worker shutdown.
-   Scheduler dispatch based on worker capability and available
    capacity.

**Acceptance criteria**

-   API and worker run as separate processes.
-   Multiple workers can consume tasks.
-   Killing a worker does not permanently strand a leased task.
-   Expired tasks can be recovered without silently losing session
    state.
-   Duplicate delivery does not create duplicate session transitions.
-   Integration tests exercise worker crashes and queue recovery.

### Phase 4 --- Isolated tool execution

**Deliverables**

-   Container-based execution backend.
-   Per-task workspace with controlled mounts.
-   CPU, memory, process-count, and wall-clock limits.
-   Non-root execution user.
-   Read-only root filesystem where feasible.
-   Drop unnecessary Linux capabilities.
-   Disable network access by default; allow only explicitly configured
    access.
-   Cleanup of containers, temporary files, and workspaces.
-   Execution audit records.

**Security baseline**

-   Never expose the host Docker or Podman socket to an agent.
-   Never mount the host root filesystem or user home directory.
-   Do not inject cloud credentials or application secrets into tool
    containers.
-   Apply seccomp and AppArmor or another available MAC policy where
    supported.
-   Treat container isolation as one layer, not a complete security
    boundary.
-   Document the host-kernel trust assumption and sandbox limitations.

**Acceptance criteria**

-   A tool cannot read files outside its mounted workspace in the tested
    configuration.
-   CPU, memory, process, and timeout limits are enforced.
-   Network is unavailable by default from the sandbox.
-   Timed-out and cancelled executions are cleaned up.
-   Tests verify that one session cannot access another session's
    workspace.

### Phase 5 --- Observability and operational reliability

**Deliverables**

-   Prometheus metrics for API, scheduler, queue, workers, and tool
    execution.
-   Grafana dashboard.
-   Structured logs with session, task, worker, and trace identifiers.
-   OpenTelemetry traces across API, queue, worker, and tool execution.
-   Alerts for worker unavailability, queue growth, high failure rate,
    and resource exhaustion.
-   Operational runbook.

**Suggested metrics**

``` text
forge_sessions_total
forge_session_duration_seconds
forge_agent_steps_total
forge_tool_calls_total
forge_tool_execution_duration_seconds
forge_tool_errors_total
forge_queue_depth
forge_job_attempts_total
forge_worker_heartbeats
forge_worker_active_jobs
forge_sandbox_memory_bytes
forge_sandbox_cpu_seconds_total
```

**Acceptance criteria**

-   A single session can be traced from API request to worker and tool
    result.
-   Dashboard shows queue depth, worker health, execution latency, and
    failures.
-   Alerts can be triggered in a test environment.
-   Logs avoid recording API keys, provider secrets, and sensitive tool
    input by default.

### Phase 6 --- Multi-machine deployment and benchmarking

**Deliverables**

-   Deploy control-plane services and workers on separate Linux hosts.
-   Secure worker communication with TLS or a private network plus
    authenticated transport.
-   Document firewall requirements and service ports.
-   Add deployment automation and service supervision.
-   Run load and failure-injection tests.
-   Publish benchmark methodology and results.

**Experiments**

-   Increase concurrent sessions and measure throughput and latency.
-   Compare one worker with multiple workers.
-   Kill workers during active tasks and measure recovery time.
-   Introduce queue and database latency.
-   Exhaust worker capacity and observe backpressure.
-   Measure sandbox startup overhead and resource usage.

**Acceptance criteria**

-   A worker on a separate machine can securely execute assigned work.
-   The control plane reports unavailable workers and recovers eligible
    tasks.
-   Benchmarks are reproducible and include machine specifications and
    test conditions.
-   Documented limits and failure modes match observed behavior.

## 7. Data model

A practical initial schema:

### `sessions`

-   `id`
-   `owner_id`
-   `status`
-   `created_at`
-   `updated_at`
-   `version`
-   `config_json`

### `session_events`

-   `id`
-   `session_id`
-   `sequence_number`
-   `event_type`
-   `payload_json`
-   `created_at`

### `jobs`

-   `id`
-   `session_id`
-   `status`
-   `priority`
-   `attempt`
-   `lease_owner`
-   `lease_expires_at`
-   `available_at`
-   `created_at`
-   `updated_at`
-   `last_error`

### `workers`

-   `id`
-   `status`
-   `capabilities_json`
-   `capacity_json`
-   `last_heartbeat_at`
-   `registered_at`

### `tool_executions`

-   `id`
-   `session_id`
-   `job_id`
-   `tool_name`
-   `status`
-   `started_at`
-   `finished_at`
-   `exit_code`
-   `resource_usage_json`

Use database constraints and indexes for ownership, event ordering, job
claiming, and lease expiry. Keep large binary artifacts out of ordinary
event rows; use object storage or a controlled artifact directory if
needed.

## 8. API and execution flow

1.  Client sends a task to `POST /v1/sessions`.
2.  API authenticates the caller and validates the request.
3.  API creates the session and initial event in PostgreSQL.
4.  Scheduler enqueues a job.
5.  A worker claims the job and obtains a lease.
6.  Worker loads session state and runs the agent loop.
7.  Model responses that request tools are validated against the tool
    registry.
8.  Tool calls are sent to the execution backend.
9.  Tool results and agent events are persisted.
10. Worker marks the job complete or records a retryable/permanent
    failure.
11. Client polls session status or subscribes to event updates.

Persist enough state to resume safely. Define what happens if a worker
crashes between a tool side effect and the corresponding result being
committed.

## 9. Testing strategy

### Unit tests

-   Agent loop transitions.
-   Provider response parsing.
-   Tool schema validation.
-   Retry and backoff calculations.
-   Session state transitions.
-   Lease expiry logic.
-   Configuration validation.

### Integration tests

-   API with PostgreSQL.
-   Scheduler with Redis.
-   Worker consuming and completing jobs.
-   Session recovery after process restart.
-   Cancellation and timeout propagation.
-   Sandbox creation and cleanup.

### Failure-injection tests

-   Kill a worker during a task.
-   Restart Redis or PostgreSQL.
-   Delay or drop worker heartbeats.
-   Make the model provider return errors or time out.
-   Make a tool exceed its resource limits.
-   Submit duplicate requests.
-   Fill the queue faster than workers can consume it.

### Security tests

-   Attempt workspace path traversal.
-   Attempt access to another session's files.
-   Attempt unauthorized API access.
-   Attempt sandbox network access when disabled.
-   Attempt to exceed CPU, memory, and process limits.
-   Verify secrets are redacted from logs.

## 10. Deployment plan

### Local development

Use Docker Compose for:

-   Forge API
-   Forge worker
-   PostgreSQL
-   Redis
-   Prometheus
-   Grafana

The sandbox runtime should be configured explicitly and documented.
Avoid mounting privileged host interfaces into the application
containers.

### Linux host deployment

-   Run API and worker as separate non-root service users where
    possible.
-   Use systemd for service supervision.
-   Restrict inbound ports with UFW or equivalent.
-   Use TLS for externally reachable APIs.
-   Store secrets in environment files with restricted permissions or a
    secret manager.
-   Keep sandbox execution permissions separate from control-plane
    permissions.
-   Configure log rotation and database backups.

### Multi-host deployment

-   Place PostgreSQL and Redis on trusted infrastructure.
-   Expose only the API gateway publicly.
-   Keep worker communication on a private network or authenticated TLS
    connection.
-   Apply firewall rules between control plane, data services, and
    workers.
-   Document recovery and backup procedures.

## 11. Milestones and estimated schedule

A realistic part-time target is approximately 8--12 weeks. The schedule
depends on provider integration and the amount of time spent on sandbox
security.

  Week     Milestone
  -------- ----------------------------------------------------------------
  1        Architecture, repository, provider interface, basic agent loop
  2        Tool registry, workspace tools, CLI, unit tests
  3        PostgreSQL persistence and session API
  4--5     Redis queue, workers, leases, retries, recovery
  6--7     Container sandbox and resource controls
  8        Metrics, dashboards, logs, tracing
  9--10    Multi-host deployment, failure tests, benchmarks
  11--12   Documentation, security review, polish

## 12. Definition of done

Forge is ready to present as a substantial portfolio project when:

-   A user can submit and inspect an agent task through the API.
-   Agent sessions and events persist across restarts.
-   Multiple workers can execute tasks.
-   Worker crashes and expired leases are handled.
-   Tool execution occurs outside the control-plane process.
-   Sandbox resource and permission limits are enforced and tested.
-   Metrics, dashboards, logs, and traces explain system behavior.
-   A multi-host deployment is documented and demonstrated.
-   Load tests and failure tests have reproducible results.
-   The README includes architecture, setup, API examples, security
    assumptions, limitations, and benchmark results.

## 13. Portfolio and resume evidence

Do not describe the project only as an "AI agent." Present it as an
execution platform.

Capture evidence for:

-   Number of concurrent sessions tested.
-   Job throughput and queue latency.
-   Worker failure recovery time.
-   Sandbox startup and execution overhead.
-   CPU and memory limits under load.
-   Behavior during database, queue, and provider failures.
-   Deployment topology and operational dashboards.

Use measured results only. Do not invent performance claims.

A strong final demonstration should show a task being submitted,
assigned to a worker on another machine, executed inside a restricted
sandbox, observed through Grafana, and recovered correctly when a worker
is terminated.

## 14. Scope control

Build in this order:

1.  One agent, one process, a few tools.
2.  Durable sessions.
3.  Separate workers and queue.
4.  Sandboxed tool execution.
5.  Observability and failure recovery.
6.  Multi-machine deployment.

Do not start with multi-agent collaboration, browser automation, complex
long-term memory, Kubernetes deployment, or a large plugin marketplace.
Those are extensions after the core runtime is reliable.

### Possible future extensions

-   MCP server and client support.
-   Browser automation in a dedicated sandbox.
-   Scheduled and recurring agent tasks.
-   Multiple agent roles and handoffs.
-   Artifact storage.
-   Human approval gates for sensitive tools.
-   Per-user quotas and billing-style usage accounting.
-   Kubernetes worker deployment.
-   Pluggable sandbox backends.
-   Policy engine for tool permissions.

------------------------------------------------------------------------

**Project positioning:** Forge is a distributed, self-hostable AI agent
execution platform built in Go, with persistent sessions, isolated tool
execution, worker scheduling, and production-oriented observability.
