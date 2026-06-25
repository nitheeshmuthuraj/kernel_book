# Chapter 4: Process Scheduling — Complete Study Notes
## Linux Kernel Development (Robert Love)

---

# SECTION 1: CHAPTER SNAPSHOT

## Compact Overview Table

| Field | Detail |
|---|---|
| **Chapter Name** | Process Scheduling |
| **Primary Subsystem / Theme** | CPU Scheduler — Completely Fair Scheduler (CFS) |
| **Why This Chapter Matters** | The scheduler is the core policy engine of any OS. Understanding CFS's fair-share model, vruntime, red-black trees, preemption, and sleep/wake mechanics is mandatory for kernel work and virtually guaranteed in interviews. |
| **Prerequisites** | Chapter 3 (Process Management, task_struct, process states, fork()), Chapter 6 (Red-Black Trees), Chapter 9 (Locking/Preemption), Chapter 11 (Timer ticks) |
| **Most Interview-Relevant Topics** | CFS vs O(1), vruntime, rbtree process selection, preempt_count, kernel preemption, wait queues, SCHED_FIFO vs SCHED_RR, nice values, processor affinity |

### Top 10 Kernel Terms

| # | Term | One-Line Definition |
|---|---|---|
| 1 | **vruntime** | Virtual runtime: actual CPU time weighted by load — CFS key metric |
| 2 | **Targeted Latency** | CFS scheduling period — total time window within which all tasks must run once |
| 3 | **Minimum Granularity** | Floor on per-task timeslice (default 1ms) — prevents infinite context switches |
| 4 | **preempt_count** | Per-task counter; nonzero = kernel cannot be preempted |
| 5 | **need_resched** | Per-task flag signaling scheduler should be invoked ASAP |
| 6 | **Scheduler Class** | Pluggable scheduling algorithm (CFS, RT, Idle) — enables modular policy |
| 7 | **Wait Queue** | Kernel list of sleeping tasks awaiting an event; wake_queue_head_t |
| 8 | **Timeslice** | Duration a process runs before preemption (CFS uses proportions, not fixed slices) |
| 9 | **rb_leftmost** | Cached pointer to leftmost rbtree node = next task CFS will run |
| 10 | **cpus_allowed** | Bitmask in task_struct encoding hard CPU affinity |

### Top APIs / Structs / Files

| Category | Name | Purpose |
|---|---|---|
| Struct | `struct sched_entity` | Embeds in task_struct; tracks vruntime, load weight, rbtree node |
| Struct | `struct cfs_rq` | Per-CPU CFS runqueue; holds rbtree root, rb_leftmost, min_vruntime |
| Struct | `struct rq` | Top-level per-CPU runqueue; contains cfs_rq, rt_rq |
| Function | `schedule()` | Main scheduler entry point — kernel/sched.c |
| Function | `pick_next_task()` | Iterates scheduler classes; returns next task to run |
| Function | `update_curr()` | Updates vruntime of currently running task — kernel/sched_fair.c |
| Function | `enqueue_entity()` | Adds task to CFS rbtree when it becomes runnable |
| Function | `dequeue_entity()` | Removes task from CFS rbtree when it blocks/exits |
| Function | `context_switch()` | Switches MM and CPU register state between tasks |
| Function | `try_to_wake_up()` | Wakes a sleeping task, sets TASK_RUNNING, enqueues to rbtree |
| Macro | `DEFINE_WAIT()` | Declares a wait queue entry on the stack |
| Function | `prepare_to_wait()` | Sets task state to TASK_INTERRUPTIBLE/UNINTERRUPTIBLE, adds to waitq |
| Function | `finish_wait()` | Sets task TASK_RUNNING, removes from wait queue |
| File | `kernel/sched.c` | Core scheduler: schedule(), context_switch(), runqueue management |
| File | `kernel/sched_fair.c` | CFS implementation: vruntime, rbtree, enqueue/dequeue |
| File | `kernel/sched_rt.c` | Real-time scheduling: SCHED_FIFO, SCHED_RR |
| File | `<linux/sched.h>` | task_struct, sched_entity, scheduling flags/macros |
| File | `<asm/mmu_context.h>` | switch_mm() declaration |
| File | `<asm/system.h>` | switch_to() declaration |

---

# SECTION 2: CHAPTER SUMMARY

## 2.1 Multitasking and Preemption

**What is it?** Multitasking is the OS's ability to interleave execution of multiple processes. Two models: cooperative (process yields voluntarily) and preemptive (kernel forcibly reclaims CPU).

**Why does it exist?** A single CPU must serve many processes. Without preemption, a hung/greedy process can monopolize or crash the system.

**Where is it used?** Linux (and all modern Unix variants) is preemptive. Cooperative multitasking was used by early Windows (3.1) and Mac OS 9.

**What breaks if misunderstood?** Assuming user-space code can run indefinitely, or that the kernel will never interrupt a running task without explicit yield.

**Interview angle:** "What is the difference between cooperative and preemptive multitasking? Which does Linux use and why?"

---

## 2.2 I/O-Bound vs Processor-Bound Processes

**What is it?** I/O-bound processes spend most time waiting on external resources (keyboard, disk, network). Processor-bound processes spend most time executing instructions.

**Why does it exist?** The distinction drives scheduling policy. I/O-bound tasks need low latency (quick response when they wake), not long CPU time. CPU-bound tasks need throughput, not low latency.

**Linux policy:** Favors I/O-bound processes by allowing them to preempt CPU-bound processes when they wake (because they have run less and thus have a lower vruntime).

**What breaks if misunderstood?** Assuming all processes are equal — an interactive terminal emulator and a kernel compile job have fundamentally different needs.

---

## 2.3 Process Priority: Nice Values and Real-Time Priority

**What is it?**
- Nice values: -20 (highest priority) to +19 (lowest priority), default 0. Control proportion of CPU time under CFS.
- Real-time priority: 0–99, higher = higher priority. Static — kernel never dynamically adjusts.

**Why does it exist?** Allows users and the system to express relative importance of processes.

**Critical distinction:** In Linux/CFS, nice values control proportion of processor time (geometric weighting), not absolute timeslice. In other Unix systems (and the old O(1) scheduler), they map to absolute timeslices.

**What breaks if misunderstood?** Thinking that nice(-20) gives a process a longer timeslice in CFS — it gives it a larger *share* of whatever the current load-based timeslice happens to be.

---

## 2.4 Timeslice and CFS's Targeted Latency

**What is it?** Traditional timeslice = fixed duration assigned to a process. CFS does NOT use fixed timeslices. Instead it uses "targeted latency" — a scheduling period during which every runnable process gets to run at least once.

**Targeted latency (default 20ms):** With 4 tasks at equal priority, each gets 5ms. With 20 tasks, each gets 1ms. The minimum granularity (default 1ms) prevents the per-task slice from going below 1ms.

**What breaks if misunderstood?** Saying "CFS uses timeslices" in an interview — it uses proportions. The "slice" is a derived quantity, not an assigned one.

---

## 2.5 The O(1) Scheduler (Historical Context)

**What is it?** Introduced in Linux 2.5. Per-CPU runqueues, constant-time O(1) timeslice calculation using two priority arrays (active/expired). Fast, scalable.

**Why replaced?** Pathological latency for interactive processes. Priority boost heuristics for interactive detection were complex and imperfect. Good for server workloads, poor for desktop.

**What replaced it?** CFS in kernel 2.6.23, inspired by Rotating Staircase Deadline Scheduler's concept of fair scheduling from queuing theory.

---

## 2.6 CFS — Completely Fair Scheduler

**What is it?** The default scheduler for SCHED_NORMAL processes since kernel 2.6.23. Models an ideal "perfectly multitasking processor" where every process gets exactly 1/n of CPU time simultaneously.

**Core idea:** Track how much CPU time each process has received (vruntime). Always run the process with the least vruntime. Use a red-black tree ordered by vruntime for O(log N) insertion/deletion and O(1) minimum retrieval (via cached rb_leftmost).

**Why does it exist?** Solves four pathological problems with Unix priority-based timeslice schedulers: non-geometric nice mappings, timer-tick granularity, relative nice value inconsistency, and interactive priority boost gaming.

**What breaks if misunderstood?** Treating CFS as a round-robin scheduler. It is not — it is a continuously rebalancing fair-share scheduler.

---

## 2.7 Virtual Runtime (vruntime)

**What is it?** The vruntime of a process is its actual CPU execution time normalized by the number of runnable processes (and weighted by nice value).

**Core rule:** CFS always picks the process with the smallest vruntime to run next.

**Units:** Nanoseconds (decoupled from timer tick).

**What breaks if misunderstood?** Thinking vruntime is wall-clock time. It is weighted/normalized time. A high-priority process accumulates vruntime more slowly (because calc_delta_fair() divides by load weight).

---

## 2.8 Scheduler Classes

**What is it?** Modular pluggable scheduling framework. Each class (fair, rt, idle) has a priority. schedule()/pick_next_task() iterates classes in priority order and asks each for its next runnable task.

**Class priority order:** RT > Fair (CFS) > Idle

**Files:** RT in kernel/sched_rt.c, CFS in kernel/sched_fair.c, base in kernel/sched.c.

---

## 2.9 Sleeping and Waking — Wait Queues

**What is it?** Sleeping tasks are in TASK_INTERRUPTIBLE or TASK_UNINTERRUPTIBLE state. They sit on wait queues. A wait queue is a list of processes waiting for a specific event. When the event occurs, wake_up() is called on the queue.

**Correct pattern (avoids races):**
1. DEFINE_WAIT() — declare wait entry
2. add_wait_queue() — add to queue
3. Loop: prepare_to_wait() → check condition → schedule()
4. finish_wait() — remove from queue, set TASK_RUNNING

**Spurious wakeups:** A task can wake up without the condition being true (e.g., signal delivery). Always wrap sleep in a while loop checking the condition.

**What breaks if misunderstood?** Using the simple (now removed) sleep interfaces that have TOCTOU races. Going to sleep *before* checking the condition may cause indefinite sleep if the event already occurred.

---

## 2.10 Preemption and Context Switching

**What is it?** Context switching = switching from one task to another. context_switch() calls switch_mm() (change memory mapping) and switch_to() (save/restore CPU registers/stack).

**need_resched flag:** Per-task bit in thread_info. Set by scheduler_tick() (tick-based preemption) or try_to_wake_up() (higher priority task woke). Kernel checks this flag at safe preemption points.

**User preemption:** On return from system call or interrupt handler to user-space, if need_resched is set, schedule() is called.

**Kernel preemption:** Linux 2.6+ is a fully preemptive kernel. A task running in kernel space can be preempted if preempt_count == 0 (no locks held). preempt_count increments on lock acquire, decrements on release.

---

## 2.11 Real-Time Scheduling: SCHED_FIFO and SCHED_RR

**SCHED_FIFO:** No timeslice. Runs until it blocks or yields. Only a higher-priority RT task can preempt. Same-priority SCHED_FIFO tasks run round-robin only when they explicitly yield.

**SCHED_RR:** Like SCHED_FIFO but with a fixed timeslice. When timeslice exhausted, same-priority RT tasks rotate. Higher-priority tasks still preempt immediately.

**Static priorities:** RT task priorities never change dynamically. Priorities 0–99 (MAX_RT_PRIO-1). Normal tasks use 100–139 (maps to nice -20 to +19).

**Soft real-time:** Linux provides best-effort, not guaranteed, deadline scheduling.

---

# SECTION 3: MEMORY MAP

```
Chapter 4: Process Scheduling
|
+-- POLICY
|   +-- Multitasking
|   |   +-- Cooperative (process yields voluntarily)  [OLD/BAD]
|   |   +-- Preemptive  (kernel forcibly reclaims)    [LINUX]
|   |
|   +-- Process Classification
|   |   +-- I/O-Bound    (short runs, frequent sleep, needs low latency)
|   |   +-- CPU-Bound    (long runs, rare sleep, needs throughput)
|   |
|   +-- Priority
|   |   +-- Nice Values  (-20 to +19, default 0, affects CFS weight/proportion)
|   |   +-- RT Priority  (0 to 99, higher = more priority, static)
|   |
|   +-- Timeslice
|       +-- Traditional: fixed absolute value (maps nice -> ms)
|       +-- CFS: proportion of CPU (targeted latency / nr_running)
|           +-- Targeted Latency (20ms default)
|           +-- Minimum Granularity (1ms floor)
|
+-- ALGORITHM EVOLUTION
|   +-- Pre-2.5: Simple, O(n) — poor scalability
|   +-- 2.5: O(1) Scheduler — constant time, poor interactive latency
|   +-- 2.6.23+: CFS — fair share, vruntime, rbtree
|
+-- SCHEDULER CLASSES (modular, priority-ordered)
|   +-- RT Class  (kernel/sched_rt.c)   -- highest priority
|   |   +-- SCHED_FIFO  (no timeslice)
|   |   +-- SCHED_RR    (timeslice)
|   +-- Fair Class (kernel/sched_fair.c) -- CFS, SCHED_NORMAL
|   +-- Idle Class                       -- lowest priority
|
+-- CFS IMPLEMENTATION (kernel/sched_fair.c)
|   +-- Time Accounting
|   |   +-- struct sched_entity (embedded in task_struct as .se)
|   |   |   +-- vruntime (nanoseconds, weighted by load)
|   |   |   +-- sum_exec_runtime
|   |   |   +-- load (struct load_weight)
|   |   |   +-- run_node (struct rb_node)
|   |   +-- update_curr() -> __update_curr() -> calc_delta_fair()
|   |       +-- updates vruntime each tick / on enqueue / dequeue
|   |
|   +-- Process Selection (rbtree)
|   |   +-- cfs_rq->tasks_timeline (rb_root)
|   |   +-- cfs_rq->rb_leftmost (cached min-vruntime node)
|   |   +-- __pick_next_entity() -- O(1) via rb_leftmost cache
|   |   +-- enqueue_entity() / __enqueue_entity() -- O(log N)
|   |   +-- dequeue_entity() / __dequeue_entity() -- O(log N)
|   |
|   +-- Scheduler Entry Point
|       +-- schedule()   (kernel/sched.c)
|       +-- pick_next_task()  -- iterates scheduler classes
|           +-- Optimization: if all tasks are CFS, call fair class directly
|
+-- SLEEPING & WAKING
|   +-- States: TASK_INTERRUPTIBLE / TASK_UNINTERRUPTIBLE
|   +-- Wait Queue (wait_queue_head_t)
|   |   +-- DECLARE_WAITQUEUE() / init_waitqueue_head()
|   |   +-- DEFINE_WAIT()
|   |   +-- add_wait_queue()
|   |   +-- prepare_to_wait()
|   |   +-- finish_wait()
|   +-- Waking: wake_up() -> try_to_wake_up() -> enqueue_task() + need_resched
|   +-- Spurious wakeups: always check condition in a loop
|
+-- PREEMPTION & CONTEXT SWITCHING
|   +-- context_switch()
|   |   +-- switch_mm()   (change page tables / MM)
|   |   +-- switch_to()   (save/restore registers, stack)
|   +-- need_resched flag (bit in thread_info)
|   |   +-- Set by: scheduler_tick(), try_to_wake_up()
|   |   +-- Checked: on return to user-space, on return from interrupt
|   +-- User Preemption
|   |   +-- On return from syscall to user-space
|   |   +-- On return from interrupt to user-space
|   +-- Kernel Preemption (added in 2.6)
|       +-- preempt_count in thread_info (0 = preemptible)
|       +-- Explicit: task calls schedule() or blocks
|       +-- Implicit: interrupt return to kernel-space (if preempt_count==0)
|
+-- SYSTEM CALLS
    +-- nice()
    +-- sched_setscheduler() / sched_getscheduler()
    +-- sched_setparam() / sched_getparam()
    +-- sched_get_priority_max() / sched_get_priority_min()
    +-- sched_rr_get_interval()
    +-- sched_setaffinity() / sched_getaffinity()  (cpus_allowed bitmask)
    +-- sched_yield()
```

---

# SECTION 4: MENTAL MODELS

## 4.1 CFS as a "Debt Ledger"

**Analogy:** Imagine every process has a bank account of "owed CPU time." vruntime is how much each process has already consumed. CFS always pays out next to whoever has consumed the least — the most indebted process.

**What corresponds to what:**
- Bank account balance = vruntime
- Paying out = running the process (incrementing vruntime)
- "Who owes us the most" = process with smallest vruntime
- Interest rate (nice value) = load weight modifier (lower nice = slower vruntime growth = preferential treatment)

**Where analogy helps:** Understanding why an I/O-bound process (which rarely uses its "balance") gets to run immediately on wakeup — it has a small vruntime because it barely spent any time running.

**Where analogy breaks down:** The ledger is per-CFS-runqueue (per CPU), not global. Processes migrating between CPUs need vruntime normalization (relative to min_vruntime).

---

## 4.2 rbtree as a "Priority Queue for Fairness"

**Analogy:** The CFS runqueue is a sorted queue at a bank. Customers (processes) are sorted by how long they've already waited (their vruntime). The teller (CPU) always serves the person who has waited longest (smallest vruntime = leftmost node).

**Where analogy helps:** Understanding O(log N) insertion/deletion and O(1) selection via the leftmost cache.

**Where it breaks down:** The "queue" is rebalanced as people arrive/leave; it's not a simple FIFO.

---

## 4.3 preempt_count as a "Re-entrancy Lock Counter"

**Analogy:** preempt_count is like a semaphore tracking how many "non-reentrant" regions the kernel is inside. Every spin_lock/mutex_lock/disable_irq increments it; every unlock/enable decrements it. The kernel is safe to preempt only when the counter is at zero (no one is inside a protected section).

**Where analogy helps:** Understanding why nested locking doesn't "double-enable" preemption.

**Where it breaks down:** preempt_count also encodes IRQ disable state and softirq disable state in different bit fields — it's not just a lock counter.

---

## 4.4 Wait Queue as "Event Subscription"

**Analogy:** Wait queues are like event listeners. A task subscribes to an event (add_wait_queue()), suspends execution, and is notified (wake_up()) when the publisher fires. The condition check inside the loop is like deduplication — filter out spurious notifications.

**Where analogy helps:** Understanding the race condition if you don't check the condition *before* subscribing, and why the loop pattern is required.

**Where it breaks down:** Unlike observer pattern, the subscriber (task) does not hold a reference to the event source — it relies on the publisher knowing which queue to wake.

---

## 4.5 Scheduler Classes as "Policy Plugins"

**Analogy:** The scheduler is a plugin host. Each plugin (scheduler class) handles a specific type of task. The host asks each plugin in priority order: "Do you have a task to run?" The first plugin that answers "yes" wins.

**Where analogy helps:** Understanding why real-time tasks always beat normal tasks: the RT plugin is always queried first.

**Where it breaks down:** Plugins share per-CPU runqueues (struct rq contains both cfs_rq and rt_rq as members).

---

# SECTION 5: FIRST-PRINCIPLES EXPLANATION

## 5.1 Why CFS Exists (Root Cause Analysis)

**Problem being solved:** Traditional Unix schedulers assign absolute timeslices to nice values. This creates four pathologies:

1. **Non-geometric nice effect:** The same delta in nice value has wildly different effects depending on absolute nice level (nice 18 vs 19 is a 2x difference; nice 0 vs 1 is a ~5% difference). This makes relative nice tuning unpredictable.

2. **Timer-tick granularity coupling:** Timeslices must be multiples of the timer tick (1ms to 10ms). Minimum timeslice = one timer tick. This creates a hard floor on scheduling granularity that varies with HZ configuration.

3. **Low-priority process switching too fast:** Two processes at nice +19 (5ms each) context switch every 10ms total, whereas two processes at nice 0 (100ms each) switch every 200ms. The low-priority processes pay a higher overhead tax.

4. **Interactive priority gaming:** Giving freshly woken tasks a priority boost (to improve latency) can be gamed by processes that sleep briefly to reset their priority.

**CFS solution:** Replace absolute timeslice assignment with proportion-based assignment. Use vruntime to track consumption. Use geometric (multiplicative) nice weights rather than additive timeslice deltas. Decouple scheduling granularity from timer tick by working in nanoseconds.

**Trade-off:** CFS is not perfectly fair — when nr_running is large enough that per-task share falls below minimum granularity (1ms), fairness breaks. Design explicitly accepts this.

**What would happen without it:** Interactive applications on multi-process desktops would have poor response time. The O(1) scheduler's heuristics for detecting "interactive" processes were fragile and gameable.

---

## 5.2 Why vruntime Normalization Matters

**Problem:** When a process is dequeued (sleeps) and later requeued (wakes), its vruntime may be far behind the current min_vruntime of the runqueue (because it was asleep while others accumulated vruntime). If CFS naively uses the stored vruntime, the waking task would be the leftmost node for an unfairly long time, starving other tasks.

**Solution:** On dequeue (sleep), subtract min_vruntime from vruntime (normalize to 0-relative). On enqueue (wakeup), add the current min_vruntime back. This gives the waking task a "fresh start" close to the current front of the queue, but still slightly behind (so it gets to run soon), without getting an unfairly large backlog of owed time.

**Constraint:** This normalization is skipped for migration (ENQUEUE_MIGRATE flag) because the migrated task's vruntime is already relative to the source CPU's min_vruntime.

---

## 5.3 Why preempt_count Must Be Per-Task

**Problem:** In an SMP system, different CPUs run different tasks. A global preemption flag would create contention and would not correctly represent whether *this* CPU's *current* task holds locks.

**Solution:** preempt_count is per-task (in thread_info, which is at a fixed offset from the kernel stack). Accessing it is cheap because `current` is cached and the kernel stack is always hot in cache.

**Alternative:** A global preemption lock would serialize all preemption decisions across all CPUs — unacceptable for scalability.

---

## 5.4 Why the Wait Queue Pattern Uses a Loop

**Race condition without the loop:**
```
Thread A: check condition (false)
                                Thread B: sets condition, calls wake_up() (nobody is sleeping yet)
Thread A: go to sleep [STUCK FOREVER]
```

**CFS solution:** The prepare_to_wait() call sets the task state to TASK_INTERRUPTIBLE *before* the condition check in the loop. Because:
1. State is set first (task is "logically sleeping")
2. Condition is checked
3. If condition is true, loop exits before schedule() is called

If wake_up() fires between state-set and schedule(), try_to_wake_up() will set the task back to TASK_RUNNING, and schedule() will immediately return (or not be called at all because the loop will have exited).

---

# SECTION 6: DEEP DIVE BY MAJOR CONCEPT

## 6.1 Completely Fair Scheduler (CFS)

### A. What it is
CFS is the default Linux process scheduler for SCHED_NORMAL tasks (since kernel 2.6.23). It models an ideal perfectly multitasking processor where each of n tasks gets exactly 1/n of CPU time. It approximates this by always running the task with the smallest vruntime.

### B. Why it exists
Replaces the O(1) scheduler, which had poor interactive performance due to complex/broken heuristics for priority boosting of interactive tasks.

### C. Core Mechanism (Step-by-Step)
1. Each runnable task has a `sched_entity` with a `vruntime` (nanoseconds, weighted by load).
2. All runnable tasks are stored in an rbtree ordered by vruntime. Leftmost node = smallest vruntime = next task to run.
3. On each timer tick, `update_curr()` increments the running task's vruntime by elapsed time weighted by load.
4. If the current task's vruntime exceeds the leftmost node's vruntime by more than one minimum granularity, `need_resched` is set.
5. At the next safe preemption point, `schedule()` is called, which calls `pick_next_task()`, which calls `__pick_next_entity()` (returns rb_leftmost).
6. Context switch occurs via `context_switch()`.

### D. Important APIs / Structs / Macros

```c
// sched_entity (embedded in task_struct as .se)
struct sched_entity {
    struct load_weight  load;           // weight based on nice value
    struct rb_node      run_node;       // rbtree node (key = vruntime)
    unsigned int        on_rq;          // currently on runqueue?
    u64                 exec_start;     // time of last update_curr() call
    u64                 sum_exec_runtime; // total CPU time consumed
    u64                 vruntime;       // THE KEY METRIC — weighted runtime
    u64                 prev_sum_exec_runtime; // used for preemption check
};

// Key functions:
update_curr(struct cfs_rq *cfs_rq)
    // Called periodically and on enqueue/dequeue
    // Computes delta_exec = now - exec_start
    // Calls __update_curr() which calls calc_delta_fair() to weight delta
    // Increments curr->vruntime

__pick_next_entity(struct cfs_rq *cfs_rq)
    // Returns rb_entry(cfs_rq->rb_leftmost, struct sched_entity, run_node)
    // O(1) — rb_leftmost is cached

enqueue_entity(cfs_rq, se, flags)
    // On wakeup: normalizes vruntime (se->vruntime += min_vruntime)
    // Calls update_curr(), then __enqueue_entity()
    // __enqueue_entity(): binary search insert into rbtree, update rb_leftmost

dequeue_entity(cfs_rq, se, sleep)
    // On sleep: normalizes vruntime (se->vruntime -= min_vruntime)
    // Calls __dequeue_entity() -> rb_erase(), update rb_leftmost
```

**Pitfalls:**
- Do not directly compare vruntime values across different CPUs (each rq has its own min_vruntime baseline).
- rb_leftmost is a cache; it can be NULL if runqueue is empty.
- calc_delta_fair() scales delta by (NICE_0_LOAD / se->load.weight), so higher-priority tasks accumulate vruntime more slowly.

### E. Source Code Orientation
```
kernel/sched.c          -- schedule(), pick_next_task(), context_switch()
kernel/sched_fair.c     -- CFS: update_curr(), enqueue/dequeue_entity(),
                           __pick_next_entity(), place_entity()
include/linux/sched.h   -- struct task_struct, struct sched_entity, task states
kernel/sched_rt.c       -- Real-time scheduling classes
```

### F. Runtime Behavior
- `update_curr()` is called on every timer interrupt (via `scheduler_tick()`), every `enqueue_entity()`, and every `dequeue_entity()`.
- `rb_leftmost` is maintained incrementally (updated in enqueue/dequeue), not recomputed.
- The rbtree is ordered by vruntime; it is self-balancing (red-black), guaranteeing O(log N) worst-case operations.

### G. Debugging View
```bash
# View scheduler statistics per task
cat /proc/<pid>/sched

# View CFS runqueue state
cat /proc/sched_debug

# View task scheduling info
cat /proc/<pid>/status  # look for voluntary/non-voluntary ctxt switches

# perf tools
perf sched record -- <workload>
perf sched latency
perf sched timehist

# ftrace scheduler events
echo 1 > /sys/kernel/debug/tracing/events/sched/enable
```

### H. Interview Lens
- "How does CFS pick the next process?" → rb_leftmost (smallest vruntime)
- "What is vruntime?" → weighted CPU consumption in nanoseconds
- "Why rbtree?" → O(log N) insert/delete, O(1) minimum via cached leftmost
- "What is targeted latency?" → scheduling period within which all tasks run once
- "How does nice value work in CFS?" → multiplicative weight on vruntime accumulation rate

### I. Memory Hook
**"CFS = smallest vruntime wins, rbtree stores it, leftmost wins always."**

---

## 6.2 Virtual Runtime (vruntime)

### A. What it is
A nanosecond-precision measure of how much CPU time a process has "used" in a fairness-normalized sense. Processes with lower nice values accumulate vruntime more slowly (as if time moves slower for them), giving them a permanent positional advantage in the rbtree.

### B. Why it exists
Provides a single comparable metric that embodies both actual CPU consumption and priority weighting. Eliminates the need for separate priority queues, timeslice tracking, or interactive detection heuristics.

### C. Core Mechanism
```c
// update_curr -> __update_curr:
delta_exec_weighted = calc_delta_fair(delta_exec, curr);
// calc_delta_fair: delta_exec * (NICE_0_LOAD / curr->load.weight)
// NICE_0_LOAD = 1024 (weight for nice=0)
// nice=-20 -> weight=88761  -> vruntime grows at 1024/88761 rate (slowly)
// nice=+19 -> weight=15     -> vruntime grows at 1024/15 rate (quickly)
curr->vruntime += delta_exec_weighted;
update_min_vruntime(cfs_rq);  // advance min_vruntime = max(curr->vruntime, leftmost->vruntime)
```

### D. Key Struct Fields
```c
struct sched_entity {
    u64 vruntime;               // primary scheduling key
    struct load_weight load;    // contains .weight and .inv_weight
};
struct load_weight {
    unsigned long weight;       // precomputed from nice table
    u32 inv_weight;             // precomputed inverse for fast division
};
```

### E. Interview Lens
- "What happens to vruntime when a task sleeps?" → It is normalized (subtracted min_vruntime on dequeue, added back on enqueue). This prevents a sleeping task from accumulating an unfair backlog.
- "Why nanoseconds and not jiffies?" → Decouples CFS from timer frequency (HZ). Works correctly regardless of CONFIG_HZ setting.

### F. Memory Hook
**"vruntime = weighted time consumed. High priority = slow vruntime growth = stays near left of tree."**

---

## 6.3 Red-Black Tree for Process Selection

### A. What it is
CFS stores all runnable processes in a per-CPU red-black tree (rbtree) keyed by vruntime. The leftmost node always has the smallest vruntime — the next process CFS will run.

### B. Why it exists
Provides O(log N) ordered insert/delete and O(1) minimum retrieval (via cached rb_leftmost). A sorted array would be O(N) insert; a heap would not allow efficient arbitrary removal.

### C. Core Operations
```c
// Insert (enqueue_entity -> __enqueue_entity):
// Traverse tree: go left if key < current, right if key >= current
// If we only went left -> new leftmost, update rb_leftmost cache
// rb_link_node() + rb_insert_color() (rebalance)

// Minimum (pick_next_entity -> __pick_next_entity):
// return rb_entry(cfs_rq->rb_leftmost, struct sched_entity, run_node)
// O(1) — no traversal needed

// Delete (dequeue_entity -> __dequeue_entity):
// If removing leftmost: rb_leftmost = rb_next(leftmost)
// rb_erase() (handles rebalancing)
```

### D. Source
```
lib/rbtree.c            -- generic rbtree implementation
include/linux/rbtree.h  -- rb_node, rb_root, rb_entry, rb_erase, rb_insert_color
kernel/sched_fair.c     -- CFS-specific usage
```

### E. Interview Lens
- "Why not a heap?" → Heaps don't support efficient arbitrary deletion (needed when a task blocks mid-run).
- "What is rb_leftmost?" → Cached pointer to minimum-vruntime node. Updated incrementally on every enqueue/dequeue.
- "What is the time complexity of CFS task selection?" → O(1) pick, O(log N) enqueue/dequeue.

### F. Memory Hook
**"Leftmost node = next to run. Always cached. Never needs traversal."**

---

## 6.4 Preemption: User and Kernel

### A. What it is
**User preemption:** The scheduler runs when kernel returns to user-space (from syscall or interrupt), if need_resched is set.

**Kernel preemption:** The scheduler can run at any point inside kernel code, as long as preempt_count == 0 (no locks held, no IRQ-disabled sections).

### B. Why it exists
Without kernel preemption, a kernel thread running a long computation (or holding a lock) would block scheduling for all tasks on that CPU, causing unbounded latency.

### C. Core Mechanism
```
Timer interrupt fires
  -> scheduler_tick() called
  -> checks if current task has exceeded fair share
  -> sets need_resched flag via set_tsk_need_resched()

On interrupt return (architecture-specific, entry.S):
  if returning to user-space:
    -> check need_resched -> call schedule() if set

  if returning to kernel-space:
    -> check preempt_count == 0 AND need_resched
    -> if both true: call schedule()

On lock release (spin_unlock, etc.):
  -> preempt_enable() decrements preempt_count
  -> if preempt_count hits 0: check need_resched -> call schedule()
```

### D. Key Macros/Functions
```c
preempt_enable()         // decrement preempt_count, check need_resched
preempt_disable()        // increment preempt_count
preempt_count()          // read current task's preempt_count
set_tsk_need_resched()   // set need_resched flag
clear_tsk_need_resched() // clear need_resched flag
need_resched()           // test need_resched flag (returns bool)
```

### E. Pitfalls
- Calling sleep-capable code with preempt_count > 0 (preemption disabled) will trigger a "scheduling while atomic" BUG.
- Forgetting to pair preempt_disable/enable causes either permanent non-preemptibility or underflow panic.

### F. Interview Lens
- "When can the kernel preempt a running kernel thread?" → When preempt_count == 0 and need_resched is set.
- "What happens if a task holds a spinlock and is preempted?" → preempt_count > 0, so it cannot be preempted (spin_lock calls preempt_disable()).
- "What is the difference between user and kernel preemption?" → User: only at kernel→user boundary. Kernel: at any point where preempt_count == 0.

### G. Memory Hook
**"preempt_count > 0 = kernel is non-preemptible. 0 = safe to schedule."**

---

## 6.5 Wait Queues and Sleep/Wake

### A. What it is
A wait queue is a list of sleeping tasks waiting for a specific event. Tasks add themselves to the queue, set their state to non-runnable, and call schedule(). When the event occurs, wake_up() runs, setting tasks TASK_RUNNING and re-adding them to the scheduler runqueue.

### B. Core Mechanism
```c
// SLEEPING (correct pattern):
DEFINE_WAIT(wait);                          // stack-allocate wait entry
add_wait_queue(&wq_head, &wait);            // add to wait queue
while (!condition) {
    prepare_to_wait(&wq_head, &wait, TASK_INTERRUPTIBLE);
    if (signal_pending(current)) {
        /* handle signal, set error, break */
    }
    schedule();                             // give up CPU
}
finish_wait(&wq_head, &wait);              // set TASK_RUNNING, remove from queue

// WAKING:
wake_up(&wq_head);
  -> try_to_wake_up() for each task in queue
     -> set task state to TASK_RUNNING
     -> enqueue_task() adds to rbtree
     -> if woken task priority > current: set need_resched
```

### C. Key States
```
TASK_RUNNING          -- on CPU or on runqueue (rbtree), runnable
TASK_INTERRUPTIBLE    -- sleeping, wakes on event OR signal
TASK_UNINTERRUPTIBLE  -- sleeping, wakes ONLY on event (ignores signals)
```

### D. Pitfalls
- **Race condition:** Never check condition before setting state to sleeping. The correct order: set state (prepare_to_wait) → check condition → schedule(). This ensures wake_up() between state-set and schedule() will set state back to RUNNING, and schedule() won't actually sleep.
- **Spurious wakeups:** Always check the condition in a loop. TASK_INTERRUPTIBLE tasks wake on signals even if the event hasn't occurred.
- **TASK_UNINTERRUPTIBLE and signals:** Tasks in this state cannot be killed by SIGKILL during the sleep — they appear as 'D' in ps output. This is why long I/O waits with broken hardware cause "zombie-like" D state processes.

### E. Interview Lens
- "What is the difference between TASK_INTERRUPTIBLE and TASK_UNINTERRUPTIBLE?" → Interruptible wakes on signal; uninterruptible only wakes on the waited event.
- "Why must sleeping be implemented in a loop?" → Spurious wakeups (signals, etc.) can wake the task without the condition being true.
- "How does wake_up() interact with CFS?" → try_to_wake_up() calls enqueue_task() which calls enqueue_entity(), inserting the task into the CFS rbtree.

### F. Memory Hook
**"Sleep = set state + add to waitq + schedule(). Wake = set RUNNING + add to rbtree + maybe set need_resched."**

---

## 6.6 Real-Time Scheduling (SCHED_FIFO and SCHED_RR)

### A. What it is
Two real-time scheduling policies for tasks requiring guaranteed CPU access:
- **SCHED_FIFO:** No timeslice. Runs until it voluntarily yields or blocks. Higher-priority RT tasks preempt. Same-priority FIFO tasks don't preempt each other.
- **SCHED_RR:** Like FIFO but with a fixed timeslice. Same-priority RR tasks rotate when timeslice expires.

### B. Priority Space
```
RT priority 0-99:     SCHED_FIFO / SCHED_RR tasks
Priority 100-139:     SCHED_NORMAL tasks (maps to nice -20 to +19)

Higher number = higher priority for RT tasks (opposite of nice)
```

### C. Properties
- Static priorities: never adjusted by kernel dynamically
- Soft real-time: kernel tries to meet timing deadlines but does not guarantee them
- Managed by kernel/sched_rt.c, not CFS
- A SCHED_FIFO task at priority N preempts all SCHED_NORMAL tasks and all RT tasks at priority < N

### D. Pitfalls
- A runaway SCHED_FIFO process with no blocking I/O can lock out all lower-priority tasks (including kernel threads) on that CPU.
- Use `ulimit -r` or cgroups to limit RT priority abuse.
- Real-time tasks can starve SCHED_NORMAL tasks; the RT throttling mechanism (rt_runtime_us, rt_period_us) in /proc/sys/kernel/ provides a safety valve.

### E. Interview Lens
- "What is the difference between SCHED_FIFO and SCHED_RR?" → RR has a timeslice for same-priority rotation; FIFO does not.
- "Can a SCHED_NORMAL task preempt a SCHED_FIFO task?" → No. RT tasks always preempt normal tasks.
- "Is Linux a hard real-time OS?" → No, soft real-time. PREEMPT_RT patches push toward hard RT but mainline Linux does not guarantee hard deadlines.

### F. Memory Hook
**"FIFO = runs forever until blocked/yielded. RR = FIFO + timeslice rotation at same priority."**

---

## 6.7 Context Switching

### A. What it is
The act of saving one task's CPU state and loading another's. Performed by `context_switch()` in kernel/sched.c when `schedule()` has selected a new task.

### B. Two-Phase Switch
```c
context_switch(rq, prev, next):
    1. switch_mm(prev->mm, next->mm, next)
       // Architecture-specific: loads page directory (CR3 on x86)
       // Changes virtual address space to new process's mapping
       // Declared in <asm/mmu_context.h>

    2. switch_to(prev, next, prev)
       // Architecture-specific: saves/restores
       //   - general-purpose registers
       //   - kernel stack pointer
       //   - instruction pointer (via trick: returns into new task's context)
       //   - FPU/SSE state (may be lazy — deferred until first FPU use)
       // Declared in <asm/system.h>
```

### C. Note on switch_to()
`switch_to()` is a macro that uses a `prev` pointer trick: after the switch, "prev" refers to the *previously running* task, not the task that called switch_to(). This is needed so the scheduler can finish cleanup of the previous task after returning into the new task's context.

### D. Interview Lens
- "What are the two main operations in context_switch()?" → switch_mm (address space) and switch_to (CPU registers/stack).
- "What does switch_mm() do on x86?" → Loads CR3 with the new process's page directory base address, flushing the TLB (unless PCID/ASID is used).

### E. Memory Hook
**"context_switch = switch_mm (memory maps) + switch_to (registers/stack)."**

---

# SECTION 7: INTERVIEW CHEAT SHEET

## Beginner Questions

**Q: What is the process scheduler?**
30-second: The scheduler decides which runnable process runs on the CPU next, for how long, and enforces preemption. Linux uses CFS as the default policy since 2.6.23.
2-minute: (Add: scheduler classes, nice values, preemption model)

**Q: What is the difference between TASK_INTERRUPTIBLE and TASK_UNINTERRUPTIBLE?**
30-second: Both are sleeping states. Interruptible wakes on event OR signal. Uninterruptible only wakes on event, ignores signals.
Trap: Don't say "uninterruptible can't be killed" without explaining it's temporary by design (waiting for critical I/O). It CAN be killed eventually — process exits when it returns from the wait — but SIGKILL won't immediately wake it.

**Q: What are nice values?**
30-second: Nice values range -20 (highest priority) to +19 (lowest priority). In CFS they act as weights: lower nice = slower vruntime accumulation = larger CPU share.
Trap: Don't say nice values control timeslice length in CFS — they control proportion.

---

## Intermediate Questions

**Q: What is vruntime and how does CFS use it?**
30-second: vruntime is a per-task counter (in nanoseconds) of weighted CPU time consumed. CFS always picks the task with the smallest vruntime to run next. The task's nice value scales how fast vruntime accumulates.
2-minute: (Add: rbtree storage, leftmost cache, normalization on sleep/wake)

**Q: How does CFS handle I/O-bound tasks fairly without giving them a special priority boost?**
Answer: I/O-bound tasks sleep frequently, so they accumulate very little vruntime. When they wake up, their vruntime is far below the current min_vruntime of the runqueue, so they go near the leftmost position in the rbtree and run immediately. No special heuristics needed.

**Q: What is preempt_count and what does it protect?**
Answer: preempt_count is a per-task counter in thread_info. It increments when a spin lock is acquired or preemption is explicitly disabled. It decrements on release. When preempt_count > 0, the kernel will not preempt the current task. This ensures atomic sections (holding spinlocks) are not interrupted.

**Q: What is targeted latency in CFS?**
Answer: The scheduling period — the time window within which CFS aims to run every runnable task at least once. Default ~20ms. With N tasks, each gets (targeted_latency / N) CPU time per period, subject to a minimum granularity of 1ms.

---

## Advanced Questions

**Q: Explain the four problems with traditional Unix schedulers that motivated CFS.**
Answer:
1. Non-geometric nice-to-timeslice mapping: same delta in nice value has wildly different effects depending on absolute level.
2. Timer-tick coupling: minimum timeslice = one timer tick, limits scheduling granularity.
3. Low-priority process overhead: two nice+19 tasks context switch 10x more often than two nice-0 tasks for the same CPU share.
4. Interactive priority gaming: sleep/wake cycles can game priority boost heuristics.

**Q: Why does dequeue_entity subtract min_vruntime, and enqueue_entity add it back?**
Answer: When a task sleeps, its vruntime freezes while other tasks continue accumulating vruntime. When it wakes up, its vruntime would be far behind min_vruntime, giving it an unfairly large backlog. To prevent this, on dequeue we subtract min_vruntime (store relative value), and on enqueue we add the current min_vruntime back. This gives the task a vruntime close to the current minimum, so it runs soon, but not so far behind that it monopolizes the CPU.

**Q: What are the four conditions under which kernel preemption can occur?**
Answer:
1. An interrupt handler exits, returning to kernel-space, with need_resched set and preempt_count == 0.
2. Kernel code becomes preemptible again (preempt_count drops to 0) and need_resched is set.
3. A task in kernel explicitly calls schedule().
4. A task in kernel blocks (sleep), which calls schedule() implicitly.

**Q: How does the scheduler handle SMP load balancing? (follow-up)**
Answer: (Chapter 4 covers affinity but not load balancing in detail.) cpus_allowed bitmask in task_struct controls hard affinity. Migration threads move tasks between CPUs when affinity constraints are met. Load balancer in schedule() / load_balance() ensures runqueues are balanced, pulling tasks to underloaded CPUs only if cpus_allowed permits.

---

## Scenario-Based Questions

**Q: A real-time SCHED_FIFO task is consuming 100% CPU. What happens to normal tasks on the same CPU?**
Answer: They don't run. SCHED_FIFO tasks have higher priority than SCHED_NORMAL tasks. The RT scheduler class is queried first by pick_next_task(). The SCHED_FIFO task must either block, yield, or be preempted by a higher-priority RT task for normal tasks to run. RT throttling (/proc/sys/kernel/sched_rt_runtime_us) can limit this.

**Q: A task is stuck in 'D' state (uninterruptible sleep). What does this mean and how do you investigate?**
Answer: The task is in TASK_UNINTERRUPTIBLE, waiting for an event that has not occurred (usually I/O). It cannot be killed by SIGKILL in this state. Investigate with: `cat /proc/<pid>/stack` (kernel stack trace), `cat /proc/<pid>/wchan` (wait channel), `cat /proc/<pid>/status`. Common causes: hung NFS mount, broken disk, kernel bug in wait path.

**Q: You see a "scheduling while atomic" kernel panic. What does it mean?**
Answer: A code path called sleep-capable code (like kmalloc with GFP_KERNEL, mutex_lock, or schedule()) while in an atomic context (preempt_count > 0 — holding a spinlock, in interrupt handler, etc.). Fix: either use GFP_ATOMIC for allocations, or restructure code to not sleep while holding spinlocks.

---

# SECTION 8: KERNEL DEVELOPER NOTES

## A. Frequently Used APIs (with locking/sleepability context)

| API | Can Sleep? | Locking Notes |
|---|---|---|
| `schedule()` | Yes (gives up CPU) | Do NOT call while holding spinlocks |
| `wake_up(&wq)` | No | Safe in interrupt context; may need spinlock protecting the wait queue |
| `prepare_to_wait()` | No (setup) | Call before condition check; no locks required |
| `finish_wait()` | No | Call after condition is true and loop exits |
| `preempt_disable()` | No | Increments preempt_count; pair with preempt_enable() |
| `preempt_enable()` | Potentially | Decrements preempt_count; if drops to 0 and need_resched, calls schedule() |
| `sched_setscheduler()` | Yes (syscall) | Requires appropriate CAP_SYS_NICE |
| `set_user_nice()` | No | Takes task_struct; used in nice() syscall implementation |
| `yield()` | Yes | Calls sched_yield() then schedule() |

## B. Important Structs / Fields

```c
// In task_struct (include/linux/sched.h):
struct sched_entity   se;           // CFS scheduling entity
int                   static_prio;  // nice value translated to kernel priority
int                   prio;         // effective priority (may differ for RT boost)
int                   rt_priority;  // real-time priority (0-99)
unsigned int          policy;       // SCHED_NORMAL, SCHED_FIFO, SCHED_RR
cpumask_t             cpus_allowed; // hard CPU affinity bitmask

// In thread_info (arch-specific, e.g., arch/x86/include/asm/thread_info.h):
__u32   preempt_count;  // bits: [PREEMPT | SOFTIRQ | HARDIRQ | NMI]
__u32   flags;          // TIF_NEED_RESCHED is a bit here

// In sched_entity (include/linux/sched.h):
u64             vruntime;
struct load_weight load;
struct rb_node  run_node;
u64             exec_start;
u64             sum_exec_runtime;

// In cfs_rq (kernel/sched.h or sched_fair.c):
struct rb_root  tasks_timeline;     // rbtree root
struct rb_node  *rb_leftmost;       // cached minimum vruntime node
struct sched_entity *curr;          // currently running entity
unsigned long   nr_running;         // number of runnable tasks
u64             min_vruntime;       // minimum vruntime in this runqueue
```

## C. Important Source Files

| File | Content |
|---|---|
| `kernel/sched.c` | schedule(), context_switch(), pick_next_task(), runqueue management, need_resched, preempt_count hooks |
| `kernel/sched_fair.c` | CFS: update_curr(), enqueue/dequeue_entity(), __pick_next_entity(), place_entity() |
| `kernel/sched_rt.c` | RT scheduling: SCHED_FIFO, SCHED_RR, rt_sched_class |
| `kernel/sched_idletask.c` | Idle task scheduling class |
| `include/linux/sched.h` | task_struct, sched_entity, scheduling flags, task state macros |
| `include/linux/wait.h` | wait_queue_head_t, DEFINE_WAIT, prepare_to_wait, finish_wait, wake_up |
| `arch/x86/kernel/entry_32.S` / `entry_64.S` | Kernel entry/exit, need_resched check, user preemption |
| `arch/x86/include/asm/thread_info.h` | thread_info layout, preempt_count, TIF_NEED_RESCHED |
| `lib/rbtree.c` | Generic red-black tree: rb_insert_color, rb_erase, rb_next |

## D. Relevant Kernel Directories

```
kernel/           -- core scheduler, CFS, RT
arch/x86/kernel/  -- context switch, entry/exit code
arch/x86/include/ -- thread_info, switch_to, switch_mm
include/linux/    -- sched.h, wait.h, rbtree.h
lib/              -- rbtree.c
fs/               -- examples of wait queue usage (e.g., fs/notify/inotify/)
```

## E. Debugging Commands / Tools

```bash
# Per-task scheduler stats
cat /proc/<pid>/sched
cat /proc/<pid>/schedstat
cat /proc/<pid>/wchan           # wait channel (what the task is waiting for)
cat /proc/<pid>/stack           # kernel stack trace (requires CONFIG_STACKTRACE)

# System-wide scheduler debug
cat /proc/sched_debug           # per-CPU runqueues, CFS stats
cat /proc/schedstat             # cumulative scheduler statistics

# ps columns
ps -el                          # shows NI (nice value)
ps -eo state,uid,pid,rtprio,time,comm   # shows RTPRIO

# top / htop
top -d1                         # PR column = priority, NI = nice

# perf
perf sched record               # record scheduling events
perf sched latency              # show scheduling latency
perf sched timehist             # show per-task scheduling timeline
perf stat -e sched:sched_switch -- <cmd>

# ftrace
echo 1 > /sys/kernel/debug/tracing/events/sched/enable
echo function_graph > /sys/kernel/debug/tracing/current_tracer
cat /sys/kernel/debug/tracing/trace

# Kernel preemption debugging
# CONFIG_DEBUG_PREEMPT -- warns if schedule() called in atomic context
# CONFIG_PREEMPT_TRACER -- traces preemption off intervals
```

## F. Common Mistakes Engineers Make

1. **Calling schedule() or sleep-capable code while holding a spinlock.** Results in "scheduling while atomic" BUG. Use GFP_ATOMIC, spin_lock variants that don't sleep.

2. **Not checking the wait condition in a loop.** Spurious wakeups (signals, etc.) will wake TASK_INTERRUPTIBLE tasks. If you exit the wait queue after the first wakeup without rechecking the condition, you'll process garbage data.

3. **Confusing nice values direction.** Higher nice value = LOWER priority. Negative nice = higher priority. Many engineers get this backward.

4. **Assuming vruntime is wall-clock time.** It is weighted. A nice=-20 task's vruntime grows ~88x slower than a nice=+19 task for the same CPU time.

5. **Comparing vruntime values across CPUs.** Each per-CPU runqueue has its own min_vruntime. Cross-CPU vruntime comparisons are meaningless without normalization.

6. **Calling sched_yield() unnecessarily.** Modern sched_yield() is aggressive — it moves the task to the expired array. Don't use it as a "light hint" for cooperation; it can cause significant scheduling delays.

7. **Using TASK_UNINTERRUPTIBLE for long waits.** The process will appear as 'D' state and cannot be killed. Use TASK_INTERRUPTIBLE with signal_pending() check unless you specifically need to ignore signals.

8. **Forgetting that RT tasks bypass CFS entirely.** RT tasks do not have vruntime, do not use the rbtree, and are managed by a separate scheduler class with different runqueues.

---

# SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

## The 20% That Gives 80% Understanding

```
1. CFS always runs the task with smallest vruntime.
2. vruntime = weighted CPU time in nanoseconds.
3. rbtree stores runnable tasks; leftmost = next to run (cached as rb_leftmost).
4. Nice value = weight multiplier: lower nice = slower vruntime growth = more CPU.
5. Targeted latency = scheduling period (~20ms); minimum granularity = floor (1ms).
6. preempt_count > 0 means kernel is non-preemptible (lock held / preempt disabled).
7. need_resched flag triggers scheduling at next safe point.
8. User preemption: on return from syscall/interrupt to user-space.
9. Kernel preemption: at any point where preempt_count == 0.
10. TASK_INTERRUPTIBLE wakes on event OR signal; TASK_UNINTERRUPTIBLE only on event.
11. Wait queue sleep: must loop and check condition; spurious wakeups exist.
12. context_switch = switch_mm (address space) + switch_to (registers/stack).
13. SCHED_FIFO: no timeslice, runs forever. SCHED_RR: FIFO + timeslice rotation.
14. RT priority 0-99 (higher = more priority). Normal tasks: priority 100-139 (nice -20 to +19).
```

## Must Memorize Exactly

- vruntime units: **nanoseconds**
- Nice range: **-20 (highest) to +19 (lowest)**
- RT priority range: **0 to 99** (higher = more priority)
- Default targeted latency: **~20ms**
- Minimum granularity: **1ms**
- preempt_count == 0 → **preemptible**; > 0 → **non-preemptible**
- `schedule()` lives in **kernel/sched.c**; CFS lives in **kernel/sched_fair.c**
- Next CFS task = **rb_leftmost** (cached pointer into rbtree)

## Conceptual Understanding Only (No Need to Memorize Exact Values)

- Why CFS uses proportions instead of absolute timeslices (four pathologies of Unix scheduler)
- Why vruntime is normalized on sleep/wake
- How context_switch() works (what switch_mm and switch_to do conceptually)
- Why wait queues must be used in a loop
- How scheduler classes interact (priority ordering, pick_next_task() iteration)

## Easy-to-Confuse Items

| Confusable Pair | Key Distinction |
|---|---|
| vruntime vs sum_exec_runtime | vruntime = weighted; sum_exec_runtime = raw total CPU time |
| Nice value vs RT priority | Nice: higher number = lower priority. RT: higher number = higher priority |
| TASK_INTERRUPTIBLE vs TASK_UNINTERRUPTIBLE | Interruptible wakes on signal; uninterruptible does not |
| User preemption vs kernel preemption | User: at kernel→userspace boundary. Kernel: anywhere preempt_count==0 |
| preempt_count vs need_resched | preempt_count = lock depth (preemptibility). need_resched = "reschedule ASAP" signal |
| SCHED_FIFO vs SCHED_RR | FIFO: no timeslice rotation. RR: round-robin at same priority with timeslice |
| O(1) scheduler vs CFS | O(1): constant-time, per-priority bitmask arrays, poor interactive. CFS: vruntime + rbtree, fair share |
| Targeted latency vs minimum granularity | Targeted: total scheduling period. Minimum: floor on per-task slice |

## 10-Minute Pre-Interview Revision

1. CFS = fair share via vruntime; smallest vruntime runs next; stored in rbtree
2. vruntime = nanoseconds; nice value adjusts growth rate geometrically
3. Targeted latency (~20ms) / nr_running = per-task slice, floored at min granularity (1ms)
4. preempt_count: 0 = safe to preempt; >0 = lock held, do not preempt
5. need_resched: flag set by timer tick or high-priority wakeup; checked at user-return and interrupt-return
6. Kernel preemption points: interrupt return to kernel + lock release (if preempt_count hits 0)
7. Wait queue: DEFINE_WAIT + loop(prepare_to_wait + check condition + schedule()) + finish_wait
8. TASK_INTERRUPTIBLE vs TASK_UNINTERRUPTIBLE: signal wakes the former, not the latter
9. SCHED_FIFO = no timeslice; SCHED_RR = FIFO + timeslice; both beat SCHED_NORMAL
10. context_switch = switch_mm + switch_to

---

# SECTION 10: SPACED-REPETITION FLASHCARDS

## Beginner Group

**Q: What does the process scheduler do?**
A: Decides which process runs next, when, and for how long. It divides finite CPU time among runnable processes.

**Q: What is preemptive multitasking?**
A: The kernel forcibly reclaims the CPU from a running process and gives it to another. Linux is fully preemptive.

**Q: What is a timeslice?**
A: The amount of time a process is allowed to run before being preempted. In CFS, it is a derived proportion of targeted latency, not a fixed assignment.

**Q: What are nice values and what is their range?**
A: Nice values range from -20 (highest priority) to +19 (lowest priority). In CFS they control the proportion of CPU time a process receives by acting as a weight multiplier on vruntime accumulation.

**Q: What is TASK_INTERRUPTIBLE?**
A: A sleeping task state that will wake up on the awaited event OR if a signal is delivered.

**Q: What is TASK_UNINTERRUPTIBLE?**
A: A sleeping task state that only wakes on the awaited event; signals are ignored. Appears as 'D' in ps.

**Q: What does context_switch() do?**
A: Switches the CPU from running one task to another by calling switch_mm() (change address space) and switch_to() (save/restore registers and stack).

**Q: What is a wait queue?**
A: A kernel data structure (wait_queue_head_t) containing a list of sleeping tasks waiting for a specific event.

---

## Intermediate Group

**Q: What is vruntime?**
A: Virtual runtime — the actual CPU execution time of a process, weighted by its load (nice value). Measured in nanoseconds. CFS always runs the task with the smallest vruntime.

**Q: What data structure does CFS use to store runnable tasks and why?**
A: A red-black tree (rbtree) keyed by vruntime. Provides O(log N) insert/delete and O(1) minimum retrieval via the cached rb_leftmost pointer.

**Q: What is rb_leftmost?**
A: A cached pointer in struct cfs_rq pointing to the leftmost (smallest vruntime) node in the CFS rbtree. The process represented by this node is what CFS will run next.

**Q: What is targeted latency in CFS?**
A: The scheduling period (~20ms) within which CFS aims to run every task at least once. Per-task slice = targeted_latency / nr_running, floored at minimum granularity (1ms).

**Q: What is preempt_count?**
A: A per-task counter in thread_info. Incremented when a lock is acquired or preemption disabled; decremented on release. When > 0, the kernel will not preempt the current task.

**Q: What is need_resched?**
A: A flag (bit in thread_info.flags) signaling that the scheduler should run ASAP. Set by scheduler_tick() or try_to_wake_up(). Checked on kernel→userspace return and on kernel interrupt return.

**Q: What are the two cases where user preemption occurs?**
A: (1) On return from a system call to user-space. (2) On return from an interrupt handler to user-space.

**Q: What is the difference between SCHED_FIFO and SCHED_RR?**
A: SCHED_FIFO has no timeslice — it runs indefinitely until it blocks or yields. SCHED_RR is SCHED_FIFO plus a timeslice: when the timeslice expires, same-priority RT tasks rotate. Both are preempted by higher-priority RT tasks.

---

## Advanced Group

**Q: Why does CFS normalize vruntime on sleep/wake?**
A: When a task sleeps, others continue running and accumulating vruntime. On wakeup, the task's frozen vruntime would be far behind min_vruntime, giving it an unfairly large CPU debt. Normalization stores (vruntime - min_vruntime) on dequeue and restores (+ current min_vruntime) on enqueue, giving the task a fresh start near the current minimum.

**Q: What are the four pathological problems with traditional Unix priority-based timeslice schedulers that CFS was designed to solve?**
A: (1) Non-geometric nice-to-timeslice mapping (same nice delta has wildly different effects by absolute level). (2) Timer-tick granularity coupling (minimum slice = one tick). (3) Same-priority low-nice processes switch far too often (short slices, high overhead). (4) Interactive priority gaming (sleep/wake cycles reset priority boosts).

**Q: How does CFS handle the scenario where a sleeping task wakes up with a very old (low) vruntime?**
A: place_entity() on wakeup adjusts the waking task's vruntime to max(se->vruntime, cfs_rq->min_vruntime), so it doesn't starve the rest of the system, but still gets to run soon.

**Q: What are the four conditions under which kernel preemption can occur?**
A: (1) Interrupt handler exits, returning to kernel-space, preempt_count==0 and need_resched set. (2) preempt_count drops to 0 (lock released) and need_resched is set. (3) Task in kernel explicitly calls schedule(). (4) Task in kernel blocks (calls schedule() implicitly).

**Q: What does __pick_next_entity() return when the rbtree is empty?**
A: NULL. In this case, CFS returns NULL from pick_next_task(), and the scheduler falls through to the next lower class (eventually reaching the idle class which never returns NULL).

**Q: Why is need_resched a per-task flag rather than a global variable?**
A: Because accessing task_struct fields is faster than global variables due to current being cached and the process descriptor being hot in cache. Historically it was global (before 2.2), then an int in task_struct, then a bit in thread_info.

---

## Scenario-Based Group

**Q: A SCHED_FIFO task is spinning on CPU 0. What happens to SCHED_NORMAL tasks on CPU 0? On CPU 1?**
A: On CPU 0: SCHED_NORMAL tasks starve — pick_next_task() queries RT class first and it always has a runnable task. On CPU 1: SCHED_NORMAL tasks run normally — per-CPU runqueues are independent. RT throttling (sched_rt_runtime_us) may eventually limit the FIFO task even on CPU 0.

**Q: A task calls kmalloc(size, GFP_KERNEL) while holding a spinlock. What goes wrong?**
A: GFP_KERNEL can sleep (may call schedule() if memory allocation blocks). Calling schedule() while holding a spinlock means calling schedule() with preempt_count > 0, triggering a "scheduling while atomic" BUG. Use GFP_ATOMIC instead.

**Q: A driver's wait queue never wakes up. How do you debug?**
A: Check /proc/<pid>/wchan (wait channel name). Check /proc/<pid>/stack (kernel stack trace). Verify that the code that calls wake_up() on the wait queue head is actually executing. Check for missing wake_up() calls, wrong wait queue pointer, or condition never becoming true.

**Q: Two processes run at the same nice level. Process A is I/O-bound, Process B is CPU-bound. After A wakes from sleep, what happens?**
A: A's vruntime is far below B's because A spent most time sleeping. CFS inserts A left of B in the rbtree. At the next scheduling point, A runs immediately (preempts B if its vruntime < B's vruntime). A processes its I/O event quickly and goes back to sleep. B gets to run again. This is CFS achieving good interactive performance without explicit priority manipulation.

**Q: What happens in pick_next_task() when all runnable processes are CFS tasks?**
A: The optimization at the top of pick_next_task() detects rq->nr_running == rq->cfs.nr_running and directly calls fair_sched_class.pick_next_task(rq), skipping the iteration over higher-priority classes. This is a hot path optimization since most systems run mostly CFS tasks.

---

# SECTION 11: KNOWLEDGE GRAPH

## Backward Dependencies (What This Chapter Requires)

```
Chapter 3: Process Management
  -> task_struct layout (sched_entity is embedded here)
  -> Process states (TASK_RUNNING, TASK_INTERRUPTIBLE, etc.)
  -> fork() (creates new processes that get enqueued)
  -> Process descriptor, thread_info (preempt_count, TIF_NEED_RESCHED)

Chapter 6: Kernel Data Structures
  -> Red-black tree (rbtree) — rbtree.c, rb_node, rb_insert_color, rb_erase

Chapter 11: Timers and Time Management
  -> Timer tick (scheduler_tick calls update_curr via tick)
  -> HZ (timeslice granuarity concerns, why CFS uses nanoseconds)
  -> clock source (rq->clock used in update_curr)
```

## Forward Dependencies (What Later Chapters Require from This Chapter)

```
Chapter 5: System Calls
  -> sched_yield(), sched_setscheduler() etc. are system calls
  -> Understanding preemption at syscall return

Chapter 9: Kernel Synchronization
  -> preempt_count is incremented by spinlocks/mutexes
  -> Understanding preemption must precede understanding locking

Chapter 12: Memory Management
  -> switch_mm() (context_switch) flips page tables
  -> OOM killer interacts with scheduler (process state changes)

Chapter 13-14: Virtual Filesystem / Block Layer
  -> Wait queues are used extensively in VFS/block for I/O completion
  -> inotify_read() is an example in this chapter
```

## Cross-Subsystem Interactions

```
Scheduler <-> Memory Management
  context_switch() -> switch_mm() -> loads new CR3 (x86)
  OOM killer sends SIGKILL which changes task state
  Memory allocation (GFP_KERNEL) may call schedule()

Scheduler <-> Interrupt Handling
  Interrupt return checks need_resched for user preemption
  Interrupt return to kernel checks preempt_count for kernel preemption
  Interrupt handlers call wake_up() to wake sleeping tasks

Scheduler <-> Locking (Chapter 9)
  spin_lock() -> preempt_disable() (increments preempt_count)
  spin_unlock() -> preempt_enable() (decrements, maybe calls schedule())
  mutex_lock() -> may call schedule() -> must not hold spinlocks

Scheduler <-> Timers
  scheduler_tick() called by timer interrupt
  Calls update_curr() -> updates vruntime
  Checks if need_resched should be set

Scheduler <-> VFS / I/O
  Processes waiting for I/O use wait queues
  Completion of I/O triggers wake_up()
  try_to_wake_up() re-enqueues task into CFS rbtree

Scheduler <-> SMP / Per-CPU Data
  Per-CPU struct rq contains cfs_rq, rt_rq
  Load balancer migrates tasks between per-CPU runqueues
  cpus_allowed controls migration eligibility
```

## Important Chains

```
Timer tick chain:
  timer interrupt -> scheduler_tick() -> update_curr() -> __update_curr()
  -> vruntime updated -> check if preemption needed -> set need_resched
  -> on interrupt return to user: check need_resched -> schedule()
  -> pick_next_task() -> CFS class -> __pick_next_entity() -> rb_leftmost
  -> context_switch() -> switch_mm() + switch_to()

I/O wait chain:
  task issues I/O -> DEFINE_WAIT + add_wait_queue + prepare_to_wait
  -> schedule() -> dequeue_entity() from rbtree -> TASK_INTERRUPTIBLE
  -> I/O completes -> interrupt handler -> wake_up()
  -> try_to_wake_up() -> enqueue_entity() into rbtree -> need_resched if higher priority
  -> task runs when scheduler picks it

Fork chain:
  fork() -> copy_process() -> task gets inherited cpus_allowed, priority
  -> sched_fork() -> p->se.vruntime = 0 (will be adjusted by place_entity)
  -> wake_up_new_task() -> enqueue_entity() into parent's CPU rbtree
```

## Where This Chapter Sits in the Kernel Big Picture

```
Hardware: CPUs + Timer
          |
          v
Interrupt/Exception Layer (arch/) -- timer fires, enters kernel
          |
          v
[SCHEDULER] <--- THIS CHAPTER
  - CFS: fair share via vruntime/rbtree
  - RT: FIFO/RR via priority lists
  - Preemption: kernel + user
  - Context switch: switch_mm + switch_to
          |
    ------+------
    |            |
    v            v
Process Mgmt   Memory Mgmt
(Chapter 3)    (Chapter 12)
task_struct    switch_mm, mmap
    |
    v
System Calls (Chapter 5)
  - sched_setscheduler, sched_yield, nice
    |
    v
Locking (Chapter 9)
  - preempt_count, spinlocks, mutexes
    |
    v
I/O Subsystems (VFS, Block, Net)
  - wait queues, wake_up()
```

---

# SECTION 12: FINAL RETENTION FRAMEWORK

## 5-Minute Review (Read Only)

1. CFS = always run smallest vruntime task. vruntime = weighted nanoseconds. rbtree stores them.
2. Nice value = weight on vruntime growth rate. Lower nice = slower growth = more CPU.
3. Targeted latency (~20ms) / nr_running = per-task slice. Floor = min granularity (1ms).
4. preempt_count: >0 = non-preemptible. need_resched: set = call scheduler ASAP.
5. User preempt: at syscall/interrupt return to userspace. Kernel preempt: at interrupt return to kernel + lock release (if preempt_count == 0).
6. Sleep: DEFINE_WAIT + loop(prepare_to_wait + check + schedule()) + finish_wait.
7. Always check condition in loop — spurious wakeups exist.
8. SCHED_FIFO: no timeslice. SCHED_RR: timeslice. Both beat SCHED_NORMAL. Static priorities.
9. context_switch = switch_mm + switch_to.
10. Scheduler classes: RT > Fair(CFS) > Idle. pick_next_task() iterates in order.

## 30-Minute Review (Read + Write from Memory)

1. Draw the Memory Map (Section 3) from memory.
2. For vruntime: write the update_curr() logic in pseudocode.
3. For rbtree: write __enqueue_entity() in pseudocode — what updates rb_leftmost?
4. For preemption: list the 4 conditions for kernel preemption.
5. For wait queues: write the correct sleep pattern without looking.
6. Explain the four problems with traditional Unix schedulers.
7. Compare SCHED_FIFO and SCHED_RR in a table.
8. Trace a full "timer interrupt → context switch" call chain.

## 2-Hour Deep Review (Read + Trace Source + Answer)

1. Read kernel/sched_fair.c: find update_curr(), __enqueue_entity(), __pick_next_entity(). Trace exactly where vruntime is updated and where rb_leftmost is set.
2. Read kernel/sched.c: find schedule(), pick_next_task(), context_switch(). Understand the fast path optimization in pick_next_task().
3. Read include/linux/wait.h: understand DEFINE_WAIT, prepare_to_wait, finish_wait implementations.
4. Read arch/x86/kernel/entry_64.S: find where need_resched is checked on syscall return and interrupt return.
5. Run `cat /proc/sched_debug` on a live system. Identify: min_vruntime, nr_running, rb_leftmost vruntime.
6. Answer all Advanced Interview Questions (Section 7) aloud without notes.
7. Trace a "process wakes from I/O" chain: wake_up() → try_to_wake_up() → enqueue_entity() → need_resched check → schedule() (if needed).

## Source Code Exploration Tasks (Specific and Practical)

**Task 1 — vruntime update:**
```bash
grep -n "update_curr\|__update_curr\|calc_delta_fair" kernel/sched_fair.c | head -40
```
Find where delta_exec is calculated and weighted. Understand calc_delta_fair().

**Task 2 — rbtree leftmost cache:**
```bash
grep -n "rb_leftmost" kernel/sched_fair.c
```
Find every place rb_leftmost is read and written. Confirm it's updated on enqueue and dequeue.

**Task 3 — preempt_count in locking:**
```bash
grep -n "preempt_disable\|preempt_enable\|preempt_count" include/linux/preempt.h
grep -n "preempt_disable\|preempt_enable" include/linux/spinlock.h
```
Understand how spin_lock calls preempt_disable.

**Task 4 — need_resched check:**
```bash
grep -n "need_resched\|TIF_NEED_RESCHED" arch/x86/kernel/entry_64.S
```
Find the exact assembly that checks need_resched on syscall return.

**Task 5 — wait queue example:**
```bash
grep -n "DEFINE_WAIT\|prepare_to_wait\|finish_wait\|wake_up" fs/notify/inotify/inotify_user.c
```
Read the inotify_read() function (shown in chapter). Trace the full sleep/wake cycle.

**Task 6 — scheduler classes:**
```bash
grep -n "sched_class\|pick_next_task\|enqueue_task\|dequeue_task" kernel/sched.c | head -50
```
Find the sched_class struct definition and see how it links RT and CFS classes.

**Task 7 — RT scheduler:**
```bash
grep -n "SCHED_FIFO\|SCHED_RR\|rt_sched_class" kernel/sched_rt.c | head -30
```
Find how SCHED_FIFO handles zero timeslice (compare with RR timeslice exhaustion).

**Task 8 — cpus_allowed / affinity:**
```bash
grep -n "cpus_allowed\|sched_setaffinity" kernel/sched.c | head -20
```
Find where cpus_allowed is checked during load balancing and migration.

---

# SECTION 13: WHAT I MUST REMEMBER FOREVER

## Most Important Concepts

1. **CFS is a fair-share scheduler, not a round-robin scheduler.** It always runs the task with the smallest vruntime. The rbtree is the heart of the implementation, with rb_leftmost as the O(1) selection cache.

2. **vruntime is weighted, nanosecond-precision CPU consumption.** Nice value changes how fast vruntime grows. Lower nice = slower growth = permanent advantage in rbtree position.

3. **Targeted latency defines the scheduling period.** Per-task slice = targeted_latency / nr_running, with a 1ms floor (minimum granularity).

4. **preempt_count == 0 means the kernel is preemptible.** Every spinlock/IRQ disable increments it; every unlock/enable decrements it. Sleep-capable code must never be called with preempt_count > 0.

5. **Wait queue pattern must use a loop.** Check condition → true → exit. Spurious wakeups are real and expected. TASK_INTERRUPTIBLE tasks also wake on signals.

6. **Kernel preemption was added in 2.6.** Before that, Linux kernel was cooperative (ran until return to userspace or explicit yield). Now it is fully preemptive at any point where preempt_count == 0.

7. **SCHED_FIFO / SCHED_RR are handled by a separate scheduler class (kernel/sched_rt.c), not by CFS.** They always beat SCHED_NORMAL. FIFO has no timeslice; RR has timeslice rotation at same priority. Both use static priorities.

## Most Interview-Relevant Facts

- CFS implementation: `kernel/sched_fair.c`
- Next task selection: `rb_leftmost` cache → O(1)
- vruntime: nanoseconds, decoupled from HZ
- Nice range: **-20 to +19** (remember: higher nice = lower priority)
- RT priority range: **0 to 99** (remember: higher RT = higher priority — opposite of nice)
- Normal task priority space: **100 to 139** (maps nice -20 to +19)
- Targeted latency: **~20ms** default
- Minimum granularity: **1ms** default
- context_switch: `switch_mm()` + `switch_to()`
- schedule() location: `kernel/sched.c`
- Scheduler class order: **RT > Fair > Idle**

## Common Conceptual Traps

| Trap | Reality |
|---|---|
| "CFS uses timeslices" | CFS uses proportions. The per-task duration is derived, not assigned. |
| "Higher nice = higher priority" | WRONG. Higher nice = LOWER priority (nicer to others). |
| "Higher RT number = lower priority" | WRONG. Higher RT number = HIGHER priority (opposite of nice). |
| "vruntime is wall-clock time" | WRONG. vruntime is weighted — nice adjusts its growth rate. |
| "Only one preemption point in kernel" | WRONG. Kernel is preemptible at ANY point with preempt_count==0. |
| "TASK_UNINTERRUPTIBLE can never be woken" | WRONG. It wakes on the awaited event; it just ignores signals. |
| "wake_up() immediately runs the task" | WRONG. wake_up() enqueues it into the rbtree; it runs when CFS selects it. |
| "CFS and RT scheduler share the same runqueue" | WRONG. struct rq has separate cfs_rq and rt_rq members. |
| "sched_yield() is a light hint" | WRONG. Modern yield is aggressive — moves task to expired array. |
| "Kernel preemption always needs explicit schedule()" | WRONG. Implicit preemption happens on interrupt return if preempt_count==0 and need_resched set. |

## One-Liner Mental Hooks

- **CFS:** "Fairness through vruntime: smallest debt runs next."
- **vruntime:** "Weighted nanoseconds consumed: low nice = slow accumulation = left of tree."
- **rbtree:** "Leftmost = cheapest run; insert/delete O(log N); selection O(1) via cache."
- **preempt_count:** "Lock depth meter: zero = preemptible, nonzero = atomic."
- **need_resched:** "Reschedule ASAP flag: set by tick or wakeup, checked at kernel exit."
- **Wait queue:** "Set state, check condition, loop, finish — never check before setting state."
- **SCHED_FIFO:** "Runs forever — yield or block to give up CPU."
- **SCHED_RR:** "FIFO but with a quantum — rotates same-priority peers on expiry."
- **context_switch:** "Two jobs: swap memory map (switch_mm) and swap registers (switch_to)."
- **Scheduler classes:** "Modules in priority order: RT always wins, CFS is for everyone else."

---

*End of Chapter 4 Study Notes — Process Scheduling*
*Source: Linux Kernel Development (Robert Love), Chapter 4*
*Study Notes Version: Complete, Self-Contained, High-Retention*
