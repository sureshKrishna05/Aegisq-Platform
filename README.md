# AegisQ Framework

## Post-Quantum Trust Preservation Framework for Digital Governance

> **Deterministic • Post-Quantum Secure • High Performance • Modular • Event-Driven**

![Go](https://img.shields.io/badge/Go-1.24-00ADD8?logo=go)
![Platform](https://img.shields.io/badge/Platform-Linux-blue)
![Database](https://img.shields.io/badge/Storage-PebbleDB-orange)
![Cryptography](https://img.shields.io/badge/Post--Quantum-ML--DSA44-purple)
![Architecture](https://img.shields.io/badge/Architecture-Modular-success)
![Status](https://img.shields.io/badge/Status-Active_Development-brightgreen)

---

# Overview

**AegisQ** is a next-generation **Trust Preservation Framework** designed to provide deterministic integrity, cryptographic authenticity, immutable persistence, and verifiable trust for digital governance systems.

Unlike conventional blockchain platforms that primarily focus on decentralized transactions, AegisQ focuses on preserving **Trust Artifacts** throughout their complete lifecycle while remaining resilient against future quantum computing threats.

The framework is engineered around deterministic execution, protocol-driven architecture, post-quantum cryptography, and high-performance storage engineering.

---

# Table of Contents

* Overview
* Core Philosophy
* High-Level Architecture
* Trust Preservation Layer
* Framework Components
* Cryptographic Foundation
* Storage Architecture
* Storage Optimizations
* Reliability
* Performance Engineering
* Benchmark Summary
* CPU Profiling
* Memory Profiling
* Repository Structure
* Roadmap
* Design Principles
* Vision
* License

---

# Core Philosophy

Every subsystem inside AegisQ follows one deterministic rule:

> **Field Order = Serialization Order = Hashing Order = Signing Order**

This guarantees every participating node computes identical binary representations, hashes, signatures and verification results independent of operating system or hardware architecture.

The framework intentionally separates:

* Trust Preservation
* Consensus
* Storage
* Serialization
* Event Processing

to maintain strict modularity, deterministic execution and long-term maintainability.

---

# High-Level Architecture

```text
                    AegisQ Framework
                           │
     ┌─────────────────────┼─────────────────────┐
     │                     │                     │
 Consensus             Storage Layer        Event System
   (QBFT)                 (ABS)               (AES)
     │                     │                     │
     └─────────────── AQX Serialization ───────────────┘
                           │
                     PebbleDB (LSM)
                           │
               ML-DSA-44 + BLAKE3 + SHA-3
```

---

# Trust Preservation Layer

The blockchain itself is only one component of AegisQ.

The primary research contribution is the protocol-driven trust lifecycle.

```text
Raw Digital Asset
        │
        ▼
 AEP ─ Encapsulation Protocol
        │
        ▼
 ASP ─ Storage Protocol
        │
        ▼
 Blockchain Trust Anchor
        │
        ▼
 ARP ─ Retrieval Protocol
        │
        ▼
 AATP ─ Adaptive Trust & Governance
        │
        ▼
 Verified Trust Artifact
```

These protocols preserve trust independently of the underlying blockchain implementation, storage engine or consensus algorithm.

---

# Framework Components

## AQX — AegisQ Exchange Format

AQX is AegisQ's deterministic binary serialization protocol.

### Features

* Canonical binary encoding
* Deterministic hashing
* Zero-copy friendly design
* Optimized for blockchain objects
* Lower allocation overhead than JSON serialization
* Storage and network compatible

---

## ABS — AegisQ Blockchain Storage Specification

ABS defines the blockchain storage architecture.

### Current Features

* PebbleDB (LSM Tree)
* Prefix-based keyspace
* Atomic batch commits
* Snapshot support
* State pruning
* Validator registry
* Finality store
* Crash recovery
* Storage abstraction layer

---

## AES — AegisQ Event Specification

AES provides deterministic internal communication.

### Properties

* Synchronous
* In-memory
* Thread-safe
* Deterministic ordering
* Domain Event Model
* Zero external dependencies

### Event Flow

```text
Consensus
      │
Publish(BlockCommitted)
      │
      ▼
 Internal Event Bus
      │
      ├── Storage
      ├── Explorer
      ├── Metrics
      ├── Audit
      └── Snapshot Manager
```

---

# Cryptographic Foundation

AegisQ is designed for post-quantum security.

| Component          | Implementation        |
| ------------------ | --------------------- |
| Digital Signatures | ML-DSA-44 (Dilithium) |
| Hash Functions     | SHA-3, BLAKE3         |
| Serialization      | AQX                   |
| Consensus          | QBFT                  |
| Native Library     | liboqs                |

The framework integrates the **liboqs** implementation of ML-DSA using optimized CGO bindings while minimizing allocation overhead through memory pooling.

---

# Storage Architecture

AegisQ migrated from **BoltDB (B+ Tree)** to **PebbleDB (LSM Tree)** to improve scalability under sustained write workloads.

### Database Layout

```text
Metadata
│
├── m_      Metadata
├── b_      Blocks
├── txd_    Transactions
├── tx_     Transaction Index
├── h_      Block Hash Index
├── v_      Validators
├── vote_   Consensus Votes
├── f_      Finality Certificates
└── state_  Runtime State
```

---

# Storage Optimizations

## Transaction Decoupling

Blocks only store transaction hashes.

Actual transaction payloads are maintained independently.

### Benefits

* Faster synchronization
* Reduced block size
* Efficient indexing
* Lower storage duplication

---

## LRU Cache

Frequently accessed blocks remain entirely in memory.

### Performance

* ~27–37 ns lookup latency
* 0 B/op
* 0 allocs/op

---

# Reliability

AegisQ provides built-in lifecycle management.

### Features

* Integrity verification
* Crash recovery
* Atomic batch commits
* Hard-linked snapshots
* State pruning
* Database compaction
* Archive node support

---

# Performance Engineering

AegisQ underwent several optimization phases driven by continuous benchmarking and Go's **pprof** profiler.

Major optimizations include:

* AQX Encoder Pool
* Memory Buffer Reuse
* PebbleDB Batch Tuning
* Transaction Separation
* Parallel Signature Verification
* Execution Telemetry
* Storage Engine Optimization

---

# Benchmark Summary

Benchmarks were executed on:

| Property         | Value                          |
| ---------------- | ------------------------------ |
| Operating System | Fedora Linux                   |
| CPU              | Intel Core i5-11260H @ 2.60GHz |
| Architecture     | amd64                          |
| Language         | Go                             |

### Performance Results

| Benchmark                        | Result                         |
| -------------------------------- | ------------------------------ |
| Storage Throughput               | ~11.9 ms / benchmark iteration |
| Storage Memory                   | ~8.7 MB/op                     |
| Storage Allocations              | ~6,100 allocs/op               |
| Cache Hit                        | ~27–37 ns/op                   |
| End-to-End Transaction Lifecycle | ~67 μs/op                      |
| Parallel Verification            | ~20 ms / 5,000 signatures      |

> These benchmarks characterize framework performance under synthetic workloads designed to stress the storage engine, cryptographic layer and cache subsystem.

<p align="center">
<img src="Images/benchmarks.png" alt="Benchmark Results" width="900">
</p>

---

# CPU Profiling

CPU profiling was performed using Go's built-in **pprof** profiler.

Profiling indicates that the majority of execution time occurs inside the native **liboqs** implementation of ML-DSA rather than the framework orchestration itself.

This demonstrates that the remaining computational cost is primarily attributable to post-quantum cryptographic operations.

### Key Observations

* Native ML-DSA (Dilithium) dominates execution time.
* SHA hardware instructions (SHANI) are utilized during hashing on supported Intel processors.
* Framework overhead is comparatively small relative to cryptographic execution.
* Storage orchestration is no longer the dominant bottleneck.

<p align="center">
<img src="Images/CPU.png" alt="CPU Profile" width="900">
</p>

---

# Memory Profiling

Memory profiling was conducted using Go's **pprof** allocation profiler.

The largest allocation source originates from PebbleDB's internal batch growth, which is expected behavior for an LSM-tree storage engine performing large atomic writes.

Following AQX encoder pooling and storage tuning, serialization allocations were significantly reduced.

### Key Observations

* PebbleDB batch growth dominates allocation space.
* AQX serialization is no longer a primary allocation hotspot.
* Encoder pooling significantly reduced temporary allocations.
* Garbage collection pressure remains very low under sustained workloads.

<p align="center">
<img src="Images/MEM.png" alt="Memory Profile" width="900">
</p>

---

# Repository Structure

```text
core/
├── aqx/
├── block/
├── blockchain/
├── consensus/
├── crypto/
├── event/
├── identity/
├── ledger/
├── simulation/
├── storage/
└── transaction/
```

---

# Roadmap

## Completed Infrastructure

* ✅ AQX — AegisQ Exchange Format
* ✅ ABS — Blockchain Storage Specification
* ✅ AES — Internal Event Specification
* ✅ PebbleDB Storage Engine
* ✅ QBFT Consensus
* ✅ ML-DSA Integration
* ✅ Performance Engineering
* ✅ Benchmarking & Profiling

## Research Protocols (In Progress)

* 🚧 AEP — AegisQ Encapsulation Protocol
* 🚧 ASP — AegisQ Storage Protocol
* 🚧 ARP — AegisQ Retrieval Protocol
* 🚧 AATP — Adaptive Trust & Governance Protocol

These four protocols represent the primary research contribution of the AegisQ framework and define the complete lifecycle of trusted digital artifacts.

---

# Design Principles

* Deterministic execution
* Canonical serialization
* Modular architecture
* Event-driven communication
* Storage abstraction
* Post-quantum readiness
* Performance-first engineering
* Minimal runtime allocations
* Extensible protocol design

---

# Vision

AegisQ aims to provide a deterministic, post-quantum trust preservation framework for future digital governance systems by combining modular protocol design, immutable storage and verifiable cryptographic integrity.

The current repository represents the infrastructure layer of the framework, while the upcoming AEP, ASP, ARP and AATP protocols will complete the end-to-end trust preservation lifecycle.

---

# License

This repository is released for research and educational purposes.

**© AegisQ Framework Project — Powered by **[**QRYPTEX**](https://qryptex.in)