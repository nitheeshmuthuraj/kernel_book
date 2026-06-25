# Chapter 7: Interrupts and Interrupt Handlers
## Complete High-Retention Study Artifact

---

# SECTION 1: CHAPTER SNAPSHOT

## Overview Table

| Field | Detail |
|---|---|
| **Chapter Name** | Interrupts and Interrupt Handlers |
| **Primary Subsystem/Theme** | Interrupt handling, IRQ management, hardware-kernel communication |
| **Why This Chapter Matters** | Interrupts are the primary mechanism through which hardware communicates with the kernel asynchronously. Misunderstanding them causes race conditions, system hangs, latency spikes, and kernel panics. Nearly every device driver touches this material. |
| **Top 10 Kernel Terms** | IRQ, interrupt handler (ISR), interrupt context, top half, bottom half, IRQ line, irqreturn_t, IRQF_SHARED, atomic context, interrupt controller |
| **Top APIs/Structs/Files** | `request_irq()`, `free_irq()`, `do_IRQ()`, `handle_IRQ_event()`, `irqaction`, `irqreturn_t`, `pt_regs`, `local_irq_save/restore`, `disable_irq()`, `in_interrupt()` |
| **Prerequisites** | Chapter 4 (Process Scheduling, need_resched), Chapter 6 (System Calls, exception mechanism), Chapter 9/10 (Synchronization - spin locks) |
| **Most Interview-Relevant Topics** | Interrupt context vs process context, top half vs bottom half, `request_irq()` flags, shared interrupt lines, why IRQ handlers cannot sleep, `local_irq_save()` vs `local_irq_disable()`, `irqreturn_t` values |

## Top APIs Quick Reference

| API | Header | Purpose |
|---|---|---|
| `request_irq()` | `<linux/interrupt.h>` | Register an interrupt handler on an IRQ line |
| `free_irq()` | `<linux/interrupt.h>` | Unregister interrupt handler, disable line if last |
| `local_irq_disable/enable()` | `<asm/system.h>` | Disable/enable interrupts on local CPU |
| `local_irq_save/restore()` | `<asm/system.h>` | Save state then disable; restore saved state |
| `disable_irq()` | `<asm/irq.h>` | Disable a specific IRQ line system-wide (waits) |
| `disable_irq_nosync()` | `<asm/irq.h>` | Disable a specific IRQ line (no wait) |
| `enable_irq()` | `<asm/irq.h>` | Re-enable a specific IRQ line |
| `synchronize_irq()` | `<asm/irq.h>` | Wait for a specific handler to finish executing |
| `in_interrupt()` | `<linux/hardirq.h>` | Returns nonzero if in any interrupt context |
| `in_irq()` | `<linux/hardirq.h>` | Returns nonzero if in hard IRQ handler specifically |
| `irqs_disabled()` | `<asm/system.h>` | Returns nonzero if local interrupts are disabled |

---

# SECTION 2: CHAPTER SUMMARY

## Topic 1: What Are Interrupts?

**What is it?**
An interrupt is an asynchronous electrical signal issued by hardware to the processor to demand kernel attention. The hardware sends a signal to the interrupt controller, which multiplexes multiple interrupt lines into a single signal to the processor. The processor halts current execution, disables further interrupts, and jumps to a predefined kernel entry point.

**Why does it exist?**
The alternative is polling — the kernel periodically checks hardware status. Polling wastes CPU cycles on inactive hardware. Interrupts allow the CPU to do real work and only deal with hardware when that hardware actually demands attention.

**Where is it used?**
Every hardware device that needs kernel attention uses interrupts: keyboard, timer, network cards, storage controllers, USB controllers, serial ports, etc.

**What breaks if misunderstood?**
- Failing to acknowledge the hardware in the handler causes interrupt storms
- Doing too much work in the handler increases system latency for all other code
- Not supporting shared lines causes `request_irq()` to fail with `-EBUSY`
- Sleeping in an interrupt handler causes a kernel BUG or panic

**Interview question this shows up in:**
"How does a hardware device get the kernel's attention?" / "What happens when an interrupt fires?"

---

## Topic 2: Interrupt Handlers (ISRs) and Interrupt Context

**What is it?**
An interrupt handler is a C function with the prototype `irqreturn_t handler(int irq, void *dev)`. It is invoked by the kernel whenever the associated IRQ fires. It runs in *interrupt context*, also called *atomic context*.

**Why does it exist?**
Hardware needs a software response point. Each device driver owns the handler for its device's IRQ.

**Interrupt Context vs Process Context:**

| Property | Process Context | Interrupt Context |
|---|---|---|
| `current` macro | Points to current task | Points to interrupted task (irrelevant) |
| Can sleep? | Yes | NO |
| Can call scheduler? | Yes | NO |
| Stack | Process kernel stack | Interrupt stack (1 page per CPU) or shared stack |
| Blocking allowed? | Yes | NO |

**What breaks if misunderstood?**
Calling any sleeping function (e.g., `kmalloc(GFP_KERNEL)`, `mutex_lock()`, `copy_from_user()`) from interrupt context causes a scheduling-while-atomic BUG, kernel stack corruption, or deadlock.

**Interview question:**
"Can you sleep in an interrupt handler? Why or why not?"

---

## Topic 3: Top Half vs Bottom Half

**What is it?**
Because an interrupt handler must be fast but often has a lot of work to do, the work is split:
- **Top half**: Runs immediately in interrupt context. Does only time-critical work: acknowledge hardware, copy data from small hardware buffers to main memory.
- **Bottom half**: Runs later, with interrupts enabled, in a more permissive context (softirq, tasklet, workqueue). Does the bulk of processing.

**Why does it exist?**
Competing requirements: hardware needs fast acknowledgment; protocol stacks need deep packet processing. You can't do both quickly in atomic context.

**Classic example (network card):**
```
IRQ fires -> Top half:
    1. Acknowledge NIC hardware
    2. Copy packet from tiny NIC buffer -> main memory
    3. Signal bottom half to process packet
    4. Return IRQ_HANDLED

Bottom half (later):
    1. Parse network headers
    2. Hand packet to protocol stack (TCP/IP)
    3. Wake up waiting processes
```

**What breaks if misunderstood?**
Doing too much in the top half starves other devices of CPU time. Doing too little risks buffer overruns on the NIC.

**Interview question:**
"Why is interrupt handling split into top and bottom halves?"

---

## Topic 4: Registering Interrupt Handlers (`request_irq`)

**What is it?**
`request_irq()` is the kernel API for a driver to claim an IRQ line and register its handler.

**Signature:**
```c
int request_irq(unsigned int irq,
                irq_handler_t handler,
                unsigned long flags,
                const char *name,
                void *dev);
```

**Key flags:**
- `IRQF_DISABLED`: Run handler with all interrupts disabled (for fast, performance-sensitive handlers)
- `IRQF_SHARED`: Allow multiple handlers on same IRQ line
- `IRQF_TIMER`: Handler is for the system timer
- `IRQF_SAMPLE_RANDOM`: Interrupt timing contributes to kernel entropy pool

**Critical constraint:** `request_irq()` **can sleep** because it calls `kmalloc()` internally (to create `/proc/irq` entries). It MUST be called from process context.

**What breaks if misunderstood?**
Calling `request_irq()` from interrupt context or any non-sleepable context causes a scheduling-while-atomic panic.

**Interview question:**
"Why can `request_irq()` sleep? Where must it be called from?"

---

## Topic 5: Interrupt Handler Return Values (`irqreturn_t`)

**What is it?**
Handlers return one of:
- `IRQ_HANDLED`: This device generated the interrupt; handler ran successfully
- `IRQ_NONE`: This device did NOT generate the interrupt (important for shared lines)
- `IRQ_RETVAL(val)`: Macro returning `IRQ_HANDLED` if val != 0, else `IRQ_NONE`

**Why does it exist?**
On shared interrupt lines, multiple handlers run. The kernel uses these return values to detect spurious interrupts: if ALL handlers on a line return `IRQ_NONE`, the kernel flags the interrupt as spurious.

**Interview question:**
"What is `IRQ_NONE` and when would you return it?"

---

## Topic 6: Shared Interrupt Lines

**What is it?**
Multiple devices can share a single IRQ line. Each handler must check whether ITS device generated the interrupt by reading a hardware status register.

**Requirements for sharing:**
1. All handlers on the line must set `IRQF_SHARED`
2. Each handler must pass a unique non-NULL `dev` cookie to `request_irq()`
3. Each handler must query its hardware to determine if it caused the interrupt

**Why does it exist?**
IRQ lines are a limited resource, especially on legacy ISA/PCI systems. Sharing allows more devices.

**What breaks if misunderstood?**
- Passing NULL for `dev` on a shared line: runtime failure, impossible to remove just your handler later
- Not checking hardware status: handler incorrectly processes interrupts meant for another device
- Using `disable_irq()` on a shared line: shuts down ALL devices sharing that line

---

## Topic 7: The Interrupt Execution Path

**What happens step by step when an interrupt fires:**

```
1. Hardware device asserts interrupt line signal
2. Interrupt controller receives signal, sends to processor pin
3. Processor: save current state, disable interrupts, jump to IDT entry point
4. Assembly entry stub: save registers (pt_regs), extract IRQ number
5. Call do_IRQ(pt_regs)
6. do_IRQ(): ack interrupt, check valid handler, call handle_IRQ_event()
7. handle_IRQ_event(): optionally re-enable interrupts (unless IRQF_DISABLED)
8. Loop: call each handler in irqaction chain
9. If IRQF_SAMPLE_RANDOM: call add_interrupt_randomness()
10. Disable interrupts again, return to do_IRQ()
11. do_IRQ() returns to assembly ret_from_intr()
12. ret_from_intr(): check need_resched
    - If returning to user space and need_resched: call schedule()
    - If returning to kernel space: call schedule() only if preempt_count == 0
13. Restore registers, resume interrupted code
```

---

## Topic 8: Interrupt Control APIs

**Why they exist:**
Disabling interrupts is a synchronization primitive. It prevents an interrupt handler from preempting a critical section on the local CPU. It also disables kernel preemption on that CPU.

**Critical distinction:**
- `local_irq_disable()`: Disables interrupts on **local CPU only**. Does NOT protect against other CPUs.
- `disable_irq(irq)`: Disables a specific IRQ line **system-wide** across all CPUs.

**The save/restore pattern:**
```c
unsigned long flags;
local_irq_save(flags);   // save IF flag, then disable
/* critical section */
local_irq_restore(flags); // restore exactly what was there before
```
This is safer than `local_irq_disable/enable` because it handles nested calls correctly. `local_irq_enable()` unconditionally enables interrupts even if they were disabled before you called `local_irq_disable()`.

---

## Topic 9: Interrupt Stack

**What it is:**
- Historical: interrupt handlers shared the interrupted process's kernel stack (2 pages = 8KB on 32-bit)
- Modern (2.6+): option for dedicated per-CPU interrupt stack of 1 page (4KB on 32-bit)
- Despite being half the "total" size, handlers get the full page rather than sharing with the process

**Implication:**
Interrupt handlers must use minimal stack space regardless of configuration. Never allocate large arrays on the stack in an interrupt handler.

---

# SECTION 3: MEMORY MAP

```
Chapter 7: Interrupts and Interrupt Handlers
|
+-- What is an Interrupt?
|   +-- Hardware signal -> Interrupt Controller -> Processor pin
|   +-- Asynchronous (can occur any time)
|   +-- IRQ number identifies the device
|   +-- Exceptions = synchronous interrupts (divide-by-zero, page fault)
|
+-- Interrupt Handlers (ISRs)
|   +-- Prototype: irqreturn_t handler(int irq, void *dev)
|   +-- Return values: IRQ_HANDLED, IRQ_NONE, IRQ_RETVAL(val)
|   +-- Run in INTERRUPT CONTEXT (atomic, cannot sleep)
|   +-- Part of the device driver
|
+-- Top Half vs Bottom Half
|   +-- Top Half: fast, time-critical, in interrupt context
|   +-- Bottom Half: deferred, runs later (Chapter 8)
|   +-- Example: NIC top half copies packet; bottom half processes it
|
+-- Registering Handlers
|   +-- request_irq(irq, handler, flags, name, dev)
|   |   +-- IRQF_DISABLED: all irqs off during handler
|   |   +-- IRQF_SHARED: share this line with others
|   |   +-- IRQF_TIMER: system timer handler
|   |   +-- IRQF_SAMPLE_RANDOM: feed entropy pool
|   |   +-- CAN SLEEP -> must call from process context
|   +-- free_irq(irq, dev) -> unregister; disable if last
|
+-- Execution Path
|   +-- Hardware -> IRQ Controller -> Processor
|   +-- Assembly entry stub (arch/x86/kernel/entry_64.S)
|   +-- do_IRQ() (arch/x86/kernel/irq.c)
|   +-- handle_IRQ_event() (kernel/irq/handler.c)
|   +-- ret_from_intr() -> maybe schedule()
|
+-- Interrupt Context
|   +-- Cannot sleep, cannot block, cannot call scheduler
|   +-- current macro: points to interrupted task (meaningless)
|   +-- Stack: per-CPU interrupt stack (1 page) or shared process stack
|
+-- Interrupt Control
|   +-- LOCAL (this CPU only)
|   |   +-- local_irq_disable() / local_irq_enable()
|   |   +-- local_irq_save(flags) / local_irq_restore(flags)
|   |
|   +-- SPECIFIC LINE (system-wide)
|   |   +-- disable_irq(irq)           [waits for handler to finish]
|   |   +-- disable_irq_nosync(irq)    [does not wait]
|   |   +-- enable_irq(irq)            [nested: must match disable count]
|   |   +-- synchronize_irq(irq)       [wait for handler to complete]
|   |
|   +-- STATUS QUERY
|       +-- irqs_disabled()    -> are local interrupts off?
|       +-- in_interrupt()     -> in any interrupt context?
|       +-- in_irq()           -> in hard IRQ handler specifically?
|
+-- /proc/interrupts
    +-- Columns: IRQ#, count-per-CPU, controller-name, device-name(s)
    +-- Populated by show_interrupts() [arch-specific]
    +-- Shows shared handlers comma-separated
```

---

# SECTION 4: MENTAL MODELS

## Model 1: The Doorbell Analogy (Interrupts vs Polling)

**Polling** = You sit by the mailbox and check every 5 minutes for mail.
**Interrupt** = The mailman rings the doorbell.

- Polling wastes your time even when there is no mail.
- Doorbell (interrupt) lets you do other things and respond only when needed.
- **Where the analogy helps**: Explains why interrupts exist and why they are preferred.
- **Where it breaks down**: The analogy doesn't capture the asynchronous danger: the doorbell can ring while you're cooking and hold a knife — the kernel's "knife" is a critical section. That's why interrupt context exists.
- **Interaction with other subsystems**: Scheduling (you resume what you were doing after answering the door = `ret_from_intr()`).

---

## Model 2: The Emergency Room Triage (Top Half vs Bottom Half)

**Top half** = ER triage nurse: stabilizes the patient immediately (stop the bleeding, check vitals).
**Bottom half** = Doctor: does the detailed treatment later.

- Triage is fast and critical. Detailed treatment takes time but is done properly.
- **Where the analogy helps**: The split purpose and timing.
- **Where it breaks down**: The ER doctor eventually runs in the same facility; bottom halves run in a different kernel context (softirq/workqueue).

---

## Model 3: Apartment Buzzers (Shared Interrupt Lines)

Multiple apartments share one buzzer panel. When the buzzer sounds, EACH tenant must check if it's their delivery.

- Each handler (tenant) checks their hardware status register (their mailbox slot).
- If it's not for them, they return `IRQ_NONE` quickly.
- **Where the analogy helps**: Explains why handlers on shared lines must self-identify.
- **Where it breaks down**: In apartments, tenants don't all run simultaneously; in the kernel, all handlers on a shared line are invoked sequentially.

---

## Model 4: Traffic Light Controller (Interrupt Context Restrictions)

Interrupt context is like a traffic light controller running on a tiny embedded CPU with no OS: it must respond instantly to sensor events, cannot wait for anything, cannot sleep, and has very little stack space.

- **Where the analogy helps**: Explains why no sleeping, no blocking, minimal stack.
- **Where it breaks down**: The kernel's interrupt context does run on a full CPU; the restrictions are software-enforced, not hardware limitations.

---

## Model 5: Save/Restore Interrupts as Stack of Permissions

`local_irq_save/restore` is like pushing/popping a permission state onto a stack. `local_irq_disable/enable` is like hard-setting a permission without remembering what it was.

- **Interaction with synchronization**: Pairs with spin locks. Spin lock protects against other CPUs; disabling interrupts protects against the local CPU's interrupt handlers.

---

# SECTION 5: FIRST-PRINCIPLES EXPLANATION

## 5.1 Why Interrupts Exist

**Problem**: CPUs are 100x-1000x faster than I/O devices. Polling wastes cycles checking slow hardware. The kernel needs to serve thousands of processes; burning CPU on polling is unacceptable.

**Constraint that forced this design**: Hardware is passive — it cannot "push" data into memory on its own. There must be a signaling mechanism to tell the CPU when hardware needs service.

**What would happen without interrupts**: Pure polling. Entire system would slow down enormously. Real-time responsiveness (keyboard input, network packets) would be impossible. Timer accuracy would degrade.

**Trade-off**: Interrupts introduce asynchrony and a complex context model. Code must be re-entrant-aware. Race conditions become possible. The kernel is interrupted at arbitrary points.

---

## 5.2 Why Interrupt Context Cannot Sleep

**First principles**: Sleeping means calling `schedule()`, which performs a context switch to another task. A context switch requires saving the current task's state and restoring another's. Interrupt context is not associated with any task — there is no task to context-switch from. The kernel cannot save "interrupt context" state into a task struct and resume it later.

**What would happen if you tried**: The scheduler would attempt to switch away from whatever task happened to be running. That task's state would be corrupted. The interrupt would never complete. Deadlock or kernel panic.

**Alternative design**: Some RTOS kernels allow interrupt service routines to block. This requires significantly more complex interrupt stack management and per-interrupt task contexts. Linux chose simplicity and performance: keep IRQ handlers ultra-short and defer work.

---

## 5.3 Why `local_irq_save` is Safer Than `local_irq_disable`

**The problem**: Kernel code paths are called from many different contexts. Function A might be called from a context where interrupts are already disabled (e.g., inside a spin lock held with local_irq_disable). If A calls `local_irq_disable()` and then `local_irq_enable()`, it accidentally re-enables interrupts before the caller intended.

**The solution**: `local_irq_save(flags)` captures the current IF (Interrupt Flag) state before disabling. `local_irq_restore(flags)` puts it back exactly. If interrupts were already off, they stay off after the restore. This is essential for correctness in deeply nested call chains.

---

## 5.4 Why Shared IRQ Lines Require Non-NULL `dev`

**The problem**: On `free_irq()`, the kernel must remove exactly one handler from the chain of handlers on that IRQ line. With multiple handlers registered, it needs a unique identifier to find the right one.

**The mechanism**: The `dev` pointer serves as the unique cookie. The kernel walks the `irqaction` linked list and removes the entry where `action->dev_id == dev`.

**What happens without it**: Impossible to unload a module cleanly. The wrong handler might be removed, leaving a dangling function pointer in the interrupt chain — leading to kernel panics on the next interrupt.

---

## 5.5 Why `disable_irq()` Waits But `disable_irq_nosync()` Does Not

**The problem**: Even after masking the IRQ line in the interrupt controller, a handler might already be executing on another CPU (on SMP). If the caller then modifies shared state (e.g., takes hardware offline), and the handler is still accessing it, you have a race.

**`disable_irq()`**: Masks the line AND calls `synchronize_irq()` internally. Guarantees no handler is executing anywhere when it returns.

**`disable_irq_nosync()`**: Only masks the line. Faster but unsafe if shared state is being modified.

**Trade-off**: `disable_irq()` can introduce latency and potential deadlock if called from code that the running handler might try to lock. `disable_irq_nosync()` avoids this at the cost of safety.

---

# SECTION 6: DEEP DIVE BY MAJOR CONCEPT

---

## 6.1 Interrupt Hardware Mechanism

### A. What it is
The physical pathway from a hardware event to CPU execution: device -> interrupt line -> interrupt controller (PIC/APIC) -> processor pin -> IDT entry -> kernel code.

### B. Why it exists
Hardware is asynchronous. The interrupt controller is a multiplexer that collapses N interrupt lines into a manageable signal to the CPU.

### C. Core mechanism (step by step)
1. Device asserts a signal on its interrupt line
2. Interrupt controller detects signal, prioritizes, sends to CPU via a dedicated pin
3. CPU finishes current instruction, checks for pending interrupt
4. CPU saves IP, flags, and CS on stack, disables interrupts (clears IF), and jumps to IDT vector
5. IDT vector points to the kernel's assembly entry stub for that IRQ
6. Assembly stub saves all registers as `pt_regs`, pushes IRQ number, calls `do_IRQ()`

### D. Important APIs/Structs
- `struct pt_regs`: Snapshot of all CPU registers at time of interrupt. Used to restore state when interrupt handler returns.
- IDT (Interrupt Descriptor Table): Array of interrupt vectors. Each entry points to the assembly entry code for that IRQ.

### E. Source code orientation
- `arch/x86/kernel/entry_64.S` (64-bit) / `entry_32.S` (32-bit): Assembly stubs, IDT setup, `ret_from_intr`
- `arch/x86/kernel/irq.c`: `do_IRQ()`, interrupt statistics
- `kernel/irq/handler.c`: `handle_IRQ_event()`

### F. Runtime behavior
Execution is fully asynchronous. The processor can be interrupted during any instruction (except certain atomic operations). Execution jumps to kernel space instantaneously.

### G. Debugging view
```
/proc/interrupts          # IRQ counts, controllers, device names
/proc/irq/<N>/smp_affinity  # CPU affinity mask for IRQ N
dmesg | grep -i irq       # Kernel messages about IRQ allocation
cat /proc/irq/8/          # RTC interrupt details
```

### H. Interview lens
"Walk me through what happens from the moment a NIC receives a packet to the first line of kernel C code executing."

### I. Memory hook
**"Device rings bell -> Controller amplifies -> CPU drops everything -> jumps to IDT vector -> saves registers -> calls do_IRQ()"**

---

## 6.2 `request_irq()` and `free_irq()`

### A. What it is
The kernel API surface for registering and deregistering interrupt handlers.

### B. Why it exists
Drivers are loaded dynamically. They must claim IRQ lines at load time and release them at unload time. The kernel needs a central registry.

### C. Core mechanism
`request_irq()`:
1. Allocates `struct irqaction` (the handler descriptor)
2. Fills it with: handler function, flags, name, dev_id
3. Calls `setup_irq()` to add it to the IRQ descriptor's action chain
4. Creates `/proc/irq/<N>/<name>` entry (requires `kmalloc` -> can sleep)
5. Returns 0 on success, negative errno on failure

`free_irq()`:
1. Walks the `irqaction` chain for the given IRQ
2. Finds entry matching `dev` pointer
3. Removes it from chain
4. If chain is now empty: disables the IRQ line
5. Frees the `irqaction` structure
6. Must be called from process context

### D. Important APIs/Structs/Macros

```c
/* The handler type */
typedef irqreturn_t (*irq_handler_t)(int, void *);

/* The interrupt action descriptor */
struct irqaction {
    irq_handler_t     handler;    /* pointer to the handler function */
    unsigned long     flags;      /* IRQF_* flags */
    const char        *name;      /* device name for /proc/interrupts */
    void              *dev_id;    /* unique cookie, used for shared lines */
    struct irqaction  *next;      /* next handler on shared line */
    int               irq;        /* IRQ number */
    /* ... thread_fn, thread, etc. for threaded IRQs */
};
```

**Pitfalls:**
- `request_irq()` sleeps -> never call from interrupt context
- `-EBUSY` return: line already taken and not marked `IRQF_SHARED` (or you forgot `IRQF_SHARED`)
- Initialize hardware BEFORE calling `request_irq()` to avoid handler firing before device is ready
- For shared lines: `dev` MUST be non-NULL and unique

### E. Source code orientation
- `include/linux/interrupt.h`: `request_irq()`, `free_irq()`, `irqaction`, all `IRQF_*` flags
- `kernel/irq/manage.c`: Implementation of `request_irq()`, `free_irq()`, `setup_irq()`

### F. Runtime behavior
After `request_irq()` returns 0, any future interrupt on that line will invoke the handler. The handler is invoked synchronously by the interrupt hardware flow, not by any process.

### G. Debugging view
```bash
cat /proc/interrupts          # Verify your IRQ is listed
ls /proc/irq/                 # List registered IRQ numbers
cat /proc/irq/8/              # See RTC IRQ details
dmesg | grep "request_irq"    # Check for registration errors
```

### H. Interview lens
"What flags does `request_irq()` take and when would you use each?" / "Why does `request_irq()` return `-EBUSY`?"

### I. Memory hook
**"`request_irq()` = CLAIM (sleeps!). `free_irq()` = RELEASE (must match dev cookie)."**

---

## 6.3 Writing an Interrupt Handler

### A. What it is
A C function with signature `static irqreturn_t my_handler(int irq, void *dev)` that implements the device's interrupt response.

### B. Why it exists
Each device needs a custom response to its interrupt. The kernel provides a generic invocation framework; the driver provides the device-specific logic.

### C. Core mechanism
```
Handler called by handle_IRQ_event():
1. Check hardware status register: is this MY interrupt?
   - If not: return IRQ_NONE immediately
2. Acknowledge the hardware (clear the interrupt pending flag)
3. Copy any data from tiny hardware buffer to kernel memory
4. Update device state / statistics
5. Schedule bottom half if more work is needed
6. Return IRQ_HANDLED
```

### D. Important APIs/Structs/Enums

```c
/* Return values */
#define IRQ_NONE    (0)
#define IRQ_HANDLED (1)
#define IRQ_WAKE_THREAD (2)   /* wake the threaded handler */
#define IRQ_RETVAL(x) ((x) ? IRQ_HANDLED : IRQ_NONE)
```

**Handler constraints (atomic context rules):**
- NO: `kmalloc(GFP_KERNEL)`, `mutex_lock()`, `copy_from_user()`, `msleep()`, `schedule()`, any function that can sleep
- YES: `kmalloc(GFP_ATOMIC)`, `spin_lock()`, `wake_up()`, memory-mapped I/O reads/writes

### E. Source code orientation
- `drivers/char/rtc.c`: `rtc_interrupt()` — the real-life example from this chapter
- `drivers/net/*`: Network card interrupt handlers (e.g., `e1000_intr()`)

### F. Runtime behavior
The handler is non-reentrant by default: while handler X is running for IRQ N, IRQ N is masked on all CPUs. Other IRQs remain enabled (unless `IRQF_DISABLED` is set).

### G. Debugging view
```bash
# Check if your handler is being called
watch -n1 cat /proc/interrupts   # Monitor interrupt counts

# Trace IRQ handlers
echo 1 > /sys/kernel/debug/tracing/events/irq/irq_handler_entry/enable
cat /sys/kernel/debug/tracing/trace

# Check for spurious interrupts
dmesg | grep "nobody cared"   # Kernel warning for all-IRQ_NONE responses
```

### H. Interview lens
"Write a skeleton interrupt handler for a fictional device." / "What is `IRQ_NONE` and when do you return it?" / "Why is an interrupt handler not reentrant in Linux?"

### I. Memory hook
**"Handler = Check if mine -> Ack hardware -> Copy data -> Signal bottom half -> Return IRQ_HANDLED"**

---

## 6.4 Interrupt Context

### A. What it is
The mode of kernel execution when running an interrupt handler. Also called atomic context. Distinguished from process context (executing on behalf of a process).

### B. Why it exists
Interrupt handlers are not associated with any process. They preempt whatever was running. They must be treated differently from normal kernel code.

### C. Core mechanism

```
Process context:        Interrupt context:
- current = task        - current = interrupted task (MEANINGLESS)
- can sleep             - CANNOT sleep
- can block             - CANNOT block
- can reschedule        - CANNOT reschedule
- full stack space      - limited stack (1 page = 4KB)
- slow is OK            - must be FAST
```

The `in_interrupt()` macro checks a per-CPU `preempt_count` field. The interrupt count portion is incremented when entering interrupt context and decremented when leaving. If the interrupt count portion is nonzero, you are in interrupt context.

### D. Checking context

```c
#include <linux/hardirq.h>

in_interrupt()  /* nonzero = ANY interrupt context (hardirq OR softirq/bottom half) */
in_irq()        /* nonzero = in hardirq handler specifically */
/* Process context check: */
if (!in_interrupt()) { /* we are in process context, safe to sleep */ }
```

### E. Source code orientation
- `include/linux/hardirq.h`: `in_interrupt()`, `in_irq()` macros
- `include/linux/preempt.h`: `preempt_count` layout (bits for hardirq, softirq, preempt)

### F. Runtime behavior
The interrupt stack (when configured) is a per-CPU 1-page stack. When entering interrupt context, the stack pointer switches to this per-CPU stack. On return, it switches back.

### G. Debugging view
```bash
# Check for sleeping-in-atomic violations:
dmesg | grep "BUG: scheduling while atomic"
dmesg | grep "BUG: spinlock"

# Lockdep will catch many interrupt context violations:
# CONFIG_LOCKDEP=y in kernel config
```

### H. Interview lens
"What is interrupt context? What can't you do in it?" / "What does `in_interrupt()` return and when is it useful?"

### I. Memory hook
**"Interrupt context = NO current, NO sleep, NO schedule, tiny stack, FAST only"**

---

## 6.5 Interrupt Control Functions

### A. What it is
A family of functions to programmatically disable/enable interrupt delivery, used for synchronization.

### B. Why it exists
Disabling interrupts on the local CPU ensures that no interrupt handler can preempt a critical section on that CPU. Combined with spin locks (which protect against other CPUs), this provides complete mutual exclusion.

### C. Core mechanism

```
LOCAL CPU control:
  local_irq_disable()  -> cli (x86 asm) -> clears IF flag
  local_irq_enable()   -> sti (x86 asm) -> sets IF flag
  local_irq_save(f)    -> pushf; cli (save flags reg, then cli)
  local_irq_restore(f) -> popf (restore flags reg exactly)

SPECIFIC LINE control:
  disable_irq(N)        -> mask N in PIC/APIC + wait for handler to finish
  disable_irq_nosync(N) -> mask N in PIC/APIC only
  enable_irq(N)         -> unmask N (only if disable count reaches 0)
  synchronize_irq(N)    -> wait for running handler on N to complete
```

**Nesting of disable_irq/enable_irq:**
```
disable_irq(5)     # disable count = 1, line masked
disable_irq(5)     # disable count = 2, still masked
enable_irq(5)      # disable count = 1, still masked
enable_irq(5)      # disable count = 0, LINE UNMASKED
```

### D. Important detail: cli() removal
The old global `cli()` that disabled interrupts on ALL CPUs was removed in 2.5. Modern code must use:
- `local_irq_disable()` (local) + `spin_lock()` (cross-CPU) together
- This forces drivers to implement proper fine-grained locking

### E. Source code orientation
- `arch/x86/include/asm/irqflags.h`: `local_irq_disable()`, `local_irq_enable()` inline asm
- `arch/x86/include/asm/system.h`: Flag save/restore macros
- `kernel/irq/manage.c`: `disable_irq()`, `enable_irq()`, `synchronize_irq()`

### F. Common mistakes
```c
/* WRONG: */
local_irq_disable();
/* ... */
local_irq_enable(); /* DANGEROUS: what if interrupts were already off? */

/* RIGHT: */
unsigned long flags;
local_irq_save(flags);
/* ... */
local_irq_restore(flags); /* always safe */
```

### G. Interview lens
"What's the difference between `local_irq_disable()` and `disable_irq()`?" / "Why is `local_irq_save()` safer than `local_irq_disable()`?" / "How do you protect shared data between an interrupt handler and process context?"

### H. Memory hook
**"`local_irq_*` = local CPU. `disable_irq(N)` = system-wide specific line. `save/restore` = safe nesting."**

---

# SECTION 7: INTERVIEW CHEAT SHEET

## Beginner Questions

**Q: What is an interrupt?**
- **30-second answer**: An interrupt is an asynchronous signal from hardware to the CPU indicating that the hardware needs attention. The CPU stops what it's doing, saves its state, and runs the registered interrupt handler.
- **Trap**: Don't confuse with exceptions (synchronous) or polling.

**Q: What is an interrupt handler?**
- **30-second answer**: A C function registered by a device driver, called by the kernel when the associated IRQ fires. It runs in interrupt context, must be fast, cannot sleep, and must acknowledge the hardware.

**Q: What is IRQ 0? IRQ 1?**
- **Answer**: IRQ 0 = system timer. IRQ 1 = keyboard. (Classic PC architecture)

---

## Intermediate Questions

**Q: Why can't you sleep in an interrupt handler?**
- **2-minute answer**: Interrupt context is not associated with any process. Sleeping requires calling `schedule()`, which performs a context switch — switching from the current task to another. But there's no "interrupt task" to switch away from; interrupts preempt whatever was running. There is no mechanism to save "interrupt state" into a task struct and resume it. Attempting to sleep corrupts the interrupted task's state and causes kernel panics or deadlocks.

**Q: What is the difference between top half and bottom half?**
- **Answer**: The top half is the interrupt handler itself — runs immediately in interrupt context, does only time-critical work (acknowledge hardware, copy data from small buffers). The bottom half runs later with interrupts enabled in a more permissive context. This split exists because hardware needs fast acknowledgment but processing (e.g., protocol stack processing for network packets) takes too long to do in interrupt context.

**Q: What does `IRQF_SHARED` do and what are the requirements when using it?**
- **Answer**: It allows multiple handlers to share a single IRQ line. Requirements: (1) ALL handlers on the line must set `IRQF_SHARED`, (2) each must pass a unique non-NULL `dev` pointer to `request_irq()`, (3) each handler must check its hardware status register to determine if its device caused the interrupt.

**Q: What is the difference between `local_irq_disable()` and `disable_irq(N)`?**
- **Answer**: `local_irq_disable()` disables ALL interrupts on the local CPU only. `disable_irq(N)` disables a specific IRQ line N system-wide across all CPUs. The former is a CPU flag operation; the latter is an interrupt controller operation.

**Q: Why does `request_irq()` sleep and where must it be called from?**
- **Answer**: `request_irq()` creates entries in `/proc/irq/`, which calls `kmalloc()` internally. `kmalloc()` with `GFP_KERNEL` can sleep (waiting for memory). Therefore, `request_irq()` must be called from process context where sleeping is allowed — never from interrupt context or while holding a spin lock with interrupts disabled.

---

## Advanced Questions

**Q: What is the execution path of an interrupt from hardware to the handler?**
- **Full answer**: Device -> interrupt controller -> CPU pin -> CPU saves state (disables interrupts) -> jumps to IDT entry for that IRQ -> assembly stub saves `pt_regs`, calls `do_IRQ()` -> `do_IRQ()` acknowledges interrupt, calls `handle_IRQ_event()` -> `handle_IRQ_event()` optionally re-enables interrupts, loops through all `irqaction` entries calling each handler -> returns `IRQ_HANDLED`/`IRQ_NONE` -> `do_IRQ()` returns -> `ret_from_intr()` checks `need_resched` -> possibly calls `schedule()` -> restores registers -> resumes interrupted code.

**Q: How does the kernel detect spurious interrupts?**
- **Answer**: When `handle_IRQ_event()` calls all handlers on a shared line and ALL return `IRQ_NONE`, the kernel knows no registered device claimed the interrupt. This is logged as a spurious interrupt. The kernel may disable the line after too many spurious interrupts.

**Q: What is the interrupt stack and why was it added in 2.6?**
- **Answer**: A per-CPU, 1-page (4KB on 32-bit) stack dedicated to interrupt handlers, separate from the interrupted process's kernel stack. Added in 2.6 as an option when stack size was reduced from 2 pages to 1 page. Although smaller in total, handlers get the full page rather than sharing with the process stack, improving reliability and preventing stack overflows in interrupt handlers.

**Q: What happened to the global `cli()`/`sti()` functions?**
- **Answer**: They were deprecated in 2.5 and removed. `cli()` globally disabled interrupts on all CPUs. Its removal forced drivers to use proper fine-grained locking: `local_irq_disable()` (or `local_irq_save()`) combined with spin locks. Fine-grained locks are faster (less contention) and the code is simpler and more correct.

---

## Scenario-Based Questions

**Q: You have a driver for a device on IRQ 5. You're unloading the module. What do you call and in what order?**
- **Answer**: Call `free_irq(5, my_dev_ptr)` from process context (e.g., the module's `exit` function or device's `remove` function). Before calling `free_irq()`, ensure the device hardware is stopped so no new interrupts fire. `free_irq()` removes the handler from the `irqaction` chain; if it's the last handler, it disables the IRQ line.

**Q: Your interrupt handler is running but the device is shared with another device. How do you know if your device caused the interrupt?**
- **Answer**: Read a hardware status register (usually a memory-mapped I/O register or an I/O port). The device hardware maintains a flag (e.g., "interrupt pending" bit) that the driver clears after reading. If the bit is not set, your device didn't cause it — return `IRQ_NONE` immediately.

**Q: You need to protect a data structure accessed both from an interrupt handler and from a kernel thread. What synchronization do you use?**
- **Answer**: Use a spin lock with interrupt disabling: `spin_lock_irqsave(&lock, flags)` / `spin_unlock_irqrestore(&lock, flags)`. The spin lock prevents concurrent access from another CPU; disabling local interrupts prevents the interrupt handler on THIS CPU from preempting the kernel thread's critical section. Using just `spin_lock()` is insufficient because the interrupt handler could preempt the thread, try to acquire the same lock, and deadlock.

---

# SECTION 8: KERNEL DEVELOPER NOTES

## A. Frequently Used APIs

| API | Context | Sleepable? | Notes |
|---|---|---|---|
| `request_irq()` | Process only | YES (internally calls kmalloc) | Must not be called from IRQ context |
| `free_irq()` | Process only | Yes | Must match `dev` cookie exactly |
| `local_irq_save(flags)` | Any | No | Preferred over `local_irq_disable()` for safety |
| `local_irq_restore(flags)` | Any | No | Must be in same function as save (SPARC stack issue) |
| `local_irq_disable()` | Any | No | Dangerous if irqs already disabled |
| `local_irq_enable()` | Any | No | Dangerous: unconditionally enables |
| `disable_irq(N)` | Any | No (but waits for handler) | Blocks until handler completes |
| `disable_irq_nosync(N)` | Any | No | Doesn't wait; potential race |
| `enable_irq(N)` | Any | No | Nested: only enables when count=0 |
| `synchronize_irq(N)` | Process preferred | No (spins) | Wait for handler to exit |
| `in_interrupt()` | Any | No | Check context: 0 = process context |
| `in_irq()` | Any | No | Check hardirq specifically |
| `irqs_disabled()` | Any | No | Are local interrupts off? |

## B. Important Structs/Fields

```c
/* irqaction: describes one registered interrupt handler */
struct irqaction {
    irq_handler_t    handler;      /* function pointer to handler */
    unsigned long    flags;        /* IRQF_* flags */
    const char       *name;        /* device name (/proc/interrupts) */
    void             *dev_id;      /* unique cookie for shared lines */
    struct irqaction *next;        /* next handler on this IRQ line */
    int              irq;          /* IRQ number */
    irq_handler_t    thread_fn;    /* threaded IRQ handler (if any) */
    struct task_struct *thread;    /* kernel thread for threaded IRQ */
    unsigned long    thread_flags; /* IRQTF_* flags */
};

/* pt_regs: register snapshot at time of interrupt */
struct pt_regs {
    /* architecture-specific register values */
    /* saved by assembly entry stub */
    /* passed to do_IRQ(), available to handlers via dev parameter */
};
```

## C. Important Source Files

| File | Purpose |
|---|---|
| `include/linux/interrupt.h` | `request_irq()`, `free_irq()`, `IRQF_*` flags, `irq_handler_t`, `irqreturn_t` |
| `include/linux/hardirq.h` | `in_interrupt()`, `in_irq()`, `in_softirq()` |
| `kernel/irq/manage.c` | `request_irq()`, `free_irq()`, `setup_irq()`, `disable_irq()`, `enable_irq()` |
| `kernel/irq/handler.c` | `handle_IRQ_event()` |
| `arch/x86/kernel/entry_64.S` | Assembly IRQ entry stubs, `ret_from_intr` |
| `arch/x86/kernel/irq.c` | `do_IRQ()`, `show_interrupts()` |
| `arch/x86/include/asm/irqflags.h` | `local_irq_disable/enable/save/restore` inline asm |
| `drivers/char/rtc.c` | Real-world example: `rtc_interrupt()` |
| `fs/proc/interrupts.c` | `/proc/interrupts` |

## D. Relevant Kernel Directories

```
kernel/irq/          Core IRQ management (architecture-independent)
arch/x86/kernel/     x86-specific: do_IRQ, entry stubs, IDT setup
arch/x86/include/asm/  x86 IRQ headers
include/linux/       interrupt.h, hardirq.h
drivers/char/        rtc.c (example ISR)
drivers/net/         Network driver ISRs
fs/proc/             /proc/interrupts
```

## E. Debugging Commands/Tools

```bash
# Monitor interrupt counts live
watch -n1 cat /proc/interrupts

# See IRQ-to-CPU affinity
cat /proc/irq/N/smp_affinity

# Kernel trace: IRQ handler entry/exit
echo 1 > /sys/kernel/debug/tracing/events/irq/irq_handler_entry/enable
echo 1 > /sys/kernel/debug/tracing/events/irq/irq_handler_exit/enable
cat /sys/kernel/debug/tracing/trace

# Latency tracer (find IRQ latency)
echo irqsoff > /sys/kernel/debug/tracing/current_tracer

# Check for spurious interrupt warnings
dmesg | grep "nobody cared"
dmesg | grep "Disabling IRQ"

# perf: profile interrupt handling
perf stat -e irq:irq_handler_entry sleep 10

# Lockdep: catches sleeping-in-atomic, wrong lock context
# Requires CONFIG_LOCKDEP=y, CONFIG_DEBUG_ATOMIC_SLEEP=y
dmesg | grep "BUG: scheduling while atomic"
dmesg | grep "BUG: spinlock"
```

## F. Common Mistakes Engineers Make

1. **Calling `request_irq()` from interrupt context** — It sleeps! Causes scheduling-while-atomic.

2. **Not initializing hardware before `request_irq()`** — Handler fires before device is ready.

3. **Using `local_irq_enable()` after `local_irq_disable()` unconditionally** — Use `save/restore` instead.

4. **Calling a sleeping function from an interrupt handler** — `kmalloc(GFP_KERNEL)`, `mutex_lock()`, etc. Use `GFP_ATOMIC` or spin locks.

5. **Passing NULL for `dev` on shared interrupt lines** — `free_irq()` becomes ambiguous.

6. **Not checking hardware status on shared lines** — Handler incorrectly processes interrupts for another device.

7. **Using `disable_irq()` on a PCI shared interrupt line** — Disables all devices on that line.

8. **Allocating large arrays on the interrupt stack** — 4KB limit; stack overflow corrupts adjacent memory.

9. **Forgetting to match `enable_irq()` calls to `disable_irq()` calls** — Nested disable count leaves the line permanently masked.

10. **Using the old `cli()`/`sti()` pattern** — Removed in 2.5; must use `local_irq_*` + spin locks.

---

# SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

## The 20% That Gives 80% Understanding

### Must Memorize Exactly

```
request_irq(irq, handler, flags, name, dev)  -> returns 0 or -errno; CAN SLEEP
free_irq(irq, dev)                           -> must be process context; dev must match

IRQF_SHARED    -> share the IRQ line; dev MUST be unique and non-NULL
IRQF_DISABLED  -> run handler with ALL interrupts disabled

irqreturn_t:
  IRQ_HANDLED -> my device caused this interrupt
  IRQ_NONE    -> not my interrupt (essential for shared lines)

local_irq_save(flags) / local_irq_restore(flags) -> ALWAYS use these, not disable/enable

in_interrupt() -> nonzero = interrupt OR softirq context (CANNOT sleep)
in_irq()       -> nonzero = hardirq context only
```

### Conceptual Understanding Only (No memorization needed)

- Why interrupts exist: asynchrony, hardware is slow, polling wastes CPU
- Top/bottom half split: fast acknowledgment vs deferred processing
- Why context cannot sleep: no associated process to switch away from
- Why `cli()` was removed: force fine-grained locking, better SMP performance
- Why `request_irq()` sleeps: creates `/proc/irq` entry via `kmalloc`
- Interrupt stack: per-CPU, 1 page, added to cope with reduced kernel stack size

### Easy to Confuse

| Item A | Item B | Distinction |
|---|---|---|
| `local_irq_disable()` | `disable_irq(N)` | Local CPU all IRQs vs system-wide specific IRQ |
| `local_irq_disable()` | `local_irq_save()` | Unconditional vs state-preserving |
| `disable_irq()` | `disable_irq_nosync()` | Waits for handler vs doesn't wait |
| `in_interrupt()` | `in_irq()` | Any interrupt context vs hardirq only |
| `IRQ_NONE` | `IRQ_HANDLED` | Didn't handle vs handled |
| Exception | Interrupt | Synchronous (CPU-generated) vs asynchronous (hardware-generated) |
| Top half | Bottom half | Interrupt context, fast vs deferred, process-like context |

### 10-Minute Pre-Interview Revision

1. Interrupts: asynchronous hardware signals. IRQ number identifies device.
2. Handler prototype: `irqreturn_t f(int irq, void *dev)`
3. `request_irq()`: sleeps, process context only, returns 0 or error
4. Interrupt context: no sleep, no block, no schedule, tiny stack
5. Top half = fast, time-critical. Bottom half = deferred, Chapter 8.
6. Shared lines: `IRQF_SHARED` + unique non-NULL `dev` + check hardware status in handler
7. `local_irq_save/restore`: always prefer over `disable/enable` (safe nesting)
8. `disable_irq(N)`: system-wide, waits for running handler. `disable_irq_nosync()`: no wait.
9. `in_interrupt()` = 0 means process context = safe to sleep
10. Execution: HW -> IRQ controller -> CPU -> IDT -> `do_IRQ()` -> `handle_IRQ_event()` -> `ret_from_intr()`

---

# SECTION 10: SPACED-REPETITION FLASHCARDS

## Beginner Group

**Q: What is an interrupt?**
A: An asynchronous electrical signal from hardware to the CPU requesting kernel attention. Allows hardware to signal the CPU without requiring constant polling.

**Q: What is an IRQ line?**
A: An interrupt request line. A numbered signal path from hardware to the interrupt controller. IRQ 0 = system timer, IRQ 1 = keyboard on classic PC. Each identifies a specific device.

**Q: What function registers an interrupt handler?**
A: `request_irq(irq, handler, flags, name, dev)`. Returns 0 on success, negative errno on failure.

**Q: What function unregisters an interrupt handler?**
A: `free_irq(irq, dev)`. The `dev` parameter identifies which handler to remove on shared lines.

**Q: What are the two return values of an interrupt handler?**
A: `IRQ_HANDLED` (this device caused the interrupt) and `IRQ_NONE` (this device did not cause the interrupt). Also `IRQ_RETVAL(val)` macro.

**Q: What is interrupt context?**
A: The mode of kernel execution while running an interrupt handler. Cannot sleep, cannot block, cannot reschedule. Not associated with any process. Also called atomic context.

**Q: What is the top half of interrupt processing?**
A: The interrupt handler itself. Runs immediately in interrupt context. Performs only time-critical work: acknowledge hardware, copy data from small hardware buffers.

**Q: What is the bottom half of interrupt processing?**
A: Deferred work that runs later with interrupts enabled in a more permissive context (softirqs, tasklets, workqueues). Does the bulk of interrupt processing.

---

## Intermediate Group

**Q: Why can't you sleep in an interrupt handler?**
A: Interrupt context is not associated with a process. Sleeping requires `schedule()` which performs a context switch. There's no "interrupt task" to switch away from — the interrupt preempted whatever was running. No mechanism exists to save interrupt context state and resume it.

**Q: Why does `request_irq()` sleep?**
A: It creates `/proc/irq/<N>/<name>` entries, calling `proc_mkdir()` -> `proc_create()` -> `kmalloc(GFP_KERNEL)`. `kmalloc` with GFP_KERNEL can sleep while waiting for memory pages.

**Q: What are the three requirements for sharing an interrupt line?**
A: (1) All handlers must set `IRQF_SHARED`. (2) Each handler must pass a unique, non-NULL `dev` cookie. (3) Each handler must check hardware status to determine if its device generated the interrupt.

**Q: What does `IRQF_DISABLED` do?**
A: When set, the handler runs with ALL interrupts disabled on the local CPU. Without it, all interrupts except the current IRQ line are enabled while the handler runs.

**Q: What is the difference between `local_irq_disable()` and `local_irq_save()`?**
A: `local_irq_disable()` unconditionally disables interrupts. `local_irq_save(flags)` first saves the current interrupt enable state into `flags`, THEN disables. `local_irq_restore(flags)` restores the exact previous state. `save/restore` is safe to call even if interrupts were already disabled.

**Q: What is the difference between `disable_irq()` and `disable_irq_nosync()`?**
A: Both mask the specific IRQ line system-wide. `disable_irq()` additionally waits for any currently-executing handler on that line to complete before returning. `disable_irq_nosync()` returns immediately after masking. Use `disable_irq()` when you need to guarantee the handler isn't running.

**Q: What does `in_interrupt()` return and what does it mean?**
A: Returns nonzero if executing in ANY interrupt context (hardirq handler OR softirq/bottom-half handler). Returns zero if in process context. Check `if (!in_interrupt())` to confirm it's safe to sleep.

**Q: What does `in_irq()` return vs `in_interrupt()`?**
A: `in_irq()` returns nonzero only if specifically in a hardirq handler. `in_interrupt()` returns nonzero for hardirq OR softirq context.

**Q: Why is interrupt handler reentrancy NOT a concern in Linux?**
A: While a handler for IRQ N is executing, IRQ N is masked on ALL CPUs. So the same handler cannot be invoked again for a nested interrupt on the same line. The handler is effectively serialized with itself.

---

## Advanced Group

**Q: Describe the full execution path from hardware interrupt to `ret_from_intr()`.**
A: Device signals interrupt controller -> controller signals CPU -> CPU finishes instruction, saves IP/flags/CS, clears IF, jumps to IDT vector -> assembly stub saves all registers (pt_regs), calls `do_IRQ()` -> `do_IRQ()` acknowledges interrupt, calls `handle_IRQ_event()` -> iterates `irqaction` chain calling each handler -> checks `IRQF_SAMPLE_RANDOM`, calls `add_interrupt_randomness()` if set -> returns to `do_IRQ()` -> `do_IRQ()` returns to assembly `ret_from_intr()` -> checks `need_resched`, calls `schedule()` if appropriate -> restores registers -> resumes interrupted code.

**Q: Why was global `cli()`/`sti()` removed and what replaced it?**
A: Removed in kernel 2.5. `cli()` disabled interrupts on all CPUs — effectively a global lock. This was slow (contention) and hid SMP race conditions in drivers. Replacement: `local_irq_disable/save` (local CPU) + `spin_lock()` (cross-CPU mutual exclusion). Forces fine-grained, purpose-specific locking. Better performance, clearer semantics.

**Q: What is `irqaction` and what are its key fields?**
A: `struct irqaction` describes one registered interrupt handler. Key fields: `handler` (function pointer), `flags` (IRQF_*), `name` (device name for /proc/interrupts), `dev_id` (unique cookie for shared lines), `next` (linked list for shared handlers), `irq` (IRQ number), `thread_fn`/`thread` (for threaded IRQ support).

**Q: How does nesting work for `disable_irq()`/`enable_irq()`?**
A: The kernel maintains a disable count per IRQ line. Each `disable_irq()` call increments it; each `enable_irq()` decrements it. The line is only re-enabled (unmasked) when the count reaches zero. This allows multiple callers to independently disable/enable the same line without interfering.

**Q: What is the interrupt stack and how does it work?**
A: A per-CPU stack, 1 page (4KB on 32-bit), dedicated to interrupt handlers. Introduced in 2.6 when kernel stack size was reduced to 1 page. When an interrupt fires, the stack pointer switches to the per-CPU interrupt stack. Prevents interrupt handler stack overflow from corrupting the interrupted process's kernel stack.

**Q: How does `handle_IRQ_event()` handle `IRQF_SAMPLE_RANDOM`?**
A: After running all handlers, if any handler's `flags` field has `IRQF_SAMPLE_RANDOM` set, `add_interrupt_randomness(irq)` is called. This feeds the timing of the interrupt event into the kernel's entropy pool, providing genuine randomness for `/dev/random`.

---

## Scenario-Based Group

**Q: A kernel module calls `request_irq()` from `probe()`. Later `probe()` fails and returns an error. What must you do before returning?**
A: Call `free_irq(irq, dev)` to unregister the handler before returning the error. Failing to do so leaves a dangling handler registered to a device that failed to initialize, causing panics when the IRQ fires.

**Q: Two drivers share IRQ 11. Driver A's handler always returns `IRQ_HANDLED`. Driver B's handler is never called for its actual interrupts. What's wrong?**
A: Driver A is incorrectly returning `IRQ_HANDLED` for interrupts it didn't generate, consuming all interrupts on the line. Driver A must check its hardware status register and return `IRQ_NONE` if its device didn't cause the interrupt.

**Q: You need to update a linked list from both a timer bottom half and an interrupt handler. What synchronization primitives do you use in each location?**
A: In the interrupt handler (hardirq): use `spin_lock()` (interrupts are already disabled for this IRQ line). In the timer bottom half (softirq): use `spin_lock_bh()` to disable softirqs + protect against other CPUs. In process context code: use `spin_lock_irqsave()` to disable local interrupts + protect against other CPUs. The key insight: the right primitive depends on which contexts can concurrently access the data.

**Q: Your driver's `remove()` is called while an interrupt is pending. What must you do to avoid a use-after-free?**
A: Call `free_irq(irq, dev)` which (via `disable_irq()` semantics) waits for any running handler to complete before returning. Only after `free_irq()` returns is it safe to free device structures referenced by the handler.

**Q: `/proc/interrupts` shows IRQ 10 with count=0 but the device is supposed to be generating interrupts. How do you debug?**
A: (1) Verify `request_irq()` succeeded (check dmesg for errors). (2) Check if the IRQ line is shared and another handler is consuming it with `IRQ_HANDLED`. (3) Check hardware: is the device properly generating interrupts? Is the IRQ line connected correctly? (4) Check BIOS/ACPI IRQ routing. (5) Use `irqsoff` tracer to see if interrupts are being masked somewhere.

---

# SECTION 11: KNOWLEDGE GRAPH

## Backward Dependencies (What this chapter needs)

```
Chapter 7: Interrupts
    |
    +-- Chapter 4: Process Scheduling
    |       need_resched flag checked in ret_from_intr()
    |       schedule() called to preempt after interrupt return
    |       preempt_count tracks interrupt nesting
    |
    +-- Chapter 6: System Calls
    |       Exception mechanism (synchronous interrupt)
    |       IDT, INT instruction, kernel entry mechanism
    |       Process context concept
    |
    +-- Architecture (x86)
            IDT (Interrupt Descriptor Table)
            cli/sti instructions
            pt_regs structure
            entry_64.S / entry_32.S
```

## Forward Dependencies (What this chapter enables)

```
Chapter 7: Interrupts
    |
    +-- Chapter 8: Bottom Halves and Deferring Work
    |       Top half defers work to softirqs, tasklets, workqueues
    |       Bottom half mechanism is the OTHER half of interrupt handling
    |
    +-- Chapter 9: Kernel Synchronization Introduction
    |       Interrupt control + spin locks = complete mutual exclusion
    |       local_irq_disable() is a synchronization primitive
    |
    +-- Chapter 10: Kernel Synchronization Methods
    |       spin_lock_irqsave() = spin lock + local_irq_save combined
    |       Interrupt context restrictions determine which locks to use
    |
    +-- Chapter 11: Timers and Time Management
    |       Timer interrupt (IRQ 0) is the fundamental time-keeping event
    |       mod_timer() used in interrupt handlers (seen in RTC example)
    |
    +-- Chapter 12: Memory Management
            kmalloc(GFP_ATOMIC) for allocation in interrupt context
            GFP_KERNEL cannot be used (would sleep)
```

## Cross-Subsystem Interactions

```
Interrupt Subsystem
    |
    +-- Driver Model (drivers/*)
    |       Device drivers own their interrupt handlers
    |       probe() calls request_irq(); remove() calls free_irq()
    |
    +-- /proc VFS (fs/proc/)
    |       /proc/interrupts: real-time interrupt statistics
    |       /proc/irq/N/: per-IRQ settings (affinity, etc.)
    |
    +-- Random Number Generator (drivers/char/random.c)
    |       IRQF_SAMPLE_RANDOM -> add_interrupt_randomness()
    |       Interrupt timing provides entropy for /dev/random
    |
    +-- SMP/CPU Hotplug
    |       disable_irq() is system-wide (all CPUs)
    |       local_irq_* is per-CPU
    |       IRQ affinity: which CPU handles which IRQ
    |
    +-- APIC subsystem (arch/x86/kernel/apic/)
    |       Modern interrupt controller replacing legacy PIC
    |       Supports MSI (message-signaled interrupts) for PCIe
    |
    +-- Power Management
            Interrupts drive wakeup from sleep states
            Suspend/resume must manage IRQ state
```

## Important Chains

```
INTERRUPT FIRING CHAIN:
HW signal -> IRQ controller -> CPU pin -> IDT -> entry_64.S
-> do_IRQ() -> handle_IRQ_event() -> irqaction->handler()
-> ret_from_intr() -> [schedule() if needed] -> resume

REGISTRATION CHAIN:
driver probe() -> request_irq() -> setup_irq()
-> alloc irqaction -> link into irq_desc->action chain
-> create /proc/irq entry

SYNCHRONIZATION CHAIN:
spin_lock_irqsave(lock, flags)
= local_irq_save(flags) + spin_lock(lock)
-> prevents: local interrupt preemption + cross-CPU access

SPURIOUS DETECTION CHAIN:
all handlers return IRQ_NONE
-> kernel notes spurious interrupt
-> after threshold: disable_irq + dmesg warning "nobody cared"
```

## Where This Chapter Sits in the Kernel Big Picture

```
USER SPACE
    |  system calls (Chapter 6)
    v
KERNEL SPACE
    Process Scheduler (Chapter 4) <---+
    Memory Manager (Chapter 12)       |
    VFS (Chapter 13)                  |
    Network Stack                     |
    |                                 |
    +-- INTERRUPT SUBSYSTEM <---------+
    |   (Chapter 7)          ret_from_intr may call schedule()
    |   Hardware Events
    |   IRQ Handler Registration
    |   Interrupt Context Management
    |   |
    +-- BOTTOM HALF SUBSYSTEM (Chapter 8)
        Softirqs, Tasklets, Workqueues

HARDWARE
    Devices -> IRQ lines -> Interrupt Controller -> CPU
```

---

# SECTION 12: FINAL RETENTION FRAMEWORK

## 5-Minute Review

Read these bullet points once, eyes closed, recite from memory:

1. Interrupt = async hardware signal. Polling wastes CPU. Interrupts are event-driven.
2. Handler prototype: `irqreturn_t f(int irq, void *dev)`. Returns `IRQ_HANDLED` or `IRQ_NONE`.
3. `request_irq()` sleeps. Never call from interrupt context. Returns 0 or -errno.
4. Interrupt context: NO sleep, NO block, NO schedule, tiny stack.
5. Top half = fast, ack hardware. Bottom half = deferred, does real work.
6. Shared lines: `IRQF_SHARED` + unique `dev` + check hardware status register.
7. `local_irq_save/restore`: safe nesting. `disable_irq(N)`: waits for handler to finish.
8. `in_interrupt()` == 0 means process context, safe to sleep.
9. Execution path: HW -> IDT -> `do_IRQ()` -> `handle_IRQ_event()` -> `ret_from_intr()`.
10. Old `cli()`: removed in 2.5. Use `local_irq_*` + spin locks.

---

## 30-Minute Review

Work through these topics in order. For each, write a 3-sentence explanation from memory:

1. What is an interrupt and how does it physically reach the CPU?
2. Draw the interrupt execution path from hardware to handler return.
3. Explain interrupt context vs process context with 3 specific differences.
4. Explain top half / bottom half with the network card example.
5. Explain `request_irq()` parameters, return value, and why it sleeps.
6. Explain the three requirements for shared interrupt lines.
7. Explain `local_irq_save/restore` vs `local_irq_disable/enable` — when to use each.
8. Explain `disable_irq()` vs `disable_irq_nosync()` — what each guarantees.
9. What are the rules for writing an interrupt handler (atomic context rules)?
10. How does the kernel detect spurious interrupts?

---

## 2-Hour Deep Review

### Phase 1: Read the RTC handler code (30 min)
Find `rtc_interrupt()` in `drivers/char/rtc.c`. Understand every line:
- Why `spin_lock` before accessing `rtc_irq_data`
- What `CMOS_READ(RTC_INTR_FLAGS)` does
- Why `wake_up_interruptible()` is safe here (it doesn't sleep — it wakes others)
- Why `IRQ_HANDLED` is always returned
- What `kill_fasync()` does for async notification

### Phase 2: Read `handle_IRQ_event()` (30 min)
In `kernel/irq/handler.c`. Understand:
- The initial `local_irq_enable_in_hardirq()` call (why re-enable?)
- The `do { ... } while (action)` loop
- `IRQ_WAKE_THREAD` handling
- `add_interrupt_randomness()` call
- Final `local_irq_disable()` before return

### Phase 3: Read `do_IRQ()` (20 min)
In `arch/x86/kernel/irq.c`. Understand:
- How the IRQ number is extracted from `pt_regs`
- `mask_and_ack_8259A()` / APIC equivalent
- Call to `handle_IRQ_event()`

### Phase 4: Study `request_irq()` and `irqaction` (30 min)
In `kernel/irq/manage.c` and `include/linux/interrupt.h`:
- `struct irqaction` all fields
- How `setup_irq()` adds to the chain
- The proc entry creation path

---

## Source Code Exploration Tasks

These are specific, practical tasks to solidify understanding:

1. **Find and read** `arch/x86/kernel/entry_64.S`: Locate the `common_interrupt` label. Observe how registers are saved and `do_IRQ` is called.

2. **Find and trace** `kernel/irq/manage.c:request_irq()`. Follow the call chain to `__setup_irq()`. Find where the `irqaction` is allocated and where it's added to the chain.

3. **Read** `kernel/irq/handler.c:handle_IRQ_event()` completely. Notice the re-enable logic and the loop over the action chain.

4. **Find** `include/linux/interrupt.h`. List every `IRQF_*` flag defined there. Note which ones the chapter discusses and which are newer additions.

5. **Look at** `/proc/interrupts` on a live system. Identify: shared IRQs, IRQ 0 (timer), count columns per CPU, controller type (APIC vs PIC).

6. **Find** `arch/x86/include/asm/irqflags.h`. Observe the inline assembly for `local_irq_disable()`, `local_irq_enable()`, and `local_irq_save()`. Confirm they map to `cli`/`sti`/`pushf+cli`.

7. **Find** a real driver (e.g., `drivers/net/ethernet/intel/e1000/e1000_main.c`). Find its `request_irq()` call and its interrupt handler. Identify: what flags are used, does it check hardware status, what does the top half do, where is work deferred?

8. **Find** `kernel/irq/manage.c:disable_irq()` and `synchronize_irq()`. Understand how `synchronize_irq()` polls for the handler to finish.

---

# SECTION 13: WHAT I MUST REMEMBER FOREVER

## Most Important Concepts

1. **Interrupts are asynchronous hardware signals** that preempt whatever code is running. They are the primary mechanism for hardware-to-kernel communication. The alternative (polling) wastes CPU.

2. **Interrupt context cannot sleep, block, or call the scheduler** because it is not associated with any process. This is the single most important rule for interrupt handler development.

3. **Top half / bottom half is the fundamental trade-off**: fast acknowledgment (top half, interrupt context) vs. complete processing (bottom half, deferred). Every non-trivial interrupt handler uses this split.

4. **`request_irq()` sleeps** — never call from interrupt context. This bites every new kernel developer at least once.

5. **Shared interrupt lines require `IRQF_SHARED`, unique `dev`, and hardware status checking** in every handler.

## Most Interview-Relevant Facts

- Handler prototype: `irqreturn_t handler(int irq, void *dev)`
- `request_irq()` is sleepable; must be called from process context
- `IRQ_NONE` exists for shared lines; enables spurious interrupt detection
- `local_irq_save/restore` > `local_irq_disable/enable` for safe nesting
- `disable_irq(N)` = system-wide + waits; `disable_irq_nosync(N)` = no wait
- `in_interrupt()` == 0 means process context (safe to sleep)
- `cli()`/`sti()` removed in 2.5; replaced by `local_irq_*` + spin locks
- Interrupt stack: 1 page per CPU (4KB on 32-bit), separate from process stack

## Common Conceptual Traps

| Trap | Correct Understanding |
|---|---|
| "Interrupt handlers are reentrant" | WRONG. Same IRQ line is masked while handler runs. Non-reentrant by design. |
| "`local_irq_disable()` protects against all concurrent access" | WRONG. Only protects against local CPU. Other CPUs still need spin locks. |
| "`disable_irq()` only affects the current CPU" | WRONG. It masks the IRQ line system-wide in the interrupt controller. |
| "You can call any kernel function from an interrupt handler" | WRONG. Cannot call any function that can sleep (GFP_KERNEL, mutex, etc.). |
| "`in_interrupt()` only returns nonzero in hardirq handlers" | WRONG. Returns nonzero in softirq/bottom-half context too. Use `in_irq()` for hardirq-only check. |
| "`free_irq()` can be called from interrupt context" | WRONG. Must be called from process context. |
| "Shared handlers are bad; avoid them" | WRONG. All PCI devices MUST support sharing by spec. Sharing is normal and expected. |

## One-Liner Mental Hooks

- **Interrupt** = "Hardware doorbell. CPU answers immediately."
- **IRQ handler** = "Fast, atomic, no sleeping, runs in interrupt context."
- **Top half** = "Triage nurse: fast stabilization only."
- **Bottom half** = "Doctor: full treatment, runs later."
- **`request_irq()`** = "Claim a doorbell. Sleeps. Process context only."
- **`IRQF_SHARED`** = "Party line: everyone must check if it's for them."
- **`local_irq_save`** = "Save the lock state before locking. Always."
- **`disable_irq(N)`** = "Silence a specific bell, system-wide, wait for last ring to finish."
- **`in_interrupt()`** = "Am I atomic? If yes, don't even think about sleeping."
- **Interrupt context** = "No process, no sleep, no excuses, be fast."

---

*End of Chapter 7 Study Notes*
*Source: Linux Kernel Development (Robert Love) - Chapter 7*
*Generated for high-retention kernel engineering study*
