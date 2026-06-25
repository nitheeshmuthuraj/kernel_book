# Chapter 18: Debugging — Complete High-Retention Study Notes

---

## Table of Contents

1. [Chapter Snapshot](#1-chapter-snapshot)
2. [Chapter Summary](#2-chapter-summary)
3. [Memory Map](#3-memory-map)
4. [Mental Models](#4-mental-models)
5. [First-Principles Explanation](#5-first-principles-explanation)
6. [Deep Dive by Major Concept](#6-deep-dive-by-major-concept)
7. [Interview Cheat Sheet](#7-interview-cheat-sheet)
8. [Kernel Developer Notes](#8-kernel-developer-notes)
9. [Revision Notes (One-Page Sheet)](#9-revision-notes-one-page-sheet)
10. [Spaced-Repetition Flashcards](#10-spaced-repetition-flashcards)
11. [Knowledge Graph](#11-knowledge-graph)
12. [Final Retention Framework](#12-final-retention-framework)
13. [What I Must Remember Forever](#13-what-i-must-remember-forever)

---

## 1. Chapter Snapshot

```
+----------------------+----------------------------------------------------------+
| Chapter Name         | Chapter 18: Debugging                                    |
+----------------------+----------------------------------------------------------+
| Primary Subsystem    | Kernel Infrastructure / Debugging Facilities             |
| / Theme              |                                                          |
+----------------------+----------------------------------------------------------+
| Why This Chapter     | Kernel debugging is qualitatively harder than user-space |
| Matters              | debugging. No glibc, no ptrace on yourself, faults bring |
|                      | down the whole system. Every kernel developer must master|
|                      | these tools or waste enormous time chasing bugs.         |
+----------------------+----------------------------------------------------------+
| Top 10 Kernel Terms  | 1. printk / loglevel                                     |
|                      | 2. Oops                                                  |
|                      | 3. Kernel panic                                          |
|                      | 4. ksymoops / kallsyms                                   |
|                      | 5. BUG() / BUG_ON() / panic()                            |
|                      | 6. Magic SysRq                                           |
|                      | 7. kgdb                                                  |
|                      | 8. git bisect                                            |
|                      | 9. CONFIG_DEBUG_KERNEL / atomicity checking              |
|                      | 10. printk_ratelimit()                                   |
+----------------------+----------------------------------------------------------+
| Top APIs / Structs   | printk(), early_printk(), BUG(), BUG_ON(), BUILD_BUG_ON()|
| / Files              | panic(), dump_stack(), printk_ratelimit()                 |
|                      | /proc/kmsg, /proc/kcore, /proc/sys/kernel/sysrq          |
|                      | System.map, vmlinux, drivers/char/sysrq.c                |
|                      | Documentation/sysrq.txt                                  |
+----------------------+----------------------------------------------------------+
| Prerequisites        | Ch 9 (Kernel Synchronization, spinlocks, atomicity)      |
|                      | Ch 7 (Interrupts and interrupt context)                  |
|                      | Basic understanding of kernel memory layout              |
|                      | Familiarity with git basics                              |
+----------------------+----------------------------------------------------------+
| Most Interview-      | - How does printk differ from printf?                    |
| Relevant Topics      | - What is a kernel oops vs. a kernel panic?              |
|                      | - How do you decode an oops back trace?                  |
|                      | - What is kallsyms and why was it introduced?            |
|                      | - How do you debug a race condition in the kernel?       |
|                      | - What is git bisect and when would you use it?          |
|                      | - How does CONFIG_DEBUG_SPINLOCK_SLEEP help?             |
|                      | - When is printk() unusable?                             |
+----------------------+----------------------------------------------------------+
```

---

## 2. Chapter Summary

### 2.1 Getting Started With Kernel Debugging

**What is it?**
Kernel debugging is the process of identifying why implementation diverges from intention in kernel code. Unlike user-space debugging, you cannot rely on the OS to manage failures for you — you ARE the OS.

**Why does it exist?**
Bugs in the kernel manifest in forms unavailable in user-space: race conditions across CPUs, interrupt/process context mixing, hardware interaction errors, locking protocol violations, and reference-count errors. The causal chain from error to symptom is often long and non-obvious.

**What you need to start:**
1. A well-defined, ideally reproducible bug
2. A kernel version where the bug exists (narrowing it down helps enormously)
3. Knowledge of the relevant subsystem code

**What breaks if misunderstood?**
Without a systematic approach, kernel developers chase symptoms rather than root causes. A NULL pointer dereference symptom might be caused by a missing reference count introduced three function calls earlier under a race condition.

**Interview question:** "How would you approach debugging a kernel bug you cannot reproduce consistently?"

---

### 2.2 printk() — The Primary Kernel Logging Tool

**What is it?**
`printk()` is the kernel's formatted print function, analogous to `printf()` in user-space. It writes messages to an in-kernel circular log buffer.

**Why does it exist?**
Kernel code needs to communicate diagnostic information, but it operates in contexts where user-space facilities (libc, file I/O, stdout) are unavailable. `printk()` is designed to work from any context: interrupt or process, with any lock held, on any CPU, simultaneously.

**Where is it used?**
Everywhere in the kernel — from boot infrastructure to driver error reporting to debugging instrumentation.

**What breaks if misunderstood?**
- Forgetting loglevels leads to either missing messages (filtered by console_loglevel) or flooding the console with noise.
- Calling printk() before console initialization (early boot) produces no output; use `early_printk()` instead.
- Calling it at extremely high frequency without rate-limiting renders the system unusable.

**Interview question:** "What are the loglevels in printk() and how does the kernel decide what to display on the console?"

---

### 2.3 Kernel Oops

**What is it?**
An oops is the kernel's error report when something goes wrong (illegal memory access, illegal instruction, etc.). It dumps register state and a call stack (back trace) to the console.

**Why does it exist?**
The kernel cannot simply crash like a user-space process. It must attempt to communicate the problem, clean up, and continue if possible. An oops is the mechanism for this.

**What happens after an oops?**
- If in **interrupt context**: system panics (cannot recover).
- If in the **idle task (pid 0)** or **init (pid 1)**: system panics.
- If in **any other process**: kernel kills that process and tries to continue.

**What breaks if misunderstood?**
Misreading an oops (e.g., treating the faulting address as the bug location rather than tracing back through the call stack) leads to wasted debugging effort.

**Interview question:** "What is the difference between a kernel oops and a kernel panic? When does an oops become a panic?"

---

### 2.4 ksymoops and kallsyms

**What is it?**
Two mechanisms for translating raw memory addresses in an oops back trace into human-readable function names.

- **ksymoops**: External user-space tool; required `System.map` file and correct kernel version matching.
- **kallsyms** (CONFIG_KALLSYMS): In-kernel symbol table; address-to-symbol mapping embedded in the kernel image at compile time.

**Why does it exist?**
Without symbol resolution, a back trace is just a list of hex addresses — useless to humans. kallsyms solved the fragility of ksymoops (version mismatches, missing System.map files).

**Trade-off:**
kallsyms increases kernel image size (all function names stored in permanently mapped kernel memory). `CONFIG_KALLSYMS_ALL` also stores non-function symbols.

**Interview question:** "What is kallsyms? What problem did it solve compared to ksymoops?"

---

### 2.5 Kernel Debugging Configuration Options

**What is it?**
A set of compile-time options under `CONFIG_DEBUG_KERNEL` that enable runtime checks for common kernel programming errors.

**Key options:**
- `CONFIG_PREEMPT=y` — enables kernel preemption (exposes more races)
- `CONFIG_DEBUG_KERNEL=y` — master switch for debug options
- `CONFIG_KALLSYMS=y` — in-kernel symbol table
- `CONFIG_DEBUG_SPINLOCK_SLEEP=y` — detect sleeping while holding a spinlock (atomicity violation checker)

**Atomicity violation detection:**
The kernel maintains a preemption counter. If a task attempts to sleep (or call something that might sleep) while the counter is non-zero (atomic context), the kernel prints a warning and back trace. This catches: calling `schedule()` with a lock held, blocking memory allocation with a lock held, sleeping while holding per-CPU data references.

**Interview question:** "What is an atomicity violation in the kernel? How does CONFIG_DEBUG_SPINLOCK_SLEEP help detect it?"

---

### 2.6 BUG(), BUG_ON(), panic(), dump_stack()

**What is it?**
Assertion and diagnostic macros/functions for flagging impossible states.

- `BUG()` — triggers an oops immediately (undefined instruction on most architectures)
- `BUG_ON(condition)` — triggers oops if condition is true; uses `unlikely()` internally
- `BUILD_BUG_ON(condition)` — compile-time assertion; aborts compilation if true
- `panic(fmt, ...)` — prints message, halts the kernel immediately
- `dump_stack()` — prints register dump and back trace without crashing

**Pitfall:** `BUG_ON()` assertions should have **no side effects** — there is discussion of compiling them away in embedded kernels (CONFIG_BUG could theoretically be disabled).

**Interview question:** "What is the difference between BUG(), BUG_ON(), and panic()? When would you use each?"

---

### 2.7 Magic SysRq Key

**What is it?**
A kernel mechanism (Alt+PrintScreen+key) that allows communication with the kernel regardless of its current state, even on a partially hung system.

**Key commands:**
- SysRq-s — sync dirty buffers to disk
- SysRq-u — unmount all filesystems
- SysRq-b — reboot
- SysRq-t — dump all task information
- SysRq-p — dump registers
- SysRq-m — dump memory info

**Safe reboot sequence:** s → u → b (sync, unmount, reboot — safer than hard reset)

**Enabled via:** `CONFIG_MAGIC_SYSRQ` at compile time + `echo 1 > /proc/sys/kernel/sysrq` at runtime.

**Implementation:** `drivers/char/sysrq.c`

**Interview question:** "How would you safely reboot a hung Linux kernel without risking filesystem corruption?"

---

### 2.8 gdb and kgdb

**gdb on the kernel:**
```
gdb vmlinux /proc/kcore
```
- `vmlinux`: uncompressed kernel image in build root
- `/proc/kcore`: kernel memory as a core file (requires root)
- Can read variables, disassemble functions
- **Cannot**: modify kernel data, set breakpoints, single-step

**kgdb:**
- External patch (not in mainline at time of writing)
- Two-machine setup: target machine runs kgdb-patched kernel; host machine runs gdb over null-modem serial cable
- Full debugger capability: read/write variables, breakpoints, watchpoints, single-stepping, function execution

**Interview question:** "What are the limitations of using gdb directly on a running kernel? How does kgdb overcome them?"

---

### 2.9 Probing Techniques: UID Conditional, Condition Variables, Statistics

**UID as conditional:**
```c
if (current->uid != 7777) {
    /* old algorithm */
} else {
    /* new algorithm under test */
}
```
Allows safe testing of new implementations alongside existing ones, using a dedicated test UID.

**Condition variables:**
Global variable checked as a branch condition; set via /proc interface or debugger. Enables runtime toggling of debug code paths.

**Statistics:**
Global counters (`foo_stat`, `bar_stat`) incremented per event; exported via /proc or read by debugger. Useful for understanding frequency ratios between events. Note: not SMP-safe without atomic operations — acceptable for temporary debugging.

---

### 2.10 Rate Limiting and Occurrence Limiting

**Rate limiting (time-based):**
```c
static unsigned long prev_jiffy = jiffies;
if (time_after(jiffies, prev_jiffy + 2*HZ)) {
    prev_jiffy = jiffies;
    printk(KERN_ERR "message\n");
}
```
Or use `printk_ratelimit()`: allows 1 message/5 seconds, burst of 10 before cap.

**Occurrence limiting (count-based):**
```c
static unsigned long limit = 0;
if (limit < 5) {
    limit++;
    printk(KERN_ERR "message\n");
}
```
Caps total output regardless of time.

**Critical detail:** Variables must be `static` and local to persist across calls.

---

### 2.11 Binary Search to Find the Culprit Change

**Manual approach:**
Bisect kernel versions between last-known-good and first-known-bad. Standard binary search: O(log n) versions to test.

**git bisect:**
```bash
git bisect start
git bisect bad <bad_revision>
git bisect good v2.6.28
# compile, test, then:
git bisect good   # or: git bisect bad
# repeat until git prints the offending commit
```
Can restrict to specific directories:
```bash
git bisect start -- arch/x86
```

**Interview question:** "How would you find which kernel commit introduced a regression? Walk me through git bisect."

---

## 3. Memory Map

```
Chapter 18: Kernel Debugging
│
├── PHILOSOPHY
│   ├── Kernel bugs are harder than user-space bugs
│   ├── Long causal chains (race → use-after-free → NULL deref → oops)
│   └── Reproducibility is the most valuable asset
│
├── PRINTING AND LOGGING
│   ├── printk()
│   │   ├── Works from any context (interrupt, atomic, SMP)
│   │   ├── Loglevels: EMERG(0) ... DEBUG(7)
│   │   ├── console_loglevel controls what appears on console
│   │   ├── Circular log buffer (LOG_BUF_LEN, CONFIG_LOG_BUF_SHIFT)
│   │   └── klogd → /proc/kmsg or syslog() → syslogd → /var/log/messages
│   ├── early_printk()
│   │   └── Works before console initialization (arch-specific)
│   └── printk_ratelimit()
│       ├── 1 msg/5 sec default, burst of 10
│       └── Tunable via sysctl
│
├── OOPS AND PANICS
│   ├── Oops = error report (registers + back trace)
│   │   ├── interrupt context → panic
│   │   ├── pid 0 or pid 1 → panic
│   │   └── other process → kill process, continue
│   ├── ksymoops (legacy) — needs System.map
│   ├── kallsyms (CONFIG_KALLSYMS) — in-kernel symbol table
│   └── BUG() / BUG_ON() / BUILD_BUG_ON() / panic() / dump_stack()
│
├── DEBUG CONFIGURATION
│   ├── CONFIG_DEBUG_KERNEL (master switch)
│   ├── CONFIG_PREEMPT (expose race conditions)
│   ├── CONFIG_DEBUG_SPINLOCK_SLEEP (atomicity violations)
│   ├── CONFIG_KALLSYMS / CONFIG_KALLSYMS_ALL
│   └── Slab, high-mem, I/O mapping, stack-overflow checks
│
├── DEBUGGERS
│   ├── gdb (vmlinux + /proc/kcore) — read-only, no breakpoints
│   └── kgdb (patch) — full debug over serial, two machines
│
├── PROBING TECHNIQUES
│   ├── UID conditional (process-context testing)
│   ├── Condition variable (global toggle)
│   ├── Statistics (global counters + /proc export)
│   ├── Rate limiting (time_after + 2*HZ)
│   └── Occurrence limiting (static counter cap)
│
└── FINDING REGRESSION SOURCE
    ├── Manual binary search (kernel versions)
    └── git bisect (per-commit precision)
```

---

## 4. Mental Models

### 4.1 printk() — The Black Box Flight Recorder

**Analogy:** printk() is like the flight data recorder in an aircraft. It captures events continuously in a circular buffer, is hardened to work in the most extreme conditions (crash imminent), and its output is what investigators use after a crash.

- **Corresponds to:** `printf()` in user-space, but hardened
- **Circular buffer** = fixed-size tape that overwrites the oldest data
- **Loglevels** = message priority/severity classification
- **console_loglevel** = the threshold below which messages get "radioed to ground control" (displayed on console)
- **klogd** = the crash investigator reading the black box

**Where analogy helps:** Understanding why you can call printk() from interrupt context — the "flight recorder" always works, even when the rest of the aircraft is failing.

**Where analogy breaks down:** A real flight recorder doesn't filter what it records. printk() does filter what reaches the console (but all messages go to the log buffer).

**Interaction with other subsystems:** printk() touches interrupt handling (can be called in IRQ context), memory (circular buffer in kernel BSS), and the scheduler (klogd wakes up when new data arrives).

---

### 4.2 Oops — The Kernel's Crash Report

**Analogy:** An oops is like a car's airbag system — it activates when something goes catastrophically wrong, records the state of the car at the moment of impact (register dump), and depending on severity either allows the driver (process) to walk away injured or totals the car (panic).

- **Register dump** = crash scene photographs
- **Back trace** = sequence of events leading to the crash (skid marks, witnesses)
- **ksymoops** = forensic analyst needing a separate reference manual (System.map)
- **kallsyms** = forensic analyst with the manual built in to their head

**Where analogy helps:** Understanding the distinction between oops (survivable) and panic (fatal) based on context.

**Where analogy breaks down:** Unlike an airbag, an oops does not physically prevent further damage. After an oops, the kernel is in an inconsistent state — it might continue but may corrupt data further.

---

### 4.3 Atomicity Violation — The Library Rule

**Analogy:** Imagine you're in a library reading room (atomic context = holding a spinlock). The library rule says: no sleeping, no wandering out to get food (blocking operations). The CONFIG_DEBUG_SPINLOCK_SLEEP mechanism is like a vigilant librarian who catches you nodding off and immediately sounds an alarm and files a report (back trace).

- **Spinlock held** = sitting in the reading room
- **Sleeping** = leaving to get food (cannot do this)
- **Preemption counter > 0** = "you are currently in a reading room"
- **Warning + back trace** = librarian's incident report

**Where analogy helps:** Understanding why `schedule()`, `kmalloc(GFP_KERNEL)`, or per-CPU data references are illegal in atomic context.

**Where analogy breaks down:** In real life, sleeping in a library causes social embarrassment. In the kernel, it causes deadlock — the lock can never be released because the holder is sleeping, and the waiter can never acquire it.

---

### 4.4 git bisect — Binary Search in Time

**Analogy:** Finding the bug-introducing commit with git bisect is like playing "hot/cold" with history. You stand in the middle of a timeline, test if the bug is there. If "cold" (no bug), move forward in time. If "hot" (bug present), move backward. Each step halves the search space.

- **Good commit** = known clean state
- **Bad commit** = known broken state
- **git bisect good/bad** = "colder/hotter"
- **O(log n) steps** = binary search efficiency

**Where analogy helps:** Understanding why you only need ~10 steps even with 1000 commits between good and bad.

**Where analogy breaks down:** Unlike simple hot/cold, some commits may not compile or may have unrelated bugs — requiring manual skip steps (`git bisect skip`).

---

### 4.5 Magic SysRq — The Emergency Override Panel

**Analogy:** SysRq is like the emergency stop controls in a nuclear power plant. Even if the control room software has crashed, the physical emergency buttons are hardwired directly to the safety systems. The safe shutdown sequence (s→u→b) is like "SCRAM" — an ordered, safe shutdown.

- **Regular keyboard** = normal software interface (may be locked)
- **SysRq key combo** = hardwired emergency override, bypasses software state
- **SysRq-s** = flush reactor cooling (sync data)
- **SysRq-u** = controlled shutdown of systems (unmount)
- **SysRq-b** = full SCRAM (reboot)

**Where analogy breaks down:** If the kernel is truly hard-locked (deadlock with interrupts disabled), even SysRq won't work — it is handled in the interrupt handler.

---

## 5. First-Principles Explanation

### 5.1 Why printk() Must Work Everywhere

**Problem:** Diagnostic output is most needed exactly when the system is in its worst state — holding locks, in interrupt handlers, during early boot, under memory pressure.

**Constraints that forced this design:**
- Cannot acquire a mutex (may sleep — deadlock in interrupt context)
- Cannot allocate memory (may fail under pressure)
- Cannot use VFS (filesystem may not be mounted)
- Must handle multiple CPUs writing simultaneously
- Must not lose data silently

**Solution — Circular buffer:**
The circular buffer in BSS (no allocation needed), written with minimal locking (spinlock for the buffer internals), allows concurrent writes from any context. The tradeoff: old messages can be overwritten. This is acceptable because: the most recent messages are most relevant to the current problem, and predictable behavior (overwrite) beats unpredictable behavior (OOM kill).

**Alternative designs considered:**
- DMA to a serial port: complex, architecture-dependent, lossy
- In-memory ring with no lock: fine for single CPU, broken on SMP
- Write to disk: requires filesystem, impossible in IRQ context

**Without printk():** Developers would resort to hardware-specific techniques (JTAG, serial port bit-banging), making kernel debugging orders of magnitude harder and less accessible.

---

### 5.2 Why Oops Distinguishes Context

**Problem:** When the kernel faults, should it always halt? Or try to recover?

**Constraints:**
- Halting always is too conservative — a single bad driver would kill the system permanently
- Never halting is dangerous — a corrupted kernel continuing to run may corrupt data
- Context determines recoverability

**First principles of the decision tree:**
1. **Interrupt context**: No associated process to kill; the interrupt handler is not a schedulable entity. The only recovery is to halt — hence panic.
2. **pid 0 (swapper/idle)** or **pid 1 (init)**: These are fundamental to the scheduler and process tree respectively. Without them the system cannot function.
3. **Any other process**: The process has a defined userspace context and address space. Killing it is safe — the kernel can return to the scheduler and pick another process.

**Trade-off:** Continuing after an oops risks further corruption, but allows the system to limp along and potentially dump more diagnostic info (more oopses, log entries).

---

### 5.3 Why kallsyms Is In-Kernel Instead of External

**Problem with ksymoops:** Requires the correct System.map for the exact running kernel build. End users frequently have the wrong file, leading to garbage decoded output. Developer builds don't match distro kernels.

**First principles:** The kernel image at runtime IS its own reference. Embedding the symbol table in the image guarantees that the address → name mapping is always correct for that exact build.

**Cost analysis:**
- Cost: Several KB to ~200KB of permanently mapped kernel memory (depending on CONFIG_KALLSYMS_ALL)
- Benefit: Correct oops decoding, always, for all users, on all configurations
- Verdict: Memory is cheap relative to the value of debuggable crash reports in production

**Alternative:** DWARF/STABS debug info in the kernel — rejected because these are much larger and the full debug info is not needed at runtime (only symbol names and addresses).

---

### 5.4 Why Sleeping While Atomic Is Catastrophic

**First principles of spinlocks:**
A spinlock's correctness invariant is: the holder will release it "soon" (in bounded time), so waiters can spin rather than sleep. "Soon" is guaranteed only because atomic sections cannot be preempted or sleep.

**What breaks if you sleep while holding a spinlock:**
1. The sleeping task releases the CPU to the scheduler.
2. Another task running on the same CPU needs the same spinlock.
3. That task spins waiting for the lock.
4. But the lock holder is not running (it's sleeping), and on a uniprocessor it can never run as long as anything else is spinning.
5. System deadlock.

**On SMP:** Another CPU could eventually schedule the sleeping holder. But the spinning CPU wastes cycles, and if the spinlock protects a timer or interrupt resource, the interrupt cannot fire — escalating the deadlock.

**Why CONFIG_DEBUG_SPINLOCK_SLEEP is critical:** These bugs are often invisible without the checker. The code may appear to work fine on lightly loaded systems and only deadlock under specific scheduling scenarios.

---

### 5.5 Why git bisect Is O(log n) Not O(n)

**First principles:** Finding which commit introduced a bug is a classic search problem. With n commits between good and bad:
- Linear search: n/2 average tests
- Binary search: log₂(n) average tests

**Example:** 100 commits between good and bad: linear needs ~50 tests; binary needs ~7 tests. For 1000 commits: linear ~500 tests, binary ~10 tests.

**Why this matters for kernel development:** A single kernel version bump (e.g., 2.6.28 → 2.6.33) may contain thousands of commits. Manual bisection of kernel versions reduces to a range of perhaps 10-50 commits. git bisect then pinpoints the exact commit within those 50 in just ~6 additional tests.

---

## 6. Deep Dive by Major Concept

### 6.1 printk()

**A. What it is:**
The kernel's formatted logging function. Writes to an in-kernel circular buffer. May or may not display to console depending on loglevel vs. console_loglevel.

**B. Why it exists:**
User-space logging facilities (libc printf, write syscall, syslog) are unavailable or unsafe in kernel context. A robust, context-independent logging facility is essential.

**C. Core mechanism (step-by-step):**
1. Caller invokes `printk(KERN_ERR "message\n")`
2. The loglevel prefix (`<3>`) is prepended to the string
3. The message is formatted and written into `__log_buf[]` (circular buffer) with a spinlock protecting the buffer internals
4. If the message's loglevel numerically < `console_loglevel`, it is also emitted to registered console devices
5. The `klogd` daemon wakes up (via poll/read on `/proc/kmsg` or `syslog()` syscall), reads new entries from the buffer
6. `klogd` forwards to `syslogd`, which appends to `/var/log/messages`

**D. Important APIs/macros:**

| Name | Purpose | Notes |
|------|---------|-------|
| `printk(level, fmt, ...)` | Kernel log | level is a string prefix like `KERN_ERR` |
| `KERN_EMERG` | `"<0>"` | System is dead |
| `KERN_ALERT` | `"<1>"` | Immediate attention |
| `KERN_CRIT` | `"<2>"` | Critical |
| `KERN_ERR` | `"<3>"` | Error |
| `KERN_WARNING` | `"<4>"` | Warning |
| `KERN_NOTICE` | `"<5>"` | Noteworthy |
| `KERN_INFO` | `"<6>"` | Informational |
| `KERN_DEBUG` | `"<7>"` | Debug (often filtered) |
| `DEFAULT_MESSAGE_LOGLEVEL` | Default if omitted | Currently `KERN_WARNING` |
| `early_printk()` | Print before console init | Not portable; x86 supports it |
| `printk_ratelimit()` | Returns 0 if rate-limited | 1 msg/5s, burst of 10 |

**Pitfalls:**
- Omitting loglevel defaults to WARNING — your debug messages appear as warnings
- Using printk() before console init: output goes nowhere (use early_printk() if arch supports it)
- Flooding with printk() in hot paths: use printk_ratelimit() or occurrence limiting
- Missing `\n` at end of messages: messages may be concatenated incorrectly

**E. Source code orientation:**
- `kernel/printk.c` (or `kernel/printk/printk.c` in modern kernels) — main implementation
- `include/linux/kernel.h` — loglevel macros
- `include/linux/printk.h` — declarations
- `LOG_BUF_LEN` and `CONFIG_LOG_BUF_SHIFT` in Kconfig

**F. Runtime behavior:**
- Circular buffer size: default 16KB on uniprocessor, configurable via `CONFIG_LOG_BUF_SHIFT`
- Messages oldest-first, newest overwrite oldest on overflow
- `dmesg` command reads `/proc/kmsg` (or uses `klogctl` syscall)

**G. Debugging view:**
```bash
dmesg                          # Read kernel ring buffer
dmesg -l err,warn              # Filter by level
cat /proc/kmsg                 # Raw kernel message stream (blocks)
journalctl -k                  # Kernel messages via systemd journal
/var/log/kern.log              # Kernel log file (distro-dependent)
```

**H. Interview lens:**
- "How does printk() differ from printf()?" — loglevel, context independence, circular buffer
- "Why can printk() be called from interrupt context?" — uses spinlock internally, no sleeping
- "What happens if you call printk() before console init?" — message goes to log buffer but nothing appears on console; use early_printk()

**I. Memory hook:**
"printk = printf + loglevel + any-context safety + circular buffer"

---

### 6.2 Kernel Oops

**A. What it is:**
An error event in the kernel that results in printing register contents and a call back trace to the console. The kernel attempts recovery based on execution context.

**B. Why it exists:**
The kernel needs a mechanism to communicate faults, provide forensic information to developers, and attempt graceful recovery — all while potentially in an extremely degraded state.

**C. Core mechanism (step-by-step):**
1. CPU raises an exception (page fault, undefined instruction, alignment error, etc.)
2. The kernel's architecture-specific exception handler is invoked
3. The handler determines the fault is unrecoverable in the current context
4. `die()` is called (architecture-specific), which:
   a. Prints "Oops:" message and exception type
   b. Dumps register contents
   c. Calls `show_stack()` or equivalent for back trace
   d. If kallsyms enabled: resolves addresses to symbols inline
5. Context-dependent recovery:
   - interrupt context → `panic()`
   - pid 0 or 1 → `panic()`
   - other process → `do_exit(SIGSEGV)` or similar, schedule next task

**D. Decoding an oops:**
```
Oops: Exception in kernel mode, sig: 4
Unable to handle kernel NULL pointer dereference at virtual address 00000001
...
Call trace:
[c013ab30] tulip_timer+0x128/0x1c4      <- offset 0x128 into tulip_timer, fn size 0x1c4
[c0020744] run_timer_softirq+0x10c/0x164
[c001b864] do_softirq+0x88/0x104
[c0007e80] timer_interrupt+0x284/0x298
...
```
The offset (e.g., `+0x128/0x1c4`) means the crash was at byte offset 0x128 within the function `tulip_timer`, which is 0x1c4 bytes total. Use `addr2line` or `objdump` to find the exact source line.

**E. Source code orientation:**
- `arch/x86/kernel/traps.c` — x86 exception handling
- `arch/*/kernel/traps.c` — architecture-specific
- `kernel/panic.c` — panic() implementation
- `lib/dump_stack.c` — dump_stack() implementation

**F. Runtime behavior:**
```
oops → die() → show_registers() → show_stack() → context check → panic or kill process
```

**G. Debugging view:**
```bash
dmesg | grep -A 30 "Oops"     # Find oops in log
addr2line -e vmlinux <addr>   # Convert address to source line
objdump -d vmlinux | grep -A 20 "<tulip_timer>" # Disassemble function
```

**H. Interview lens:**
- "What causes a kernel panic vs. a kernel oops?"
- "How do you find the exact source line from an oops offset like +0x128/0x1c4?"
- "What is the significance of 'Not tainted' in an oops?"

**I. Memory hook:**
"Oops = kernel's crash report. Panic if no process to kill. Otherwise, kill the process."

---

### 6.3 kallsyms

**A. What it is:**
An in-kernel facility storing the mapping from kernel function addresses to their symbolic names. Enabled by `CONFIG_KALLSYMS`. Allows the kernel to print human-readable back traces without external tools.

**B. Why it exists:**
Replaced the fragile ksymoops workflow where end users needed to match a System.map file to the exact running kernel build — a process that frequently failed.

**C. Core mechanism:**
At compile time, a script (`scripts/kallsyms.c`) processes the final linked kernel binary, extracts all symbol addresses and names, and generates a C file that is compiled into the kernel. This data is stored in a compressed table in read-only kernel memory.

At runtime, `kallsyms_lookup_name()` and `sprint_symbol()` perform address → name lookups used by back trace printing code.

**D. Important config options:**
| Option | Effect |
|--------|--------|
| `CONFIG_KALLSYMS` | Store function symbol names |
| `CONFIG_KALLSYMS_ALL` | Also store non-function symbols |
| `CONFIG_KALLSYMS_EXTRA_PASS` | Second build pass (for debugging kallsyms itself) |

**E. Source code orientation:**
- `kernel/kallsyms.c` — runtime lookup
- `scripts/kallsyms.c` — build-time symbol table generator
- `include/linux/kallsyms.h` — API declarations

**F. Runtime behavior:**
Functions like `print_symbol()`, `sprint_symbol()`, `__print_symbol()` are called by `show_stack()`, `dump_stack()`, `BUG()` etc. to resolve addresses.

**G. Debugging view:**
```bash
cat /proc/kallsyms            # All kernel symbols with addresses (requires root for addresses)
grep -w "schedule" /proc/kallsyms  # Find address of a specific symbol
```

**H. Interview lens:**
- "What is the difference between kallsyms and ksymoops?"
- "What is the memory cost of CONFIG_KALLSYMS and is it worth it?"

**I. Memory hook:**
"kallsyms = phone book baked into the kernel. No external lookup needed."

---

### 6.4 Atomicity Violation Detection

**A. What it is:**
A set of kernel debugging features that detect when a task performs a potentially sleeping operation while in an atomic context (holding a spinlock, in interrupt context, or with preemption disabled).

**B. Why it exists:**
Sleeping while holding a spinlock is a deadlock waiting to happen. These bugs are often invisible under light load and only manifest under specific scheduling conditions — they are extremely hard to debug without the checker.

**C. Core mechanism:**
The kernel maintains `preempt_count` per task. This counter is:
- Incremented by `spin_lock()`, `preempt_disable()`, `local_bh_disable()`, etc.
- Decremented by their counterparts
- Checked before any potentially blocking operation

When `might_sleep()` is called (which many blocking operations call), if `preempt_count > 0`, the kernel prints a warning with back trace.

**D. Detection configuration:**
```
CONFIG_PREEMPT=y            -- enables preemption counter infrastructure
CONFIG_DEBUG_KERNEL=y       -- master debug switch
CONFIG_KALLSYMS=y           -- enables decoded back traces
CONFIG_DEBUG_SPINLOCK_SLEEP=y -- enables the sleep-in-atomic checker
```

**E. What it catches:**
- `schedule()` called while holding a spinlock
- `kmalloc(GFP_KERNEL)` (blocking allocation) while holding a spinlock
- `copy_from_user()` / `copy_to_user()` in interrupt context
- Sleeping while holding a reference to per-CPU data

**F. Source code orientation:**
- `include/linux/preempt.h` — preempt_count macros
- `kernel/sched/core.c` — might_sleep() implementation
- `include/linux/kernel.h` — might_sleep() macro

**G. Interview lens:**
- "Why can't you sleep while holding a spinlock?"
- "How does CONFIG_DEBUG_SPINLOCK_SLEEP work internally?"
- "What is might_sleep()?"

**H. Memory hook:**
"preempt_count > 0 means you're atomic. might_sleep() checks this and yells if violated."

---

### 6.5 BUG(), BUG_ON(), panic(), dump_stack()

**A. What each is:**

| Function | Effect | Use Case |
|----------|--------|---------|
| `BUG()` | Triggers oops immediately | Unconditional assertion failure |
| `BUG_ON(cond)` | Triggers oops if cond true | Conditional assertion, cleaner than BUG() |
| `BUILD_BUG_ON(cond)` | Compile error if cond true | Catch impossible sizes/values at build time |
| `panic(fmt, ...)` | Print + halt kernel | Unrecoverable situation |
| `dump_stack()` | Print back trace, continue | Diagnostic without crash |

**B. BUG() vs. BUG_ON():**
- `BUG_ON()` wraps condition in `unlikely()`, giving the branch predictor a hint
- `BUG_ON()` is more readable and self-documenting
- **Side effect warning:** since BUG_ON() may be compiled away in some embedded configs, the condition expression must not have side effects

**C. Source code orientation:**
- `include/linux/bug.h` — BUG(), BUG_ON(), BUILD_BUG_ON()
- `include/asm-generic/bug.h` — architecture-independent defaults
- `arch/*/include/asm/bug.h` — architecture-specific implementations
- `kernel/panic.c` — panic(), dump_stack()

**D. Interview lens:**
- "What is the difference between BUG() and panic()?"
- "When should you use BUILD_BUG_ON() vs. BUG_ON()?"
- "Why must BUG_ON() conditions have no side effects?"

**E. Memory hook:**
```
BUG()      = unconditional crash
BUG_ON(x)  = crash if x (preferred, uses unlikely())
panic()    = crash + halt
dump_stack() = diagnose, keep running
BUILD_BUG_ON(x) = catch at compile time
```

---

### 6.6 Magic SysRq

**A. What it is:**
A kernel facility allowing privileged keyboard commands to reach the kernel directly, bypassing userspace and most kernel locks, even on a semi-hung system.

**B. Why it exists:**
When the system is partially hung (X server frozen, shell unresponsive), normal user-space tools cannot communicate with the kernel. SysRq provides an "out-of-band" channel via keyboard interrupt handling.

**C. Core mechanism:**
The keyboard driver (or its equivalent) recognizes the SysRq key combination in its interrupt handler. This path is separate from the normal keyboard input path. The handler dispatches to sysrq.c which has a table of registered handlers for each key.

**D. Key command table:**

| Key | Action | Emergency Use |
|-----|--------|--------------|
| h | Help | - |
| b | Reboot | Hard reboot (no sync) |
| e | SIGTERM to all except init | Graceful shutdown attempt |
| i | SIGKILL to all except init | Force kill |
| l | SIGKILL to all including init | Nuclear option |
| k | SAK (Secure Access Key) | Kill all on console |
| m | Memory info | Debugging |
| o | Power off | - |
| p | Registers | Debugging |
| r | Keyboard raw mode off | Fix keyboard after crash |
| s | Sync filesystems | **CRITICAL: prevents data loss** |
| t | Task info | Debugging |
| u | Unmount filesystems | **CRITICAL: before reboot** |

**Safe reboot sequence: s → u → b**

**E. Source code orientation:**
- `drivers/char/sysrq.c` — implementation
- `Documentation/sysrq.txt` — documentation

**F. Runtime control:**
```bash
echo 1 > /proc/sys/kernel/sysrq    # Enable
echo 0 > /proc/sys/kernel/sysrq    # Disable
sysctl kernel.sysrq=1              # Equivalent
```

**G. Interview lens:**
- "How would you safely reboot a hung Linux system?"
- "What is the SysRq safe reboot sequence and why is the order important?"
- "Why do you sync before unmounting before rebooting?"

**H. Memory hook:**
"SysRq = emergency keyboard shortcut. s-u-b = sync-unmount-boot = safe shutdown sequence"

---

### 6.7 gdb and kgdb

**A. gdb on the kernel:**

Setup:
```bash
gdb vmlinux /proc/kcore     # vmlinux = uncompressed build artifact
```

Capabilities:
- Print variable values: `p global_variable`
- Disassemble: `disassemble function_name`
- With -g flag: dump structs, follow pointers

Limitations:
- **Cannot modify data** (critical limitation)
- **Cannot set breakpoints**
- **Cannot single-step**
- /proc/kcore is a live memory snapshot — data may change under you

**B. kgdb:**

Architecture:
```
[Target machine]  ←— null modem serial cable —→  [Host machine]
  kernel patched                                    gdb session
  with kgdb                                         on host
```

Full capabilities:
- Read AND write variables
- Set breakpoints
- Set watchpoints
- Single-step through code
- Execute functions (in special versions)

**C. Interview lens:**
- "What is /proc/kcore?"
- "What are the limitations of using gdb on a live kernel?"
- "How does kgdb differ from gdb + /proc/kcore?"

**D. Memory hook:**
"gdb on kernel = read-only flashlight. kgdb = full workshop with two machines."

---

### 6.8 git bisect

**A. What it is:**
A git subcommand that automates binary search through commit history to find the commit that introduced a regression.

**B. Core workflow:**
```bash
git bisect start
git bisect bad                  # current HEAD is broken
git bisect good v2.6.28         # this version was good
# git checks out the midpoint commit
# compile, boot, test the kernel
git bisect good    # OR: git bisect bad
# repeat ~log2(n) times
# git prints: "abc123 is the first bad commit"
git bisect reset               # return to original HEAD
```

**C. Directory-scoped bisect:**
```bash
git bisect start -- arch/x86   # only consider commits touching arch/x86
```

**D. Efficiency:**
100 commits → ~7 test iterations
1000 commits → ~10 test iterations

**E. Interview lens:**
- "Walk me through using git bisect to find a kernel regression."
- "What is the time complexity of git bisect?"
- "What do you do if a midpoint commit doesn't compile?"

**F. Memory hook:**
"git bisect = binary search through time. O(log n). Pinpoints the exact offending commit."

---

## 7. Interview Cheat Sheet

### Beginner Questions

**Q: What is printk() and how does it differ from printf()?**

30-second answer: `printk()` is the kernel's logging function. Unlike `printf()`, it accepts a loglevel prefix (like `KERN_ERR`), writes to a circular kernel log buffer, can be called from any context including interrupt handlers and with locks held, and doesn't require any file I/O or libc.

2-3 minute answer: `printk()` is designed for the kernel's constraints: no sleeping allowed (uses internal spinlock), must work from interrupt context, must be safe on SMP. It prepends a loglevel string (e.g., `"<3>"` for `KERN_ERR`) and writes into a circular buffer (`__log_buf`). The kernel compares the message's loglevel number to `console_loglevel` — if the message number is lower (higher priority), the message also appears on the console. Messages always go to the ring buffer regardless. The `klogd` daemon reads the ring buffer via `/proc/kmsg` and forwards to `syslogd` for persistent logging. The circular buffer means old messages are overwritten on overflow — a deliberate tradeoff of possible data loss for simplicity and bounded memory use.

**Follow-up trap:** "What happens if you forget to specify a loglevel?" — defaults to `DEFAULT_MESSAGE_LOGLEVEL` (currently `KERN_WARNING`), but this can change, so always specify explicitly.

---

**Q: What are the available printk loglevels in order?**

Expected answer (must know cold):
```
KERN_EMERG   <0>  System is dead
KERN_ALERT   <1>  Immediate attention
KERN_CRIT    <2>  Critical
KERN_ERR     <3>  Error
KERN_WARNING <4>  Warning
KERN_NOTICE  <5>  Noteworthy
KERN_INFO    <6>  Informational
KERN_DEBUG   <7>  Debug
```
Lower number = higher priority. console_loglevel determines what appears on screen.

---

### Intermediate Questions

**Q: What is a kernel oops? When does it become a panic?**

30-second answer: An oops is the kernel's error notification — it prints registers and a back trace. It becomes a panic when recovery is impossible: if the oops occurred in interrupt context, in the idle task (pid 0), or in the init task (pid 1). For any other process, the kernel kills just that process and continues.

2-3 minute answer: An oops occurs when the kernel encounters an unrecoverable error in the current context — typically a NULL pointer dereference, illegal instruction, or page fault in kernel mode. The exception handler calls `die()`, which dumps register state and calls `show_stack()` (using kallsyms if available) to print the call chain. The kernel then evaluates context: interrupt handlers are not schedulable entities so there's no process to kill — panic is the only option. The idle task (pid 0) and init (pid 1) are system-critical — their absence means the system cannot function, so panic again. For any other kernel thread or process context, the kernel sends `SIGSEGV` (or similar) to the offending task, which kills it, and resumes scheduling other processes. This allows the system to limp along and potentially reveal more information.

**Trap:** "Is a tainted kernel always a sign of trouble?" — taint flags (closed-source module loaded, etc.) are informational; an oops in a tainted kernel may be caused by the tainting module.

---

**Q: What is kallsyms and why was it introduced?**

Expected answer: `kallsyms` is a kernel feature (CONFIG_KALLSYMS) that embeds a compressed symbol table into the kernel image at compile time. It maps kernel addresses to their function names. This allows the kernel to print human-readable back traces in oopses without any external tool or file. It replaced `ksymoops`, which required users to supply the correct `System.map` file matching their exact kernel build — a process that frequently failed because of version mismatches or missing files. The cost is a small increase in kernel image size (permanently mapped kernel memory). `CONFIG_KALLSYMS_ALL` additionally stores non-function symbols.

---

**Q: What is an atomicity violation and how does CONFIG_DEBUG_SPINLOCK_SLEEP detect it?**

Expected answer: An atomicity violation is performing a potentially blocking operation while in atomic context (holding a spinlock, in interrupt context, preemption disabled). Sleeping while holding a spinlock causes deadlock because the lock holder is not running and the waiter cannot acquire the lock. CONFIG_DEBUG_SPINLOCK_SLEEP, combined with CONFIG_PREEMPT, enables the kernel's `might_sleep()` check: before any blocking operation, `might_sleep()` verifies that `preempt_count == 0`. If not, the kernel prints a warning and back trace. This catches `schedule()` with a lock held, `kmalloc(GFP_KERNEL)` with a lock held, etc.

---

### Advanced Questions

**Q: Walk me through the full lifecycle of a printk() message from call site to /var/log/messages.**

Expected answer:
1. `printk(KERN_ERR "message\n")` called in kernel
2. Loglevel prefix `<3>` prepended; string formatted into internal buffer
3. Internal buffer written to `__log_buf` (circular, size CONFIG_LOG_BUF_SHIFT) with spinlock held
4. If `3 < console_loglevel`: message also sent to registered console drivers (VT, serial, etc.)
5. `klogd` daemon (user-space) is sleeping on `/proc/kmsg` (or `syslog()` syscall)
6. Kernel wakes `klogd`; `klogd` reads the new messages
7. `klogd` forwards to `syslogd` (or systemd-journald in modern systems)
8. `syslogd` appends to `/var/log/messages` (or `/var/log/kern.log`, per `/etc/syslog.conf`)

**Q: How would you find the exact source line responsible for an oops given only the back trace?**

Expected answer: Using the offset in the back trace (e.g., `tulip_timer+0x128/0x1c4`):
1. `addr2line -e vmlinux <absolute_address>` — gives file:line directly if compiled with -g
2. `objdump -d vmlinux | awk '/tulip_timer>:/,/^$/'` — disassemble the function, count to offset 0x128
3. `gdb vmlinux`, then `list *(tulip_timer+0x128)` — with debug symbols
4. `scripts/decode_stacktrace.sh vmlinux < oops.txt` — automated decoder in modern kernels

**Q: A bug appears only on NUMA machines under heavy memory pressure. How do you approach debugging it?**

Expected answer: Start by enabling CONFIG_DEBUG_KERNEL, CONFIG_DEBUG_SPINLOCK_SLEEP, CONFIG_DEBUG_SLAB/CONFIG_DEBUG_KMEMLEAK, and CONFIG_LOCKDEP. Add strategic `printk()` statements at the suspected code path with KERN_DEBUG. Use rate limiting on high-frequency paths. If a race condition is suspected, add statistics counters to measure relative frequencies of events. Use git bisect if the bug appeared recently to narrow to the specific commit. Set up kgdb on a reproducible NUMA test machine for live inspection. Consider using UID-conditional switching to test alternative implementations.

---

### Scenario-Based Questions

**Scenario: "The kernel oopses during module load. You see 'Unable to handle kernel NULL pointer dereference at virtual address 00000001'. What do you do?"**

Expected approach:
1. Look at the call trace: identify the exact function and offset (e.g., `mymodule_init+0x2c/0x80`)
2. Use `objdump -d mymodule.ko` to find offset 0x2c — identify the instruction
3. The faulting address `0x00000001` is clearly not NULL — this is a 1-byte-offset dereference, suggesting a struct field access on a NULL base pointer (e.g., `ptr->field` where `ptr == NULL` and `field` is at offset 1)
4. Examine the code around that instruction for the pointer that could be NULL
5. Trace back through the call stack to find where the pointer should have been initialized
6. Add a `BUG_ON(ptr == NULL)` assertion before the dereference to confirm

**Scenario: "The kernel worked three weeks ago but is broken now. You have 200 commits in between. How do you find the offending commit?"**

Expected answer: Use git bisect:
```bash
git bisect start
git bisect bad HEAD
git bisect good <hash_from_3_weeks_ago>
# git checks out commit ~100
# Build and test; approximately 8 iterations needed for 200 commits
git bisect good/bad  # repeat
# git prints: "abc123def is the first bad commit"
git show abc123def   # review the commit
git bisect reset
```

---

## 8. Kernel Developer Notes

### A. Frequently Used APIs (with locking/sleepability context)

| Function | Callable From | Can Sleep? | Notes |
|----------|--------------|-----------|-------|
| `printk()` | Anywhere (irq, process, atomic) | No | Always safe; circular buffer |
| `early_printk()` | Very early boot | No | Arch-dependent; x86 supported |
| `printk_ratelimit()` | Anywhere | No | Returns 0 if rate-limited |
| `BUG()` | Anywhere | N/A (crashes) | Triggers oops |
| `BUG_ON(cond)` | Anywhere | N/A (may crash) | Preferred assertion |
| `BUILD_BUG_ON(cond)` | Compile time | N/A | Static assertion |
| `panic(fmt,...)` | Anywhere | N/A (halts) | Last resort |
| `dump_stack()` | Anywhere | No | Diagnostic back trace |

### B. Important Structs/Fields

| Struct/Variable | Location | Purpose |
|----------------|---------|---------|
| `__log_buf[]` | `kernel/printk.c` | Circular message buffer |
| `console_loglevel` | `kernel/printk.c` | Threshold for console output |
| `LOG_BUF_LEN` | `kernel/printk.c` | Size of log buffer (power of 2) |
| `printk_ratelimit_state` | `kernel/printk.c` | Rate limit state |
| `preempt_count` (per-task) | `include/linux/preempt.h` | Atomicity counter |

### C. Important Source Files

| File | Purpose |
|------|---------|
| `kernel/printk.c` (or `kernel/printk/printk.c`) | printk() implementation |
| `kernel/kallsyms.c` | Symbol lookup at runtime |
| `kernel/panic.c` | panic(), die(), dump_stack() |
| `drivers/char/sysrq.c` | Magic SysRq implementation |
| `scripts/kallsyms.c` | Build-time symbol table generator |
| `include/linux/kernel.h` | Loglevel macros, BUG(), BUG_ON() |
| `include/linux/printk.h` | printk() declarations |
| `include/linux/bug.h` | BUG family macros |
| `arch/x86/kernel/traps.c` | x86 exception/oops handling |

### D. Relevant Kernel Directories

```
kernel/            -- Core kernel: printk, panic, kallsyms
drivers/char/      -- Character devices including sysrq.c
include/linux/     -- Public kernel headers: kernel.h, printk.h, bug.h
include/asm-*/     -- Architecture-specific headers
arch/*/kernel/     -- Architecture-specific exception handling
scripts/           -- Build scripts including kallsyms generator
Documentation/     -- sysrq.txt and other debugging docs
```

### E. Debugging Commands and Tools

```bash
# Log viewing
dmesg                            # View kernel ring buffer
dmesg -l err,warn                # Filter by level
dmesg -T                         # Show human-readable timestamps
journalctl -k                    # Kernel messages via systemd
cat /proc/kmsg                   # Raw kernel message stream

# Symbol resolution
cat /proc/kallsyms               # All kernel symbols (addresses if root)
addr2line -e vmlinux 0xc013a7f0  # Address to source line
nm vmlinux | grep symbol_name    # Find symbol in kernel image
objdump -d vmlinux               # Disassemble entire kernel

# Oops analysis
scripts/decode_stacktrace.sh vmlinux < oops.log   # Automated decode
gdb vmlinux /proc/kcore          # Live kernel inspection (read-only)

# SysRq
echo 1 > /proc/sys/kernel/sysrq  # Enable SysRq
echo t > /proc/sysrq-trigger     # Dump task info (from userspace)
echo s > /proc/sysrq-trigger     # Sync filesystems

# git bisect
git bisect start
git bisect bad
git bisect good <tag>
git bisect reset

# Kernel config check
grep CONFIG_DEBUG_KERNEL /boot/config-$(uname -r)
grep CONFIG_KALLSYMS /boot/config-$(uname -r)
```

### F. Common Mistakes Engineers Make

1. **Omitting loglevel in printk()** — defaults to KERN_WARNING; debug messages appear as warnings, cluttering production logs.

2. **Using printk() before console init** — output silently dropped; use early_printk() (if arch supports it) or accept that very early debugging requires different techniques.

3. **printk() in hot paths without rate limiting** — floods the console, system becomes unusable; use printk_ratelimit() or manual rate/occurrence limiting.

4. **Using non-static variables for rate/occurrence limiting** — the counter resets on every function call, defeating the purpose.

5. **Side effects in BUG_ON() conditions** — `BUG_ON(ptr++ == NULL)` is dangerous if BUG_ON() is compiled away.

6. **Decoding oops with wrong System.map** — leads to garbage symbol names; use kallsyms or ensure System.map matches the running kernel exactly.

7. **Not enabling CONFIG_DEBUG_SPINLOCK_SLEEP** during development — sleep-while-atomic bugs hide until production.

8. **Using gdb on vmlinux alone** without /proc/kcore — this reads the on-disk ELF, not live kernel memory; values reflect compile-time initialized data, not runtime state.

9. **Binary searching at version granularity when git bisect is available** — git bisect finds the exact commit, not just the version window.

10. **Forgetting `git bisect reset`** — leaves your tree in detached HEAD state.

---

## 9. Revision Notes (One-Page Sheet)

### The 20% That Gives 80% Understanding

1. `printk()` works from ANY kernel context (interrupt, atomic, SMP). Loglevels 0-7 (lower = more critical). Circular buffer. console_loglevel filters what appears on screen.

2. **Oops**: error report with registers + back trace. Becomes **panic** if in interrupt context, pid 0, or pid 1. Otherwise kills only the offending process.

3. **kallsyms** (CONFIG_KALLSYMS): symbol table baked into kernel image. Replaced ksymoops fragility. Decodes oops back traces inline.

4. **Atomicity violation** = sleeping while holding spinlock. preempt_count tracks atomicity. CONFIG_DEBUG_SPINLOCK_SLEEP detects violations via might_sleep().

5. **BUG_ON(cond)** = preferred assertion (uses unlikely()), triggers oops. **panic()** = halt kernel. **dump_stack()** = diagnose without crash.

6. **Magic SysRq**: Alt+PrintScreen+key. Safe reboot = s→u→b. Enabled via CONFIG_MAGIC_SYSRQ + echo 1 > /proc/sys/kernel/sysrq.

7. **gdb on kernel**: read-only (vmlinux + /proc/kcore). No breakpoints. **kgdb**: full debug over serial, two machines.

8. **git bisect**: O(log n) search for bug-introducing commit. start → bad → good → iterate good/bad → reset.

---

### Must Memorize Exactly

- Loglevel order: EMERG(0) ALERT(1) CRIT(2) ERR(3) WARNING(4) NOTICE(5) INFO(6) DEBUG(7)
- Default loglevel when omitted: DEFAULT_MESSAGE_LOGLEVEL = KERN_WARNING
- Log buffer size: 16KB default, CONFIG_LOG_BUF_SHIFT configurable
- oops in interrupt context → panic; oops in pid 0/1 → panic; otherwise → kill process
- Safe reboot with SysRq: **s → u → b**
- printk_ratelimit(): 1 message/5 seconds, burst of 10 before cap
- BUG_ON() uses unlikely() internally; conditions must have no side effects
- CONFIG_DEBUG_SPINLOCK_SLEEP requires CONFIG_PREEMPT=y to work fully

---

### Conceptual Understanding Only (Not Verbatim)

- Why circular buffer is better than linear for kernel logging
- Why kallsyms costs memory but is worth it
- Why kgdb needs two machines
- Why rate limiting variables must be static
- Why git bisect is O(log n)
- The full causal chain: race condition → missing ref count → use-after-free → NULL deref → oops

---

### Easy-to-Confuse Items

| Confusion | Clarification |
|-----------|--------------|
| `printk()` vs `early_printk()` | early_printk() works before console init; not portable |
| `oops` vs `panic` | oops = attempt recovery; panic = halt. Context determines which |
| `ksymoops` vs `kallsyms` | ksymoops = external tool (legacy); kallsyms = in-kernel (modern) |
| `BUG()` vs `BUG_ON()` | BUG() unconditional; BUG_ON(cond) conditional and uses unlikely() |
| `BUG_ON()` vs `BUILD_BUG_ON()` | BUG_ON = runtime; BUILD_BUG_ON = compile time |
| `vmlinux` vs `bzImage` | vmlinux = uncompressed ELF (for gdb); bzImage = boot image |
| console_loglevel vs message loglevel | message printed if message_level < console_loglevel (lower number = higher priority) |
| `git bisect bad` = this commit has the bug | `git bisect good` = this commit does NOT have the bug |

---

### 10-Minute Pre-Interview Revision

1. Say the 8 loglevels with numbers out loud.
2. Trace: printk() → log buffer → klogd → syslogd → /var/log/messages.
3. Recite: oops panic conditions (interrupt ctx, pid 0, pid 1 → panic; else kill process).
4. Say: kallsyms replaced ksymoops because System.map version mismatch was a constant problem.
5. Say: atomicity = preempt_count > 0; sleeping while atomic = deadlock.
6. Say: SysRq safe reboot = sync, unmount, reboot.
7. Say: gdb = read-only; kgdb = full debugger over serial.
8. Say: git bisect = binary search; O(log n); start → bad → good → iterate.

---

## 10. Spaced-Repetition Flashcards

### Beginner Group

**Q: What is printk() and what makes it different from printf()?**
A: printk() is the kernel's formatted logging function. It differs from printf() by: accepting a loglevel prefix (KERN_ERR etc.), writing to an in-kernel circular buffer, being callable from any context (interrupt, atomic, SMP simultaneous) without holding a lock, and not requiring libc or file I/O.

**Q: What are the 8 printk loglevels in priority order (highest to lowest)?**
A: KERN_EMERG(0), KERN_ALERT(1), KERN_CRIT(2), KERN_ERR(3), KERN_WARNING(4), KERN_NOTICE(5), KERN_INFO(6), KERN_DEBUG(7). Lower number = higher priority.

**Q: What is a kernel oops?**
A: A kernel oops is the kernel's error notification mechanism. When a fault occurs, the kernel prints the register state and call back trace to the console. The kernel then attempts recovery based on context: panics if in interrupt context or pid 0/1; kills the offending process otherwise.

**Q: What is the difference between a kernel oops and a kernel panic?**
A: An oops attempts recovery (may kill one process and continue). A panic halts the entire system immediately. An oops becomes a panic when recovery is impossible: interrupt context, pid 0 (idle), or pid 1 (init).

**Q: How do you safely reboot a hung Linux system using SysRq?**
A: Press Alt+PrintScreen+s (sync), then Alt+PrintScreen+u (unmount), then Alt+PrintScreen+b (reboot). This sequence ensures data is written to disk before unmounting and rebooting.

**Q: What is the Magic SysRq key and what enables it?**
A: SysRq is a kernel mechanism allowing direct communication with the kernel via keyboard shortcuts regardless of system state. Enabled by CONFIG_MAGIC_SYSRQ at compile time and `echo 1 > /proc/sys/kernel/sysrq` at runtime.

**Q: What is the default loglevel if printk() is called without specifying one?**
A: DEFAULT_MESSAGE_LOGLEVEL, which is currently KERN_WARNING (<4>). Since this can change, always specify a loglevel explicitly.

---

### Intermediate Group

**Q: What is kallsyms and what problem did it replace?**
A: kallsyms (CONFIG_KALLSYMS) stores a compressed address-to-function-name mapping table in the kernel image at compile time, enabling decoded back traces without external tools. It replaced ksymoops, which required users to supply a matching System.map file — a process prone to version mismatch failures.

**Q: What is an atomicity violation and how can the kernel detect it?**
A: An atomicity violation is performing a potentially blocking operation while in atomic context (spinlock held, preemption disabled, interrupt context). It causes deadlock. Detection: CONFIG_DEBUG_SPINLOCK_SLEEP + CONFIG_PREEMPT enables might_sleep() checks. Before any blocking op, if preempt_count > 0, the kernel prints a warning with back trace.

**Q: What is the difference between BUG(), BUG_ON(), and BUILD_BUG_ON()?**
A: BUG() triggers an oops unconditionally. BUG_ON(cond) triggers an oops if cond is true (uses unlikely() internally, preferred form). BUILD_BUG_ON(cond) causes a compile-time error if cond evaluates to true at compile time. BUG_ON() conditions must have no side effects as they may be compiled away.

**Q: What are the limitations of using gdb on a live kernel?**
A: With `gdb vmlinux /proc/kcore`, you can read variables and disassemble functions. You CANNOT: modify kernel data, set breakpoints, or single-step through code. /proc/kcore requires root.

**Q: What is kgdb and how does it differ from using gdb directly?**
A: kgdb is a kernel patch enabling full gdb debugging over a serial connection to a second machine. Unlike gdb + /proc/kcore, kgdb supports: reading and writing variables, breakpoints, watchpoints, single-stepping, and function execution. Requires two machines connected via null-modem cable.

**Q: What is printk_ratelimit() and when would you use it?**
A: printk_ratelimit() returns nonzero if the message rate is under the limit, zero if rate-limiting is in effect. Default: 1 message/5 seconds, burst of 10. Use it to prevent flooding the console from high-frequency code paths: `if (error && printk_ratelimit()) printk(...)`. Tunable via sysctl `printk_ratelimit` and `printk_ratelimit_burst`.

**Q: What configuration options enable the best debugging environment?**
A: CONFIG_PREEMPT=y, CONFIG_DEBUG_KERNEL=y, CONFIG_KALLSYMS=y, CONFIG_DEBUG_SPINLOCK_SLEEP=y. Together these enable preemption (exposing races), the debug infrastructure master switch, decoded back traces, and sleep-in-atomic detection.

**Q: Why must rate/occurrence limiting variables in debug code be declared static?**
A: Static local variables retain their values across function calls. Without static, the variable is re-initialized on each invocation of the function — a non-static `prev_jiffy` would always equal the current jiffies on entry, making the rate limit check always true and defeating the purpose.

---

### Advanced Group

**Q: Why can printk() be called from interrupt context without holding any lock?**
A: printk() uses an internal spinlock (not a sleeping lock) to protect the circular buffer. Spinlocks are safe in interrupt context. The caller does not need to acquire this spinlock explicitly — printk() handles it internally. The circular buffer design means writing is always fast (bounded time), making spinlock-protected access practical from interrupt context.

**Q: Explain the full causal chain from a missing reference count to a kernel oops.**
A: 1) Structure A is shared between two processes. 2) No reference count — process P1 frees the structure when it believes it's done. 3) Process P2 still holds a pointer to the now-freed structure. 4) P2 later accesses the structure via its pointer: the memory may be reused, containing garbage data, or may contain zeros (NULL). 5) If dereferencing the garbage pointer hits an unmapped address → page fault in kernel mode → oops. 6) The oops shows a NULL/garbage pointer dereference. 7) Developer must trace back through the call stack and memory allocator history to find the use-after-free root cause.

**Q: How does the kernel's preempt_count prevent sleeping while atomic?**
A: preempt_count is an integer in the task_struct. spin_lock() increments it; spin_unlock() decrements it. preempt_disable() increments it directly. When preempt_count > 0, the task is "atomic." might_sleep() is called by schedule(), kmalloc(GFP_KERNEL), copy_to/from_user(), etc. might_sleep() checks if preempt_count > 0; if so (with CONFIG_DEBUG_SPINLOCK_SLEEP), it calls WARN_ON() or similar to emit a warning with back trace. This catches the violation without necessarily crashing the kernel.

**Q: Why does CONFIG_KALLSYMS increase kernel size but remain worthwhile in production?**
A: The symbol table (function names + addresses) requires several KB to ~200KB of permanently mapped kernel memory (vmalloc or similar). The benefit: production kernels that oops can produce immediately decoded, human-readable crash reports without needing a matching System.map or developer tools on the deployed machine. For embedded systems where every byte counts, this may be disabled; for general-purpose kernels, the debugging value far exceeds the memory cost.

**Q: What is the memory layout implication of the printk circular buffer?**
A: __log_buf is a statically allocated array in the kernel's BSS segment. Size is 2^CONFIG_LOG_BUF_SHIFT bytes (default: 2^14 = 16KB for uniprocessor). BSS allocation means: no dynamic allocation needed, always available from the moment the kernel is loaded (even before the allocator is initialized), and the size is fixed at compile time. The circular nature means: log_start (read pointer) and log_end (write pointer) advance modulo the buffer size, with new data overwriting the oldest when full.

---

### Scenario-Based Group

**Q: You see "BUG: sleeping function called from invalid context" in your kernel log. What does this mean and how do you fix it?**
A: This is CONFIG_DEBUG_SPINLOCK_SLEEP detecting an atomicity violation — a function that may sleep (e.g., kmalloc(GFP_KERNEL), mutex_lock(), copy_from_user()) was called while in atomic context (spinlock held, IRQs disabled, or in interrupt handler). Fix: 1) Look at the back trace to identify the calling function and the sleeping function. 2) If the sleeping function is in a critical section, either use GFP_ATOMIC for allocations, use spin_lock_irqsave() appropriately, or restructure to move the sleeping operation outside the lock.

**Q: A network driver oopses intermittently only under heavy load. The back trace shows a NULL dereference in the transmit path. Walk through your debug approach.**
A: 1) Enable CONFIG_DEBUG_KERNEL, CONFIG_DEBUG_SPINLOCK_SLEEP — check for atomicity violations. 2) Add BUG_ON() assertions before the NULL dereference to confirm which pointer is NULL. 3) Add printk() with rate limiting to log the state of relevant pointers on each call. 4) Add statistics counters to measure race conditions (e.g., how often the same structure is accessed concurrently). 5) Check locking: does the NULL dereference happen because another CPU freed the structure? Add a reference count. 6) If reproducible, set up kgdb to inspect live state under load.

**Q: You need to test a new scheduler algorithm without breaking the existing system. How do you structure this using techniques from chapter 18?**
A: Use UID-conditional dispatch: `if (current->uid != 7777)` use old algorithm, else use new algorithm. Create a test user with UID 7777. This allows the existing system to continue using the proven algorithm while the new algorithm is exercised only by the test user. Add statistics counters to measure performance metrics for both paths. Export via /proc. Use condition variables as a global toggle if non-process code also needs to switch.

**Q: You are asked to find which kernel commit introduced a memory leak that appeared sometime in the last 6 months (approximately 500 commits). What is your approach?**
A: 1) Find the earliest known-bad commit (or use HEAD) and a known-good commit (6 months ago). 2) Run `git bisect start`, `git bisect bad HEAD`, `git bisect good <6-month-old-hash>`. 3) Git checks out ~commit 250. 4) Build kernel, boot it, reproduce and check for the leak (using /proc/meminfo trend, kmemleak, or direct measurement). 5) Run `git bisect good` or `git bisect bad` based on result. 6) Repeat approximately log2(500) ≈ 9 more times. 7) Git reports the exact offending commit. 8) `git show <commit>` to review the change. 9) `git bisect reset`. Total: ~9-10 build/test cycles instead of ~250.

---

## 11. Knowledge Graph

### Backward Dependencies (What This Chapter Assumes)

```
Chapter 18: Debugging
        |
        | REQUIRES UNDERSTANDING OF:
        v
+------------------------------------------+
| Chapter 9: Kernel Synchronization        |
|   - spinlocks, mutexes, atomics          |
|   - atomic context, preempt_count        |
|   - why sleeping while locked = deadlock |
+------------------------------------------+
        |
+------------------------------------------+
| Chapter 7: Interrupts and Bottom Halves  |
|   - interrupt context vs process context |
|   - softirqs, tasklets                   |
|   - IRQ handler constraints              |
+------------------------------------------+
        |
+------------------------------------------+
| Chapter 12: Memory Management            |
|   - GFP_KERNEL vs GFP_ATOMIC            |
|   - kmalloc context requirements        |
|   - virtual memory layout               |
+------------------------------------------+
        |
+------------------------------------------+
| Chapter 3/4: Processes and Scheduling    |
|   - pid 0 (idle), pid 1 (init)          |
|   - task_struct, current pointer        |
|   - process context                     |
+------------------------------------------+
```

### Forward Dependencies (What This Chapter Enables)

```
Chapter 18: Debugging
        |
        | ENABLES:
        v
+------------------------------------------+
| Chapter 19: Portability                  |
|   - debugging tools used to verify       |
|   portability fixes work correctly       |
+------------------------------------------+
        |
+------------------------------------------+
| Chapter 20: Patches and Community        |
|   - bug reports to LKML require          |
|   decoded oops, git bisect results       |
+------------------------------------------+
        |
+------------------------------------------+
| All Driver Development                   |
|   - printk for driver diagnostics        |
|   - oops interpretation for driver bugs  |
|   - BUG_ON assertions in drivers         |
+------------------------------------------+
```

### Cross-Subsystem Interactions

```
printk()
  └─→ Console subsystem (VT, serial)
  └─→ klogd/syslogd (user-space)
  └─→ /proc/kmsg (virtual filesystem)
  └─→ Circular buffer in BSS (memory mgmt)

Oops/panic()
  └─→ Architecture trap handling (arch/)
  └─→ kallsyms (symbol resolution)
  └─→ Stack unwinder (architecture-specific)
  └─→ Scheduler (kill process or halt)
  └─→ printk (for output)

CONFIG_DEBUG_SPINLOCK_SLEEP
  └─→ Preemption subsystem (preempt_count)
  └─→ Scheduler (might_sleep())
  └─→ Memory allocator (GFP flags)
  └─→ Locking primitives (spin_lock())

SysRq
  └─→ Keyboard driver interrupt handler
  └─→ VFS (sync, unmount)
  └─→ Scheduler (task dump)
  └─→ Memory subsystem (memory dump)
  └─→ Process management (kill signals)

git bisect
  └─→ Build system (compile kernel)
  └─→ Boot infrastructure (test kernel)
  └─→ Version control (git)
```

### Important Chains

```
Race Condition → Missing Reference Count → Use-After-Free
  → NULL Pointer Dereference → Page Fault (kernel mode)
  → Oops (die()) → show_registers() → show_stack()
  → kallsyms lookup → Decoded back trace
  → Context check → kill process or panic()
  → Developer reads back trace → identifies tulip_timer+0x128
  → addr2line or objdump → finds exact source line
  → Traces back → adds reference counting → bug fixed

High-Frequency Bug → printk() flood → System unusable
  → Add printk_ratelimit() or occurrence limit
  → With static counter variable
  → Controlled diagnostic output

Unknown Regression → git bisect start → good/bad marking
  → O(log n) iterations → Exact offending commit
  → git show → Code review → Bug fix
```

### Where This Chapter Sits in the Kernel Big Picture

```
                    KERNEL BIG PICTURE
+------------------------------------------------------+
|                                                      |
|  Process Mgmt → Scheduling → Memory Mgmt            |
|       |               |           |                 |
|  Synchronization ←────┼───────────┘                 |
|       |               |                             |
|  Interrupt Handling   |                             |
|       |               |                             |
|  Device Drivers ──────┤                             |
|       |               |                             |
|  Filesystems ─────────┤                             |
|       |               |                             |
|  Networking ──────────┘                             |
|                                                     |
|  ===================================================|
|  CROSS-CUTTING INFRASTRUCTURE:                      |
|  ┌──────────────────────────────────────────────┐  |
|  │  Chapter 18: DEBUGGING                       │  |
|  │  printk / oops / kallsyms / SysRq / gdb      │  |
|  │  Touches ALL subsystems above                │  |
|  └──────────────────────────────────────────────┘  |
+------------------------------------------------------+
```

Debugging infrastructure is horizontal — it is used by every other subsystem. Unlike chapters on memory management or scheduling that define a specific subsystem, debugging tools are the meta-layer that helps developers understand and fix all other layers.

---

## 12. Final Retention Framework

### 5-Minute Review

Read only the bolded/highlighted items in each section:
1. **Loglevels 0-7** (EMERG to DEBUG) — know them cold
2. **Oops vs panic** — context determines which
3. **kallsyms** = in-kernel symbol table, replaced ksymoops
4. **BUG_ON(cond)** = preferred assertion, uses unlikely()
5. **SysRq safe reboot** = s → u → b
6. **git bisect** = binary search, O(log n)
7. **Atomicity** = preempt_count > 0, no sleeping allowed

---

### 30-Minute Review

Work through:
1. Section 9 (Revision Notes) completely
2. All Beginner and Intermediate flashcards
3. The Deep Dive section headers (A through I) for each concept — skip body text, just verify you could fill in each slot

---

### 2-Hour Deep Review

1. Read Section 6 (Deep Dive) completely for all 8 concepts
2. Read Section 7 (Interview Cheat Sheet) including scenario questions
3. Attempt to draw Section 3 (Memory Map) from memory, then check
4. Work through all Advanced and Scenario-Based flashcards
5. Re-read Section 5 (First Principles) for the 2-3 concepts you feel least confident about

---

### Source Code Exploration Tasks

These are specific, practical tasks to anchor conceptual knowledge in real code:

**Task 1: Trace printk() in the source**
```bash
# In a kernel source tree:
find . -name "printk.c" -path "*/kernel/*"
# Read the vprintk_emit() function — trace how the message is formatted
# and written to __log_buf
# Find LOG_BUF_LEN and CONFIG_LOG_BUF_SHIFT
grep -n "LOG_BUF_LEN\|log_buf" kernel/printk/printk.c | head -20
```

**Task 2: Examine loglevel macro definitions**
```bash
grep -n "KERN_EMERG\|KERN_DEBUG\|console_loglevel" include/linux/kern_levels.h
grep -n "DEFAULT_MESSAGE_LOGLEVEL" include/linux/printk.h
```

**Task 3: Examine BUG() and BUG_ON() implementations**
```bash
cat include/linux/bug.h
cat include/asm-generic/bug.h
# Note how BUG() is implemented as an illegal instruction on x86
cat arch/x86/include/asm/bug.h
```

**Task 4: Examine Magic SysRq implementation**
```bash
cat drivers/char/sysrq.c | head -100
# Find sysrq_key_table[] - the dispatch table for each key
grep -n "sysrq_key_table\|sysrq_handle" drivers/char/sysrq.c | head -20
```

**Task 5: Examine kallsyms**
```bash
cat kernel/kallsyms.c | head -80
# Find kallsyms_lookup() - the address-to-name lookup function
grep -n "kallsyms_lookup\|sprint_symbol" kernel/kallsyms.c | head -20
# See how it's called from back trace printing:
grep -rn "sprint_symbol\|kallsyms_lookup" kernel/sched/ --include="*.c" | head -5
```

**Task 6: Find the might_sleep() chain**
```bash
grep -n "might_sleep\|might_resched" include/linux/kernel.h
grep -n "might_sleep" include/linux/sched.h
# Find where might_sleep() checks preempt_count
grep -n "preempt_count" include/linux/preempt.h | head -20
```

**Task 7: Try git bisect on a known regression (practical)**
```bash
# In the Linux kernel repo:
git log --oneline v5.15..v5.16 | wc -l  # count commits in range
git bisect start
git bisect bad v5.16
git bisect good v5.15
# How many iterations does git predict?
# git reports: "Bisecting: N revisions left to test after this (roughly M steps)"
git bisect reset  # clean up
```

**Task 8: Examine /proc interfaces**
```bash
# On a running Linux system:
ls -la /proc/kmsg /proc/kcore /proc/sys/kernel/sysrq
cat /proc/sys/kernel/printk      # shows: console_loglevel default_loglevel ...
cat /proc/sys/kernel/sysrq       # shows current sysrq enable state
# Check your kernel's kallsyms:
wc -l /proc/kallsyms             # how many symbols?
grep -c " T " /proc/kallsyms     # count text (function) symbols
```

---

## 13. What I Must Remember Forever

### Most Important Concepts

1. **printk() is the universal kernel logging tool.** It works from ANY context — interrupt, atomic, SMP. This is by design: usefulness depends on always working. It writes to a circular buffer, uses loglevels to filter console output.

2. **An oops is not always fatal.** It becomes a panic only in three cases: interrupt context, pid 0, pid 1. In any other process context, only the offending process dies.

3. **kallsyms solved oops readability for everyone.** No more System.map fragility. Baked into the kernel image at compile time.

4. **Sleeping while atomic = deadlock.** preempt_count tracks atomicity. might_sleep() enforces it. CONFIG_DEBUG_SPINLOCK_SLEEP makes violations visible.

5. **git bisect = O(log n) regression hunting.** Ten iterations through a thousand commits. The most powerful regression-finding tool in a kernel developer's arsenal.

---

### Most Interview-Relevant Facts

- 8 loglevels, 0 (EMERG) through 7 (DEBUG). Lower = higher priority.
- console_loglevel: messages with level number LESS THAN this threshold appear on console.
- Default loglevel if omitted: KERN_WARNING. Always specify explicitly.
- Oops in interrupt context → panic. Oops in pid 0/1 → panic. Oops in other process → kill process.
- kallsyms vs ksymoops: kallsyms is in-kernel and always correct; ksymoops needed correct System.map.
- SysRq safe reboot: s (sync) → u (unmount) → b (reboot). Order matters.
- gdb limitations: read-only, no breakpoints. kgdb: full debugger, two machines, serial.
- BUG_ON uses unlikely(); conditions must have no side effects.
- printk_ratelimit(): 1/5s default, burst of 10. Rate and occurrence limiting variables must be static.

---

### Common Conceptual Traps

**Trap 1:** "Lower loglevel number = less important message"
WRONG. Lower number = HIGHER priority. KERN_EMERG=0 is most critical. KERN_DEBUG=7 is least critical.

**Trap 2:** "Every kernel oops crashes the system"
WRONG. Only oops in interrupt context, pid 0, or pid 1 cause panics. Other oops events kill only the offending process.

**Trap 3:** "BUG_ON() is always compiled in"
WRONG. On some embedded configurations, BUG_ON() may be compiled away. Never put side effects in BUG_ON() conditions.

**Trap 4:** "gdb can be used to fix kernel bugs in a live kernel"
WRONG. gdb + /proc/kcore is read-only. Cannot write data, cannot set breakpoints. Need kgdb for that.

**Trap 5:** "ksymoops is what you need to decode oops messages today"
WRONG. Modern kernels use kallsyms for inline decoding. ksymoops is legacy.

**Trap 6:** "Rate-limiting variables don't need to be static"
WRONG. Without static, the variable reinitializes every function call, defeating the rate limit.

**Trap 7:** "You can find the bug-introducing commit by bisecting kernel VERSION releases"
INCOMPLETE. You can narrow to a version range, but git bisect finds the EXACT COMMIT. Use git bisect for precision.

---

### One-Liner Mental Hooks

- `printk` = printf + loglevel + any-context safety + circular buffer
- `oops` = kernel's crash report; panic if no process to kill
- `kallsyms` = phone book baked into kernel; no System.map needed
- `BUG_ON(x)` = crash if x; BUILD_BUG_ON(x) = fail build if x at compile time
- `panic()` = red button; halts everything
- `dump_stack()` = look at call stack without crashing
- `SysRq` = keyboard emergency bypass; s→u→b = safe shutdown
- `kgdb` = gdb but with a wire to another machine; full power
- `git bisect` = binary search through history; O(log n) to find the offender
- `might_sleep()` = atomicity cop; yells if you try to sleep while holding a lock
- `preempt_count` = your "am I atomic?" counter; zero = safe to sleep

---

*End of Chapter 18 Study Notes*
*Generated for Linux Kernel Development (Robert Love) — Chapter 18: Debugging*
*Study artifact covers: printk/loglevels, oops/panic, kallsyms/ksymoops, debug config options,*
*BUG macros, Magic SysRq, gdb/kgdb, probing techniques, rate limiting, binary search/git bisect*
