# Parallel Computing – Module 5 Notes (GPU Programming with CUDA)

**Syllabus:** GPUs and GPGPU, GPU architectures, Heterogeneous computing, Threads, blocks and grids, Nvidia compute capabilities and device architectures, Vector addition, Returning results from CUDA kernels, CUDA trapezoidal rule I, CUDA trapezoidal rule II: improving performance, CUDA trapezoidal rule III: blocks with more than one warp.

> **Part A** = notes as per the video transcript. **Part B (Extras)** = my additions (GPU architecture, textbook-style trapezoid II/III, code details).
> ⚠️ **Heads-up:** the video's "Rule II / Rule III" differ from the usual textbook (Pacheco) versions that your syllabus titles refer to. Part A follows the video; **Part B (E5) gives the textbook-style versions**. If the question says *"improving performance"* or *"blocks with more than one warp"*, use E5.
> Caption fixes: "CUDA.h" = **cuda.h**, "OpenCL/Open CL" = OpenCL, "BLK/blkct" = block count.

---

# PART A – As per the transcript

## Q1. Difference between GPUs and GPGPUs.

- **GPU (Graphics Processing Unit):** specialised hardware designed primarily for **rendering graphics and visual content**. It does many tasks **at the same time** using many processing units (parallel), unlike a CPU that does tasks one after another.
- **GPGPU (General-Purpose computing on GPU):** a **technique that uses the GPU for general-purpose, non-graphic computations**. It was designed for graphics, but can also compute non-graphic workloads.

| Aspect | GPU | GPGPU |
|---|---|---|
| Nature | **Physical hardware** component | **Programming/usage concept**, not separate hardware |
| Primary purpose | Graphics rendering, image processing, video playback, gaming | **High-performance parallel computation**: scientific simulation, machine learning, data analysis |
| Type of task | Graphics-specific and visual processing | **Computational tasks beyond graphics** |
| Examples | Rendering 3D graphics in games, video rendering | **CUDA / OpenCL** based computing, AI training, cryptography, numerical solutions |

*(Remember any 5 rows.)*

---

## Q2. What is heterogeneous computing?

- **Heterogeneous** = different kinds of things. **Heterogeneous computing** uses **different types of processors together within a single system** so each task runs on the unit best suited for it.
- Writing a program that runs on a GPU is an example: the program uses **both the host processor (CPU) and the device processor (GPU)**.
- Combines CPU, GPU, TPU, AI accelerators, FPGA, etc.

**How it works**
- **CPU:** manages **control logic and sequential tasks**.
- **GPU/accelerator:** handles **compute-intensive, highly parallel tasks**.

**Examples:** AI training and inference (CPU + GPU); scientific simulations (CPU for control, GPU for computation); mobile processors combining CPU, GPU and AI cores.

**Advantages:** higher performance, better resource utilisation, improved power efficiency.

---

## Q3. Explain threads, blocks and grids.

Hierarchical execution model in GPU programming that manages parallel execution.

- **Thread:** the **smallest unit of execution** on the GPU. Each thread runs the **same kernel program but on different data**. Has its own **registers and local memory**; thousands run in parallel.
- **Block:** a **group of threads** that executes on the **same streaming multiprocessor (SM)**. Threads in a block can **cooperate**, **share data via shared memory**, and can be **synchronised**. **Block size is defined by the programmer.**
- **Grid:** a **collection of blocks launched to execute a kernel**; represents the entire kernel execution. Blocks in a grid execute **independently**: **no direct communication or synchronisation between blocks**.

```text
Grid
 ├─ Block 0 ─ [Thread 0][Thread 1] ... [Thread n]   ← shared memory, __syncthreads()
 ├─ Block 1 ─ [Thread 0][Thread 1] ... [Thread n]
 └─ Block 2 ─ ...                                     (blocks independent)
```

---

## Q4. Write a CUDA program that prints greetings from threads in multiple blocks.

- Include `stdio.h` and `cuda.h`.
- Write the **kernel** (`__global__ void Hello(void)`) that runs on the GPU and prints.
- In `main` (runs on the CPU): get the **number of blocks** and **threads per block** from the command line, **launch the kernel**, then call **`cudaDeviceSynchronize()`** so the host waits for the GPU to finish.

```c
#include <stdio.h>
#include <stdlib.h>
#include <cuda.h>

__global__ void Hello(void) {
    printf("Hello from thread %d in block %d\n", threadIdx.x, blockIdx.x);
}

int main(int argc, char *argv[]) {
    int blk_ct     = strtol(argv[1], NULL, 10);   // number of thread blocks
    int th_per_blk = strtol(argv[2], NULL, 10);   // threads per block

    Hello<<<blk_ct, th_per_blk>>>();              // launch on the GPU
    cudaDeviceSynchronize();                      // wait for GPU to finish
    return 0;
}
```

---

## Q5. NVIDIA compute capabilities.

- There are **limits** on the number of threads and blocks you can use; these limits depend on the GPU's **compute capability**.
- Format: **X.Y**, where **X = major version** (architecture generation, e.g. 1, 2, 3, 5, 6, 7, 8; there is no 4) and **Y = minor version**.
- Examples: **Tesla = 1.x**, **Fermi = 2.x**, **Ampere = 8.0**. Each capability has different limits on threads, blocks, grids, etc.

---

## Q6. Explain vector addition in CUDA with an example program.

- Two input vectors **x** and **y**, and an output vector **z** that stores the result.
- Each thread computes its **global index** = `blockDim.x * blockIdx.x + threadIdx.x`.
- Total number of threads = **blocks × threads per block** (e.g. 5 blocks × 2 threads = 10).
- Check **`index < n`** (extra threads do nothing), then add one element: `z[i] = x[i] + y[i]`.
- `main`: read sizes from command line, allocate and initialise vectors, **launch the kernel** with block count and threads per block, **synchronise**, **verify the result**, **free memory**.

```c
__global__ void Vec_add(const float x[], const float y[], float z[], const int n) {
    int my_elt = blockDim.x * blockIdx.x + threadIdx.x;
    if (my_elt < n)
        z[my_elt] = x[my_elt] + y[my_elt];
}

int main(int argc, char *argv[]) {
    int n = strtol(argv[1], NULL, 10);
    int th_per_blk = strtol(argv[2], NULL, 10);
    int blk_ct = (n + th_per_blk - 1) / th_per_blk;       // round up
    float *x, *y, *z;
    cudaMallocManaged(&x, n * sizeof(float));              // memory visible to CPU and GPU
    cudaMallocManaged(&y, n * sizeof(float));
    cudaMallocManaged(&z, n * sizeof(float));
    /* initialise x and y */
    Vec_add<<<blk_ct, th_per_blk>>>(x, y, z, n);
    cudaDeviceSynchronize();
    /* check z, print */
    cudaFree(x); cudaFree(y); cudaFree(z);
    return 0;
}
```

---

## Q7. How are results returned from CUDA kernels?

- A kernel has **no return value**: it is always **`void`**.
- **Output parameters:** the kernel **writes results into an output array/variable passed as an argument**; these reside in **device (GPU) memory**. Example: `out[i] = in[i] * 2;`.
- **Copy back to host:** results are copied from **device memory to host memory** with **`cudaMemcpy`**.
- **Kernel synchronisation:** kernel launches are **asynchronous**. Calls like **`cudaDeviceSynchronize()`** (or `cudaMemcpy`, which waits) ensure the kernel has **finished before the results are accessed**; otherwise you may read results before they are ready.

```c
cudaMalloc(&d_out, n * sizeof(int));
kernel<<<blk, th>>>(d_in, d_out, n);
cudaMemcpy(h_out, d_out, n * sizeof(int), cudaMemcpyDeviceToHost);
```

---

## Q8. Explain CUDA trapezoidal rule I.

- **Trapezoidal rule:** estimate the area under f(x) between **a** and **b** by dividing it into **n** trapezoids and adding their areas.
- **Idea of Rule I:** **each GPU thread computes the area of one trapezoid** and stores it in a **device array** (`trap[i]`). Afterwards the **CPU (host) sums all the partial results**.
- Kernel: thread computes `i`; `if (i < n)` compute `x = a + i*h`, the trapezoid area, and store in `trap[i]`.

**Characteristics**
- Advantages: **simple and easy**; **no inter-thread communication**.
- Disadvantages: **host-side summation is a bottleneck** (all n values are transferred to the host and summed serially); **not fully optimised** for GPU performance.

---

## Q9. CUDA trapezoidal rule II (improving performance), as per the video.

- Overcomes Rule I's limitation by doing **both trapezoid computation and partial summation on the GPU**, reducing host-side work.
- **Key idea:** each thread computes **one trapezoid value**; threads in a block **cooperatively sum** these using **shared memory**; **each block produces one partial sum**; the **host adds only the block-level results**.
- **Advantages over Rule I:** much **less data transfer**, **parallel reduction inside GPU blocks**, better **scalability for large n**, improved performance.
- **Limitation:** needs **shared memory** (partial sums are staged there).

### Warp-size variant (video)
- Choose **block size = warp size = 32 threads**; each thread computes one trapezoid.
- The reduction happens **within a single warp**, so **no explicit `__syncthreads()` is required**; each block produces one partial sum; the host sums the block results.
- **Advantages:** no block-level synchronisation overhead, efficient warp-level synchronisation, **reduced divergence**, simple and fast reduction.

> Correction: the video says "a warp is nothing but a block". Precisely: a **warp is a group of 32 threads** within a block that execute together (SIMT); a block consists of one or more warps.

---

## Q10. Explain CUDA trapezoidal rule III (as per the video).

- The **most optimised** version: **entire summation is done on the GPU**, minimising host involvement.
- **Key idea:** the interval [a, b] is divided among **thread blocks**; each block integrates a contiguous sub-interval; threads compute **multiple trapezoids using a grid-stride loop**; partial sums are reduced in **shared memory**; the final result is accumulated with an **atomic add**.

```c
int tid    = blockIdx.x * blockDim.x + threadIdx.x;
int stride = blockDim.x * gridDim.x;           // total threads in grid
float my_sum = 0.0f;
for (int i = tid; i < n; i += stride)          // grid-stride loop
    my_sum += f(a + i * h);
/* block-level reduction in shared memory, then: */
atomicAdd(result, block_sum);
```

**Advantages:** minimal host-device transfer; grid-stride loop gives **full GPU utilisation**; entire reduction on the GPU; **scales very well for large n**.
**Limitations:** `atomicAdd` can cause **contention** when many blocks update the same location; **more complex** implementation; needs a compute capability that supports **double-precision atomics**.

**Summary:** full integration on the GPU using grid-stride loops; block-level reduction; final result accumulated with atomics; **most efficient and scalable** of the three.

---

# PART B – Extras (not in the video)

> Written from standard CUDA/textbook material. Check against your textbook, especially E5.

## E1. GPU architectures (syllabus topic, video skips)

- A GPU has many **Streaming Multiprocessors (SMs)**; each SM contains many simple **CUDA cores**, **registers**, and **shared memory**.
- **SIMT (Single Instruction, Multiple Threads):** threads run in groups of **32 = a warp**; all threads of a warp execute the **same instruction** at the same time on different data (like SIMD).
- **Warp divergence:** if threads in a warp take different `if/else` paths, the branches are executed **one after another**, reducing performance.
- **Memory hierarchy:** **registers** (per thread, fastest) → **shared memory** (per block) → **global memory** (all threads, slow) ; also constant and texture memory.
- A kernel's blocks are distributed over SMs; blocks are independent so a GPU with more SMs runs more blocks at once.

## E2. CUDA programming basics (supports Q4, Q6, Q7)

- **Host** = CPU + its memory; **device** = GPU + its memory.
- **Function qualifiers:** `__global__` (kernel: runs on device, called from host, returns `void`), `__device__` (runs on and is called from device), `__host__` (CPU function).
- **Kernel launch:** `kernel<<<number_of_blocks, threads_per_block>>>(args);`
- **Built-in variables:** `threadIdx.x`, `blockIdx.x`, `blockDim.x`, `gridDim.x`.
- **Global thread index:** `i = blockIdx.x * blockDim.x + threadIdx.x`.
- **Number of blocks (round up):** `blk_ct = (n + th_per_blk - 1) / th_per_blk`.
- **Memory management:** `cudaMalloc` / `cudaFree` / `cudaMemcpy` (explicit copies), or **`cudaMallocManaged`** (**unified/managed memory** visible to both CPU and GPU).
- **Synchronisation:** `cudaDeviceSynchronize()` (host waits for GPU), `__syncthreads()` (threads in a block wait for each other).

## E3. Compute capability details (adds to Q5)

- Major version ↔ architecture: **1 = Tesla, 2 = Fermi, 3 = Kepler, 5 = Maxwell, 6 = Pascal, 7 = Volta/Turing, 8 = Ampere**.
- Typical limits (for compute capability ≥ 2.0): **max 1024 threads per block**, **warp size 32**; limits on grid dimensions, shared memory per block and registers per thread vary with capability.
- Query with `cudaGetDeviceProperties`.

## E4. Returning results: other options (adds to Q7)

1. **Managed memory:** allocate with `cudaMallocManaged` and pass the pointer; after `cudaDeviceSynchronize()` the host reads the result directly (no `cudaMemcpy`).
2. **`__managed__` global variable:** `__managed__ float result;` is visible to host and device.
3. **Explicit copy:** `cudaMalloc` + `cudaMemcpy(…, cudaMemcpyDeviceToHost)`.

## E5. Trapezoidal rule I, II, III: textbook-style versions (matches syllabus titles)

**Trap I (each thread = one trapezoid, accumulate with `atomicAdd`)**
```c
__global__ void Dev_trap(float a, float b, float h, int n, float *trap_p) {
    int my_i = blockDim.x * blockIdx.x + threadIdx.x;
    if (0 < my_i && my_i < n) {
        float my_trap = Dev_f(a + my_i * h);
        atomicAdd(trap_p, my_trap);        // all threads add to one global location
    }
}
// host: *trap_p = (f(a)+f(b))/2.0;  launch;  cudaDeviceSynchronize();  result = h * (*trap_p);
```
Drawback: **thousands of threads contend on one `atomicAdd` location** (serialised).

**Trap II: improving performance (reduce within a warp first)**
- Use a block of **one warp (32 threads)**. Sum the 32 values with a **tree-structured warp shuffle** (no memory access), then **one `atomicAdd` per warp** instead of 32.
```c
__device__ float Warp_sum(float var) {
    unsigned mask = 0xffffffff;
    for (int diff = warpSize / 2; diff > 0; diff = diff / 2)
        var += __shfl_down_sync(mask, var, diff);   // registers only
    return var;                                      // lane 0 holds the warp sum
}
__global__ void Dev_trap(float a, float b, float h, int n, float *trap_p) {
    int my_i = blockDim.x * blockIdx.x + threadIdx.x;
    float my_trap = (0 < my_i && my_i < n) ? Dev_f(a + my_i * h) : 0.0f;
    float val = Warp_sum(my_trap);
    if (threadIdx.x == 0) atomicAdd(trap_p, val);   // one atomic per warp
}
```

**Trap III: blocks with more than one warp**
- Each warp computes its sum with `Warp_sum`; **lane 0 of each warp stores the warp sum in a shared-memory array**; after `__syncthreads()`, **the first warp sums those warp sums**; thread 0 does **one `atomicAdd` per block**.
```c
__global__ void Dev_trap(float a, float b, float h, int n, float *trap_p) {
    __shared__ float warp_sum_arr[32];                  // max 32 warps per block
    int my_i    = blockDim.x * blockIdx.x + threadIdx.x;
    int my_warp = threadIdx.x / warpSize;
    int my_lane = threadIdx.x % warpSize;
    float my_trap = (0 < my_i && my_i < n) ? Dev_f(a + my_i * h) : 0.0f;

    float val = Warp_sum(my_trap);
    if (my_lane == 0) warp_sum_arr[my_warp] = val;
    __syncthreads();

    if (my_warp == 0) {
        val = (my_lane < blockDim.x / warpSize) ? warp_sum_arr[my_lane] : 0.0f;
        float block_sum = Warp_sum(val);
        if (threadIdx.x == 0) atomicAdd(trap_p, block_sum);   // one atomic per block
    }
}
```

**Comparison**

| Version | Summation | Atomics | Notes |
|---|---|---|---|
| I | `atomicAdd` per thread (textbook) / host sums array (video) | One per thread | Simple, slow: contention / host bottleneck |
| II | Warp shuffle within one-warp blocks | One per warp | Faster, but block size limited to 32 |
| III | Warp shuffle + shared-memory warp sums | One per block | Allows any block size (up to 1024); best performance |

---

## Likely-question priority
**High:** GPU vs GPGPU; heterogeneous computing; threads, blocks, grids; CUDA hello program; vector addition; returning results; trapezoidal rule I, II, III.
**Medium:** compute capability; kernel synchronisation.
**Low:** GPU architecture details (SMs, memory hierarchy), warp divergence.

## Diagrams to practise
- [ ] Grid → blocks → threads hierarchy
- [ ] CPU (host) + GPU (device) heterogeneous system with memory copies
- [ ] Trapezoid area under a curve (strips, h, a, b)
- [ ] Reduction tree (warp shuffle) for trapezoid II/III
