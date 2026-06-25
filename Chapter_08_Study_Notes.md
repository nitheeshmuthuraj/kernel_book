# Chapter 8 — Bottom Halves and Deferring Work
## Complete High-Retention Study Notes

---

# SECTION 1: Chapter Snapshot

| Field | Detail |
|-------|--------|
| **Chapter Name** | Bottom Halves and Deferring Work |
| **Primary Subsystem/Theme** | Interrupt handling / deferred work infrastructure |
| **Why This Chapter Matters** | Every device driver that handles hardware interrupts must split work into a fast top-half and a deferred bottom-half. Understanding this is mandatory for writing correct, performant drivers and kernel code. |
| **Book** | Linux Kernel Development (Robert Love) |
| **Kernel Version Covered** | 2.6 |

### Top 10 Kernel Terms

| # | Term | One-Line Meaning |
|---|------|-----------------|
| 1 | **Top half** | The interrupt handler itself — fast, atomic, runs with IRQs (partially) disabled |
| 2 | **Bottom half** | Deferred work executed after the top half returns, with IRQs re-enabled |
| 3 | **Softirq** | Statically-defined, compile-time bottom half; can run concurrently on multiple CPUs |
| 4 | **Tasklet** | Dynamically-created bottom half built on softirqs; serialized per-tasklet-type |
| 5 | **Work queue** | Bottom half that runs in process context (kernel thread), can sleep |
| 6 | **ksoftirqd** | Per-CPU kernel thread that processes softirqs when the system is overwhelmed |
| 7 | **raise_softirq()** | Marks a softirq pending for execution at the next do_softirq() invocation |
| 8 | **do_softirq()** | Core function that loops and executes all pending softirq handlers |
| 9 | **TASKLET_STATE_SCHED / RUN** | State flags controlling tasklet scheduling and execution exclusivity |
| 10 | **local_bh_disable/enable()** | Disables/enables softirq+tasklet processing on local CPU via preempt_count |

### Top APIs / Structs / Files

| Category | Item |
|----------|------|
| **Key Structs** | `softirq_action`, `tasklet_struct`, `work_struct`, `workqueue_struct`, `cpu_workqueue_struct` |
| **Key APIs** | `open_softirq()`, `raise_softirq()`, `tasklet_schedule()`, `tasklet_init()`, `schedule_work()`, `queue_work()`, `create_workqueue()`, `flush_scheduled_work()`, `local_bh_disable/enable()` |
| **Key Macros** | `DECLARE_TASKLET()`, `DECLARE_TASKLET_DISABLED()`, `DECLARE_WORK()`, `INIT_WORK()` |
| **Source Files** | `kernel/softirq.c`, `kernel/workqueue.c`, `<linux/interrupt.h>`, `<linux/workqueue.h>`, `<asm/softirq.h>` |

### Prerequisites

- Chapter 7: Interrupt handling (top halves, `request_irq`, IRQ flags)
- Basic understanding of kernel threads and process context
- Familiarity with atomic operations and per-CPU data concepts

### Most Interview-Relevant Topics

1. Difference between softirq, tasklet, and work queue (context, serialization, sleepability)
2. Why two halves are needed — interrupt latency vs. throughput trade-off
3. ksoftirqd design — the starvation problem and its solution
4. Tasklet serialization guarantee and its mechanism
5. Work queue sleeping capability and when to use it
6. `local_bh_disable()` using `preempt_count` — the shared counter trick
7. Softirq concurrency model requiring per-CPU data

---

# SECTION 2: Chapter Summary

## 2.1 Why Bottom Halves Exist

**What:** A split of interrupt processing into two stages — the immediate top half and the deferred bottom half.

**Why it exists:** Interrupt handlers run with IRQs disabled (at least the current line, or all lines with `IRQF_DISABLED`). They cannot sleep. They cannot block. They run asynchronously and interrupt arbitrary kernel code. If an interrupt handler does too much work while IRQs are disabled, system latency degrades — network packets, keyboard events, and other hardware events are missed. The solution: do the bare minimum in the top half (acknowledge hardware, copy data) and defer everything else.

**Where used:** Every non-trivial device driver — NIC drivers, block device drivers, USB, audio, etc.

**What breaks if misunderstood:** Performing blocking operations (like `kmalloc(GFP_KERNEL)`, `mutex_lock()`, copying to user space) in interrupt context leads to kernel panics. Failing to protect shared data between bottom halves and other contexts leads to race conditions and data corruption.

**Interview angle:** "Walk me through interrupt handling in the kernel" — this is always the gateway question.

---

## 2.2 The Three Modern Bottom-Half Mechanisms

| Mechanism | Context | Can Sleep? | Serialization | Overhead | When to Use |
|-----------|---------|-----------|---------------|----------|-------------|
| **Softirq** | Interrupt (atomic) | No | None — same type can run concurrently | Lowest | Networking, high-frequency, per-CPU usage |
| **Tasklet** | Interrupt (atomic) | No | Serialized per type (same tasklet won't run on two CPUs at once) | Low | Most device drivers |
| **Work Queue** | Process (kernel thread) | Yes | None inherent (normal process-context locking) | Highest | Anything that needs to sleep, allocate memory, do I/O |

---

## 2.3 Historical Mechanisms (Removed)

**BH (Bottom Half):** Original mechanism. 32 statically defined, globally serialized (no two could run at once on any CPU). Removed in 2.5. Too inflexible, bad SMP scalability.

**Task Queues:** Replaced BH. Family of named queues (scheduler, timer, immediate) running at specific kernel points. Replaced by work queues in 2.5. Interface was described as "a mess."

**What breaks if misunderstood:** Using BH/task queue APIs in 2.6 code will fail to compile — they no longer exist.

---

## 2.4 Softirqs — Deep Behavior

**What:** 9 statically registered, compile-time bottom halves stored in `softirq_vec[NR_SOFTIRQS]`. Max 32 allowed.

**Why:** For subsystems that need maximum performance and can safely handle per-CPU concurrency (networking, block I/O, timers). Softirqs run with IRQs enabled but cannot be preempted by other softirqs — only by hardware IRQs.

**Concurrency model:** Two instances of the SAME softirq CAN run concurrently on different CPUs. This is the key difference from tasklets. Consequence: softirq handlers must use per-CPU data or explicit locking.

**Where executed:** (1) Return from hardware interrupt code path, (2) `ksoftirqd` thread, (3) explicit calls from networking subsystem.

**Interview angle:** "Why doesn't the networking subsystem use tasklets?" — scalability, softirqs allow true parallelism.

---

## 2.5 Tasklets — Mechanism and Use

**What:** Bottom-half mechanism layered on top of softirqs (`HI_SOFTIRQ` and `TASKLET_SOFTIRQ`). Dynamic creation at runtime.

**Key invariant:** Two instances of the same tasklet NEVER run concurrently. If one is running on CPU0 and someone schedules it on CPU1, CPU1 will skip it (check `TASKLET_STATE_RUN`) and reschedule it.

**State machine:** A tasklet has three states: 0 (idle), `TASKLET_STATE_SCHED` (scheduled/pending), `TASKLET_STATE_RUN` (actively executing). The `count` field is a reference count — nonzero means disabled.

**What breaks if misunderstood:** Calling `tasklet_kill()` from interrupt context — it sleeps waiting for the tasklet to finish. This will deadlock in atomic context.

---

## 2.6 ksoftirqd — The Balance Problem

**What:** Per-CPU kernel threads (`ksoftirqd/0`, `ksoftirqd/1`, ...) that process softirqs at nice 19 priority.

**The dilemma:** Softirqs can re-raise themselves (e.g., the networking softirq raises `NET_RX_SOFTIRQ` again while running). Two naive solutions both fail:
1. Process all reactivated softirqs immediately → user-space starvation under heavy load
2. Defer to next interrupt → softirq starvation on idle systems, unacceptable latency

**Solution:** When re-activation is detected inside `do_softirq()`, wake up the `ksoftirqd` thread instead of processing inline. The thread runs at the lowest priority, ensuring user-space isn't starved but softirqs eventually run.

**Interview angle:** "How does the kernel prevent user-space starvation from network floods?" — ksoftirqd is the answer.

---

## 2.7 Work Queues — Process-Context Deferral

**What:** Deferred work that runs in kernel thread context. Default threads named `events/N`. Can create custom threads with `create_workqueue()`.

**Why:** The only mechanism that allows deferred work to sleep. Needed for memory allocation (`GFP_KERNEL`), semaphore acquisition, block I/O, filesystem operations.

**Key limitation:** Cannot access user-space memory (no user-space memory map for kernel threads, unlike syscall context).

**What breaks if misunderstood:** Using `flush_scheduled_work()` for delayed work — it does NOT flush delayed work. Must use `cancel_delayed_work()` for that.

---

## 2.8 local_bh_disable / enable

**What:** Disables all softirq and tasklet processing on the local CPU.

**Mechanism:** Uses the `preempt_count` field in `thread_info`. Increments by `SOFTIRQ_OFFSET` on disable, decrements on enable. When it reaches zero, pending softirqs are checked and run.

**Key:** Calls are nestable — only the final `local_bh_enable()` actually re-enables bottom halves.

**Does NOT affect work queues** — they run in process context and have no asynchronous execution concern.

---

# SECTION 3: Memory Map

```
Chapter 8 — Bottom Halves and Deferring Work
│
├── WHY BOTTOM HALVES?
│   ├── Interrupt handlers are too constrained
│   │   ├── Run with IRQs disabled (at least current line)
│   │   ├── Cannot sleep or block
│   │   ├── Must be fast to minimize latency
│   │   └── Asynchronous — interrupt arbitrary code
│   └── Solution: split work into fast top half + deferred bottom half
│
├── HISTORICAL MECHANISMS (REMOVED)
│   ├── BH (Bottom Half)
│   │   ├── 32 statically defined, globally serialized
│   │   ├── Terrible SMP scalability
│   │   └── Removed in 2.5
│   └── Task Queues
│       ├── Named queues (scheduler, timer, immediate, etc.)
│       ├── Messy interface, arbitrary abstractions
│       └── Replaced by work queues in 2.5
│
├── SOFTIRQS
│   ├── Statically defined at compile time (max 32, currently 9)
│   ├── softirq_vec[NR_SOFTIRQS] array
│   ├── Types (by priority 0-8):
│   │   HI, TIMER, NET_TX, NET_RX, BLOCK, TASKLET, SCHED, HRTIMER, RCU
│   ├── Registration: open_softirq(index, handler)
│   ├── Raising: raise_softirq() / raise_softirq_irqoff()
│   ├── Execution: do_softirq() → __do_softirq()
│   │   └── Bitmask loop over softirq_vec
│   ├── NO serialization — same type runs on multiple CPUs
│   └── Require per-CPU data or explicit locks
│
├── TASKLETS
│   ├── Built on top of softirqs (HI_SOFTIRQ + TASKLET_SOFTIRQ)
│   ├── tasklet_struct {next, state, count, func, data}
│   ├── Per-CPU lists: tasklet_vec, tasklet_hi_vec
│   ├── State: 0, TASKLET_STATE_SCHED, TASKLET_STATE_RUN
│   ├── count field: 0=enabled, nonzero=disabled
│   ├── Scheduling: tasklet_schedule() / tasklet_hi_schedule()
│   ├── GUARANTEE: same tasklet never runs concurrently
│   ├── Handled by tasklet_action() / tasklet_hi_action()
│   └── APIs: DECLARE_TASKLET, tasklet_init, tasklet_disable/enable, tasklet_kill
│
├── KSOFTIRQD
│   ├── Per-CPU kernel threads (ksoftirqd/N)
│   ├── Runs at nice 19 (lowest priority)
│   ├── Woken when do_softirq() sees re-activated softirq
│   ├── Solves: user-space starvation vs. softirq starvation dilemma
│   └── Calls do_softirq() in loop, yields to scheduler as needed
│
├── WORK QUEUES
│   ├── Runs in process context (kernel threads)
│   ├── CAN SLEEP — the critical differentiator
│   ├── Default worker threads: events/N
│   ├── Data structures:
│   │   ├── workqueue_struct (per type, contains array of cpu_workqueue_struct)
│   │   ├── cpu_workqueue_struct (per CPU per type, has worklist + lock + thread)
│   │   └── work_struct (per deferred function: data, entry, func)
│   ├── APIs:
│   │   ├── DECLARE_WORK / INIT_WORK (create work)
│   │   ├── schedule_work() / schedule_delayed_work()
│   │   ├── queue_work() / queue_delayed_work() (custom queue)
│   │   ├── flush_scheduled_work() / flush_workqueue()
│   │   ├── cancel_delayed_work()
│   │   └── create_workqueue() / destroy_workqueue()
│   └── Cannot access user-space memory
│
├── CHOOSING A BOTTOM HALF
│   ├── Need to sleep? → Work Queue (only option)
│   ├── High frequency, per-CPU data? → Softirq
│   └── Everything else? → Tasklet (default choice for drivers)
│
└── DISABLING BOTTOM HALVES
    ├── local_bh_disable() — increments preempt_count by SOFTIRQ_OFFSET
    ├── local_bh_enable() — decrements, runs pending BHs when count=0
    ├── Nestable calls
    └── Does NOT affect work queues
```

---

# SECTION 4: Mental Models

## 4.1 The Restaurant Analogy (Top Half / Bottom Half)

**Model:** A waiter taking an order at a restaurant.

- **Top half (interrupt handler):** Waiter rushes to the customer's table, quickly writes down the order, and tells the kitchen "Order received!" The waiter cannot stay there for 20 minutes cooking the food — other customers are waiting.
- **Bottom half:** The kitchen (running in the background with all lights on) actually prepares the meal when convenient.

**Correspondence:**
- Waiter acknowledging customer = interrupt handler acknowledging hardware
- Writing the order = copying data from hardware register to kernel memory
- Kitchen cooking = bottom half processing the data
- "Kitchen is closed" (restaurant on fire) = IRQs disabled
- Kitchen operates normally = IRQs enabled, bottom half running

**Where it breaks:** The kitchen can only "cook" one dish of the same type at a time (tasklet serialization). But multiple kitchens can cook simultaneously if they're different chefs (softirqs on multiple CPUs).

---

## 4.2 The Post Office Analogy (Three Mechanisms)

- **Softirq:** An urgent courier (runs immediately, no guarantee only one is active at a time, multiple couriers can carry identical packages simultaneously — requires you to track your own inventory/locks)
- **Tasklet:** A standard courier service with a rule: only one delivery of your specific package type at a time (serialized, easier to reason about)
- **Work queue:** Regular postal service (works during normal business hours, can wait in line, can sleep, but slower)

**Where it breaks:** Work queues don't run "later at a vague time" — they run in a dedicated worker thread that wakes up when work is enqueued, which is reasonably prompt.

---

## 4.3 The Thread Safety Color Code

Think of execution contexts as having colors:
- **Red (IRQ-disabled):** interrupt handler with `IRQF_DISABLED`
- **Orange (softirq context):** softirq and tasklet handlers
- **Green (process context):** work queue handlers, normal kernel code

Rules: Red can preempt Orange and Green. Orange can preempt Green. Green is the safest — can use all synchronization primitives including sleeping ones.

**Where it breaks:** Green code in work queues still cannot access user memory (unlike syscall-context Green code).

---

## 4.4 ksoftirqd as a Pressure Relief Valve

Imagine a pipe with water flowing in (softirqs arriving). Normally, the pipe handles flow fine. But if self-re-activating softirqs create a flood:
- **Valve without pressure relief (naive approach 1):** Process everything inline → pipe bursts (user-space starvation)
- **Valve that shuts off (naive approach 2):** Wait for next interrupt → backpressure builds (softirq starvation)
- **Pressure relief valve (ksoftirqd):** When pressure exceeds threshold, overflow goes to a low-priority side channel that drains when the main pipe is free.

---

## 4.5 local_bh_disable() as a Nested Counter

Think of it like a `mutex` with a depth counter:
```
depth=0 → bottom halves enabled
local_bh_disable() → depth=1 → BH disabled
local_bh_disable() → depth=2 → BH still disabled
local_bh_enable()  → depth=1 → BH still disabled
local_bh_enable()  → depth=0 → BH enabled, pending BHs run now
```
The actual counter is `preempt_count` in `thread_info`, offset by `SOFTIRQ_OFFSET`.

**Where it breaks:** This is a per-CPU (per-task) counter. It does not disable bottom halves on other CPUs.

---

# SECTION 5: First-Principles Explanation

## 5.1 Why Interrupt Handlers Cannot Do Everything

**The constraint:** When an interrupt fires, the CPU saves state and jumps to the handler. To prevent re-entrant interruptions from corrupting handler state, at minimum the current IRQ line is masked. With `IRQF_DISABLED`, ALL IRQs on the local CPU are masked.

**The problem this creates:** While IRQs are masked, the system cannot receive new hardware events. A network card cannot signal "new packet arrived." The keyboard controller cannot signal "key pressed." The longer the handler runs, the more events are missed or delayed.

**What would happen without bottom halves:** Either interrupt handlers would be extremely slow (killing system responsiveness) or they would miss hardware events (losing data, corrupting device state).

**The forced design:** Interrupt handlers MUST be fast and minimal. Everything that doesn't require immediate atomic response to hardware MUST be deferred.

---

## 5.2 Why Softirqs Must Be Statically Defined

**The constraint:** Softirqs are represented by bits in a 32-bit bitmask (`local_softirq_pending()`). The bitmask is per-CPU and checked atomically. The `softirq_vec` array is indexed by these bit positions.

**The consequence:** You cannot add entries at runtime — the array is static, the bitmask is fixed-width. This limits softirqs to a maximum of 32 and requires compile-time definition.

**The trade-off:** Static definition enables the zero-overhead bitmask scan in `__do_softirq()` — a tight loop over at most 32 known entries. No dynamic dispatch overhead. No locking on the vector itself.

**Alternative design:** A dynamic linked list (like task queues) would allow runtime registration but would require locking and have higher overhead in the critical path.

---

## 5.3 Why Tasklets Cannot Run the Same Type Concurrently

**The constraint:** Device drivers are written by thousands of engineers. Most driver code is not designed for true SMP parallelism within the same code path. If two instances of the same interrupt handler ran simultaneously, the driver's shared data would be corrupted.

**The design decision:** Guarantee that a given tasklet instance runs on exactly one CPU at a time. The `TASKLET_STATE_RUN` flag (checked atomically) enforces this. CPU1 finds the flag set, skips execution, and reschedules.

**The trade-off:** Safety over maximum scalability. Tasklets sacrifice the ability to run the same handler in parallel, gaining a simpler programming model. For drivers that don't need parallelism within their own handler, this is the correct trade-off.

**What would happen without it:** Two CPUs simultaneously running the same NIC driver's receive handler, both modifying the same receive ring buffer without locks — corrupted network data.

---

## 5.4 Why Work Queues Use Kernel Threads

**The constraint:** Softirqs and tasklets run in "interrupt context" (atomic context). In atomic context, the scheduler cannot preempt you in a controlled way, and sleeping is illegal because the kernel has no safe place to resume.

**The problem:** Many useful operations (memory allocation with GFP_KERNEL, file I/O, semaphore acquisition, waiting for device responses) inherently block — they sleep until a condition is met.

**The forced design:** If you need to sleep, you MUST be in a schedulable process context. The kernel thread approach: create a dedicated thread that sits in a wait queue, is woken when work arrives, processes the work in full process context, then sleeps again.

**The cost:** Context switches. Creating worker threads has setup overhead. The `events/N` threads are shared to amortize this cost. Custom threads only make sense for high-volume, performance-critical work.

---

## 5.5 The ksoftirqd Compromise — Why Neither Extreme Works

**Constraint 1 (always process):** Under heavy network load, `NET_RX_SOFTIRQ` can re-raise itself every time it runs. Processing inline creates an infinite loop that starves user-space.

**Constraint 2 (defer to next interrupt):** On a system receiving no interrupts (idle CPU), a re-raised softirq would never execute. Even with interrupts, delaying until the next interrupt introduces unnecessary latency.

**The solution's elegance:** `ksoftirqd` runs at nice 19 — the absolute lowest CPU scheduling priority. User-space processes at any positive nice value will preempt it. Critical kernel threads preempt it. But when the system is truly idle, it runs promptly. This satisfies both constraints simultaneously.

---

# SECTION 6: Deep Dive by Major Concept

---

## 6.1 Softirqs

### A. What It Is
Softirqs are the lowest-level bottom-half mechanism: a fixed array of up to 32 handler functions, selected by bit position in a per-CPU bitmask, executed with interrupts enabled but without sleeping.

### B. Why It Exists
Maximum performance deferred interrupt processing. The networking stack and block layer handle millions of events per second. The overhead of tasklet serialization checks or work queue thread wakeups would be measurable. Softirqs provide bare-metal deferred processing with zero serialization overhead.

### C. Core Mechanism (Step by Step)
```
1. Interrupt fires → top half runs
2. Top half calls raise_softirq(NET_RX_SOFTIRQ)
   └── Sets bit 3 in __softirq_pending (per-CPU bitmask)
   └── Disables IRQs briefly to atomically set the bit
3. Top half returns
4. Kernel checks for pending softirqs (do_softirq())
5. __do_softirq() runs:
   a. pending = local_softirq_pending()  [reads bitmask]
   b. set_softirq_pending(0)             [clears bitmask atomically]
   c. Loop: for each set bit N → softirq_vec[N].action(h)
   d. After loop: check if new softirqs raised → wake ksoftirqd if so
```

### D. Important APIs/Structs/Macros

```c
/* Structure */
struct softirq_action {
    void (*action)(struct softirq_action *);
};
static struct softirq_action softirq_vec[NR_SOFTIRQS];  /* kernel/softirq.c */

/* Registration (at boot/module init) */
void open_softirq(int nr, void (*action)(struct softirq_action *));
// nr: index from enum in <linux/interrupt.h>
// action: handler function pointer
// PITFALL: must be called before the softirq is ever raised

/* Raising */
void raise_softirq(unsigned int nr);           // disables IRQs, sets bit, restores IRQs
void raise_softirq_irqoff(unsigned int nr);    // IRQs already disabled — optimization
// PITFALL: raise_softirq_irqoff() requires IRQs disabled by caller

/* Execution */
void do_softirq(void);       // checks pending, calls __do_softirq()
// Called automatically on IRQ return, or manually by networking subsystem
```

**Softirq enum (priority order):**
```c
enum {
    HI_SOFTIRQ = 0,       // High-priority tasklets
    TIMER_SOFTIRQ,        // Kernel timers
    NET_TX_SOFTIRQ,       // Network transmit
    NET_RX_SOFTIRQ,       // Network receive
    BLOCK_SOFTIRQ,        // Block devices
    TASKLET_SOFTIRQ,      // Normal tasklets
    SCHED_SOFTIRQ,        // Scheduler
    HRTIMER_SOFTIRQ,      // High-resolution timers
    RCU_SOFTIRQ,          // RCU lock processing
    NR_SOFTIRQS
};
```

**Pitfalls:**
- Adding a new softirq requires editing the enum AND `open_softirq()` at boot — no runtime registration
- Handler receives `struct softirq_action *` pointer (not void *) — allows future struct extension
- MUST NOT sleep in softirq handler
- Shared data between same-type softirqs running on different CPUs requires locking or per-CPU data

### E. Source Code Orientation
```
kernel/softirq.c          — softirq_vec, do_softirq(), __do_softirq(), ksoftirqd
include/linux/interrupt.h — softirq_action struct, enum, raise_softirq declarations
include/asm/softirq.h     — local_bh_disable/enable (arch-specific)
net/core/dev.c            — open_softirq(NET_TX_SOFTIRQ, ...) registration example
```

### F. Runtime Behavior
- Softirqs run on the CPU that raised them
- `__do_softirq()` executes up to 10 iterations (in modern kernels) before waking ksoftirqd
- Two identical softirqs CAN run simultaneously on CPU0 and CPU1
- A softirq running on CPU0 does NOT block the same softirq on CPU1

### G. Debugging View
```bash
# View softirq counts per CPU
cat /proc/softirqs

# Output example:
#            CPU0       CPU1
# HI:           0          0
# TIMER:     12345      11234
# NET_TX:     1234       1234
# NET_RX:    54321      53210
# ...

# View ksoftirqd threads
ps aux | grep ksoftirqd
# or
cat /proc/$(pgrep ksoftirqd/0)/status

# Perf profiling
perf top -e softirqs:*
```

### H. Interview Lens
- **Q:** "Why can't I call `kmalloc(GFP_KERNEL)` in a softirq handler?"
  - **A:** GFP_KERNEL can sleep (may wait for memory reclaim). Softirqs run in atomic context where sleeping would leave the CPU in an inconsistent state with no scheduler able to safely resume.
- **Q:** "What happens if NET_RX_SOFTIRQ raises itself while running?"
  - **A:** The new raise sets the pending bit again. After the current iteration of `__do_softirq()` completes, if iterations exceed the limit or time budget, `ksoftirqd` is woken to handle the rest.

### I. Memory Hook
**"Softirq = Static, Simultaneous, Super-fast"** — Static definition, Simultaneous execution on multiple CPUs, fastest bottom-half path.

---

## 6.2 Tasklets

### A. What It Is
Tasklets are a driver-friendly bottom-half mechanism built on top of softirqs (`HI_SOFTIRQ` and `TASKLET_SOFTIRQ`), providing dynamic creation and a serialization guarantee: the same tasklet never runs concurrently.

### B. Why It Exists
Most device drivers don't need or want true per-CPU parallelism within their own interrupt handler. Tasklets give drivers a simple "run this function later, once" semantic without requiring per-CPU data structures or complex locking.

### C. Core Mechanism (Step by Step)
```
SCHEDULING:
1. Driver calls tasklet_schedule(&my_tasklet)
2. Check TASKLET_STATE_SCHED — if already set, return (already pending)
3. Set TASKLET_STATE_SCHED
4. Disable local IRQs
5. Add tasklet to head of per-CPU tasklet_vec linked list
6. raise_softirq_irqoff(TASKLET_SOFTIRQ)   [marks TASKLET_SOFTIRQ pending]
7. Restore IRQs

EXECUTION (when TASKLET_SOFTIRQ fires, tasklet_action() runs):
1. Disable local IRQs
2. Grab tasklet_vec list for this CPU, set it to NULL (claim the list)
3. Re-enable local IRQs
4. For each tasklet in list:
   a. If TASKLET_STATE_RUN is set → skip (running on another CPU), reschedule
   b. Set TASKLET_STATE_RUN (claim exclusive execution)
   c. Check count == 0 (enabled?) → if not, skip
   d. Clear TASKLET_STATE_SCHED
   e. Call tasklet->func(tasklet->data)
   f. Clear TASKLET_STATE_RUN
5. Repeat until list empty
```

### D. Important APIs/Structs/Macros

```c
/* Structure */
struct tasklet_struct {
    struct tasklet_struct *next;  /* linked list */
    unsigned long state;          /* TASKLET_STATE_SCHED | TASKLET_STATE_RUN */
    atomic_t count;               /* 0=enabled, >0=disabled */
    void (*func)(unsigned long);  /* handler */
    unsigned long data;           /* argument to handler */
};

/* Static creation (compile time) */
DECLARE_TASKLET(name, func, data)          // created enabled (count=0)
DECLARE_TASKLET_DISABLED(name, func, data) // created disabled (count=1)

/* Dynamic creation (runtime) */
void tasklet_init(struct tasklet_struct *t,
                  void (*func)(unsigned long),
                  unsigned long data);

/* Scheduling */
void tasklet_schedule(struct tasklet_struct *t);    // normal priority
void tasklet_hi_schedule(struct tasklet_struct *t); // high priority (HI_SOFTIRQ)

/* Enable/Disable */
void tasklet_disable(struct tasklet_struct *t);         // waits if currently running
void tasklet_disable_nosync(struct tasklet_struct *t);  // immediate, UNSAFE
void tasklet_enable(struct tasklet_struct *t);

/* Removal */
void tasklet_kill(struct tasklet_struct *t);  // MUST be in process context (sleeps!)
```

**Pitfalls:**
- `tasklet_kill()` sleeps — NEVER call from interrupt/softirq context
- `tasklet_disable_nosync()` is "usually not safe" (book's words) — avoid unless you know the tasklet cannot be running
- Handler signature is `void handler(unsigned long data)` — not `void *`, note the type
- A tasklet scheduled while running will run AGAIN after current execution completes
- After `DECLARE_TASKLET_DISABLED`, must call `tasklet_enable()` before scheduling

### E. Source Code Orientation
```
kernel/softirq.c              — tasklet_vec, tasklet_hi_vec, tasklet_action(),
                                tasklet_hi_action(), tasklet_schedule()
include/linux/interrupt.h     — tasklet_struct, DECLARE_TASKLET macros,
                                TASKLET_STATE_* constants
```

### F. Runtime Behavior
```
CPU0                          CPU1
----                          ----
tasklet_schedule(&t)          (idle)
TASKLET_SOFTIRQ raised
...
tasklet_action() runs
  set TASKLET_STATE_RUN
  t.func(t.data)             tasklet_schedule(&t) called
                               TASKLET_STATE_SCHED set
                               re-added to tasklet_vec/1
  clear TASKLET_STATE_RUN
                             tasklet_action() on CPU1
                               TASKLET_STATE_RUN not set → runs t.func
```

### G. Debugging View
```bash
# Tasklets are behind TASKLET_SOFTIRQ and HI_SOFTIRQ in /proc/softirqs
cat /proc/softirqs | grep -E "HI|TASKLET"

# In kernel with CONFIG_DEBUG_SHIRQ or lockdep, tasklet issues show in dmesg
dmesg | grep -i "tasklet"

# For per-driver tasklet status, add tracepoints in driver code
# kernel/softirq.c has trace_tasklet_entry/exit in newer kernels
```

### H. Interview Lens
- **Q:** "A tasklet is scheduled on CPU0 while already running on CPU1. What happens?"
  - **A:** `tasklet_action()` on CPU0 finds `TASKLET_STATE_RUN` set (by CPU1). It skips the tasklet and re-adds it to the list (`reschedule`). When CPU1 finishes and clears `TASKLET_STATE_RUN`, the tasklet will run again on whichever CPU processes the pending list.
- **Q:** "Why are tasklets preferred over softirqs for most drivers?"
  - **A:** Simpler programming model (no need for per-CPU data), dynamic creation/destruction, serialization guarantee eliminates most concurrency concerns within the handler.

### I. Memory Hook
**"Tasklet = Softirq + One-at-a-time guarantee + Dynamic creation"**

---

## 6.3 Work Queues

### A. What It Is
Work queues are a deferred-work mechanism that executes work items in kernel thread context (process context), allowing the work handler to sleep, block on semaphores, allocate memory with `GFP_KERNEL`, and perform I/O.

### B. Why It Exists
The fundamental capability divide: softirqs/tasklets cannot sleep (atomic context), but many driver operations must sleep. Work queues bridge this gap by providing a "run later in a real thread" semantic.

### C. Core Mechanism (Step by Step)
```
CREATING AND QUEUING WORK:
1. INIT_WORK(&work, handler, data)    [initialize work_struct]
2. schedule_work(&work)               [adds to events/N worklist]
   └── queues work_struct to cpu_workqueue_struct.worklist
   └── wakes the worker thread (events/N) via wait queue

WORKER THREAD LIFECYCLE (worker_thread()):
1. Mark self TASK_INTERRUPTIBLE, add to wait queue
2. worklist empty? → schedule() → sleep
3. worklist non-empty? → mark TASK_RUNNING, remove from wait queue
4. run_workqueue(cwq):
   a. list_entry() → get work_struct from head of worklist
   b. f = work->func
   c. list_del_init() → remove from list
   d. work_clear_pending()
   e. f(work)          ← actual work executes here, in process context
   f. repeat until list empty
5. goto 1
```

### D. Important APIs/Structs/Macros

```c
/* Core structures */
struct work_struct {
    atomic_long_t data;
    struct list_head entry;
    work_func_t func;           /* void func(struct work_struct *) */
};

struct cpu_workqueue_struct {
    spinlock_t lock;            /* protects worklist */
    struct list_head worklist;  /* pending work_struct items */
    wait_queue_head_t more_work;
    struct work_struct *current_struct;
    struct workqueue_struct *wq;
    task_t *thread;             /* the kernel thread */
};

struct workqueue_struct {
    struct cpu_workqueue_struct cpu_wq[NR_CPUS];
    struct list_head list;
    const char *name;
    int singlethread;
    int freezeable;
    int rt;
};

/* Static work creation */
DECLARE_WORK(name, func, data);           /* compile-time */

/* Dynamic work creation */
INIT_WORK(struct work_struct *work,
          void (*func)(void *),
          void *data);

/* Handler prototype */
void work_handler(void *data);

/* Scheduling (default events queue) */
int schedule_work(struct work_struct *work);
int schedule_delayed_work(struct work_struct *work, unsigned long delay);

/* Flushing */
void flush_scheduled_work(void);          /* waits for all events queue work */
int cancel_delayed_work(struct work_struct *work);  /* cancels delayed (not yet due) */
// PITFALL: flush_scheduled_work() does NOT flush delayed work

/* Custom queues */
struct workqueue_struct *create_workqueue(const char *name);
void destroy_workqueue(struct workqueue_struct *wq);
int queue_work(struct workqueue_struct *wq, struct work_struct *work);
int queue_delayed_work(struct workqueue_struct *wq,
                       struct work_struct *work, unsigned long delay);
void flush_workqueue(struct workqueue_struct *wq);
```

**Pitfalls:**
- Work handlers CANNOT access user-space memory (no user mmap for kernel threads)
- `flush_scheduled_work()` only flushes `schedule_work()` items, NOT `schedule_delayed_work()` items whose delay hasn't expired
- `create_workqueue()` creates one thread PER CPU — use only when truly needed
- Work handlers run with interrupts enabled and no locks held (clean state)
- Module unload MUST call `flush_scheduled_work()` (or `cancel_delayed_work()` + `flush`) to prevent use-after-free of work structs

### E. Source Code Orientation
```
kernel/workqueue.c            — All implementation: workqueue_struct,
                                cpu_workqueue_struct, worker_thread(),
                                run_workqueue(), create_workqueue()
include/linux/workqueue.h     — work_struct, DECLARE_WORK, INIT_WORK,
                                schedule_work, queue_work declarations
```

### F. Runtime Behavior
```
CPU0                                    events/0 thread
----                                    ---------------
schedule_work(&work)                    (sleeping in TASK_INTERRUPTIBLE)
  → adds work to cpu_wq[0].worklist
  → wake_up(&cpu_wq[0].more_work)
                                        wakes up
                                        → TASK_RUNNING
                                        → run_workqueue()
                                           → work->func(work)   [SLEEPS OK]
                                        → back to sleep
```

### G. Debugging View
```bash
# List worker threads
ps aux | grep "events/"
# or in newer kernels: kworker/0:0, kworker/1:0, etc.

# Check workqueue stats (newer kernels with CONFIG_WQ_WATCHDOG)
cat /sys/kernel/debug/workqueue/*/stats 2>/dev/null

# Detect workqueue stalls
dmesg | grep "workqueue.*stall"

# In older 2.6: events/N threads visible via ps
ps -eo pid,comm | grep events
```

### H. Interview Lens
- **Q:** "When would you use a work queue instead of a tasklet?"
  - **A:** When the deferred work needs to sleep — for example, allocating memory with `GFP_KERNEL`, acquiring a mutex/semaphore, waiting for I/O completion, or calling any function that could block.
- **Q:** "Can a work queue handler access user-space memory?"
  - **A:** No. Kernel threads don't have a user-space memory map. User memory is only accessible when running in syscall or exception context on behalf of a user process.

### I. Memory Hook
**"Work Queue = Deferred work + Kernel Thread + CAN SLEEP"**

---

## 6.4 ksoftirqd

### A. What It Is
Per-CPU kernel threads (`ksoftirqd/N`) that process pending softirqs (and thus tasklets) when the kernel detects excessive softirq re-activation that would otherwise starve user-space.

### B. Why It Exists
Self-reactivating softirqs (especially networking) combined with inline processing creates a livelock-like condition. ksoftirqd provides a safety valve: move overflow processing to a schedulable thread at nice 19, preserving system responsiveness.

### C. Core Mechanism
```c
// Pseudo-code for ksoftirqd main loop
for (;;) {
    if (!softirq_pending(cpu))
        schedule();                      // nothing to do, sleep
    set_current_state(TASK_RUNNING);
    while (softirq_pending(cpu)) {
        do_softirq();                    // process pending softirqs
        if (need_resched())
            schedule();                  // yield if higher-priority work exists
    }
    set_current_state(TASK_INTERRUPTIBLE);
}
```

**When is ksoftirqd woken?** When `do_softirq()` detects that a softirq re-raised itself during processing (i.e., after clearing the bitmask, new bits were set).

### D. Debugging View
```bash
# Check ksoftirqd scheduling/CPU usage
top -p $(pgrep -d, ksoftirqd)

# Count softirq processing events
watch -n1 cat /proc/softirqs

# If ksoftirqd is consuming significant CPU, the system is under heavy interrupt load
# Common cause: network flood, misconfigured interrupt coalescing
```

### E. Interview Lens
- **Q:** "What is ksoftirqd and why does it exist at nice 19?"
  - **A:** It's a per-CPU kernel thread that handles overflow softirq processing. Nice 19 (lowest priority) ensures it doesn't starve user-space — it only runs when the CPU is otherwise idle or when no higher-priority work exists.

### F. Memory Hook
**"ksoftirqd = Softirq overflow handler at lowest priority — starves nobody, serves everybody"**

---

## 6.5 local_bh_disable / local_bh_enable

### A. What It Is
Functions that disable/enable bottom-half (softirq + tasklet) processing on the local CPU. Work queue processing is unaffected.

### B. Mechanism
Uses `preempt_count` in `thread_info`:
```c
void local_bh_disable(void) {
    current_thread_info()->preempt_count += SOFTIRQ_OFFSET;
}
void local_bh_enable(void) {
    current_thread_info()->preempt_count -= SOFTIRQ_OFFSET;
    if (!preempt_count() && softirq_pending(smp_processor_id()))
        do_softirq();   // run any pending BHs that accumulated
}
```
The same `preempt_count` field is used by kernel preemption — this shared counter means "this task is in an atomic section."

### C. Pitfalls
- Must always be paired — asymmetric calls corrupt the counter
- Does NOT disable bottom halves on other CPUs
- Does NOT affect work queues
- If BH fires on another CPU while local BH is disabled on this CPU — that's fine and expected
- When `local_bh_enable()` decrements to zero AND there are pending softirqs → they run immediately

### D. Interview Lens
- **Q:** "What's the relationship between `local_bh_disable()` and kernel preemption?"
  - **A:** Both use the same `preempt_count` field. Incrementing it (by any mechanism — `local_bh_disable`, `preempt_disable`, or entering a spinlock) marks the current task as being in an atomic section. This unified counter simplifies atomic context detection and is used by `BUG_ON(in_atomic())` style checks.

---

# SECTION 7: Interview Cheat Sheet

## Beginner Questions

**Q: What is a bottom half in Linux?**
- **30-second answer:** The deferred portion of interrupt processing. When an interrupt fires, the kernel runs a fast top half (interrupt handler) to acknowledge hardware and save critical data, then defers remaining work to a bottom half that runs later with interrupts enabled.
- **2-minute answer:** Hardware interrupts must be handled quickly because they run with IRQs partially or fully disabled. The interrupt handler (top half) acknowledges the hardware, copies data from device registers, and marks a bottom half as pending. The bottom half — which can be a softirq, tasklet, or work queue — runs later when interrupts are re-enabled, handling the bulk of the processing. This split keeps interrupt latency low while still processing all the work.

**Q: What are the three bottom-half mechanisms in Linux 2.6?**
- Softirqs, tasklets, and work queues. Softirqs are statically defined and can run concurrently on multiple CPUs. Tasklets are built on softirqs and are serialized per type. Work queues run in kernel thread context and can sleep.

**Q: Can a tasklet sleep?**
- No. Tasklets run in interrupt context (atomic context). Sleeping requires the scheduler to context-switch to another task, which is not safe in atomic context. Use a work queue if you need to sleep.

---

## Intermediate Questions

**Q: What is the difference between softirqs and tasklets?**
- **Expected answer:** Both run in interrupt context with IRQs enabled. Softirqs are statically defined at compile time; tasklets are dynamically created. The key runtime difference: two instances of the same softirq CAN run simultaneously on different CPUs (requiring per-CPU data or locking). Two instances of the same tasklet NEVER run simultaneously — the kernel uses `TASKLET_STATE_RUN` to enforce this. Tasklets are essentially softirqs with a serialization guarantee.
- **Follow-up trap:** "Does tasklet serialization mean no locking is needed?" — No! Two DIFFERENT tasklets can run concurrently on different CPUs. If they share data, locking is still required.

**Q: Explain the ksoftirqd design and why it exists.**
- **Expected answer:** `ksoftirqd` is a per-CPU kernel thread that processes softirqs when the system is overwhelmed. The problem: softirqs can re-raise themselves (e.g., networking `NET_RX_SOFTIRQ`). Processing all re-activated softirqs inline starves user-space. Deferring to the next interrupt starves softirqs on idle systems. Solution: when re-activation is excessive, wake `ksoftirqd` (nice 19). It runs with lowest priority, ensuring user-space isn't starved but softirqs eventually execute. On idle systems, it runs promptly.

**Q: When would you use a work queue over a tasklet?**
- When the deferred work must sleep — for example: `GFP_KERNEL` memory allocation, mutex/semaphore acquisition, performing I/O, waiting for a hardware response. If the work doesn't need to sleep, tasklets have lower overhead (no kernel thread wakeup/context switch).

**Q: What does `local_bh_disable()` actually do at the implementation level?**
- It increments `preempt_count` in `thread_info` by `SOFTIRQ_OFFSET`. This marks the current CPU as being in an atomic section. The corresponding `local_bh_enable()` decrements it and, if the count reaches zero with pending softirqs, executes them. The calls nest — only the final `local_bh_enable()` re-enables bottom halves.

---

## Advanced Questions

**Q: A softirq handler needs to share a per-subsystem data structure with another CPU running the same softirq. How do you protect it?**
- **Expected answer:** Per-CPU variables avoid locking entirely — each CPU has its own copy, no synchronization needed. If truly shared state is unavoidable, use a spinlock (not a mutex — can't sleep). The key insight is that most high-performance softirq users (networking) use per-CPU data structures specifically to eliminate lock contention.
- **Follow-up:** "Can you use a mutex inside a softirq?" — No. Mutexes can sleep. Softirqs are atomic context. Use spinlocks.

**Q: Explain the full lifecycle of a tasklet from interrupt to completion.**
- Interrupt fires → top half runs → `tasklet_schedule(&t)` called → checks `TASKLET_STATE_SCHED` not set → disables local IRQs → adds to per-CPU `tasklet_vec` → raises `TASKLET_SOFTIRQ` → enables IRQs → top half returns → `do_softirq()` called → `tasklet_action()` runs → grabs `tasklet_vec` list → for each tasklet: checks `TASKLET_STATE_RUN` (skip if set), sets `TASKLET_STATE_RUN`, checks `count==0`, clears `TASKLET_STATE_SCHED`, calls `func(data)`, clears `TASKLET_STATE_RUN`.

**Q: Why is it problematic to add too many softirqs to the system?**
- First, practical limit: only 32 slots exist. Second, and more important: softirqs provide no serialization, requiring each new one to be carefully designed for concurrent execution on multiple CPUs. The extra complexity increases the chance of bugs. Additionally, every additional softirq adds overhead to the `do_softirq()` loop and increases interrupt latency indirectly by extending BH processing time. New subsystems are almost always better served by tasklets.

**Q: What race condition does the following code have?**
```c
// In process context, modifying data also used by a tasklet:
data->count++;
```
- **Answer:** The tasklet could execute on another CPU simultaneously, also modifying `data->count`. Or a tasklet could fire on this CPU between a read and write of the 64-bit field. Fix: `local_bh_disable()` + lock, or use atomic operations. With SMP, also need the lock to serialize across CPUs since `local_bh_disable()` is only local.

---

## Scenario-Based Questions

**Q: A NIC driver's receive interrupt fires 100,000 times per second. The receive processing takes 50 microseconds. How would you architect the interrupt handling?**
- Top half: acknowledge interrupt, copy packet descriptor from DMA ring to skb (very fast, ~microseconds). Raise `NET_RX_SOFTIRQ`. Return.
- Bottom half: softirq (or tasklet for simpler drivers) processes the packet — parse headers, hand off to protocol stack. Since 50µs × 100k/s = 5 CPU seconds/second, if using a softirq with per-CPU queues (like NAPI), this scales across multiple CPUs.

**Q: Your driver's work queue handler occasionally hangs, preventing module unload. What's happening and how do you fix it?**
- The work handler is blocking (sleeping on a wait queue, for example) and never completing. Fix: (1) ensure `flush_scheduled_work()` is called before module unload, (2) add a completion mechanism so the handler can be signaled to exit, (3) use `cancel_delayed_work()` for any outstanding delayed work, (4) ensure the work handler has a timeout path.

---

## Common Interview Traps

| Trap | Correct Answer |
|------|---------------|
| "Tasklets can sleep because they run 'later'" | FALSE. Later ≠ process context. Tasklets are in interrupt context. |
| "local_bh_disable() protects against all concurrent access" | FALSE. Only on local CPU. Another CPU can still run tasklets. Also need a lock for SMP safety. |
| "flush_scheduled_work() waits for delayed work to complete" | FALSE. Delayed work not yet due is NOT flushed. Use cancel_delayed_work() for that. |
| "Creating a new softirq is easy" | FALSE. Requires enum modification, boot-time registration, careful SMP design, and is generally discouraged. |
| "Work queues can access user-space memory" | FALSE. No user-space mmap for kernel threads. |
| "same tasklet on two CPUs: impossible" | TRUE for the SAME tasklet. Two DIFFERENT tasklets can run on two CPUs simultaneously. |

---

# SECTION 8: Kernel Developer Notes

## A. Frequently Used APIs (with Context)

| API | Context Allowed | Can Sleep? | Notes |
|-----|----------------|-----------|-------|
| `raise_softirq()` | Any | No | Disables/restores IRQs internally |
| `raise_softirq_irqoff()` | IRQs already off | No | Caller must ensure IRQs disabled |
| `tasklet_schedule()` | Any | No | Disables local IRQs briefly |
| `tasklet_hi_schedule()` | Any | No | Higher-priority execution |
| `tasklet_disable()` | Process context preferred | Waits for running tasklet | Can block if tasklet currently running |
| `tasklet_disable_nosync()` | Any | No | Unsafe — can't verify tasklet not running |
| `tasklet_kill()` | Process context ONLY | YES | Sleeps waiting for tasklet to finish |
| `schedule_work()` | Any | No | Wakes worker thread, doesn't wait |
| `schedule_delayed_work()` | Any | No | Work fires after `delay` jiffies |
| `flush_scheduled_work()` | Process context ONLY | YES | Sleeps until all work completes |
| `cancel_delayed_work()` | Any | No | Cancels pending delayed work |
| `local_bh_disable()` | Any | No | Nestable, only local CPU |
| `local_bh_enable()` | Any | May run pending BHs | Check for pending softirqs on enable |

## B. Important Structs/Fields

```
softirq_action
  └── action: function pointer — handler receives (struct softirq_action *)

tasklet_struct
  ├── next:  linked list pointer (per-CPU list)
  ├── state: 0 | TASKLET_STATE_SCHED | TASKLET_STATE_RUN
  ├── count: atomic ref count (0=enabled)
  ├── func:  void (*)(unsigned long) — the handler
  └── data:  unsigned long — argument passed to func

work_struct
  ├── data:  atomic_long_t (flags + pointer)
  ├── entry: list_head for worklist
  └── func:  work_func_t — void (*)(struct work_struct *)

workqueue_struct
  ├── cpu_wq[NR_CPUS]: per-CPU worker state
  ├── name: thread name (e.g., "events")
  └── singlethread/freezeable/rt: behavioral flags

cpu_workqueue_struct
  ├── lock:           spinlock protecting worklist
  ├── worklist:       list_head of pending work_structs
  ├── more_work:      wait_queue for worker thread
  └── thread:         task_t * — the worker kernel thread
```

## C. Important Source Files

| File | Contents |
|------|----------|
| `kernel/softirq.c` | `softirq_vec[]`, `do_softirq()`, `__do_softirq()`, `open_softirq()`, `raise_softirq()`, `ksoftirqd` thread, `tasklet_action()`, `tasklet_vec` |
| `kernel/workqueue.c` | `workqueue_struct`, `cpu_workqueue_struct`, `worker_thread()`, `run_workqueue()`, `create_workqueue()`, `schedule_work()` |
| `include/linux/interrupt.h` | `softirq_action`, `tasklet_struct`, softirq enum, `DECLARE_TASKLET` macros, `raise_softirq()` declarations |
| `include/linux/workqueue.h` | `work_struct`, `workqueue_struct`, `DECLARE_WORK`, `INIT_WORK`, `schedule_work()` declarations |
| `include/asm/softirq.h` | Architecture-specific `local_bh_disable/enable()` implementations |
| `net/core/dev.c` | `open_softirq(NET_TX_SOFTIRQ, net_tx_action)` — usage example |

## D. Relevant Kernel Directories

```
kernel/          — softirq.c, workqueue.c (core implementation)
include/linux/   — interrupt.h, workqueue.h (API headers)
include/asm/     — softirq.h (arch-specific BH disable)
net/core/        — dev.c (NET_TX/RX softirq registration)
drivers/*/       — tasklet and work queue usage examples throughout
```

## E. Debugging Commands/Tools

```bash
# Softirq statistics per CPU
cat /proc/softirqs

# Interrupt statistics per CPU (top-half view)
cat /proc/interrupts

# View ksoftirqd threads
ps aux | grep ksoftirqd

# View work queue threads (events/N in 2.6, kworker/N in newer)
ps aux | grep events
ps aux | grep kworker

# High ksoftirqd CPU % → heavy BH load
top  # look for ksoftirqd/N at high CPU

# Trace softirq entry/exit (newer kernels with ftrace)
echo 1 > /sys/kernel/debug/tracing/events/irq/softirq_entry/enable
echo 1 > /sys/kernel/debug/tracing/events/irq/softirq_exit/enable
cat /sys/kernel/debug/tracing/trace

# Workqueue stall detection (newer kernels)
cat /sys/kernel/debug/workqueue/*/stats

# Kernel lockdep for BH locking issues
# Enable CONFIG_LOCKDEP, CONFIG_DEBUG_LOCKDEP in kernel config
# Violations appear in dmesg

# Check for sleeping in atomic bugs
# Enable CONFIG_DEBUG_ATOMIC_SLEEP
# Violations: "BUG: sleeping function called from invalid context"
```

## F. Common Mistakes Engineers Make

1. **Calling blocking functions in softirq/tasklet context** — `mutex_lock()`, `copy_to_user()`, `kmalloc(GFP_KERNEL)` all can sleep → kernel BUG.

2. **Calling `tasklet_kill()` from interrupt context** — It sleeps. Use `tasklet_disable_nosync()` if you must disable from atomic context.

3. **Assuming `local_bh_disable()` provides SMP protection** — It only disables on the local CPU. For SMP protection, you still need a spinlock.

4. **Not calling `flush_scheduled_work()` on module unload** — Work items hold a pointer to module code. If the module unloads while work is pending, the worker thread executes freed code → kernel crash.

5. **Using `flush_scheduled_work()` expecting it to flush delayed work** — It doesn't. Use `cancel_delayed_work()` for delayed work.

6. **Creating a new softirq when a tasklet would suffice** — Softirqs require careful per-CPU design, compile-time registration, and are harder to maintain. Always use tasklets unless profiling proves it's insufficient.

7. **Not handling data sharing between two different tasklets** — "The same tasklet won't run concurrently" does NOT mean "no two tasklets share data safely." Different tasklets CAN run concurrently; shared data needs proper locking.

8. **Accessing user-space memory from a work queue handler** — Work queue handlers run as kernel threads with no user-space mmap.

9. **Assuming work runs immediately** — `schedule_work()` wakes the worker thread but doesn't guarantee immediate execution. Use `flush_scheduled_work()` if ordering matters.

10. **Using GFP_KERNEL in a tasklet believing work queues are "too slow"** — This is a fundamental category error. If you need GFP_KERNEL, you MUST use a work queue. Performance concerns don't override correctness.

---

# SECTION 9: Revision Notes (One-Page Sheet)

## The 20% That Gives 80% Understanding

```
1. Top half = fast, atomic, IRQ context; Bottom half = deferred, IRQ-enabled
2. Three mechanisms: softirq, tasklet, work queue
3. Softirq: compile-time, no serialization, concurrent same-type on multi-CPU → needs per-CPU data
4. Tasklet: runtime, built on softirq, same-type NEVER concurrent → simpler locking
5. Work queue: kernel thread, CAN SLEEP, highest overhead, use for blocking operations
6. ksoftirqd: per-CPU, nice 19, handles overflow; solves starvation problem
7. local_bh_disable() = increment preempt_count; nestable; local CPU only
8. Work queues don't need local_bh_disable() — they're process context
```

## Must Memorize Exactly

| Item | Value/Fact |
|------|-----------|
| Max softirqs in system | 32 (currently 9 used) |
| Softirq array | `softirq_vec[NR_SOFTIRQS]` in `kernel/softirq.c` |
| Tasklet's softirqs | `HI_SOFTIRQ` (hi-priority) and `TASKLET_SOFTIRQ` (normal) |
| ksoftirqd nice value | 19 (lowest possible) |
| Default work queue thread names | `events/N` (one per CPU) |
| `local_bh_disable` mechanism | Increments `preempt_count` by `SOFTIRQ_OFFSET` |
| Softirq priority order | HI(0), TIMER(1), NET_TX(2), NET_RX(3), BLOCK(4), TASKLET(5), SCHED(6), HRTIMER(7), RCU(8) |
| Work queue handler can/cannot sleep | CAN sleep |
| Softirq/tasklet handler can/cannot sleep | CANNOT sleep |
| tasklet_kill() context | Process context ONLY (sleeps) |

## Conceptual Understanding Only (Don't Memorize Exact Syntax)

- The bitmask loop in `__do_softirq()` — understand it scans pending bits, don't memorize exact code
- The `worker_thread()` wait queue pattern — understand the sleep/wake/process cycle
- The `run_workqueue()` list traversal — understand it processes the list until empty
- The ksoftirqd loop structure — understand it yields to scheduler between iterations

## Easy-to-Confuse Items

| Confused Pair | How to Distinguish |
|--------------|-------------------|
| Softirq "raising" vs Tasklet "scheduling" | Both mean "mark pending." Different verbs, same concept. |
| `TASKLET_STATE_SCHED` vs `TASKLET_STATE_RUN` | SCHED = in queue, waiting. RUN = actively executing. |
| Same tasklet on two CPUs | NEVER. Different tasklets on two CPUs = YES, can happen. |
| `flush_scheduled_work()` for delayed work | WRONG. flush only handles schedule_work(). Delayed work needs cancel_delayed_work(). |
| `local_bh_disable()` on all CPUs | WRONG. LOCAL means this CPU only. |
| Work queue accessing user memory | WRONG. Kernel thread, no user mmap. |
| Softirq from interrupt context | Softirqs RUN in "softirq context" (not hardware IRQ context). Can be triggered from IRQ but execute separately. |

## 10-Minute Pre-Interview Revision

```
1. WHY: IRQ handlers are fast+atomic → defer rest to bottom half (IRQ-enabled)
2. THREE MECHANISMS:
   Softirq  = static, no serialization, max speed (networking)
   Tasklet  = dynamic, same-type serialized, most drivers
   WorkQueue = can sleep, kernel thread, highest overhead
3. KEY DIFFERENTIATOR: Can it sleep? Yes→WorkQueue. No→Softirq or Tasklet
4. Tasklet same-type serialization: TASKLET_STATE_RUN flag prevents concurrent execution
5. ksoftirqd: overflow safety valve, nice 19, per-CPU
6. local_bh_disable: preempt_count trick, local only, nestable
7. NEVER: sleep in softirq/tasklet, call tasklet_kill() in IRQ context,
          use GFP_KERNEL in tasklet, access user memory from work queue handler
8. flush_scheduled_work() ≠ flush delayed work (common trap)
```

---

# SECTION 10: Spaced-Repetition Flashcards

## Beginner Group

**Q: What is the purpose of a bottom half?**
A: To defer interrupt-related work that doesn't need to happen immediately in the interrupt handler (top half). Bottom halves run later with interrupts re-enabled, keeping interrupt latency low while still completing all necessary processing.

**Q: What are the three bottom-half mechanisms in Linux 2.6?**
A: Softirqs, tasklets, and work queues. Softirqs are static and low-level. Tasklets are built on softirqs and are the most common for drivers. Work queues run in process context and can sleep.

**Q: Can a tasklet sleep?**
A: No. Tasklets run in interrupt context (atomic context). Sleeping is illegal there — use a work queue instead.

**Q: What is ksoftirqd?**
A: A per-CPU kernel thread (ksoftirqd/N, one per CPU) that processes softirqs when the system is overwhelmed. It runs at nice 19 to prevent starving user-space while ensuring softirqs eventually execute.

**Q: What does local_bh_disable() do?**
A: Disables softirq and tasklet processing on the local CPU by incrementing the `preempt_count` field. Only affects the current CPU. Does not affect work queues.

**Q: What is the default work queue thread called?**
A: `events/N` where N is the CPU number (e.g., `events/0` on CPU 0). One thread per CPU.

**Q: Name two things a work queue handler CAN do that a tasklet CANNOT.**
A: Sleep (block), and allocate memory with `GFP_KERNEL` (which may sleep during memory reclaim).

---

## Intermediate Group

**Q: What is the key serialization difference between a softirq and a tasklet?**
A: Two instances of the same softirq CAN run concurrently on different CPUs simultaneously. Two instances of the same tasklet CANNOT — `TASKLET_STATE_RUN` prevents concurrent execution of the same tasklet type.

**Q: What data structure represents the array of all softirq handlers?**
A: `static struct softirq_action softirq_vec[NR_SOFTIRQS]` in `kernel/softirq.c`. Currently 9 softirqs are registered (max 32).

**Q: What fields does tasklet_struct have and what does each do?**
A: `next` (linked list), `state` (0/SCHED/RUN), `count` (0=enabled, >0=disabled), `func` (handler), `data` (argument to handler).

**Q: Walk through tasklet_schedule()'s steps.**
A: (1) Check if TASKLET_STATE_SCHED already set — if so, return. (2) Call __tasklet_schedule(). (3) Save state, disable local IRQs. (4) Add to head of per-CPU tasklet_vec. (5) Raise TASKLET_SOFTIRQ. (6) Restore IRQs.

**Q: How does local_bh_enable() know to run pending softirqs?**
A: After decrementing `preempt_count`, if the count reaches zero AND `softirq_pending()` returns true, it calls `do_softirq()` to execute pending softirqs that accumulated while BH was disabled.

**Q: What is the relationship between workqueue_struct and cpu_workqueue_struct?**
A: `workqueue_struct` represents one type of worker thread (e.g., "events") and contains an array of `cpu_workqueue_struct` — one per possible CPU. Each `cpu_workqueue_struct` represents one worker thread on one CPU of that type.

**Q: Why does flush_scheduled_work() NOT flush delayed work?**
A: `schedule_delayed_work()` items are not yet added to the worklist — they're in a timer. Only items already in the worklist (already-due work) are flushed. Use `cancel_delayed_work()` to cancel pending delayed items.

---

## Advanced Group

**Q: Two instances of NET_RX_SOFTIRQ are running simultaneously on CPU0 and CPU1. Both access a shared packet counter. What locking do you need?**
A: A spinlock (or atomic operation). Softirqs provide NO serialization — the same softirq type CAN run on multiple CPUs. Alternatively, use per-CPU counters to avoid locking entirely.

**Q: Explain the starvation dilemma that ksoftirqd solves.**
A: Softirqs can re-raise themselves. Processing them inline: heavy network traffic causes infinite softirq loop, starving user-space. Deferring to next interrupt: idle system never re-processes, adds latency. Solution: wake ksoftirqd at nice 19 to handle overflow. Low priority prevents user-space starvation; thread runs promptly on idle systems.

**Q: What does preempt_count represent and why is it shared between BH disable and kernel preemption?**
A: A per-task counter in `thread_info` representing the depth of "atomic sections." Any increment (from BH disable, spinlock, preempt_disable) marks the task as non-preemptible. Sharing one counter simplifies atomic context detection — `in_atomic()` just checks if `preempt_count != 0`. The `SOFTIRQ_OFFSET` is a specific bit range within the counter.

**Q: A module registers a tasklet in its init function. What must the module's exit function do?**
A: Call `tasklet_kill()` to wait for any running instance to complete and remove it from the pending queue. Then free any resources the tasklet references. If only disabling is sufficient, `tasklet_disable()` first, then cleanup. Failure to do this can result in the tasklet executing freed module code.

**Q: Why is open_softirq() called at runtime but softirqs are "statically defined"?**
A: The INDEX (enum position in `softirq_vec`) is statically defined at compile time by adding an entry to the enum in `<linux/interrupt.h>`. `open_softirq()` is the runtime registration that stores the handler function pointer in `softirq_vec[index]`. The static part is the slot reservation; the runtime part is filling in the handler.

**Q: Can you call schedule_work() from a softirq handler?**
A: Yes. `schedule_work()` only adds the work_struct to a list and wakes the worker thread — it does not sleep. It's safe from any context including atomic/softirq. The work itself will execute later in process context.

---

## Scenario-Based Group

**Q: Your network driver's IRQ fires, and you need to process received packets but the processing involves calling a function that might sleep. How do you architect this?**
A: Top half (interrupt handler): acknowledge hardware, copy packet pointers/descriptors to a per-CPU queue, call `schedule_work(&rx_work)`. Bottom half (work queue handler): process packets, call the potentially-sleeping functions. The work queue runs in process context, making sleeping legal.

**Q: A tasklet was scheduled 5 times before it ran. How many times will it execute?**
A: Once. `tasklet_schedule()` checks `TASKLET_STATE_SCHED` — if already set, it returns immediately without re-queuing. Multiple schedules before execution collapse into a single execution. (However, if it's scheduled WHILE running on another CPU, it will run once more after the current execution completes.)

**Q: You have process-context code and a tasklet both accessing the same linked list. How do you protect it?**
A: In process context: `local_bh_disable()` + `spin_lock()`. In the tasklet: `spin_lock()` only (BH is already disabled in tasklet context — IRQs are enabled but BH can't preempt itself). `local_bh_disable()` prevents the tasklet from firing on this CPU; the spinlock protects against access from another CPU.

**Q: Your driver creates a custom work queue. The system has 8 CPUs. How many kernel threads are created?**
A: 8. `create_workqueue()` creates one worker thread per online CPU. For a custom queue named "mydriver", you get `mydriver/0` through `mydriver/7`.

**Q: What happens if a softirq handler loops indefinitely re-raising itself on a system without ksoftirqd?**
A: User-space processes are never scheduled. The system becomes unresponsive. Keyboard and mouse input is ignored (though the interrupt handler still fires, the OS never processes the events). This is effectively a soft lockup. This is precisely why ksoftirqd exists.

---

# SECTION 11: Knowledge Graph

## Backward Dependencies (What This Chapter Relies On)

```
Chapter 8 — Bottom Halves
    │
    ├── Chapter 7 (Interrupt Handling / Top Halves)
    │   ├── request_irq(), free_irq() — how top halves are registered
    │   ├── IRQF_DISABLED — controls IRQ disable scope in top half
    │   └── Interrupt context — why bottom halves were needed
    │
    ├── Process context / Kernel threads (implicit)
    │   ├── work queues are kernel threads
    │   └── ksoftirqd is a kernel thread
    │
    ├── Atomic operations (referenced)
    │   └── atomic_t count in tasklet_struct
    │
    └── Per-CPU data (referenced as solution for softirq concurrency)
```

## Forward Dependencies (What This Chapter Enables)

```
Chapter 8 — Bottom Halves
    │
    ├── Chapter 9 (Kernel Synchronization — Introduction)
    │   └── Locking requirements established here:
    │       softirq: all shared data needs locks
    │       tasklet: inter-tasklet data needs locks
    │       work queue: normal process-context locking rules
    │
    ├── Chapter 10 (Kernel Synchronization Methods)
    │   ├── spin_lock_bh() — spinlock that also disables BH
    │   └── Correct patterns for BH + process context sharing
    │
    ├── Chapter 11 (Timers and Time Management)
    │   └── TIMER_SOFTIRQ, HRTIMER_SOFTIRQ — timers are bottom halves
    │
    └── Driver writing (throughout book)
        ├── NAPI (network) — uses softirqs
        ├── Block layer — BLOCK_SOFTIRQ
        └── Most device drivers — use tasklets or work queues
```

## Cross-Subsystem Interactions

```
Networking subsystem
    ├── NET_TX_SOFTIRQ → net_tx_action() [net/core/dev.c]
    ├── NET_RX_SOFTIRQ → net_rx_action() [net/core/dev.c]
    └── NAPI (New API) — polls instead of per-packet interrupts, uses softirqs

Block subsystem
    └── BLOCK_SOFTIRQ → blk_done_softirq() [block/blk-softirq.c]

Timer subsystem
    ├── TIMER_SOFTIRQ → run_timer_softirq() [kernel/timer.c]
    └── HRTIMER_SOFTIRQ → run_hrtimer_softirq() [kernel/hrtimer.c]

RCU subsystem
    └── RCU_SOFTIRQ → rcu_process_callbacks()

Scheduler
    └── SCHED_SOFTIRQ → run_rebalance_domains()

HI_SOFTIRQ
    └── Used for high-priority tasklets (tasklet_hi_schedule())
```

## Important Execution Chains

```
Chain 1: Hardware interrupt → tasklet execution
  IRQ fires
  → CPU jumps to interrupt handler (top half)
  → top half: tasklet_schedule(&t)
  → raise_softirq(TASKLET_SOFTIRQ)
  → top half returns
  → do_softirq() called by IRQ return path
  → tasklet_action() runs
  → t.func(t.data) executes

Chain 2: Hardware interrupt → work queue execution
  IRQ fires
  → top half: schedule_work(&work)
  → events/N thread woken
  → top half returns
  → events/N thread runs work->func(work)

Chain 3: Softirq overflow → ksoftirqd
  __do_softirq() runs
  → NET_RX_SOFTIRQ handler re-raises NET_RX_SOFTIRQ
  → iteration limit exceeded or re-activation detected
  → wakeup_softirqd()
  → ksoftirqd/N wakes up
  → calls do_softirq() in loop
  → yields via schedule() between iterations
```

## Where This Chapter Sits in the Kernel Big Picture

```
Hardware
    │  (interrupts)
    ▼
[Interrupt Controller] ──────────────────────────────────────────┐
    │                                                             │
    ▼                                                             │
[Top Half — Chapter 7]                                           │
  • Fast, atomic                                                  │
  • IRQs disabled                                                 │
  • Acknowledge hardware                                          │
  • Copy data                                                     │
  • raise_softirq() ──────────────────────────────────────┐      │
    │                                                      │      │
    ▼ (returns)                                            │      │
[IRQ Return Path]                                          │      │
    │                                                      ▼      │
    └──────────────────────────────────► [do_softirq()]          │
                                              │                   │
                                    ┌─────────┼──────────┐       │
                                    ▼         ▼          ▼       │
                              [Softirqs] [Tasklets] [ksoftirqd]  │
                              atomic    atomic      thread/nice19 │
                              context   context                   │
                                                                  │
                                         [Work Queues] ◄──────── │
                                         process context
                                         CAN sleep
    │
    ▼
[Kernel Synchronization — Chapters 9, 10]
  • Protects shared data accessed from BH contexts
  • spin_lock_bh(), local_bh_disable() + spinlock patterns
    │
    ▼
[Timers — Chapter 11]
  • TIMER_SOFTIRQ, HRTIMER_SOFTIRQ
  • schedule_delayed_work() uses timer internally
```

---

# SECTION 12: Final Retention Framework

## 5-Minute Review

Read these points and confirm you can explain each one aloud in 1 sentence:

1. Bottom halves exist because interrupt handlers must be fast and atomic.
2. Three mechanisms: softirq (static, concurrent), tasklet (dynamic, serialized per type), work queue (process context, can sleep).
3. Softirqs require per-CPU data or locking; tasklets serialize same-type automatically.
4. ksoftirqd prevents user-space starvation from self-reactivating softirqs.
5. `local_bh_disable()` uses `preempt_count`, is local-only, and is nestable.
6. Work queues cannot access user-space memory.
7. `flush_scheduled_work()` does NOT flush delayed work.

---

## 30-Minute Review

Work through these activities:

1. **Draw the execution chain** from hardware interrupt → tasklet execution → completion (from memory, then verify against Section 11).

2. **State the decision tree for choosing a bottom half:**
   - Does it need to sleep? → Work queue
   - Is it extremely high frequency and already uses per-CPU data? → Softirq
   - Default case? → Tasklet

3. **Explain ksoftirqd** to an imaginary colleague who doesn't know why it exists.

4. **Trace a work queue** from `INIT_WORK()` through `schedule_work()` to actual handler execution — what data structures are involved at each step?

5. **Quiz yourself** on the Beginner and Intermediate flashcard groups (Section 10).

6. **Write from memory** the `tasklet_struct` fields and what each does.

---

## 2-Hour Deep Review

1. **Read `kernel/softirq.c`** — focus on:
   - `softirq_vec` declaration
   - `open_softirq()` implementation
   - `__do_softirq()` — the bitmask loop
   - `tasklet_action()` and `tasklet_hi_action()` — the serialization logic
   - `ksoftirqd` thread function

2. **Read `kernel/workqueue.c`** — focus on:
   - `cpu_workqueue_struct` and `workqueue_struct` declarations
   - `worker_thread()` — the sleep/wake cycle
   - `run_workqueue()` — the list processing loop
   - `create_workqueue()` implementation
   - `schedule_work()` → `queue_work()` path

3. **Read `include/linux/interrupt.h`** — focus on:
   - softirq enum (priority order)
   - `tasklet_struct` definition
   - `DECLARE_TASKLET` macro expansion
   - `TASKLET_STATE_SCHED`, `TASKLET_STATE_RUN` values

4. **Read `include/asm-*/softirq.h`** for your architecture — see the actual `preempt_count` manipulation.

5. **Look at a real driver** (e.g., a simple NIC driver or USB driver) and identify:
   - Where the tasklet is declared
   - What work is in the top half vs the tasklet
   - How the tasklet is scheduled from the interrupt handler

6. **Work through all Advanced and Scenario-Based flashcards** (Section 10).

---

## Source Code Exploration Tasks

These are specific, practical tasks to perform on a Linux kernel source tree:

```bash
# 1. Find and read the softirq bitmask loop
grep -n "__do_softirq" kernel/softirq.c
# Read the loop that iterates over pending bits

# 2. See how NET_RX_SOFTIRQ is registered
grep -n "open_softirq" net/core/dev.c
# Also see net_rx_action() in the same file

# 3. Find tasklet_action() — the serialization logic
grep -n "TASKLET_STATE_RUN" kernel/softirq.c
# Trace the conditional logic for skipping running tasklets

# 4. See a real driver using tasklets
grep -rn "tasklet_schedule\|DECLARE_TASKLET" drivers/net/ | head -20
# Pick one driver, read its interrupt handler and tasklet handler

# 5. See ksoftirqd thread
grep -n "ksoftirqd" kernel/softirq.c
# Find the spawning and the main loop

# 6. Trace schedule_work() call chain
grep -n "schedule_work\|queue_work\|__queue_work" kernel/workqueue.c
# Understand the path from schedule_work() to the worklist

# 7. Find the preempt_count manipulation in local_bh_disable
grep -rn "SOFTIRQ_OFFSET\|local_bh_disable" include/linux/hardirq.h include/asm-generic/

# 8. Look at /proc/softirqs output and match to enum
cat /proc/softirqs
# Match each row to the enum in include/linux/interrupt.h
```

---

# SECTION 13: What I Must Remember Forever

## The Most Important Concepts

```
1. INTERRUPT SPLIT: Every hardware interrupt = fast top half + deferred bottom half.
   This split exists because IRQ context is constrained (atomic, no sleep, limited time).

2. THE THREE MECHANISMS and their critical properties:
   ┌──────────────┬────────────────┬──────────────┬─────────┐
   │ Mechanism    │ Context        │ Can Sleep?   │ Same-   │
   │              │                │              │ type    │
   │              │                │              │ concur- │
   │              │                │              │ rent?   │
   ├──────────────┼────────────────┼──────────────┼─────────┤
   │ Softirq      │ Interrupt      │ NO           │ YES     │
   │ Tasklet      │ Interrupt      │ NO           │ NO      │
   │ Work Queue   │ Process        │ YES          │ N/A     │
   └──────────────┴────────────────┴──────────────┴─────────┘

3. KSOFTIRQD: Safety valve for softirq floods. Nice 19. Per-CPU.
   Solves: concurrent user-space starvation + softirq starvation dilemma.

4. LOCAL_BH_DISABLE: preempt_count trick. Local only. Nestable.
   Does NOT disable work queues.
```

## Most Interview-Relevant Facts

1. "Can tasklets sleep?" → NO (interrupt context)
2. "When to use work queue vs tasklet?" → Need sleep → work queue; otherwise → tasklet
3. "How does tasklet serialization work?" → `TASKLET_STATE_RUN` flag prevents same type running concurrently
4. "What is ksoftirqd?" → Per-CPU nice-19 thread handling softirq overflow
5. "How does local_bh_disable work?" → Increments `preempt_count` by `SOFTIRQ_OFFSET`
6. "Can same softirq run on two CPUs?" → YES, unlike tasklets
7. "Work queue and user memory?" → Cannot access (no user-space mmap)

## Common Conceptual Traps

```
TRAP 1: "Bottom half = bottom half mechanism" (BH)
REALITY: "Bottom half" is the GENERIC TERM for deferred interrupt work.
         "BH" was a SPECIFIC old mechanism removed in 2.5.

TRAP 2: "Tasklets don't need locks"
REALITY: Same tasklet doesn't run concurrently. But DIFFERENT tasklets CAN run
         concurrently. Shared data between different tasklets NEEDS locks.

TRAP 3: "local_bh_disable() is sufficient for SMP protection"
REALITY: Only protects the local CPU. Need spinlock for SMP protection.
         Correct: spin_lock_bh() = local_bh_disable + spinlock together.

TRAP 4: "flush_scheduled_work() flushes everything"
REALITY: Only flushes already-queued work. Delayed work not yet due is NOT flushed.

TRAP 5: "Work queue handlers can call copy_to_user()"
REALITY: No user-space mmap for kernel threads. Can't access user memory.
         (This works in syscall context, not kernel thread context.)

TRAP 6: "Softirqs are faster, always prefer them"
REALITY: Softirqs require careful per-CPU design. For most drivers, tasklets
         provide sufficient performance with much simpler programming model.
```

## One-Liner Mental Hooks

| Concept | Mental Hook |
|---------|------------|
| Bottom half purpose | "Fast top, slow bottom — keep IRQs off as briefly as possible" |
| Softirq | "Static, Simultaneous, Scalable — needs per-CPU discipline" |
| Tasklet | "Dynamic, Dedicated (one at a time per type) — driver's friend" |
| Work queue | "Thread + Sleep = Work Queue" |
| ksoftirqd | "Nice 19 pressure relief valve — nobody starves" |
| local_bh_disable | "preempt_count++ local-only — not an SMP lock" |
| Choosing mechanism | "Sleep? → WQ. Scalability-critical? → Softirq. Otherwise? → Tasklet." |
| Softirq vs Tasklet concurrency | "Softirq: parallel twins OK. Tasklet: only one twin at a time." |
| BH legacy | "BH and task queues are dead. Forget them except for history." |

---

*End of Chapter 8 Study Notes*
*Generated for Linux Kernel Development (Robert Love), Chapter 8*
*Coverage: Softirqs, Tasklets, Work Queues, ksoftirqd, BH/Task Queue history, BH locking*
