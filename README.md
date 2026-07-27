# Kessel

> **A deterministic transport runtime for latency-critical systems.**
>
> *Learn first. Optimize second. Compare last.*

---

Kessel is an experimental transport runtime written in Rust that explores deterministic, ultra low latency communication.

Unlike traditional messaging systems that optimise primarily for reliability or throughput, Kessel investigates a different question:

> **What if deterministic latency became the primary design objective?**

The project is inspired by systems such as:

- Aeron
- LMAX Disruptor
- Seastar
- DPDK
- AF_XDP
- io_uring
- High-frequency trading infrastructure

Kessel is **not** intended to replace Kafka, RabbitMQ, or NATS.

It is a research platform for learning, experimentation, and exploring new ideas in systems programming.

---

The project exists to deepen understanding of:

- Operating Systems
- Computer Architecture
- Networking
- Concurrent Programming
- Lock-Free Data Structures
- Performance Engineering
- Mechanical Sympathy
- Benchmarking
- Rust

---

# Philosophy

Traditional systems often optimise for:

- Throughput
- Reliability
- Feature completeness

Kessel explores a different philosophy:

- Deterministic latency
- Predictable behaviour
- Minimal jitter
- Mechanical sympathy
- Simplicity of hot paths

In some domains, a message arriving milliseconds late is already worthless.

Rather than asking:

> "Did the message arrive?"

Kessel asks:

> "Did the message arrive in time?"

---

# Design Principles

- Measure before optimising
- Simplicity over cleverness
- Zero-cost abstractions where possible
- Lock-free over lock-based
- Cache-friendly layouts
- Data-oriented design
- Benchmark every optimisation
- Every design decision should have a measurable reason

---

# Planned Features

## Lock-Free Queues

- SPSC
- MPSC
- Disruptor-style pipelines

---

## Zero-Copy Transport

Avoid unnecessary copies between:

NIC

↓

Kernel

↓

Application

where possible.

---

## Latency-Aware Scheduling

Scheduling decisions based on latency budgets rather than simple FIFO semantics.

---

## Deadline-Aware Messaging

Messages may optionally carry metadata such as:

- Timestamp
- Deadline
- Priority

If processing a message no longer has value, the runtime may choose to discard it.

---

## Congestion Policies

Rather than blindly buffering indefinitely, Kessel will explore policies such as:

- Reliable
- Drop Expired
- Keep Latest
- Priority First
- Adaptive Congestion
- Deadline First

Different applications require different trade-offs.

---

## Mechanical Sympathy

- CPU affinity
- NUMA awareness
- Cache alignment
- False sharing avoidance
- Huge pages
- Branch prediction
- Memory ordering
- SIMD opportunities
- Prefetching

---

## Transport Backends

Initially

- UDP

Future exploration

- io_uring
- AF_XDP
- DPDK
- Shared Memory
- HermitOS
- Additional experimental transports

---

# Research Questions

Kessel exists to explore questions such as:

- Can deterministic latency be prioritised over reliability?
- What queue policies minimise tail latency?
- When is dropping a stale message better than processing it?
- How much latency is introduced by the operating system?
- How much can kernel bypass reduce latency?
- How much does NUMA placement matter?
- What impact do different atomic memory orderings have?
- Can deadline-aware scheduling outperform FIFO under overload?

---

# Roadmap

## Phase 0 — Measurement

Build the benchmark infrastructure first.

Measure:

- Average latency
- p99 latency
- p999 latency
- Maximum latency
- Jitter
- Throughput
- CPU utilisation

Nothing is optimised without measurement.

---

## Phase 1 — Core Runtime

- Runtime
- Scheduler
- Metrics
- Benchmark harness
- Core abstractions

---

## Phase 2 — Lock-Free Foundations

- Ring buffers
- Queue abstractions
- Atomic primitives
- Cache-aware structures

---

## Phase 3 — Networking

- UDP transport
- Packet parsing
- Zero-copy buffers
- Batching

---

## Phase 4 — Latency Policies

Implement configurable runtime policies:

- Reliable
- Drop Expired
- Keep Latest
- Deadline Aware
- Priority First
- Adaptive Congestion

---

## Phase 5 — Mechanical Sympathy

Investigate:

- Cache locality
- NUMA
- Huge pages
- Memory ordering
- False sharing
- CPU affinity
- SIMD
- Prefetching

---

## Phase 6 — Kernel Bypass

Evaluate:

- io_uring
- AF_XDP
- DPDK

Measure the trade-offs.

---

## Phase 7 — HermitOS

Run Kessel on HermitOS.

Measure the impact of removing traditional Linux overhead.

---

## Phase 8 — Research & Benchmarking

Benchmark Kessel against representative systems where appropriate.

Focus on understanding **why** performance differs rather than simply chasing higher benchmark numbers.

Publish findings and lessons learned.

---

# Engineering Principles

This project values understanding over implementation speed.

Design decisions should be driven by:

- reasoning
- measurement
- benchmarking
- correctness

Every optimisation should answer:

- Why does this help?
- What trade-off does it introduce?
- Is the improvement measurable?
- Is the additional complexity justified?

---

# Current Status

🚧 Early development.

The architecture is intentionally expected to evolve as new ideas are explored and benchmarked.

---

# Contributing

Contributions, ideas, benchmarks, experiments, and constructive discussions are welcome.

Performance claims should be accompanied by reproducible benchmarks whenever possible.

---

# Disclaimer

Kessel is currently a learning and research project.

The intent is to explore systems programming, low-latency networking, and deterministic runtime design.

---

# License

Apache License 2.0
