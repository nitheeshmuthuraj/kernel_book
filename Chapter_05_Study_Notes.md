# Chapter 5: System Calls — Complete Study Notes

> Book: Linux Kernel Development (Robert Love)
> Chapter: 5 — System Calls
> Engineer Level: Kernel developer / systems interview preparation
> Date: 2026-06-24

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
+-------------------------+---------------------------------------------------------------+
| Field                   | Value                                                         |
+-------------------------+---------------------------------------------------------------+
| Chapter Name            | System Calls                                                  |
| Primary Subsystem/Theme | User-kernel boundary; system call interface; ABI              |
| Why This Chapter Matters| Foundation of all user-space→kernel communication; every     |
|                         | I/O, process, memory op goes through this layer              |
+-------------------------+---------------------------------------------------------------+
```

### Top 10 Kernel Terms

| # | Term | One-Line Meaning |
|---|------|-----------------|
| 1 | Syscall / System Call | Controlled entry point from user-space into the kernel |
| 2 | Syscall Number | Integer ID assigned permanently to each syscall |
| 3 | sys_call_table | Kernel array mapping syscall numbers to handler functions |
| 4 | system_call() | Architecture-specific assembly entry point / dispatcher |
| 5 | asmlinkage | Compiler directive: "find all args on the stack, not in regs" |
| 6 | SYSCALL_DEFINE[N] | Macro family that declares a syscall with N parameters |
| 7 | copy_to_user() / copy_from_user() | Safe memory transfer across the user/kernel boundary |
| 8 | capable() | Check whether caller holds a POSIX capability |
| 9 | Process context | Execution mode inside the kernel that can sleep/preempt |
| 10 | sysenter / int $0x80 | x86 mechanisms for issuing a software trap into the kernel |

### Top APIs / Structs / Files

| Category | Item |
|----------|------|
| Key Macros | `SYSCALL_DEFINE0..6`, `_syscall0..6`, `__NR_*` |
| Key Functions | `sys_getpid()`, `copy_to_user()`, `copy_from_user()`, `capable()`, `sys_ni_syscall()` |
| Key Files | `arch/x86/kernel/entry_64.S`, `arch/i386/kernel/syscall_64.c`, `kernel/sys.c`, `<asm/unistd.h>`, `<linux/capability.h>` |
| Key Struct | `task_struct` (current pointer inside syscall) |

### Prerequisites

- Chapter 3 (Process Management): process context, `current`, `task_struct`
- Basic x86 register conventions (eax, ebx, ecx, edx, esi, edi)
- Virtual memory fundamentals (user vs. kernel address space)
- Concept of privilege rings / CPU modes

### Most Interview-Relevant Topics

1. How does a system call transition from user-space to kernel-space?
2. What is `asmlinkage` and why is it required?
3. How are syscall arguments passed on x86-32 vs x86-64?
4. Why can syscall numbers never be reused or removed?
5. What do `copy_to_user` / `copy_from_user` do and why must you use them?
6. What is the difference between an API and a system call?
7. What are the alternatives to adding a new system call?
8. Why is `ioctl()` considered bad design?

---

## 2. Chapter Summary

### 2.1 The Role of System Calls

**What:** System calls are the controlled, official interface between user-space processes and the Linux kernel. They are the only legal, non-exception path from user-space into kernel code.

**Why:** Without a controlled boundary, user processes could read/write arbitrary kernel memory, subvert hardware, or corrupt other processes' state. System calls provide three essential services:
1. **Hardware abstraction** — applications deal with logical files, not disk sectors or DMA registers.
2. **Security arbitration** — the kernel checks permissions, capabilities, and validity before acting.
3. **Virtualization enablement** — the kernel can enforce per-process views (virtual memory, PID namespaces) because all resource access is funneled through it.

**Where used:** Every I/O operation, process creation, signal delivery, socket operation, and memory allocation ultimately invokes one or more system calls.

**What breaks if misunderstood:** Bypassing syscall validation (e.g., blindly following a user pointer) leads to privilege escalation or kernel panics. Changing a syscall's interface after it is released breaks binary compatibility with all user-space binaries.

**Interview angle:** "Walk me through what happens from `read()` in a C program to the kernel reading data from disk."

---

### 2.2 APIs, POSIX, and the C Library

**What:** An API (Application Programming Interface) is the programming contract seen by the developer. POSIX is a family of IEEE standards that defines a portable Unix-like API. The C library (glibc on Linux) sits between application code and raw system calls; it wraps syscalls in convenient, standard library functions.

**Why:** The API layer decouples application code from the kernel's internal implementation. A single `printf()` call may invoke `write()` which invokes the `write` syscall—three layers, each with independent versioning and portability.

**Key insight:** Kernel cares only about system calls. Glibc cares only about the C standard and POSIX. Applications care only about the API. These layers are intentionally independent.

**Common confusion:** One POSIX API call can map to zero, one, or multiple system calls. `printf()` eventually calls `write()` but does lots of buffering in user-space first.

**Interview angle:** "What is the difference between a POSIX API function and a system call?"

---

### 2.3 Syscall Numbers

**What:** Every system call is assigned a unique, permanent integer identifier—its syscall number. On x86-32, ~335 numbers are defined. Each architecture has its own numbering.

**Why immutable:** Once a syscall number ships in a stable kernel, user-space binaries compiled against that number are in circulation forever. Reusing a number or removing a syscall would silently redirect old binaries to the wrong handler. The stub `sys_ni_syscall()` returns `-ENOSYS` to fill gaps.

**Where stored:** `sys_call_table[]` array, indexed by syscall number. On x86-64: `arch/i386/kernel/syscall_64.c`.

**What breaks:** If a syscall number changes, all compiled programs calling that syscall—without relinking—invoke the wrong function.

**Interview angle:** "Why can't you reuse a syscall number?"

---

### 2.4 The System Call Handler (`system_call()`)

**What:** The low-level kernel entry function, written in architecture-specific assembly (`entry_64.S` on x86-64). It is triggered by:
- `int $0x80` — software interrupt, the classic x86 mechanism (interrupt vector 128)
- `sysenter` / `syscall` instruction — faster, dedicated trap instructions added to modern x86 processors

**Flow:**
```
user-space                kernel-space
----------                ------------
int $0x80  ---------->   CPU privilege switch
                          CPU calls exception vector 128 handler
                          -> system_call() [entry_64.S]
                              1. Save registers
                              2. Validate syscall number (compare to NR_syscalls)
                              3. Index sys_call_table[eax]
                              4. Call sys_foo()
                              5. Restore registers
                              6. Return to user-space (iret / sysexit)
```

**Why assembly?** The handler must precisely control register state, save/restore context, and execute the privilege transition—things that cannot be expressed reliably in C.

**Interview angle:** "What instruction does a user-space program execute to invoke a system call on x86?"

---

### 2.5 Parameter Passing

**What:** On x86-32, the first five arguments go in `ebx`, `ecx`, `edx`, `esi`, `edi`. If more than five arguments, a single register points to a user-space struct with all args. Return value goes in `eax`. On x86-64, the convention differs (uses `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`).

**Why registers?** Registers are the fastest way to pass small values across a privilege transition. The stack would require extra memory accesses.

**asmlinkage:** Tells GCC to pass all function arguments via the stack (not registers). This is the ABI contract between the assembly system_call() stub and the C-level `sys_*` function. Without it, the compiler might pass arguments in registers, but the assembly stub already saved them to the stack—mismatch = wrong arguments.

**Interview angle:** "What is `asmlinkage` and why does every syscall need it?"

---

### 2.6 Implementing a System Call

**Steps to write one:**
1. Pick exactly one purpose. Multiplexing (doing different things based on a flag) is discouraged. `ioctl()` is the anti-pattern.
2. Define a clean, minimal interface with forward-compatible flag arguments if needed.
3. Use `SYSCALL_DEFINE[N]` macro with appropriate parameter count.
4. Validate all parameters rigorously—especially user pointers.
5. Use `copy_from_user()` / `copy_to_user()` for all user-space memory accesses.
6. Check capabilities with `capable()` if privilege is required.

**Steps to register it:**
1. Append `sys_foo` to the architecture's `sys_call_table` in `entry.S`.
2. Add `#define __NR_foo <number>` to `<asm/unistd.h>`.
3. Compile the function into the kernel image (not as a module)—put it in `kernel/sys.c` or the most relevant file.

**What breaks if misunderstood:** Missing parameter validation allows user-space to read/write arbitrary kernel memory. Missing capability check allows unprivileged processes to perform privileged operations.

**Interview angle:** "Walk me through adding a new system call to the Linux kernel."

---

### 2.7 Parameter Validation — copy_to/from_user and capable()

**What:**
- `copy_from_user(dst_kernel, src_user, n)` — copies `n` bytes from user address `src_user` into kernel buffer `dst_kernel`.
- `copy_to_user(dst_user, src_kernel, n)` — copies `n` bytes from kernel buffer `src_kernel` to user address `dst_user`.
- Both return the number of bytes **not** copied (0 = success).
- Both **can sleep** (page fault may occur if user page is swapped out).
- `capable(CAP_xxx)` — checks if the calling process holds a given capability.

**Why can't you just use memcpy?**
- `memcpy` does not validate that the address is in user-space.
- `memcpy` does not check that the process has read/write permission on those pages.
- `copy_*_user` performs these checks and handles page faults safely.

**Three required pointer checks (conceptually):**
1. Pointer is in user-space (not kernel-space).
2. Pointer is in the process's own address space (not another process's).
3. Memory protection bits allow the required access (readable/writable/executable).

**Interview angle:** "Why can't a kernel function just dereference a user pointer directly?"

---

### 2.8 System Call Context (Process Context)

**What:** When a system call executes, the kernel runs in process context. `current` points to the `task_struct` of the process that made the call.

**Implications:**
- The kernel **can sleep** in process context (e.g., waiting for a page fault or disk I/O).
- The kernel is **fully preemptible** — another process can preempt the current one even mid-syscall.
- Therefore system calls must be **reentrant**: multiple processes can be in the same syscall simultaneously on different CPUs (SMP) or preemption paths.
- When the syscall returns, `system_call()` restores registers and returns to user-space.

**Contrast with interrupt context:** Interrupt handlers cannot sleep, cannot call scheduling functions, and run outside of any specific process context.

**Interview angle:** "Can a system call sleep? Can an interrupt handler sleep? Why?"

---

### 2.9 Why Not to Implement a System Call

**Pros of a new syscall:** Simple to implement, fast performance.

**Cons:**
- Needs an officially assigned number (bureaucratic overhead).
- Interface is permanent — cannot change without breaking ABI.
- Must be added per-architecture.
- Not scriptable, not accessible from shell or /proc.
- Hard to maintain out-of-tree.
- Overkill for simple data exchange.

**Alternatives:**
- Virtual file in `/proc` or `sysfs` — scriptable, no syscall number needed.
- `ioctl()` on a device node — for hardware-specific control.
- File descriptor abstraction — semaphores, event fds.
- Netlink sockets — for complex kernel↔user communication (networking config).

**Interview angle:** "When should you NOT add a new system call? What are the alternatives?"

---

## 3. Memory Map

```
CHAPTER 5: SYSTEM CALLS
├── WHY SYSCALLS EXIST
│   ├── Hardware abstraction
│   ├── Security & stability (kernel as arbiter)
│   └── Virtualization enablement (virtual memory, multitasking)
│
├── LAYERED ARCHITECTURE
│   ├── Application
│   │   └── calls POSIX API (open, read, write...)
│   ├── C Library (glibc)
│   │   ├── Wraps syscalls
│   │   ├── Provides POSIX API
│   │   └── Handles errno
│   └── Kernel
│       ├── sys_call_table[] (array of function pointers)
│       └── sys_*() implementations
│
├── SYSCALL INVOCATION MECHANISM (x86)
│   ├── int $0x80        [classic, interrupt vector 128]
│   ├── sysenter         [faster, dedicated instruction]
│   └── syscall          [x86-64 variant]
│       └── All trigger system_call() in entry_64.S
│
├── SYSCALL NUMBERING
│   ├── Each call has a unique immutable integer ID
│   ├── Stored in sys_call_table[]
│   ├── Defined as __NR_* in <asm/unistd.h>
│   └── sys_ni_syscall() fills removed/unused slots → -ENOSYS
│
├── PARAMETER PASSING (x86-32)
│   ├── Syscall number → eax
│   ├── Args 1-5 → ebx, ecx, edx, esi, edi
│   ├── >5 args → single register = pointer to user-space struct
│   └── Return value → eax
│
├── SYSCALL HANDLER FLOW
│   ├── 1. User sets eax = syscall number, args in regs
│   ├── 2. Executes int $0x80 / sysenter
│   ├── 3. CPU switches to ring 0 (kernel mode)
│   ├── 4. system_call() validates number vs NR_syscalls
│   ├── 5. Dispatches: call *sys_call_table(,%rax,8)
│   ├── 6. sys_*() executes (in process context)
│   └── 7. Returns to user-space via iret/sysexit
│
├── IMPLEMENTING A SYSCALL
│   ├── Design: single purpose, minimal args, forward-compatible flags
│   ├── Declare: SYSCALL_DEFINE[N](name, type, param, ...)
│   ├── Validate: ALL parameters (especially pointers)
│   │   ├── copy_from_user() for reading user data
│   │   ├── copy_to_user() for writing user data
│   │   └── capable() for privilege checks
│   └── Register:
│       ├── Add to sys_call_table (entry.S)
│       ├── Add __NR_foo to <asm/unistd.h>
│       └── Compile into kernel image
│
├── PROCESS CONTEXT IMPLICATIONS
│   ├── current pointer is valid
│   ├── Can sleep (vs interrupt context which cannot)
│   ├── Fully preemptible → must be reentrant
│   └── SMP safety → synchronization required
│
└── ALTERNATIVES TO NEW SYSCALLS
    ├── /proc or sysfs virtual files
    ├── ioctl() on device node
    ├── File descriptor abstraction
    └── Netlink sockets
```

---

## 4. Mental Models

### 4.1 System Calls as a Bank Teller Window

**Analogy:** The kernel is a bank vault. User-space processes are customers. System calls are the teller windows — the only legitimate way to request a transaction.

- The customer (process) cannot walk into the vault directly (cannot access kernel memory).
- The customer fills out a slip (sets registers: syscall number + args) and hands it to the teller.
- The teller (system_call()) validates the request and identity, then performs the vault operation.
- The teller returns the result (eax) or an error code.

**Where analogy helps:** Understanding why direct kernel access is forbidden; why every call must go through validation.

**Where it breaks down:** A real bank teller doesn't run in the customer's identity context. In the kernel, `current` IS the process — the teller executes in the context of whoever made the request.

**Interaction with other subsystems:** The teller (syscall) may call other bank departments: filesystem, memory allocator, scheduler, device drivers.

---

### 4.2 The Syscall Table as a Phone Switchboard

**Analogy:** `sys_call_table` is an old telephone switchboard. The syscall number is a phone extension. When you dial extension 3 (sys_read), the operator connects you to that department.

**Where analogy helps:** Understanding dispatch — one entry point, many destinations.

**Where it breaks down:** The switchboard is fixed at compile time (static table). You cannot dynamically add extensions at runtime (module-based syscalls are discouraged for ABI reasons).

**Interaction:** `NR_syscalls` is the total number of extensions. Dialing a nonexistent extension → `sys_ni_syscall()` → `-ENOSYS`.

---

### 4.3 copy_from/to_user as a Border Crossing

**Analogy:** The user-space/kernel-space boundary is a national border. `copy_from_user` and `copy_to_user` are customs officers — they inspect every piece of data crossing the border, verify paperwork (pointer validity, access permissions), and handle customs delays (page faults = truck waiting for clearance).

**Where analogy helps:** Understanding why you can't just `memcpy` across the boundary; understanding that the operation can "block" (page fault = waiting at customs).

**Where it breaks down:** A customs officer has its own identity; `copy_from_user` runs in the kernel's context while crossing "back" to inspect user data.

---

### 4.4 Process Context vs Interrupt Context as Day Shift vs Night Crew

**Analogy:** Process context is the day-shift worker—can take breaks (sleep), can work at a regular pace, can be replaced by another worker mid-task (preemption). Interrupt context is the emergency response team—no breaks allowed, must finish fast, can't wait for anything.

**Where analogy helps:** Immediately grasping why syscalls can sleep but interrupt handlers cannot.

**Where it breaks down:** Both run in the same CPU/memory space — they share resources and must coordinate via locking.

---

### 4.5 asmlinkage as a Calling Convention Contract

**Analogy:** `asmlinkage` is like a language-specific business card that says "speak to me only in formal written letters (on the stack), not verbal phone calls (registers)." The assembly stub has already written the arguments down on paper (the stack); `asmlinkage` tells the C compiler to read them from there, not go looking for them in registers.

**Where analogy helps:** Understand ABI mismatch bugs.

**Where it breaks down:** Modern compilers and new syscall ABIs (`syscall` instruction on x86-64) use a different convention, so the exact mechanism is architecture-specific.

---

## 5. First-Principles Explanation

### 5.1 Why System Calls Must Exist

**Problem without syscalls:** If user code could directly call kernel functions or access kernel memory:
- A buggy or malicious process could overwrite kernel data structures.
- Process A could read process B's memory.
- Any process could reprogram hardware.
- No isolation, no security, no stability.

**Constraint that forced this design:** CPUs implement privilege rings. x86 has ring 0 (kernel) and ring 3 (user). Code in ring 3 cannot execute privileged instructions or access kernel virtual addresses. The only way to legitimately enter ring 0 is through a controlled gate: a trap/interrupt/exception.

**Without system calls:** The OS would have to trust all programs completely, or it would have to sandbox them in a more expensive way (full virtualization for every process). Neither is practical for a general-purpose OS.

**Trade-off:** System calls add latency (context switch + privilege change + validation). This is intentional — security costs something. Linux minimizes this cost with fast context switches and the `sysenter`/`syscall` instructions.

---

### 5.2 Why Syscall Numbers Are Immutable

**Problem:** Syscall numbers are embedded into compiled binaries as raw integers (via `__NR_*` constants). There is no runtime name lookup — the binary says "execute syscall number 3" and the kernel executes whatever is at index 3 of `sys_call_table`.

**Constraint:** Once a number is published in a released kernel, billions of compiled binaries may contain that number. Changing the mapping silently redirects those binaries to a different function.

**Alternative considered:** Name-based dispatch (pass a string). Rejected because strings are variable-length, require copying from user-space, and would be significantly slower and more complex.

**Design consequence:** `sys_ni_syscall()` exists to preserve index stability when syscalls are removed. The index is never reused.

---

### 5.3 Why copy_to/from_user Must Be Used

**Problem:** The kernel executes at ring 0, where every address is technically accessible. If kernel code dereferences a user-supplied pointer directly:
1. The address might be in kernel space → reads kernel secrets.
2. The address might belong to another process → information leak.
3. The address might be unmapped → kernel oops/panic (no fault handler would catch it safely).
4. The address might be swapped out → page fault in dangerous context.

**Constraint:** The kernel must remain stable even when user-space is adversarial.

**Solution:** `copy_from_user` / `copy_to_user`:
1. Verify the range is within user-space (`access_ok()`).
2. Execute the copy with fault-tolerance: if a page fault occurs, it is caught and the copy returns an error rather than crashing the kernel.
3. They can sleep (to allow the page fault handler to bring in swapped pages).

**Performance:** There is overhead. For small copies, optimized inline versions exist. The alternative (crashing or security holes) is far worse.

---

### 5.4 Why Process Context Can Sleep but Interrupt Context Cannot

**Constraint:** Sleeping requires suspending the current execution context and scheduling another. Sleeping calls `schedule()`, which saves the current context (registers, stack pointer) and switches to another task.

In process context, there IS a task (`current`) to save and resume. The kernel stack belongs to that task.

In interrupt context, there is NO associated task — the interrupt happened while any random process was running. If the interrupt handler called `schedule()`, what would be saved? What would be restored? The interrupt stack is temporary and shared. Scheduling from interrupt context would corrupt the interrupted task's state.

**Trade-off:** This means interrupt handlers must be short, non-blocking, and fast. Complex work must be deferred to process context (via work queues, kernel threads, or tasklets/softirqs with restrictions).

---

### 5.5 Why Multiplexing Syscalls is Bad Design

**The ioctl() problem:** `ioctl(fd, cmd, arg)` is a single syscall that does thousands of completely unrelated things based on `cmd`. Different device drivers define their own `cmd` values, with no central registry.

**Problems this causes:**
- Impossible to audit or analyze without knowing the device.
- Error semantics vary wildly.
- No type safety.
- Namespace collisions across drivers.
- Hard to write stable wrappers or bindings in other languages.

**Correct design:** One syscall = one well-defined purpose. Use flags only for additive extensions (not for multiplexing into completely different operations).

---

## 6. Deep Dive by Major Concept

### 6.1 System Call Invocation Mechanism

**A. What it is:**
The hardware mechanism by which user-space triggers a privilege transition into the kernel. On x86: `int $0x80` (interrupt 128) or `sysenter`/`syscall` instructions.

**B. Why it exists:**
The CPU enforces privilege rings. The only way to legitimately cross from ring 3 to ring 0 is through a hardware gate. Software interrupts and the dedicated sysenter/syscall instructions are the gates for system calls.

**C. Core Mechanism (step-by-step):**
```
1. User sets EAX = syscall number
2. User sets EBX, ECX, EDX, ESI, EDI = arguments (x86-32)
3. User executes: int $0x80  (or sysenter/syscall)
4. CPU:
   a. Saves EFLAGS, CS, EIP to kernel stack
   b. Loads kernel stack pointer (from TSS)
   c. Switches to ring 0
   d. Jumps to interrupt vector 128 handler
5. system_call() [entry_64.S]:
   a. SAVE_ALL — saves all registers onto kernel stack
   b. Validates: if (EAX >= NR_syscalls) goto bad_syscall
   c. Calls: sys_call_table[EAX]()
6. sys_*() executes in process context
7. Return path:
   a. Return value placed in EAX
   b. RESTORE_ALL — restores registers
   c. iret (or sysexit/sysretq) — returns to ring 3
8. C library checks EAX; if negative, sets errno = -EAX, returns -1
```

**D. Important APIs/Macros:**
- `int $0x80` — software interrupt on x86-32/64 compat mode
- `sysenter` / `syscall` — fast system call instruction (x86-32/64 respectively)
- `NR_syscalls` — compile-time count of all syscalls
- `SAVE_ALL` / `RESTORE_ALL` — assembly macros in entry.S

**E. Source Code Orientation:**
- `arch/x86/kernel/entry_64.S` — `system_call` label; main syscall entry point
- `arch/x86/kernel/entry_32.S` — 32-bit variant
- `arch/i386/kernel/syscall_64.c` (historically; modern: `arch/x86/entry/syscall_64.c`)

**F. Runtime behavior:**
Every system call goes through this path. On a heavily loaded system, this path is executed millions of times per second. The sysenter/syscall path is ~20-30% faster than int $0x80 due to eliminated IDT lookup.

**G. Debugging view:**
```bash
strace -c ./myprog          # count syscalls and time spent
strace ./myprog             # trace each syscall with args and retval
perf stat -e syscalls:sys_enter_read ./myprog   # count specific syscall
```

**H. Interview lens:**
"Explain the entire path from `read()` in user C code to the kernel executing `sys_read()`."

**I. Memory hook:**
`int $0x80` = "ring the doorbell at door #128; leave your name (syscall number) and requests (args) on the doorstep (registers); door opens into kernel."

---

### 6.2 SYSCALL_DEFINE[N] Macro

**A. What it is:**
A family of macros (`SYSCALL_DEFINE0` through `SYSCALL_DEFINE6`) used to declare system call implementation functions. They handle the `asmlinkage`, naming convention (`sys_*`), and type-safe argument declaration.

**B. Why it exists:**
Eliminates boilerplate, enforces naming convention (`sys_foo` for syscall `foo`), and provides a single point for adding tracing/auditing (via `__MAP` and `__SYSCALL_DEFINEx`). Also supports syscall auditing infrastructure.

**C. Core mechanism:**
```c
SYSCALL_DEFINE0(getpid)
// Expands to:
asmlinkage long sys_getpid(void)

SYSCALL_DEFINE3(silly_copy,
    unsigned long *, src,
    unsigned long *, dst,
    unsigned long, len)
// Expands to:
asmlinkage long sys_silly_copy(unsigned long *src,
                               unsigned long *dst,
                               unsigned long len)
```
The `0` in `SYSCALL_DEFINE0` is the argument count. Maximum supported is 6.

**D. Important fields/params:**
- First argument to macro: syscall base name (without `sys_` prefix)
- Subsequent args: alternating type and name pairs
- Return type is always `long` (for 32/64-bit ABI compatibility)
- `asmlinkage` is automatically applied

**E. Source:**
- Macro defined in: `include/linux/syscalls.h`

**F. Runtime behavior:**
At runtime, the generated `sys_foo` function is placed in the `sys_call_table` and called directly via the dispatch in `system_call()`.

**G. Debugging:**
```bash
grep -r "SYSCALL_DEFINE" kernel/sys.c     # find syscall implementations
grep "sys_getpid" System.map              # verify symbol exists in kernel
```

**H. Interview lens:**
"What does `SYSCALL_DEFINE0(getpid)` expand to?"
Answer: `asmlinkage long sys_getpid(void)`

**I. Memory hook:**
The number in `SYSCALL_DEFINE[N]` = number of arguments. Max 6. Always returns `long`. Prefix becomes `sys_`.

---

### 6.3 sys_call_table

**A. What it is:**
A static array of function pointers, indexed by syscall number. `sys_call_table[N]` points to the kernel function implementing syscall N.

**B. Why it exists:**
O(1) dispatch. Given a number, jump directly to the implementation without any search or string comparison.

**C. Core mechanism:**
```c
// Dispatch in system_call():
call *sys_call_table(,%rax,8)
// On x86-64: rax * 8 = byte offset (each pointer is 8 bytes)
// On x86-32: eax * 4 = byte offset (each pointer is 4 bytes)
```

**D. Important details:**
- Architecture-specific, defined per-arch
- On x86-64: `arch/x86/entry/syscalls/syscall_64.tbl` + generated code
- Unused/removed entries filled with `sys_ni_syscall` pointer
- Cannot be modified at runtime by modules (enforced by kernel config in hardened kernels)

**E. Source:**
- `arch/x86/entry/syscall_64.c` (generated from `syscall_64.tbl`)
- `arch/x86/entry/syscalls/syscall_64.tbl` — the human-editable table

**F. Runtime:**
The table is read-only in hardened kernels (`CONFIG_STRICT_KERNEL_RWX`). Writing to it from a rootkit or module would trigger a kernel page fault.

**G. Debugging:**
```bash
cat /proc/kallsyms | grep sys_call_table  # find address
sudo bpftrace -e 'kprobe:sys_read { printf("read called\n"); }'
```

**H. Interview lens:**
"What happens if you call a syscall number that doesn't exist?"
Answer: `sys_ni_syscall()` is invoked, returns `-ENOSYS`.

**I. Memory hook:**
Think of it as: `void (*table[NR_syscalls])(void) = { sys_restart_syscall, sys_exit, sys_fork, sys_read, ... };`

---

### 6.4 copy_to_user / copy_from_user

**A. What it is:**
Safe memory copy functions that operate across the user/kernel boundary. They perform address validation and handle page faults gracefully.

**B. Why it exists:**
Direct pointer dereference of user addresses from kernel space is unsafe (see section 5.3). These functions provide the only safe and correct way to exchange data with user-space.

**C. Core mechanism:**
```
copy_from_user(kernel_dst, user_src, count):
  1. access_ok(VERIFY_READ, user_src, count)
     - checks: user_src + count does not overflow
     - checks: user_src + count <= TASK_SIZE (highest user address)
  2. Attempt the copy with fault recovery:
     - If user page is present: straight copy
     - If user page is swapped: sleep until page fault handler brings it in
     - If access is truly invalid: return number of bytes NOT copied
  3. Return 0 on success, bytes_not_copied on failure

copy_to_user(user_dst, kernel_src, count):
  - Same as above but writes to user-space
```

**D. Important APIs:**
```c
// Prototype:
unsigned long copy_from_user(void *to, const void __user *from, unsigned long n);
unsigned long copy_to_user(void __user *to, const void *from, unsigned long n);

// Return: 0 = success; >0 = bytes NOT copied (partial failure → return -EFAULT)

// Optimized variants for scalar values:
put_user(x, ptr)     // write one value to user-space
get_user(x, ptr)     // read one value from user-space

// Force versions (for known-safe pointers):
__copy_from_user()   // no access_ok check; only use in special cases
```

**Pitfalls:**
- Never use `memcpy()` with user pointers.
- Check return value — do not assume success.
- Both functions **can sleep** — do not call while holding a spinlock.
- `__user` annotation (sparse checker) marks user-space pointers; compiler does not enforce it.

**E. Source:**
- `arch/x86/lib/usercopy_64.c`
- `include/linux/uaccess.h`
- `arch/x86/include/asm/uaccess.h`

**F. Runtime behavior:**
On a page fault during copy, the kernel's exception table is consulted — the fault handler looks up a "fixup" address and jumps to it, allowing the copy to abort gracefully instead of panicking.

**G. Debugging:**
```bash
# sparse static analysis detects __user annotation violations:
make C=1 kernel/sys.o
# KASAN can detect out-of-bounds even through copy functions
# strace shows byte counts passed to/from user-space
```

**H. Interview lens:**
"What happens if `copy_from_user` encounters a swapped-out page?"
Answer: The function sleeps — the page fault handler brings the page in from swap, then the copy resumes. This is why it cannot be called from atomic/interrupt context.

**I. Memory hook:**
`copy_FROM_user` = FROM user → into kernel. `copy_TO_user` = TO user ← from kernel. Return value is bytes REMAINING (0 = success, non-zero = fail → return -EFAULT).

---

### 6.5 capable() and Capabilities

**A. What it is:**
A function that checks whether the calling process holds a given POSIX capability. Returns nonzero if the process has the capability.

**B. Why it exists:**
Replaces the crude binary root/non-root check (`suser()`). POSIX capabilities divide superuser privileges into fine-grained units. A process can hold individual capabilities without being fully root.

**C. Core mechanism:**
```c
if (!capable(CAP_SYS_REBOOT))
    return -EPERM;
// Process must hold CAP_SYS_REBOOT to continue

if (!capable(CAP_SYS_NICE))
    return -EPERM;
// Must hold CAP_SYS_NICE to modify other processes' nice values
```

**D. Important capabilities:**
```
CAP_SYS_ADMIN     - catch-all administrative capability
CAP_SYS_REBOOT    - can reboot/halt/power-off
CAP_SYS_NICE      - can raise process priority / change scheduling policy
CAP_SYS_BOOT      - can reboot (note: book uses CAP_SYS_BOOT; standard is CAP_SYS_REBOOT)
CAP_NET_ADMIN     - network administration
CAP_DAC_OVERRIDE  - bypass file permission checks
CAP_KILL          - send signals to arbitrary processes
```
Full list: `include/uapi/linux/capability.h`

**E. Source:**
- `include/linux/capability.h` — capability definitions
- `kernel/capability.c` — `capable()` implementation
- `security/commoncap.c` — LSM hooks for capability checks

**F. Runtime:**
Capabilities are stored in the `cred` structure of `task_struct`. Checked at runtime on every privileged operation.

**G. Debugging:**
```bash
capsh --print             # show current process capabilities
getpcaps <pid>            # get capabilities of a process
/proc/<pid>/status        # shows CapInh, CapPrm, CapEff bitmasks
```

**H. Interview lens:**
"What replaced `suser()` for checking root privilege in Linux, and why is it better?"
Answer: `capable()` with POSIX capabilities. It allows fine-grained privilege rather than all-or-nothing root.

**I. Memory hook:**
`capable()` = "does this process have a capability badge for this specific action?" — like checking if an employee badge allows access to a specific room, not just "are they the CEO?"

---

### 6.6 Process Context and Reentrancy

**A. What it is:**
Process context is the execution environment within the kernel where `current` is valid, sleeping is allowed, and preemption is enabled. Reentrancy means the syscall function can be safely called simultaneously by multiple threads/processes.

**B. Why it exists:**
On SMP systems, multiple CPUs can execute the same syscall concurrently for different processes. On a uniprocessor preemptible kernel, the same syscall can be preempted and re-entered. If the function has global mutable state not protected by locks, corruption occurs.

**C. Core mechanism:**
```
CPU 0:  Process A calls sys_read() ------------> blocked on disk I/O
CPU 1:  Process B calls sys_read() ------------> executing simultaneously

Both call the same function. If sys_read() modifies a global variable
without locking, CPU 0 and CPU 1 corrupt each other's state.

Solution: per-process state (stack variables, task_struct fields),
or kernel locks (spinlocks, mutexes) for shared global state.
```

**D. Implications:**
- Never use global/static variables in syscalls without locking.
- Prefer stack-allocated local state.
- `current` is safe — it is per-CPU (points to the task running on the current CPU).
- The kernel stack is per-process — safe for local variables.

**E. Source:**
Chapter 9 (Kernel Synchronization) covers the full locking story.

**F. Runtime:**
`preempt_count` tracks whether preemption is enabled. In process context, `preempt_count == 0` means preemption is on. Spinlocks increment it to disable preemption.

**G. Debugging:**
```bash
# Detect reentrancy bugs with:
CONFIG_DEBUG_SPINLOCK
CONFIG_LOCKDEP          # lock dependency validator
```

**H. Interview lens:**
"Why must system calls be reentrant?"
Answer: On SMP systems, multiple CPUs can execute the same syscall simultaneously for different processes. On preemptible kernels, a process can be preempted mid-syscall and a new process scheduled on the same CPU.

**I. Memory hook:**
Syscall = "any process can call it at any time, possibly simultaneously." No static/global state without locks. Kernel stack + `current` are your safe spaces.

---

## 7. Interview Cheat Sheet

### Beginner Level

---

**Q: What is a system call?**

30-second answer: A system call is the controlled interface through which user-space processes request services from the kernel. It involves a privilege transition from ring 3 (user) to ring 0 (kernel), execution of a specific kernel function, and return of a result to user-space.

2-minute answer: Applications run in an unprivileged CPU mode and cannot directly access hardware or kernel memory. System calls are the kernel-defined gates that let applications request privileged operations — reading a file, creating a process, sending a network packet. On x86, the user program places a syscall number in the `eax` register and executes `int $0x80` or the `syscall` instruction. The CPU switches to ring 0, jumps to `system_call()` in the kernel, which validates the number and dispatches to the correct `sys_*()` function. The result is returned in `eax`. Linux has ~335 system calls on x86.

**Trap:** Don't confuse system calls with library functions. `printf()` is a library function; `write()` is the system call it eventually invokes.

---

**Q: What is errno?**

30-second answer: A thread-local global variable in user-space where the C library stores error codes when a system call returns an error. The kernel returns a negative value (e.g., `-ENOENT`); the C library negates it and writes it to `errno`, then returns -1.

**Trap:** `errno` is set by the C library, not the kernel. The kernel just returns a negative `long`.

---

**Q: What is the difference between a system call and a library function?**

Answer: A system call is a kernel service — it requires a privilege transition. A library function runs in user-space and may or may not invoke a system call. `malloc()` may call `brk()` or `mmap()` (syscalls) internally. `strlen()` involves no syscall at all. `printf()` involves `write()` eventually.

---

### Intermediate Level

---

**Q: What is `asmlinkage` and why is it needed?**

30-second answer: `asmlinkage` is a GCC attribute (actually a `#define` of `__attribute__((regparm(0)))` on some archs or a calling convention annotation) that tells the compiler to retrieve all function arguments from the stack, not from registers. This is necessary because the assembly syscall entry stub pushes arguments onto the stack before calling the C `sys_*` function.

2-minute answer: When `system_call()` is invoked (in assembly), it saves all user registers to the kernel stack (`SAVE_ALL`). The arguments for the syscall are in those saved registers. The assembly then calls the C `sys_*` function. For the C function to find its arguments, they must be on the stack in the standard C calling convention layout. `asmlinkage` ensures the C compiler doesn't look in registers (where the ABI would normally place args) but on the stack where the assembly put them.

**Follow-up:** "What happens without asmlinkage?" The compiler might look for args in registers, but the assembly stub put them on the stack → the function reads garbage.

---

**Q: How are system call arguments passed on x86-32?**

Answer: Syscall number → `eax`. First five arguments → `ebx`, `ecx`, `edx`, `esi`, `edi` in order. If more than 5 args, one register holds a pointer to a user-space struct. Return value → `eax`.

**Follow-up:** "What about x86-64?" The syscall instruction is used (not int $0x80). Args go in `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`. Syscall number in `rax`.

---

**Q: Why can't a system call be implemented as a kernel module?**

Answer: System calls must be compiled into the core kernel image. The `sys_call_table` is a static array resolved at link time. Modules are loaded at runtime and cannot safely add entries to the table (no official API for it, and doing so is a security concern). Alternatives for module-provided functionality: `ioctl`, `procfs`, `sysfs`, `netlink`.

---

**Q: What does `sys_ni_syscall()` do and why does it exist?**

Answer: It returns `-ENOSYS` and does nothing else. It exists to fill entries in `sys_call_table` that correspond to removed or non-implemented syscalls. This preserves the table's index integrity — a hole in the table would shift all subsequent entries, breaking all binaries compiled with the old numbers.

---

**Q: Why must you use `copy_from_user()` instead of `memcpy()` when reading user data?**

Answer: Three reasons:
1. `memcpy` does not verify the address is in user-space (could read kernel memory).
2. `memcpy` does not verify the process has permission to access that address.
3. `memcpy` does not handle page faults gracefully — if the user page is swapped out, a bare dereference causes a kernel oops. `copy_from_user` has fault recovery logic.

**Trap:** "Can `copy_from_user` sleep?" Yes — if the user page is swapped out, it sleeps waiting for the page fault handler. Therefore it cannot be called while holding a spinlock.

---

### Advanced Level

---

**Q: Explain the full path from `int $0x80` to `sys_read()` returning.**

Expected answer: (See section 6.1 Core Mechanism for full detail). Cover: CPU saves state → switches to ring 0 → `system_call()` → `SAVE_ALL` → validates number → `sys_call_table[eax]()` → `sys_read()` executes in process context → return value in eax → `RESTORE_ALL` → `iret` → C library wraps errno.

---

**Q: What is the difference between `sysenter` and `int $0x80`? Why is `sysenter` faster?**

Answer: `int $0x80` goes through the IDT (Interrupt Descriptor Table) — the CPU must look up entry 128, verify the DPL, load the gate descriptor, and perform a far call. This involves multiple memory accesses. `sysenter` uses MSRs (Model Specific Registers) programmed at boot with the kernel entry point. It bypasses the IDT entirely and uses a faster microcode path. `sysenter` is ~20-30% faster than `int $0x80` for syscall-intensive workloads.

---

**Q: Why must system calls be reentrant? How does the kernel ensure this?**

Answer: On SMP kernels, multiple CPUs can execute the same syscall function simultaneously for different processes. On preemptible kernels, the same CPU can context-switch away mid-syscall and another process can enter the same syscall. Correctness requires that the function work safely under these conditions. The kernel ensures this by: using stack-local variables (inherently per-call), using `current` (per-CPU safe), and protecting shared global state with spinlocks, mutexes, or RCU.

---

**Q: What would happen if you removed a syscall and reassigned its number?**

Answer: All existing binaries compiled against the old syscall number would now invoke the new syscall silently. For example, if you removed `sys_read` (number 3) and assigned number 3 to `sys_delete_everything`, any program calling `read()` (compiled before the change) would now call `sys_delete_everything`. This is an ABI violation and would break every binary on the system. Hence numbers are permanent; removed syscalls get `sys_ni_syscall` as a placeholder.

---

**Q: Describe the capabilities system. What capability does `reboot()` require?**

Answer: Linux replaces the binary root/non-root check with ~40 fine-grained capabilities (defined in `<linux/capability.h>`). Each capability governs a specific privilege. A process's effective capability set is stored in its `cred` struct. `capable(CAP_xxx)` checks the effective set. `reboot()` checks `CAP_SYS_BOOT` (the book uses `CAP_SYS_BOOT`; the POSIX name is `CAP_SYS_REBOOT`). This allows a process to be granted only reboot privileges without full root.

---

### Scenario-Based

---

**Q: A kernel developer writes a new syscall. She uses `memcpy()` to copy a buffer from user-space. What can go wrong?**

Answer: Three things: (1) The user might pass a kernel-space address, allowing her to read kernel memory. (2) The user might pass an address in another process's space. (3) The user page might be swapped out; a bare dereference will cause a kernel oops rather than gracefully returning an error. She should use `copy_from_user()`.

---

**Q: You need to expose a new kernel tuning parameter to user-space. Should you add a new syscall?**

Answer: No. For a simple tuning parameter, `sysfs` or `procfs` is the right choice. A sysfs file is readable/writable with standard tools (`cat`, `echo`), scriptable, and requires no assigned syscall number. Adding a syscall is overkill, creates an immutable ABI commitment, and requires per-architecture registration.

---

**Q: A syscall returns -EFAULT on your machine. What is likely wrong?**

Answer: The process passed an invalid user-space pointer — either null, out of bounds, pointing to an unmapped page, or pointing to kernel space. The kernel called `copy_from_user` or `copy_to_user`, which detected the invalid address and returned bytes-not-copied > 0, causing the syscall to return `-EFAULT`.

---

## 8. Kernel Developer Notes

### A. Frequently Used APIs (with locking/sleepability context)

| Function | Can Sleep? | Locking Required? | Notes |
|----------|-----------|-------------------|-------|
| `copy_from_user()` | YES | Must NOT hold spinlock | Returns bytes not copied; 0 = success |
| `copy_to_user()` | YES | Must NOT hold spinlock | Returns bytes not copied; 0 = success |
| `get_user(x, ptr)` | YES | Must NOT hold spinlock | Scalar read from user-space |
| `put_user(x, ptr)` | YES | Must NOT hold spinlock | Scalar write to user-space |
| `capable(cap)` | NO | None required | Checks effective capability set |
| `access_ok(type, addr, size)` | NO | None | Only checks range; does NOT verify mapping |
| `task_tgid_vnr(current)` | NO | None | Returns PID as seen in namespace |
| `schedule()` | Blocks | Must NOT hold spinlock | Explicit yield to scheduler |

### B. Important Structs/Fields

| Struct | Relevant Field | Meaning |
|--------|---------------|---------|
| `task_struct` | `cred` | Pointer to credentials (capabilities) |
| `task_struct` | `tgid` | Thread group ID (what `getpid()` returns) |
| `task_struct` | `pid` | Thread ID |
| `cred` | `cap_effective` | Bitmask of currently active capabilities |
| `pt_regs` | `ax`, `bx`, etc. | Saved register state from user-space |

### C. Important Source Files

| File | Purpose |
|------|---------|
| `arch/x86/kernel/entry_64.S` | syscall entry point, SAVE_ALL, sys_call_table dispatch |
| `arch/x86/entry/syscalls/syscall_64.tbl` | Human-editable syscall table for x86-64 |
| `include/linux/syscalls.h` | `SYSCALL_DEFINE[N]` macro definitions |
| `include/uapi/asm/unistd_64.h` | `__NR_*` syscall number definitions |
| `include/uapi/linux/capability.h` | Capability constant definitions |
| `kernel/sys.c` | Miscellaneous syscall implementations |
| `kernel/capability.c` | `capable()` implementation |
| `arch/x86/lib/usercopy_64.c` | `copy_to/from_user` for x86-64 |
| `include/linux/uaccess.h` | `copy_*_user`, `access_ok` declarations |

### D. Relevant Kernel Directories

```
kernel/               — core syscall implementations (sys.c, capability.c)
arch/x86/kernel/      — architecture-specific entry points
arch/x86/entry/       — modern syscall table and entry code
arch/x86/lib/         — optimized user copy routines
include/linux/        — syscalls.h, uaccess.h, capability.h
include/uapi/         — user-facing headers (__NR_* numbers)
security/             — LSM hooks called by capable()
```

### E. Debugging Commands/Tools

```bash
# Trace system calls of a process:
strace ./myprog
strace -p <pid>
strace -c ./myprog          # count and time summary

# Count specific syscalls:
perf stat -e syscalls:sys_enter_read ./myprog
perf trace ./myprog         # perf-based strace alternative

# List all syscall numbers:
ausyscall --dump            # from audit package
cat /usr/include/x86_64-linux-gnu/asm/unistd_64.h

# Check capabilities of a process:
getpcaps <pid>
cat /proc/<pid>/status | grep Cap

# Find kernel symbol for a syscall:
grep sys_read /proc/kallsyms

# BPF tracing:
bpftrace -e 'tracepoint:syscalls:sys_enter_read { printf("pid=%d\n", pid); }'

# Check seccomp filters (syscall sandboxing):
cat /proc/<pid>/status | grep Seccomp

# kernel BPF-based syscall tracing:
cat /sys/kernel/debug/tracing/events/syscalls/
```

### F. Common Mistakes Engineers Make

1. **Using `memcpy()` with user pointers** — must use `copy_from_user`/`copy_to_user`.
2. **Ignoring return value of `copy_*_user`** — a non-zero return means partial copy; must return `-EFAULT`.
3. **Calling `copy_*_user` while holding a spinlock** — it can sleep; spinlocks disable preemption and must not be held across sleeps.
4. **Using `access_ok()` alone as a safety check** — `access_ok` only checks the address range, not whether the page is mapped or has the right permissions. Only `copy_*_user` is fully safe.
5. **Adding a multiplexed syscall (ioctl-style)** — one syscall should do one thing.
6. **Changing an existing syscall's interface** — breaks binary compatibility forever.
7. **Not using `asmlinkage`** — arguments will be read from wrong locations.
8. **Compiling a syscall as a module** — won't work; must be in the core image.
9. **Not adding `__NR_foo` to `<asm/unistd.h>`** — user-space cannot invoke the syscall.
10. **Forgetting to check capabilities** — privileged operations will work for any user.

---

## 9. Revision Notes (One-Page Sheet)

### The 20% That Gives 80% Understanding

```
CORE MENTAL MODEL:
  User-space CANNOT touch kernel memory.
  System calls are the ONLY legal entry point.
  CPU hardware enforces the ring 3 → ring 0 transition.

INVOCATION:
  1. EAX = syscall number
  2. EBX/ECX/EDX/ESI/EDI = arguments (x86-32)
  3. int $0x80 or sysenter/syscall → kernel mode
  4. system_call() → sys_call_table[EAX]() → sys_foo()
  5. Return value → EAX → errno if negative

IMMUTABLE RULE:
  Syscall numbers NEVER change, NEVER get reused.
  Removed syscalls → sys_ni_syscall() → -ENOSYS

DECLARATION:
  SYSCALL_DEFINE3(foo, type1, arg1, type2, arg2, type3, arg3)
  Expands to: asmlinkage long sys_foo(type1 arg1, ...)

SAFETY:
  ALWAYS: copy_from_user() / copy_to_user()
  NEVER: memcpy() with user pointers
  NEVER: call copy_*_user with spinlock held
  ALWAYS: capable() for privileged operations

PROCESS CONTEXT:
  current is valid, can sleep, is preemptible → must be reentrant

REGISTRATION:
  1. Append sys_foo to sys_call_table (entry.S)
  2. Add #define __NR_foo N to <asm/unistd.h>
  3. Compile into kernel image (not module)

ALTERNATIVES TO NEW SYSCALL:
  sysfs / procfs / ioctl / file descriptor / netlink
```

### Must-Memorize-Exactly Items

- `SYSCALL_DEFINE0(getpid)` expands to `asmlinkage long sys_getpid(void)`
- `copy_from_user` returns bytes NOT copied; 0 = success
- x86-32: syscall# in `eax`, args in `ebx ecx edx esi edi`
- x86 software interrupt: `int $0x80` = interrupt vector 128
- `sys_ni_syscall()` returns `-ENOSYS`
- `sys_call_table` indexed by syscall number, 8 bytes per entry (x86-64)

### Conceptual-Understanding-Only Items

- Why process context can sleep (vs interrupt context which cannot)
- Why syscall numbers are immutable (ABI embedded in binaries)
- Why `ioctl()` multiplexing is an anti-pattern
- The three layers: application → C library → kernel syscall

### Easy-to-Confuse Items

| Item A | Item B | Distinction |
|--------|--------|-------------|
| `copy_from_user` | `copy_to_user` | FROM=user→kernel; TO=kernel→user |
| API | System call | API is the contract; syscall is the implementation |
| `access_ok()` | `copy_from_user()` | `access_ok` only checks range; `copy_*_user` is fully safe |
| `asmlinkage` | `__user` | `asmlinkage`=calling convention; `__user`=pointer annotation |
| `pid` in task_struct | `tgid` in task_struct | `pid`=thread ID; `tgid`=process ID (what `getpid()` returns) |
| `sysenter` | `int $0x80` | Both enter kernel; `sysenter` is faster, uses MSRs not IDT |
| Process context | Interrupt context | Process context: can sleep, current valid; Interrupt: neither |

### 10-Minute Pre-Interview Revision

1. Recite the invocation flow: user sets regs → int $0x80 → system_call() → dispatch → sys_*() → return
2. Recite the three registration steps for a new syscall
3. Recall: `copy_from_user` can sleep, returns bytes-not-copied, must not be called under spinlock
4. Recall: syscall numbers are immutable; `sys_ni_syscall` fills holes
5. Recall: `asmlinkage` = compiler reads args from stack (not registers)
6. Recall: alternatives to syscalls: sysfs, procfs, ioctl, file descriptor
7. Recall: `capable()` replaced `suser()`; checks POSIX capability bitmask

---

## 10. Spaced-Repetition Flashcards

### Beginner Group

**Q: What are the three primary purposes of system calls?**
A: (1) Hardware abstraction for user-space. (2) Security and stability enforcement. (3) Enabling process virtualization (virtual memory, multitasking).

**Q: What is errno and who sets it?**
A: A per-thread global variable in user-space that holds an error code. The C library sets it when a system call returns a negative value. The kernel returns the negative value; the C library converts it to a positive errno code.

**Q: What does a negative return value from a syscall mean?**
A: An error. The magnitude is the error code (e.g., -ENOENT = -2 means "no such file or directory"). The C library writes `-retval` to `errno` and returns -1 to the caller.

**Q: What instruction on x86 triggers a system call using the classic method?**
A: `int $0x80` — software interrupt, triggers exception vector 128.

**Q: What naming convention does Linux use for syscall implementation functions?**
A: Syscall `foo()` is implemented as `sys_foo()` in the kernel.

**Q: What is the POSIX standard?**
A: A family of IEEE standards defining a portable Unix-like API. Linux strives to be POSIX-compliant. POSIX APIs often map to Linux system calls.

**Q: What is the Unix design motto for system calls?**
A: "Provide mechanism, not policy." The kernel provides the capability; how it is used is the application's business.

---

### Intermediate Group

**Q: What is `asmlinkage` and why do all syscalls need it?**
A: A GCC directive telling the compiler to find all function arguments on the stack (not in registers). The assembly syscall entry code saves registers to the stack before calling the C `sys_*` function; `asmlinkage` ensures the C function reads from where they were placed.

**Q: What does `SYSCALL_DEFINE3(foo, int, a, int, b, int, c)` expand to?**
A: `asmlinkage long sys_foo(int a, int b, int c)`

**Q: What registers carry syscall arguments on x86-32?**
A: Syscall number in `eax`. Arguments 1-5 in `ebx`, `ecx`, `edx`, `esi`, `edi`. Return value in `eax`.

**Q: What does `sys_ni_syscall()` do?**
A: Returns `-ENOSYS` ("function not implemented"). Used to fill `sys_call_table` slots for removed or non-existent syscalls, preserving index stability.

**Q: What are the three steps to register a new system call?**
A: (1) Append `sys_foo` to `sys_call_table` in `entry.S`. (2) Add `#define __NR_foo N` to `<asm/unistd.h>`. (3) Compile into the kernel image (e.g., in `kernel/sys.c`).

**Q: Why must syscall numbers never be reused?**
A: Compiled user-space binaries embed syscall numbers as raw integers. Reusing a number would silently redirect old binaries to a different kernel function, breaking them unpredictably.

**Q: What does `copy_from_user()` return on success?**
A: 0 (zero — number of bytes NOT copied). On failure it returns the number of bytes that could not be copied. The caller should return `-EFAULT` on non-zero.

**Q: Can `copy_from_user()` sleep? Why?**
A: Yes. If the user-space page is swapped out, a page fault occurs and the function sleeps until the page fault handler brings the page into memory. Therefore it must not be called while holding a spinlock.

**Q: What is the purpose of `capable()`?**
A: Checks whether the calling process holds a specified POSIX capability. Returns nonzero if yes. Replaced the old `suser()` root check.

---

### Advanced Group

**Q: Why is `sysenter` faster than `int $0x80`?**
A: `int $0x80` requires the CPU to look up the interrupt descriptor in the IDT (memory access), check the descriptor privilege level, load the new code segment, and perform a far call. `sysenter` uses dedicated MSRs programmed at boot with the kernel entry point, bypassing the IDT entirely via a faster microcode path.

**Q: Why must system calls be reentrant?**
A: On SMP systems, multiple CPUs can execute the same syscall function simultaneously for different processes. On preemptible kernels, a process can be preempted mid-syscall and another process can enter the same syscall. Without reentrancy (proper synchronization), shared state is corrupted.

**Q: What is the dispatch instruction in `system_call()` on x86-64?**
A: `call *sys_call_table(,%rax,8)` — multiplies the syscall number (`rax`) by 8 (size of a 64-bit pointer) to get the byte offset into `sys_call_table`, then calls the function pointer at that address.

**Q: What three checks does `copy_from_user()` conceptually perform on a user pointer?**
A: (1) Pointer is in user-space address range (not kernel-space). (2) Pointer is within the process's own address space. (3) Memory has the required access permissions (readable/writable). `access_ok()` covers (1) and partial (2); the copy itself handles page faults for (3).

**Q: Why is implementing a syscall as a loadable kernel module problematic?**
A: `sys_call_table` is a static array with no official runtime-modification API. There is no safe, stable way for a module to add entries. Even if done via hacks (writing to the table address), it is a security risk and breaks kernel integrity. Approved alternatives exist (sysfs, procfs, ioctl, netlink).

**Q: Why does `getpid()` return `tgid` instead of `pid`?**
A: In a multi-threaded process, all threads share the same `tgid` (thread group ID) which is the PID visible to user-space. Each thread has a unique `pid` (kernel-internal thread ID). If `getpid()` returned the thread's `pid`, different threads in the same process would see different PIDs, breaking POSIX semantics. `tgid` gives all threads a consistent view.

**Q: What happens at the exception table level when `copy_from_user` encounters an invalid address?**
A: The CPU triggers a page fault. The kernel's page fault handler checks the `__ex_table` (exception table) — a sorted list of (fault_address, fixup_address) pairs compiled into the kernel. If the fault address matches a `copy_*_user` instruction, the handler jumps to the fixup code, which sets the return value to the number of bytes not copied and returns, avoiding a kernel oops.

**Q: What is `__user` annotation and what enforces it?**
A: `__user` is a sparse annotation marking a pointer as residing in user-space. The C compiler ignores it. The `sparse` static analysis tool (`make C=1`) checks that `__user`-annotated pointers are only passed to functions expecting user pointers (like `copy_from_user`), not to functions expecting kernel pointers. It catches pointer type mismatches between user and kernel space at analysis time.

---

### Scenario-Based Group

**Q: A developer writes: `memcpy(kernel_buf, user_ptr, 256);` in a syscall. Name three vulnerabilities.**
A: (1) If `user_ptr` points to kernel-space, the syscall reads kernel memory for the user. (2) If `user_ptr` is in another process's address space, it reads that process's private data. (3) If `user_ptr` points to a swapped page, the kernel will oops instead of returning an error gracefully.

**Q: A new syscall needs to pass 7 arguments. How is this handled on x86-32?**
A: Five arguments go in `ebx`, `ecx`, `edx`, `esi`, `edi`. The remaining arguments (6 and 7) are placed in a user-space struct, and a single register holds a pointer to that struct. The syscall then uses `copy_from_user()` to read the struct.

**Q: You add a syscall to `sys_call_table` but forget to add `__NR_foo` to `<asm/unistd.h>`. What happens?**
A: The syscall exists in the kernel and is callable if you know its number. However, user-space code and the C library have no named constant for it. The `_syscallN` macros and library wrappers cannot reference it by name. User-space would need to hard-code the raw number.

**Q: A process calls `capable(CAP_SYS_NICE)` and it returns 0. What does this mean and what should the syscall do?**
A: The process does NOT hold `CAP_SYS_NICE`. The syscall should return `-EPERM` (operation not permitted) and not proceed with the privileged operation.

**Q: You want to expose a new kernel statistic to user-space with minimal effort and without assigning a syscall number. What approach do you use?**
A: Create a new file under `/proc` or `/sys` using `proc_create()` or `sysfs` APIs. The file can be read with `cat` and is accessible from any language. No syscall number is needed. The read/write operations are routed through `read()`/`write()` syscalls on the file descriptor.

**Q: During a security audit, you find a syscall that calls `schedule()` while holding a spinlock. What is the risk?**
A: Calling `schedule()` while holding a spinlock causes a kernel deadlock or corruption. Spinlocks disable preemption; sleeping releases the CPU. If the current task sleeps with a spinlock held, no other task can acquire that spinlock. On a UP kernel this is a hard deadlock. The kernel will also warn via `CONFIG_DEBUG_SPINLOCK` / lockdep. Fix: release the spinlock before calling `schedule()`, or use a mutex instead (which supports sleeping).

---

## 11. Knowledge Graph

### Backward Dependencies (What This Chapter Depends On)

```
Chapter 5: System Calls
    REQUIRES:
    ├── Chapter 3: Process Management
    │   ├── task_struct, current pointer
    │   ├── Process context concept
    │   └── PID/TGID distinction
    ├── CPU Architecture Knowledge
    │   ├── x86 rings (ring 0 / ring 3)
    │   ├── x86 registers (eax, ebx, ...)
    │   ├── IDT and interrupt vectors
    │   └── TSS (Task State Segment) for stack switching
    └── Virtual Memory Basics
        ├── User vs. kernel address space
        ├── TASK_SIZE boundary
        └── Page fault mechanics (for copy_*_user)
```

### Forward Dependencies (What Builds On This Chapter)

```
Chapter 5: System Calls
    FEEDS INTO:
    ├── Chapter 7: Interrupts and Interrupt Handlers
    │   └── Contrast: process context (sleepable) vs interrupt context
    ├── Chapter 9: Kernel Synchronization (Intro)
    │   └── Why syscalls must be reentrant → need for locks
    ├── Chapter 10: Kernel Synchronization Methods
    │   └── Spinlocks, mutexes, RCU used inside syscalls
    ├── Chapter 12: Memory Management
    │   └── brk(), mmap() syscalls; page fault handler for copy_*_user
    ├── Chapter 13: Virtual Filesystem
    │   └── read(), write(), open(), close() syscall implementations
    ├── Chapter 14: Block I/O Layer
    │   └── Disk I/O initiated by file syscalls
    └── Chapter 19: Portability
        └── syscall ABI portability across architectures
```

### Cross-Subsystem Interactions

```
System Call Layer
    │
    ├──> VFS Layer (open, read, write, stat...)
    │       └──> Specific filesystems (ext4, tmpfs...)
    │               └──> Block layer → device drivers
    │
    ├──> Process Scheduler (fork, exec, wait, getpid...)
    │       └──> task_struct management
    │
    ├──> Memory Manager (brk, mmap, munmap...)
    │       └──> Page tables, swap, anonymous memory
    │
    ├──> Network Stack (socket, connect, send, recv...)
    │       └──> Protocol implementations (TCP/IP)
    │
    ├──> Signal Subsystem (kill, sigaction, sigprocmask...)
    │       └──> task_struct signal fields
    │
    └──> Security (capabilities, LSM hooks)
            └──> SELinux, AppArmor, seccomp
```

### Important Chains

```
Chain 1: User read() to data
  read() [app] → write() [glibc wrapper] → int $0x80 →
  system_call() → sys_read() → vfs_read() → file->f_op->read() →
  [filesystem/driver] → copy_to_user() → return to user

Chain 2: Syscall number assignment
  Design syscall → SYSCALL_DEFINE[N] in .c file →
  sys_foo to sys_call_table → __NR_foo to unistd.h →
  recompile kernel → user can call via _syscallN macro

Chain 3: Parameter validation
  User pointer arrives → copy_from_user() →
  access_ok() checks range → attempt copy →
  page fault? → fault handler → resume or return error →
  0 = success, nonzero = return -EFAULT

Chain 4: Capability check
  sys_reboot() entry → capable(CAP_SYS_BOOT) →
  current->cred->cap_effective → check bit →
  0 = -EPERM, nonzero = proceed
```

### Where This Chapter Sits in the Kernel Big Picture

```
+------------------------------------------+
|           USER SPACE                      |
|  Application → glibc → [int $0x80]       |
+------------------+-----------------------+
                   |  <--- CHAPTER 5 ---
+------------------v-----------------------+
|           KERNEL SPACE                   |
|                                          |
|  system_call() [entry_64.S]              |
|        |                                 |
|        v                                 |
|  sys_call_table[N]() dispatch            |
|        |                                 |
|        v                                 |
|  sys_*() in process context              |
|  (can sleep, preemptible, current valid) |
|        |                                 |
|        +---------> VFS                   |
|        +---------> Memory Manager        |
|        +---------> Scheduler             |
|        +---------> Network Stack         |
|        +---------> Device Drivers        |
+------------------------------------------+
```

---

## 12. Final Retention Framework

### 5-Minute Review (Right Before an Interview)

1. System calls = only legal user→kernel entry point.
2. `int $0x80` / `sysenter` → `system_call()` → `sys_call_table[eax]` → `sys_foo()`.
3. Args on x86-32: eax=number, ebx/ecx/edx/esi/edi=args, eax=return.
4. `SYSCALL_DEFINE3(foo, ...)` = `asmlinkage long sys_foo(...)`.
5. syscall numbers: immutable, permanent, `sys_ni_syscall` for holes.
6. `copy_from_user` / `copy_to_user`: safe, can sleep, return bytes-NOT-copied.
7. Never `memcpy` with user pointer.
8. `capable()` replaces `suser()`.
9. Process context: can sleep, preemptible, `current` valid.
10. Alternatives: sysfs, procfs, ioctl, file descriptor.

### 30-Minute Review

Work through the Memory Map tree (section 3) from top to bottom.
For each node, ask: What? Why? What breaks?
Re-read the Core Mechanism in sections 6.1, 6.4, and 6.6.
Do all Beginner + Intermediate flashcards.
Re-read the One-Page Revision Sheet (section 9).

### 2-Hour Deep Review

1. Read all of section 6 (Deep Dive) completely.
2. Reconstruct the syscall invocation flow from memory on paper.
3. Write `SYSCALL_DEFINE3(silly_copy, ...)` from memory.
4. Explain the `copy_from_user` exception table mechanism in detail.
5. Work through all Scenario-Based flashcards.
6. Read section 7 (Interview Cheat Sheet) including all follow-ups and traps.
7. Trace the dependency graph in section 11 and explain each connection.
8. Verify understanding of `asmlinkage` vs `__user` distinction.
9. Explain why `getpid()` returns `tgid` and not `pid`.
10. Articulate the pros/cons/alternatives for adding new syscalls.

### Source Code Exploration Tasks

These are practical, specific tasks to do with a kernel source tree.

**Task 1 — Find the syscall table:**
```bash
find . -path "*/entry/syscalls/syscall_64.tbl" | head -5
# Examine the file: note the 3-column format: number abi name
# Count entries: wc -l arch/x86/entry/syscalls/syscall_64.tbl
```

**Task 2 — Find SYSCALL_DEFINE macro expansions:**
```bash
grep -n "SYSCALL_DEFINE" include/linux/syscalls.h | head -20
# Then look at a simple real syscall:
grep -A 5 "SYSCALL_DEFINE0(getpid" kernel/timer.c
# Or:
grep -rn "SYSCALL_DEFINE0(getpid" kernel/
```

**Task 3 — Read the system_call entry point:**
```bash
grep -n "ENTRY(system_call)" arch/x86/kernel/entry_64.S
# Read ~50 lines around it to see SAVE_ALL, NR_syscalls check, dispatch
```

**Task 4 — Understand copy_from_user:**
```bash
grep -n "copy_from_user\|copy_to_user" include/linux/uaccess.h
# Then find the actual implementation:
find . -path "*/lib/usercopy*" | head -5
```

**Task 5 — Find sys_ni_syscall:**
```bash
grep -rn "sys_ni_syscall" kernel/sys_ni.c | head -10
```

**Task 6 — Examine capability checks in a real syscall:**
```bash
grep -A 30 "SYSCALL_DEFINE4(reboot" kernel/reboot.c
# Observe the capable() call pattern
```

**Task 7 — Trace a full syscall (read) end to end:**
```bash
grep -n "SYSCALL_DEFINE" fs/read_write.c | grep "sys_read\|DEFINE3(read"
# Then follow: sys_read → vfs_read → file->f_op->read
```

**Task 8 — Examine exception table for copy_from_user:**
```bash
grep -n "ex_table\|fixup\|fault" arch/x86/lib/usercopy_64.c | head -20
# Read the comment explaining the fault recovery mechanism
```

---

## 13. What I Must Remember Forever

### Most Important Concepts

1. **System calls are the ONLY legal user→kernel interface.** All other interfaces (proc, sysfs, device files) are ultimately served via syscalls.

2. **The invocation chain:** User sets `eax`=number + regs=args → `int $0x80`/sysenter → CPU ring switch → `system_call()` → `sys_call_table[eax]()` → `sys_*()` → return via `eax`.

3. **`asmlinkage`** = "read arguments from the stack." Required for all syscall functions because the assembly entry stub puts args on the stack.

4. **`copy_from_user` / `copy_to_user`** = mandatory for all user↔kernel data transfer. Can sleep. Return bytes-NOT-copied (0=success). Never use `memcpy` with user pointers.

5. **Syscall numbers are immutable forever.** Once assigned, they cannot change or be reused. `sys_ni_syscall` fills holes.

6. **Process context properties:** `current` is valid, can sleep, fully preemptible, must be reentrant.

### Most Interview-Relevant Facts

- `SYSCALL_DEFINE0(getpid)` → `asmlinkage long sys_getpid(void)` → `return task_tgid_vnr(current)`
- `getpid()` returns `tgid` (thread group ID) so all threads in a process see the same PID.
- Three registration steps: sys_call_table + `__NR_*` in unistd.h + compile into image.
- `sys_ni_syscall()` returns `-ENOSYS`.
- On x86-64, table dispatch: `call *sys_call_table(,%rax,8)`.
- `capable()` replaced `suser()`; checks POSIX capability bits in `current->cred->cap_effective`.
- `copy_from_user` can sleep (page fault) → never call under spinlock.

### Common Conceptual Traps

| Trap | Reality |
|------|---------|
| "copy_from_user returns number of bytes copied" | NO — returns bytes NOT copied. 0 = success. |
| "access_ok() is sufficient for safe user pointer access" | NO — only checks range; does not verify mapping or permissions. Use copy_*_user. |
| "syscalls run in interrupt context" | NO — process context. current is valid, can sleep. |
| "you can add a syscall as a loadable module" | NO — must be compiled into the kernel image. |
| "changing a syscall interface is OK in a minor release" | NO — any change to ABI breaks compiled binaries permanently. |
| "asmlinkage makes functions use register-based calling" | OPPOSITE — it forces stack-based argument passing. |
| "getpid() returns task_struct->pid" | NO — returns `task_struct->tgid` for POSIX thread group semantics. |

### One-Liner Mental Hooks

- **System call = controlled doorbell into the kernel vault.**
- **Syscall number = permanent room number that never changes.**
- **`sys_call_table` = receptionist directory indexed by room number.**
- **`asmlinkage` = "I left a note on the stack for you."**
- **`copy_from_user` = border customs inspection — validates, may wait, won't crash on bad papers.**
- **`capable()` = "Does this badge grant access to THIS room specifically?"**
- **Process context = day shift worker who can take a nap; interrupt context = on-call firefighter who cannot.**
- **`sys_ni_syscall` = disconnected phone number — rings but says "not in service" (-ENOSYS).**
- **Multiplexing syscalls (ioctl-style) = one phone number for every department in the company — caller must know secret codes. Bad design.**

---

*End of Chapter 5 Study Notes*
*Total coverage: System Call invocation, numbers, handler, parameter passing, implementation, validation, context, registration, and design philosophy.*
