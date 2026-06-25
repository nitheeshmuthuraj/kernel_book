# Chapter 10: Kernel Synchronization Methods — Complete Study Notes

---

## SECTION 1: CHAPTER SNAPSHOT

| Field | Details |
|---|---|
| **Chapter Name** | Kernel Synchronization Methods |
| **Primary Subsystem/Theme** | Concurrency control, locking primitives, memory ordering |
| **Why This Chapter Matters** | Every kernel subsystem that touches shared data relies on these primitives. Getting them wrong causes silent data corruption, deadlocks, or security holes. These are the exact tools you reach for every day as a kernel developer. |
| **Top 10 Kernel Terms** | atomic_t, spin_lock, semaphore, mutex, rwlock, seqlock, completion variable, BKL, memory barrier, preempt_count |
| **Top APIs/Structs/Files** | `atomic_t`, `spinlock_t`, `struct semaphore`, `struct mutex`, `struct rw_semaphore`, `seqlock_t`, `struct completion`; files: `<linux/spinlock.h>`, `<asm/atomic.h>`, `<linux/mutex.h>`, `<linux/rwsem.h>`, `<linux/completion.h>`, `<linux/smp_lock.h>` |
| **Prerequisites** | Chapter 9 (race conditions, critical sections, SMP concurrency theory), Chapter 3 (process states TASK_INTERRUPTIBLE/TASK_UNINTERRUPTIBLE), Chapter 8 (bottom halves, softirqs, tasklets) |
| **Most Interview-Relevant Topics** | spin_lock vs mutex decision table; why spin locks cannot sleep; atomicity vs ordering; seqlock reader/writer bias; mutex constraints; memory barrier types; preempt_count meaning; BKL history |

---

## SECTION 2: CHAPTER SUMMARY (Engineer-Facing)

### 2.1 Atomic Integer Operations

**What is it?**
A family of indivisible read-modify-write operations on `atomic_t` (32-bit) and `atomic64_t` (64-bit) types. "Indivisible" means the CPU cannot interleave another access to the same variable mid-operation.

**Why does it exist?**
A plain C `i++` compiles to three separate instructions (load, increment, store). On SMP, two CPUs can race: both load the same value, both increment, and only one increment takes effect. Atomic operations solve this without locks.

**Where is it used?**
Reference counting (`kref`), module use counts, network statistics, device driver counters, anywhere a single integer needs thread-safe mutation.

**What breaks if misunderstood?**
Using a regular `int` where `atomic_t` is needed causes lost updates (counter undercount/overcount). Using `atomic_t` and thinking it gives ordering guarantees is also wrong — it gives atomicity only, not ordering.

**Interview question this maps to:**
"What is the difference between atomicity and ordering?" — one of the most commonly asked kernel interview questions.

---

### 2.2 Atomic Bit Operations

**What is it?**
Architecture-specific functions that atomically set, clear, flip, or test individual bits in generic memory words. Operate on raw `unsigned long *` addresses, not a special type.

**Why does it exist?**
Flag fields in kernel structs (page flags, task flags, inode flags) need per-bit atomicity. `set_bit()`, `clear_bit()`, `test_and_set_bit()` etc. use CPU-level locked instructions.

**Where is it used?**
Page flags (`PG_locked`, `PG_dirty`), VFS inode state flags, network socket states.

**What breaks if misunderstood?**
Using `__set_bit()` (non-atomic version) when another CPU or interrupt handler can touch the same word simultaneously causes lost bit updates or ABA problems.

**Interview question this maps to:**
"When would you use the non-atomic `__set_bit()` instead of `set_bit()`?"

---

### 2.3 Spin Locks

**What is it?**
A busy-wait mutual exclusion primitive. If the lock is held, the attempting CPU spins in a tight loop until the lock is released. At most one holder at a time.

**Why does it exist?**
Some critical sections are very short (a few instructions), and the overhead of putting a thread to sleep and waking it up (two context switches) would dwarf the actual work. Spinning is cheaper when hold times are short.

**Where is it used?**
Throughout the kernel: scheduler runqueues, network packet queues, interrupt handlers, device drivers.

**What breaks if misunderstood?**
- Holding a spin lock and sleeping causes deadlock (scheduler can't preempt the spin loop holder).
- Not using `spin_lock_irqsave()` in code also called from interrupt context causes the double-acquire deadlock.
- Attempting to acquire the same spin lock you already hold (not recursive) causes self-deadlock.

**Interview question this maps to:**
"Why can't you sleep while holding a spin lock?" / "When must you use `spin_lock_irqsave()` vs `spin_lock()`?"

---

### 2.4 Reader-Writer Spin Locks

**What is it?**
A spin lock variant with separate reader and writer acquisition paths. Multiple concurrent readers are allowed; writers require exclusive access.

**Why does it exist?**
Many data structures have far more reads than writes (e.g., routing tables, process lists). A plain spin lock would serialize all readers unnecessarily.

**What breaks if misunderstood?**
- Cannot upgrade a read lock to a write lock — attempting `read_lock()` then `write_lock()` on the same lock deadlocks.
- Reader-writer spin locks **favor readers**: a continuous stream of readers can starve a pending writer indefinitely.

**Interview question this maps to:**
"What is writer starvation in rwlocks and when does it matter?"

---

### 2.5 Semaphores

**What is it?**
A sleeping lock with a configurable count. When count > 0, the lock can be acquired (count decremented). When count reaches 0, waiting tasks sleep on a wait queue until `up()` wakes one.

**Why does it exist?**
Long critical sections, or code that must sleep while holding the lock (e.g., I/O waits), cannot use spin locks. Semaphores allow the CPU to do other work while the holder is blocked.

**Where is it used?**
Device driver I/O, VFS path resolution, kernel-userspace synchronization, anywhere process context code can block.

**What breaks if misunderstood?**
- Using `down()` instead of `down_interruptible()` makes a process unkillable.
- Acquiring a semaphore in interrupt context — impossible, will BUG or deadlock because interrupt context cannot schedule.
- Holding a spin lock while trying to acquire a semaphore — you may need to sleep for the semaphore, but you cannot sleep while holding a spin lock.

**Interview question this maps to:**
"Semaphore vs mutex — when do you choose each?" / "Why can't semaphores be used in interrupt context?"

---

### 2.6 Mutex

**What is it?**
A sleeping lock implementing mutual exclusion with stricter usage rules than a semaphore. Usage count is always exactly one. Introduced in 2.6 kernels as a better alternative to a semaphore-with-count-1.

**Why does it exist?**
Generic semaphores lack enforced constraints, making bugs hard to detect. The mutex enforces: single owner, owner-must-release, no recursive acquire, no use in interrupt context, process cannot exit while holding it. These constraints enable `CONFIG_DEBUG_MUTEXES` to catch violations automatically.

**What breaks if misunderstood?**
- Attempting `mutex_lock()` in interrupt context: forbidden (will BUG).
- Recursive acquisition: deadlock.
- Passing a mutex to a different context for unlock: undefined behavior, caught by debug.

**Interview question this maps to:**
"List the constraints the mutex imposes that the semaphore doesn't." / "Why prefer mutex over semaphore for new code?"

---

### 2.7 Completion Variables

**What is it?**
A mechanism for one task to signal another that a specific event has occurred. Built on top of wait queues. One task calls `wait_for_completion()`, another calls `complete()` when done.

**Why does it exist?**
Simpler and more semantically clear than using a semaphore initialized to 0 as a one-shot signal. Used when task A must wait for task B to complete initialization or an operation.

**Where is it used?**
`vfork()` uses a completion variable to wake the parent when the child execs/exits. Driver initialization sequences, kernel thread rendezvous.

**What breaks if misunderstood?**
Missing `complete()` leaves the waiting task asleep forever. `complete()` wakes only one waiter by default; `complete_all()` wakes all.

---

### 2.8 Big Kernel Lock (BKL)

**What is it?**
A global, recursive spin lock introduced to ease the Linux 2.0→2.2 SMP transition. Has unique properties: can sleep while held (dropped on sleep, reacquired on wakeup), recursive, process context only.

**Why does it exist?**
Legacy. Was a coarse-grained serialization point. Today it is deprecated — no new uses are allowed.

**What breaks if misunderstood?**
Because the BKL is dropped on sleep and reacquired transparently, data it is "protecting" can be modified by another task during the sleep. This is a subtle correctness hazard.

**Interview question this maps to:**
"What is the BKL and why is it deprecated?"

---

### 2.9 Sequential Locks (seqlocks)

**What is it?**
A lock that uses a sequence counter to allow readers to detect concurrent writes. Writers increment the counter (making it odd) before writing and decrement back (making it even) after. Readers snapshot the counter before and after their read; if mismatched or odd, they retry.

**Why does it exist?**
Readers never block writers (unlike rwlocks). Writers always succeed immediately (unless another writer holds the lock). Useful when writes must not be delayed by readers.

**Where is it used?**
`jiffies_64` on 32-bit machines — `get_jiffies_64()` uses `read_seqbegin()`/`read_seqretry()`. The timer interrupt uses `write_seqlock(&xtime_lock)`.

**What breaks if misunderstood?**
- Seqlocks cannot protect pointers: if a writer frees a pointed-to object, a reader in the retry loop dereferences a freed pointer.
- Readers can be starved by a continuous stream of writers (opposite bias from rwlock).

**Interview question this maps to:**
"Compare seqlocks and reader-writer locks on writer/reader priority."

---

### 2.10 Preemption Disabling

**What is it?**
`preempt_disable()` increments a per-CPU preemption counter. When counter > 0, the scheduler will not preempt the current task. `preempt_enable()` decrements and checks for pending reschedules.

**Why does it exist?**
Per-CPU data accessed without locks is safe only if no other task on the same CPU can preempt and access the same variable. `get_cpu()` / `put_cpu()` are the idiomatic wrappers.

**What breaks if misunderstood?**
Forgetting `preempt_enable()` after `preempt_disable()` permanently disables preemption on that CPU — catastrophic for real-time behavior and scheduling latency.

**Interview question this maps to:**
"How does the kernel prevent preemption races on per-CPU variables without spin locks?"

---

### 2.11 Memory Barriers and Ordering

**What is it?**
Instructions that prevent the CPU and/or compiler from reordering memory accesses across the barrier point.
- `rmb()` — read barrier (no loads reordered across)
- `wmb()` — write barrier (no stores reordered across)
- `mb()` — full barrier (no loads or stores reordered)
- `read_barrier_depends()` — barrier only for data-dependent loads
- `barrier()` — compiler-only barrier, no CPU instruction emitted
- `smp_*` variants — full barriers on SMP, compiler barrier on UP

**Why does it exist?**
Modern CPUs execute instructions out-of-order for performance. Without barriers, a write visible to one CPU may not be visible in the expected order to another. Hardware devices require strict ordering of MMIO accesses.

**What breaks if misunderstood?**
Barrier omission between a flag write and a data write causes another CPU to see the flag set but read stale data. Classic producer-consumer bug.

**Interview question this maps to:**
"Explain why `wmb()` is a no-op on x86 but not on ARM/PowerPC." / "When is `smp_mb()` preferred over `mb()`?"

---

## SECTION 3: MEMORY MAP (Hierarchical Tree)

```
Chapter 10: Kernel Synchronization Methods
|
+-- ATOMIC OPERATIONS
|   |-- atomic_t (32-bit)         [<asm/atomic.h>]
|   |   |-- ATOMIC_INIT, atomic_read, atomic_set
|   |   |-- atomic_add/sub/inc/dec
|   |   +-- atomic_*_and_test / atomic_*_return
|   |
|   |-- atomic64_t (64-bit)       [<asm/atomic.h>]
|   |   +-- same API, atomic64_ prefix
|   |
|   +-- Atomic Bit Operations     [<asm/bitops.h>]
|       |-- set_bit / clear_bit / change_bit
|       |-- test_and_set_bit / test_and_clear_bit
|       |-- test_bit
|       |-- find_first_bit / find_first_zero_bit
|       +-- __ prefixed (non-atomic variants)
|
+-- SPIN LOCKS                    [<linux/spinlock.h>, <asm/spinlock.h>]
|   |-- Basic: spin_lock / spin_unlock
|   |-- IRQ-safe: spin_lock_irqsave / spin_unlock_irqrestore
|   |-- BH-safe: spin_lock_bh / spin_unlock_bh
|   |-- Try: spin_trylock
|   |-- Init: DEFINE_SPINLOCK / spin_lock_init
|   |
|   +-- Reader-Writer Spin Locks  [rwlock_t]
|       |-- DEFINE_RWLOCK
|       |-- read_lock / read_unlock
|       |-- write_lock / write_unlock
|       |-- Favor readers over writers
|       +-- Cannot upgrade read -> write lock
|
+-- SLEEPING LOCKS
|   |-- Semaphores                [<asm/semaphore.h>]
|   |   |-- struct semaphore
|   |   |-- DECLARE_MUTEX / sema_init / init_MUTEX
|   |   |-- down_interruptible / down / down_trylock
|   |   +-- up
|   |
|   |-- Reader-Writer Semaphores  [<linux/rwsem.h>]
|   |   |-- struct rw_semaphore
|   |   |-- DECLARE_RWSEM / init_rwsem
|   |   |-- down_read / up_read
|   |   |-- down_write / up_write
|   |   +-- downgrade_write (unique to rwsem)
|   |
|   +-- Mutex                     [<linux/mutex.h>]
|       |-- struct mutex
|       |-- DEFINE_MUTEX / mutex_init
|       |-- mutex_lock / mutex_unlock / mutex_trylock
|       +-- Strict constraints (single owner, no irq, no recursive)
|
+-- SPECIALIZED PRIMITIVES
|   |-- Completion Variables      [<linux/completion.h>]
|   |   |-- struct completion
|   |   |-- DECLARE_COMPLETION / init_completion
|   |   |-- wait_for_completion
|   |   +-- complete / complete_all
|   |
|   |-- Big Kernel Lock [DEPRECATED] [<linux/smp_lock.h>]
|   |   |-- lock_kernel / unlock_kernel / kernel_locked
|   |   +-- Recursive, can sleep, process context only
|   |
|   +-- Sequential Locks          [seqlock_t]
|       |-- DEFINE_SEQLOCK
|       |-- write_seqlock / write_sequnlock
|       |-- read_seqbegin / read_seqretry (retry loop)
|       +-- Favors writers; used for jiffies_64
|
+-- PREEMPTION CONTROL
|   |-- preempt_disable / preempt_enable
|   |-- preempt_enable_no_resched
|   |-- preempt_count (the counter value)
|   +-- get_cpu / put_cpu (per-CPU data idiom)
|
+-- MEMORY BARRIERS
    |-- rmb() -- read memory barrier
    |-- wmb() -- write memory barrier
    |-- mb()  -- full memory barrier
    |-- read_barrier_depends() -- data-dependent read barrier
    |-- barrier() -- compiler barrier only
    +-- smp_rmb / smp_wmb / smp_mb / smp_read_barrier_depends
        (SMP: real barrier; UP: compiler barrier only)
```

---

## SECTION 4: MENTAL MODELS (Analogies)

### 4.1 Atomic Operations — The Single ATM Transaction

**Analogy:** An ATM debit is either fully committed or not at all. You cannot see an account in a half-debited state. The bank's transaction system guarantees indivisibility.

**Maps to:** `atomic_add()`, `atomic_dec_and_test()` — the entire read-modify-write is one indivisible machine operation.

**Where it helps:** Understanding why `i++` on a plain int is not atomic: it is three separate ATM calls (check balance, subtract, commit), each of which can be interrupted.

**Where it breaks down:** The analogy doesn't capture ordering. Two ATM transactions can complete atomically but in the wrong sequence. That's the barrier problem, not an atomicity problem.

**Cross-subsystem interaction:** `kref` (reference counting) uses `atomic_t` exclusively. `module_refcount` uses it. Page cache reference counting uses it.

---

### 4.2 Spin Lock — The Spinning Bathroom Door Check

**Analogy:** You need the single bathroom key hanging by the door. If someone is inside, you stand there staring at the hook, checking every second if the key appeared. You don't sit down, you don't read a magazine — you just spin and check.

**Maps to:** A contended `spin_lock()` busy-loops on the lock word, wasting CPU cycles but reacting instantly when the lock becomes free.

**Where it helps:** Understanding the busy-wait property and why short hold times are critical.

**Where it breaks down:** Unlike a real bathroom, a CPU spinning on a lock is burning 100% of one core. On a uniprocessor, a spinning lock holder can never release the lock unless preemption is enabled.

**Interaction with preemption:** On a preemptive kernel, spin_lock disables preemption (increments preempt_count) so no higher-priority task can preempt the holder mid-critical-section on the same CPU.

---

### 4.3 Semaphore — The Take-a-Number Queue

**Analogy:** A busy deli counter. You take a number from the dispenser. If all servers are busy, you sit down and wait. When a server becomes free, the buzzer calls your number and you go up.

**Maps to:** `down()` takes a number (decrements count). If count < 0, you sleep on the wait queue. `up()` returns a number and buzzes the next waiter.

**Where it helps:** Understanding why semaphores allow long hold times without wasting CPU, and why they cannot be used in interrupt context (interrupt handlers can't "sit down and wait").

**Where it breaks down:** The analogy makes it seem like there's always a definite queue order. In reality, which waiter wakes up depends on wait queue ordering, which can be complex.

---

### 4.4 Mutex — The Bathroom with a Name Badge Log

**Analogy:** Same bathroom as spin lock, but now there's a logbook. You sign your name when you enter, and you must be the person who signed in to sign out. You cannot let someone else sign you out. The logbook enforces the owner rule.

**Maps to:** Mutex owner-must-release constraint. `CONFIG_DEBUG_MUTEXES` is the logbook audit.

**Where it breaks down:** The analogy doesn't capture the "process cannot exit while holding" rule — a real person can die holding the bathroom key and that's a problem the mutex prevents.

---

### 4.5 Seqlock — The "Edition Number" Newspaper

**Analogy:** A newspaper has an edition number on top. You glance at the edition number (read_seqbegin), read the news, then check the edition number again (read_seqretry). If the edition changed while you were reading, the paper was updated mid-read and you grab a fresh copy. Reporters (writers) never wait for readers.

**Maps to:** The seqlock retry loop. Writers (timer interrupt) update the sequence counter; readers (get_jiffies_64) retry if they detect a concurrent update.

**Where it breaks down:** You cannot use this with pointers. If the reporter replaces the entire paper (frees a pointer), reading from the old copy while checking the edition number causes a use-after-free.

---

### 4.6 Memory Barrier — The "Commit Before Continuing" Instruction

**Analogy:** A chef who writes orders on a whiteboard. Without a barrier, they might write "steak done" before actually finishing the steak, because the whiteboard operations are reordered for efficiency. A barrier says: "Before writing on the board, ensure all prior cooking operations are physically complete."

**Maps to:** `wmb()` ensures all prior stores are visible before subsequent stores. `rmb()` ensures all prior loads complete before subsequent loads.

**Where it breaks down:** The chef analogy hides the fact that x86 has strong memory ordering (TSO) and wmb() may be nearly free there, while on ARM/PowerPC it issues a real fence instruction.

---

## SECTION 5: FIRST-PRINCIPLES EXPLANATION

### 5.1 Why Atomic Operations Exist

**Problem:** Modern CPUs translate `i++` into load-add-store, three bus operations. On SMP, two CPUs can load the same value simultaneously. The "lost update" problem is fundamental to any shared-memory system.

**Constraint that forced this design:** The kernel cannot afford a full lock for every counter increment — that would be catastrophically slow for reference counts, statistics, and flags.

**Solution:** Most ISAs provide a "lock prefix" (x86 `LOCK XADD`) or LL/SC (ARM `LDREX/STREX`, PowerPC `LWARX/STWCX`) that makes a single RMW operation atomic at the bus level.

**Without it:** Reference counting breaks silently. A struct could be freed while still in use, causing use-after-free and kernel panics.

**Trade-offs:** Atomic operations are more expensive than plain operations (bus lock or LL/SC retry loop), but cheaper than acquiring a spin lock (which also requires atomics internally).

**Performance issue:** Atomic operations cause cache-line invalidation across CPUs. If many CPUs hammer the same `atomic_t`, the cache line bounces heavily. Per-CPU counters with periodic aggregation are the scalable alternative.

---

### 5.2 Why Spin Locks Are Not Recursive

**Problem:** If recursive acquisition were allowed, a developer could accidentally acquire the same lock twice, thinking it safe, and another developer might break that assumption by adding code between the two acquisitions that tries to release it.

**Constraint:** The kernel chose simplicity and predictability over convenience. Recursive locks are complex to implement (require owner tracking) and hide design flaws.

**What would happen without this rule:** Deadlocks that are extremely hard to debug because the lockup happens only under specific nesting conditions.

**Trade-off:** The BKL was recursive, which made it easier to use but nearly impossible to reason about and remove. The lesson is embedded in mutex and spin lock design.

---

### 5.3 Why Semaphores Cannot Be Used in Interrupt Context

**First principle:** `down()` may need to put the current task to sleep. Sleeping requires calling the scheduler (`schedule()`). The scheduler expects to be called from process context, where a `struct task_struct` is valid and a full context switch is possible.

**Interrupt context:** Has no backing `task_struct` in the usual sense. There is no thread to sleep — there is only an interrupt handler executing on a CPU stack. You cannot schedule away from an interrupt handler without corrupting the stack.

**What breaks:** Calling `down()` in interrupt context will either BUG immediately or corrupt kernel state, depending on the kernel version and debug options.

---

### 5.4 Why Seqlocks Favor Writers

**Design choice:** Seqlocks were designed for data that is written rarely but must never delay writers (e.g., jiffies updated by the timer interrupt at 1000 Hz — delaying that update would skew all time accounting).

**Mechanism:** The write path just grabs a spin lock. There is no check for pending readers. Writers don't even know readers exist.

**Consequence:** A busy read path (many readers retrying) has zero effect on write latency. But if writes are very frequent, readers may never complete their retry loop — writer starvation of readers.

**Without seqlocks:** jiffies_64 on 32-bit platforms would require a full spin lock for a simple 64-bit read, which fires thousands of times per second. That is significant overhead.

---

### 5.5 Why Memory Barriers Are Needed Beyond Atomic Operations

**Root cause:** Out-of-order execution and store buffers. A modern CPU may issue a store to its store buffer and continue executing. Other CPUs see the store only when it is committed from the store buffer to the cache line. Two stores issued in program order may become visible to other CPUs in reverse order.

**Atomicity is not ordering:** `atomic_set(a, 1)` followed by `atomic_set(b, 2)` are each atomic individually. But another CPU might observe `b == 2` while still seeing `a == 0`.

**Barrier purpose:** `wmb()` flushes the store buffer (or issues a fence instruction) so that all stores before the barrier are globally visible before any stores after it.

**x86 exception:** x86 uses Total Store Order (TSO). Stores are never reordered with respect to other stores. `wmb()` is a no-op on x86 (just a compiler barrier). On ARM and PowerPC, weak ordering means all four barrier types may be real instructions.

---

## SECTION 6: DEEP DIVE BY MAJOR CONCEPT

### 6.1 Atomic Integer Operations

**A. What it is:**
`atomic_t` wraps `volatile int counter` in a struct. `atomic64_t` wraps `volatile long counter`. The struct wrapper forces use of the dedicated API and prevents accidental use of non-atomic arithmetic.

**B. Why it exists:**
Cheap, lock-free protection for single integer variables against concurrent modification.

**C. Core mechanism (step-by-step):**
1. On x86: `atomic_add(i, v)` emits `LOCK ADD [v->counter], i`. The LOCK prefix asserts the bus lock or cache coherency mechanism for the duration of the add.
2. On ARM: `LDREX` (load-exclusive) loads the value and marks the cache line. `STREX` (store-exclusive) stores only if no other CPU has modified it since LDREX; if it fails, the loop retries.
3. The `volatile` qualifier prevents the compiler from caching the value in a register.

**D. APIs:**

| API | Params | Returns | Pitfall |
|---|---|---|---|
| `ATOMIC_INIT(i)` | int i | initializer | compile-time only |
| `atomic_read(v)` | `atomic_t *` | int | just reads counter field, safe because word read is atomic |
| `atomic_set(v, i)` | `atomic_t *, int` | void | not a RMW, just stores |
| `atomic_add(i, v)` | `int, atomic_t *` | void | note arg order: i first, v second |
| `atomic_inc(v)` | `atomic_t *` | void | common for refcounts |
| `atomic_dec_and_test(v)` | `atomic_t *` | bool | returns true if result is zero — refcount release pattern |
| `atomic_add_return(i, v)` | `int, atomic_t *` | int | returns new value |

**Pitfall — argument order:** `atomic_add(int i, atomic_t *v)` — the integer is first. This is opposite to many people's intuition.

**E. Source code orientation:**
- `include/linux/types.h` — `atomic_t` definition
- `arch/x86/include/asm/atomic.h` — x86 implementation
- `arch/arm/include/asm/atomic.h` — ARM LL/SC implementation
- `include/linux/atomic.h` — generic fallback

**F. Runtime behavior:**
On x86 SMP: the LOCK prefix causes a cache coherency message (MESI protocol) that invalidates the cache line on all other CPUs. This is the "cache-line thrashing" cost.

**G. Debugging view:**
```
# Crash dump: atomic_t value in a struct
crash> struct kref <addr>
# Check refcount with:
crash> p ((struct page *)addr)->_refcount
```

**H. Interview lens:**
"Why does `atomic_read` not need a LOCK prefix?" — Because a word-aligned word read is already atomic on all supported architectures. No partial read can occur.

**I. Memory hook:**
`atomic_t` = "indivisible integer" — think of the atom analogy in the text. The struct wrapper is the "special container" that enforces the API contract.

---

### 6.2 Spin Locks

**A. What it is:**
`spinlock_t` — architecture-specific. On x86: a single byte. The lock operation does an atomic test-and-set; if the bit was already set, spin.

**B. Why it exists:**
Lowest-overhead mutual exclusion primitive for short critical sections. No scheduler involvement.

**C. Core mechanism (step-by-step):**
1. `spin_lock(lock)` — calls `_raw_spin_lock()`.
2. Disables kernel preemption (`preempt_disable()`).
3. Attempts atomic acquisition (e.g., x86 `LOCK XCHG` or `LOCK CMPXCHG`).
4. If lock is free (was 0), sets it to 1 and proceeds.
5. If lock is held (was 1), spins in a loop reading the lock word until it reads 0, then re-attempts the atomic acquisition.
6. `spin_unlock(lock)` atomically clears the lock word, re-enables preemption, and (on some arches) issues a write barrier so the unlock is visible.

**D. APIs:**

| API | Use case | Notes |
|---|---|---|
| `spin_lock(l)` | Pure SMP, no IRQ concern | Never use if called from IRQ or if ISR uses same lock |
| `spin_lock_irqsave(l, flags)` | Process context + IRQ context share the lock | Saves EFLAGS/CPSR, disables IRQ, acquires lock |
| `spin_lock_irq(l)` | Always-enabled interrupt path | Dangerous: assumes IRQs were enabled; avoid in general code |
| `spin_lock_bh(l)` | Process context + bottom-half share the lock | Disables softirqs |
| `spin_trylock(l)` | Non-blocking attempt | Returns 1 if acquired, 0 if contended |
| `spin_is_locked(l)` | Diagnostic only | Do not use for locking logic |

**Pitfall — IRQ and the double-acquire deadlock:**
```
CPU0 holds lock_A (no IRQ disable)
CPU0: IRQ fires, ISR tries to acquire lock_A -> spins forever
CPU0 never returns from ISR, never releases lock_A -> deadlock
```
Solution: use `spin_lock_irqsave()` when the lock is also acquired in an ISR.

**E. Source code orientation:**
- `include/linux/spinlock.h` — public API
- `include/linux/spinlock_types.h` — `spinlock_t` typedef
- `arch/x86/include/asm/spinlock.h` — x86 ticket lock or qspinlock implementation
- `kernel/locking/spinlock.c` — debug variants

**F. Runtime behavior:**
On a ticketed spinlock (classic x86): each waiter gets a ticket number. The lock holder increments the "now serving" counter on release. This ensures FIFO fairness, preventing starvation.

On qspinlock (modern x86): MCS-based queued spinlock. Each waiter spins on its own cache line, reducing cache-line thrashing under high contention.

**G. Debugging view:**
```
# Lockup detection
echo l > /proc/sysrq-trigger   # shows all locks held

# CONFIG_DEBUG_SPINLOCK - enables:
# - uninitialized lock detection
# - unlock-without-lock detection

# lockdep output in dmesg:
# "possible deadlock detected"
# "lock dependency cycle"
```

**H. Interview lens:**
"Spin locks are not recursive — explain why and what happens if you try."
Answer: You hold lock L, then try to acquire L again. `spin_lock` spins waiting for L to be released. But you're spinning — you never return to release L. The CPU is stuck forever.

**I. Memory hook:**
SPIN = **S**tand **P**atiently **I**n **N**owhere — you're burning cycles doing nothing.

---

### 6.3 Semaphore

**A. What it is:**
`struct semaphore` contains a count and a `wait_list`. `down()` decrements count; if < 0, sleeps. `up()` increments and wakes one waiter.

**B. Why it exists:**
For long hold times or code that can legitimately block mid-critical-section.

**C. Core mechanism:**
1. `down_interruptible(sem)`: atomically decrements `sem->count`.
2. If count >= 0: lock acquired, proceed.
3. If count < 0: create a `semaphore_waiter` struct on stack, add to `sem->wait_list`, set task state to `TASK_INTERRUPTIBLE`, call `schedule()`.
4. When `up()` is called: increment count, remove first waiter from list, set its state to `TASK_RUNNING`, call `wake_up_process()`.

**D. APIs:**

| API | State when blocked | Signal-safe |
|---|---|---|
| `down(sem)` | TASK_UNINTERRUPTIBLE | No — unkillable |
| `down_interruptible(sem)` | TASK_INTERRUPTIBLE | Yes — returns -EINTR |
| `down_trylock(sem)` | Does not block | Returns nonzero if failed |
| `up(sem)` | N/A | Releases + wakes one |

**Pitfall:** `down_trylock` returns nonzero on failure (opposite of `mutex_trylock` which returns 1 on success). `down_write_trylock`/`down_read_trylock` on rwsem also return nonzero on success — opposite of `down_trylock`. Extremely confusing — always check the specific API's convention.

**E. Source files:**
- `arch/x86/include/asm/semaphore.h` (legacy)
- `kernel/locking/semaphore.c`
- `include/linux/semaphore.h`

**F. Runtime behavior:**
A sleeping semaphore triggers a full context switch. The blocked task's `struct task_struct` is marked unrunnable and placed off the run queue. CPU is freed for other work.

**G. Debugging:**
```
# hung_task detector fires for TASK_UNINTERRUPTIBLE tasks blocked >120s
# dmesg shows: "INFO: task foo:1234 blocked for more than 120 seconds"
# CONFIG_PROVE_LOCKING enables lockdep for semaphores
```

**H. Interview lens:**
"Why use `down_interruptible` over `down`?"
Because `TASK_UNINTERRUPTIBLE` tasks cannot be killed with SIGKILL. A system call holding a semaphore with `down()` while blocked will make the process unkillable from userspace, causing a hung task.

**I. Memory hook:**
down() = "go down to the wait queue basement". up() = "come up and wake someone".

---

### 6.4 Mutex

**A. What it is:**
`struct mutex` — a sleeping mutual exclusion lock. Simpler than semaphore, stricter constraints, better debuggability via `CONFIG_DEBUG_MUTEXES`.

**B. Why it exists:**
Semaphores are too permissive (arbitrary count, any context can unlock). Mutex enforces the common correct pattern and enables automated constraint verification.

**C. Mutex constraints (memorize):**
1. Usage count always 1 (no counting)
2. Locker must be the unlocker (same context)
3. No recursive acquisition
4. Process cannot exit while holding
5. Cannot be acquired in interrupt context (even with trylock)
6. Must be initialized via API (no hand-init, no copy)

**D. APIs:**

| API | Notes |
|---|---|
| `DEFINE_MUTEX(name)` | Static init |
| `mutex_init(&m)` | Dynamic init |
| `mutex_lock(&m)` | Sleeps if unavailable |
| `mutex_unlock(&m)` | Must be called by same context that locked |
| `mutex_trylock(&m)` | Returns 1 on success, 0 on failure (note: opposite of down_trylock!) |
| `mutex_is_locked(&m)` | Diagnostic |

**E. Source files:**
- `include/linux/mutex.h`
- `kernel/locking/mutex.c`

**F. Runtime behavior:**
On recent kernels, mutex uses an "optimistic spinning" (MCS) fast path: before sleeping, the waiter briefly spins if the owner is currently running on another CPU, on the hope the lock will be released before the context switch overhead.

**G. Debugging:**
```
# CONFIG_DEBUG_MUTEXES validates all 6 constraints at runtime
# CONFIG_PROVE_LOCKING (lockdep) tracks lock ordering globally
# dmesg: "DEBUG_LOCKS_WARN_ON(lock->owner != current)"
```

**H. Interview lens:**
"When would you choose a semaphore over a mutex?"
When the unlocker is a different task/context than the locker (kernel-userspace handoff, completion-like signaling), or when you need a counting semaphore for a resource pool.

**I. Memory hook:**
Mutex = **Mu**tual **Ex**clusion with **Manners** (strict rules enforced by the API).

---

### 6.5 Sequential Locks

**A. What it is:**
`seqlock_t` contains a `spinlock_t` (for writer mutual exclusion) and a `sequence` counter.

**B. Why it exists:**
Read-heavy data where write latency must be zero (timer interrupts updating jiffies).

**C. Core mechanism:**
```
Writer:
  write_seqlock(sl):
    spin_lock(&sl->lock)
    sl->sequence++    // now odd = write in progress

  write_sequnlock(sl):
    sl->sequence++    // now even = write complete
    spin_unlock(&sl->lock)

Reader:
  seq = read_seqbegin(sl):
    // read sl->sequence
    // spin if odd (writer in progress)
    // return even sequence number

  read_seqretry(sl, seq):
    // re-read sl->sequence
    // return true (retry needed) if current != seq OR if odd
```

**D. APIs:**

| API | Notes |
|---|---|
| `DEFINE_SEQLOCK(sl)` | Static init |
| `write_seqlock(sl)` | Acquires spinlock, increments counter |
| `write_sequnlock(sl)` | Increments counter, releases spinlock |
| `read_seqbegin(sl)` | Returns current (even) seq or waits for writer to finish |
| `read_seqretry(sl, seq)` | Returns true if retry needed |

**E. Source files:**
- `include/linux/seqlock.h`
- `kernel/time/timekeeping.c` (jiffies usage)
- `kernel/timer.c`

**F. Runtime behavior:**
Readers can run concurrently with each other and with writers. Readers only retry on writer collision. On a lightly contended system, the retry loop executes exactly once.

**G. Debugging:**
```
# No specific debug infrastructure — seqlock bugs manifest as incorrect
# stale reads or infinite retry loops in the reader
# ftrace can trace write_seqlock/write_sequnlock calls
```

**H. Interview lens:**
"Why can't you protect pointers with a seqlock?"
During a reader's retry loop, the reader may have already dereferenced the pointer before detecting the retry condition. If the writer freed the object, the dereference is a use-after-free. The retry check comes too late.

**I. Memory hook:**
SEQLOCK = **S**equence number **E**nsures readers **Q**uit-and-retry when writer is active.

---

### 6.6 Memory Barriers

**A. What it is:**
Barriers are either hardware instructions (memory fence, `mfence`, `dmb`, `sync`) or compiler directives (`asm volatile("" ::: "memory")`). They constrain reordering.

**B. Why it exists:**
CPU store buffers, write combining, out-of-order execution, and compiler optimizations all break the intuitive sequential memory model. Barriers restore the intended visibility ordering.

**C. Core mechanism:**
```
rmb():   all loads before the barrier complete before any load after
wmb():   all stores before the barrier are visible before any store after
mb():    both of the above
barrier(): only prevents compiler reordering; no CPU instruction emitted
```

**D. APIs — Full Table:**

| Barrier | SMP effect | UP effect | x86 instruction |
|---|---|---|---|
| `rmb()` | CPU read fence | CPU read fence | `lfence` (or nothing on TSO) |
| `wmb()` | CPU write fence | CPU write fence | nop (TSO) |
| `mb()` | Full CPU fence | Full CPU fence | `mfence` |
| `read_barrier_depends()` | Data-dep read fence | nothing | nop on most |
| `barrier()` | Compiler fence only | Compiler fence only | no instruction |
| `smp_rmb()` | `rmb()` | `barrier()` | arch-dependent |
| `smp_wmb()` | `wmb()` | `barrier()` | arch-dependent |
| `smp_mb()` | `mb()` | `barrier()` | arch-dependent |

**E. Source files:**
- `arch/x86/include/asm/barrier.h`
- `arch/arm/include/asm/barrier.h`
- `include/asm-generic/barrier.h`

**F. Runtime behavior:**
On ARM Cortex-A: `DMB ISH` (Data Memory Barrier Inner Shareable domain) is emitted for `smp_mb()`. This stalls the pipeline until all pending memory operations in the inner shareable domain are complete.

**G. Debugging:**
Memory barrier bugs are among the hardest to debug. They are non-deterministic, hardware-specific, and disappear under debug builds (which often add implicit serialization).
```
# Tools:
# - KTSAN (Kernel Thread Sanitizer) can detect some ordering violations
# - memcheck tools on QEMU with memory model simulation
# - hardware performance counters can show store buffer stalls
```

**H. Interview lens:**
"What is the difference between `mb()` and `smp_mb()`?"
On SMP: identical. On UP: `mb()` still emits a hardware fence, `smp_mb()` only emits a compiler barrier. `smp_mb()` is preferred when the ordering concern is specific to SMP, not hardware devices.

**I. Memory hook:**
`rmb` = "**R**ead **M**ust be done **B**efore continuing". `wmb` = "**W**rites **M**ust be visible **B**efore continuing."

---

## SECTION 7: INTERVIEW CHEAT SHEET

### Beginner Questions

**Q: What is an atomic operation?**
30-second answer: An operation that completes entirely without interruption. On SMP, no other CPU can interleave with it. Used for simple integer operations via `atomic_t` and functions like `atomic_inc()`, `atomic_dec_and_test()`.

**Q: What is a spin lock?**
30-second answer: A lock where the waiting thread busy-loops checking the lock until it's available. Provides mutual exclusion. Used for short critical sections in contexts that cannot sleep, including interrupt handlers.

**Q: When should you use a spin lock vs a mutex?**
30-second answer: Spin lock: interrupt context, short hold time, cannot sleep. Mutex: process context, can sleep, long hold time.

---

### Intermediate Questions

**Q: Why must you use `spin_lock_irqsave()` instead of `spin_lock()` when the lock is also used in an interrupt handler?**

2-minute answer: If you hold the lock in process context (no IRQ disable), and an interrupt fires on the same CPU, the ISR will try to acquire the same lock. The ISR spins waiting for the lock, but the lock holder (the process context code) cannot run because the ISR is consuming the CPU. This is a deadlock. `spin_lock_irqsave()` disables local interrupts first, preventing the ISR from running while the lock is held. Note: this is only needed for the same CPU — an ISR on a different CPU can wait for the lock normally since that CPU's lock holder can still run.

**Follow-up:** Why save flags rather than just disabling IRQs unconditionally?
Because the code calling `spin_lock_irq()` might itself be called from a context where IRQs are already disabled. If you unconditionally re-enable IRQs on unlock, you violate the caller's expectation. `spin_lock_irqsave()` preserves the original IRQ state.

---

**Q: What is the difference between atomicity and ordering?**

2-minute answer: Atomicity means an operation completes entirely without interruption — it cannot be observed mid-execution. Ordering means that multiple operations are observed by other processors in the intended sequence. `atomic_t` operations give atomicity but not ordering. Two consecutive `atomic_set()` calls on different variables may be observed in reverse order by another CPU. Memory barriers (`mb()`, `wmb()`, `rmb()`) enforce ordering.

**Trap:** "Atomic operations give ordering." — False. Common misconception.

---

**Q: Why can't semaphores be used in interrupt context?**

2-minute answer: `down()` may call `schedule()` to sleep the current task. `schedule()` requires a valid `task_struct` and performs a context switch. Interrupt handlers run on a special stack without a user-space task context; there is no thread to put to sleep. Calling `schedule()` from interrupt context is illegal and will BUG or corrupt kernel state.

---

**Q: Explain seqlocks and why they favor writers.**

2-minute answer: A seqlock uses a sequence counter. Writers: acquire a spinlock, increment the counter (makes it odd), write data, increment again (makes it even), release spinlock. Readers: read the counter, read data, check the counter again. If the counter changed or is odd, a write was concurrent and the read is retried. Writers never check for readers, so they acquire immediately. Readers absorb the retry cost. This is ideal for frequently-read but rarely-written data like jiffies where write latency must be minimal.

---

### Advanced Questions

**Q: Why does the Linux mutex have a constraint that interrupt handlers cannot acquire it even with `mutex_trylock()`?**

Answer: `mutex_trylock()` in recent kernels may include an optimistic spinning path (MCS/owner-based spinning). Even without that, after the mutex fails acquisition with trylock, the function still does bookkeeping that touches the task_struct. More fundamentally, the mutex's debug infrastructure and ownership semantics assume a valid process context. Interrupt context has no stable task ownership. The constraint also enables the debugging infrastructure (`CONFIG_DEBUG_MUTEXES`) to reliably track and enforce owner identity.

---

**Q: Describe a scenario where using `read_lock()` for an interrupt handler that reads shared data is safe, but `write_lock_irqsave()` is still needed for the write path.**

Answer: Reader-writer spin lock scenario. If only readers appear in interrupt handlers (no writers in IRQ), then:
- Reader in interrupt: `read_lock()` is safe. Multiple readers can hold the lock simultaneously. Even if the reader interrupt fires while another reader holds the lock, it immediately acquires (reader-concurrent).
- Writer in process context: must use `write_lock_irqsave()`. If a writer holds the exclusive write lock and an interrupt fires on the same CPU, that IRQ's reader would try to acquire the read lock. Since the write lock is held exclusively, the reader IRQ would spin. The writer, which the IRQ preempted, cannot release the write lock. Deadlock. Solution: writer disables IRQs via `write_lock_irqsave()`.

---

**Q: What does `preempt_count` actually contain and what multiple things does it track?**

Answer: `preempt_count` is a per-CPU counter encoded in thread_info. It tracks multiple nesting levels:
- Bits 0-7: preempt_disable() nesting depth
- Bits 8-15: softirq nesting (incremented during `local_bh_disable()`)
- Bits 16-23: hardirq nesting (incremented in IRQ entry)
- Bit 28: PREEMPT_ACTIVE flag (currently being preempted)

When any field is nonzero, the task is not preemptible. `in_interrupt()` checks if hardirq or softirq bits are set. `in_irq()` checks only hardirq bits. `preemptible()` returns true only when the count is zero.

---

### Scenario-Based Questions

**Q: You have a linked list accessed by both process context and a timer interrupt. What lock do you use and what exact functions do you call?**

Answer: A spin lock with IRQ saving. Timer interrupts run as softirqs or hardirqs. In process context:
```c
unsigned long flags;
spin_lock_irqsave(&list_lock, flags);
// modify list
spin_unlock_irqrestore(&list_lock, flags);
```
In the timer interrupt handler (if hardirq):
```c
spin_lock(&list_lock);
// modify list
spin_unlock(&list_lock);
```
The `irqsave` in process context prevents the timer IRQ from causing a double-acquire deadlock. The interrupt handler itself doesn't need `irqsave` because IRQs are already disabled on the local CPU when a hardirq runs.

---

**Q: You see a 32-bit system where reading `jiffies_64` might give a torn read. How does the kernel handle this?**

Answer: Via seqlock. `get_jiffies_64()` uses:
```c
do {
    seq = read_seqbegin(&xtime_lock);
    ret = jiffies_64;
} while (read_seqretry(&xtime_lock, seq));
```
The timer interrupt updates jiffies_64 under `write_seqlock(&xtime_lock)`. If the sequence counter changed (write occurred mid-read), the 64-bit read is retried. This prevents the high 32 bits and low 32 bits from being read from different timer ticks.

---

## SECTION 8: KERNEL DEVELOPER NOTES

### A. Frequently Used APIs (with locking/sleepability context)

| API | Can sleep? | IRQ context ok? | Notes |
|---|---|---|---|
| `atomic_inc(v)` | No | Yes | Pure register/bus operation |
| `atomic_dec_and_test(v)` | No | Yes | Common refcount release pattern |
| `set_bit(nr, addr)` | No | Yes | Atomic bit manipulation |
| `spin_lock(l)` | No | Yes | Basic; no IRQ protection |
| `spin_lock_irqsave(l, f)` | No | Yes (from process ctx) | Saves+disables IRQ |
| `spin_unlock_irqrestore(l, f)` | No | Yes | Restores IRQ state |
| `spin_lock_bh(l)` | No | No | Process context, BH-safe |
| `down_interruptible(sem)` | **Yes** | **No** | Returns -EINTR on signal |
| `down(sem)` | **Yes** | **No** | Unkillable — avoid |
| `up(sem)` | **Yes** | **No** | Can wake sleeping task |
| `mutex_lock(m)` | **Yes** | **No** | Preferred sleeping lock |
| `mutex_unlock(m)` | No | **No** | Must be called by locker |
| `mutex_trylock(m)` | No | **No** | Even trylock is disallowed in IRQ |
| `write_seqlock(sl)` | No | Careful | Grabs spinlock internally |
| `preempt_disable()` | No | Yes | Counter-based; must pair |
| `preempt_enable()` | No | Yes | Triggers resched if pending |
| `get_cpu()` | No | Yes | Returns CPU, disables preempt |
| `put_cpu()` | No | Yes | Re-enables preempt |
| `mb()` | No | Yes | Full memory barrier |
| `smp_mb()` | No | Yes | Barrier only on SMP |
| `barrier()` | No | Yes | Compiler-only, no instruction |
| `wait_for_completion(c)` | **Yes** | **No** | Sleeps until complete() |
| `complete(c)` | No | Yes | Wakes one waiter |

---

### B. Important Structs and Fields

```c
// atomic_t - <linux/types.h>
typedef struct { volatile int counter; } atomic_t;

// atomic64_t
typedef struct { volatile long counter; } atomic64_t;

// spinlock_t - architecture specific
// contains: raw_spinlock_t -> arch_spinlock_t
// On x86 (ticket lock): { u16 head; u16 tail; }
// On x86 (qspinlock): { union { atomic_t val; struct { u8 locked; u8 pending; u16 tail; }; }; }

// struct semaphore - <linux/semaphore.h>
struct semaphore {
    raw_spinlock_t  lock;      // protects the wait_list
    unsigned int    count;     // current count
    struct list_head wait_list;
};

// struct mutex - <linux/mutex.h>
struct mutex {
    atomic_long_t owner;    // task_struct of owner (with flags in low bits)
    spinlock_t    wait_lock;
    struct list_head wait_list;
#ifdef CONFIG_MUTEX_SPIN_ON_OWNER
    struct optimistic_spin_queue osq; // MCS spinning queue
#endif
};

// struct rw_semaphore - <linux/rwsem.h>
struct rw_semaphore {
    atomic_long_t count;
    struct list_head wait_list;
    raw_spinlock_t wait_lock;
};

// seqlock_t - <linux/seqlock.h>
typedef struct {
    struct seqcount seqcount; // sequence counter
    spinlock_t lock;
} seqlock_t;

// struct completion - <linux/completion.h>
struct completion {
    unsigned int done;
    wait_queue_head_t wait;
};
```

---

### C. Important Source Files

| File | Purpose |
|---|---|
| `include/linux/spinlock.h` | Public spin lock API |
| `include/linux/spinlock_types.h` | `spinlock_t` type definitions |
| `kernel/locking/spinlock.c` | Debug spin lock implementation |
| `arch/x86/include/asm/spinlock.h` | x86-specific spin lock |
| `include/asm/atomic.h` (per-arch) | Architecture atomic operations |
| `include/linux/atomic.h` | Generic atomic wrapper |
| `include/linux/mutex.h` | Mutex API |
| `kernel/locking/mutex.c` | Mutex implementation (optimistic spin) |
| `include/linux/semaphore.h` | Semaphore API |
| `kernel/locking/semaphore.c` | Semaphore implementation |
| `include/linux/rwsem.h` | Reader-writer semaphore API |
| `kernel/locking/rwsem.c` | rwsem implementation |
| `include/linux/seqlock.h` | Sequential lock API + implementation |
| `include/linux/completion.h` | Completion variable API |
| `kernel/sched.c` | Uses completion variables |
| `kernel/fork.c` | vfork() completion variable usage |
| `kernel/time/timekeeping.c` | seqlock for xtime/jiffies |
| `arch/x86/include/asm/barrier.h` | x86 memory barrier definitions |
| `include/asm-generic/barrier.h` | Generic barrier definitions |

---

### D. Relevant Kernel Directories

```
kernel/locking/          - mutex, semaphore, rwsem, spinlock debug
include/linux/           - API headers (spinlock.h, mutex.h, semaphore.h...)
arch/<arch>/include/asm/ - Architecture-specific implementations
kernel/time/             - seqlock usage for timekeeping
```

---

### E. Debugging Commands and Tools

```bash
# Lockdep (CONFIG_PROVE_LOCKING) - reports lock ordering violations
# Enabled in .config; output appears in dmesg

# Check for deadlocks and lock cycles:
dmesg | grep -i "possible deadlock"
dmesg | grep -i "lock dependency"

# SysRq to dump all locks held:
echo l > /proc/sysrq-trigger
# Output in dmesg shows all spin locks held per CPU

# Hung task detector (CONFIG_DETECT_HUNG_TASK):
# Fires when a task is in TASK_UNINTERRUPTIBLE >120 seconds
# dmesg: "INFO: task <name>:<pid> blocked for more than 120 seconds"

# crash / kdump to inspect lock state:
crash> lock   # (with crash extension)
crash> struct mutex <addr>

# ftrace to trace lock contention:
echo function > /sys/kernel/debug/tracing/current_tracer
echo spin_lock > /sys/kernel/debug/tracing/set_ftrace_filter

# perf to measure lock contention:
perf lock record -- <workload>
perf lock report

# CONFIG_DEBUG_SPINLOCK: validates uninitialized locks, double-free
# CONFIG_DEBUG_MUTEXES: validates mutex constraints
# CONFIG_DEBUG_LOCK_ALLOC: lock lifecycle tracking
# CONFIG_PROVE_LOCKING: full lockdep
# CONFIG_LOCK_STAT: per-lock contention statistics
```

---

### F. Common Mistakes Engineers Make

1. **Using `spin_lock()` when the lock is also acquired in an ISR** — causes deadlock on the same CPU. Use `spin_lock_irqsave()`.

2. **Sleeping while holding a spin lock** — e.g., calling `kmalloc(GFP_KERNEL)` (which can sleep) inside a spin lock critical section. Use `GFP_ATOMIC` for allocation, or redesign to hold no spin lock during potential sleep.

3. **Using `down()` instead of `down_interruptible()`** — makes the blocked process unkillable. Always use `down_interruptible()` and handle `-EINTR`.

4. **Calling `mutex_lock()` in interrupt context** — will BUG immediately. Use spin lock in ISR.

5. **Upgrading a read lock to a write lock** on reader-writer locks — classic self-deadlock:
   ```c
   read_lock(&rw);
   write_lock(&rw);  // DEADLOCK: write_lock spins waiting for read_lock to be released
   ```

6. **Assuming atomic operations provide ordering** — `atomic_inc()` on CPU0 then `atomic_inc()` on CPU1 gives no guarantee about the order these are visible to a third CPU. Use `smp_mb()` between the atomic op and any dependent data access.

7. **Using seqlocks to protect pointer-referenced data** — the retry-after-dereference window allows use-after-free if the writer frees the object.

8. **Forgetting to pair `preempt_disable()` with `preempt_enable()`** — permanently disables preemption on that CPU until reboot. Causes scheduling stalls and high latency.

9. **Using `spin_lock_irq()` in code that may be called with IRQs already disabled** — this will unconditionally re-enable IRQs on unlock, violating the caller's expectation.

10. **Locking code, not data** — "I took the lock before calling foo()" without understanding what data foo() touches. Race conditions remain if another code path touches the same data without taking the same lock.

---

## SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

### The 20% That Gives 80% Understanding

```
ATOMIC:     atomic_t for ints, set_bit() for bits. Atomicity != ordering.
SPIN LOCK:  Busy-wait. Short holds. No sleep. IRQ: use irqsave. Not recursive.
SEMAPHORE:  Sleeping lock. down_interruptible(). No IRQ context. Count-based.
MUTEX:      Sleeping. Process ctx only. Owner-must-release. Count=1. Prefer over sem.
RW LOCK:    Readers concurrent. Writer exclusive. Readers can starve writers (spin),
            writers can starve readers (sem direction varies).
SEQLOCK:    Counter-based. Writers favored. Readers retry. Never use for pointers.
BARRIERS:   rmb/wmb/mb for CPU ordering. barrier() for compiler. smp_* for SMP-only.
PREEMPT:    preempt_disable/enable for per-CPU data. get_cpu/put_cpu idiom.
BKL:        DEPRECATED. Never use. Historical artifact.
```

---

### Must-Memorize-Exactly Items

```
spin_lock_irqsave(lock, flags)  -- saves flags, disables IRQ, acquires lock
spin_unlock_irqrestore(lock, flags) -- releases lock, restores flags

atomic_dec_and_test(v) -- returns TRUE if result is ZERO (used in kref_put)

down_interruptible returns -EINTR on signal (check the return value!)
mutex_trylock returns 1 on SUCCESS (opposite of down_trylock nonzero=failure)

seqlock write: counter goes EVEN -> ODD (write) -> EVEN (done)
seqlock read:  retry if counter is ODD or changed between snapshots

Spin locks are NOT recursive.
Mutexes cannot be acquired in interrupt context EVEN with trylock.
```

---

### Conceptual-Understanding-Only Items

- Why word-sized reads are atomic without explicit atomic operations
- Why `barrier()` has zero runtime cost (just a compiler directive)
- Why x86 `wmb()` is a nop (Total Store Order)
- Why the BKL could sleep (it was dropped and reacquired by the scheduler)
- Why seqlocks can't protect pointers (retry comes after the dereference)

---

### Easy-to-Confuse Items

```
atomic_add(i, v):   int i FIRST, atomic_t *v SECOND (unusual order)
down_trylock:       returns NONZERO if FAILED (lock not acquired)
mutex_trylock:      returns ONE if SUCCEEDED (opposite convention!)
down_write_trylock: returns NONZERO if SUCCEEDED (same as mutex, opposite of down_trylock)

read_lock() can be used recursively by same thread -- spin_lock() CANNOT
rwsem has downgrade_write() -- rwlock does NOT

smp_mb() on UP = barrier() (compiler only, no CPU instruction)
mb() on UP = real CPU fence instruction (for hardware device ordering)
```

---

### 10-Minute Pre-Interview Revision

1. Atomic integer ops → `atomic_t`, `atomic_inc`, `atomic_dec_and_test`
2. Spin lock → busy-wait, IRQ must disable, not recursive, not sleeping
3. `spin_lock_irqsave` → mandatory when ISR uses same lock
4. Semaphore → sleeping, `down_interruptible`, no IRQ context, counting
5. Mutex → sleeping, stricter than semaphore, owner-must-release, no IRQ
6. When to use what: IRQ context → spin lock; long hold / sleep → mutex
7. Seqlock → writer-favored, retry loop, jiffies example, no pointers
8. Preempt disable → per-CPU data without spin lock
9. Barriers → atomicity ≠ ordering; rmb/wmb/mb/barrier/smp_*
10. BKL → deprecated, don't use, historical global spin lock

---

## SECTION 10: SPACED-REPETITION FLASHCARDS

### Beginner Group

Q: What type does the kernel use for atomic integer operations?
A: `atomic_t` (32-bit) and `atomic64_t` (64-bit). Both wrap a `volatile` counter in a struct to enforce API use.

Q: How do you initialize an `atomic_t` statically to zero?
A: `atomic_t v = ATOMIC_INIT(0);`

Q: What function atomically decrements an `atomic_t` and returns true if the result is zero?
A: `atomic_dec_and_test(atomic_t *v)` — returns true if the decremented value is zero.

Q: What is a spin lock?
A: A lock where a contending thread busy-loops (spins) waiting for the lock to become free. Provides mutual exclusion without sleeping.

Q: How do you statically define and use a spin lock?
A: `DEFINE_SPINLOCK(mylock);` then `spin_lock(&mylock);` ... `spin_unlock(&mylock);`

Q: What is a semaphore in the Linux kernel?
A: A sleeping lock with a count. When count reaches 0, waiting tasks sleep on a wait queue until `up()` is called.

Q: Which semaphore acquire function allows the task to be killed by a signal?
A: `down_interruptible()` — puts task in `TASK_INTERRUPTIBLE`. Returns `-EINTR` if a signal arrives.

Q: What is a completion variable used for?
A: To signal from one task to another that an event has occurred. One task calls `wait_for_completion()`, the other calls `complete()`.

---

### Intermediate Group

Q: Why must you use `spin_lock_irqsave()` instead of `spin_lock()` when the same lock is used in an interrupt handler?
A: Without disabling interrupts, the ISR can fire on the same CPU while the lock is held. The ISR spins waiting for the lock, but the lock holder (now preempted by the ISR) cannot run. The CPU is deadlocked.

Q: What is the difference between atomicity and ordering?
A: Atomicity: an operation completes entirely without interruption. Ordering: multiple operations are observed by other CPUs in the intended sequence. Atomic operations guarantee atomicity only; barriers enforce ordering.

Q: What are the six constraints unique to the mutex that don't apply to semaphores?
A: (1) Count always 1. (2) Locker must unlock it. (3) No recursive acquisition. (4) Process cannot exit while holding. (5) Cannot be used in interrupt context even with trylock. (6) Must use official API for init/use.

Q: What does `read_seqretry()` return and what does it mean?
A: Returns true (nonzero) if the reader must retry. This happens if the sequence counter changed (a writer wrote during the read) or if the counter is odd (a write is in progress).

Q: Why do reader-writer spin locks favor readers and what problem does this cause?
A: New readers can acquire the lock even while a writer is waiting. A continuous stream of readers can starve the writer indefinitely.

Q: What is `preempt_count` and what determines when the kernel is preemptible?
A: A per-task counter. When zero, the kernel is preemptible. Incremented by `preempt_disable()`, spin lock acquisition, IRQ entry, and softirq entry. When any field is nonzero, preemption is disabled.

Q: What is the seqlock sequence counter value during an active write?
A: Odd. The writer increments it from even to odd on entry, and from odd back to even on exit.

Q: What is the practical difference between `mb()` and `smp_mb()`?
A: On SMP: identical — both emit a full hardware memory barrier. On UP: `mb()` still emits a hardware fence (needed for hardware device ordering); `smp_mb()` emits only a compiler barrier (no hardware instruction needed since a single CPU has inherent ordering).

---

### Advanced Group

Q: Why can't seqlocks protect data accessed via pointers?
A: The reader dereferences the pointer before calling `read_seqretry()`. If a writer freed the pointed-to object between the dereference and the retry check, the dereference was a use-after-free. The retry detection is too late.

Q: Explain the double-acquire deadlock with spin locks and interrupt handlers.
A: CPU0 holds lock L. An interrupt fires on CPU0. The ISR tries `spin_lock(L)` — it spins. But the CPU is busy spinning in the ISR, so the code holding L (which was preempted by the IRQ) never runs again. CPU0 is deadlocked. Prevention: `spin_lock_irqsave()` in process context prevents the ISR from running while the lock is held.

Q: In what scenario is `read_lock()` safe for a reader in interrupt context even without `read_lock_irqsave()`?
A: When there are no writers in interrupt context — only readers in IRQ. Since `read_lock()` allows multiple concurrent readers, even a reader IRQ that fires while another reader holds the lock can immediately acquire the read lock (reader-concurrent is allowed). The only requirement is to use `write_lock_irqsave()` on the write path, to prevent a reader IRQ from deadlocking on a held write lock.

Q: What is the BKL and why was it deprecated?
A: The Big Kernel Lock — a global, recursive spin lock that was dropped and reacquired transparently on context switches. It serialized all kernel code during the 2.0→2.2 SMP transition. Deprecated because: (1) It is a scalability bottleneck — all BKL holders are serialized globally. (2) It protects code rather than data, making replacement analysis extremely difficult. (3) New fine-grained locks for each subsystem eliminated the need for it.

Q: What are the `preempt_count` bit field assignments?
A: Bits 0-7: preempt_disable count. Bits 8-15: softirq depth (BH disable count). Bits 16-23: hardirq depth (incremented by IRQ entry). Bit 28: PREEMPT_ACTIVE. Zero in all fields = preemptible.

Q: Why does `atomic_read()` not use a LOCK prefix even though it reads `atomic_t`?
A: On all architectures Linux supports, a word-aligned word-sized read is inherently atomic — it cannot complete mid-write. The processor's memory bus guarantees consistent reads. Therefore `atomic_read()` is just a plain struct field access, implemented as a macro.

---

### Scenario-Based Group

Q: Your driver has a list head accessed from a workqueue handler (process context) and also from a hardware interrupt handler. What lock and which lock variants do you use in each context?
A: Use a `spinlock_t`. In process context: `spin_lock_irqsave(&lock, flags)` / `spin_unlock_irqrestore(&lock, flags)`. In the interrupt handler: `spin_lock(&lock)` / `spin_unlock(&lock)` (IRQs are already disabled on the local CPU during hardirq execution).

Q: You have a 64-bit counter that the timer interrupt updates once per tick, and thousands of readers per second. The platform is 32-bit (cannot atomically read 64 bits). How do you implement safe reading?
A: Use a seqlock. Writer (timer interrupt): `write_seqlock(&sl); counter++; write_sequnlock(&sl);`. Reader: `do { seq = read_seqbegin(&sl); val = counter; } while (read_seqretry(&sl, seq));`. This is exactly how `jiffies_64` works on 32-bit platforms.

Q: You call `down_interruptible(&sem)` and it returns a non-zero value. What happened and what should you do?
A: It returned `-EINTR`: a signal was delivered to the process while it was sleeping on the semaphore. The semaphore was NOT acquired. You must handle this: typically propagate the error up, clean up, and return `-ERESTARTSYS` or `-EINTR` to the caller so the syscall can be restarted or the error reported to userspace.

Q: You are writing a kernel module that needs a counter incremented by multiple CPUs, read very frequently but modified rarely. What is the most scalable approach?
A: Use per-CPU counters (`per_cpu()` with `this_cpu_inc()`) for the increment path, and aggregate across all CPUs for the read path. This avoids all cache-line bouncing. If exact real-time accuracy is not needed, this vastly outperforms `atomic_t` under high contention.

Q: You have a character device `ioctl` handler that accesses shared driver state. Another `ioctl` on the same device from a different process can run concurrently. What lock type and why?
A: A mutex. The `ioctl` handler runs in process context, can potentially block (e.g., waiting for hardware), needs to be killable. A mutex allows sleep while holding the lock (for hardware waits), is properly constrained to process context, and its constraints make it debuggable. A spin lock would require `GFP_ATOMIC` allocations and no blocking throughout the entire critical section.

---

## SECTION 11: KNOWLEDGE GRAPH

### Backward Dependencies (What This Chapter Requires)

```
Chapter 10 depends on:
  Chapter 9:  Race conditions, critical sections, SMP concurrency theory
  Chapter 8:  Bottom halves (tasklets, softirqs) -- affects spin lock BH variants
  Chapter 3:  Process states (TASK_INTERRUPTIBLE, TASK_UNINTERRUPTIBLE, TASK_RUNNING)
              -- semaphore sleeping behavior
  Chapter 3:  task_struct -- mutex owner tracking, preempt_count
  Chapter 11: (referenced) -- jiffies, timekeeping -- seqlock consumer
  Architecture knowledge: x86 LOCK prefix, ARM LDREX/STREX, memory ordering models
```

---

### Forward Dependencies (What Depends on This Chapter)

```
Chapter 11 (Timers):       xtime_lock seqlock, jiffies_64 reading
VFS (Chapter 12+):         inode_lock, dentry_lock -- mutexes and spin locks
Memory Management:         page lock (PG_locked bit operations), zone->lock spin lock
Network subsystem:         sk_lock (socket lock -- mutex variant), netdev_tx_lock
Scheduler (kernel/sched):  runqueue lock (raw_spinlock_t), completion for kthread
File system:               superblock mutex, directory entry cache (dcache_lock)
Block layer:               request queue spin lock
Driver model:              device->mutex for sysfs attribute serialization
RCU (Read-Copy-Update):    Alternative/complement to reader-writer locks
```

---

### Cross-Subsystem Interactions

```
ATOMIC OPERATIONS
  --> kref subsystem (reference counting for kernel objects)
  --> module_refcount (module use counting)
  --> page->_refcount (page allocator)
  --> net statistics counters

SPIN LOCKS
  --> Scheduler runqueue protection
  --> Interrupt controller (local_irq_disable is related)
  --> Timer wheel (timer_list locking)
  --> Networking sk_buff queue locks

MUTEX
  --> VFS inode_lock
  --> USB core device locking
  --> sysfs attribute serialization
  --> Most "driver object" serialization

SEQLOCK
  --> timekeeping (xtime_lock, jiffies)
  --> Network routing table (in some versions)

MEMORY BARRIERS
  --> RCU (relies heavily on specific barrier placements)
  --> Lock-free data structures
  --> Per-CPU variable access patterns
  --> DMA coherency (not the same as barriers but related)

PREEMPTION DISABLE
  --> Per-CPU data (this_cpu_* API)
  --> ftrace ring buffer
  --> Percpu ref counting
```

---

### Important Chains

```
IRQ Handler Data Access Chain:
  Hardware IRQ fires
  -> local IRQs disabled on CPU
  -> hardirq entry increments preempt_count (hardirq bits)
  -> ISR runs: spin_lock() / spin_unlock() (no irqsave needed -- IRQs already off)
  -> hardirq exit decrements preempt_count
  -> local IRQs re-enabled

Process Context + IRQ Shared Data Chain:
  Process: spin_lock_irqsave(&lock, flags) 
  -> disables local IRQs
  -> acquires spinlock
  -> critical section (safe from same-CPU IRQ)
  -> spin_unlock_irqrestore(&lock, flags)
  -> restores IRQs

Sleeping Lock Chain:
  mutex_lock(&m)
  -> try fast path (cmpxchg owner field)
  -> if held: optimistic spin on owner
  -> if owner not running: add to wait_list, set TASK_UNINTERRUPTIBLE, schedule()
  -> woken by mutex_unlock() -> set TASK_RUNNING -> try again

Seqlock Reader Chain:
  read_seqbegin(&sl) -> read seq counter -> if odd, spin
  -> reader reads data
  -> read_seqretry(&sl, seq) -> re-read counter -> if changed or odd, return true
  -> caller loops back to read_seqbegin
```

---

### Where Chapter 10 Sits in the Kernel Big Picture

```
Hardware Layer:
  CPU: LOCK prefix, LL/SC, memory ordering, cache coherency (MESI)

Arch Layer (arch/*/include/asm/):
  atomic.h, spinlock.h, barrier.h
  Raw architecture primitives

Core Locking Layer (kernel/locking/):
  spinlock.c, mutex.c, semaphore.c, rwsem.c
  Generic locking infrastructure (lockdep, lock stats)

Chapter 10 APIs (what developers use):
  atomic_t, spin_lock, mutex_lock, down_interruptible, seqlock, barrier

Subsystems Using These Primitives:
  VFS, MM, Networking, Scheduler, Drivers, Timekeeping
  (Virtually every kernel subsystem)

Userspace Interface (indirect):
  System call serialization, file locking, futex (separate from kernel locks)
```

---

## SECTION 12: FINAL RETENTION FRAMEWORK

### 5-Minute Review (Read these bullet points)

- `atomic_t` = indivisible integer. `atomic_inc`, `atomic_dec_and_test`. Atomicity ≠ ordering.
- Spin lock = busy-wait. No sleep. Use `irqsave` when ISR uses same lock. Not recursive.
- Semaphore = sleeping lock. `down_interruptible`. No interrupt context. Can count.
- Mutex = sleeping lock, strict rules (owner-release, no IRQ, no recursive). Prefer over semaphore.
- Seqlock = writer-favored, retry loop for readers. Used for jiffies. No pointer protection.
- Barriers: `rmb/wmb/mb` = CPU ordering. `barrier()` = compiler only. `smp_*` = SMP context.
- Preempt disable: `preempt_disable/enable`. `get_cpu/put_cpu` for per-CPU data.

---

### 30-Minute Review (Reread Sections 2, 7, 9 in full)

Focus on:
1. The spin lock vs mutex decision table
2. The `spin_lock_irqsave` deadlock scenario and why it exists
3. The six mutex constraints
4. The seqlock retry loop mechanics
5. The atomicity vs ordering distinction
6. Common mistakes (Section 8F)

---

### 2-Hour Deep Review (Reread Sections 5, 6, 10, 11)

Focus on:
1. First principles for each primitive (Section 5) — understand the WHY
2. Deep dive APIs — especially pitfalls and argument orders (Section 6)
3. Work through all scenario-based flashcards aloud (Section 10)
4. Trace the cross-subsystem interactions mentally (Section 11)

---

### Source Code Exploration Tasks (Specific and Practical)

**Task 1 — Atomic operations in action:**
```bash
grep -n "atomic_dec_and_test" kernel/module.c | head -20
# See how module reference counting uses atomic_dec_and_test
# for the "last reference released" pattern
```

**Task 2 — Seqlock in timekeeping:**
```bash
grep -n "read_seqbegin\|read_seqretry\|write_seqlock\|write_sequnlock" \
    kernel/time/timekeeping.c
# Study get_jiffies_64() and the timer interrupt path
# Understand why the do-while loop is necessary on 32-bit
```

**Task 3 — Mutex vs semaphore choice:**
```bash
grep -rn "down_interruptible\|mutex_lock" fs/inode.c | head -30
# See real VFS usage: where mutex is chosen, where semaphore
# Note init_MUTEX calls vs DEFINE_MUTEX calls
```

**Task 4 — spin_lock_irqsave in device drivers:**
```bash
grep -n "spin_lock_irqsave" drivers/net/ethernet/intel/e1000/e1000_main.c | head -20
# Study how a network driver protects TX/RX ring buffer access
# from both process context and IRQ context
```

**Task 5 — Memory barrier in lock-free code:**
```bash
grep -n "smp_wmb\|smp_rmb\|smp_mb" include/linux/kfifo.h
# kfifo (kernel FIFO) uses barriers for a single-producer
# single-consumer lock-free ring buffer
# Study how smp_wmb() separates writing data from advancing the tail pointer
```

**Task 6 — preempt_count structure:**
```bash
grep -n "preempt_count\|PREEMPT_MASK\|SOFTIRQ_MASK\|HARDIRQ_MASK" \
    include/linux/preempt_mask.h
# Understand the bit field layout of preempt_count
# Note how in_interrupt(), in_irq(), in_softirq() check specific bits
```

**Task 7 — Lockdep in action:**
```bash
# Boot a kernel with CONFIG_PROVE_LOCKING=y CONFIG_DEBUG_LOCKDEP=y
# Run a stress test
dmesg | grep -A 50 "possible deadlock"
# Lockdep prints the complete dependency chain that creates
# the potential deadlock cycle
```

**Task 8 — BKL removal history:**
```bash
git log --oneline --all | grep -i "remove.*bkl\|BKL\|big kernel lock" | head -20
# See the commits that removed BKL from various subsystems
# Note how long it took (2.2 to ~3.x series) to fully remove it
```

---

## SECTION 13: WHAT I MUST REMEMBER FOREVER

### Most Important Concepts

1. **Atomicity and ordering are separate guarantees.** `atomic_t` gives you atomicity; `mb()`/`smp_mb()` gives you ordering. Confusing the two is a real kernel bug source.

2. **Spin locks = no sleep, no long holds.** Any code path that can sleep (memory allocation with GFP_KERNEL, copy_from_user, down_interruptible, etc.) must NOT be inside a spin lock.

3. **The irqsave rule.** If a spin lock is ever acquired in interrupt context, ALL process-context acquisitions of that lock must use `spin_lock_irqsave()`. One exception breaks the rule for the entire lock.

4. **Mutex over semaphore for new code.** Unless the mutex constraints block you (different-context unlock, counting semaphore), always choose mutex. Its debuggability is worth it.

5. **Seqlock reader-writer asymmetry.** Writers never wait for readers. Readers retry on write collision. Never protect pointers. The canonical use case is `jiffies_64`.

---

### Most Interview-Relevant Facts

- Spin lock is NOT recursive. Self-acquire = deadlock.
- Semaphore/mutex CANNOT be used in interrupt context.
- `atomic_dec_and_test` returns TRUE if result is ZERO (refcount release pattern).
- `spin_lock_irqsave` saves flags because the caller may already have IRQs disabled.
- Reader-writer spin locks starve writers; seqlocks starve readers.
- `mutex_trylock` returns 1 on success (unusual; most "try" functions return 0 on success).
- `down_interruptible` returns `-EINTR` on signal; always check the return value.
- `barrier()` has zero runtime cost — it is a compiler directive only.
- `smp_mb()` on a uniprocessor kernel becomes `barrier()` (no hardware fence needed).
- BKL: deprecated, global recursive spin lock, could sleep while held, process context only.

---

### Common Conceptual Traps

| Trap | Reality |
|---|---|
| "Atomic operations ensure visibility ordering" | False. Use `smp_mb()` for ordering. |
| "I can use a mutex in my ISR with trylock" | False. Mutex cannot be used in interrupt context at all. |
| "read_lock + write_lock upgrades safely" | False. Deadlocks immediately. |
| "`spin_lock_irq` is always safe" | False. If IRQs were disabled before your call, `spin_unlock_irq` will erroneously re-enable them. Use `irqsave`. |
| "Seqlock protects any shared data" | False. Never use seqlock to protect pointer-followed data (use-after-free window). |
| "`down_trylock` returns 0 on failure" | False. It returns NONZERO on failure. Opposite of `mutex_trylock`. |
| "Atomic operations are expensive" | Relative. They are cheaper than spin locks, but expensive relative to plain operations. Cache-line contention is the real cost. |
| "Disabling preemption is equivalent to holding a spin lock for SMP safety" | False. Disabling preemption only prevents preemption on the LOCAL CPU. On SMP, another CPU can still access shared data. For SMP, you need a spin lock. For per-CPU data, preempt disable is sufficient. |

---

### One-Liner Mental Hooks

```
atomic_t    = "indivisible integer, no race on single int ops"
spin_lock   = "spin and wait, don't sleep, short and sweet"
irqsave     = "always save flags when IRQ and process share a lock"
semaphore   = "sleeping numbered ticket, process context only"
mutex       = "semaphore with manners, owner-must-release, strict constraints"
rwlock      = "readers concurrent, writer exclusive, readers starve writers"
seqlock     = "counter tells readers if data changed, writers never wait"
barrier()   = "compiler fence only, zero cost, stops reordering in code"
smp_mb()    = "real fence on SMP, cheap on UP"
preempt_disable = "pin this task to this CPU for per-CPU data safety"
BKL         = "the lock we don't talk about (deprecated global lock)"
```

---

*Study notes generated from: Linux Kernel Development (Robert Love), Chapter 10 — Kernel Synchronization Methods*
*Chapter covers: atomic_t, atomic64_t, atomic bitops, spinlock, rwlock, semaphore, rw_semaphore, mutex, completion variables, BKL, seqlock, preemption disabling, and memory barriers.*
