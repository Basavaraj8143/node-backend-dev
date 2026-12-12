# Parallel Computing – Module 2 Notes

**Syllabus:** GPU programming, Programming hybrid systems, MIMD systems, GPUs, Performance: Speedup and efficiency in MIMD systems, Amdahl's law, Scalability in MIMD systems, Taking timings of MIMD programs, GPU performance.

> **Part A** = notes as per the video transcript. **Part B (Extras)** = my additions for syllabus topics the video skips.
> Caption fixes: "AMD's/Amdall's law" = Amdahl's law, "MMD/MIMT" = MIMD, "luster" = Lustre.

---

# PART A – As per the transcript

## Q1. Discuss GPU programming in detail.

- **GPU** = Graphics Processing Unit. **GPU programming** = writing programs that run on the GPU instead of the CPU.
- GPUs are designed for **massive parallel computation**: they can process **thousands of operations simultaneously**, whereas a CPU does them one after another. So they are much faster for suitable workloads.
- **Ideal workloads:** graphics rendering, scientific computing, AI and machine learning (many data items processed at once).

**GPU architecture vs CPU**

| CPU | GPU |
|---|---|
| Fewer cores | **Hundreds or thousands** of smaller, simpler cores |
| Designed for **sequential** processing | Designed for **parallel** execution |
| Large, complex control unit | Simple cores |
| Optimised for **low latency** (low delay) | Optimised for **high throughput** (more output) |
| General tasks | Tasks that break into **small independent operations** |

**Why GPU programming:** high parallelism; faster computation for numerical and vector operations; efficient memory bandwidth; ideal for data-parallel tasks.

**Use cases:** machine learning and deep learning, image and video processing, scientific simulations, cryptography, big data processing.

---

## Q2. Analyze the role of Amdahl's law in evaluating the performance of parallel systems.

- Amdahl's law is a fundamental principle used to evaluate the **maximum possible speedup** of a program when parts of it are parallelised. It shows how much performance improvement can be achieved using multiple processors.

**Formula:**  **Speedup = 1 / [ (1 − p) + p / n ]**
- **p** = fraction of the program that can be parallelised (e.g. 3 out of 5 parts parallel → p = 3/5)
- **n** = number of processors

**Role in evaluating performance**
1. **Quantifies maximum speedup** achievable.
2. **Highlights the impact of the serial portion:** the non-parallelisable part limits overall performance even with infinite processors. Example: if only **80 %** of the program is parallel, speedup is at most **5×** no matter how many processors are added.
3. **Helps determine efficient use of processors:** more processors don't always improve performance; the law shows where **diminishing returns** begin.
4. **Useful for algorithm and system optimisation:** evaluates **scalability** and guides architectural decisions (choosing processor count, balancing the system, checking whether an application benefits from parallel hardware).

**Conclusion:** Amdahl's law quantifies maximum speedup, exposes the limits of serial execution, and guides decisions on making systems scalable, optimised and efficient.

---

## Q3. With a diagram, compare speedups and efficiencies of a parallel program on different problem sizes.

- Problem sizes: **half**, **original**, **double**. Processors: **1, 2, 4, 8, 16**.
- **Efficiency E = S / p** (S = speedup, p = number of processors).

| p | Half: S | Half: E | Double: S |
|---|---|---|---|
| 1 | 1.0 | 1.0 | 1.0 |
| 2 | 1.9 | 0.95 | 1.9 |
| 4 | 3.1 | 0.78 | 3.9 |
| 8 | 4.8 | 0.60 | 7.5 |
| 16 | 6.2 | 0.39 | 14.2 |

*(Original-size row: copy from your textbook table. No need to memorise numbers.)*

- **Half size:** speedup rises only to 6.2 at 16 processors; efficiency drops sharply (1 → 0.95 → 0.78 → 0.6 → 0.39). With a small problem, **communication and synchronization costs** grow relative to computation.
- **Original size:** scales better and efficiency falls slowly compared with half; workload is large enough to keep processors busy, so overhead is small relative to computation.
- **Double size:** the best. Speedup 1 → 1.9 → 3.9 → 7.5 → 14.2; efficiency stays high (falls only to **0.89**). More computation, less relative communication overhead, processors stay fully used.

**Conclusion:** as problem size increases, **both speedup and efficiency improve**, because computation increases while parallel overhead stays roughly the same.

**Graphs to draw:** x-axis = number of processors; (a) speedup curves for half / original / double, with double the highest; (b) efficiency curves, with the curve closest to 1 being the best.

---

## Q4. Explain input/output in MIMD systems.

- **Each processor** in a MIMD system can perform its **own I/O**: read different input data, access separate files, generate independent outputs.
- **Shared resources:** I/O devices, file system, memory buffers are used by all processors.
- **Synchronization:** locks, sequencing and **barriers** are needed to coordinate access to shared I/O data.
- **I/O bottleneck:** an I/O point that blocks execution and wastes time. Reduce it using **caching**, **double buffering**, and **parallel I/O / parallel file systems**.
- Modern MIMD systems use parallel file systems such as **Lustre, GPFS and HDFS** (files stored and accessed in parallel).

---

## Q5. Explain scalability in MIMD systems.

**Definition:** if we **increase the number of processes/threads** and find a **corresponding rate of increase in the problem size** so that the program **always keeps the same efficiency E**, the program is **scalable**.

**Example**
- T_serial = n (µs; n = problem size), T_parallel = n/p + 1.
- Efficiency E = T_serial / (p × T_parallel) = **n / (n + p)**.
- Increase processes by factor **k** (p → kp) and the problem size by factor **x** (n → xn): E = **xn / (xn + kp)**. Choose x so that E is unchanged.

**Definitions to know**
- **T_serial:** total time to execute the program on a **single processor**.
- **T_parallel:** time to execute the same program on **multiple processors simultaneously**.
- **Speedup S = T_serial / T_parallel:** how fast the program runs on multiple processors.
- **Efficiency E = S / p:** how effectively the available processors are used.

**Numerical**
T_parallel = 4 s on p = 8; T_serial = 32 s.
- Speedup S = 32 / 4 = **8**
- Efficiency E = S / p = 8 / 8 = **1 = 100 %**

---

# PART B – Extras (not in the video)

> Written from standard parallel computing material. Check against your textbook.

## E1. GPU programming: CUDA model (adds depth to Q1)

- **Host** = CPU + its memory; **Device** = GPU + its memory.
- Flow: allocate device memory → **copy input host → device** → launch **kernel** (run by many GPU threads) → **copy results device → host**.
- **Thread hierarchy:** threads → **blocks** → **grid**. Thread index: `i = blockIdx.x * blockDim.x + threadIdx.x`.
- GPU has many **Streaming Multiprocessors (SMs)**; threads run in groups of 32 called **warps**, all executing the **same instruction (SIMT)**.
- **Memory:** registers (per thread, fastest), **shared memory** (per block), **global memory** (large, slow), constant memory.

```c
__global__ void add(float *a, float *b, float *c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) c[i] = a[i] + b[i];
}
// host: cudaMalloc, cudaMemcpy(H2D), add<<<blocks, threads>>>(...), cudaMemcpy(D2H)
```

> Note: a GPU has higher **throughput** on data-parallel work, but a CPU is still faster for a single serial task (low latency).

## E2. Programming hybrid systems (syllabus topic, not in video)

**Hybrid system:** a **cluster of multicore nodes**: shared memory inside a node, distributed memory between nodes (possibly with GPUs).

- **MPI + OpenMP:** MPI between nodes (message passing), **OpenMP threads** inside each node.
- **MPI + CUDA:** MPI between nodes, GPU for compute inside each node.

```text
Node 0 [MPI process → OpenMP threads] ─┐
Node 1 [MPI process → OpenMP threads] ─┼─ Network (MPI messages)
Node 2 [MPI process → OpenMP threads] ─┘
```

- **Advantages:** matches the hardware; less memory per core (threads share data); fewer MPI messages; better scalability.
- **Challenges:** more complex code; MPI must be thread-safe (`MPI_Init_thread`); load balancing at two levels; harder debugging.

```c
MPI_Init_thread(&argc, &argv, MPI_THREAD_FUNNELED, &provided);
#pragma omp parallel for reduction(+:local_sum)
for (i = 0; i < local_n; i++) local_sum += a[i];     // threads in a node
MPI_Reduce(&local_sum, &total, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);  // across nodes
```

## E3. Taking timings of MIMD programs (syllabus topic, not in video)

- Measure **elapsed wall-clock time**, not CPU time (CPU time ignores waiting for communication/I/O).
- Functions: **`MPI_Wtime()`** (wall-clock seconds; `MPI_Wtick()` = resolution), **`omp_get_wtime()`**. `clock()` measures CPU time, so avoid it.
- Guidelines:
  1. Call **`MPI_Barrier`** before starting the timer so all processes start together.
  2. Each process times itself; report the **maximum** over processes (`MPI_Reduce` with `MPI_MAX`), since the program finishes only when the slowest does.
  3. Time only the region of interest (exclude I/O and setup).
  4. **Repeat runs** and report the minimum (or mean) to reduce noise.

```c
MPI_Barrier(comm);
local_start = MPI_Wtime();
/* code to be timed */
local_finish = MPI_Wtime();
local_elapsed = local_finish - local_start;
MPI_Reduce(&local_elapsed, &elapsed, 1, MPI_DOUBLE, MPI_MAX, 0, comm);
if (my_rank == 0) printf("Elapsed = %e s\n", elapsed);
```

## E4. GPU performance (syllabus topic, not in video)

- Measure speedup over a serial/multicore CPU version; **include host↔device transfer time** in the comparison.
- Factors:
  1. **Amount of parallelism:** thousands of threads needed to keep cores busy (**occupancy**).
  2. **Host↔device transfer overhead** (slow PCIe link): keep data on the GPU and reduce transfers.
  3. **Coalesced memory access:** scattered global-memory access is slow; use **shared memory**.
  4. **Warp divergence:** threads in a warp taking different branches execute serially.
  5. **Arithmetic intensity:** more computation per byte moved gives better speedup.
  6. **Problem size:** small problems don't amortise launch/transfer costs.

## E5. Performance extras (adds to Q2, Q3, Q5)

- **Linear speedup:** S = p; **ideal efficiency:** E = 1.
- **Parallel overhead:** T_parallel = T_serial / p + T_overhead (communication, synchronization, load imbalance). It is why S < p.
- **Amdahl's law examples:**
  - p = 0.6, n = 5 → S = 1 / (0.4 + 0.12) ≈ **1.92**
  - p = 0.9, n = 10 → S = 1 / (0.1 + 0.09) ≈ **5.26** (limit as n → ∞ = 10)
  - p = 0.8 → limit = 1 / 0.2 = **5×**
- **Scalability derivation:** E = xn / (xn + kp) = n / (n + p) ⟹ x(n + p) = xn + kp ⟹ **x = k**. So increase the problem size by the same factor as the processes to keep efficiency constant.
- **Strongly scalable:** efficiency stays constant as p increases with **fixed** problem size. **Weakly scalable:** efficiency stays constant only if the problem size grows **at the same rate as p** (the case above).

## E6. Standard I/O rules for MIMD programs (adds to Q4)

1. In **distributed-memory** programs only **process 0** reads `stdin`; in shared-memory programs only the **master thread**.
2. All processes/threads may write `stdout`, but the **output order is non-deterministic**; include rank/thread id in debug prints.
3. Only **one** process/thread should access any given file (other than stdin/stdout).

---

## Likely-question priority
**High:** GPU programming (CPU vs GPU); Amdahl's law (formula + role + example); speedup/efficiency vs problem size; scalability; speedup/efficiency numerical; I/O in MIMD.
**Medium:** taking timings; hybrid programming.
**Low–Medium:** GPU performance factors.

## Diagrams to practise
- [ ] CPU vs GPU architecture
- [ ] Speedup and efficiency graphs (half / original / double)
- [ ] CUDA thread hierarchy (E1) and hybrid cluster (E2)
