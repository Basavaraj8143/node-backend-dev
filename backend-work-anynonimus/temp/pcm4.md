# Parallel Computing – Module 4 Notes (OpenMP)

**Syllabus:** Shared-memory programming with OpenMP: OpenMP pragmas and directives, The trapezoidal rule, Scope of variables, The reduction clause, Loop-carried dependency, Scheduling, Producers and consumers, Caches, cache coherence and false sharing in OpenMP, Tasking, Thread safety.

> **Part A** = notes as per the video transcript. **Part B (Extras)** = my additions for syllabus topics the video skips (loop-carried dependency, producers/consumers details) and extra syntax/examples.
> Caption fixes: "openmpp/MP" = **OpenMP**, "Q's" = **queues**, "DQ/encode/decode" = **dequeue/enqueue**, "logs" = **locks**, "deduction" = **reduction**.

---

# PART A – As per the transcript

## Q1. What is OpenMP? Illustrate with a neat diagram.

- **OpenMP** (Open Multi-Processing) is an **API (Application Programming Interface)** designed for **shared-memory MIMD** systems.
- Many CPUs/cores access the **same shared memory**; OpenMP is the API between the program and the cores/memory that lets threads run in parallel.

```text
 CPU0   CPU1   CPU2   CPU3        (threads)
   └──────┴───┬──────┴──────┘
          OpenMP API
              │
        Shared memory
```

---

## Q2. Explain the usage of pragma with an example program.

- OpenMP **pragmas begin with `#pragma`**; the `#` must appear **at the start of the line**, and the rest of the directive should be **indented consistently** with the code.
- **By default, pragmas are single-line.** If a directive must span multiple lines, **escape the newline with a backslash `\`**.
- Each pragma applies to the **structured block of code** that follows it.

```c
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

void Hello(void);

int main(int argc, char *argv[]) {
    int thread_count = strtol(argv[1], NULL, 10);
#   pragma omp parallel num_threads(thread_count)
    Hello();
    return 0;
}

void Hello(void) {
    int my_rank = omp_get_thread_num();
    int thread_count = omp_get_num_threads();
    printf("Hello from thread %d of %d\n", my_rank, thread_count);
}
```

---

## Q3. Write an OpenMP program to implement the trapezoidal rule.

- Use a **`Trap` function** called inside a **`parallel` directive**.
- In `Trap`, each thread obtains its **rank** and the **total number of threads**, computes the **base length h**, the **number of trapezoids per thread**, its **left and right endpoints**, and its **local contribution**, which it adds to the **shared variable `global_result`**.
- The update of the shared result is enclosed in a **critical section** (`#pragma omp critical`).
- In `main`: declare `global_result`, `a`, `b` (left/right endpoints), `n` (total trapezoids), `thread_count`; then call `Trap` inside the parallel block.

```c
void Trap(double a, double b, int n, double *global_result_p);

int main(int argc, char *argv[]) {
    double global_result = 0.0, a, b;
    int n, thread_count = strtol(argv[1], NULL, 10);
    printf("Enter a, b, and n\n");
    scanf("%lf %lf %d", &a, &b, &n);
#   pragma omp parallel num_threads(thread_count)
    Trap(a, b, n, &global_result);
    printf("Estimate = %.14e\n", global_result);
    return 0;
}

void Trap(double a, double b, int n, double *global_result_p) {
    double h, x, my_result, local_a, local_b;
    int i, local_n;
    int my_rank = omp_get_thread_num();
    int thread_count = omp_get_num_threads();

    h = (b - a) / n;
    local_n = n / thread_count;
    local_a = a + my_rank * local_n * h;
    local_b = local_a + local_n * h;
    my_result = (f(local_a) + f(local_b)) / 2.0;
    for (i = 1; i <= local_n - 1; i++) {
        x = local_a + i * h;
        my_result += f(x);
    }
    my_result = my_result * h;

#   pragma omp critical
    *global_result_p += my_result;
}
```

---

## Q4. What is the scope of a variable in OpenMP? Explain shared and private scope.

- **Scope:** the part of the program where a variable **can be accessed** during parallel execution.
- **Shared scope:** the variable can be accessed by **all threads in the team**.
- **Private scope:** the variable is **unique to each thread**; only that thread can access its own copy.

---

## Q5. Explain the reduction clause in OpenMP.

- A **reduction** combines many values into one result (sum, product, etc.). OpenMP gives each thread its own **private copy** of the reduction variable, then combines the copies into the shared variable at the end.
- **Without reduction:** compute `my_result += local_trap(...)` per thread, then add it to `global_result` inside a critical section.
- **With reduction:** use `global_result` directly (`global_result += local trap`); the separate `my_result` variable and critical section become unnecessary.

```c
global_result = 0.0;
#   pragma omp parallel num_threads(thread_count) \
        reduction(+: global_result)
    global_result += Local_trap(a, b, n);
```
Syntax: `reduction(<operator> : <variable list>)`; operators: `+ * - & | ^ && ||`.

---

## Q6. What is the schedule clause? Explain the four types.

- In a parallel `for`, OpenMP must decide **how loop iterations are divided among threads**. The **`schedule` clause** tells OpenMP how to assign **chunks of iterations** to threads. (Example: 10 iterations on 5 threads → each thread gets 2.)

Syntax: `schedule(type [, chunksize])`

| Type | Meaning |
|---|---|
| **static** | Iterations divided **evenly before execution starts**; each thread gets a **fixed chunk**. Chunk size optional. Example: `#pragma omp parallel for schedule(static, 4)` |
| **dynamic** | A thread that **finishes its chunk grabs the next chunk**. Good when iterations have unequal work. |
| **guided** | **Chunk size starts large and decreases** as the program runs. |
| **auto** | The **compiler/runtime decides** the best strategy (static, dynamic or guided). |

---

## Q7. Explain sending and receiving messages using queues.

**Sending (enqueue)**
- With message-passing queues, **enqueuing becomes a critical section**: the queue keeps a **rear pointer** to add new messages efficiently. If several threads enqueue at the same time, the **rear pointer may be corrupted** (two threads writing to the same position).
- So the enqueue is protected: pick a **random destination thread**, then use **`#pragma omp critical`** to add the message to the destination's queue. Only one thread at a time gets access; the rest wait.

**Receiving (dequeue)**
- **Each thread has its own queue**; **only the owner thread dequeues** from it, so conflicts are minimal by default.
- **Multiple threads may enqueue** to a queue, but only the owner dequeues.
- Queue size = **enqueued − dequeued** (track the two counts separately).
- Because only the owner updates the dequeue side, while many threads can update the enqueue side, the two operations need different synchronization.

---

## Q8. Explain atomic directive, critical directive and locks.

- **`atomic`:** protects a **single simple update** (assignment/increment such as `x++`, `x += y`). **Fast**, ideal for simple updates.
- **`critical`:** simple and easy to use. **Unnamed critical sections** are treated as **one composite section**: only **one thread** executes *any* unnamed critical section at a time.
- **Named critical sections:** `#pragma omp critical(name)`: **different named sections can execute concurrently**; only the same-named ones exclude each other.
- **Locks:** give **fine-grain control** of mutual exclusion. If one thread holds the lock on a resource, no other thread can edit it until it is released; ensures safe concurrency and no overwriting.

---

## Q9. What is cache? Explain the cache coherence problem with an example.

- **Cache:** a small, fast memory between the processor and main memory. Fetching from main memory is slow, so **frequently accessed data is stored in the cache** to speed up access.
- **Cache coherence problem:** each core has its **own cache**. If two or more processes work on the same shared data and one **updates it in its cache**, the other core may still hold the **old (stale) copy**; they see inconsistent values.
- **Example:** `x` is shared, initially **2**.

| Time | Core 0 | Core 1 |
|---|---|---|
| 0 | `y0 = x;` → 2 | `y1 = 3 * x;` → 6 |
| 1 | `x = 7;` | (other statements) |
| 2 | | `z1 = 4 * x;` |

  If Core 1 sees the updated x (7), z1 = **28**; if it uses its stale cached x (2), z1 = **8**. Two different answers = cache coherence problem.

---

## Q10. Explain matrix-vector multiplication using OpenMP.

- y_i = a_i0·x_0 + a_i1·x_1 + … + a_i(n−1)·x_(n−1) for each row i.
- **Serial:** two nested loops: outer over rows, inner for the sum.
- **Parallelization:** the iterations of the **outer loop are independent** (A and x are only **read**; each iteration writes a different y[i]), so we **parallelize the outer loop**.

```c
void Omp_mat_vect(double A[], double x[], double y[], int m, int n, int thread_count) {
    int i, j;
#   pragma omp parallel for num_threads(thread_count) \
        default(none) private(i, j) shared(A, x, y, m, n)
    for (i = 0; i < m; i++) {
        y[i] = 0.0;
        for (j = 0; j < n; j++)
            y[i] += A[i*n + j] * x[j];
    }
}
```
Rows are processed simultaneously by different threads, so execution time drops.

---

## Q11. Explain false sharing with an example.

- A **cache line** holds several neighbouring variables. **Cache coherence is maintained at the cache-line level**: if one core modifies any variable in a line, **all other copies of that line are invalidated**, **even if the other cores use different variables** in the same line. This is **false sharing**.
- With more elements per line (e.g. 4 or 8), updating one forces others on the line to be reloaded.
- *(Example in Part B, E5.)*

---

## Q12. Explain tasking and thread safety in OpenMP.

### Tasking
- **Task:** an **independent unit of work** that can be executed by **any available thread** in the parallel region. It contains a **block of code plus its data environment**.
- Created with **`#pragma omp task`**. A thread that meets a task construct **does not necessarily run it immediately**; the task is **placed in a task pool**, and **any thread in the team may execute it later**.
- Allows **dynamic scheduling** of irregular/recursive workloads. **Use cases:** divide-and-conquer, recursive and non-uniform/unpredictable workloads.
- To control execution order use clauses such as **`depend`**, **`final`**, **`if`**, and **`taskwait`**.

### Thread safety
Constructs for thread safety:
- **`critical`:** only one thread executes at a time.
- **`atomic`:** one light-weight read-modify-write (e.g. `counter++`).
- **Locks:** once locked, others cannot access it until it is released (`omp_set_lock` / `omp_unset_lock`).
- **`reduction`:** threads update a shared variable safely using **private copies**.
- **Data-sharing attributes:** `private`, `firstprivate`, `lastprivate`.

**Thread safety in tasking:** tasks may run in **any order**, and the final answer can differ if the order changes (e.g. (1+2)×3 ≠ (1×2)+3). The **`depend` clause** preserves ordering (task A before task B).

**Summary:** tasking creates independent units of work in a task pool, executed by any thread; order is controlled with `task`, `taskwait` and `depend`. Thread safety (critical, atomic, locks, reduction, private clauses) **prevents race conditions** by ensuring only one thread accesses shared data at a time; essential whenever threads share common variables.

---

# PART B – Extras (not in the video)

> Written from standard OpenMP material. Check against your textbook.

## E1. OpenMP basics (supports Q1 and Q2)

- **Fork-join model:** the **master thread** runs serially; at `#pragma omp parallel` it **forks a team** of threads; at the end of the block there is an **implicit barrier** and threads **join**.
- Header `#include <omp.h>`. Compile: `gcc -g -Wall -fopenmp -o omp_hello omp_hello.c`. Run: `./omp_hello 4`.
- Directive format: `# pragma omp <directive-name> [clauses]`.
- Key functions: `omp_get_thread_num()`, `omp_get_num_threads()`, `omp_set_num_threads()`.
- Clause `num_threads(n)` sets the team size.
- **`parallel for`:** forks a team and divides the loop iterations among threads; the **loop variable is private by default**. The loop must be in **canonical form** (`for (i = start; i < end; i++)`-style); `while` loops and loops with `break` cannot be parallelized this way.

```c
#pragma omp parallel for num_threads(thread_count) reduction(+: sum)
for (i = 0; i < n; i++)
    sum += f(a + i * h);
```

## E2. Scope of variables: extras (adds to Q4)

- Variables **declared before** the parallel block: **shared** by default. Variables **declared inside** the block (or in functions called from it): **private**.
- **`private(x)`:** each thread gets an uninitialised private copy. **`firstprivate(x)`:** private copy **initialised with the value before the block**. **`lastprivate(x)`:** value from the **last iteration** is copied out.
- **`default(none)`:** forces you to state the scope of every variable explicitly (avoids mistakes).

## E3. Loop-carried dependency (syllabus topic, video skips)

- A **loop-carried dependence** exists when an iteration **depends on a value computed in an earlier iteration**, so the iterations **cannot safely run in parallel**. OpenMP does **not check** for this; the programmer must.

```c
// Fibonacci: iteration i needs results of i-1 and i-2  -> loop-carried dependence
fibo[0] = fibo[1] = 1;
for (i = 2; i < n; i++)
    fibo[i] = fibo[i-1] + fibo[i-2];     // cannot parallelize with parallel for
```
- **Another example (estimating π):** `factor = -factor` carries a value across iterations. Fix by **removing the dependence**: compute the factor from the loop index and make it **private**:
```c
#pragma omp parallel for num_threads(t) reduction(+: sum) private(factor)
for (k = 0; k < n; k++) {
    factor = (k % 2 == 0) ? 1.0 : -1.0;   // no dependence on previous iteration
    sum += factor / (2 * k + 1);
}
pi = 4.0 * sum;
```
- **Rule:** before using `parallel for`, check that no iteration reads data written by another iteration. Dependences are removed by **restructuring** the loop (compute from the index), using **private** variables, or using **reduction**.

## E4. Producers and consumers (syllabus topic; adds to Q7)

- **Producer-consumer / message-passing queue:** each thread acts as both **producer** (sends messages = enqueues in other threads' queues) and **consumer** (receives = dequeues from its own queue).
- **Send:**
```c
mesg = random();
dest = random() % thread_count;
#pragma omp critical
Enqueue(queue, dest, my_rank, mesg);
```
- **Receive (`Try_receive`):** `queue_size = enqueued - dequeued; if (queue_size == 0) return; else if (queue_size == 1) { #pragma omp critical Dequeue(...); } else Dequeue(...);`  (with size ≥ 2, enqueuers add at the rear while the owner dequeues from the front, so no conflict).
- **Termination detection (`Done`):** a thread may finish only when its **queue is empty and all threads have finished sending**: `queue_size == 0 && done_sending == thread_count`. Each thread increments `done_sending` with **`#pragma omp atomic`** when it has sent all its messages.
- **Barrier:** `#pragma omp barrier` ensures all queues are created/initialised before any thread starts sending.

## E5. False sharing: example and fix (adds to Q11)

- **Example:** in matrix-vector multiplication with a **very short, fat result vector** (e.g. 8 rows), `y[0..7]` (8 doubles = one 64-byte cache line) are updated by 8 different threads. Each write to `y[i]` **invalidates the whole line** in the other cores' caches, so performance is poor even though threads write *different* elements.
- **Effects:** cache misses, extra memory traffic, lower efficiency, unpredictable performance.
- **Fixes:** accumulate into a **local (private) variable** and write `y[i]` once at the end; **pad** shared data so each thread's variable sits on a separate cache line; use private copies/reduction.
- **Cache-related performance note:** access matrices **row by row** (C stores row-major) so consecutive accesses are in the same cache line.

## E6. Locks and other synchronization syntax (adds to Q8)

```c
omp_lock_t lock;
omp_init_lock(&lock);
omp_set_lock(&lock);     // acquire (blocks if held)
/* critical work */
omp_unset_lock(&lock);   // release
omp_destroy_lock(&lock);
```
- `atomic` form: `#pragma omp atomic` then `x <op>= <expression>;` or `x++`, `++x`, `x--`, `--x`.
- **`barrier`:** all threads wait at this point. **`single`:** block executed by only one thread. **`master`:** only the master thread.
- Don't protect the **same variable** with both `critical` and `atomic`: they do **not** exclude each other.
- **Which to use:** `atomic` (fastest, simple updates) → `critical` (any block) → locks (fine-grained, per-object).

## E7. Tasking example and thread-safe functions (adds to Q12)

```c
int fib(int n) {
    if (n < 2) return n;
    int x, y;
#   pragma omp task shared(x)
    x = fib(n - 1);
#   pragma omp task shared(y)
    y = fib(n - 2);
#   pragma omp taskwait           // wait for both child tasks
    return x + y;
}
// main:  #pragma omp parallel  /  #pragma omp single  /  fib(30);
```
- Tasks are generated inside a parallel region by **one thread (`single`)**; the whole team executes them from the task pool.
- **`depend`:** `#pragma omp task depend(out: a)` ... `#pragma omp task depend(in: a)` enforces order.
- **Thread-safe function:** can be called by multiple threads simultaneously without problems. **Not thread-safe:** functions using **static/global state**, e.g. **`strtok`** (use **`strtok_r`**), `rand` (use `rand_r`).

---

## Likely-question priority
**High:** OpenMP + diagram; pragma usage; trapezoidal rule program; scope (shared/private); reduction clause; schedule types; critical vs atomic vs locks; false sharing; matrix-vector multiplication; tasking and thread safety.
**Medium:** message queues (send/receive); cache coherence example; loop-carried dependency.
**Low:** producers/consumers termination detail, thread-safe library functions.

## Diagrams to practise
- [ ] OpenMP shared-memory architecture (CPUs → API → shared memory)
- [ ] Fork-join model
- [ ] Cache line with false sharing (two cores, one line)
- [ ] Task pool (tasks created → pool → executed by any thread)

