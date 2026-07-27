# Kessel

Kessel is a research-oriented transport runtime for deterministic, ultra-low-latency systems.

It is **not** a message broker and does not aim to replicate Kafka or RabbitMQ. Instead, Kessel explores how to minimize the distance between NIC packet arrival and application-level processing in tightly controlled systems.

## Project vision

Build an open systems runtime for studying and engineering predictable transport pipelines across Linux and HermitOS.

## Philosophy

- Determinism over convenience
- Mechanical sympathy over abstraction leakage
- Measurement before optimization
- Composable runtime building blocks

## Design goals

- Deterministic data-path behavior under load
- Ultra-low-latency processing with predictable tail behavior
- Clear separation of transport, scheduling, policy, and observability
- Architecture suitable for kernel and kernel-bypass networking research

## Planned features

- Runtime core abstractions for transport-oriented pipelines
- Networking interfaces for Linux and future HermitOS targets
- Lock-free-oriented research primitives and queueing experiments
- Latency-aware policy and scheduling components
- Fine-grained metrics and benchmarking support

## Roadmap

### Phase 0 — Measurement and benchmarking
- Baseline benchmark harnesses and tracing points

### Phase 1 — Core runtime
- Core traits, timing primitives, and lifecycle management

### Phase 2 — Networking
- Transport abstraction and Linux-backed networking integration

### Phase 3 — Scheduling
- Deterministic scheduling model and execution lanes

### Phase 4 — Latency-aware policies
- Policy surfaces for load-shedding, batching, and prioritization

### Phase 5 — Mechanical sympathy optimizations
- Cache locality, memory layout, and NUMA-aware tuning strategies

### Phase 6 — Kernel bypass
- Experimental integration paths for bypass-capable networking stacks

### Phase 7 — HermitOS support
- Runtime portability and capability mapping for HermitOS

### Phase 8 — Performance research and benchmarking
- Comparative analysis, reproducible experiments, and publishable results

## Contribution guidelines

See [CONTRIBUTING.md](/CONTRIBUTING.md) for setup and pull request expectations.
