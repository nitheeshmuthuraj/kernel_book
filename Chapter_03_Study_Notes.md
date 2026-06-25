# Chapter 3 — Process Management
## Complete High-Retention Study Artifact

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
9. [Revision Notes — One-Page Sheet](#9-revision-notes--one-page-sheet)
10. [Spaced-Repetition Flashcards](#10-spaced-repetition-flashcards)
11. [Knowledge Graph](#11-knowledge-graph)
12. [Final Retention Framework](#12-final-retention-framework)
13. [What I Must Remember Forever](#13-what-i-must-remember-forever)

---

## 1. Chapter Snapshot

### Overview Table

| Attribute                        | Detail                                                                                                        |
|----------------------------------|---------------------------------------------------------------------------------------------------------------|
| **Chapter Name**                 | Process Management                                                                                            |
| **Primary Subsystem / Theme**    | Process lifecycle: representation, creation, threading, termination                                           |
| **Why This Chapter Matters**     | Processes are the core OS abstraction. Every subsystem (scheduler, MM, signals, IPC) builds on top of this.   |
| **Prerequisites**                | Basic C, virtual memory concept, system call concept, linked-list data structures                              |
| **Most Interview-Relevant Topics** | task_struct layout, fork/exec/COW, Linux thread model, process states, zombie/orphan handling, clone() flags |

### Top 10 Kernel Terms

| # | Term                  | One-line Definition                                                         |
|---|-----------------------|-----------------------------------------------------------------------------|
| 1 | `task_struct`         | The process descriptor: kernel's complete representation of one process      |
| 2 | `thread_info`         | Arch-specific low-level per-task data stored at the base of the kernel stack |
| 3 | PID / `pid_t`         | Opaque numeric process identifier, max 32,768 by default                    |
| 4 | `task list`           | Circular doubly linked list of all `task_struct`s in the system             |
| 5 | `TASK_RUNNING`        | Process is runnable (on runqueue) or currently executing on a CPU           |
| 6 | Copy-on-Write (COW)   | Deferred duplication: pages shared read-only until a write triggers a copy  |
| 7 | `clone()`             | The single kernel primitive underlying fork(), vfork(), and thread creation |
| 8 | `do_fork()`           | Core kernel function implementing the fork path; calls `copy_process()`     |
| 9 | `do_exit()`           | Core kernel function implementing process teardown                          |
| 10 | Zombie / EXIT_ZOMBIE  | A terminated process whose descriptor persists until parent calls wait()    |

### Top APIs / Structs / Files

| Category        | Items                                                                                      |
|-----------------|-------------------------------------------------------------------------------------------|
| **Key structs** | `struct task_struct`, `struct thread_info`                                                |
| **Key syscalls** | `fork()`, `vfork()`, `clone()`, `exec()` family, `exit()`, `wait4()`                    |
| **Key functions** | `do_fork()`, `copy_process()`, `dup_task_struct()`, `do_exit()`, `release_task()`, `exit_notify()`, `find_new_reaper()` |
| **Key macros**  | `current`, `for_each_process()`, `next_task()`, `prev_task()`, `list_for_each()`         |
| **Key headers** | `<linux/sched.h>`, `<asm/thread_info.h>`, `<linux/kthread.h>`                            |
| **Key source files** | `kernel/fork.c`, `kernel/exit.c`                                                    |
| **Tunable**     | `/proc/sys/kernel/pid_max`                                                                |

---

## 2. Chapter Summary

### 2.1 What Is a Process?

**What it is:** A process is a running instance of a program. It is more than just executing code; it encompasses open files, pending signals, address space, CPU register state, one or more threads, and global data. The kernel calls processes "tasks" internally — these terms are interchangeable.

**Why it exists:** The process is the fundamental OS abstraction that provides two virtualizations: a virtualized CPU (the illusion of exclusive CPU ownership) and virtual memory (the illusion of owning all RAM).

**Where it is used:** Every user-space application runs as one or more processes. All kernel activity on behalf of user space happens in process context.

**What breaks if misunderstood:** Confusing process state transitions leads to bugs in wait() usage, signal handling, and driver sleepability decisions. Confusing threads with processes in Linux leads to wrong assumptions about scheduling and resource sharing.

**Interview angle:** "What is the difference between a process and a thread in Linux?" — the answer is central to this chapter.

---

### 2.2 Process Descriptor (`task_struct`)

**What it is:** A `struct task_struct` (~1.7 KB on 32-bit) holds everything the kernel knows about a process: state, priority, scheduling policy, parent pointer, open files, address space pointer, signal handlers, and much more.

**Why it exists:** The kernel must track every live process. Rather than scattering per-process data across subsystems, Linux centralizes it in one structure.

**Where it is used:** Every kernel subsystem touches `task_struct`. The scheduler reads `prio`; the MM code reads `mm`; signal code reads `sighand`.

**What breaks if misunderstood:** Direct `task->state = X` without `set_task_state()` can cause missing memory barriers on SMP, leading to ordering bugs.

**Interview angle:** "Where is task_struct allocated?" "How does x86 locate the current task_struct?"

---

### 2.3 `thread_info` and the `current` Macro

**What it is:** `struct thread_info` is a small arch-specific structure stored at the bottom of the kernel stack. It contains a pointer to `task_struct`, plus flags, CPU number, preemption count, and address limit.

**Why it exists:** Before 2.6, `task_struct` itself lived at the stack bottom. The slab-allocated `task_struct` needed a cheaper stack-based anchor — `thread_info` fills that role.

**Where it is used:** The `current` macro uses it on x86 to locate `task_struct` without a dedicated register. On PPC, `current` reads register r2 directly.

**What breaks if misunderstood:** On x86 with 8 KB stacks, `current_thread_info()` masks the stack pointer with `-8192`. If stack size changes to 4 KB, the mask is `-4096`. Wrong assumption = wrong pointer.

**Interview angle:** "How does Linux find the currently running process on x86?"

---

### 2.4 Process State Machine

**What it is:** Each process is in exactly one of five states, stored in `task_struct.state`:

```
TASK_RUNNING          — on runqueue or actually running
TASK_INTERRUPTIBLE    — sleeping, wakes on condition or signal
TASK_UNINTERRUPTIBLE  — sleeping, wakes on condition only (no signal)
__TASK_TRACED         — being ptraced
__TASK_STOPPED        — stopped by SIGSTOP/SIGTSTP or debugger
```

**Why it exists:** The scheduler needs to know which tasks are eligible to run. Sleeping tasks must not be given CPU time.

**What breaks if misunderstood:** TASK_UNINTERRUPTIBLE is the cause of unkillable "D state" processes in `ps`. Cannot be killed because it does not respond to SIGKILL. Understanding when to use INTERRUPTIBLE vs. UNINTERRUPTIBLE is critical for driver writers.

**Interview angle:** "What is a D-state process? Why can't you kill it?"

---

### 2.5 Process Family Tree

**What it is:** All processes descend from PID 1 (`init`). Each `task_struct` has a `parent` pointer and a `children` list. Siblings are direct children of the same parent.

**Why it exists:** Unix process semantics require parent-child relationships for `wait()`, signal delivery, and orphan handling.

**Where it is used:** `exit_notify()` walks the tree to reparent children. `init_task` is the statically allocated root.

**Interview angle:** "What happens when a parent exits before its children?"

---

### 2.6 Process Creation: `fork()`, `copy_process()`, COW

**What it is:** `fork()` → `clone()` → `do_fork()` → `copy_process()`. `copy_process()` does the real work: `dup_task_struct()`, resource limit checks, descriptor differentiation, state set to TASK_UNINTERRUPTIBLE, PID allocation, selective resource sharing/copying.

**Why COW:** Naive fork duplicates all pages immediately — wasteful if exec() follows immediately. COW marks all pages read-only and shared; a write fault triggers actual copy. Only overhead at fork time: duplicating page tables and creating a new `task_struct`.

**Why child runs first:** After fork, the kernel deliberately schedules the child first. If child calls exec() immediately (the common case), no COW fault ever occurs — the parent's pages are never dirtied.

**What breaks if misunderstood:** Assuming fork() copies memory immediately leads to incorrect reasoning about overhead. The real cost is page table duplication.

**Interview angle:** "Explain COW in fork(). What is the only overhead of fork() when exec() follows immediately?"

---

### 2.7 `vfork()`

**What it is:** `vfork()` is `clone(CLONE_VFORK | CLONE_VM | SIGCHLD, 0)`. The child runs in the parent's address space (no page table copy). The parent blocks until the child calls exec() or exits, signaled via `vfork_done`.

**Why it exists:** Predates COW (3BSD origin). Today its only benefit is avoiding page table duplication. If the kernel gains COW page table entries, `vfork()` offers zero benefit.

**Danger:** If exec() fails inside vfork(), behavior is complex. Considered a wart on the API.

---

### 2.8 Linux Thread Model

**What it is:** Linux has NO kernel concept of a thread distinct from a process. A thread is just a process that shares resources (address space, files, signal handlers) with other processes via `clone()` flags.

**The key difference from Windows/Solaris:** Those OSes have explicit kernel thread support; Linux reuses the process abstraction. Each "thread" has its own `task_struct` and is scheduled independently.

**Creating a thread:**
```c
clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND, 0);
```

**What breaks if misunderstood:** Assuming Linux threads are "lighter" than processes is wrong — a Linux thread IS a process. The difference is only in what resources are shared, not in scheduling weight.

**Interview angle:** "How does Linux implement threads? How is this different from Windows?"

---

### 2.9 Kernel Threads

**What it is:** Processes that exist only in kernel space. `mm` pointer is NULL (no user address space). Created via `kthread_create()`, made runnable via `wake_up_process()`, or both at once via `kthread_run()`. Destroyed via `do_exit()` or `kthread_stop()`.

**Examples:** `kthreadd` (parent of all kernel threads), `ksoftirqd`, flush tasks.

**Why it exists:** The kernel needs background operations (flushing dirty pages, softirq processing) that don't need user context.

---

### 2.10 Process Termination: `do_exit()` and `release_task()`

**Two-phase termination:**

Phase 1 — `do_exit()`: Sets PF_EXITING, releases resources (mm, files, semaphores), sets EXIT_ZOMBIE, calls `schedule()` (never returns).

Phase 2 — `release_task()`: Called after parent's wait(). Removes from pidhash and task list, frees kernel stack and `task_struct` slab.

**Zombie:** A process that has called `do_exit()` but whose parent has not yet called `wait()`. Occupies kernel stack + thread_info + task_struct only.

**Orphan/reparenting:** If parent exits first, children are reparented by `find_new_reaper()` — first to another thread in the same thread group, else to `init`. init routinely calls wait() to reap zombies.

**Interview angle:** "What is a zombie process? What causes zombie accumulation? How does the kernel prevent orphaned zombies?"

---

## 3. Memory Map

```
CHAPTER 3: PROCESS MANAGEMENT
│
├── THE PROCESS (concept)
│   ├── Program + resources + state = Process
│   ├── Thread = unit of execution within process
│   │   └── Linux: thread == process (shares resources via clone flags)
│   └── Two virtualizations: vCPU + virtual memory
│
├── PROCESS DESCRIPTOR
│   ├── struct task_struct  (<linux/sched.h>)
│   │   ├── state (RUNNING/INTERRUPTIBLE/UNINTERRUPTIBLE/TRACED/STOPPED)
│   │   ├── pid, prio, policy
│   │   ├── parent, children (list_head)
│   │   ├── mm (address space)
│   │   ├── files, fs, sighand
│   │   └── exit_code, exit_state
│   ├── struct thread_info  (<asm/thread_info.h>)
│   │   ├── *task → task_struct
│   │   ├── flags, status, cpu
│   │   └── preempt_count, addr_limit
│   └── task list (circular doubly linked, field: tasks)
│
├── FINDING current
│   ├── x86: mask stack pointer → thread_info → task_struct
│   └── PPC: read register r2
│
├── PROCESS STATES
│   ├── TASK_RUNNING (runnable or running)
│   ├── TASK_INTERRUPTIBLE (sleeping, signal-wakeable)
│   ├── TASK_UNINTERRUPTIBLE (sleeping, signal-immune → "D state")
│   ├── __TASK_TRACED (ptrace)
│   └── __TASK_STOPPED (SIGSTOP/debugger)
│
├── PROCESS CREATION
│   ├── fork() → clone() → do_fork() → copy_process()
│   │   ├── dup_task_struct() — new stack + thread_info + task_struct
│   │   ├── resource limit check
│   │   ├── differentiate descriptor
│   │   ├── set state = TASK_UNINTERRUPTIBLE
│   │   ├── copy_flags() — clear PF_SUPERPRIV, set PF_FORKNOEXEC
│   │   ├── alloc_pid()
│   │   └── share/copy: mm, files, fs, sighand, namespace
│   ├── COW: pages shared read-only until write fault
│   │   └── fork() overhead = page table dup + new task_struct only
│   └── vfork() = clone(CLONE_VFORK|CLONE_VM|SIGCHLD)
│       └── parent blocks on vfork_done until child exec()/exit
│
├── THREADS
│   ├── clone(CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND, 0)
│   ├── Each thread has own task_struct
│   └── No special kernel concept — just resource-sharing processes
│
├── KERNEL THREADS
│   ├── mm == NULL, kernel-space only
│   ├── kthread_create() / kthread_run() / kthread_stop()
│   └── All parented under kthreadd
│
└── PROCESS TERMINATION
    ├── do_exit()  (kernel/exit.c)
    │   ├── PF_EXITING flag
    │   ├── Release: timers, mm, sem, files, fs
    │   ├── exit_notify() → reparent children → EXIT_ZOMBIE
    │   └── schedule() — never returns
    ├── release_task()
    │   ├── __exit_signal() → __unhash_process() → detach_pid()
    │   ├── Remove from task list
    │   └── put_task_struct() — free stack, thread_info, task_struct slab
    └── Orphan handling: find_new_reaper()
        ├── Try: another thread in same thread group
        └── Fallback: init process
```

---

## 4. Mental Models

### 4.1 task_struct as a "Driver's License + Car Registration"

**Analogy:** Think of `task_struct` as both a driver's license (identity: PID, credentials, state) and a car registration (resources: address space, open files, signal handlers). The kernel is the DMV that issues, tracks, and revokes these records.

- **Corresponds to:** Every field in `task_struct` maps to either identity or resource ownership.
- **Where analogy helps:** Understanding why destroying a process is two-phase (license revoked = EXIT_ZOMBIE; registration cancelled = release_task()).
- **Where it breaks down:** A real license is per-person; Linux "threads" share the same car registration (address space) but each has their own license (task_struct).
- **Cross-subsystem interaction:** The scheduler reads the "license" (priority, state); MM reads the "registration" (mm pointer); signals go to the specific license holder.

---

### 4.2 COW as a "Photocopy Machine on Demand"

**Analogy:** On fork(), the kernel gives the child a photocopy *promise* — "here is access to the same document; we will make a real copy only if you try to write on it."

- **Corresponds to:** Shared read-only pages = original document. Write fault = trigger the photocopier. New page = the child's private copy.
- **Where it helps:** Explains why fork()+exec() is extremely cheap: exec() discards the document entirely, so no copy was ever needed.
- **Where it breaks down:** The analogy does not capture TLB shootdowns on SMP when a COW fault occurs, which is real overhead in multithreaded parents.
- **Interaction:** Virtual memory subsystem (Chapter 12) owns the actual page fault handler that implements COW.

---

### 4.3 Linux Threads as "Office Roommates"

**Analogy:** Processes are workers in separate offices (separate address spaces). Linux threads are roommates sharing one office — same whiteboard (address space), same filing cabinet (open files), same phone book (signal handlers), but each has their own desk drawer (stack) and personal planner (register state).

- **Corresponds to:** CLONE_VM = shared office. CLONE_FILES = shared cabinet. Each task_struct = one employee's HR file.
- **Where it helps:** Explains why thread creation in Linux is `clone()` with flags, not a special syscall.
- **Where it breaks down:** The "roommate" model does not capture that the kernel sees no difference — it schedules "workers" not "offices."
- **Interaction:** The scheduler (Chapter 4) operates on individual task_structs; it is blind to thread-group relationships except for signal delivery.

---

### 4.4 Zombie Lifecycle as "Death Certificate Bureaucracy"

**Analogy:** When a person dies, their body is removed (resources freed) but their death certificate persists until the estate is settled (parent calls wait()). A zombie process is the death certificate waiting to be filed.

- **Corresponds to:** do_exit() = body removed. EXIT_ZOMBIE = certificate exists. release_task() = certificate filed and destroyed.
- **Where it helps:** Explains why zombies consume very little memory (only kernel stack + thread_info + task_struct).
- **Where it breaks down:** In real bureaucracy, there is a time limit. In Linux, if the parent never calls wait() and never exits, the zombie persists forever. The orphan-reparenting mechanism handles the "parent dies first" case.
- **Interaction:** init process is the fallback estate executor — it routinely calls wait() to clean up adopted zombies.

---

### 4.5 Process Hierarchy as a Family Tree

**Analogy:** init is the family patriarch (PID 1). All processes are descendants. `task_struct.parent` is the parent link; `task_struct.children` is the list of children.

- **Where it helps:** Navigating the tree with `current->parent` or `for_each_process()`.
- **Where it breaks down:** In PID namespaces (containers), there is a separate init per namespace; the tree is not strictly rooted at PID 1 system-wide.
- **Interaction:** PID namespaces (`CLONE_NEWNS`) extend this model for containers.

---

## 5. First-Principles Explanation

### 5.1 Why Does the Process Abstraction Exist?

**Problem it solves:** CPUs execute one instruction stream at a time. Users want to run many programs concurrently. The OS must multiplex the CPU and protect programs from each other.

**Constraints that forced this design:** Hardware provides privilege levels (user/kernel). Address space isolation requires hardware MMU. Time-sharing requires state save/restore (context switch). All of this demands a per-program state container — the process.

**What would happen without it:** Programs would share a single address space and clobber each other's memory. A bug in one program would crash the entire system. No concept of "my files" vs. "your files."

**Trade-off:** Process creation overhead (context switching, state management) vs. isolation and multiplexing benefit. Linux minimizes this with COW and lightweight clone().

---

### 5.2 Why Separate fork() and exec()?

**Problem it solves:** The "spawn" model (create + load + run in one call) is inflexible. The shell needs to set up redirections, environment, and other state *between* creating the child and loading the new program.

**Unix philosophy:** Small, composable primitives. fork() = duplicate. exec() = replace image. Between them, the child can manipulate its own state (close FDs, set env vars, set resource limits).

**What would happen without fork/exec split:** Shell implementations would require complex "setup" arguments to a spawn() call. Pipes and redirection would be awkward. Plan 9 and Windows use spawn-like models; shell implementation is consequently more complex in those systems.

**Trade-off:** fork() + exec() is two syscalls. The COW optimization ensures the cost is low. vfork() is the historical hack to avoid even the page-table copy.

---

### 5.3 Why Does Linux Use Processes for Threads?

**Problem:** Other OSes built thread support as a separate kernel concept (lighter weight than processes). Why doesn't Linux?

**Linux's answer:** The difference between a thread and a process is only in what resources are shared. The clone() system call with flags expresses this precisely. No separate "thread" data structure is needed — task_struct already captures everything.

**Performance reality:** Linux process creation is already fast (COW, slab allocator). The overhead difference between creating a process vs. a thread in Linux is small. The benefit of code simplicity and uniformity outweighs the marginal overhead.

**Concurrency/correctness implications:** Because each thread has its own task_struct, the scheduler treats them uniformly. No special logic needed for thread-aware scheduling (unlike systems where the scheduler is aware of thread groups).

**Alternative design:** A separate `struct thread` pointing into a `struct process`. This is the Windows model. It requires the scheduler to understand both process and thread structures.

---

### 5.4 Why Is the Zombie State Necessary?

**Problem:** When a process exits, its parent may not be ready to call wait() immediately. The exit code and other statistics must be preserved somewhere.

**Design constraint:** The parent may want the exit code. Destroying task_struct immediately at exit would lose this information.

**The zombie:** A minimal "I am dead but my record persists" state. Only kernel stack + thread_info + task_struct remain. All expensive resources (address space, files, semaphores) are freed at do_exit() time.

**What happens without it:** The parent loses the ability to call waitpid() and get the child's exit code. Process accounting (who spawned what, how long it ran) becomes unreliable.

**The orphan problem:** If a parent exits before calling wait(), zombie children would accumulate forever. The kernel solves this by reparenting to init (or a thread-group member), which routinely reaps zombies.

---

### 5.5 Why `thread_info` on the Kernel Stack?

**Problem:** Every kernel operation needs fast access to the current process descriptor. A dedicated register (like PPC's r2) is ideal but expensive on register-scarce architectures.

**x86 solution:** The kernel stack is always mapped. The stack pointer is always in a register. By placing `thread_info` at the bottom of the stack and masking the stack pointer, the kernel gets a fast, register-free path to `task_struct`.

**Trade-off:** Stack overflows are more dangerous — they would corrupt `thread_info`. The kernel uses stack canaries and `THREAD_SIZE` checks to detect this. Modern kernels have also explored per-CPU variables as alternative current-task storage.

---

## 6. Deep Dive by Major Concept

---

### 6.1 `struct task_struct`

**A. What it is**
The central data structure of the kernel's process management. Approximately 1.7 KB on 32-bit x86. Contains every attribute of a running process. Defined in `<linux/sched.h>`.

**B. Why it exists**
Provides a single source of truth for the kernel about any given process. All subsystems (scheduler, MM, VFS, signals) anchor their per-process data here or through pointers from here.

**C. Core mechanism (step-by-step)**
1. When fork() is called, `dup_task_struct()` copies the parent's task_struct.
2. `copy_process()` then differentiates the child's fields (PID, PPID, state, etc.).
3. The structure lives in the kernel slab allocator for efficient allocation and cache coloring.
4. The `tasks` field (a `list_head`) links it into the global circular task list.
5. When the process exits, `release_task()` removes it from the list and returns the slab.

**D. Important fields**

| Field             | Type                  | Purpose                                              |
|-------------------|-----------------------|------------------------------------------------------|
| `state`           | `long`                | Current process state (TASK_RUNNING, etc.)           |
| `pid`             | `pid_t`               | Process ID                                           |
| `prio`            | `int`                 | Dynamic scheduling priority                          |
| `policy`          | `unsigned long`       | Scheduling policy (SCHED_NORMAL, SCHED_FIFO, etc.)   |
| `parent`          | `struct task_struct*` | Pointer to parent process descriptor                 |
| `children`        | `struct list_head`    | List of child processes                              |
| `tasks`           | `struct list_head`    | Entry in the global task list                        |
| `mm`              | `struct mm_struct*`   | Address space (NULL for kernel threads)              |
| `comm`            | `char[TASK_COMM_LEN]` | Executable name (truncated)                          |
| `exit_code`       | `int`                 | Exit code stored for parent's wait()                 |
| `exit_state`      | `int`                 | EXIT_ZOMBIE or EXIT_DEAD                             |
| `flags`           | `unsigned int`        | PF_EXITING, PF_FORKNOEXEC, PF_SUPERPRIV, etc.        |

**E. Source code orientation**
- Definition: `include/linux/sched.h`
- Allocation/copy: `kernel/fork.c` (`dup_task_struct()`, `copy_process()`)
- Deallocation: `kernel/exit.c` (`do_exit()`, `release_task()`)

**F. Runtime behavior**
The scheduler constantly reads `state` and `prio`. When a process sleeps, its state is changed and it is removed from the runqueue. When a signal arrives, state changes from INTERRUPTIBLE to RUNNING.

**G. Debugging view**
```
# List all processes with their states
ps -eo pid,ppid,stat,comm

# Kernel: dump all tasks (crash/gdb)
(gdb) p init_task
(gdb) p for_each_process(task)

# /proc interface
cat /proc/<pid>/status
```

**H. Interview lens**
- "What is in task_struct?" — enumerate: state, PID, parent, children, mm, files, signals, scheduling fields.
- "Why is task_struct allocated from slab?" — object reuse, cache coloring, fast allocation.
- "What is the size of task_struct?" — ~1.7 KB on 32-bit; don't memorize exact size, know it's "relatively large but small given what it contains."

**I. Memory hook**
task_struct = "The kernel's dossier on every process." Everything the OS knows about you is in this one structure.

---

### 6.2 `struct thread_info` and the `current` Macro

**A. What it is**
A small, architecture-specific structure stored at the base of each process's kernel stack. Contains a pointer back to `task_struct` and per-CPU metadata (flags, preempt_count, addr_limit).

**B. Why it exists**
Decouples the arch-specific, stack-resident per-task data from the arch-independent `task_struct`. Enables efficient location of `task_struct` without a dedicated register on x86.

**C. Core mechanism (step-by-step) — x86 path**
1. Stack pointer is always in %esp.
2. `current_thread_info()` applies `andl $-8192, %esp` (mask 13 LSBs for 8 KB stack).
3. This gives a pointer to `thread_info` at the bottom of the current kernel stack.
4. Dereference `thread_info->task` to get `task_struct`.
5. The `current` macro wraps: `current_thread_info()->task`.

**D. Key fields of `thread_info`**

| Field            | Purpose                                                    |
|------------------|------------------------------------------------------------|
| `*task`          | Pointer to the owning task_struct                          |
| `flags`          | TIF_SIGPENDING, TIF_NEED_RESCHED, TIF_SYSCALL_TRACE, etc. |
| `preempt_count`  | Preemption/BH/IRQ disable nesting counter                  |
| `addr_limit`     | Maximum user-space address (for copy_to/from_user)         |
| `cpu`            | Which CPU this task is running on                          |

**E. Source code orientation**
- x86 definition: `arch/x86/include/asm/thread_info.h`
- `current_thread_info()`: same file
- Stack layout: `kernel/fork.c` (`alloc_thread_info_node()`)

**F. Runtime behavior**
`preempt_count` is checked on every return from interrupt/exception. If nonzero, preemption is disabled. `TIF_NEED_RESCHED` is checked in `schedule()` entry paths.

**G. Debugging view**
```
# From crash tool or gdb on vmcore:
task thread_info <addr>

# Check preempt_count (shouldn't be nonzero in user space)
cat /proc/<pid>/status | grep voluntary
```

**H. Interview lens**
- "How does x86 Linux find the current task?" — stack pointer masking.
- "What is preempt_count in thread_info?" — counts nested disable-preemption calls; >0 means preemption is off.

**I. Memory hook**
thread_info = "The sticky note at the bottom of the kernel stack, pointing back to the full dossier."

---

### 6.3 Process States

**A. What it is**
A field (`state`) in `task_struct` indicating the current lifecycle status of a process. Five possible values.

**B. Why it exists**
The scheduler must know which tasks are eligible to run. Sleeping tasks must not be placed on runqueues. The OS must track blocked/stopped/traced tasks separately.

**C. State definitions and transitions**

```
          fork()
            |
            v
    TASK_RUNNING (ready) ←──────────────────────────────┐
            |                                            |
            | schedule() dispatches                      | event occurs
            v                                            |
    TASK_RUNNING (running)      TASK_INTERRUPTIBLE ───────┤
            |                   TASK_UNINTERRUPTIBLE ─────┘
            | sleeps on event
            ↓
    TASK_INTERRUPTIBLE or TASK_UNINTERRUPTIBLE
            |
            | signal (only INTERRUPTIBLE)
            ↓
    TASK_RUNNING (ready)

    SIGSTOP/SIGTSTP/debugger → __TASK_STOPPED
    ptrace attach            → __TASK_TRACED
    exit()                   → EXIT_ZOMBIE → (release_task) → gone
```

**D. API**

| API                                    | Use                                        |
|----------------------------------------|--------------------------------------------|
| `set_task_state(task, state)`          | Set state with SMP memory barrier          |
| `set_current_state(state)`             | Same, for current task                     |
| `task->state = state`                  | Direct assignment (no barrier — risky on SMP) |

**E. Source code orientation**
- State macros: `include/linux/sched.h`
- State transitions: `kernel/sched/*.c`, `kernel/signal.c`

**F. Runtime behavior**
Scheduler calls `schedule()` which only puts `TASK_RUNNING` tasks on the runqueue. `wake_up_process()` transitions INTERRUPTIBLE/UNINTERRUPTIBLE → TASK_RUNNING.

**G. Debugging view**
```
# D = TASK_UNINTERRUPTIBLE (disk I/O wait, kernel mutex)
# S = TASK_INTERRUPTIBLE (normal sleep)
# T = __TASK_STOPPED
# Z = EXIT_ZOMBIE
ps aux | awk '$8 ~ /^D/'   # find D-state processes
```

**H. Interview lens**
- "What does D-state mean? Can you kill a D-state process?" — No, SIGKILL is not delivered; process does not check signals.
- "Difference between INTERRUPTIBLE and UNINTERRUPTIBLE?" — signal delivery.
- "When would you use TASK_UNINTERRUPTIBLE in a driver?" — when you must complete a hardware operation atomically without signal interruption.

**I. Memory hook**
INTERRUPTIBLE = "light sleeper (phone on)". UNINTERRUPTIBLE = "deep sleeper (phone off, do not disturb — D)".

---

### 6.4 Copy-on-Write (COW) in fork()

**A. What it is**
An optimization that defers or eliminates memory copying during fork(). Parent and child share physical pages mapped read-only. On first write by either process, the kernel copies the page and gives each process a private writable copy.

**B. Why it exists**
Naive fork() would copy the entire address space, which could be tens of megabytes. If exec() immediately follows fork(), all that copying is wasted. COW reduces fork() overhead to just page table duplication.

**C. Core mechanism (step-by-step)**
1. `copy_process()` calls `copy_mm()`, which calls `dup_mm()`.
2. `dup_mm()` copies the page tables (not the actual pages). All PTEs are marked read-only and COW-marked.
3. Both parent and child reference count (via mm_struct) the same physical pages.
4. When either process writes to a shared page, a page fault occurs.
5. The page fault handler detects the COW marking, allocates a new physical page, copies the data, updates the PTE to point to the new page with write permission, decrements the reference count on the old page.

**D. Key data structures**
- `struct mm_struct` — process address space descriptor
- `struct vm_area_struct` (vma) — individual memory mapping
- PTE flags: `_PAGE_COW` or equivalent arch-specific bit

**E. Source code orientation**
- `mm/memory.c` — `do_wp_page()` handles COW faults
- `kernel/fork.c` — `copy_mm()`, `dup_mm()`

**F. Runtime behavior**
The child runs first (post-fork scheduling policy) to maximize the chance that exec() is called before any COW fault is needed.

**G. Debugging view**
```
# Monitor page faults
/usr/bin/time -v ./program  # "Major (requiring I/O) page faults"
perf stat -e minor-faults,major-faults ./program
cat /proc/<pid>/stat | awk '{print $10, $11, $12, $13}'  # minflt, majflt
```

**H. Interview lens**
- "What is the cost of fork()?" — page table duplication + new task_struct. Not actual page copies.
- "What is COW?" — deferred copy triggered by write fault.
- "Why does the kernel run the child first after fork()?" — to avoid COW overhead if exec() follows.

**I. Memory hook**
COW = "Lazy photocopier: 'I'll make your copy when you actually need to write on it.'"

---

### 6.5 `clone()`, `do_fork()`, `copy_process()`

**A. What it is**
`clone()` is the fundamental process/thread creation system call. `do_fork()` is its kernel implementation entry point. `copy_process()` is where the real work of duplicating and differentiating the new task happens.

**B. Why it exists**
A single primitive (`clone()`) with flags enables the kernel to express fork(), vfork(), and thread creation without code duplication.

**C. `copy_process()` step-by-step**
1. `dup_task_struct()` — allocate new kernel stack, thread_info, task_struct (identical copy of parent)
2. Resource limit check (`RLIMIT_NPROC`)
3. Differentiate descriptor fields (clear statistics, etc.)
4. Set state to `TASK_UNINTERRUPTIBLE`
5. `copy_flags()` — clear `PF_SUPERPRIV`, set `PF_FORKNOEXEC`
6. `alloc_pid()` — assign new PID
7. Share or copy resources per clone flags: mm, fs, files, sighand, namespace
8. Return pointer to new task_struct

**D. Clone flags (key subset)**

| Flag              | Effect                                          |
|-------------------|-------------------------------------------------|
| `CLONE_VM`        | Share address space                             |
| `CLONE_FS`        | Share filesystem info (cwd, root, umask)        |
| `CLONE_FILES`     | Share file descriptor table                     |
| `CLONE_SIGHAND`   | Share signal handlers                           |
| `CLONE_THREAD`    | Place in same thread group                      |
| `CLONE_VFORK`     | Parent blocks until child exec()/exit           |
| `CLONE_NEWNS`     | Create new mount namespace                      |
| `CLONE_PARENT`    | New process has same parent as caller           |
| `CLONE_PTRACE`    | Continue tracing in child                       |

**E. Source code orientation**
- `kernel/fork.c` — `do_fork()`, `copy_process()`, `dup_task_struct()`
- `kernel/pid.c` — `alloc_pid()`

**F. Runtime behavior**
After `do_fork()`, the child is woken up via `wake_up_new_task()`. The scheduler is invoked and (ideally) the child runs first.

**G. Debugging view**
```
strace -e clone ./program       # see clone() calls with flags
strace -e fork,clone,vfork ls   # trace process creation syscalls
```

**H. Interview lens**
- "What syscall does fork() actually use?" — clone() with SIGCHLD flag.
- "What does copy_process() do?" — enumerate the 8 steps above.
- "How are threads different from processes at the clone() level?" — different set of CLONE_ flags passed.

**I. Memory hook**
clone() flags = "checklist of what to share." More flags checked = more sharing = closer to a thread. Fewer flags = more copying = closer to a fork.

---

### 6.6 Kernel Threads

**A. What it is**
Processes that exist entirely in kernel space, with `mm == NULL`. They are schedulable, preemptable, and have their own `task_struct`, but never execute user-space code.

**B. Why it exists**
Background kernel work (page writeback, softirq processing, workqueue processing) needs a schedulable execution context but not a user address space.

**C. Core mechanism**
```c
// Create (not yet runnable):
struct task_struct *k = kthread_create(threadfn, data, "name");

// Make runnable:
wake_up_process(k);

// Create and run in one call:
k = kthread_run(threadfn, data, "name");

// Stop:
kthread_stop(k);  // sets kthread_should_stop() = true, waits for exit
```

**D. Key APIs**

| API                       | Purpose                                                    |
|---------------------------|------------------------------------------------------------|
| `kthread_create(fn,d,fmt)`| Create kernel thread in unrunnable state                   |
| `kthread_run(fn,d,fmt)`   | Create and immediately wake up kernel thread               |
| `kthread_stop(task)`      | Signal thread to stop; blocks until it exits               |
| `kthread_should_stop()`   | Returns true if kthread_stop() was called; check in loop   |
| `IS_ERR(k)`               | Check if kthread_create() returned an error                |

**E. Source code orientation**
- Interface: `include/linux/kthread.h`
- Implementation: `kernel/kthread.c`
- Parent: `kthreadd` task (PID 2)

**F. Runtime behavior**
A kernel thread's `threadfn` typically loops on `!kthread_should_stop()`, performing work and sleeping. When `kthread_stop()` is called, `kthread_should_stop()` returns true, the loop exits, and the thread calls `do_exit()`.

**G. Debugging view**
```
ps -ef | grep '\[.*\]'     # kernel threads shown with brackets
cat /proc/2/status          # kthreadd itself
ls /proc/*/status | xargs grep -l "VmRSS:.*0"  # no address space
```

**H. Interview lens**
- "What is a kernel thread? How does it differ from a normal process?" — no address space (mm=NULL), kernel-space only.
- "How do you create a kernel thread?" — kthread_create() + wake_up_process(), or kthread_run().
- "How does a kernel thread terminate?" — do_exit() or kthread_stop().

**I. Memory hook**
Kernel thread = "A ghost process: has a task_struct and runs on the CPU but has no body (address space)."

---

### 6.7 Process Termination: `do_exit()` and `release_task()`

**A. What it is**
Two-phase process cleanup. Phase 1 (`do_exit()`): release resources, become zombie. Phase 2 (`release_task()`): remove process descriptor, free final memory.

**B. Why it exists**
Resources must be freed promptly (Phase 1) but the parent may need the exit code later (hence zombie). Separating the phases allows clean semantics.

**C. `do_exit()` step-by-step**
1. Set `PF_EXITING` in `task->flags`
2. `del_timer_sync()` — remove all kernel timers
3. `acct_update_integrals()` — BSD process accounting (if enabled)
4. `exit_mm()` — release address space
5. `exit_sem()` — dequeue from IPC semaphore wait queues
6. `exit_files()` / `exit_fs()` — decrement file/fs reference counts
7. Set `task->exit_code` to the exit value
8. `exit_notify()` — signal parent, reparent children, set `EXIT_ZOMBIE`
9. `schedule()` — context switch away; this task never runs again

**D. `release_task()` step-by-step**
1. `__exit_signal()` → `__unhash_process()` → `detach_pid()` — remove from pidhash and task list
2. Release any remaining resources, finalize statistics
3. If last thread in group and leader is zombie, notify leader's parent
4. `put_task_struct()` — free kernel stack, thread_info, task_struct slab

**E. Source code orientation**
- `kernel/exit.c` — `do_exit()`, `release_task()`, `exit_notify()`, `find_new_reaper()`

**F. Runtime behavior**
After `do_exit()`, the process occupies: kernel stack + thread_info + task_struct (~2 KB total). This is the zombie. A zombie is not on the runqueue and will never run again.

**G. Debugging view**
```
# Find zombie processes (Z state)
ps aux | awk '$8 == "Z"'

# Find their parents (the ones that need to call wait())
ps -o pid,ppid,stat,comm | grep -E " Z "

# Track zombies accumulating
watch -n1 'ps aux | grep -c "^[a-z].* Z "'
```

**H. Interview lens**
- "What is a zombie process? Why does it exist?" — awaiting parent's wait(), preserving exit code.
- "How much memory does a zombie consume?" — just kernel stack + thread_info + task_struct, no address space.
- "What happens if the parent never calls wait()?" — zombie persists until parent exits; then children reparented to init which calls wait().
- "What is EXIT_ZOMBIE vs EXIT_DEAD?" — ZOMBIE: parent hasn't called wait() yet. DEAD: transition during release_task().

**I. Memory hook**
do_exit() = "turns off the lights and locks the door." release_task() = "demolishes the building."

---

### 6.8 Orphan Reparenting and `find_new_reaper()`

**A. What it is**
When a process exits, its children must be assigned a new parent so their exit status can be collected. `find_new_reaper()` locates the new parent.

**B. Why it exists**
Without reparenting, orphaned zombie children would accumulate indefinitely, consuming kernel memory.

**C. Core mechanism**
1. `do_exit()` → `exit_notify()` → `forget_original_parent()` → `find_new_reaper()`
2. `find_new_reaper()` tries to find another non-exiting thread in the same thread group.
3. If none found, falls back to `init` (via pid_ns->child_reaper).
4. Each child in `father->children` has its `real_parent` and `parent` updated.
5. `exit_ptrace()` handles the separate ptrace children list similarly.

**D. Key insight: why two lists?**
- `children` list: normal children
- `ptraced` list: children being traced by this process (ptrace makes the tracer the temporary parent)
- Pre-2.6: finding children on exit required iterating every process. Two lists = O(children) instead of O(all processes).

**E. Source code orientation**
- `kernel/exit.c` — `find_new_reaper()`, `exit_notify()`, `exit_ptrace()`

**F. Interview lens**
- "What happens when a parent exits before its children?" — reparented to thread group member or init.
- "Why does init never accumulate zombies?" — it routinely calls wait() on all its children.

---

## 7. Interview Cheat Sheet

### Beginner Questions

**Q: What is a process?**
30-second answer: A process is an instance of a running program. It includes the executing code, open files, address space, signal handlers, and CPU state. The kernel stores all this in `struct task_struct`.

2-minute answer: Add that the kernel calls processes "tasks" internally. A process provides two virtualizations: a virtual CPU (illusion of exclusive CPU ownership via time-sharing) and virtual memory (illusion of owning all RAM). On Linux, threads are implemented as processes that share resources via clone() flags.

---

**Q: What is a zombie process?**
30-second answer: A process that has exited (called `do_exit()`) but whose parent has not yet called `wait()`. It holds no address space — only its kernel stack, thread_info, and task_struct, preserving the exit code for the parent.

2-minute answer: Add the two-phase cleanup: `do_exit()` releases all resources and sets EXIT_ZOMBIE; `release_task()` is called after wait() to free the final descriptor. If the parent exits first without calling wait(), children are reparented to init, which regularly reaps zombies.

---

**Q: What is fork()?**
30-second answer: `fork()` creates a child process as a copy of the current process. In Linux, it is implemented via `clone()` with the SIGCHLD flag. The kernel uses copy-on-write — pages are shared read-only until one process writes to them, triggering an actual copy.

---

### Intermediate Questions

**Q: How does the kernel find the currently running process on x86?**
30-second answer: The kernel stores `thread_info` at the bottom of the kernel stack. By masking the stack pointer with -8192 (for 8 KB stacks), it gets the thread_info address. Dereferencing `thread_info->task` gives the current `task_struct`. The `current` macro wraps this: `current_thread_info()->task`.

**Follow-up:** "What about PPC?" — PPC stores `task_struct*` directly in register r2. No stack masking needed.

**Trap:** Don't say "it uses a global variable." The mechanism is per-CPU and stack-based on x86.

---

**Q: How does Linux implement threads?**
30-second answer: Linux has no separate thread concept. A thread is simply a process that shares certain resources (address space, files, signal handlers) with another process. Thread creation is `clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND, 0)`. Each thread has its own `task_struct`.

**Follow-up:** "How is this different from Windows?" — Windows has a separate `KTHREAD` structure. Linux reuses `task_struct` for both. Linux threads are not "lighter weight" than processes — they ARE processes.

**Trap:** Don't say threads are scheduled differently from processes in Linux. The scheduler sees only task_structs.

---

**Q: What is TASK_UNINTERRUPTIBLE? When would you use it?**
30-second answer: A sleeping state that ignores signals. Processes in this state show as "D" in `ps`. You cannot kill them with SIGKILL. Use it when a process must complete an operation without interruption (e.g., waiting for a disk I/O that cannot be retried, or holding a semaphore in a critical path).

**Trap:** UNINTERRUPTIBLE processes cannot be killed even by root with SIGKILL. This is intentional, not a bug.

---

**Q: What is copy-on-write in the context of fork()?**
30-second answer: After fork(), parent and child share the same physical pages, all marked read-only. When either process writes to a page, a fault occurs, the kernel copies the page, and the writing process gets its own private copy. This makes fork() cheap: only page tables are duplicated, not actual data.

**Follow-up:** "What is the overhead of fork()?" — page table duplication + new task_struct. NOT the address space contents.

**Follow-up:** "Why does the kernel run the child first after fork()?" — If exec() follows, no COW faults occur since exec() discards the address space entirely.

---

### Advanced Questions

**Q: Walk me through copy_process().**
Answer: Eight steps: (1) dup_task_struct — copy stack/thread_info/task_struct; (2) check resource limits; (3) differentiate descriptor (clear stats); (4) set TASK_UNINTERRUPTIBLE; (5) copy_flags — clear PF_SUPERPRIV, set PF_FORKNOEXEC; (6) alloc_pid; (7) share or copy resources per clone flags; (8) return new task pointer.

---

**Q: What happens when a parent exits before its children?**
Answer: `do_exit()` calls `exit_notify()` which calls `forget_original_parent()` which calls `find_new_reaper()`. This function first looks for another non-exiting thread in the same thread group. If none, it assigns `init` (pid_ns->child_reaper). Each orphaned child's `real_parent` and `parent` pointers are updated. The ptraced children are handled separately via `exit_ptrace()` with a dedicated ptraced list (introduced in 2.6 to avoid O(all processes) scan).

---

**Q: What is the difference between EXIT_ZOMBIE and EXIT_DEAD?**
Answer: EXIT_ZOMBIE: process has exited, parent has not called wait() yet. Descriptor preserved. EXIT_DEAD: transition during `release_task()` as the task is being fully cleaned up. This brief state prevents another thread from also trying to reap the task.

---

**Q: How does vfork() differ from fork(), and why is it deprecated in practice?**
Answer: vfork() is clone(CLONE_VFORK|CLONE_VM|SIGCHLD). The child runs in the parent's address space — no page table copy. The parent blocks on vfork_done completion until the child calls exec() or exits. The only benefit over fork() (with COW) is avoiding page table duplication. Since Linux may gain COW page tables in the future, vfork() would then have zero benefit. Its semantics are tricky (what if exec() fails?), making it a historical wart.

---

**Q: What is thread_info.preempt_count and what does it guard?**
Answer: A counter that tracks nested preemption-disable operations. A value > 0 means preemption is disabled. It encodes three kinds of nesting: preempt_disable() calls (bits 0-7), softirq disable levels (bits 8-15), and hardirq nesting (bits 16-27). The scheduler checks this before preempting: if nonzero, no preemption. This is central to the kernel preemption model.

---

## 8. Kernel Developer Notes

### A. Frequently Used APIs (with context)

| API                                    | Sleep? | Lock Context     | Notes                                                        |
|----------------------------------------|--------|------------------|--------------------------------------------------------------|
| `current`                              | No     | Any              | Always valid in process context                              |
| `get_pid_task(pid, PIDTYPE_PID)`       | No     | RCU or tasklist  | Look up task by PID                                          |
| `for_each_process(task)`               | No     | tasklist_lock    | Expensive on large systems; requires tasklist_lock held       |
| `set_current_state(state)`             | No     | Any              | Includes SMP memory barrier                                  |
| `wake_up_process(task)`                | No     | Any              | Transitions task to TASK_RUNNING                             |
| `kthread_create(fn, data, fmt)`        | Yes    | Process context  | Creates unrunnable kernel thread                             |
| `kthread_run(fn, data, fmt)`           | Yes    | Process context  | Creates and wakes kernel thread                              |
| `kthread_stop(task)`                   | Yes    | Process context  | Blocks until thread exits                                    |
| `kthread_should_stop()`                | No     | Process context  | Must poll this in kthread loop body                          |
| `do_exit(code)`                        | N/A    | Never returns    | Call only from process context; never call directly in drivers |

### B. Important Structs / Fields

```
task_struct:
  .state          — always use set_task_state(), not direct assignment on SMP
  .flags          — PF_EXITING, PF_KTHREAD, PF_FORKNOEXEC, PF_SUPERPRIV
  .mm             — NULL for kernel threads; check before dereferencing
  .parent         — always valid; root is init_task
  .children       — use list_for_each_entry() to iterate
  .tasks          — entry in global task list; use for_each_process()
  .exit_code      — set by do_exit(), read by wait()
  .exit_state     — EXIT_ZOMBIE or EXIT_DEAD

thread_info:
  .task           — pointer back to task_struct
  .flags          — TIF_NEED_RESCHED, TIF_SIGPENDING, TIF_SYSCALL_TRACE
  .preempt_count  — must be 0 in non-atomic process context
  .addr_limit     — USER_DS in user context, KERNEL_DS in kernel context
```

### C. Important Source Files

| File                                    | Contents                                                   |
|-----------------------------------------|------------------------------------------------------------|
| `include/linux/sched.h`                 | struct task_struct, state flags, clone flags, current macro |
| `arch/x86/include/asm/thread_info.h`   | struct thread_info, current_thread_info()                   |
| `kernel/fork.c`                         | do_fork(), copy_process(), dup_task_struct(), copy_mm()     |
| `kernel/exit.c`                         | do_exit(), release_task(), exit_notify(), find_new_reaper() |
| `kernel/pid.c`                          | alloc_pid(), find_pid_ns(), pid_task()                      |
| `include/linux/kthread.h`               | kthread_create(), kthread_run(), kthread_stop() macros      |
| `kernel/kthread.c`                      | kthread implementation                                      |
| `mm/memory.c`                           | do_wp_page() — COW fault handler                           |

### D. Relevant Kernel Directories

```
kernel/          — fork.c, exit.c, pid.c, kthread.c, sched/
include/linux/   — sched.h, kthread.h, pid.h, thread_info.h
arch/x86/        — include/asm/thread_info.h, kernel/process.c
mm/              — memory.c (COW), fork.c (mm dup)
```

### E. Debugging Commands / Tools

```bash
# Process states
ps aux                            # STAT column: R, S, D, T, Z
ps -eo pid,ppid,stat,wchan,comm   # with wait channel

# Zombie hunting
ps aux | awk '$8 == "Z" {print}'
cat /proc/<pid>/status | grep -E 'State|PPid'

# Process tree
pstree -p                         # visual hierarchy
pstree -ap <pid>                  # from a specific process

# Kernel thread inspection
ps -ef | grep '\[.*\]'            # brackets = kernel threads

# COW / page fault tracking
perf stat -e minor-faults,major-faults <program>
cat /proc/<pid>/stat              # fields 10-13: minflt, cminflt, majflt, cmajflt
/usr/bin/time -v <program>        # "Maximum resident set size"

# PID limits
cat /proc/sys/kernel/pid_max
sysctl kernel.pid_max

# Inspecting task_struct via /proc
cat /proc/<pid>/status
cat /proc/<pid>/maps              # address space
ls -la /proc/<pid>/fd             # open files

# Kernel debugger (when crash dump available)
crash vmlinux vmcore
crash> ps                         # all tasks
crash> task <pid>                 # task_struct dump
crash> foreach UN bt              # backtrace of all UNINTERRUPTIBLE tasks
```

### F. Common Mistakes Engineers Make

1. **Direct state assignment without memory barrier:**
   `task->state = TASK_INTERRUPTIBLE` instead of `set_task_state(task, TASK_INTERRUPTIBLE)`. On SMP, this can cause the scheduler on another CPU to miss the state change.

2. **Dereferencing `task->mm` without checking NULL:**
   Kernel threads have `mm == NULL`. Code that accesses `task->mm->pgd` without a NULL check will oops on kernel threads.

3. **Using for_each_process() under performance-sensitive code:**
   It iterates ALL tasks with `tasklist_lock` held (read). On a server with thousands of processes, this is expensive. Find a targeted lookup instead.

4. **Not calling kthread_should_stop() in the thread loop:**
   The kernel thread will never terminate gracefully when kthread_stop() is called. The calling code will block forever.

5. **Assuming fork() copies memory:**
   COW means pages are not copied at fork time. Memory is shared until written. Code that assumes a child has its own copy immediately after fork() and before exec() may have subtle bugs if relying on parent modifications.

6. **Not handling zombie accumulation in long-running daemons:**
   If a daemon forks children but uses SIGCHLD=SIG_IGN or never calls wait(), zombies accumulate. Always set SA_NOCLDWAIT or explicitly reap children.

7. **Confusing process context and interrupt context:**
   `current` is valid and meaningful only in process context. In interrupt context, `current` points to the interrupted task, which is unrelated to the IRQ handler's work.

8. **Assuming PID is unique system-wide in container environments:**
   With PID namespaces, the same PID value can refer to different processes in different namespaces. Always use the full (pid, namespace) pair.

---

## 9. Revision Notes — One-Page Sheet

### The 20% That Gives 80% Understanding

1. `task_struct` is the process descriptor — allocated from slab, lives in the task list (circular doubly linked).
2. `thread_info` lives at the bottom of the kernel stack; `current` on x86 = mask stack pointer → thread_info → task_struct.
3. Five process states: RUNNING, INTERRUPTIBLE, UNINTERRUPTIBLE (D-state, unkillable), TRACED, STOPPED.
4. fork() = clone(SIGCHLD) → do_fork() → copy_process(). COW: only page tables duplicated, not pages.
5. Thread = process with CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND. Each thread has its own task_struct.
6. Kernel thread: mm=NULL, created via kthread_create()/kthread_run(), no user address space.
7. do_exit(): release resources → EXIT_ZOMBIE. release_task(): remove descriptor → memory freed.
8. Zombie: dead process awaiting parent's wait(). Orphans reparented to thread group member or init.

---

### Must Memorize Exactly

- Default PID max: **32,768**; configurable to 4 million via `/proc/sys/kernel/pid_max`
- `current` on x86: `current_thread_info()->task` via `andl $-8192, %esp`
- fork() overhead = **page table duplication** + new task_struct (NOT page copy — that's COW)
- `do_fork()` is in `kernel/fork.c`; `do_exit()` is in `kernel/exit.c`
- Thread creation: `clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND, 0)`
- Zombie state = **EXIT_ZOMBIE**: all resources freed, only kernel stack + thread_info + task_struct remain
- `kthread_run()` = `kthread_create()` + `wake_up_process()`

---

### Conceptual Understanding (not rote)

- Why COW is correct — the child that exec()s immediately never needs copies; the child that diverges gets copies lazily.
- Why Linux uses processes for threads — clone() flags make the distinction; no need for a separate concept.
- Why the zombie state exists — parent might need exit code; separation of "resource cleanup" from "descriptor cleanup."
- Why UNINTERRUPTIBLE is needed — some hardware operations cannot be safely interrupted; the process must complete them.
- Why child runs first after fork() — maximizes probability that exec() precedes any COW fault.

---

### Easy-to-Confuse Items

| Confusion                    | Clarification                                                                  |
|------------------------------|--------------------------------------------------------------------------------|
| TASK_RUNNING = running       | TASK_RUNNING = runnable (on runqueue OR currently on CPU). Not "executing now."|
| fork() copies memory         | fork() copies page tables. COW defers actual page copy until write.           |
| Thread is lighter than process | In Linux, thread IS a process. Creation cost is similar.                    |
| D-state = deadlocked         | D-state = TASK_UNINTERRUPTIBLE (waiting for I/O or kernel resource, not deadlocked in userspace sense). |
| Zombie = memory leak         | Zombie uses minimal memory. The real problem is PID exhaustion if too many accumulate. |
| current is global variable   | current is per-task; on x86 computed dynamically from stack pointer.          |
| vfork() is deprecated        | vfork() still exists but is a historical workaround; prefer fork()+exec().    |

---

### 10-Minute Pre-Interview Revision

1. Recite the 8 steps of copy_process().
2. Draw the state machine (RUNNING → INTERRUPTIBLE → RUNNING; RUNNING → STOPPED).
3. State the COW principle in one sentence.
4. Explain why Linux threads are processes.
5. Explain the zombie lifecycle: do_exit() → EXIT_ZOMBIE → wait() → release_task().
6. State how x86 finds current.
7. Name the two key source files: `kernel/fork.c`, `kernel/exit.c`.
8. Name clone flags for thread creation.

---

## 10. Spaced-Repetition Flashcards

### Beginner

**Q: What is a process?**
A: A running instance of a program: executing code + open files + address space + signal state + CPU register state. The kernel calls it a "task" internally.

---

**Q: What struct represents a process in the Linux kernel?**
A: `struct task_struct`, defined in `<linux/sched.h>`. About 1.7 KB on 32-bit. Allocated from the slab allocator.

---

**Q: What is the task list?**
A: A circular doubly linked list connecting all `task_struct`s via their `tasks` field. Iterated with `for_each_process()`.

---

**Q: What is the init process and why is it special?**
A: PID 1. All processes are descendants. Statically allocated as `init_task`. Fallback reaper for orphaned children.

---

**Q: What does fork() return?**
A: Twice: in the parent, it returns the child's PID. In the child, it returns 0. On error, returns -1 in the parent.

---

**Q: What is a zombie process?**
A: A process that has exited (via do_exit()) but whose descriptor persists because the parent has not called wait() yet. State is EXIT_ZOMBIE.

---

**Q: Name the five process states.**
A: TASK_RUNNING, TASK_INTERRUPTIBLE, TASK_UNINTERRUPTIBLE, __TASK_TRACED, __TASK_STOPPED.

---

**Q: What does exec() do?**
A: Loads a new executable image into the current address space, replacing the existing one. The process continues with the new program.

---

### Intermediate

**Q: How does x86 Linux locate task_struct for the current process?**
A: Masks the stack pointer with -8192 (for 8 KB stacks) to get thread_info at the stack bottom, then dereferences thread_info->task.

---

**Q: What is copy-on-write in fork()?**
A: Parent and child share physical pages, all marked read-only. On first write, a page fault triggers an actual page copy. Only page tables are duplicated at fork time, not the pages themselves.

---

**Q: What is the actual system call that implements fork(), vfork(), and thread creation?**
A: `clone()`. fork() = clone(SIGCHLD, 0). Thread = clone(CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND, 0).

---

**Q: What does do_fork() call to do the real work?**
A: `copy_process()`, defined in `kernel/fork.c`.

---

**Q: What does copy_process() do in step 4 (state)?**
A: Sets the child's state to TASK_UNINTERRUPTIBLE to prevent it from running before setup is complete.

---

**Q: What is TASK_UNINTERRUPTIBLE? What letter does it show as in ps?**
A: A sleeping state that does not wake on signals. Shows as "D" in ps. Cannot be killed with SIGKILL.

---

**Q: What is thread_info.preempt_count?**
A: A counter tracking nested preemption disables, softirq disables, and hardirq nesting. If nonzero, the task cannot be preempted.

---

**Q: What is the difference between a kernel thread and a normal process?**
A: Kernel thread has mm == NULL (no user address space), exists only in kernel-space, but has its own task_struct and is schedulable.

---

**Q: What happens to a process's children when the process exits?**
A: find_new_reaper() assigns a new parent: first a non-exiting thread in the same thread group, then init. This prevents orphan zombies.

---

**Q: What is the purpose of release_task()?**
A: Phase 2 of process cleanup. Removes the task from the pidhash and task list, frees kernel stack, thread_info, and task_struct slab. Called after parent's wait().

---

### Advanced

**Q: Enumerate all 8 steps of copy_process().**
A: (1) dup_task_struct(), (2) resource limit check, (3) differentiate descriptor, (4) set TASK_UNINTERRUPTIBLE, (5) copy_flags() — clear PF_SUPERPRIV, set PF_FORKNOEXEC, (6) alloc_pid(), (7) share/copy resources per clone flags, (8) return new task_struct.

---

**Q: Why does the kernel schedule the child first after fork()?**
A: In the common case, the child calls exec() immediately. Running the child first ensures exec() discards the address space before any COW fault occurs, eliminating COW overhead entirely.

---

**Q: Why does vfork() block the parent?**
A: The child runs in the parent's address space (CLONE_VM). If the parent ran, it might modify the shared address space. The parent is blocked via vfork_done until the child calls exec() (creating a new address space) or exits.

---

**Q: What clone flags distinguish a thread from a process?**
A: Threads use: CLONE_VM (shared address space), CLONE_FS (shared filesystem), CLONE_FILES (shared FD table), CLONE_SIGHAND (shared signal handlers), CLONE_THREAD (same thread group). A plain fork uses only SIGCHLD.

---

**Q: How does find_new_reaper() work?**
A: Iterates the dying process's thread group for a non-exiting thread. If none found, falls back to pid_ns->child_reaper (init or namespace-local init). Special case: if the dying process IS the child_reaper and it's the init namespace, panic() is called.

---

**Q: What is the PF_EXITING flag used for?**
A: Set at the start of do_exit(). Signals to other kernel code that this task is in the process of exiting. Prevents, for example, delivering new signals or making new resource allocations to a dying task.

---

**Q: What is the memory overhead of a zombie?**
A: Kernel stack (8 KB typically) + sizeof(thread_info) + sizeof(task_struct) (~1.7 KB). No address space. Approximately 10-12 KB total per zombie.

---

### Scenario-Based

**Q: A process shows "D" state in ps for hours. What does this mean and how would you diagnose it?**
A: D state = TASK_UNINTERRUPTIBLE. The process is blocked in kernel code waiting for a resource (typically I/O or a kernel mutex). It cannot be killed with SIGKILL. Diagnose with: (1) `cat /proc/<pid>/wchan` — shows the kernel function where it is waiting; (2) `cat /proc/<pid>/stack` — shows the kernel call stack; (3) `strace -p <pid>` — may show the blocking syscall; (4) `crash> bt <pid>` on a kernel dump. Common causes: NFS hangs, storage controller hangs, broken kernel driver.

---

**Q: A daemon is leaving zombie children. What are the causes and fixes?**
A: Causes: (1) Parent never calls wait()/waitpid(). (2) Parent uses SIGCHLD=SIG_DFL without a SIGCHLD handler that calls wait(). Fixes: (1) Install SIGCHLD handler calling waitpid(-1, &status, WNOHANG) in a loop; (2) Set signal(SIGCHLD, SIG_IGN) to auto-reap; (3) Use SA_NOCLDWAIT flag. Note: if the parent exits, zombies are reparented to init which reaps them.

---

**Q: You want to create a background kernel service that flushes dirty data every 5 seconds. Sketch the implementation.**
A:
```c
static int my_flusher(void *data) {
    while (!kthread_should_stop()) {
        flush_dirty_data();
        msleep(5000);
    }
    return 0;
}

// At module init:
struct task_struct *task = kthread_run(my_flusher, NULL, "my_flusher");
if (IS_ERR(task)) { /* handle error */ }

// At module exit:
kthread_stop(task);
```

---

**Q: Why can two processes have the same PID in a Linux system?**
A: PID namespaces. Each namespace has its own PID number space. A process has a different PID in each namespace it is visible in. Container processes often have PID 1 inside their namespace while having a large PID in the root namespace. The kernel identifies processes by (struct pid *, namespace) pairs, not bare pid_t values.

---

**Q: Explain why `task->state = TASK_INTERRUPTIBLE` is wrong on SMP.**
A: On SMP, CPUs have private caches. Without a memory barrier, the state change may not be visible to other CPUs immediately. The scheduler on another CPU might not see the updated state, potentially waking the task when it should be sleeping or vice versa. `set_task_state()` includes the required memory barrier (`smp_mb()`) to ensure ordering.

---

## 11. Knowledge Graph

### Backward Dependencies (what this chapter requires)

```
Chapter 3: Process Management
    REQUIRES UNDERSTANDING OF:
    ├── Virtual Memory concept (address space, pages, MMU)
    │   └── used in: COW explanation, mm_struct, kernel vs user space
    ├── System calls concept (user/kernel boundary)
    │   └── used in: fork/exec/exit as syscall entry points
    ├── Kernel stack concept
    │   └── used in: thread_info placement, current macro
    ├── Slab allocator (Chapter 12 forward reference)
    │   └── used in: task_struct allocation, object reuse
    └── Linked list kernel primitives (list_head)
        └── used in: task list, children list
```

### Forward Dependencies (what builds on this chapter)

```
Chapter 3: Process Management
    ENABLES UNDERSTANDING OF:
    ├── Chapter 4: Process Scheduling
    │   ├── scheduler operates on task_struct (state, prio, policy)
    │   ├── runqueue contains TASK_RUNNING tasks
    │   └── context_switch() saves/restores per-thread state
    ├── Chapter 5: System Calls
    │   ├── syscalls execute in process context
    │   └── current macro is valid; can sleep
    ├── Chapter 7: Interrupts
    │   ├── interrupt context != process context
    │   └── current is valid but irrelevant in interrupt context
    ├── Chapter 9: Kernel Synchronization
    │   ├── protecting task list requires tasklist_lock
    │   └── per-process data (task_struct fields) needs locking
    ├── Chapter 12: Memory Management
    │   ├── mm_struct owned by task_struct
    │   ├── COW fault handling in mm/memory.c
    │   └── slab allocator used for task_struct
    └── Signals (Chapter 10 implicitly)
        ├── signal state in task_struct
        └── TASK_INTERRUPTIBLE wake-on-signal mechanism
```

### Cross-Subsystem Interactions

```
PROCESS MANAGEMENT interacts with:

Scheduler ────────────────── reads task_struct.state, prio, policy
                              writes task_struct.on_cpu, se (sched entity)

Memory Manager ───────────── mm_struct pointed to from task_struct
                              COW faults resolve in mm/memory.c
                              exit_mm() called from do_exit()

VFS / File System ───────────files, fs pointers in task_struct
                              exit_files(), exit_fs() in do_exit()

Signals ─────────────────── sighand, signal pointers in task_struct
                              TASK_INTERRUPTIBLE woken by signal delivery
                              exit_notify() sends SIGCHLD to parent

IPC (Semaphores) ────────── exit_sem() in do_exit()
                             TASK_UNINTERRUPTIBLE while waiting for semaphore

Namespaces / Containers ──── nsproxy pointer in task_struct
                              CLONE_NEWNS etc. create new namespaces
                              PID namespaces affect pid_t semantics

ptrace / Debugging ──────── __TASK_TRACED state
                             ptraced list in task_struct
                             exit_ptrace() in do_exit()

Timers ──────────────────── del_timer_sync() called in do_exit()

Accounting ────────────────  acct_update_integrals() in do_exit()
```

### Important Chains

```
PROCESS CREATION CHAIN:
user fork() → sys_clone() → do_fork() → copy_process()
    → dup_task_struct() → [slab] new task_struct
    → copy_mm() → [mm] COW page tables
    → alloc_pid() → [pid] new PID
    → wake_up_new_task() → [scheduler] add to runqueue

PROCESS TERMINATION CHAIN:
user exit() → sys_exit() → do_exit()
    → exit_mm() → [mm] release address space
    → exit_files() → [VFS] close files
    → exit_notify() → [signals] SIGCHLD to parent
    → EXIT_ZOMBIE → schedule() → never returns
    → [parent calls wait()] → release_task()
    → __unhash_process() → detach_pid() → remove from task list
    → put_task_struct() → [slab] free task_struct

FINDING CURRENT (x86):
%esp & ~8191 → thread_info* → thread_info->task → task_struct*
```

### Where This Chapter Sits in the Kernel Big Picture

```
KERNEL ARCHITECTURE LAYERS:

  Hardware (CPU, MMU, RAM, Devices)
         |
  Architecture Layer (arch/x86/)
         |
  Core Kernel Services
  ┌──────────────────────────────────────────────────────┐
  │  PROCESS MANAGEMENT (Chapter 3)  ◄─── YOU ARE HERE  │
  │  ├── task_struct (the anchor)                        │
  │  ├── fork/exec/exit primitives                       │
  │  └── thread model                                    │
  │              │                                       │
  │  SCHEDULER (Chapter 4) ── operates on tasks          │
  │  MEMORY MGMT (Ch 12) ──── mm_struct in task_struct   │
  │  VFS (Ch 13) ──────────── files in task_struct       │
  │  SIGNALS (Ch 10) ──────── sighand in task_struct     │
  │  SYSTEM CALLS (Ch 5) ──── execute as current task    │
  └──────────────────────────────────────────────────────┘
         |
  User Space (Applications, Libraries)
```

---

## 12. Final Retention Framework

### 5-Minute Review

Read only these items:
1. task_struct = process descriptor, slab-allocated, ~1.7 KB.
2. thread_info = at stack bottom, points back to task_struct.
3. current on x86 = mask stack pointer with -8192.
4. Five states: RUNNING, INTERRUPTIBLE, UNINTERRUPTIBLE (D), TRACED, STOPPED.
5. fork() = clone() → do_fork() → copy_process(). COW = lazy page copy.
6. Thread = process sharing resources via clone flags.
7. do_exit() = release resources + EXIT_ZOMBIE. release_task() = free descriptor.
8. Zombie = dead process awaiting parent's wait(). Orphans → init.

---

### 30-Minute Review

Work through these sections in order:
1. Re-read **Section 6.1** (task_struct deep dive) — focus on fields table and source orientation.
2. Re-read **Section 6.4** (COW deep dive) — trace through the mechanism step-by-step.
3. Re-read **Section 6.5** (copy_process() steps) — memorize the 8-step sequence.
4. Re-read **Section 6.7** (do_exit() and release_task()) — trace the two-phase cleanup.
5. Do all **Intermediate Flashcards** from memory, checking answers.
6. Re-read **Revision Notes Section 9** — the confusion table.

---

### 2-Hour Deep Review

1. Read the full **Chapter Summary (Section 2)** from start to end.
2. Draw the **Memory Map (Section 3)** from memory, then compare.
3. Work through all **Advanced Flashcards** and **Scenario-Based Flashcards**.
4. Read the **First-Principles Explanation (Section 5)** for all 5 concepts.
5. Read the **Kernel Developer Notes (Section 8)** — especially common mistakes.
6. Re-draw the **Knowledge Graph chains** (creation chain, termination chain, current chain).
7. Answer all **Interview Cheat Sheet (Section 7)** questions out loud.

---

### Source Code Exploration Tasks

These are specific, practical tasks to ground the theory in real kernel source:

**Task 1: Find and read copy_process()**
```bash
grep -n "copy_process" /path/to/linux/kernel/fork.c
# Read from dup_task_struct() call through the return statement
# Identify each of the 8 steps in the actual code
```

**Task 2: Read thread_info definition for your architecture**
```bash
cat arch/x86/include/asm/thread_info.h
# Find: struct thread_info definition
# Find: current_thread_info() inline function
# Trace: how current macro uses it (in include/asm-generic/current.h or arch-specific)
```

**Task 3: Trace process state changes**
```bash
grep -n "set_task_state\|set_current_state\|TASK_RUNNING\|TASK_INTERRUPTIBLE" \
  kernel/sched/core.c | head -50
# Understand when and where states are changed
```

**Task 4: Read do_exit() in full**
```bash
cat kernel/exit.c | grep -A 100 "^void do_exit"
# Map each line to the 9 steps described in this document
# Pay attention to the order: mm before files before signals before EXIT_ZOMBIE
```

**Task 5: Find find_new_reaper() and understand PID namespace interaction**
```bash
grep -n "find_new_reaper\|child_reaper\|init_pid_ns" kernel/exit.c
# Trace: what happens when pid_ns->child_reaper == father
# Trace: the panic() path for killing init
```

**Task 6: Observe clone flags in action**
```bash
# Write a test program:
#   - Use strace on a multithreaded program
#   - Compare clone() flags for thread creation vs. fork()
strace -e clone ./a.out 2>&1 | grep clone
# Note the CLONE_VM|CLONE_THREAD|CLONE_SIGHAND flags
```

**Task 7: Inspect a real task_struct**
```bash
# If you have a kernel debug environment (QEMU + gdb or crash):
crash> task <pid>          # dump task_struct
crash> ps                  # show all tasks with state
crash> foreach UN bt       # backtrace all D-state tasks
# Or via /proc:
cat /proc/self/status      # your own task info
cat /proc/1/status         # init task info
```

**Task 8: Study kthread implementation**
```bash
cat kernel/kthread.c
# Find: kthread_create_on_node()
# Find: kthread() function (the generic thread wrapper)
# Understand: why kthread_should_stop() works
```

---

## 13. What I Must Remember Forever

### Most Important Concepts

1. **task_struct is the kernel's process descriptor.** Everything about a process lives here. Slab-allocated. Part of the circular task list.

2. **thread_info lives at the bottom of the kernel stack** and provides the fast path from stack pointer to task_struct on x86. PPC uses a register instead.

3. **fork() = clone() → do_fork() → copy_process().** The real work is in copy_process(). COW means only page tables (not pages) are copied.

4. **In Linux, a thread is a process with shared resources.** clone() flags determine what is shared. No separate "thread" kernel concept exists.

5. **Five process states.** RUNNING means runnable-or-running. UNINTERRUPTIBLE (D) cannot be killed with SIGKILL.

6. **Two-phase termination:** do_exit() releases resources and creates a zombie. release_task() frees the descriptor after parent's wait().

7. **Zombie = dead process awaiting parent's wait().** Orphans reparented to init. init routinely reaps zombies.

---

### Most Interview-Relevant Facts

- fork() overhead = **page table duplication + new task_struct** (not page copies, thanks to COW).
- Default PID max = **32,768**.
- current on x86 = **mask stack pointer → thread_info → task_struct**.
- Kernel thread = **mm == NULL**.
- D-state = TASK_UNINTERRUPTIBLE = **cannot be killed**.
- Thread creation: `clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND, 0)`.
- do_exit() is in **kernel/exit.c**; do_fork() is in **kernel/fork.c**.

---

### Common Conceptual Traps

| Trap                                                    | Truth                                                          |
|---------------------------------------------------------|----------------------------------------------------------------|
| "fork() copies the parent's address space"              | fork() copies page tables; pages are COW-shared until written  |
| "TASK_RUNNING means the process is executing right now" | TASK_RUNNING means runnable (on runqueue OR on CPU)            |
| "Linux threads are lighter than Linux processes"        | A Linux thread IS a Linux process — same task_struct, same scheduler weight |
| "A D-state process is stuck in a deadlock"              | D-state = waiting for kernel resource; not necessarily deadlocked |
| "current is a global variable"                          | current is computed per-task from the kernel stack pointer     |
| "A zombie uses significant memory"                      | A zombie uses ~10-12 KB (stack + thread_info + task_struct); no address space |
| "PID is unique system-wide"                             | PID namespaces allow the same PID number in different namespaces |

---

### One-Liner Mental Hooks

- **task_struct** = "The kernel's employee record for every process."
- **thread_info** = "The sticky note at the bottom of the stack pointing to the full record."
- **current** = "The macro that reads the sticky note."
- **COW** = "Lazy photocopier: copy only when someone writes."
- **clone()** = "One system call to rule fork, vfork, and threads."
- **TASK_UNINTERRUPTIBLE** = "Do Not Disturb — even SIGKILL won't wake me."
- **Zombie** = "Death certificate waiting to be filed by the parent."
- **init** = "The estate executor for all orphaned processes."
- **Kernel thread** = "A ghost with a job but no home (address space)."
- **vfork()** = "The historical hack that's still alive because nobody yanked it."

---

*End of Chapter 3 Study Notes — Process Management*
*Source: Linux Kernel Development (Robert Love), Chapter 3*
*Generated for high-retention kernel engineering study*
