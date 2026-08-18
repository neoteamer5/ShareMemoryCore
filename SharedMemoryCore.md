# shared-memory-core

## Overview

**shared-memory-core** is a lightweight, portable, zero-copy shared memory framework designed for high-performance IPC in:

- Financial trading systems
- Embedded Linux applications
- QNX systems
- VxWorks systems
- Hypervisor guest environments
- Industrial control and telemetry systems
- Future bare-metal ARM deployments

Unlike traditional shared memory libraries that focus primarily on memory mapping and synchronization primitives, **shared-memory-core** provides a complete data-plane architecture based on:

- Fixed shared memory regions
- Preallocated object pools
- Handle-based object access
- Zero-copy message passing
- Deterministic memory usage
- Reusable free lists
- Pluggable notification backends

The framework is designed to eliminate runtime heap allocation after initialization while providing predictable latency and memory usage.

---

# Design Goals

## Deterministic Memory Usage

All memory is allocated during initialization.

```text
Startup
   │
   ├── Shared memory creation
   ├── Object pool creation
   ├── Queue creation
   └── Notification backend initialization

Runtime
   │
   └── No malloc/new required
```

---

## Zero-Copy Communication

Objects remain inside the shared memory region.

```text
Producer
    │
    ▼
Order Pool
    │
Handle
    ▼
Queue
    │
Handle
    ▼
Consumer
```

Only handles are exchanged.

No serialization.

No object copying.

---

## Fixed Object Locations

Objects never move after creation.

```cpp
OrderHandle handle = orderPool.allocate();

Order& order = orderPool.get(handle);

queue.push(handle);
```

This provides stable references and predictable cache behavior.

---

## Object Reuse

Objects are recycled through free lists.

```text
Allocate
    │
    ▼
   Use
    │
    ▼
Consume
    │
    ▼
Release
    │
    ▼
Free List
```

---

## Portable Notification Layer

The data plane is independent of the notification mechanism.

```text
                 Shared Memory Core
                         │
         ┌───────────────┴───────────────┐
         │                               │
      Data Plane                  Notification
         │                               │
         ▼                               ▼
  Pools / Queues                   IEvent API
```

Possible implementations:

```text
LinuxEventFd
WindowsEvent
QnxPulseEvent
VxWorksEvent
MailboxEvent
SgiEvent
HardwareInterruptEvent
```

---

# Architecture

```text
+--------------------------------------------------+
|               Shared Memory Region               |
+--------------------------------------------------+
|                                                  |
|   Order Pool                                     |
|   Quote Pool                                     |
|                                                  |
|   Free Lists                                     |
|                                                  |
|   Lock-Free Queue                                |
|                                                  |
+--------------------------------------------------+

             Producer                Consumer
                 │                       ▲
                 ▼                       │
            Queue Push              Queue Pop
                 │                       │
                 └──── Notification ─────┘
```

---

# Core Components

## Shared Memory Region

A single fixed-size memory region contains all framework-managed resources.

```cpp
SharedMemoryRegion region;
```

---

## Object Pools

Example pools:

```cpp
OrderPool
QuotePool
```

Objects are allocated from pre-created storage.

```cpp
auto handle = orderPool.allocate();
```

---

## Handles

Handles are exchanged instead of pointers.

```cpp
OrderHandle
QuoteHandle
```

Benefits:

- Process-safe
- Shared-memory-safe
- Portable across address spaces
- Supports generation counters

---

## Pool / Type Validation

Handles must be validated before they are resolved to objects in shared memory. This prevents a handle created for one pool from being accidentally used with another pool and protects against stale, corrupted, or otherwise invalid handles.

For example:

```cpp
OrderPool
QuotePool
```

If a handle contains only an index and generation, both pools may legitimately contain the same slot index. Accidentally passing an order handle to the quote pool could therefore resolve to an unrelated object.

A safer runtime handle includes pool/type identity:

```cpp
enum class PoolId : uint16_t
{
    Order = 1,
    Quote = 2
};

struct Handle
{
    uint32_t index;
    uint16_t generation;
    PoolId   pool;
};
```

A pool validates the handle before returning the object:

```cpp
Order* OrderPool::get(const Handle& h)
{
    if (h.pool != PoolId::Order)
        return nullptr;

    if (h.index >= Capacity)
        return nullptr;

    Slot& slot = slots_[h.index];

    if (slot.generation != h.generation)
        return nullptr;

    if (slot.state == SlotState::Free)
        return nullptr;

    return &slot.object;
}
```

The validation path is:

```text
Handle
  |
  +-- pool/type correct?
  +-- index in range?
  +-- generation matches?
  +-- slot currently valid/allocated?
  |
  v
Object
```

At minimum:

| Validation | Protects against |
| --- | --- |
| Pool/type ID | Using an Order handle with `QuotePool`, or vice versa |
| Index range | Corrupted or invalid handles |
| Generation | Stale handles after a slot has been released and reused |
| Slot state | Accessing a free or otherwise invalid object |

A slot may maintain explicit lifecycle state:

```cpp
enum class SlotState : uint8_t
{
    Free,
    Allocated,
    Published,
    Consuming
};
```

### Typed Handles

The C++ API should also prevent cross-type mistakes at compile time where possible:

```cpp
template<typename T>
struct Handle
{
    uint32_t index;
    uint16_t generation;
    uint16_t poolId;
};

using OrderHandle = Handle<Order>;
using QuoteHandle = Handle<Quote>;
```

This allows:

```cpp
orderPool.get(orderHandle);
quotePool.get(quoteHandle);
```

while:

```cpp
quotePool.get(orderHandle);
```

can be rejected at compile time.

The preferred design therefore provides two layers of protection:

```text
Compile time
    +-- Handle<Order> vs Handle<Quote>

Runtime
    +-- pool/type ID
    +-- index range
    +-- generation
    +-- slot state
```

Typed handles keep the public API safe and convenient, while runtime validation remains necessary because handles are stored in shared memory and may pass through generic queues or be affected by stale/corrupted shared-memory state.

---

## Free Lists

Released objects are immediately reusable.

```cpp
orderPool.release(handle);
```

No heap allocation required.

---

## Lock-Free Queues

Planned queue types:

```text
SPSC
MPSC
MPMC
```

Handles flow through queues while objects remain stationary.

### Queue Concurrency Models

The queue implementation should use the minimum synchronization required by its concurrency model.

| Queue | Producers | Consumers | Initial implementation |
| --- | ---: | ---: | --- |
| SPSC | 1 | 1 | Separate producer `tail` and consumer `head` |
| MPSC | Many | 1 | Atomic producer reservation; separate consumer position |
| MPMC | Many | Many | Separate enqueue/dequeue positions with per-slot sequence/state |

SPSC should remain intentionally simple: the producer owns `tail` and the consumer owns `head`. MPSC adds producer-side contention and therefore requires atomic reservation. MPMC adds contention on both sides and requires careful slot publication and reuse tracking.

### Experimental Packed Head/Tail Design

A possible alternative for MPMC is to pack `head` and `tail` into a single 64-bit atomic state:

```text
63                    32 31                     0
+-----------------------+------------------------+
|        head           |         tail           |
+-----------------------+------------------------+
             std::atomic<uint64_t>
```

This allows one CAS to validate and transition a complete queue-position snapshot:

```text
old: { head = 100, tail = 200 }
                 |
                 | CAS
                 v
new: { head = 100, tail = 201 }
```

#### Potential advantages

- One authoritative atomic queue-position state.
- Consistent atomic snapshots of `head` and `tail`.
- Ability to atomically change both positions when an algorithm requires it.
- Simpler state-transition reasoning for some queue algorithms.
- Compact metadata representation.

#### Performance trade-off

Packing does **not** inherently make CAS faster and does **not** inherently double the CAS contention window.

With separate positions, producer and consumer state is **not independent**. A bounded producer normally reads both positions to determine whether space is available:

```cpp
auto h = head.load();
auto t = tail.load();

if (t - h >= Capacity)
    return false;

// Reserve a producer position.
CAS(tail, t, t + 1);
```

Likewise, a consumer normally reads both positions to determine whether data is available:

```cpp
auto h = head.load();
auto t = tail.load();

if (h == t)
    return false;

// Reserve a consumer position.
CAS(head, h, h + 1);
```

The access pattern is therefore more accurately described as:

```text
Producer:
    reads head  <----- written by consumers
    reads tail
    CAS/writes tail

Consumer:
    reads tail  <----- written by producers
    reads head
    CAS/writes head
```

Consumer updates to `head` directly affect the producer's `(tail - head)` occupancy/full check, and producer updates to `tail` directly affect the consumer's empty/data-available check. There is therefore always **logical cross-side dependency**.

However, with separate atomic positions, the producer's reservation CAS modifies only `tail`, while the consumer's reservation CAS modifies only `head`. A consumer changing `head` does not directly invalidate a producer CAS on `tail`, and a producer changing `tail` does not directly invalidate a consumer CAS on `head`.

Conceptually:

```text
             logical dependency
        +---------------------------+
        |                           |
Producer                           Consumer
 reads head <------------------- writes head
 writes/CAS tail ---------------> reads tail

CAS contention domains:
    producers  ---> tail atomic
    consumers  ---> head atomic
```

This distinction is important:

```text
Logical occupancy dependency:
    YES

Cross-side reads:
    YES

Producer/consumer CAS invalidation:
    NO, when head and tail are separate atomics
```

With packed state:

```text
Producer ----\
Producer -----\
Consumer ------> { head, tail } atomic
Consumer -----/
```

Both producers and consumers modify the same atomic word. A producer changing only `tail` can therefore invalidate a consumer CAS that intended to change only `head`, and vice versa.

This can increase:

- CAS retries
- cache-line bouncing
- inter-core coherence traffic
- contention as producer/consumer counts increase

The primary change is the **number of operations competing for the same atomic**, not necessarily the duration of the CAS contention window.

Even with separate atomics, physical layout matters. If `head` and `tail` share the same CPU cache line, consumer writes to `head` can still interfere with producer accesses to `tail` through cache-coherence traffic (false sharing). The queue should therefore place independently written positions on separate cache lines where appropriate:

```text
Cache line A:
    tail

Cache line B:
    head
```

This reduces cache-line interference, but it does not remove the logical dependency: producers still read `head`, and consumers still read `tail`.

| Property | Separate head/tail | Packed head/tail |
| --- | --- | --- |
| Atomic state variables | 2 | 1 |
| Logical occupancy dependency | Yes | Yes |
| Cross-side position reads | Yes | Yes |
| Consistent head/tail snapshot | Not inherently | Yes |
| Atomic update of both positions | No | Yes |
| Producer/producer CAS contention | Yes | Yes |
| Consumer/consumer CAS contention | Yes | Yes |
| Producer/consumer CAS invalidation | No | Yes |
| Cache-line interference | Avoidable by separating head/tail cache lines | Inherent for the packed state |
| High-contention scalability | Generally better | Potentially worse |
| State-transition model | More distributed | Simpler |
| Per-slot publication/state still required | Yes | Yes |

#### Packing does not solve slot publication

Queue-position reservation and slot publication are separate problems.

For example:

```text
Producer A:
    reserves slot 100
    gets descheduled

Producer B:
    reserves slot 101
    writes and publishes slot 101
```

The queue can temporarily contain:

```text
slot 100 = reserved, not ready
slot 101 = ready
```

A packed `head/tail` value cannot by itself tell the consumer whether slot 100 has been fully published. MPSC/MPMC implementations may therefore still require per-slot sequence/state information.

Conceptually:

```text
                 Queue
                   |
          +--------+--------+
          |                 |
      Reservation       Publication/reuse
          |                 |
     head / tail        slot sequence/state
```

#### Project decision

The packed head/tail approach will **not be implemented in the early phases** of `shared-memory-core`.

The first implementations will favor conventional, independently owned queue positions:

- SPSC: separate producer `tail` and consumer `head`.
- MPSC: atomic producer reservation with a separately managed consumer position.
- MPMC: separate enqueue/dequeue positions plus per-slot sequence/state.

This gives the project a simpler correctness baseline, lower producer/consumer CAS interference, and a meaningful reference implementation for later benchmarking.

The packed 64-bit design remains an **experimental future alternative**, especially for MPMC. It should only be adopted after measurement demonstrates an advantage for a target workload.

A future benchmark should compare separate and packed implementations across workloads such as:

```text
1 producer / 1 consumer
2 producers / 1 consumer
4 producers / 2 consumers
8 producers / 4 consumers
8 producers / 8 consumers
```

Measurements should include:

- throughput
- enqueue/dequeue latency
- CAS retries per successful operation
- CPU utilization
- cache misses
- cache-line/coherence traffic
- full/empty behavior under contention

---

# Notification Architecture

## Interface

```cpp
class IEvent
{
public:
    virtual ~IEvent() = default;

    virtual void signal() = 0;
    virtual void wait() = 0;
};
```

---

## Linux

```text
eventfd
epoll
futex
```

---

## Windows

```text
CreateEvent
SetEvent
WaitForSingleObject
```

---

## QNX

```text
Pulse
InterruptAttachEvent
Channel/Connection
```

---

## VxWorks

```text
Semaphore
Event
Message Queue
```

---

## Future Hardware Backends

```text
Mailbox IRQ
ARM SGI/IPI
Differential Timer
Custom FPGA Comparator
```

---

# Example Workflow

```cpp
auto handle = orderPool.allocate();

auto& order = orderPool.get(handle);

order.price = 100;
order.quantity = 10;

queue.push(handle);

event.signal();
```

Consumer:

```cpp
event.wait();

auto handle = queue.pop();

auto& order = orderPool.get(handle);

process(order);

orderPool.release(handle);
```

---

# Framework Comparison

| Feature                             | Boost.Interprocess | ACE     | iceoryx  | OpenDDS  | **shared-memory-core** |
| ----------------------------------- | ------------------ | ------- | -------- | -------- | ---------------------- |
| Fixed shared memory region          | ✓                  | ✓       | ✓        | ✓        | ✓                      |
| Object pools                        | Partial            | No      | ✓        | Internal | ✓                      |
| Handle-based objects                | No                 | No      | Partial  | Internal | ✓                      |
| Zero-copy                           | ✓                  | ✓       | ✓        | ✓        | ✓                      |
| Reusable free lists                 | No                 | No      | ✓        | Internal | ✓                      |
| Cross-process                       | ✓                  | ✓       | ✓        | ✓        | ✓                      |
| Cross-core                          | ✓                  | ✓       | ✓        | ✓        | ✓                      |
| Linux                               | ✓                  | ✓       | ✓        | ✓        | ✓                      |
| Windows                             | ✓                  | ✓       | Partial  | ✓        | ✓                      |
| QNX                                 | ✓                  | ✓       | Partial  | ✓        | ✓                      |
| VxWorks                             | Partial            | ✓       | No       | ✓        | ✓                      |
| Bare metal ARM                      | No                 | No      | No       | No       | Possible               |
| Pluggable notification layer        | No                 | Partial | No       | No       | ✓                      |
| eventfd backend                     | No                 | No      | Internal | Internal | ✓                      |
| QNX pulse/event backend             | No                 | No      | No       | No       | ✓                      |
| VxWorks semaphore backend           | No                 | Partial | No       | No       | ✓                      |
| Mailbox/SGI backend                 | No                 | No       | No       | No       | Possible               |
| Hardware interrupt backend          | No                 | No       | No       | No       | Possible               |
| Hypervisor guest support            | No                 | No       | No       | No       | Possible               |
| Deterministic memory usage          | Partial            | Partial | ✓        | Partial  | ✓                      |
| No dynamic allocation after startup | No                 | No       | Partial  | No       | ✓                      |

---

# Roadmap

## Phase 1 — Shared Memory Foundation

- Shared memory abstraction
- OS-independent shared-memory API
- Fixed region layout and initialization

## Phase 2 — Fixed Object Pools

- Order pool
- Quote pool
- Free lists
- Deterministic object allocation and release

## Phase 3 — Handles and Safe Reuse

- Handle implementation
- Typed handles (`Handle<Order>`, `Handle<Quote>`)
- Generation counters
- Stale-handle detection
- Pool/type ID validation
- Index-range validation
- Slot-state validation

## Phase 4 — SPSC Queue

- Fixed-size lock-free SPSC ring buffer
- Handle transport
- Cache-aware head/tail layout
- Unit and stress tests

## Phase 5 — MPSC Queue

- Multiple-producer atomic reservation
- Per-slot publication/state as required
- Contention and ordering tests

## Phase 6 — MPMC Queue


- Conventional separate enqueue/dequeue positions
- Per-slot sequence/state
- Wraparound and reuse testing
- Multi-producer/multi-consumer stress tests

## Phase 7 — Notification Backends

- Linux eventfd backend
- Windows event backend
- QNX pulse/event backend
- VxWorks event/semaphore backend

## Phase 8 — Reliability and Performance

- Crash recovery support
- Cross-process stress testing
- Latency and throughput benchmarks
- CAS retry instrumentation
- Cache/coherence profiling

## Phase 9 — Experimental Queue Alternatives

- Packed 64-bit `{head, tail}` MPMC prototype
- Benchmark packed vs. separate queue positions
- Adopt packed design only if target workloads demonstrate a meaningful benefit

## Phase 10 — Hardware / Hypervisor Extensions

- Hypervisor guest support
- Mailbox notification backend
- ARM SGI/IPI backend
- Hardware interrupt backend
- Bare-metal ARM support
- FPGA notification backend
- Differential timer experiments

---

# License

TBD