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

## Phase 1

- Shared memory abstraction
- Order pool
- Quote pool
- Handle implementation
- Free lists
- SPSC queue

## Phase 2

- MPSC queue
- MPMC queue
- Linux eventfd backend
- Windows event backend

## Phase 3

- QNX pulse backend
- VxWorks event backend
- Crash recovery support
- Generation counters

## Phase 4

- Hypervisor guest support
- Mailbox notification backend
- ARM SGI/IPI backend
- Hardware interrupt backend

## Phase 5

- Bare-metal ARM support
- FPGA notification backend
- Differential timer experiments

---

# License

TBD