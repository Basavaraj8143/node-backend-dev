# Parallel Computing – Module 1 Notes

**Syllabus:** Introduction to parallel programming; Parallel hardware and parallel software: Classifications of parallel computers, SIMD systems, MIMD systems, Interconnection networks, Cache coherence, Shared-memory vs distributed-memory, Coordinating the processes/threads, Shared-memory, Distributed-memory.

> **Part A** = notes as per the video transcript. **Part B (Extras)** = my additions for syllabus topics the video skips.
> Caption fixes: "interle memory" = interleaved memory, "cash" = cache, "SMD" = SIMD.

---

# PART A – As per the transcript

## Q1. Differentiate between SIMD and MIMD systems.

| Aspect | SIMD | MIMD |
|---|---|---|
| Full form | Single Instruction, Multiple Data | Multiple Instruction, Multiple Data |
| Execution | All processing elements execute the **same instruction** at a time | Each PE executes **different instructions independently** |
| Data handling | Same operation on multiple data items | Different operations on different data |
| Control unit | **One** for all PEs | **Each PE has its own** control unit |
| Applications | Image processing, graph processing, scientific computing | Multiprocessor systems, servers, distributed computing |
| Complexity | Simpler | More complex (multiple instructions) |
| Parallelism | **Data** parallelism | **Task** parallelism |

*(Write any 5.)*

---

## Q2. List the key components of a SIMD vector processor.

1. **Vector registers:** store a vector of operands and operate on their contents simultaneously. Length fixed by the system, **4 to 256 64-bit elements**.
2. **Vectorized and pipelined functional units:** operations (add, subtract, ...) applied to each element; results stored here.
3. **Vector instructions:** operate on vectors rather than scalars; one instruction replaces a loop, so it is faster and more convenient.
4. **Interleaved memory:** memory has **multiple banks** accessed independently. After one bank is accessed there is a delay before it can be accessed again, but a **different bank** can be accessed immediately. If vector elements are spread over banks, there is little or no delay loading/storing successive elements.
5. **Strided memory access and hardware scatter/gather:** elements accessed at **fixed intervals** (e.g. every 4th element) instead of consecutively, to improve performance.

---

## Q3. With a neat diagram, elaborate MIMD systems.

- Support **simultaneous instruction streams operating on different data**.
- A collection of **fully independent processing units**, each with its own **control unit and data path**.
- Usually **asynchronous**: operations happen in any order, no synchronization between instructions (SIMD has some).
- **Shared-memory system:** autonomous processors connected to a memory **shared** by all.
- **Distributed-memory system:** each processor has its own **private memory**.

```text
Shared memory:                       Distributed memory:
CPU0  CPU1  CPU2  CPU3               CPU0─Mem0   CPU1─Mem1   CPU2─Mem2
  └─────┬──────┬─────┘                  └──────────┴────────────┘
     Interconnect                          Interconnection network
        │
   Shared Memory
```

---

## Q4. Illustrate shared-memory interconnects with a neat diagram.

- Most common shared-memory system = **multicore processor**: multiple CPUs on a **single chip**, each typically with a private **L1 cache**; other caches may not be shared between cores.
- Two types of access:
  - **UMA (Uniform Memory Access):** multiple cores on one chip all interconnected to **one memory**.
  - **NUMA (Non-Uniform Memory Access):** data is not all taken from one memory; processors/chips also use their own local memory and can exchange data between chips; faster, more scalable.

```text
UMA:  Core0  Core1  Core2  Core3          NUMA:  Chip1[Core0 Core1]─Mem1
        └──────┴───┬───┴──────┘                  Chip2[Core2 Core3]─Mem2
              Interconnect                          └──── Interconnect ────┘
                  │
               Memory
```

> Note: in NUMA, **local memory access is faster than remote**; in UMA the access time is the same for all.

---

## Q5. Explain cache coherence with an example.

- **Coherence** = caches must stay in **sync**. If two caches hold different values for the same shared variable, wrong results occur.

**Example** (two cores, each with its own cache, connected to memory): `x` is a shared variable initialised to **2**; `y0` is private to Core 0; `y1` and `z1` are private to Core 1.

| Time | Core 0 | Core 1 |
|---|---|---|
| 0 | `y0 = x;` → y0 = 2 | `y1 = 3 * x;` → y1 = 6 |
| 1 | `x = 7;` | (other statements) |
| 2 | (other statements) | `z1 = 4 * x;` |

- If Core 1 reads the updated x = 7 → **z1 = 28**.
- If Core 1 uses its stale cached x = 2 → **z1 = 8**.
- Different answers → the **cache coherence problem**.

---

## Q6. How does false sharing affect performance in a multiprocessor system?

- **False sharing:** multiple processors access **different variables that lie on the same cache line**, and at least one writes. The cache line keeps getting **invalidated and reloaded**, wasting time.

**Effects on performance**
- Increased cache access time (values must be taken from memory).
- **Frequent cache misses.**
- Reduced parallel efficiency.
- Lower throughput.
- Unpredictable, poor and inconsistent performance due to cache-line **bouncing** between processors.

---

## Q7. Describe non-determinism in shared-memory systems.

- A program can produce **different outputs or follow different execution paths for the same input**, due to unpredictable interleaving of concurrent threads.

**Key points**
- **Unpredictable execution order** of threads.
- **Race condition:** two processes access the same data; whichever goes first changes it, and the other sees the updated data, not the original.
- **Scheduling variability:** OS thread scheduling is not fixed.
- **Timing dependencies:** different timing of access gives different data.

**Result:** the same program gives different results on different runs, making **debugging and testing difficult**.

---

## Q8. Analyze the advantages and limitations of one-sided communication in distributed systems.

- **One-sided communication:** one processor **directly reads/writes the memory of another process** without the target process explicitly participating at that moment.

**Advantages**
- **Reduces synchronization overhead** (only one process performs the operation).
- **Lowers communication cost.**

**Limitations**
- The other process must know **when it is safe to write**, otherwise it may be altered while sending.
- Needs **synchronization** so data is not edited while being read.
- Using a **flag variable** that must be checked repeatedly adds overhead.
- **Errors in remote memory access are hard to detect and debug.**

---

# PART B – Extras (not in the video)

> Written from standard parallel computing material. Check against your textbook, especially bisection widths.

## E1. Introduction to parallel programming

- **Why parallel:** single-processor performance gains stopped (power/heat limits), so manufacturers moved to **multicore**; programs must be rewritten as parallel programs to use them.
- **Two approaches:** **Task parallelism** (partition the various tasks among cores) and **Data parallelism** (partition the data; each core does the same operations on its part).
- Cores must **coordinate**: **communication**, **load balancing**, **synchronization**.
- **Example:** compute n values and sum them. Each core computes a partial sum; partial sums are combined by a master core or in a tree-structured way.

## E2. Classification of parallel computers: Flynn's taxonomy

| Class | Instruction streams | Data streams | Example |
|---|---|---|---|
| **SISD** | 1 | 1 | Classic von Neumann uniprocessor |
| **SIMD** | 1 | Many | Vector processors, GPUs |
| **MISD** | Many | 1 | Rare (systolic/fault-tolerant) |
| **MIMD** | Many | Many | Multicore CPUs, clusters |

**GPUs (SIMD systems):** many simple processing units apply the same instruction to many data items; good for data-parallel work.

## E3. Interconnection networks (syllabus topic, video skips)

### Shared-memory interconnects
- **Bus:** parallel wires + control hardware shared by all devices. Low cost, flexible; **contention** grows as devices increase.
- **Switched interconnect / Crossbar:** switches between processors and memory modules; allows **simultaneous communication** as long as two processors don't access the **same memory module**. Faster than a bus but **expensive** (p × m switches).

### Distributed-memory interconnects
- **Direct interconnect:** each switch connects to a **processor-memory pair**; switches connect to each other.
  - **Ring:** simple, cheap; bisection width **2**.
  - **Toroidal mesh:** 2-D grid with wraparound; each switch has 5 links; bisection width **2√p**.
  - **Hypercube:** p = 2^d nodes, each switch has d + 1 links; bisection width **p/2**.
  - **Fully connected:** every switch linked to every other; ideal but impractical (p²/2 − p/2 links); bisection width **p²/4**.
- **Indirect interconnect:** switches need not be connected directly to processors. Examples: **crossbar, omega network**.

### Performance measures
- **Bisection width:** minimum links removed to split the network into two equal halves.
- **Bisection bandwidth:** sum of bandwidths of those links.
- **Latency:** time from start of sending to start of receiving at the destination.
- **Bandwidth:** rate at which data arrives once receiving starts.
- **Message transmission time = l + n / b** (l = latency, n = message size, b = bandwidth).

| Network | Bisection width |
|---|---|
| Ring | 2 |
| 2-D toroidal mesh | 2√p |
| Hypercube | p/2 |
| Fully connected | p²/4 |

## E4. Cache coherence solutions (adds to Q5)

- **Snooping cache coherence:** cores **watch the shared bus**; when a core updates `x` it broadcasts, and other cores **invalidate** their copy. Fine for small systems, doesn't scale.
- **Directory-based cache coherence:** a **directory** records which caches hold each cache line; only those caches are notified. Scales better; used with NUMA.
- **Write policies:** write-through (cache + memory) vs write-back (memory updated later).
- **Fix for false sharing:** pad variables so each sits on its own cache line; use thread-private variables and combine at the end.

## E5. Shared-memory vs distributed-memory

| Shared memory | Distributed memory |
|---|---|
| Single global address space | Each processor has **private memory** |
| Communication via **shared variables** | Communication via **message passing** |
| Needs synchronization (locks, barriers) | Needs explicit **send/receive** |
| Programming: **OpenMP, Pthreads** | Programming: **MPI** |
| Limited scalability | Highly scalable (clusters) |

## E6. Coordinating the processes/threads (syllabus topic, video skips)

- **SPMD (Single Program, Multiple Data):** all processes/threads run the **same program** and behave differently using their **rank/ID** (`if (my_rank == 0) ...`).
- Coordination involves **communication, load balancing, synchronization**.

### Shared memory (threads)
- **Race condition:** result depends on the **order** of thread access to a shared variable.
- **Critical section:** code updating a shared resource; only **one thread at a time** (**mutual exclusion**).
- **Mechanisms:** **mutex/lock**; **busy-waiting** (repeatedly checking a flag, wastes CPU); **semaphores**; **monitors**.
- **Barrier:** no thread proceeds until **all** reach it.
- **Thread safety:** a function is thread-safe if it works correctly when called by many threads at once.
- **Fix for non-determinism:** mutual exclusion, barriers, atomic operations.

### Distributed memory (processes)
- **Message passing:** `Send(data, dest)` / `Receive(data, source)`; API: **MPI**.
- **Collective communication:** broadcast (one → all), reduction (combine values, e.g. sum), scatter/gather, barrier.
- **One-sided communication:** `MPI_Put` / `MPI_Get` (see Q8).
- **PGAS (Partitioned Global Address Space):** global address space split into partitions with affinity to processes; looks shared but keeps locality.

---

## Likely-question priority
**High:** SIMD vs MIMD; vector processor components; MIMD with diagram; UMA/NUMA; cache coherence + example; false sharing; interconnection networks (bus, crossbar, ring, mesh, hypercube, bisection width); coordinating threads (race condition, critical section, mutex, barrier).
**Medium:** Flynn's taxonomy; shared vs distributed memory; non-determinism; one-sided communication.
**Low:** GPUs, PGAS, semaphores/monitors.

## Diagrams to practise
- [ ] SIMD vs MIMD block diagram
- [ ] Vector processor components
- [ ] Shared-memory vs distributed-memory MIMD
- [ ] UMA vs NUMA multicore
- [ ] Cache coherence example (2 cores, caches, memory)
- [ ] Crossbar switch; ring, toroidal mesh, hypercube, fully connected
