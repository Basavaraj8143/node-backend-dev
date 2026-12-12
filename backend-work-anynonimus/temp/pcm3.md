# Parallel Computing – Module 3 Notes (MPI)

**Syllabus:** Distributed memory programming with MPI: MPI functions, The trapezoidal rule in MPI, Dealing with I/O, Collective communication, MPI-derived datatypes, Performance evaluation of MPI programs, A parallel sorting algorithm.

> **Part A** = notes as per the video transcript. **Part B (Extras)** = my additions for syllabus topics the video skips (I/O, performance evaluation) and extra syntax.
> Caption fixes: "NPI" = **MPI**, "Str.h" = **stdio.h**, "COM size" = `MPI_Comm_size`, "wrote/root", "W requests" = root, "ARV/ARC" = `argv/argc`.

---

# PART A – As per the transcript

## Q1. Explain the most used MPI functions.

Six functions are most used:

| Function | Purpose |
|---|---|
| **`MPI_Init`** | Initializes the MPI environment. Must be the **first** MPI call in any MPI program; no MPI operation works without it. |
| **`MPI_Finalize`** | Terminates the MPI environment. The **last** MPI call; cleans up all MPI resources before exit. |
| **`MPI_Comm_size`** | Gives the **number of processes** in a communicator (how many parallel processes participate). |
| **`MPI_Comm_rank`** | Gives the **rank (ID) of the calling process** in the communicator. Each process gets a unique rank starting from **0**; used to identify processes and coordinate tasks. |
| **`MPI_Send`** | Sends a message. |
| **`MPI_Recv`** | Receives a message. |

**Syntax**
```c
MPI_Init(&argc, &argv);
MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);
MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);
MPI_Send(data, count, datatype, dest, tag, MPI_COMM_WORLD);
MPI_Recv(data, count, datatype, source, tag, MPI_COMM_WORLD, &status);
MPI_Finalize();
```

---

## Q2. Write a C program to display greeting messages using MPI functions.

- Include headers: `stdio.h`, `string.h`, `mpi.h`. Define `MAX_STRING 100`.
- Every process except 0 **sends** its greeting to process 0; process 0 prints its own greeting and then **receives** and prints the others' in a loop.

```c
#include <stdio.h>
#include <string.h>
#include <mpi.h>

const int MAX_STRING = 100;

int main(void) {
    char greeting[MAX_STRING];
    int comm_sz, my_rank;

    MPI_Init(NULL, NULL);
    MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);
    MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);

    if (my_rank != 0) {
        sprintf(greeting, "Greetings from process %d of %d!", my_rank, comm_sz);
        MPI_Send(greeting, strlen(greeting) + 1, MPI_CHAR, 0, 0, MPI_COMM_WORLD);
    } else {
        printf("Greetings from process %d of %d!\n", my_rank, comm_sz);
        for (int q = 1; q < comm_sz; q++) {
            MPI_Recv(greeting, MAX_STRING, MPI_CHAR, q, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            printf("%s\n", greeting);
        }
    }
    MPI_Finalize();
    return 0;
}
```

---

## Q3. What is the trapezoidal rule in MPI? How to parallelize it? Write pseudocode.

**Trapezoidal rule:** estimates the **area under a curve f(x) between a and b** by dividing it into **n thin trapezoids** (two parallel sides) and adding their areas (a numerical integration).

- Area of one trapezoid = **(h / 2) × [ f(x_i) + f(x_{i+1}) ]**
- **h = (b − a) / n**, and **x_i = a + i·h**
- Total ≈ h × [ f(a)/2 + f(x₁) + f(x₂) + … + f(x_{n−1}) + f(b)/2 ]

**Serial pseudocode**
```text
h = (b - a) / n;
approx = (f(a) + f(b)) / 2.0;
for (i = 1; i <= n - 1; i++) {
    x_i = a + i * h;
    approx += f(x_i);
}
approx = h * approx;
```

**Parallelization:** instead of computing all strips one by one, **assign a group of trapezoids to each process**; each computes its local integral **in parallel**, then the results are combined.

**Parallel pseudocode**
```text
h = (b - a) / n;                    // same on all processes
local_n = n / comm_sz;              // trapezoids per process
local_a = a + my_rank * local_n * h;
local_b = local_a + local_n * h;
local_integral = Trap(local_a, local_b, local_n, h);

if (my_rank != 0)
    Send local_integral to process 0;
else {                              // process 0
    total_integral = local_integral;
    for (proc = 1; proc < comm_sz; proc++) {
        Receive local_integral from proc;
        total_integral += local_integral;
    }
    print total_integral;
}
```

> Note: the video calls the loop a "recursive function"; it is just a **for loop**, not recursion.

---

## Q4. Differentiate between collective and point-to-point communication.

- **Point-to-point:** one process sends to **one** specific process (`MPI_Send` / `MPI_Recv`).
- **Collective:** communication that involves **all processes in a communicator**.

| Point-to-point | Collective |
|---|---|
| Between **two** processes | Involves **all** processes in the communicator |
| Messages **matched by tags** (and communicator) | **No tags**; matched only by **communicator and the order** in which calls are made |
| Different processes call different functions (send vs receive) | **All** processes must call the **same** collective function |
| Arguments need not match across processes | Arguments passed by each process must be **compatible** |
| — | Even arguments used only on one process (e.g. output on the root) must still be **passed by every process** (can be `NULL`) |

- If processes call **different collective functions** (e.g. `MPI_Reduce` on one and `MPI_Recv` on another), the result is **erroneous**: the program will likely **hang or crash**.
- Mismatched/incompatible arguments cause non-synchronization and the program may **hang**.

---

## Q5. With syntax, interpret `MPI_Reduce` and `MPI_Allreduce`.

**`MPI_Reduce`**
```c
int MPI_Reduce(void *send_buf, void *recv_buf, int count,
               MPI_Datatype datatype, MPI_Op op, int root, MPI_Comm comm);
```
- Performs a **reduction** (many values → one result) using an operation such as **sum, max, min, product**, then sends the result **only to the root** process.
- Example: each process has a value, `op = MPI_SUM` → all values added, final result goes **only to root**.
- Use when **only one process** needs the final combined output.

**`MPI_Allreduce`**
```c
int MPI_Allreduce(void *send_buf, void *recv_buf, int count,
                  MPI_Datatype datatype, MPI_Op op, MPI_Comm comm);
```
- Same reduction as `MPI_Reduce`, but the **final result is sent to all processes** (no root argument).

| | `MPI_Reduce` | `MPI_Allreduce` |
|---|---|---|
| Result available to | Only the **root** | **All** processes |
| Communication cost | Lower | Higher |
| Use | Centralized result | Distributed result |
| Example | Global sum to rank 0 | Global sum to everyone |

---

## Q6. Explain `MPI_Scatter` and `MPI_Allgather` in detail.

**`MPI_Scatter`**
```c
int MPI_Scatter(void *send_buf, int send_count, MPI_Datatype send_type,
                void *recv_buf, int recv_count, MPI_Datatype recv_type,
                int root, MPI_Comm comm);
```
- Used when **one root process holds a big chunk of data** and wants to **distribute equal parts to all processes**.
- Example: data = {10, 20, 30, 40} → P0 gets 10, P1 gets 20, P2 gets 30, P3 gets 40.

**`MPI_Allgather`**
```c
int MPI_Allgather(void *send_buf, int send_count, MPI_Datatype send_type,
                  void *recv_buf, int recv_count, MPI_Datatype recv_type, MPI_Comm comm);
```
- Each process contributes its piece; all pieces are **gathered and combined into one array that every process receives**. Example: 4 processes each hold one value → every process ends with the full 4-element array.

> Note: the video says gathered "to one single process". That is `MPI_Gather` (to root). **`MPI_Allgather` gives the combined array to ALL processes.**

---

## Q7. Write a code snippet to explain matrix multiplication in MPI.

The video's example is the **serial matrix-vector multiplication**, y = A·x, where A has m rows and n columns.

- Each element of the result: **y_i = a_i0·x_0 + a_i1·x_1 + … + a_i(n−1)·x_(n−1)**
- Pseudocode: outer loop over **rows i**, inner loop over **columns j**, multiply and add to the running sum.

```c
/* Serial: y = A * x, A is m x n */
void Mat_vect_mult(double A[], double x[], double y[], int m, int n) {
    int i, j;
    for (i = 0; i < m; i++) {
        y[i] = 0.0;
        for (j = 0; j < n; j++)
            y[i] += A[i*n + j] * x[j];
    }
}
```
*(The MPI version is in Part B, E4.)*

---

## Q8. What are MPI derived datatypes? Explain how `MPI_Type_create_struct` builds one.

- **Derived datatype:** a datatype built by the programmer to send **complex data that isn't one simple int/float**, e.g. a C struct with several fields:
  ```c
  struct particle { double x, y, z; int id; };
  ```
  This can't be sent as one basic type, so we describe its layout with a derived type.
- **`MPI_Type_create_struct`** defines a derived type for struct-like data: you give the layout (how many blocks, their lengths, displacements and types).

```c
int MPI_Type_create_struct(int count,
        int array_of_blocklengths[],
        MPI_Aint array_of_displacements[],
        MPI_Datatype array_of_types[],
        MPI_Datatype *new_type);
```
- **count:** number of blocks; **blocklengths:** elements in each block; **displacements:** byte offset of each block (relative to the start of the struct); **types:** datatype of each block; **new_type:** the created type.

**Steps / example**
1. Define the C struct.
2. Set **block lengths** for each field.
3. Get addresses with **`MPI_Get_address`** and compute displacements **relative to the start (base address)** of the struct.
4. Create the type with **`MPI_Type_create_struct`**.
5. **`MPI_Type_commit`** the new type.
6. Use it in `MPI_Send` / `MPI_Recv`.
7. **`MPI_Type_free`** when done.

```c
struct particle p;
int blocklens[2] = {3, 1};
MPI_Aint base, disp[2];
MPI_Datatype types[2] = {MPI_DOUBLE, MPI_INT}, particle_type;

MPI_Get_address(&p, &base);
MPI_Get_address(&p.x,  &disp[0]);
MPI_Get_address(&p.id, &disp[1]);
disp[0] -= base;  disp[1] -= base;          // relative to start of struct

MPI_Type_create_struct(2, blocklens, disp, types, &particle_type);
MPI_Type_commit(&particle_type);
/* MPI_Send(&p, 1, particle_type, dest, tag, comm);  // just a comment is enough in exam */
MPI_Type_free(&particle_type);
```
> The video stresses: in the exam, **the main concept is how the derived type is built/used**; show send/receive only as a comment.

---

## Q9. Explain the parallel odd-even transposition sort algorithm in detail.

**Basic idea:** compare each element with its **neighbour** and swap if out of order. With **n elements**, the algorithm runs in **n phases**, alternating **odd** and **even** phases.

- **Even phase:** compare pairs **(0,1), (2,3), (4,5), …**
- **Odd phase:** compare pairs **(1,2), (3,4), (5,6), …**
- Alternating ensures **every neighbouring pair gets a chance to be compared**.
- Suppose n processes P0 … P(n−1), each holding **one array element**: Pi holds A[i].
- In each phase, each compared pair does **compare-exchange**: if `A[k] > A[k+1]`, swap. All pairs in a phase work **in parallel**.
- After **n phases**, the array is **fully sorted** (each element bubbles to its correct position step by step).

**Example** (array 7, 3, 5, 2):

| Phase | Compare | Array after |
|---|---|---|
| Start | | 7 3 5 2 |
| 0 (even) | (7,3), (5,2) → swap both | 3 7 2 5 |
| 1 (odd) | (7,2) → swap | 3 2 7 5 |
| 2 (even) | (3,2), (7,5) → swap both | 2 3 5 7 |
| 3 (odd) | (3,5) ok | **2 3 5 7** |

**Time complexity**
- **Sequential:** O(n²) (each element compared with many others).
- **Parallel** (n processes, one element each): **O(n)**, since in each of the n phases all comparisons happen at once.

---

# PART B – Extras (not in the video)

> Written from standard MPI material. Check against your textbook.

## E1. Dealing with I/O in MPI (syllabus topic, video skips)

**Output**
- **All processes can write to `stdout`**, but the **order of output is non-deterministic**, because no one controls which process prints first. Example: running the hello program with 4 processes may print in different orders each time.
- For ordered output, make **process 0 print everything**: others send their message to 0, which prints in rank order (as in the greeting program, Q2).
- **Debug output:** include the **rank** in every message, and flush output.

**Input**
- **Only process 0 should read `stdin`** (`scanf`), since if all processes read, the behaviour is undefined.
- Process 0 then **distributes the input** to the others with **`MPI_Bcast`** (or send/receive).

```c
void Get_input(int my_rank, int comm_sz, double *a_p, double *b_p, int *n_p) {
    if (my_rank == 0) {
        printf("Enter a, b, and n\n");
        scanf("%lf %lf %d", a_p, b_p, n_p);
    }
    MPI_Bcast(a_p, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);
    MPI_Bcast(b_p, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);
    MPI_Bcast(n_p, 1, MPI_INT,    0, MPI_COMM_WORLD);
}
```

**Files:** only **one process** should access a given file (other than stdin/stdout).

## E2. Performance evaluation of MPI programs (syllabus topic, video skips)

- **Timing:** measure **elapsed (wall-clock) time** using **`MPI_Wtime()`**. Call **`MPI_Barrier`** before starting so all processes start together; each process measures its own time; report the **maximum** across processes using `MPI_Reduce` with `MPI_MAX`. Time only the region of interest; **repeat runs** and report the minimum (or mean).

```c
double local_start, local_finish, local_elapsed, elapsed;
MPI_Barrier(comm);
local_start = MPI_Wtime();
/* code to be timed */
local_finish = MPI_Wtime();
local_elapsed = local_finish - local_start;
MPI_Reduce(&local_elapsed, &elapsed, 1, MPI_DOUBLE, MPI_MAX, 0, comm);
if (my_rank == 0) printf("Elapsed time = %e s\n", elapsed);
```

- **Speedup:** S = T_serial / T_parallel; **Efficiency:** E = S / p.
- **Scalability:** program is **scalable** if efficiency stays constant as p increases while the problem size grows at a corresponding rate. **Strongly scalable:** constant E with fixed problem size; **weakly scalable:** needs problem size to grow with p.
- **Typical observations:** for **small problem sizes**, speedup/efficiency drop as p grows (communication overhead dominates); for **larger problem sizes**, speedup and efficiency are better.
- **Amdahl's law:** S = 1 / [(1 − p) + p/n]; the serial fraction limits speedup.

## E3. Other collective functions

```c
MPI_Bcast(data_p, count, datatype, source_proc, comm);       // one -> all
MPI_Gather(send_buf, send_count, send_type,
           recv_buf, recv_count, recv_type, dest_proc, comm); // all -> one (collect in rank order)
MPI_Barrier(comm);                                           // all wait until everyone arrives
```
- **`MPI_Bcast`:** process `source_proc` sends the same data to all others (e.g. distributing input).
- **`MPI_Gather`:** collects each process's piece into **one** array on the destination process, in rank order. (**Allgather** = Gather + broadcast of result to all.)
- **`MPI_Barrier`:** synchronizes all processes (used before timing).
- **Reduction operators:** `MPI_SUM, MPI_MAX, MPI_MIN, MPI_PROD, MPI_LAND, MPI_LOR`.

## E4. Trapezoidal rule using collectives; MPI matrix-vector multiplication

**Trapezoid with `MPI_Reduce`** (replaces the send/receive loop):
```c
local_integral = Trap(local_a, local_b, local_n, h);
MPI_Reduce(&local_integral, &total_integral, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);
if (my_rank == 0) printf("Integral = %.15e\n", total_integral);
```

**MPI matrix-vector multiplication (block row distribution):** each process owns `local_m = m / comm_sz` rows of A and `local_n = n / comm_sz` entries of x. Because every process needs the **whole** x, gather it first with **`MPI_Allgather`**, then multiply the local rows.
```c
void Mat_vect_mult(double local_A[], double local_x[], double local_y[],
                   int local_m, int n, int local_n, MPI_Comm comm) {
    double *x = malloc(n * sizeof(double));
    MPI_Allgather(local_x, local_n, MPI_DOUBLE, x, local_n, MPI_DOUBLE, comm);
    for (int i = 0; i < local_m; i++) {
        local_y[i] = 0.0;
        for (int j = 0; j < n; j++)
            local_y[i] += local_A[i*n + j] * x[j];
    }
    free(x);
}
```
- Data distribution options: **block**, **cyclic**, **block-cyclic**.

## E5. Point-to-point details

- `MPI_Recv` **blocks** until a matching message arrives. `MPI_Send` may **block or buffer** depending on message size/implementation.
- **Message matching:** a receive matches a send if **communicator, source, tag** (and compatible datatype/size) agree. Wildcards: **`MPI_ANY_SOURCE`**, **`MPI_ANY_TAG`**; the `MPI_Status` object records actual source/tag.
- **Non-overtaking:** messages from the same sender to the same receiver arrive in the order sent.
- **Deadlock risk:** if all processes `MPI_Send` first and then `MPI_Recv`, the program can hang; use **`MPI_Sendrecv`** or reorder calls.

## E6. Parallel odd-even sort with p < n (typical textbook form)

- Each process holds **n/p keys**; first **sort local keys** (e.g. `qsort`).
- Then run **p phases**; in each phase a process **exchanges its whole local list with a partner** (odd or even partner depending on phase and rank), **merges** the two sorted lists, and keeps the **smaller half** (lower-rank process) or **larger half** (higher-rank process).
- Use **`MPI_Sendrecv`** to avoid deadlock.
- After p phases, the keys are globally sorted across processes in rank order.

---

## Likely-question priority
**High:** MPI functions (+ syntax); greeting program; trapezoidal rule (serial + parallel pseudocode); collective vs point-to-point; `MPI_Reduce` vs `MPI_Allreduce`; `MPI_Scatter` / `MPI_Allgather`; derived datatypes; odd-even transposition sort.
**Medium:** matrix(-vector) multiplication; dealing with I/O; performance evaluation.
**Low:** `MPI_Sendrecv`, data distributions.

## Diagrams to practise
- [ ] Trapezoid area under a curve (strips, h, a, b)
- [ ] Reduce vs Allreduce (data flow, root)
- [ ] Scatter and Allgather (4 processes)
- [ ] Odd-even transposition sort phases table
- [ ] 
