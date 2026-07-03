# OpenTelemetry (OTel) Overview

## What It Is

OpenTelemetry is an open-source observability framework that provides a vendor-neutral standard for collecting and exporting telemetry data (traces, metrics, logs) from distributed applications.

It is the **instrumentation layer** — it collects and exports data. You still need a backend (Jaeger, Grafana Tempo, Azure Application Insights, Datadog) to store and query it.

## Three Signals

| Signal | What It Captures | Example |
|--------|-----------------|---------|
| **Traces** | Request flow across services | "Request hit API → Auth → DB → Cache, 450ms total, DB was 380ms" |
| **Metrics** | Numeric measurements over time | Request count, error rate, latency p99 |
| **Logs** | Event records with context | "Error at 14:03, trace_id=abc123, user=foo" |

---

## Distributed Tracing

### Core Concepts

- **Trace** — Represents the entire journey of a request through a distributed system. All spans within a trace share the same `trace_id`.
- **Span** — One unit of work within a trace. Has: start time, end time, name, attributes, status, parent span ID.
- **Tracer** — The object that creates spans.
- **Exporter** — Sends collected telemetry to a backend (Jaeger, OTLP collector, etc.).

### How a Trace Flows

```
User Request
  → Service A (creates Span A, trace_id=xyz)
    → Service B (creates Span B, same trace_id=xyz, parent=A)
      → Service C (creates Span C, same trace_id=xyz, parent=B)
```

All spans link together via `trace_id` + `parent_span_id`, forming a tree you can visualize in tracing tools.

---

## Context Propagation

### The Problem

Each service is a separate process. How does Service B know it's part of the same trace as Service A?

### The Solution: W3C Trace Context Headers

When Service A calls Service B, it includes headers:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
tracestate: congo=t61rcWkgMzE
```

**`traceparent` format:** `{version}-{trace_id}-{span_id}-{trace_flags}`

| Field | Meaning |
|-------|---------|
| `version` | Always `00` |
| `trace_id` | 32-hex-char identifier for the entire trace |
| `span_id` | 16-hex-char identifier for the calling span |
| `trace_flags` | `01` = sampled, `00` = not sampled |

**`tracestate`** carries vendor-specific context (optional).

### inject() and extract()

```python
from opentelemetry.propagate import inject, extract

# Sender: write active span's context into outbound headers
headers = {}
inject(headers)
requests.post(url, headers=headers)

# Receiver: read incoming headers and restore the context
ctx = extract(request.headers)
with tracer.start_span("handle", context=ctx):
    ...
```

---

## Active Span and Context

### What's the Active Span?

At any point during execution, one span is the **current (active) span** — it represents "the work happening right now."

```python
with tracer.start_as_current_span("process_order") as span:
    # "process_order" is the active span inside this block
    do_work()
```

### Where Is It Stored?

OpenTelemetry uses **implicit context storage** so you don't have to pass the span through every function:

| Runtime | Storage Mechanism |
|---------|------------------|
| Sync Python | `contextvars.ContextVar` (thread-safe) |
| Async Python | `contextvars.ContextVar` (task-local) |
| Go | Explicit `context.Context` parameter |
| Java | `ThreadLocal` or `ContextStorage` |

Any code in the call stack can access the active span without it being a parameter. `inject()` relies on this — it looks up "whatever span is active right now" and serializes its trace context.

---

## Span Lifecycle

```python
from opentelemetry import trace

tracer = trace.get_tracer("my-service")

with tracer.start_as_current_span("operation_name") as span:
    span.set_attribute("user.id", "12345")
    span.set_attribute("http.method", "POST")

    try:
        result = do_work()
        span.set_status(trace.StatusCode.OK)
    except Exception as e:
        span.set_status(trace.StatusCode.ERROR, str(e))
        span.record_exception(e)
        raise
# span ends automatically when the `with` block exits
```

### Span Attributes

Key-value metadata attached to a span:

```python
span.set_attribute("http.status_code", 200)
span.set_attribute("db.system", "postgresql")
span.set_attribute("db.statement", "SELECT * FROM users")
```

### Span Events

Timestamped annotations within a span:

```python
span.add_event("cache_miss", {"key": "user:123"})
```

---

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│ Application │────▶│ OTel SDK     │────▶│ Exporter        │
│ (your code) │     │ (tracer,     │     │ (OTLP, Jaeger,  │
│             │     │  meter, etc) │     │  Zipkin, etc)   │
└─────────────┘     └──────────────┘     └────────┬────────┘
                                                   │
                                                   ▼
                                          ┌─────────────────┐
                                          │ Backend         │
                                          │ (Jaeger, Tempo, │
                                          │  Azure Monitor) │
                                          └─────────────────┘
```

### Optional: OTel Collector

A standalone proxy that receives, processes, and re-exports telemetry:

```
App → OTel SDK → Collector → Backend(s)
```

Benefits: batching, retry, multi-backend fan-out, data transformation.

---

## Metrics

```python
from opentelemetry import metrics

meter = metrics.get_meter("my-service")

# Counter — monotonically increasing
request_counter = meter.create_counter("http.requests")
request_counter.add(1, {"method": "GET", "path": "/api/users"})

# Histogram — distribution of values
latency = meter.create_histogram("http.latency", unit="ms")
latency.record(42.5, {"method": "POST"})

# Gauge — point-in-time value
queue_size = meter.create_up_down_counter("queue.size")
queue_size.add(1)   # item added
queue_size.add(-1)  # item removed
```

---

## Auto-Instrumentation

OTel provides libraries that automatically instrument common frameworks:

| Language | Example Libraries |
|----------|------------------|
| Python | `opentelemetry-instrumentation-flask`, `-django`, `-requests`, `-sqlalchemy` |
| Java | `opentelemetry-javaagent` (zero-code agent) |
| Node.js | `@opentelemetry/instrumentation-http`, `-express` |

These wrap framework internals to create spans automatically — no manual `start_span` calls needed for standard HTTP/DB operations.

---

## Key Design Principles

1. **Vendor-neutral** — Works with any backend; swap exporters without changing instrumentation
2. **Low overhead** — Sampling controls how much data is collected in production
3. **Separation of concerns** — Instrumentation (SDK) is decoupled from export (backends)
4. **W3C standards** — Uses `traceparent`/`tracestate` for cross-service propagation
5. **Backward compatible** — Bridges exist for legacy systems (OpenTracing, OpenCensus)
