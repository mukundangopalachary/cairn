# Cairn - Skeleton



## Goal

A single-node KV store with a clean architecture that Raft (Phase 2) and the LSM engine (Phase 1) can slot into **without rewriting the core**.

![phase_0_architecture_diagram](./phase_0.excalidraw)

**Put path**

1. Client sends `Put(key, value)` over RPC
2. RPC server decodes → calls `node.Put(key, value)`
3. Node calls `storage.Put(key, value)`
4. Storage writes to the map, returns
5. Response flows back → client gets `OK`

`Get` and `Delete` follow the same path.

**Rule:** `OK` is a promise. Only acknowledge after the write has happened. (Later: `OK` = durable + replicated to a majority.)

---

## Components

### Client

- CLI that sends `Get` / `Put` / `Delete` over RPC.

### RPC Server

- Network plumbing only: decode request → call Node → encode response.
- **Zero business logic.** If logic leaks here, the simulator can't test it.

### Node

- **Deployment meaning:** one running Cairn process. A 3-node cluster = 3 processes.
- **Code meaning:** the core struct — owns state and logic, coordinates components.
- Knows nothing about sockets or gRPC.
- Phase 0: thin pass-through to Storage.

### Storage (interface)

- Phase 0: in-memory hash map (`map[string][]byte` + mutex if needed).
- Phase 1: swapped for the LSM engine — Node must not change.

### Transport (interface)

- Carries **node-to-node Raft messages** (`RequestVote`, `AppendEntries`, `InstallSnapshot`).
- **Not** the client API — clients never touch Transport.
- No callers in Phase 0 (only one node).
- Message envelope (later): `from`, `to`, `type`, `term`, `payload`.

### Clock (interface)

- Timers and timeouts. Unused until Phase 2.

### Rand (interface)

- Randomness (election jitter). Unused until Phase 2.

---

## Why interfaces? (Dependency injection for deterministic simulation)

These are **in-process Go interfaces**, not RPC. Node calls them directly. They exist so tests can swap implementations.


| Interface | Real impl               | Simulated impl                                                              |
| --------- | ----------------------- | --------------------------------------------------------------------------- |
| Transport | gRPC/TCP to other nodes | In-memory message **queue** — test controls drop, delay, reorder, partition |
| Storage   | Files + `fsync`         | In-memory "disk" that can lose un-synced writes on simulated crash          |
| Clock     | Wall-clock time         | Virtual time — advances only when the simulator says so                     |
| Rand      | Time-seeded             | Fixed seed → exactly reproducible runs                                      |


In simulation, the **whole cluster runs in one process, no sockets**. Same seed = same bug, every time.

---

## Terminology (don't confuse these)

- **In-memory map** — a hash map data structure in RAM. This is what Phase 0 Storage is.
- **mmap** — OS feature to map a file into memory. Not needed. (Maybe an optional SSTable optimization in Phase 1.)
- **Virtual memory** — OS address mapping. Never touched directly in this project.
- **Client ID + sequence number** — request dedup for retries. Belongs to client requests in **Phase 3**, not Transport.

---

## Rules to enforce from day one

- \[ \] Node can be constructed **without opening a socket or a file**.
- \[ \] No direct [`time.Now`](http://time.Now)`()`, `time.Sleep`, `time.After`, or `math/rand` anywhere — always go through `Clock` / `Rand`.
- \[ \] RPC handlers contain no business logic.
- \[ \] Storage sits behind an interface even though it's just a map.

---

## Phase 0 checklist

- \[ \] Define the four interfaces (signatures only)
- \[ \] In-memory `Storage` implementation
- \[ \] `Node` struct + constructor taking the interfaces
- \[ \] RPC server exposing `Get` / `Put` / `Delete`
- \[ \] Client CLI
- \[ \] Stub simulated `Transport`
- \[ \] Unit tests calling `Node` directly (no network)

**Exit test:** client CLI works end-to-end; Node is fully testable without the network.

---

## Open questions (answer before Phase 2)

1. Node concurrency model: **single event loop** (one event at a time: client requests, messages, ticks) vs **multiple goroutines + locks**? Which and why — consider determinism.
2. Consistency guarantee clients get; what does a client see if the leader dies mid-`Put`?
3. How does a client find the leader? Behaviour when it hits a follower or stale leader?
4. Durability: `fsync` per write or group commit? Latency cost?
5. Key/value limits and types; what does the API return on timeout — success, failure, or unknown?
6. Failure model: what's tolerated (crash-stop, partitions, disk corruption) and what's explicitly out of scope?

---

## Next: Phase 1 — LSM storage engine

WAL → memtable → SSTable flush → read path → bloom filters → compaction. Exit: `kill -9` mid-workload loop never loses an acknowledged write.