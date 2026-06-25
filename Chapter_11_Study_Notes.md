# Chapter 11 — Timers and Time Management
## Complete High-Retention Study Notes
### Linux Kernel Development (Robert Love)

---

# SECTION 1: CHAPTER SNAPSHOT

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        CHAPTER SNAPSHOT TABLE                               │
├──────────────────────────┬──────────────────────────────────────────────────┤
│ Chapter Name             │ Timers and Time Management                       │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Primary Subsystem/Theme  │ Time management, timer interrupt, kernel timers, │
│                          │ delay mechanisms                                  │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Why This Chapter Matters │ Time is fundamental to scheduling, power mgmt,   │
│                          │ driver I/O, synchronization, and user-space ABI. │
│                          │ Nearly every kernel subsystem depends on jiffies  │
│                          │ or timers. Drivers almost always need delays or   │
│                          │ deferred execution.                               │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Top 10 Kernel Terms      │ 1. HZ (tick rate)                                │
│                          │ 2. jiffies (tick counter)                        │
│                          │ 3. jiffies_64 (full 64-bit counter)              │
│                          │ 4. tick (period = 1/HZ seconds)                  │
│                          │ 5. xtime (wall clock struct)                     │
│                          │ 6. timer interrupt / tick_periodic()             │
│                          │ 7. struct timer_list (dynamic kernel timer)      │
│                          │ 8. TIMER_SOFTIRQ (softirq for timer execution)   │
│                          │ 9. schedule_timeout() (sleep-based delay)        │
│                          │ 10. RTC (Real-Time Clock, boot-time wall time)   │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Top APIs / Structs       │ jiffies, jiffies_64, get_jiffies_64()           │
│                          │ time_after(), time_before(), time_after_eq(),    │
│                          │ time_before_eq()                                 │
│                          │ init_timer(), add_timer(), mod_timer(),          │
│                          │ del_timer(), del_timer_sync()                    │
│                          │ udelay(), ndelay(), mdelay()                     │
│                          │ schedule_timeout(), cond_resched()               │
│                          │ struct timer_list, struct timespec               │
│                          │ tick_periodic(), do_timer(), update_process_times│
│                          │ jiffies_to_clock_t(), USER_HZ                   │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Key Source Files         │ <linux/jiffies.h>       — jiffies, macros       │
│                          │ <linux/timer.h>         — timer_list, APIs      │
│                          │ <linux/time.h>          — timespec               │
│                          │ <linux/delay.h>         — udelay/mdelay          │
│                          │ <asm/param.h>           — HZ definition          │
│                          │ kernel/timer.c          — timer implementation   │
│                          │ kernel/time.c           — gettimeofday, USER_HZ │
│                          │ kernel/time/timekeeping.c — xtime               │
│                          │ arch/x86/kernel/vmlinux.lds.S — jiffies overlay │
│                          │ init/main.c             — calibrate_delay()      │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Prerequisites            │ Ch.4 (Process Scheduling, timeslice/runqueue)    │
│                          │ Ch.8 (Bottom Halves/softirqs)                    │
│                          │ Ch.9/10 (Synchronization — seqlocks, spinlocks)  │
│                          │ Basic interrupt handling concepts                │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Most Interview-Relevant  │ What is a jiffy? What is HZ? How do they relate? │
│ Topics                   │ jiffies wraparound and how to handle it safely   │
│                          │ timer_list lifecycle: init → add → expire/delete │
│                          │ del_timer() vs del_timer_sync() — race condition │
│                          │ udelay/mdelay vs schedule_timeout() trade-offs   │
│                          │ Why jiffies is volatile                          │
│                          │ Higher HZ: pros, cons, tickless alternative      │
│                          │ xtime, RTC, seqlock for wall time                │
│                          │ Timer softirq (TIMER_SOFTIRQ) execution model    │
│                          │ BogoMIPS and loops_per_jiffy                     │
└──────────────────────────┴──────────────────────────────────────────────────┘
```

---

# SECTION 2: CHAPTER SUMMARY

## 2.1 Kernel Notion of Time

**What is it?**
The kernel manages time using hardware timers that generate periodic interrupts. Two concepts are critical: *absolute time* (wall clock, e.g., "January 1 2024, 10:00") and *relative time* (elapsed time, e.g., "500ms from now").

**Why does it exist?**
The OS must schedule processes, enforce preemption, expire I/O timeouts, track resource usage, maintain system uptime, and provide date/time to userspace. None of this is possible without a reliable time base.

**Where is it used?**
- Scheduler: timeslice decrement, preemption, runqueue balancing
- Drivers: hardware settling times, watchdog timers
- Networking: retransmission timers, socket timeouts
- VFS: inode timestamps (atime, mtime, ctime)
- User-space ABI: gettimeofday(), select/poll timeouts, uptime

**What breaks if misunderstood?**
Incorrect time handling causes race conditions (wrong jiffies comparison), missed timeouts, stale timers running after data is freed, or busy-wait deadlocks when locks are held.

**Interview question it appears in:**
"Explain how the kernel tracks time" / "What happens on a timer interrupt?"

---

## 2.2 The Tick Rate (HZ)

**What is it?**
HZ is a compile-time constant (defined in `<asm/param.h>`) representing how many timer interrupts occur per second. The *tick* = 1/HZ seconds.

**Why does it exist?**
It defines the granularity of all time-based operations in the kernel. Every timer, sleep, and scheduling quantum is ultimately measured in ticks.

**Where is it used?**
Everywhere: sleep durations (5*HZ = 5 seconds), timer expiry, accounting periods, poll/select timeout precision.

**What breaks if misunderstood?**
Hard-coding 100 instead of HZ produces incorrect delays on architectures with HZ=1000. Underestimating the overhead of high HZ wastes CPU.

**Interview question:**
"What are the trade-offs of higher vs lower HZ?"

---

## 2.3 Jiffies

**What is it?**
`jiffies` is a global `unsigned long volatile` counter incremented once per timer interrupt. It represents ticks since boot. On 32-bit systems it is the lower 32 bits of `jiffies_64`; on 64-bit systems they are aliases.

**Why does it exist?**
Provides a cheap, lockless (for 32-bit reads), fast-read relative time base for the entire kernel.

**What breaks if misunderstood?**
Direct integer comparison of jiffies wraps around silently, producing inverted timeout logic. Always use `time_after()`/`time_before()` macros.

**Interview question:**
"What is jiffies wraparound and how do you handle it?"

---

## 2.4 jiffies_64 and the Linker Overlay

**What is it?**
A 64-bit variable (`u64 jiffies_64`) that the linker overlays so that `jiffies` == lower 32 bits of `jiffies_64`. This prevents overflow at the cost of needing `get_jiffies_64()` for full 64-bit reads (which must lock xtime_lock on 32-bit architectures).

**Why does it exist?**
A 32-bit jiffies at HZ=1000 overflows in ~49.7 days. The 64-bit version never overflows in any reasonable system lifetime, while the 32-bit interface remains for backward compatibility.

---

## 2.5 The Timer Interrupt Handler

**What is it?**
Two-part handler: an arch-dependent part (registers, acknowledges IRQ, saves wall time, calls `tick_periodic()`) and an arch-independent `tick_periodic()` (increments jiffies_64, updates wall time, fires softirq for dynamic timers, calls `scheduler_tick()`).

**Why does it exist?**
All periodic kernel work is driven from here: scheduling, accounting, load average, expired timer execution.

**What breaks if misunderstood?**
Performing sleeping or expensive work inside the timer interrupt handler would deadlock/stall the system.

**Interview question:**
"What work is done in the timer interrupt handler?"

---

## 2.6 Wall Time (xtime)

**What is it?**
`xtime` is a `struct timespec` (seconds since Unix epoch + nanosecond component) stored in `kernel/time/timekeeping.c`. Protected by `xtime_lock` (a seqlock).

**Why does it exist?**
Provides the human-readable current time for user-space and kernel subsystems that need absolute timestamps (VFS, audit, etc.).

**What breaks if misunderstood?**
Reading xtime without the seqlock retry loop returns a torn/inconsistent value.

---

## 2.7 Dynamic Timers (struct timer_list)

**What is it?**
One-shot software timers registered with `add_timer()`, executed in softirq context (TIMER_SOFTIRQ) after their `expires` jiffies value has passed.

**Why does it exist?**
Drivers and subsystems frequently need "do X after Y milliseconds" semantics without blocking the caller. Timers are lightweight, dynamic (no fixed limit), and run asynchronously.

**What breaks if misunderstood?**
- Using `del_timer()` instead of `del_timer_sync()` on SMP: handler may still run on another CPU while you've already freed the data it references.
- Not protecting shared data accessed from timer callback: race condition.
- Comparing `expires` directly without `time_after()`: wraparound bug.

---

## 2.8 Delaying Execution

**What is it?**
Three mechanisms:
1. **Busy looping** (spin on jiffies): wastes CPU, can use `cond_resched()` to yield.
2. **udelay/ndelay/mdelay**: busy-wait for sub-millisecond/microsecond precision (uses `loops_per_jiffy`/BogoMIPS).
3. **schedule_timeout()**: puts task to sleep for at least N jiffies; requires process context, no lock held.

**Why does it exist?**
Hardware has mandatory settling times (e.g., "wait 2µs after writing this register"). The kernel needs options from nanoseconds (no sleep possible) to seconds (can sleep).

**What breaks if misunderstood?**
- Calling `mdelay()` while holding a spinlock blocks other CPUs.
- Calling `schedule_timeout()` from interrupt context: crash/deadlock.
- Not setting `TASK_INTERRUPTIBLE` / `TASK_UNINTERRUPTIBLE` before `schedule_timeout()`: task does not sleep.

---

# SECTION 3: MEMORY MAP

```
Chapter 11: Timers and Time Management
│
├── Hardware Foundations
│   ├── RTC (Real-Time Clock)
│   │   ├── Battery-backed, non-volatile
│   │   └── Initializes xtime at boot only
│   └── System Timer (PIT on x86, APIC, TSC)
│       ├── Programmable interrupt at HZ frequency
│       └── Drives the entire tick mechanism
│
├── Tick Rate (HZ)
│   ├── Defined in <asm/param.h>
│   ├── Common: x86=100/1000, Alpha=1024
│   ├── tick period = 1/HZ seconds
│   ├── Higher HZ: better resolution, more overhead
│   ├── Lower HZ: less overhead, coarser granularity
│   └── Tickless (CONFIG_HZ): dynamic scheduling of timer IRQ
│
├── Jiffies
│   ├── unsigned long volatile jiffies  — 32/64-bit depending on arch
│   ├── u64 jiffies_64                  — always 64-bit
│   ├── Linker overlay: jiffies = jiffies_64 (lower 32 bits on 32-bit)
│   ├── get_jiffies_64()                — read full 64 bits safely
│   ├── Conversions: seconds*HZ, jiffies/HZ
│   ├── USER_HZ / jiffies_to_clock_t() — user-space export
│   └── Wraparound macros
│       ├── time_after(unknown, known)
│       ├── time_before(unknown, known)
│       ├── time_after_eq()
│       └── time_before_eq()
│
├── Timer Interrupt Handler
│   ├── Arch-dependent part
│   │   ├── Acquires xtime_lock
│   │   ├── Acknowledges/resets hardware timer
│   │   ├── Saves wall time to RTC (periodically)
│   │   └── Calls tick_periodic()
│   └── tick_periodic() [arch-independent]
│       ├── do_timer(1)
│       │   ├── jiffies_64 += 1
│       │   ├── update_wall_time()
│       │   └── calc_global_load()
│       └── update_process_times()
│           ├── account_process_tick()  — user/kernel/idle time
│           ├── run_local_timers()      — raises TIMER_SOFTIRQ
│           ├── rcu_check_callbacks()
│           ├── scheduler_tick()        — timeslice decrement
│           └── run_posix_cpu_timers()
│
├── Wall Time (xtime)
│   ├── struct timespec { tv_sec, tv_nsec }
│   ├── Protected by xtime_lock (seqlock)
│   ├── Read: read_seqbegin() / read_seqretry() loop
│   ├── Write: write_seqlock() / write_sequnlock()
│   └── sys_gettimeofday() → do_gettimeofday() → xtime read loop
│
├── Dynamic Timers (kernel timers)
│   ├── struct timer_list { entry, expires, function, data, base }
│   ├── Lifecycle
│   │   ├── init_timer()    — initialize
│   │   ├── add_timer()     — activate
│   │   ├── mod_timer()     — change expiry (works on active+inactive)
│   │   ├── del_timer()     — deactivate (no SMP safety)
│   │   └── del_timer_sync()— deactivate + wait for handler (process ctx only)
│   ├── Execution: TIMER_SOFTIRQ → run_timer_softirq()
│   ├── Implementation: 5-group bucket structure (TVR/TVN arrays)
│   └── Race conditions: always use del_timer_sync(), protect shared data
│
└── Delaying Execution
    ├── Busy loop (spin on jiffies)
    │   └── cond_resched() variant (yields if need_resched set)
    ├── Small precise delays (sub-tick)
    │   ├── udelay(usecs)   — microsecond busy wait
    │   ├── ndelay(nsecs)   — nanosecond busy wait
    │   └── mdelay(msecs)   — millisecond busy wait (via udelay)
    │       └── Uses loops_per_jiffy (BogoMIPS) calibrated at boot
    └── schedule_timeout(ticks)
        ├── Requires process context, no lock held
        ├── Must set TASK_INTERRUPTIBLE or TASK_UNINTERRUPTIBLE first
        ├── Internally: sets a timer → schedule() → del_timer_sync()
        └── MAX_SCHEDULE_TIMEOUT: sleep indefinitely (no timer set)
```

---

# SECTION 4: MENTAL MODELS

## 4.1 HZ — The Heartbeat of the Kernel

**Analogy:** HZ is like the BPM (beats per minute) of a heart. Each beat is a tick. The heart can beat faster (higher HZ) giving finer resolution to muscle contractions, but a faster heartbeat also burns more energy and creates more "overhead" on the cardiovascular system.

| Real World            | Kernel                         |
|-----------------------|-------------------------------|
| BPM (beats/minute)    | HZ (interrupts/second)        |
| One heartbeat         | One tick (timer interrupt)    |
| Heart rate variability| Tickless kernel (CONFIG_HZ)   |
| Energy cost of beating| CPU overhead of timer IRQ     |

**Where analogy helps:** Understanding resolution vs. overhead trade-off.
**Where it breaks down:** A heart cannot have its rate changed at compile-time; it also doesn't process deferred work on each beat.
**Cross-subsystem interaction:** Scheduler timeslice granularity is directly HZ-dependent; networking timeout precision is HZ-dependent.

---

## 4.2 Jiffies — The Odometer

**Analogy:** `jiffies` is the car's odometer. It counts every tick (mile) since the engine started (boot). You cannot run it backward, it can roll over (wraparound), and most code only cares about the delta between two readings—not the absolute value.

| Car                   | Kernel                         |
|-----------------------|-------------------------------|
| Odometer              | jiffies                        |
| Mile counter          | tick counter                   |
| Odometer rollover     | jiffies wraparound             |
| Trip computer reset   | measuring relative time (delta)|
| GPS absolute position | xtime (absolute wall clock)    |

**Where it breaks down:** An odometer is never volatile or thread-unsafe; jiffies requires the `volatile` qualifier and sometimes locking.
**Where analogy helps:** Understanding wraparound — if you read odometer at 999990 miles and it rolls to 00010, the delta looks like a short trip, but you need signed subtraction to handle it correctly (just like `time_after()` uses signed long subtraction).

---

## 4.3 Wraparound Macros — Signed Subtraction Trick

**Mental Model:**
The trick behind `time_after(a, b)` is:
```
((long)(b) - (long)(a) < 0)
```
This works because when `a` overflows from ULONG_MAX back to near 0 and `b` is still a large number, subtracting them as signed longs produces a negative result, correctly indicating `a` is "after" `b`.

**Analogy:** Think of a circular clock face. 11:59 PM is "after" 11:00 PM, but if you just compare the numbers 2300 > 2359 is false. The clock wrap is handled by thinking circularly. The signed subtraction implements this circular arithmetic.

---

## 4.4 Dynamic Timers — Alarm Clock

**Analogy:** Each `struct timer_list` is an alarm clock. `add_timer()` sets the alarm. When it rings (expires), it runs your function and then self-destructs. You can cancel it early (`del_timer`), or snooze it (`mod_timer`). The alarm rings during "quiet time" (softirq context), not while you're in the middle of a meeting (interrupt handler).

| Alarm Clock           | Kernel Timer                   |
|-----------------------|-------------------------------|
| Set alarm time        | timer.expires = jiffies + n   |
| Alarm function (ring) | timer.function = my_fn        |
| Start alarm           | add_timer()                   |
| Snooze / reschedule   | mod_timer()                   |
| Cancel before ring    | del_timer_sync()              |
| Self-destructs after  | One-shot (not cyclic)         |

**Where it breaks down:** Real alarm clocks don't have race conditions — if you cancel it from a different room, it might still be mid-ring. `del_timer()` has this problem on SMP; `del_timer_sync()` is the "walk into the room and wait for it to finish ringing" version.

---

## 4.5 schedule_timeout() — The Snooze Button with a Safety Net

**Analogy:** `schedule_timeout(n)` is like saying "Set an alarm for N jiffies from now, then fall asleep. If someone wakes me early (signal), handle that too." Internally, it actually uses a real kernel timer (alarm clock) to wake you up.

**Where analogy helps:** Understanding why you must set the task state *before* calling `schedule_timeout()` — the process is like making sure you're lying down before you close your eyes, otherwise the alarm fires before you sleep.

---

## 4.6 udelay vs schedule_timeout — Busy Wait vs Sleep

**Analogy:**
- `udelay(150)` = spinning in place, watching a clock, blocking anyone else who wants to use the corridor.
- `schedule_timeout()` = going to your desk, setting an alarm, and napping while others use the corridor.

The corridor is the CPU. Busy waiting monopolizes it; sleeping yields it.

---

# SECTION 5: FIRST-PRINCIPLES EXPLANATION

## 5.1 Why Does HZ Exist?

**Problem:** Hardware timers need a fixed frequency programmed at boot. User-space and kernel code need a constant to convert durations to ticks.

**Constraint:** The architecture's timer hardware determines minimum and maximum programmable frequencies. Power consumption, interrupt overhead, and scheduling precision are in tension.

**Without HZ:** Every piece of code would hardcode a frequency. Portability would be impossible. Changing the frequency would require finding and patching every usage.

**Trade-off:**
- Higher HZ: finer scheduling granularity, better poll/select precision, more accurate timers, BUT more CPU overhead from interrupt handling and cache thrashing.
- Lower HZ: less overhead, coarser timers, worse latency.

**Alternative design:** Tickless (dynamic tick, `CONFIG_HZ`). The hardware timer interrupt is rescheduled on demand rather than firing at a fixed rate. This is the best of both worlds — near-zero overhead when idle, fine granularity when needed. Used on modern Linux.

---

## 5.2 Why Is jiffies Separate from jiffies_64?

**Problem:** 32-bit code needs a simple `unsigned long` jiffies for performance and backward compatibility. But a 32-bit counter at HZ=1000 overflows in ~49.7 days — dangerously short for uptime.

**Constraint:** Can't break existing code that assumes `unsigned long jiffies`.

**Solution:** Use a linker script overlay to alias the lower 32 bits of a `u64 jiffies_64` to `jiffies`. All existing code that uses `jiffies` continues to work. New code or long-duration code calls `get_jiffies_64()`.

**Performance:** Reading `jiffies` (32-bit) is atomic on 32-bit machines. Reading `jiffies_64` on 32-bit requires a lock (because 64-bit access is non-atomic — two 32-bit loads could be torn).

---

## 5.3 Why Are Timers Executed in Softirq Context?

**Problem:** Timer callbacks need to run code that may need to acquire locks, call kernel functions, etc. Running them directly in hard interrupt context would be too restrictive.

**Constraint:** Hard interrupt handlers must be fast and cannot block. Timer callbacks may need to do more work.

**Solution:** The timer interrupt raises `TIMER_SOFTIRQ`. The softirq is processed after the hard IRQ returns, in a slightly more permissive context (still cannot sleep, but can use spinlocks, etc.).

**What would break:** If timers ran in hard IRQ context, any timer callback that tried to acquire a non-IRQ-safe spinlock would deadlock.

---

## 5.4 Why Use Signed Arithmetic for Wraparound-Safe Comparison?

**Problem:** `unsigned long` jiffies wraps around. After wrapping, a comparison `a > b` might be wrong if `a` overflowed and `b` did not.

**Why signed subtraction works:**
```
time_after(a, b) = ((long)(b) - (long)(a) < 0)
```
When `a` = ULONG_MAX + 5 (wrapped to 5), and `b` = ULONG_MAX - 5:
- Unsigned: 5 < (ULONG_MAX-5) — looks like `a` is before `b`, WRONG
- Signed: `(long)(ULONG_MAX-5) - (long)(5)` = large positive - very small positive, depends on sign bit interpretation

The key insight: as long as the *actual* difference between the two jiffies values is less than 2^31 (half the unsigned range), the signed subtraction correctly represents the signed delta, and the sign bit tells you the direction.

**Trade-off:** This only works correctly if the time difference being measured is less than ~24.8 days at HZ=1000 (i.e., 2^31 ticks). For longer durations, use `jiffies_64`.

---

## 5.5 Why Does del_timer_sync() Exist?

**Problem on SMP:** `del_timer()` removes the timer from the pending list. But on another CPU, the timer handler may *already be running*. After `del_timer()` returns, the data the handler is accessing may be freed or in an inconsistent state.

**Solution:** `del_timer_sync()` waits until any currently executing instance of the timer's handler on any CPU completes before returning.

**Constraint:** It must not be called from interrupt context (it can sleep/spin-wait), and the timer handler must not call `del_timer_sync()` on itself (deadlock).

---

# SECTION 6: DEEP DIVE BY MAJOR CONCEPT

---

## 6.1 HZ and the Tick Rate

### A. What it is
A preprocessor constant defining the timer interrupt frequency in Hertz. `tick = 1/HZ` seconds.

### B. Why it exists
Provides a stable, architecture-defined time base for all kernel time accounting.

### C. Core Mechanism (step-by-step)
1. At system boot, kernel programs hardware timer (PIT on x86) to generate interrupts at HZ frequency.
2. Each interrupt invokes the timer interrupt handler.
3. Handler increments jiffies, updates wall time, runs expired timers, updates scheduling state.
4. After `HZ` interrupts, exactly one second of `jiffies` time has elapsed.

### D. Important APIs/Macros
```c
#include <asm/param.h>
HZ          // tick rate (e.g., 100, 250, 1000)
USER_HZ     // what user-space expects (historically 100 on x86)
jiffies_to_clock_t(x)  // convert kernel ticks to USER_HZ units
jiffies_64_to_clock_t(x) // 64-bit version
```
**Pitfalls:**
- Never hardcode `100` where `HZ` should be used.
- `USER_HZ` != `HZ` on some configs; always use `jiffies_to_clock_t()` when exporting to user-space.

### E. Source Code Orientation
- `<asm/param.h>` — HZ definition (arch-specific)
- `kernel/time.c` — `jiffies_to_clock_t()`, `USER_HZ`

### F. Runtime Behavior
Timer interrupt fires every `1/HZ` seconds. On x86 with HZ=1000, every 1ms.

### G. Debugging View
```bash
cat /boot/config-$(uname -r) | grep CONFIG_HZ
# Shows: CONFIG_HZ_100=y or CONFIG_HZ_1000=y
```

### H. Interview Lens
- "What is HZ?" → frequency of timer interrupt; `1/HZ` = tick period.
- "Why not always use HZ=1000?" → 10x interrupt overhead; cache pressure; power.
- "How can HZ differ per machine?" → defined in arch-specific `<asm/param.h>`.

### I. Memory Hook
HZ = Heartbeats per second of the kernel.

---

## 6.2 Jiffies

### A. What it is
```c
extern unsigned long volatile jiffies;     // <linux/jiffies.h>
extern u64 jiffies_64;                     // <linux/jiffies.h>
```
Global counter incremented once per timer interrupt.

### B. Why it exists
Provides a fast, cheap relative time reference usable throughout the kernel without locking (32-bit reads on 32-bit platforms are atomic).

### C. Core Mechanism
1. `jiffies_64` declared as `u64`.
2. Linker script: `jiffies = jiffies_64;` overlays `jiffies` at the low address of `jiffies_64`.
3. On 32-bit: `jiffies` == lower 32 bits of `jiffies_64`.
4. `do_timer(1)` called each tick: `jiffies_64 += 1;`
5. Reading full 64-bit value: `get_jiffies_64()` acquires `xtime_lock` on 32-bit arches.

### D. Important APIs/Macros
```c
// Conversions
unsigned long ticks = seconds * HZ;
unsigned long secs  = jiffies / HZ;

// Timeout patterns
unsigned long timeout = jiffies + 5 * HZ;  // 5 seconds from now

// Wraparound-safe comparisons
time_after(a, b)      // true if a is after b (a > b with wraparound)
time_before(a, b)     // true if a is before b (a < b with wraparound)
time_after_eq(a, b)   // a >= b
time_before_eq(a, b)  // a <= b

// 64-bit read
u64 j64 = get_jiffies_64();
```

**Pitfall:** `if (jiffies > timeout)` — WRONG, use `time_after(jiffies, timeout)`.
**Pitfall:** Storing jiffies in anything other than `unsigned long` is incorrect.

### E. Source Code
- `<linux/jiffies.h>` — declarations, macros
- `arch/x86/kernel/vmlinux.lds.S` — linker overlay
- `kernel/timer.c` — `do_timer()`

### F. Runtime Behavior
`jiffies` is read millions of times per second across the kernel; it must be fast. Marked `volatile` to prevent compiler from caching it in a register across loop iterations.

### G. Debugging View
```bash
cat /proc/uptime          # uptime in seconds = jiffies/HZ
cat /proc/timer_list      # shows jiffies and pending timers
```

### H. Interview Lens
- "Why is jiffies volatile?" → Compiler must reload it each time; it's updated by interrupt handler asynchronously.
- "jiffies overflow: how soon?" → 32-bit at HZ=100: ~497 days; HZ=1000: ~49.7 days.
- "How does the linker overlay work?" → `jiffies = jiffies_64;` in linker script makes jiffies alias the low half.

### I. Memory Hook
jiffies = the kernel's odometer. Counts ticks since boot. Uses signed subtraction for safe "distance" comparison.

---

## 6.3 Timer Interrupt Handler (tick_periodic)

### A. What it is
The per-tick work engine: increments jiffies, updates wall time, accounts CPU time, fires expired timers, updates scheduler.

### B. Why it exists
Centralizes all periodic kernel bookkeeping into one interrupt-driven function called HZ times per second.

### C. Core Mechanism (step-by-step)
```
Timer IRQ fires
  → arch-dependent handler
      → acquire xtime_lock (seqlock write)
      → acknowledge/reset hardware timer
      → call tick_periodic(cpu)
          → if this CPU is timer CPU:
              → write_seqlock(&xtime_lock)
              → do_timer(1):
                  → jiffies_64++
                  → update_wall_time()
                  → calc_global_load()
              → write_sequnlock(&xtime_lock)
          → update_process_times(user_mode):
              → account_process_tick()   [charge CPU time]
              → run_local_timers()       [raise TIMER_SOFTIRQ]
              → rcu_check_callbacks()
              → scheduler_tick()         [timeslice, runqueue balance]
              → run_posix_cpu_timers()
      → release xtime_lock
      → return from interrupt
  → softirq runs (TIMER_SOFTIRQ):
      → run_timer_softirq()
          → execute expired timer callbacks
```

### D. Important APIs
```c
tick_periodic(int cpu)        // arch-independent tick work
do_timer(unsigned long ticks) // increments jiffies_64, updates wall time
update_process_times(int user_tick) // per-process time accounting
run_local_timers(void)        // raises TIMER_SOFTIRQ
scheduler_tick(void)          // decrement timeslice, balance runqueue
```

### E. Source Files
- `kernel/timer.c` — `tick_periodic()`, `do_timer()`, `update_process_times()`
- arch-specific: `arch/x86/kernel/time.c` or similar

### F. Runtime Behavior
All this happens HZ times per second. On HZ=1000, 1000 times per second — each invocation must complete in under 1ms.

### G. Debugging
```bash
perf stat -e irq:irq_handler_entry ...  # count timer IRQs
cat /proc/interrupts | grep timer        # timer interrupt counts per CPU
```

### H. Interview Lens
- "What happens every tick?" → jiffies++, wall time update, process accounting, scheduler tick, timer softirq.
- "Why is timer handling split into two parts?" → arch-independence + separation of IRQ-safe vs. softirq-safe work.

### I. Memory Hook
tick_periodic = "kernel heartbeat subroutine" — counts time, bills processes, fires timers.

---

## 6.4 Wall Time (xtime and seqlock)

### A. What it is
```c
struct timespec xtime;   // kernel/time/timekeeping.c
struct timespec {
    __kernel_time_t tv_sec;   // seconds since Unix epoch
    long tv_nsec;             // nanoseconds (0 to 999999999)
};
```
Protected by `xtime_lock` (a seqlock, not a regular spinlock).

### B. Why it exists
User-space needs current date/time. Filesystems need inode timestamps. Seqlock is used because xtime reads are much more frequent than writes; seqlock allows concurrent readers without any lock, only detecting conflicts via a sequence counter.

### C. Core Mechanism

**Write path** (timer interrupt):
```c
write_seqlock(&xtime_lock);
// update xtime
write_sequnlock(&xtime_lock);
```

**Read path** (e.g., gettimeofday):
```c
unsigned long seq;
do {
    seq = read_seqbegin(&xtime_lock);
    // read xtime fields
} while (read_seqretry(&xtime_lock, seq));
```
The reader retries if a write interrupted its read (detected by sequence counter change).

### D. Important APIs
```c
gettimeofday()          // user-space; → sys_gettimeofday() → do_gettimeofday()
settimeofday()          // set wall time; requires CAP_SYS_TIME
read_seqbegin()         // begin seqlock read, returns sequence
read_seqretry()         // returns true if write occurred (must retry)
write_seqlock()         // exclusive write lock
write_sequnlock()       // release write lock
```

### E. Source Files
- `kernel/time/timekeeping.c` — xtime declaration, update_wall_time()
- `kernel/time.c` — sys_gettimeofday()
- `<linux/time.h>` — struct timespec

### F. Runtime Behavior
`xtime` is updated every tick. `gettimeofday()` reads it via the seqlock retry loop, which almost never needs more than one iteration.

### G. Debugging
```bash
date                     # reads via gettimeofday()
strace date              # see gettimeofday() syscall
```

### H. Interview Lens
- "What is xtime?" → wall clock stored as struct timespec, seconds since epoch + nanoseconds.
- "Why seqlock for xtime?" → Readers vastly outnumber writers; seqlock allows lock-free reads with retry on conflict.

### I. Memory Hook
xtime = wall clock. Seqlock = optimistic read with retry. Writer is rare (once per tick).

---

## 6.5 Dynamic Timers (struct timer_list)

### A. What it is
Software timers that execute a callback once after a specified `expires` jiffies value is reached.

### B. Why it exists
Drivers and subsystems need deferred one-shot callbacks without blocking (e.g., "turn off floppy motor after 2s of inactivity", "retry network send after 100ms").

### C. Core Mechanism
```
Define:    struct timer_list t;
Init:      init_timer(&t);           // zero internal fields
Configure: t.expires  = jiffies + delay;
           t.data     = (unsigned long)my_data;
           t.function = my_callback;
Activate:  add_timer(&t);
           // ... timer is now pending in timer wheel

Tick fires → TIMER_SOFTIRQ raised → run_timer_softirq()
           → finds expired timers in current bucket
           → calls t.function(t.data)
           → timer is removed (one-shot)

Modify:    mod_timer(&t, jiffies + new_delay);   // rearm or change expiry
Cancel:    del_timer_sync(&t);                    // safe SMP cancel
```

**Timer wheel (5 groups):**
```
TVR (timer vector root): 256 buckets, each tick checks one bucket
TVN1..TVN4: 64 buckets each, for timers farther in the future
Timers cascade down from TVN4 → TVN3 → TVN2 → TVN1 → TVR as expiry approaches
```

### D. Important APIs
```c
// <linux/timer.h>
struct timer_list {
    struct list_head entry;      // linked list node
    unsigned long    expires;    // absolute jiffies expiry
    void (*function)(unsigned long); // callback
    unsigned long    data;       // argument to callback
    struct tvec_t_base_s *base;  // internal — do not touch
};

void init_timer(struct timer_list *timer);
void add_timer(struct timer_list *timer);
int  mod_timer(struct timer_list *timer, unsigned long expires);
// Returns: 0 if timer was inactive, 1 if active. Either way, timer is now active.

int  del_timer(struct timer_list *timer);
// Returns: 0 if inactive, 1 if active. NOT SMP-safe.

int  del_timer_sync(struct timer_list *timer);
// Waits for handler to finish on all CPUs. Process context ONLY.
// Returns: 0 if inactive, 1 if active.
```

**Pitfalls:**
- `del_timer()` on SMP: handler may still be running → use `del_timer_sync()`.
- `del_timer_sync()` from interrupt context: will deadlock.
- Timer handler must not call `del_timer_sync()` on itself: deadlock.
- Not calling `init_timer()` before use: undefined behavior.
- Race: del + set + add instead of `mod_timer()` is unsafe on SMP.

### E. Source Files
- `<linux/timer.h>` — struct timer_list, all APIs
- `kernel/timer.c` — implementation of add_timer, run_timer_softirq, timer wheel

### F. Runtime Behavior
Timers run in softirq (TIMER_SOFTIRQ) context on the CPU that processes the softirq. Cannot sleep, but can use spinlocks. Callbacks run asynchronously.

### G. Debugging
```bash
cat /proc/timer_list     # all pending timers, their expiry, and functions
cat /proc/timer_stats    # timer usage statistics (if CONFIG_TIMER_STATS enabled)
```

### H. Interview Lens
- "What is a kernel timer?" → struct timer_list, one-shot, runs callback in softirq context.
- "del_timer vs del_timer_sync?" → del_timer_sync waits for handler to complete on all CPUs; critical on SMP.
- "Can a timer handler sleep?" → No. Softirq context.
- "How are timers stored internally?" → Timer wheel (5-group bucket structure) for O(1) insertion and expiry.

### I. Memory Hook
timer_list = self-destructing alarm clock. Always del_timer_sync (not del_timer) when you care about handler completion.

---

## 6.6 Delaying Execution

### A. What it is
Three families of delay mechanism for different contexts and precision requirements.

### B. Why it exists
Hardware has settling times (often <1ms). Kernel code may need to wait without blocking (drivers in IRQ context) or may be allowed to yield (process context).

### C. Core Mechanism

**Busy loop:**
```c
unsigned long delay = jiffies + 5*HZ;
while (time_before(jiffies, delay))
    cond_resched();  // yield if need_resched; omit for pure spin
```

**Precise sub-tick delays (busy wait):**
```c
udelay(150);    // spin ~150 microseconds
ndelay(500);    // spin ~500 nanoseconds
mdelay(10);     // spin ~10 milliseconds (= 10000 * udelay(1))
```
Implementation: uses `loops_per_jiffy` (BogoMIPS calibrated at boot via `calibrate_delay()` in `init/main.c`).

**Sleep-based delay (process context only):**
```c
set_current_state(TASK_INTERRUPTIBLE);   // or TASK_UNINTERRUPTIBLE
schedule_timeout(s * HZ);               // sleep at least s seconds
// Check why we woke up: event, timeout, or signal
```

### D. Important APIs
```c
// <linux/delay.h>, <asm/delay.h>
void udelay(unsigned long usecs);    // busy wait, ≤1ms recommended
void ndelay(unsigned long nsecs);    // busy wait, nanoseconds
void mdelay(unsigned long msecs);    // busy wait, milliseconds

// <linux/sched.h>
signed long schedule_timeout(signed long timeout);
// timeout: relative ticks; MAX_SCHEDULE_TIMEOUT = sleep forever
// Returns: remaining time (0 if timed out, >0 if woken early)

void cond_resched(void);  // yield only if need_resched set
```

**Pitfalls:**
- `udelay()` > 1ms: may overflow on fast machines.
- `mdelay()` with locks held: stalls all CPUs waiting for the spinlock.
- `schedule_timeout()` without setting task state first: task does not sleep.
- `schedule_timeout()` from interrupt context: BUG/deadlock.
- Busy looping without `cond_resched()`: monopolizes CPU, can trigger soft lockup detector.

### E. Source Files
- `<linux/delay.h>`, `<asm/delay.h>` — delay function declarations
- `init/main.c` — `calibrate_delay()` (computes `loops_per_jiffy`)
- `kernel/timer.c` — `schedule_timeout()` implementation

### F. Runtime Behavior
```
schedule_timeout internals:
1. Converts timeout ticks to absolute expiry
2. init_timer(&timer); timer.expires = expire; timer.function = process_timeout;
3. add_timer(&timer);
4. schedule();              // yields CPU, task sleeps
5. [timer fires] → process_timeout() → wake_up_process(task)
6. [task scheduled] → del_timer_sync(&timer);
7. return remaining time
```

### G. Debugging
```bash
# Identify spinners / busy loops
perf top                        # show CPU hogs
cat /proc/lockdep_stats         # lock contention
# Detect soft lockups from mdelay abuse:
dmesg | grep "soft lockup"
```

### H. Interview Lens
- "When would you use udelay vs schedule_timeout?" → udelay: interrupt context, sub-ms precision. schedule_timeout: process context, can sleep, milliseconds to seconds.
- "What is BogoMIPS?" → loops_per_jiffy: how many iterations the CPU can do in one jiffy; used by udelay to calibrate busy-wait loop count.
- "Can you call schedule_timeout holding a spinlock?" → No. Scheduler might put you to sleep; other CPUs waiting for your spinlock will spin forever.

### I. Memory Hook
udelay = spin-wait (fast, any context, sub-ms). schedule_timeout = sleep (slow, process context, any duration).

---

# SECTION 7: INTERVIEW CHEAT SHEET

## Beginner Questions

**Q: What is a jiffy?**
30-sec: A jiffy is one tick of the system timer. It equals 1/HZ seconds. On x86 with HZ=100, one jiffy = 10ms. `jiffies` is the global counter of ticks since boot.
2-min: The kernel uses a hardware timer (PIT on x86) programmed to fire HZ interrupts per second. Each interrupt increments the global `jiffies` counter by one. So after 1 second, jiffies has increased by HZ. Kernel code measures time intervals as `jiffies` deltas multiplied or divided by HZ to convert to seconds.

---

**Q: What is HZ and why does it matter?**
30-sec: HZ is the timer interrupt frequency in Hertz, defined per architecture in `<asm/param.h>`. It determines timer resolution (1/HZ seconds), scheduling granularity, and CPU overhead.
2-min: HZ defines how often per second the kernel receives a timer interrupt. Higher HZ (e.g., 1000) improves timer precision and scheduling latency but increases interrupt overhead — 10x more interrupts than HZ=100. The kernel allows HZ to be configured at compile time. Modern systems often use tickless mode where the interrupt fires only when needed.

---

**Q: What is wall time and how is it stored?**
30-sec: Wall time is the current calendar date/time, stored in `xtime` as a `struct timespec` (seconds since Unix epoch + nanoseconds), protected by a seqlock.
2-min: `xtime` lives in `kernel/time/timekeeping.c`. It's initialized from the RTC at boot and updated every tick by `update_wall_time()`. User-space reads it via `gettimeofday()` → `sys_gettimeofday()`. Because it's updated frequently but read even more frequently, it uses a seqlock: readers optimistically read without a lock, then retry if a writer interrupted them.

---

## Intermediate Questions

**Q: Explain jiffies wraparound and how the kernel handles it.**
30-sec: `jiffies` is a 32-bit unsigned counter that wraps after 2^32 ticks (~49 days at HZ=1000). Direct comparison like `jiffies > timeout` breaks after wraparound. Use `time_after()`, `time_before()` macros which use signed arithmetic to handle wraparound correctly.
2-min: When `jiffies` wraps from 0xFFFFFFFF to 0, code that does `if (jiffies > timeout)` sees a very small jiffies compared to the old timeout, inverting the logic. The `time_after(a,b)` macro uses `((long)(b)-(long)(a) < 0)` — signed subtraction. Because signed integer overflow has defined behavior for two's complement (which Linux relies on), and as long as actual deltas are < 2^31 ticks, the signed result correctly indicates direction even across the wrap boundary.

**Trap:** "But won't using `jiffies_64` solve this?" — Yes, for very long durations. But most kernel code only measures short intervals where 32-bit is fine.

---

**Q: What is the difference between del_timer() and del_timer_sync()?**
30-sec: `del_timer()` removes a timer from the pending list but does NOT wait for a currently executing handler on another CPU. `del_timer_sync()` waits for the handler to complete — required before freeing resources used by the handler on SMP.
2-min: On a uniprocessor, `del_timer()` is safe because there's no concurrent execution. On SMP, the timer handler may already be running on CPU 1 when you call `del_timer()` on CPU 0. `del_timer()` returns, you free the data, and CPU 1 crashes accessing freed memory. `del_timer_sync()` spins/waits until the handler finishes on all CPUs. Cannot be called from interrupt context (may need to wait/sleep). Cannot be called from the timer handler itself (deadlock).

**Follow-up trap:** "Can I call del_timer_sync from a timer callback?" → NO. Deadlock.

---

**Q: What work is performed in the timer interrupt handler?**
Expected: Acquire xtime_lock, increment jiffies_64, update wall time, charge process CPU time, run expired timer callbacks (via TIMER_SOFTIRQ), update scheduler (timeslice decrement, runqueue balance), calculate load average.

**Follow-up:** "Why is the actual timer callback execution deferred to a softirq?" → To move work out of hard interrupt context into a slightly less restrictive softirq context, reducing interrupt latency.

---

## Advanced Questions

**Q: Explain the jiffies/jiffies_64 linker overlay trick.**
Expected: `jiffies_64` is a 64-bit variable. The linker script uses `jiffies = jiffies_64;` to make `jiffies` an alias for the same memory location as `jiffies_64`. On 32-bit arches, `jiffies` accesses the lower 32 bits (since Linux is little-endian for x86). `get_jiffies_64()` reads all 64 bits atomically by holding `xtime_lock`. This maintains backward compatibility while preventing overflow.

---

**Q: Describe the schedule_timeout() implementation.**
Expected: Creates a `timer_list`, sets expiry to `jiffies + timeout`, sets callback to `process_timeout()`, calls `add_timer()`, then calls `schedule()`. The task is already marked `TASK_INTERRUPTIBLE` or `TASK_UNINTERRUPTIBLE`, so the scheduler picks a different task. When the timer fires, `process_timeout()` calls `wake_up_process()`, putting the task back on the runqueue. After reschedule, the timer is cleaned up with `del_timer_sync()`. Returns remaining time (0 if fully timed out).

---

**Q: When should you use udelay vs mdelay vs schedule_timeout?**
Expected:
- `udelay`: sub-millisecond, any context including IRQ, busy-waits. Limited to ~1ms to avoid overflow on fast CPUs.
- `mdelay`: milliseconds, any context, busy-waits. Implemented as repeated `udelay()`. Never use while holding locks.
- `schedule_timeout`: any duration, process context only, no lock held. Yields CPU to other tasks. Most efficient for longer delays.

**Trap:** "Can I use schedule_timeout in a softirq?" → No. Softirqs cannot sleep.

---

**Q: What is the tickless kernel (CONFIG_HZ) and why is it beneficial?**
Expected: Instead of programming the hardware timer to fire at a fixed HZ rate, the kernel dynamically schedules the next timer interrupt to coincide with the next pending event. If the system is idle for 50ms, the interrupt fires in 50ms, not 1000 times in between. Primary benefits: power savings (no unnecessary IRQs waking idle CPUs from C-states) and reduced overhead. Used extensively in battery-powered and cloud VM environments.

---

## Scenario-Based Questions

**Q: You write a driver that sets a timer, then later frees the timer data. Your code crashes intermittently on SMP. What's wrong?**
Answer: You're using `del_timer()` instead of `del_timer_sync()`. On SMP, the timer handler may be running on another CPU when you `del_timer()` and free the data. The handler then accesses freed memory. Fix: use `del_timer_sync()` before freeing.

---

**Q: A driver busy-loops for 50ms with a spinlock held. What are the consequences?**
Answer: Every CPU trying to acquire that spinlock spins uselessly for 50ms. The system becomes effectively unresponsive for that duration. The soft lockup watchdog may fire. On PREEMPT_RT kernels, this causes priority inversion. Fix: never busy-wait with locks held; use `msleep()` or `schedule_timeout()` in process context, or redesign to release the lock.

---

**Q: You compare `jiffies` to a future timeout value and occasionally get wrong results. What do you suspect?**
Answer: Jiffies wraparound. If `jiffies` wrapped past ULONG_MAX back to near 0 after you set `timeout`, direct comparison fails. Fix: use `time_after(jiffies, timeout)` / `time_before(jiffies, timeout)` which handle wraparound via signed arithmetic.

---

# SECTION 8: KERNEL DEVELOPER NOTES

## A. Frequently Used APIs (with Context)

| API | Context | Sleepable? | Locking Notes |
|-----|---------|-----------|---------------|
| `jiffies` (read) | Any | No | volatile; 32-bit reads atomic on 32-bit arch |
| `get_jiffies_64()` | Any | No | Acquires xtime_lock on 32-bit |
| `time_after(a,b)` | Any | No | No locking needed |
| `init_timer()` | Any | No | Must call before add_timer |
| `add_timer()` | Any | No | Timer must be initialized |
| `mod_timer()` | Any | No | Atomic; preferred over del+add |
| `del_timer()` | Any | No | Not SMP-safe for handler completion |
| `del_timer_sync()` | Process ctx | May wait | Cannot be called from IRQ/softirq |
| `udelay(n)` | Any (incl. IRQ) | No | Busy wait; n <= 1000 recommended |
| `mdelay(n)` | Any (incl. IRQ) | No | Busy wait; avoid with locks held |
| `schedule_timeout(n)` | Process ctx | Yes | No lock held; state must be set |
| `cond_resched()` | Process ctx | Yes | Safe resched point |
| `read_seqbegin()` | Any | No | Seqlock reader |
| `write_seqlock()` | Any | No | Seqlock writer |

---

## B. Important Structs/Fields

```c
// Dynamic timer
struct timer_list {
    struct list_head entry;          // in timer wheel list
    unsigned long    expires;        // absolute jiffies expiry — SET THIS
    void (*function)(unsigned long); // callback — SET THIS
    unsigned long    data;           // argument to callback — SET THIS
    struct tvec_t_base_s *base;      // internal — DO NOT TOUCH
};

// Wall clock
struct timespec {
    __kernel_time_t tv_sec;   // seconds since epoch (Jan 1 1970 UTC)
    long            tv_nsec;  // nanoseconds [0, 999999999]
};
// Stored as: struct timespec xtime;  (kernel/time/timekeeping.c)
```

---

## C. Important Source Files

| File | Purpose |
|------|---------|
| `<linux/jiffies.h>` | jiffies, jiffies_64, time_after/before macros |
| `<linux/timer.h>` | struct timer_list, init/add/mod/del_timer APIs |
| `<linux/time.h>` | struct timespec, struct timeval |
| `<linux/delay.h>` | udelay, ndelay, mdelay declarations |
| `<asm/delay.h>` | arch-specific delay implementation |
| `<asm/param.h>` | HZ definition |
| `kernel/timer.c` | timer implementation, do_timer(), schedule_timeout() |
| `kernel/time.c` | sys_gettimeofday(), jiffies_to_clock_t(), USER_HZ |
| `kernel/time/timekeeping.c` | xtime, update_wall_time() |
| `arch/x86/kernel/vmlinux.lds.S` | linker overlay: jiffies = jiffies_64 |
| `init/main.c` | calibrate_delay() → loops_per_jiffy |

---

## D. Relevant Kernel Directories

```
kernel/time/       — time management subsystem
kernel/            — timer.c, time.c
arch/x86/kernel/   — arch-specific timer handler, vmlinux.lds.S
include/linux/     — jiffies.h, timer.h, time.h, delay.h
include/asm-generic/ — delay.h base
init/              — main.c (calibrate_delay)
```

---

## E. Debugging Commands/Tools

```bash
# Current jiffies and pending timers
cat /proc/timer_list

# Timer statistics (requires CONFIG_TIMER_STATS)
cat /proc/timer_stats
echo 1 > /proc/timer_stats   # start collection
echo 0 > /proc/timer_stats   # stop
cat /proc/timer_stats         # read results

# System uptime (jiffies/HZ)
cat /proc/uptime

# HZ configuration
cat /boot/config-$(uname -r) | grep -E "CONFIG_HZ[^_]|CONFIG_HZ_"

# Interrupt counts per CPU
cat /proc/interrupts

# CPU info including BogoMIPS
cat /proc/cpuinfo | grep -E "bogomips|cpu MHz"

# Timing of kernel events
perf trace -e timer:*         # timer-related tracepoints
perf stat -e irq:irq_handler_entry,irq:irq_handler_exit -a sleep 1

# Kernel tracing
echo 'timer_*' > /sys/kernel/debug/tracing/set_ftrace_filter
echo function > /sys/kernel/debug/tracing/current_tracer
cat /sys/kernel/debug/tracing/trace

# Soft lockup detection output
dmesg | grep -E "soft lockup|hard lockup|RCU stall"
```

---

## F. Common Mistakes Engineers Make

1. **Hardcoding 100 instead of HZ** — Works on x86 HZ=100 but breaks when HZ changes or on other architectures.

2. **Direct jiffies comparison without time_after/time_before** — Subtle wraparound bug, may not manifest for 49-497 days.

3. **del_timer() on SMP without del_timer_sync()** — Timer handler may still run on another CPU; accessing freed data → crash.

4. **Calling del_timer_sync() from interrupt context** — del_timer_sync may need to spin-wait; interrupts cannot wait.

5. **Not setting task state before schedule_timeout()** — If task state is TASK_RUNNING, the scheduler picks it immediately and schedule_timeout doesn't actually sleep.

6. **mdelay() or busy-wait with spinlock held** — Deadlock or starvation of other CPUs.

7. **Calling schedule_timeout() from softirq/interrupt context** — Cannot sleep there; will panic or deadlock.

8. **Using mod_timer() return value incorrectly** — Returns 1 if timer was previously active, 0 if inactive. Common misinterpretation.

9. **Accessing timer_list internals (base field)** — Internal field; accessing it outside kernel timer code is undefined.

10. **Not calling init_timer() before add_timer()** — timer_list.base and other fields uninitialized; undefined behavior.

11. **Storing jiffies in an int instead of unsigned long** — Truncation/sign issues on 64-bit systems.

12. **Exporting raw jiffies to user-space** — Must use jiffies_to_clock_t() with USER_HZ scaling.

---

# SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

## 20% That Gives 80% Understanding

```
┌─────────────────────────────────────────────────────────┐
│  THE ESSENTIAL 20%                                       │
├─────────────────────────────────────────────────────────┤
│ 1. tick = 1/HZ seconds. HZ is arch-defined. x86=100/1000│
│ 2. jiffies = ticks since boot. volatile unsigned long.   │
│ 3. jiffies_64 = full 64-bit; jiffies = lower 32 bits    │
│    via linker overlay (jiffies = jiffies_64 in lds)      │
│ 4. NEVER compare jiffies directly; use time_after/before │
│ 5. Timer interrupt → tick_periodic() → do_timer() +     │
│    update_process_times() → TIMER_SOFTIRQ               │
│ 6. xtime = wall clock; seqlock (not spinlock)           │
│ 7. struct timer_list: init→configure→add_timer→expire   │
│ 8. ALWAYS del_timer_sync() not del_timer() on SMP       │
│ 9. udelay=busy(any ctx), schedule_timeout=sleep(proc ctx)│
│ 10. BogoMIPS = loops_per_jiffy; used by udelay          │
└─────────────────────────────────────────────────────────┘
```

## Must Memorize EXACTLY

```c
// Wraparound-safe comparisons (know these by heart)
time_after(unknown, known)    // unknown > known, wrap-safe
time_before(unknown, known)   // unknown < known, wrap-safe

// Timer lifecycle
init_timer(&t);
t.expires = jiffies + delay;
t.data = (unsigned long)ptr;
t.function = my_fn;
add_timer(&t);
// ... later ...
del_timer_sync(&t);   // NOT del_timer()

// Sleep delay — MUST set state first
set_current_state(TASK_INTERRUPTIBLE);
schedule_timeout(s * HZ);

// Conversion: jiffies <-> seconds
ticks   = seconds * HZ;
seconds = jiffies / HZ;
```

## Conceptual Understanding Only (not exact code)
- Tickless operation (CONFIG_HZ): dynamic timer scheduling.
- 5-group timer wheel for efficient O(1) timer management.
- RTC initializes xtime at boot; thereafter xtime is kernel-managed.
- BogoMIPS / calibrate_delay() — just know it calibrates udelay.
- xtime seqlock retry loop semantics.
- process accounting granularity (one tick = charge whole tick to current process).

## Easy-to-Confuse Items

| Easily Confused | Clarification |
|----------------|---------------|
| `del_timer` vs `del_timer_sync` | del_timer = remove from list; del_timer_sync = also wait for handler on other CPUs |
| `jiffies` vs `jiffies_64` | jiffies = 32-bit (32-bit arch) or 64-bit (64-bit arch); jiffies_64 = always 64-bit |
| `time_after(a,b)` meaning | a is after b (a > b in circular time) |
| `HZ` vs `USER_HZ` | HZ = kernel internal; USER_HZ = what user-space apps expect (historically 100) |
| `TASK_INTERRUPTIBLE` vs `TASK_UNINTERRUPTIBLE` | Interruptible = wakes on signal; Uninterruptible = only wakes on event/timer |
| `udelay` vs `mdelay` | udelay = microseconds; mdelay = milliseconds; both busy-wait |
| xtime lock type | seqlock, NOT spinlock or mutex |
| Timer expiry value | Absolute jiffies value, not relative. Set as `jiffies + delay`, not just `delay`. |

## 10-Minute Pre-Interview Revision

```
1. HZ = ticks/sec, tick = 1/HZ sec, jiffies = tick counter since boot
2. jiffies_64: 64-bit, jiffies = lower 32 bits (linker overlay)
3. Wraparound: use time_after/time_before (signed subtraction trick)
4. Timer IRQ → tick_periodic → do_timer (jiffies++) + update_process_times
5. xtime = wall clock, seqlock protected
6. struct timer_list: init → configure → add → [fires in softirq] → del_timer_sync
7. del_timer_sync = SMP-safe cancel (waits for handler); del_timer is NOT
8. udelay(n): busy-wait, any context, n≤1ms
9. schedule_timeout(n): sleep, process context, set task state first
10. mdelay/busy-wait: NEVER while holding a lock
```

---

# SECTION 10: SPACED-REPETITION FLASHCARDS

## Beginner

**Q:** What does `HZ` represent in the Linux kernel?
**A:** The timer interrupt frequency in Hertz — how many timer interrupts occur per second. Defined in `<asm/param.h>`.

---

**Q:** What is a jiffy?
**A:** One tick of the system timer. Duration = 1/HZ seconds. `jiffies` is the global counter of ticks elapsed since boot.

---

**Q:** How do you convert 5 seconds to jiffies?
**A:** `5 * HZ`

---

**Q:** How do you convert jiffies to seconds?
**A:** `jiffies / HZ`

---

**Q:** What type is `jiffies` declared as?
**A:** `unsigned long volatile` — always store jiffies in `unsigned long`.

---

**Q:** What is xtime?
**A:** A `struct timespec` storing the current wall clock time (seconds since Unix epoch + nanoseconds). Located in `kernel/time/timekeeping.c`.

---

**Q:** What lock protects xtime?
**A:** `xtime_lock` — a seqlock (not a spinlock).

---

**Q:** What is the Unix epoch?
**A:** January 1, 1970, 00:00:00 UTC. `xtime.tv_sec` counts seconds since this date.

---

**Q:** What function do you call to initialize a kernel timer before use?
**A:** `init_timer(&my_timer);`

---

**Q:** What function activates (starts) a kernel timer?
**A:** `add_timer(&my_timer);`

---

## Intermediate

**Q:** Why is `jiffies` declared `volatile`?
**A:** To prevent the compiler from caching it in a register. The timer interrupt updates it asynchronously, so every loop iteration must re-read it from memory.

---

**Q:** What is the `jiffies_64` variable and why is it needed?
**A:** A 64-bit counter to prevent overflow. A 32-bit jiffies at HZ=1000 overflows in ~49.7 days. `jiffies_64` never overflows in a system's lifetime.

---

**Q:** How does the kernel alias `jiffies` to `jiffies_64` without changing existing code?
**A:** Via the linker script: `jiffies = jiffies_64;` overlays `jiffies` at the address of `jiffies_64`. On 32-bit systems, `jiffies` reads the lower 32 bits.

---

**Q:** Why does direct `jiffies` comparison fail after wraparound?
**A:** `jiffies` is unsigned. After wrapping from ULONG_MAX back to ~0, `jiffies > timeout` evaluates a small number against a large one, producing an incorrect result.

---

**Q:** How does `time_after(a, b)` handle wraparound?
**A:** `((long)(b) - (long)(a) < 0)` — signed subtraction. Correctly represents direction as long as the actual time difference is less than 2^31 ticks.

---

**Q:** What does `mod_timer()` return?
**A:** 0 if the timer was inactive before the call; 1 if it was active. Either way, the timer is now active with the new expiry.

---

**Q:** What is the TIMER_SOFTIRQ and when is it raised?
**A:** The softirq number for executing expired kernel timers. Raised by `run_local_timers()` (called from `update_process_times()`) every tick. Handled by `run_timer_softirq()`.

---

**Q:** What functions make up the timer interrupt's arch-independent work?
**A:** `tick_periodic()` → `do_timer()` + `update_process_times()`. `do_timer()` increments `jiffies_64`, updates wall time, calculates load average. `update_process_times()` charges CPU time, raises TIMER_SOFTIRQ, calls `scheduler_tick()`.

---

**Q:** What is USER_HZ and when is it used?
**A:** The HZ value that user-space historically expects (100 on x86). When exporting tick-based values to user-space, use `jiffies_to_clock_t()` to convert from HZ to USER_HZ units.

---

**Q:** What is BogoMIPS?
**A:** "Bogus MIPS" — the number of busy-loop iterations the CPU can do per second, stored in `loops_per_jiffy`. Computed at boot by `calibrate_delay()`. Used by `udelay()` to know how many loop iterations equal a given delay.

---

## Advanced

**Q:** Why must `get_jiffies_64()` acquire a lock on 32-bit architectures?
**A:** Reading a 64-bit value requires two 32-bit loads on a 32-bit CPU. These two loads are not atomic — the timer interrupt could increment `jiffies_64` between them, producing a torn read. The lock ensures both 32-bit halves are read consistently.

---

**Q:** What is the difference between `del_timer()` and `del_timer_sync()` on an SMP system?
**A:** `del_timer()` removes the timer from the pending list. On SMP, the handler may already be running on another CPU. `del_timer_sync()` waits until any executing instance of the handler completes on all CPUs. `del_timer_sync()` cannot be called from interrupt context.

---

**Q:** Why can't `del_timer_sync()` be called from interrupt context?
**A:** It may need to spin-wait for the timer handler to complete. Spinning while in interrupt context blocks the CPU from processing interrupts and can lead to deadlock (e.g., if the handler being waited for needs to be scheduled or waits for the interrupted CPU).

---

**Q:** Why can't a timer callback call `del_timer_sync()` on itself?
**A:** Deadlock. `del_timer_sync()` waits for the handler to finish, but the handler IS running, so it can never finish — infinite wait.

---

**Q:** Describe the 5-group timer wheel. Why is it used?
**A:** Timers are partitioned into groups (TVR: 256 immediate buckets; TVN1-TVN4: 64 buckets each for progressively farther expiry). When a timer softirq runs, only the current bucket needs to be checked. Timers cascade down from outer groups to inner groups as they approach expiry. This gives O(1) insertion and O(1) per-tick expiry check without sorting the full list.

---

**Q:** What must happen before `schedule_timeout()` for the task to actually sleep?
**A:** The task state must be set to `TASK_INTERRUPTIBLE` or `TASK_UNINTERRUPTIBLE` via `set_current_state()`. If the state is `TASK_RUNNING`, the scheduler will immediately reschedule the task and `schedule_timeout()` returns without sleeping.

---

**Q:** What does `schedule_timeout(MAX_SCHEDULE_TIMEOUT)` do?
**A:** Calls `schedule()` directly without setting a timer. The task sleeps indefinitely. The caller must have another mechanism (e.g., a wait queue wake-up) to wake the task. No timeout is guaranteed.

---

**Q:** What is the process accounting granularity issue with the tick-based approach?
**A:** Each tick, the kernel charges the entire tick to whichever process was running when the interrupt fired. In reality, multiple processes may have run during that tick, or the process may have entered/exited kernel mode many times. This is a coarse approximation — a stronger reason to prefer higher HZ or more sophisticated accounting.

---

## Scenario-Based

**Q:** Your driver allocates memory, starts a timer whose callback accesses that memory, then in cleanup frees the memory and calls `del_timer()`. It crashes on a 4-CPU machine but not on single-CPU. Why?
**A:** On SMP, the timer handler may be running on another CPU when `del_timer()` returns. `del_timer()` only removes the timer from the pending list — it doesn't wait for a running instance to finish. After `del_timer()` + free, the handler on the other CPU accesses freed memory. Fix: use `del_timer_sync()` before freeing memory.

---

**Q:** You want to delay a driver function by 500 microseconds. The function is called from an interrupt handler. Which delay function do you use?
**A:** `udelay(500)`. It busy-waits and is safe from any context including interrupt handlers. `schedule_timeout()` and `msleep()` require process context. `mdelay()` would work but is overkill for 500µs.

---

**Q:** You write `if (jiffies >= deadline)` to check if a timeout has passed. After running for 50 days (HZ=1000), the check starts behaving incorrectly. What happened and how do you fix it?
**A:** `jiffies` wrapped around (overflows in ~49.7 days at HZ=1000). After wrapping, `jiffies` is a small number while `deadline` is large; the `>=` comparison is inverted. Fix: use `time_after_eq(jiffies, deadline)` which uses signed arithmetic to handle wraparound correctly.

---

**Q:** A driver needs to wait 10ms before accessing hardware after a reset. It's called from process context, with no locks held. What is the best approach?
**A:** `msleep(10)` (which uses `schedule_timeout()` internally) — puts the calling task to sleep, yielding the CPU to other work during the 10ms wait. `mdelay(10)` would also work but wastes 10ms of CPU time. Since we have process context and no locks, sleeping is preferred.

---

# SECTION 11: KNOWLEDGE GRAPH

## Backward Dependencies (what Chapter 11 depends on)

```
Chapter 11 (Timers & Time Management)
    DEPENDS ON:
    ├── Hardware: PIT (x86), APIC, TSC, RTC
    │       Timer hardware generates the interrupt
    ├── Ch. 7: Interrupts and Interrupt Handlers
    │       Timer interrupt is a hardware interrupt
    │       Arch-dependent handler registered as interrupt handler
    ├── Ch. 8: Bottom Halves (Softirqs)
    │       TIMER_SOFTIRQ runs expired timer callbacks
    │       run_local_timers() raises TIMER_SOFTIRQ
    ├── Ch. 9/10: Synchronization (seqlocks, spinlocks)
    │       xtime_lock (seqlock) protects xtime
    │       xtime_lock also protects jiffies_64 updates
    └── Ch. 4: Process Scheduling
            scheduler_tick() called from tick_periodic()
            schedule_timeout() calls schedule()
            TASK_INTERRUPTIBLE / TASK_UNINTERRUPTIBLE states
```

## Forward Dependencies (what depends on Chapter 11)

```
Chapter 11 (Timers & Time Management)
    ENABLES:
    ├── Ch. 4: Process Scheduling
    │       Timeslice measurement in ticks
    │       Preemption timing
    │       Runqueue balancing triggered by tick
    ├── Drivers (all driver chapters)
    │       struct timer_list for hardware timeouts
    │       udelay/mdelay for hardware settling
    │       schedule_timeout for waiting operations
    ├── Networking subsystem
    │       TCP retransmission timers
    │       Socket timeout implementation
    ├── VFS / Filesystems
    │       Inode timestamps (atime/mtime/ctime) via xtime
    ├── Power Management
    │       Tickless operation (CONFIG_HZ) for power saving
    │       CPU idle management
    ├── RCU (Read-Copy-Update)
    │       rcu_check_callbacks() called every tick
    ├── User-space ABI
    │       gettimeofday(), time(), clock_gettime()
    │       select/poll timeouts
    │       /proc/uptime
    └── Profiling / Perf
            CPU profiling triggered by timer interrupt
            profile_tick(CPU_PROFILING) in tick_periodic()
```

## Cross-Subsystem Interactions

```
┌──────────────────────────────────────────────────────────────┐
│                   TIMER INTERRUPT                            │
│                   (HZ times/sec)                             │
└─────────────────────────┬────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────────────┐
          ▼               ▼                       ▼
   ┌─────────────┐  ┌──────────────┐    ┌──────────────────┐
   │  Scheduler  │  │  Time keeping│    │  Timer callbacks  │
   │ (Ch. 4)     │  │  xtime, jiff │    │  (TIMER_SOFTIRQ) │
   │ timeslice-- │  │  update_wall │    │  driver timeouts  │
   │ runqueue bal│  │  calc_load   │    │  net retransmit   │
   └─────────────┘  └──────────────┘    └──────────────────┘
          │               │                       │
          ▼               ▼                       ▼
   ┌─────────────┐  ┌──────────────┐    ┌──────────────────┐
   │  Process    │  │  User space  │    │  Kernel subsys   │
   │  preemption │  │  gettimeofday│    │  (networking,    │
   │  (need_sched│  │  uptime      │    │   vfs, rcu, etc) │
   └─────────────┘  └──────────────┘    └──────────────────┘
```

## Important Chains

```
TIMER INTERRUPT CHAIN:
Hardware PIT fires → IRQ0 handler (arch) → xtime_lock acquired
→ tick_periodic() → do_timer() [jiffies++, wall time, load avg]
→ update_process_times() [CPU accounting, softirq raise]
→ return from IRQ → TIMER_SOFTIRQ processed
→ run_timer_softirq() → expired callbacks execute

WALL TIME READ CHAIN (user-space):
gettimeofday() syscall → sys_gettimeofday() → do_gettimeofday()
→ read_seqbegin(&xtime_lock) loop → read xtime fields
→ read_seqretry() → if retry, loop again → copy_to_user()

SCHEDULE_TIMEOUT CHAIN:
set_current_state(TASK_INTERRUPTIBLE)
→ schedule_timeout(n) → init_timer, timer.fn = process_timeout
→ add_timer() → schedule() [task sleeps]
→ [timer fires] → TIMER_SOFTIRQ → process_timeout() → wake_up_process()
→ [task wakes] → del_timer_sync() → return remaining time

DELAY CHAIN (sub-tick):
udelay(n) → loops = n * loops_per_jiffy / 1000000
→ execute empty loop `loops` times → return
(loops_per_jiffy calibrated at boot by calibrate_delay())
```

## Where Chapter 11 Sits in the Kernel Big Picture

```
KERNEL ARCHITECTURE
├── Process Management (Ch. 3-6)
│   └── USES: jiffies for timeslice, schedule_timeout for waits
├── Memory Management (Ch. 11-17)
│   └── USES: timers for deferred memory ops (e.g., slab reclaim)
├── ► TIME MANAGEMENT (Ch. 11) ◄ ═══════════════════════════════╗
│   ├── Foundation: jiffies, HZ, xtime                          ║
│   ├── Mechanism: timer interrupt, tick_periodic               ║
│   └── Tools: timer_list, delays                               ║
│   All other subsystems pull time from HERE ════════════════════╝
├── VFS/Filesystems (Ch. 13-17)
│   └── USES: xtime for inode timestamps
├── Device Drivers
│   └── USES: timer_list, udelay/mdelay, schedule_timeout
├── Networking
│   └── USES: timer_list for TCP timers, socket timeouts
├── Synchronization (Ch. 9-10)
│   └── USED BY: xtime_lock, timer wheel bucket locks
└── Bottom Halves (Ch. 8)
    └── USED BY: TIMER_SOFTIRQ for timer callback execution
```

---

# SECTION 12: FINAL RETENTION FRAMEWORK

## 5-Minute Review (Absolute Essentials)

```
1. HZ = timer interrupt frequency; tick = 1/HZ seconds
2. jiffies = tick counter; jiffies_64 = 64-bit; linker overlay trick
3. time_after()/time_before() = wraparound-safe jiffies comparison
4. timer_list lifecycle: init → configure (expires/function/data) → add → del_timer_sync
5. del_timer vs del_timer_sync: ALWAYS prefer del_timer_sync on SMP
6. udelay = busy-wait (any context); schedule_timeout = sleep (process context only)
7. xtime = wall clock; seqlock; read with retry loop
```

## 30-Minute Review

Redo the 5-minute items, then add:
```
8.  Timer interrupt handler: tick_periodic → do_timer + update_process_times
9.  TIMER_SOFTIRQ raised by run_local_timers(); handles expired timer callbacks
10. jiffies volatile: prevents compiler from caching in register
11. USER_HZ vs HZ: always use jiffies_to_clock_t() when exporting to user-space
12. BogoMIPS = loops_per_jiffy; calibrated by calibrate_delay() at boot
13. schedule_timeout() implementation: sets timer, calls schedule(), del_timer_sync on wake
14. set_current_state() MUST be called before schedule_timeout()
15. Tickless kernel: CONFIG_HZ; dynamic timer interrupt for power savings
```

## 2-Hour Deep Review

Work through all 13 sections. Pay special attention to:
- Section 5 (First Principles): understand WHY the design choices were made
- Section 6 (Deep Dive): work through each concept with source file locations
- Section 7 (Interview Cheat Sheet): practice verbal answers aloud
- Section 10 (Flashcards): self-test, especially scenario-based cards

Draw from memory:
1. The full timer interrupt handler call chain
2. The struct timer_list fields and what each means
3. The jiffies_64/jiffies linker overlay diagram
4. The wraparound macro logic (signed subtraction)
5. The schedule_timeout() code flow

## Source Code Exploration Tasks (Specific and Practical)

```bash
# Task 1: Find and read the HZ definition for x86
find /usr/src/linux -name "param.h" -path "*/x86/*" | head -3
# Read <asm/param.h> for x86 — find HZ define

# Task 2: Read the jiffies declaration and wraparound macros
# File: include/linux/jiffies.h
# Look for: extern unsigned long volatile jiffies;
# Look for: time_after macro — verify signed subtraction logic

# Task 3: Read tick_periodic() and do_timer()
# File: kernel/timer.c (or kernel/time/tick-common.c in newer kernels)
# Trace the call chain from tick_periodic to jiffies_64 increment

# Task 4: Read the linker script overlay
# File: arch/x86/kernel/vmlinux.lds.S
# Search for: jiffies = jiffies_64

# Task 5: Read struct timer_list definition
# File: include/linux/timer.h
# Note all fields; trace add_timer() to where it inserts into the timer wheel

# Task 6: Read schedule_timeout()
# File: kernel/timer.c
# Verify: timer creation, add_timer, schedule(), del_timer_sync, return value

# Task 7: Understand udelay
# File: include/asm-generic/delay.h, arch/x86/lib/delay.c
# Trace: udelay → loops_per_jiffy → busy loop

# Task 8: Examine /proc/timer_list on a live system
cat /proc/timer_list | head -50
# Identify: current jiffies value, tick_device info, pending timers

# Task 9: Look at timer stats
echo 1 > /proc/timer_stats
sleep 5
echo 0 > /proc/timer_stats
cat /proc/timer_stats
# Identify which kernel subsystems create the most timers

# Task 10: Write a simple kernel module that:
#   - Uses a struct timer_list
#   - Prints a message every second for 10 seconds
#   - Properly calls del_timer_sync in module exit
# This exercises the full timer lifecycle
```

---

# SECTION 13: WHAT I MUST REMEMBER FOREVER

## Most Important Concepts

```
1. TIME BASE: HZ (interrupts/sec) → tick (1/HZ sec) → jiffies (tick counter since boot)

2. JIFFIES DUALITY:
   - jiffies: unsigned long, 32-bit on 32-bit arches (lower half of jiffies_64)
   - jiffies_64: always 64-bit, never overflows in practice
   - Linked via linker script overlay

3. WRAPAROUND IS REAL AND SILENT:
   - At HZ=1000: 32-bit jiffies wraps in ~49.7 days
   - ALWAYS use time_after()/time_before() — NEVER raw comparison

4. TIMER LIFECYCLE:
   init_timer → configure (expires=jiffies+n, function=cb, data=arg) → add_timer
   → [fires in TIMER_SOFTIRQ] → del_timer_sync before freeing resources

5. SMP SAFETY: del_timer_sync ALWAYS over del_timer when handler might be running

6. CONTEXT RULES:
   - udelay/mdelay: any context, busy-waits
   - schedule_timeout: process context only, set task state first, no lock held
   - timer callbacks: softirq context, cannot sleep

7. WALL TIME: xtime = struct timespec, seqlock-protected, initialized from RTC at boot
```

## Most Interview-Relevant Facts

```
- HZ is arch-defined; never hardcode 100
- jiffies overflows: 49.7 days (HZ=1000), 497 days (HZ=100)
- time_after/time_before use signed subtraction for wraparound safety
- del_timer_sync waits for handler completion on ALL CPUs; del_timer does not
- del_timer_sync cannot be called from interrupt context or timer handler itself
- schedule_timeout requires process context and TASK_INTERRUPTIBLE/UNINTERRUPTIBLE state
- Timer callbacks run in TIMER_SOFTIRQ context (cannot sleep)
- xtime seqlock: readers use read_seqbegin/read_seqretry loop
- BogoMIPS = loops_per_jiffy, calibrated at boot, used by udelay()
- Tickless (CONFIG_HZ): fires timer IRQ only when needed — best for power savings
```

## Common Conceptual Traps

```
TRAP 1: "I can just use del_timer() on SMP"
→ NO. Handler may be running on another CPU. Use del_timer_sync().

TRAP 2: "I can compare jiffies directly: if (jiffies > timeout)"
→ NO. Fails after wraparound. Use time_after(jiffies, timeout).

TRAP 3: "schedule_timeout() will sleep even if I forgot to set task state"
→ NO. If state is TASK_RUNNING, scheduler picks the task immediately.

TRAP 4: "I can call del_timer_sync from my timer callback"
→ NO. Deadlock. The callback is running; del_timer_sync waits for it to finish.

TRAP 5: "mdelay(50) is fine to call while holding a spinlock"
→ NO. Other CPUs spinning on the lock waste 50ms. Causes latency and may trigger soft lockup.

TRAP 6: "jiffies_64 and jiffies are different variables"
→ TRICK. On 64-bit systems they ARE the same. On 32-bit, jiffies = lower 32 bits via linker overlay.

TRAP 7: "Higher HZ is always better"
→ NO. More interrupt overhead, cache thrashing, power consumption. Tickless is the modern answer.

TRAP 8: "I can read xtime with a regular spinlock"
→ NO. xtime uses a seqlock. Use read_seqbegin/read_seqretry for reads.
```

## One-Liner Mental Hooks

```
HZ    = "heartbeats per second"
tick  = "one heartbeat duration"
jiffies = "odometer: ticks since boot"
jiffies_64 = "odometer that never rolls over"
time_after = "circular clock: signed subtraction handles the wrap"
timer_list = "self-destructing one-shot alarm clock"
del_timer_sync = "cancel alarm AND wait for it to stop ringing"
TIMER_SOFTIRQ = "quiet time when alarms ring (not during meetings)"
xtime = "wall calendar, seqlock-guarded, RTC-initialized"
udelay = "spin in place counting to N"
schedule_timeout = "set alarm, fall asleep, wake when alarm or signal"
BogoMIPS = "how fast the CPU can count to nothing"
tickless = "alarm clock that only rings when there's something to do"
USER_HZ = "the lie we tell user-space about our tick rate"
```

---

*End of Chapter 11 Study Notes — Linux Kernel Timers and Time Management*
*Generated for high-retention self-study and technical interview preparation*
