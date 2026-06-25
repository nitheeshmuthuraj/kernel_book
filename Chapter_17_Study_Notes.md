# Chapter 17: Devices and Modules — Complete High-Retention Study Notes

---

## SECTION 1: CHAPTER SNAPSHOT

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        CHAPTER 17 SNAPSHOT TABLE                            │
├──────────────────────────┬──────────────────────────────────────────────────┤
│ Chapter Name             │ Devices and Modules                              │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Primary Subsystem/Theme  │ Device Model, Module Infrastructure, sysfs       │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Why This Chapter Matters │ Every device driver author must understand        │
│                          │ modules, kobjects, and sysfs. This is the         │
│                          │ plumbing behind ALL device drivers in Linux.      │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Top 10 Kernel Terms      │ 1. kobject                                        │
│                          │ 2. ktype (kobj_type)                              │
│                          │ 3. kset                                           │
│                          │ 4. kref (reference counting)                      │
│                          │ 5. sysfs                                          │
│                          │ 6. module_init / module_exit                      │
│                          │ 7. EXPORT_SYMBOL / EXPORT_SYMBOL_GPL              │
│                          │ 8. module_param                                   │
│                          │ 9. uevent (kobject_uevent)                        │
│                          │ 10. kbuild / Kconfig                              │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Top APIs / Structs /     │ struct kobject, struct kobj_type, struct kset,    │
│ Files                    │ struct kref, struct attribute, struct sysfs_ops,  │
│                          │ module_init(), module_exit(), kobject_get/put(),  │
│                          │ kobject_add/del(), sysfs_create_file(),           │
│                          │ kobject_uevent(), EXPORT_SYMBOL()                 │
│                          │ Files: <linux/kobject.h>, <linux/module.h>,       │
│                          │        <linux/kref.h>, <linux/sysfs.h>,           │
│                          │        lib/kobject.c, fs/sysfs/                   │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Prerequisites            │ Ch 12 (VFS/dentry), Ch 13 (Filesystems),         │
│                          │ Ch 14 (Block I/O), Ch 10 (Synchronization),       │
│                          │ Basic C struct embedding, atomic operations       │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ Most Interview-Relevant  │ • Difference between block/char/network devices   │
│ Topics                   │ • How modules load/unload (insmod vs modprobe)    │
│                          │ • kobject hierarchy and reference counting         │
│                          │ • ktype vs kset distinction                        │
│                          │ • sysfs layout and attribute conventions           │
│                          │ • EXPORT_SYMBOL vs EXPORT_SYMBOL_GPL              │
│                          │ • uevent / hotplug notification pipeline           │
│                          │ • module_param() usage and sysfs integration      │
└──────────────────────────┴──────────────────────────────────────────────────┘
```

---

## SECTION 2: CHAPTER SUMMARY

### 2.1 Device Types

**What is it?**
Linux (following Unix tradition) classifies every device into one of three fundamental types: block devices (blkdevs), character devices (cdevs), and network devices. A fourth practical type is miscellaneous devices (miscdevs), which are simplified character devices.

**Why does it exist?**
The classification provides a unified abstraction so that user-space programs can interact with hardware in a consistent, predictable manner. By categorizing devices, the kernel can route I/O appropriately (sequential streams vs. random-access blocks vs. network packets).

**Where is it used?**
- Block devices: hard drives, SSDs, flash memory — accessed via block device nodes, mounted as filesystems
- Character devices: keyboards, mice, serial ports, pseudo-devices — accessed directly via character device nodes
- Network devices: Ethernet adapters, Wi-Fi cards — accessed via the socket API (NOT device nodes)
- Miscdevs: simplified char devices for simple drivers

**What breaks if misunderstood?**
Confusing device types leads to writing the wrong driver framework. A character driver framework for a block device would produce a non-seekable, stream-only interface — completely unusable for a filesystem.

**Interview relevance:**
"Why don't network devices use device nodes like block and character devices?" — tests understanding of Unix's "everything is a file" principle and its intentional violation for network devices.

---

### 2.2 Kernel Modules

**What is it?**
A module is a relocatable ELF object (`.ko` file) that can be loaded into and removed from the running kernel at runtime without rebooting. It is a self-contained binary containing code, data, and metadata (init/exit entry points, license, author, parameters).

**Why does it exist?**
Modules allow a minimal base kernel image with optional functionality loaded on demand. They also enable:
- Hot-plug response: load a USB driver when a USB device is inserted
- Faster development cycle: no reboot needed to test driver changes
- Reducing memory footprint: only load what is needed

**Where is it used?**
Device drivers, filesystems, network protocols — virtually any kernel subsystem can be modularized.

**What breaks if misunderstood?**
- Forgetting to export symbols used by another module causes linker errors at load time
- Not cleaning up in `module_exit()` causes resource leaks that persist until reboot
- Loading non-GPL modules taints the kernel, reducing credibility of bug reports and blocking access to GPL-only symbols

**Interview relevance:**
"Walk me through what happens when you run `modprobe fishing`." — tests understanding of dependency resolution, symbol linking, init function invocation.

---

### 2.3 Module Building (kbuild)

**What is it?**
The kbuild system is the kernel's Makefile-based build infrastructure for modules. It uses `obj-m`, `obj-y`, and `obj-$(CONFIG_FOO)` directives to conditionally compile modules or built-in code.

**Why does it exist?**
Before kbuild, module compilation was error-prone and inconsistent. Kbuild standardizes the process, enabling out-of-tree builds, multi-file modules, and Kconfig-driven conditional compilation.

**Key mechanics:**
- `obj-m += fishing.o` — build as a module
- `obj-y += fishing.o` — build into the kernel image
- `obj-$(CONFIG_FISHING_POLE) += fishing.o` — conditional on Kconfig option
- Multi-file: `fishing-objs := fishing-main.o fishing-line.o`
- Out-of-tree: `make -C /kernel/source SUBDIRS=$PWD modules`

**Interview relevance:**
"How do you add a new driver to the kernel build system?" — tests kbuild, Kconfig, Makefile knowledge.

---

### 2.4 Module Parameters

**What is it?**
A framework allowing drivers to expose global variables as parameters that can be set at module load time (via `insmod`/`modprobe`) or at boot time (via kernel command line), and that also appear as files in sysfs under `/sys/module/<name>/parameters/`.

**Key API:**
- `module_param(name, type, perm)` — basic parameter
- `module_param_named(name, variable, type, perm)` — different external/internal names
- `module_param_string(name, string, len, perm)` — copy string into char array
- `module_param_array(name, type, nump, perm)` — comma-separated list into array
- `MODULE_PARM_DESC(name, description)` — documentation

**Interview relevance:**
"How do you pass configuration to a kernel module?" and "Where do module parameters appear in the filesystem?"

---

### 2.5 Exported Symbols

**What is it?**
Modules are dynamically linked. Only explicitly exported symbols are accessible to other modules. `EXPORT_SYMBOL(func)` exports to all modules; `EXPORT_SYMBOL_GPL(func)` exports only to GPL-licensed modules.

**Why does it exist?**
The kernel enforces a clear API boundary. Without explicit export, functions remain internal to their compilation unit. This prevents accidental coupling and allows GPL license enforcement at the linker level.

**What breaks if misunderstood?**
Using a kernel function from a module without it being exported causes an `Unknown symbol` error at `insmod` time, and the module fails to load.

**Interview relevance:**
"What is the difference between `EXPORT_SYMBOL` and `EXPORT_SYMBOL_GPL`?" — tests knowledge of kernel ABI and GPL enforcement.

---

### 2.6 The Device Model and kobjects

**What is it?**
The unified device model (new in 2.6) is a structured, hierarchical representation of all devices, buses, and drivers in the system. Its central building block is the `kobject` (kernel object), which provides reference counting, naming, and parent-child relationships to any kernel data structure that embeds it.

**Why does it exist?**
The original motivation was power management: to power down devices safely, the kernel needs an accurate tree showing which device connects to which bus. Powering down must be leaf-first (USB mouse before USB controller before PCI bus). A secondary benefit became sysfs.

**Kobject fields:**
- `name` — the kobject's name (sysfs directory name)
- `parent` — pointer to parent kobject (tree structure)
- `kset` — collection this kobject belongs to
- `ktype` — type defining shared behavior
- `sd` — sysfs_dirent (the inode in sysfs)
- `kref` — reference count

**Interview relevance:**
"What is a kobject and why is it embedded in other structures rather than used standalone?" — tests understanding of composition-based OOP in the kernel.

---

### 2.7 Ktypes

**What is it?**
A `kobj_type` (ktype) defines the shared behavior for a family of kobjects. It contains:
- `release()` — destructor called when refcount reaches zero
- `sysfs_ops` — show/store methods for reading/writing sysfs attributes
- `default_attrs` — array of default sysfs attributes for all kobjects of this type

**Why does it exist?**
Avoids duplicating per-kobject behavior. All kobjects of the same logical type (e.g., all network devices) share one ktype, giving them identical sysfs behavior and a common destructor.

**Interview relevance:**
"What is the difference between ktype and kset?" — a very common trap question.

---

### 2.8 Ksets

**What is it?**
A `kset` is a collection of related kobjects. It contains:
- `list` — linked list of all kobjects in this kset
- `list_lock` — spinlock protecting the list
- `kobj` — the kset's own embedded kobject (acts as parent/base class)
- `uevent_ops` — hotplug event handling for kobjects in this set

**Kset vs ktype — the critical distinction:**
- **ktype**: defines *operations/behavior* for functionally-related kobjects (even if in different ksets)
- **kset**: groups *physically/logically-related* kobjects together (e.g., "all block devices")
- There are only a handful of ktypes but many ksets in Linux

**Interview relevance:**
"Why does the kernel have both ktype and kset? Isn't that redundant?" — a trap. They serve orthogonal purposes.

---

### 2.9 Reference Counting (kref)

**What is it?**
`kref` is an atomic reference counter wrapped in a struct for type safety. `kobject` uses `kref` internally. Key functions:
- `kref_init()` — sets count to 1
- `kref_get()` — increments count
- `kref_put(kref, release)` — decrements; calls `release()` when count hits zero

**Rules:**
- Never pass bare `kfree` as the release function — `kref_put()` explicitly warns against this
- The release function must accept `struct kref *` not `struct kobject *`

**Interview relevance:**
"How does kobject reference counting work, and what happens when the count reaches zero?"

---

### 2.10 sysfs

**What is it?**
An in-memory virtual filesystem (mounted at `/sys`) that exports the kobject hierarchy to user-space as a directory tree. Each kobject maps to a directory; attributes map to files.

**How it works:**
kobjects contain a `sysfs_dirent` pointer (`sd`) which ties the kobject to a VFS inode. Because kobjects already form a tree (via `parent` pointers), sysfs is essentially just rendering that tree as a filesystem.

**Key operations:**
- `kobject_add()` — creates the sysfs directory for a kobject
- `kobject_del()` — removes it
- `sysfs_create_file()` — adds an attribute file
- `sysfs_remove_file()` — removes an attribute file
- `sysfs_create_link()` / `sysfs_remove_link()` — symlinks between kobject directories

**sysfs conventions (ABI rules):**
1. One value per file (text, maps to a simple C type)
2. Organize hierarchically (parent kobjects correctly set)
3. Treat sysfs as a stable ABI — never change existing files/behavior

**sysfs directory layout at `/sys`:**
- `block/` — registered block devices
- `bus/` — system buses
- `class/` — devices organized by high-level function
- `dev/` — registered device nodes
- `devices/` — the actual device topology tree (MOST IMPORTANT)
- `firmware/` — ACPI, EDD, EFI
- `fs/` — registered filesystems
- `kernel/` — kernel config/status
- `module/` — loaded modules

**Interview relevance:**
"What is sysfs and how does it relate to kobjects?" "Why was sysfs created to replace /proc for device data?"

---

### 2.11 Kernel Event Layer (uevent)

**What is it?**
A kernel-to-user notification system built on top of kobjects. Events are signals emitted from kobjects, transmitted to user-space via netlink (a high-speed multicast socket).

**Components:**
- Source: a kobject (identified by its sysfs path)
- Action: an enum string like "add", "remove", "change", "move", "online", "offline"
- Payload: sysfs attributes

**API:** `kobject_uevent(kobj, action)` — defined in `lib/kobject_uevent.c`

**Pipeline:**
```
kernel kobject event
       |
       v
   netlink socket
       |
       v
  user-space daemon (udevd)
       |
       v
  D-BUS / application layer
```

**Interview relevance:**
"How does the kernel notify user-space about hot-plug events?" — tests understanding of uevent, netlink, udev.

---

## SECTION 3: MEMORY MAP

```
Chapter 17: Devices and Modules
│
├── DEVICE TYPES
│   ├── Block Devices (blkdevs)
│   │   ├── Random access, addressable in blocks
│   │   ├── Accessed via block device node
│   │   └── Examples: HDD, SSD, flash, Blu-ray
│   ├── Character Devices (cdevs)
│   │   ├── Sequential stream access (no seeking)
│   │   ├── Accessed directly via char device node
│   │   └── Examples: keyboard, mouse, serial, /dev/null
│   ├── Network Devices
│   │   ├── NOT accessed via device node (breaks "everything is a file")
│   │   ├── Accessed via socket API
│   │   └── Examples: eth0, wlan0
│   ├── Miscellaneous Devices (miscdevs)
│   │   └── Simplified char devices
│   └── Pseudo/Virtual Devices
│       └── /dev/null, /dev/zero, /dev/random, /dev/mem
│
├── MODULES
│   ├── Structure
│   │   ├── module_init(func) — entry point
│   │   ├── module_exit(func) — exit/cleanup point
│   │   ├── MODULE_LICENSE("GPL")
│   │   ├── MODULE_AUTHOR()
│   │   └── MODULE_DESCRIPTION()
│   ├── Building
│   │   ├── In-tree: obj-$(CONFIG_FOO) += foo.o in Makefile
│   │   ├── Kconfig: tristate/bool, depends, select, default
│   │   └── Out-of-tree: make -C /kernel/src SUBDIRS=$PWD modules
│   ├── Installing & Loading
│   │   ├── make modules_install → /lib/modules/version/kernel/
│   │   ├── depmod → generates modules.dep
│   │   ├── insmod (dumb, no deps)
│   │   ├── modprobe (smart, resolves deps)
│   │   └── rmmod / modprobe -r
│   ├── Parameters
│   │   ├── module_param(name, type, perm)
│   │   ├── module_param_named, module_param_string, module_param_array
│   │   └── Exposed in /sys/module/<name>/parameters/
│   └── Exported Symbols
│       ├── EXPORT_SYMBOL() — available to all modules
│       └── EXPORT_SYMBOL_GPL() — GPL modules only
│
└── DEVICE MODEL
    ├── kobject (struct kobject)
    │   ├── name, parent, kset, ktype, sd, kref
    │   ├── kobject_init(), kobject_create()
    │   ├── kobject_get() / kobject_put() — refcounting
    │   ├── kobject_add() / kobject_del() — sysfs integration
    │   └── Embedded in real structs (e.g., struct cdev)
    ├── ktype (struct kobj_type)
    │   ├── release() — destructor
    │   ├── sysfs_ops (show/store)
    │   └── default_attrs — default sysfs files
    ├── kset (struct kset)
    │   ├── list + list_lock — collection of kobjects
    │   ├── kobj — base class kobject
    │   └── uevent_ops — hotplug behavior
    ├── kref (struct kref)
    │   ├── atomic_t refcount
    │   ├── kref_init(), kref_get(), kref_put()
    │   └── release() callback on zero
    ├── sysfs
    │   ├── Virtual FS at /sys
    │   ├── kobject → sysfs directory
    │   ├── attribute → sysfs file
    │   ├── sysfs_create_file / sysfs_remove_file
    │   ├── sysfs_create_link / sysfs_remove_link
    │   └── Conventions: 1 value/file, stable ABI
    └── Kernel Event Layer (uevent)
        ├── kobject_uevent(kobj, action)
        ├── Actions: KOBJ_ADD, KOBJ_REMOVE, KOBJ_CHANGE, etc.
        ├── Transport: netlink socket
        └── User-space: udevd → D-BUS
```

---

## SECTION 4: MENTAL MODELS

### 4.1 kobject as C's "Object" Base Class

**Analogy:** Think of `kobject` as `java.lang.Object` or `System.Object` in C#.

| OOP Concept         | Kernel Equivalent                        |
|---------------------|------------------------------------------|
| Base class          | `struct kobject`                         |
| Inheritance         | Embedding kobject in larger struct       |
| Method table/vtable | `struct kobj_type` (ktype)               |
| Destructor          | `ktype->release()`                       |
| Object collection   | `struct kset`                            |
| Reference counting  | `struct kref` (atomic_t inside kobject)  |
| Object identity     | `kobject->name` + sysfs directory        |
| Class hierarchy     | `kobject->parent` chain                  |

**Where the analogy helps:** Understanding why kobjects are embedded (composition = inheritance in C), and why ktypes define shared behavior (they're the vtable).

**Where it breaks down:** In OOP, an object is a standalone entity. In the kernel, a `kobject` is almost never used standalone — it only gains meaning when embedded in a real structure like `struct cdev`. Also, the "type system" is not enforced by the compiler; the programmer must ensure correct ktype assignment.

**Interactions:** kobjects interact with VFS (via sysfs_dirent/dentry), the reference counting subsystem (kref), and the hotplug event system (uevent).

---

### 4.2 kset as a Container / ktype as a Trait

**Analogy:**
- A `kset` is like a **folder** in a filing cabinet — it groups related physical items.
- A `ktype` is like a **form template** — it defines the standard operations that apply to all items using that template, regardless of which folder they're in.

You can have many folders (ksets: "all block devices", "all USB devices") but only a few form templates (ktypes: "device ktype", "bus ktype"). A USB hard drive is in the "USB devices" folder (kset) but uses the generic "device" form template (ktype).

**Where it breaks down:** In real life, folders don't have their own identity. In the kernel, a kset has its own embedded kobject, meaning it IS also a kobject and appears in sysfs.

---

### 4.3 sysfs as a Mirror

**Analogy:** sysfs is a **live mirror** of the kernel's internal kobject tree. The kernel maintains the kobject hierarchy for its own operational reasons (power management, device tracking). sysfs is just a user-space window into that already-existing internal structure.

**Key insight:** sysfs does NOT drive the kobject hierarchy. The kobject hierarchy exists because the kernel needs it. sysfs is a free side effect of mapping that hierarchy to dentries/inodes.

**Where it breaks down:** The mirror analogy implies read-only. But sysfs allows writes (via `store()`), making it bi-directional — more like a control panel than just a mirror.

---

### 4.4 Module Loading as Dynamic Linking

**Analogy:** Loading a `.ko` module is like loading a shared library (`.so`) in user-space, but with stricter rules:
- Only explicitly exported symbols (`EXPORT_SYMBOL`) are visible — no implicit global visibility
- The "dynamic linker" is the kernel's module loader
- "Runtime errors" from unresolved symbols fail the entire `insmod` operation

**Where it breaks down:** Unlike shared libraries, modules run in kernel space with no memory protection between them. A buggy module can corrupt the entire kernel. Also, the GPL license check is enforced at link time — a concept with no user-space equivalent.

---

### 4.5 uevent as a Kernel Signal System

**Analogy:** `kobject_uevent()` is like POSIX signals but for device events going from kernel-space to user-space. The "signal number" is the action (KOBJ_ADD, KOBJ_REMOVE). The "process receiving the signal" is udevd. The "signal source" is a kobject (identified by its sysfs path).

**Where it breaks down:** POSIX signals are synchronous-ish and target specific processes. uevents are multicast over netlink and can be received by any listening user-space process. Also, uevents carry structured payloads (sysfs attributes), which signals cannot.

---

## SECTION 5: FIRST-PRINCIPLES EXPLANATION

### 5.1 Why Block/Char/Network Device Classification Exists

**The problem:** Hardware devices have fundamentally different I/O semantics:
- Some storage is random-access (can seek to byte 4096 directly)
- Some I/O is a sequential stream (bytes arrive in order, no seeking)
- Network I/O is packet-based, bidirectional, connectionful or connectionless

**Design constraints:** The kernel needs to route system calls (`read`, `write`, `ioctl`, `seek`) to appropriate handlers. A single "device" abstraction would require every handler to check what kind of device it has, leading to massive branching.

**Solution:** Classify devices early. Each type gets its own infrastructure: `file_operations` for char, `block_device_operations` for block, `net_device` + socket API for network.

**Trade-off:** Network devices can't participate in the "everything is a file" philosophy. This is a deliberate pragmatic compromise — forcing network I/O through file descriptors was tried (Plan 9) but does not suit Linux's POSIX compatibility requirements.

---

### 5.2 Why Modules Exist (Monolithic Yet Modular)

**The problem:** A strictly monolithic kernel (everything compiled in) wastes RAM (drivers for hardware not present), requires reboots to add drivers, and makes driver development slow.

**A microkernel** would solve this but introduces IPC overhead for every device operation — unacceptable for performance-critical I/O paths.

**The design choice:** Monolithic kernel (all code in one address space, direct function calls, zero IPC overhead) PLUS dynamic module loading. This gives near-microkernel flexibility without the performance penalty.

**What would happen without modules:** Every possible driver would need to be compiled into the kernel binary, or users would need to recompile and reboot for every new device — completely impractical for modern hot-plug hardware.

**Performance/correctness trade-off:** Modules running in kernel space can crash the kernel. A buggy module has no protection boundary. This is a known and accepted trade-off for performance.

---

### 5.3 Why kobject Exists (The Reference Counting Problem)

**The problem:** Before the unified device model, different kernel subsystems (PCI, USB, block, network) each maintained their own device lists, their own reference counting, and their own sysfs/proc entries — massive code duplication.

**What would happen without kobject:** No unified power management tree. No sysfs. Each subsystem would need its own implementation of reference counting, object lifecycle, and userspace representation.

**The design:** Provide one minimal, embeddable object (`kobject`) with:
- Reference counting (so the kernel knows when it's safe to free a device)
- Parent pointer (to build the tree needed for power management)
- Name (for sysfs representation)
- Hooks for type-specific behavior (ktype)

**Alternative considered:** Could have made kobject a larger, standalone object. Instead, embedding was chosen to allow any existing struct to gain kobject features with minimal code change — a form of mixin pattern.

---

### 5.4 Why kref Uses a Struct Instead of Just atomic_t

**The problem:** If reference counting used a raw `atomic_t`, any integer variable could accidentally be passed to increment/decrement functions. Type safety is zero.

**Solution:** Wrap `atomic_t` in `struct kref`. Now the compiler enforces that only `kref` variables can be passed to `kref_get`/`kref_put`. This is a common kernel pattern: wrapping primitives in structs for type safety.

**Why you can't use kfree as the kref_put release function:** `kfree` takes a `void *`; `kref_put`'s release takes `struct kref *`. Even if the sizes match and the pointer values are the same, this violates the calling convention expected by `kref_put` and would be architecturally incorrect — the release function needs the kref pointer to derive the containing object via `container_of()`.

---

### 5.5 Why sysfs Has One-Value-Per-File Convention

**The problem:** `/proc` became a dumping ground for arbitrarily structured data (sometimes binary, sometimes multi-field text), making it impossible to parse reliably from shell scripts and user-space tools.

**Design constraint:** sysfs must be usable from shell scripts (`cat /sys/block/sda/size`) and C programs. Complex structured data in a single file requires custom parsers.

**Solution:** Mandate one value per file. Each file maps to a single kernel variable. Reading it gives you exactly one meaningful value. This makes sysfs a clean, self-documenting kernel-to-user ABI.

**Trade-off:** For truly complex data (multi-field device state), multiple files are required. Some subsystems (like power management) push against this limit and group multiple related values in one file — acceptable as an exception, not the rule.

---

## SECTION 6: DEEP DIVE BY MAJOR CONCEPT

### 6.1 Kernel Modules

**A. What it is:**
A relocatable ELF binary (`.ko` file) dynamically linked into the running kernel. Contains code sections, data sections, and metadata sections (`.modinfo`, symbol tables).

**B. Why it exists:**
Enables minimal base kernel, driver-on-demand loading, hot-plug support, and faster development cycles without reboots.

**C. Core mechanism (step-by-step):**
```
1. Developer writes foo.c with module_init(foo_init) and module_exit(foo_exit)
2. kbuild compiles foo.c → foo.o → foo.ko (ELF with relocation info)
3. `insmod foo.ko` or `modprobe foo`:
   a. Read foo.ko into memory
   b. Resolve undefined symbols against the kernel's exported symbol table
   c. Perform relocations (fix up addresses)
   d. Call foo_init() — if returns 0, module is live; if nonzero, unload
4. Module is now live; its exported symbols are visible to other modules
5. `rmmod foo` or `modprobe -r foo`:
   a. Check reference count (is anything still using this module?)
   b. Call foo_exit() to clean up
   c. Remove module from memory and symbol table
```

**D. Important APIs/structs/macros:**

| API / Macro                        | Purpose                                      | Notes / Pitfalls                              |
|------------------------------------|----------------------------------------------|-----------------------------------------------|
| `module_init(func)`                | Registers init function                      | func must return int; 0 = success             |
| `module_exit(func)`                | Registers exit function                      | func must return void; omitted for static build |
| `MODULE_LICENSE("GPL")`            | Sets license, controls symbol access         | Non-GPL sets tainted flag                     |
| `MODULE_AUTHOR(str)`               | Informational                                | Visible in modinfo output                     |
| `MODULE_DESCRIPTION(str)`          | Informational                                | Visible in modinfo output                     |
| `EXPORT_SYMBOL(sym)`               | Makes symbol available to all modules        | Symbol must be nonstatic                      |
| `EXPORT_SYMBOL_GPL(sym)`           | Available only to GPL modules                | Enforced by kernel linker                     |
| `module_param(name, type, perm)`   | Declares module parameter                    | Does NOT declare variable; you must do that   |
| `MODULE_PARM_DESC(name, desc)`     | Documents parameter                          | Appears in modinfo output                     |

**E. Source code orientation:**
- `include/linux/module.h` — module macros and struct module definition
- `include/linux/init.h` — `__init`, `__exit` section markers
- `kernel/module.c` — module loading/unloading implementation
- `/lib/modules/<version>/modules.dep` — dependency map

**F. Runtime behavior:**
- `lsmod` shows loaded modules, their sizes, and reference counts
- `modinfo foo.ko` shows metadata (author, license, description, params)
- Module parameters appear at `/sys/module/<name>/parameters/<param>`
- Module version info stored in `.modinfo` section

**G. Debugging view:**
```bash
lsmod                          # list loaded modules
modinfo fishing.ko             # show module metadata
cat /proc/modules              # loaded modules with addresses
cat /sys/module/fishing/parameters/allow_live_bait  # read parameter
dmesg | tail                   # see printk output from init/exit
```

**H. Interview lens:**
- "What is the `tainted` flag?" — set when non-GPL or proprietary module is loaded; affects kernel developers' willingness to debug oopses
- "Why does `module_exit` get omitted from a statically compiled kernel?" — because statically-compiled code can never be unloaded, the exit function would never be called, so including it wastes space

**I. Memory hook:**
`module_init` = BOOT (constructor), `module_exit` = SHUTDOWN (destructor). GPL = GPL. Taint = distrust.

---

### 6.2 kobject

**A. What it is:**
The base kernel object, embedded in device structures to provide reference counting, naming, parent-child hierarchy, and sysfs representation.

**B. Why it exists:**
Unifies device lifecycle management and provides the data structure backbone for sysfs.

**C. Core mechanism:**
```
1. Allocate containing struct (e.g., struct cdev)
2. Zero the embedded kobject OR use kobject_create()
3. Set kobj->kset and call kobject_init(kobj, ktype)
4. kobject_add(kobj, parent, "name") → creates sysfs directory
5. kobject_get(kobj) when someone needs the object
6. kobject_put(kobj) when done; if refcount → 0, ktype->release() called
7. kobject_del(kobj) to remove from sysfs
```

**D. Important APIs:**

| Function                                          | Purpose                                   | Pitfalls                               |
|---------------------------------------------------|-------------------------------------------|----------------------------------------|
| `kobject_init(kobj, ktype)`                       | Initialize kobject (must zero first)      | Must zero before calling               |
| `kobject_create()`                                | Alloc + init a kobject                    | Preferred over manual init             |
| `kobject_create_and_add(name, parent)`            | Alloc + init + add to sysfs              | Combines 3 steps                       |
| `kobject_add(kobj, parent, fmt, ...)`             | Add to sysfs (creates directory)          | Parent or kset must be set             |
| `kobject_del(kobj)`                               | Remove from sysfs                         | Does not free; still need kobject_put  |
| `kobject_get(kobj)`                               | Increment refcount                        | Returns NULL on failure                |
| `kobject_put(kobj)`                               | Decrement refcount; free if zero          | Triggers release() at zero             |

**E. Source files:**
- `include/linux/kobject.h` — struct kobject, kobject_*, ktype, kset declarations
- `lib/kobject.c` — kobject implementation

**F. Runtime behavior:**
Each kobject appears as a directory in sysfs. The directory name is `kobject->name`. The location in the sysfs tree mirrors the `parent` pointer chain.

**G. Debugging:**
```bash
ls /sys/devices/                    # see kobject hierarchy
ls /sys/bus/pci/devices/0000:00:1f.2/  # device kobject directory
```

**H. Interview lens:**
"Why is kobject embedded rather than pointed to?" — embedding allows `container_of()` to recover the full struct from just the kobject pointer; a separate allocation would require an extra pointer and two allocations.

**I. Memory hook:**
kobject = DNA. Every device structure has a DNA (kobject) inside it that determines its identity and lifecycle.

---

### 6.3 ktype (kobj_type)

**A. What it is:**
A type descriptor for a family of kobjects. Holds the destructor (`release`), sysfs I/O handlers (`sysfs_ops`), and default attributes (`default_attrs`).

**B. Why it exists:**
Avoids per-kobject duplication of behavior. All kobjects of the same logical type share one ktype.

**C. Core mechanism:**
```c
struct kobj_type {
    void (*release)(struct kobject *);      // called at refcount = 0
    const struct sysfs_ops *sysfs_ops;      // show/store for attributes
    struct attribute **default_attrs;       // NULL-terminated array
};

struct sysfs_ops {
    ssize_t (*show)(struct kobject *, struct attribute *, char *buffer);
    ssize_t (*store)(struct kobject *, struct attribute *,
                     const char *buffer, size_t size);
};
```

**D. Pitfalls:**
- `release()` must be implemented; if it's NULL and refcount hits zero, the kernel will crash
- `show()`/`store()` buffer is PAGE_SIZE (4096 bytes); never overflow it
- `default_attrs` array must be NULL-terminated

**E. Source files:** `include/linux/kobject.h`, `include/linux/sysfs.h`

**F. Interview lens:**
"Who calls ktype->release()?" — `kobject_put()` triggers it indirectly when the refcount hits zero.

**I. Memory hook:**
ktype = behavior template = vtable for kobjects. One per "family."

---

### 6.4 kset

**A. What it is:**
A collection (group) of related kobjects with its own embedded kobject, spinlock-protected list, and uevent operations.

**B. Core mechanism:**
When a kobject is added to a kset via `kobject_add()`, it is linked into `kset->list`. The kset's embedded `kobj` becomes the parent of all kobjects in the set (if no explicit parent is provided). In sysfs, the kset appears as a directory containing all its member kobject directories.

**C. Key struct fields:**
```c
struct kset {
    struct list_head list;          // all member kobjects
    spinlock_t list_lock;           // protects list
    struct kobject kobj;            // kset IS a kobject
    struct kset_uevent_ops *uevent_ops; // hotplug event handlers
};
```

**D. kset vs ktype:**
```
kset  = container/group = WHERE kobjects live
ktype = behavior/ops    = HOW kobjects behave
One kobject can be in exactly one kset but share a ktype with kobjects in other ksets.
```

**E. Interview lens:**
"How many ktypes are there vs ksets in a typical Linux kernel?" — few ktypes (device, bus, driver), many ksets (one per bus, one per class, etc.)

**I. Memory hook:**
kset = bookshelf (groups books). ktype = book genre (defines the template). Many shelves, few genres.

---

### 6.5 kref

**A. What it is:**
A generic, type-safe reference counter. `struct kref` wraps `atomic_t`. Used by kobject internally, and available for any kernel subsystem.

**B. Core mechanism:**
```
kref_init()  → atomic_set(&kref->refcount, 1)  // pinned at 1
kref_get()   → atomic_inc(&kref->refcount)       // take a reference
kref_put()   → if (atomic_dec_and_test(...)) { release(kref); return 1; }
                                                  // release = custom destructor
```

**C. Critical rules:**
- Never pass `kfree` directly as the release function (kref_put explicitly WARN_ONs this)
- The release function receives `struct kref *`; use `container_of()` to get the containing struct
- Once kref_put drops to zero, the object is GONE — do not access it

**D. Source:** `lib/kref.c`, `include/linux/kref.h`

**E. Interview lens:**
"Why use struct kref instead of a plain atomic_t?" — Type safety. You can't accidentally pass the wrong variable to kref_get/put if the type is `struct kref *`.

**I. Memory hook:**
kref = reference badge. kref_get = sign out. kref_put = sign in. When last badge returned, release the room.

---

### 6.6 sysfs

**A. What it is:**
A virtual filesystem (RAM-based) that renders the kobject hierarchy as a directory tree. Attributes appear as text files. Mounted at `/sys`.

**B. Why it exists:**
Originally created for power management device tree visibility and debugging. Replaced the haphazard use of `/proc` for device-related data.

**C. Core mechanism:**
```
1. kobject_add() → creates VFS dentry/inode pair in sysfs (via sysfs_dirent in kobject->sd)
2. ktype->default_attrs → each attribute creates a file in that directory
3. sysfs_create_file() → creates additional attribute files
4. User reads /sys/devices/foo/bar → VFS calls sysfs_read_file() 
   → calls ktype->sysfs_ops->show(kobj, attr, buffer)
5. User writes /sys/devices/foo/bar → VFS calls sysfs_write_file()
   → calls ktype->sysfs_ops->store(kobj, attr, buffer, size)
```

**D. Key APIs:**

| Function                                              | Purpose                              |
|-------------------------------------------------------|--------------------------------------|
| `kobject_add(kobj, parent, fmt, ...)`                | Creates sysfs directory              |
| `kobject_del(kobj)`                                   | Removes sysfs directory              |
| `kobject_create_and_add(name, parent)`               | Combined alloc+init+sysfs            |
| `sysfs_create_file(kobj, attr)`                       | Add attribute file                   |
| `sysfs_remove_file(kobj, attr)`                       | Remove attribute file                |
| `sysfs_create_link(kobj, target, name)`              | Create symlink                       |
| `sysfs_remove_link(kobj, name)`                       | Remove symlink                       |

**E. Source files:**
- `fs/sysfs/` — entire sysfs implementation
- `fs/sysfs/file.c` — sysfs_create_file, sysfs_remove_file
- `fs/sysfs/symlink.c` — sysfs_create_link, sysfs_remove_link
- `include/linux/sysfs.h` — attribute struct, sysfs_ops

**F. Runtime behavior:**
```bash
ls /sys/bus/pci/devices/           # PCI devices kset
cat /sys/block/sda/size            # block device attribute (one value)
cat /sys/module/usbcore/parameters/autosuspend  # module parameter
```

**G. sysfs ABI Rules (must memorize):**
1. One value per file (text, not binary)
2. Buffer is PAGE_SIZE max
3. sysfs is a user-space ABI — NEVER change existing files
4. Prefer sysfs over ioctl() and /proc for new device interface needs

**H. Interview lens:**
"What should a sysfs show() function return?" — bytes written to buffer on success, negative error code on failure. Max PAGE_SIZE (4096).

**I. Memory hook:**
sysfs = /sys = "see inside the kernel's device tree from shell."

---

### 6.7 Kernel Event Layer (uevent)

**A. What it is:**
Asynchronous kernel-to-user notification system. Events are emitted from kobjects via `kobject_uevent()`, transported via netlink, and received by user-space daemons (udevd).

**B. Why it exists:**
Without it, user-space would need to poll the kernel to detect device additions/removals. With it, the kernel pushes events proactively — enabling responsive hot-plug handling (udev automatically creates /dev entries).

**C. Core mechanism:**
```
1. Hardware event detected (e.g., USB device inserted)
2. Driver calls kobject_uevent(&dev->kobj, KOBJ_ADD)
3. Kernel builds uevent message: sysfs path + action string + env vars
4. Message sent over netlink socket (multicast)
5. udevd (user-space) receives message
6. udevd runs rules from /etc/udev/rules.d/
7. udevd creates /dev/sda1, sets permissions, loads firmware, etc.
```

**D. Actions (enum kobject_action):**

| Enum Constant    | String     | Meaning                        |
|------------------|------------|--------------------------------|
| `KOBJ_ADD`       | "add"      | Object added to system         |
| `KOBJ_REMOVE`    | "remove"   | Object removed from system     |
| `KOBJ_CHANGE`    | "change"   | Object state changed           |
| `KOBJ_MOVE`      | "move"     | Object renamed/moved in sysfs  |
| `KOBJ_ONLINE`    | "online"   | Object brought online          |
| `KOBJ_OFFLINE`   | "offline"  | Object taken offline           |

**E. Source:** `lib/kobject_uevent.c`, `include/linux/kobject.h`

**F. Interview lens:**
"How does plugging in a USB device result in /dev/sdb appearing?" — kobject_uevent → netlink → udevd → mknod/symlink.

**I. Memory hook:**
uevent = kernel's doorbell. Kobject rings it; udevd answers.

---

## SECTION 7: INTERVIEW CHEAT SHEET

### Beginner Level

**Q: What are the three main device types in Linux?**
30-second answer: Block devices (random-access, disk-like), character devices (sequential stream, byte-by-byte), and network devices (packet-based, socket API — not a device node).

**Q: What is a kernel module?**
30-second answer: A dynamically loadable/unloadable kernel extension. A `.ko` ELF object that can be inserted into the running kernel via `insmod`/`modprobe` without rebooting.

**Q: What does `module_init()` do?**
Answer: It is a macro that registers a function as the module's initialization entry point. The kernel calls this function when the module is loaded. The function must return 0 on success, non-zero on failure.

**Follow-up trap:** "Is `module_init()` a function call?" — NO, it is a macro that stores the function pointer as the module's init entry.

---

### Intermediate Level

**Q: What is a kobject and why is it embedded in other structures?**
2-minute answer: A kobject (`struct kobject`) is the kernel's basic object, providing reference counting, naming, parent-child hierarchy, and sysfs directory representation. It is embedded in real device structures (like `struct cdev`, `struct device`) rather than used standalone because: (1) embedding allows `container_of()` to recover the full containing struct from a kobject pointer; (2) the containing struct gains kobject's lifecycle management "for free" without an extra allocation.

**Q: What is the difference between ktype and kset?**
Answer:
- ktype (kobj_type): defines BEHAVIOR (shared operations) for a family of kobjects — the destructor, sysfs read/write methods, and default attributes. Think: vtable. Few ktypes in the kernel.
- kset: groups RELATED kobjects together as a collection. Has its own embedded kobject and appears as a sysfs directory. Many ksets in the kernel.
Key insight: A kobject belongs to ONE kset but can share a ktype with kobjects in other ksets.

**Trap:** "Aren't ktype and kset redundant?" — No. They are orthogonal. ktype = shared ops. kset = grouping. You need both.

**Q: What is sysfs and how does it get populated?**
Answer: sysfs is an in-memory virtual filesystem at `/sys` that exports the kernel's kobject hierarchy. Each kobject maps to a directory. When `kobject_add()` is called, a sysfs directory entry (dentry/inode) is created. ktype's `default_attrs` automatically populate the directory with attribute files. `sysfs_create_file()` can add more. The sysfs tree IS the kobject tree — not a copy; just a filesystem rendering of it.

---

### Advanced Level

**Q: Walk me through what happens when `modprobe fishing` is executed.**
Full answer:
1. modprobe reads `/lib/modules/$(uname -r)/modules.dep` to find all modules that `fishing.ko` depends on
2. Loads dependency modules first (using `insmod` semantics for each)
3. Reads `fishing.ko` into kernel memory
4. Kernel module loader resolves undefined symbols against the kernel's exported symbol table (built from all `EXPORT_SYMBOL` calls)
5. Performs ELF relocations to fix up addresses
6. Calls `fishing_init()` (registered via `module_init`)
7. If `fishing_init()` returns 0, module is live and its exported symbols are added to the kernel symbol table
8. If `fishing_init()` returns non-zero, the load is rolled back

**Q: Why can't you pass `kfree` directly as the release function to `kref_put()`?**
Answer: `kref_put()`'s release callback receives a `struct kref *`. But the typical pattern requires using `container_of()` to get the full containing structure before freeing. If you passed `kfree` directly, it would try to free starting at the `kref` member's address, not the beginning of the containing struct — causing a heap corruption. The `kref_put()` implementation even has a `WARN_ON(release == kfree)` to catch this mistake.

**Q: How does the kernel enforce GPL-only symbol access at module load time?**
Answer: Every exported symbol is tagged with a license flag in the kernel's symbol table. When a module is loaded, the kernel's dynamic linker checks the module's `MODULE_LICENSE()` against each symbol it requires. If the module is not GPL-licensed but tries to use a `EXPORT_SYMBOL_GPL()` symbol, the load fails with "symbol requires GPL license" and `insmod` returns an error. The `MODULE_LICENSE` macro stores the license string in the module's `.modinfo` ELF section.

**Q: What happens if a sysfs show() function writes more than PAGE_SIZE bytes?**
Answer: The show() function is called with a buffer of exactly PAGE_SIZE bytes. If you overflow it, you corrupt adjacent kernel memory. This is a kernel buffer overflow. The convention is that show() must never write more than PAGE_SIZE bytes. This is one reason the "one value per file" convention exists — it makes overflow essentially impossible for simple values.

**Q: What is the relationship between kobject_uevent and udev?**
Answer: `kobject_uevent(kobj, action)` sends a netlink multicast message containing: the sysfs path of the kobject, the action string (add/remove/change), and environment variables (key=value pairs describing the event). udevd, the user-space device manager, listens on this netlink socket. Upon receiving the message, udevd matches the event against rules in `/etc/udev/rules.d/` and takes action: creating device nodes, setting permissions, loading firmware, running scripts, etc.

---

### Scenario-Based

**Q: You write a module that allocates memory in `module_init()`. What must you do in `module_exit()`?**
Answer: Free ALL allocated memory, release ALL resources (IRQs, I/O ports, DMA channels, registered device nodes, timers), and undo every action performed by `module_init()` in reverse order. If `module_exit()` doesn't clean up, those resources leak until the next reboot — there's no other cleanup mechanism.

**Q: Your module's `insmod` fails with "Unknown symbol foo_function". What do you do?**
Answer: The function `foo_function` is used by your module but not exported. Check: (1) Does `foo_function` exist in the kernel? `grep foo_function /proc/kallsyms`. (2) Is it exported? `grep EXPORT_SYMBOL.*foo_function drivers/`. If it's in the kernel but not exported, either add `EXPORT_SYMBOL(foo_function)` to the defining file (if appropriate) or find an alternative API. If the function is in another module, ensure that module is loaded first (add it as a dependency).

**Q: You need to add a tunable parameter to your driver without requiring a reboot. How?**
Answer: Use `module_param()` to expose a global variable as a module parameter with sysfs permissions enabling write (e.g., `0644`). The parameter appears at `/sys/module/<name>/parameters/<param>` and can be changed at runtime with `echo new_value > /sys/module/mydriver/parameters/myparam`. The driver reads the global variable whenever it needs the current value.

---

## SECTION 8: KERNEL DEVELOPER NOTES

### A. Frequently Used APIs (with locking/sleepability context)

| API                          | Context       | Can Sleep? | Locking Notes                                    |
|------------------------------|---------------|------------|--------------------------------------------------|
| `kobject_get(kobj)`          | Any           | No         | Atomic increment of kref                         |
| `kobject_put(kobj)`          | Any           | Maybe      | release() may sleep if it frees memory (GFP_KERNEL) |
| `kobject_add(kobj,...)`      | Process ctx   | Yes        | May allocate memory, may sleep                   |
| `kobject_del(kobj)`          | Process ctx   | Yes        | Removes sysfs entry                              |
| `sysfs_create_file()`        | Process ctx   | Yes        | VFS operations, may sleep                        |
| `sysfs_remove_file()`        | Process ctx   | Yes        | VFS operations, may sleep                        |
| `kobject_uevent()`           | Any           | No (fast path) | netlink send; may need lock internally        |
| `kref_get()`                 | Any           | No         | Atomic                                           |
| `kref_put()`                 | Any           | Depends    | release() callback controls sleepability         |
| `module_param()` (macro)     | Init only     | N/A        | Compile-time declaration                         |

### B. Important Structs and Key Fields

```c
struct kobject {
    const char *name;          // sysfs directory name
    struct kobject *parent;    // parent in hierarchy
    struct kset *kset;         // collection this kobject belongs to
    struct kobj_type *ktype;   // type-specific behavior
    struct sysfs_dirent *sd;   // sysfs inode link
    struct kref kref;          // reference count (atomic inside)
    // state bits: initialized, in_sysfs, uevent_sent, etc.
};

struct kobj_type {
    void (*release)(struct kobject *);      // destructor
    const struct sysfs_ops *sysfs_ops;      // show/store handlers
    struct attribute **default_attrs;       // NULL-terminated
};

struct kset {
    struct list_head list;                  // member kobjects
    spinlock_t list_lock;                   // protects list
    struct kobject kobj;                    // kset's own kobject
    struct kset_uevent_ops *uevent_ops;     // hotplug ops
};

struct kref {
    atomic_t refcount;                      // the count
};

struct attribute {
    const char *name;                       // filename in sysfs
    struct module *owner;                   // owning module or NULL
    mode_t mode;                            // file permissions
};

struct sysfs_ops {
    ssize_t (*show)(struct kobject *, struct attribute *, char *);
    ssize_t (*store)(struct kobject *, struct attribute *,
                     const char *, size_t);
};
```

### C. Important Source Files

| File                             | Contents                                     |
|----------------------------------|----------------------------------------------|
| `include/linux/kobject.h`        | kobject, kset, ktype, kobject_* declarations |
| `include/linux/kref.h`           | kref struct and kref_* declarations          |
| `include/linux/module.h`         | module_init, module_exit, EXPORT_SYMBOL, etc.|
| `include/linux/init.h`           | __init, __exit, module_init, module_exit     |
| `include/linux/sysfs.h`          | attribute, sysfs_ops, sysfs_* declarations   |
| `lib/kobject.c`                  | kobject_init, kobject_add, kobject_del, etc. |
| `lib/kref.c`                     | kref_init, kref_get, kref_put                |
| `lib/kobject_uevent.c`           | kobject_uevent implementation                |
| `fs/sysfs/file.c`                | sysfs_create_file, sysfs_remove_file         |
| `fs/sysfs/symlink.c`             | sysfs_create_link, sysfs_remove_link         |
| `kernel/module.c`                | Module loader implementation                 |
| `drivers/base/`                  | Device model core (bus, device, driver)      |

### D. Relevant Kernel Directories

```
kernel/             → module.c (module loader)
lib/                → kobject.c, kref.c, kobject_uevent.c
fs/sysfs/           → entire sysfs implementation
include/linux/      → kobject.h, kref.h, module.h, sysfs.h, init.h
drivers/base/       → device model: bus.c, core.c, driver.c, class.c
drivers/char/       → character device drivers
drivers/block/      → block device drivers
/lib/modules/       → installed module .ko files (on target system)
```

### E. Debugging Commands / Tools

```bash
# Module management
lsmod                           # list loaded modules
insmod foo.ko                   # load (no dep resolution)
modprobe foo                    # load with dep resolution
modprobe -r foo                 # remove with dep resolution
rmmod foo                       # remove module
modinfo foo.ko                  # show module metadata
depmod -A                       # update module dependency info

# Symbol visibility
cat /proc/kallsyms | grep foo   # find kernel symbols (all, including non-exported)
nm fishing.ko                   # symbols in module object

# sysfs inspection
ls /sys/                        # sysfs root
ls /sys/devices/                # device topology
ls /sys/bus/                    # buses
cat /sys/block/sda/size         # attribute read
echo 1 > /sys/module/foo/parameters/debug  # write parameter

# Module parameters
cat /sys/module/<name>/parameters/<param>  # read
echo value > /sys/module/<name>/parameters/<param>  # write (if writable)

# Kernel log (module init/exit messages)
dmesg | tail -20
journalctl -k | tail -20

# uevent observation
udevadm monitor --kernel        # watch kernel uevents in real time
```

### F. Common Mistakes Engineers Make

1. **Forgetting to zero kobject before kobject_init()**: Call `memset` or use `kobject_create()` which handles this.

2. **Not implementing ktype->release()**: If a kobject's refcount reaches zero with no release function, the kernel panics.

3. **Passing kfree as kref_put's release function**: The release callback receives `struct kref *`, not the full struct. Use `container_of()` inside a custom release function.

4. **Leaking resources in module_exit()**: Every resource from module_init() must be freed in module_exit() in reverse order.

5. **Writing more than PAGE_SIZE bytes in show()**: The buffer is exactly PAGE_SIZE. Overflow corrupts kernel memory.

6. **Forgetting EXPORT_SYMBOL for functions used by other modules**: Causes "Unknown symbol" load failure.

7. **Changing existing sysfs attributes**: sysfs is a user-space ABI. Changing attribute names/locations/semantics breaks user-space programs.

8. **Using `insmod` instead of `modprobe` for modules with dependencies**: `insmod` won't load dependencies; the module will fail to load with unresolved symbols.

9. **Not calling kobject_del() before kobject_put()**: If you put the last reference before removing from sysfs, the release function runs while the sysfs entry still exists — use case-after-free potential.

10. **MODULE_LICENSE missing or wrong**: A missing or incorrect license causes the tainted flag to be set AND blocks access to GPL-only kernel symbols.

---

## SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

### The 20% That Gives 80% Understanding

```
DEVICE TYPES:
  block = seekable, blocks      (disk/SSD → filesystem)
  char  = stream, no seek       (keyboard/mouse → direct dev node)
  net   = socket API, no node   (eth0/wlan0 → socket)
  misc  = simplified char

MODULES:
  module_init(f) → f() called on insmod, returns int (0=ok)
  module_exit(f) → f() called on rmmod, returns void
  MODULE_LICENSE("GPL") → must have; non-GPL = tainted
  EXPORT_SYMBOL(f) → visible to all modules
  EXPORT_SYMBOL_GPL(f) → visible to GPL modules only
  modprobe > insmod (modprobe resolves deps)
  /lib/modules/ver/kernel/ → installed .ko location

KOBJECT TRIAD:
  kobject = base object (name, parent, kref, ktype, kset, sd)
  ktype   = BEHAVIOR (release, show, store, default_attrs)
  kset    = GROUPING  (list of kobjects + uevent ops)
  kref    = atomic refcount (init=1, get++, put--→release at 0)

SYSFS:
  kobject → directory
  attribute → file (text, 1 value, ≤PAGE_SIZE)
  kobject_add() → creates directory
  sysfs_create_file() → adds attribute file
  sysfs is a USER-SPACE ABI — NEVER change existing entries

UEVENT:
  kobject_uevent(kobj, KOBJ_ADD/REMOVE/CHANGE/...)
  transport: netlink → udevd → /dev creation
```

### Must Memorize Exactly

- `module_init` function signature: `int my_init(void)`
- `module_exit` function signature: `void my_exit(void)`
- `kref_put` release cannot be `kfree` — must use `container_of` in custom release
- sysfs show() buffer = PAGE_SIZE bytes maximum
- kobject must be zeroed before `kobject_init()`
- `default_attrs` array must be NULL-terminated
- Installed modules go to `/lib/modules/$(uname -r)/kernel/`
- Module dependency file: `/lib/modules/$(uname -r)/modules.dep`

### Conceptual Understanding Only (Don't Memorize Exact Details)

- How ELF relocation works during module loading
- Internal netlink socket implementation
- Exact fields in sysfs_dirent
- VFS dentry/inode creation mechanics inside sysfs

### Easy-to-Confuse Items

| Confusable Pair               | How to Distinguish                                    |
|-------------------------------|-------------------------------------------------------|
| ktype vs kset                 | ktype = ops/behavior, kset = grouping/container       |
| kobject_del vs kobject_put    | del = remove from sysfs, put = decrement refcount     |
| insmod vs modprobe            | insmod = dumb (no deps), modprobe = smart (deps)      |
| EXPORT_SYMBOL vs _GPL         | GPL = restricted to GPL modules only                  |
| module_init vs __init         | module_init registers the func; __init marks section  |
| show() vs store()             | show = read from sysfs, store = write to sysfs        |

### 10-Minute Pre-Interview Revision

```
1. Three device types + their access methods (2 min)
2. module_init/exit signatures + what they do (1 min)
3. kobject/ktype/kset relationship (2 min)
4. sysfs: kobject=dir, attr=file, one-value-per-file rule (2 min)
5. uevent pipeline: kobject_uevent → netlink → udevd (1 min)
6. EXPORT_SYMBOL vs EXPORT_SYMBOL_GPL (1 min)
7. kref: init=1, put→release at 0, no bare kfree (1 min)
```

---

## SECTION 10: SPACED-REPETITION FLASHCARDS

### Beginner Group

**Q: What are the three fundamental device types in Linux?**
A: Block devices (random-access storage), character devices (sequential stream), and network devices (socket API, no device node).

**Q: What is a kernel module?**
A: A dynamically loadable/unloadable ELF object (.ko file) that can be inserted into and removed from the running kernel without rebooting.

**Q: What macro registers a module's initialization function?**
A: `module_init(func)` — the function must have signature `int func(void)` and return 0 on success.

**Q: What macro registers a module's cleanup function?**
A: `module_exit(func)` — the function must have signature `void func(void)`.

**Q: What happens if a module's init function returns a non-zero value?**
A: The module load fails and is rolled back. The kernel rejects the module.

**Q: Where are compiled module .ko files installed?**
A: `/lib/modules/$(uname -r)/kernel/` in a directory matching the source tree location.

**Q: What command installs compiled modules to the correct location?**
A: `make modules_install` (run as root).

**Q: What is the difference between insmod and modprobe?**
A: `insmod` is simple — just loads the specified file, no dependency resolution. `modprobe` resolves and loads dependencies first, is preferred.

**Q: What file stores module dependency information?**
A: `/lib/modules/$(uname -r)/modules.dep`, generated by `depmod`.

**Q: What does MODULE_LICENSE() do?**
A: Sets the module's copyright license, controls whether the kernel tainted flag is set, and determines which GPL-only symbols the module can access.

---

### Intermediate Group

**Q: What is a kobject?**
A: The kernel's base object (struct kobject) providing reference counting, naming, parent-child hierarchy, and sysfs directory representation. Usually embedded in real device structures.

**Q: Why is kobject embedded in other structures rather than used standalone?**
A: Embedding allows `container_of()` to recover the full containing structure from just the kobject pointer, and avoids an extra memory allocation.

**Q: What are the three members of struct kobj_type?**
A: `release` (destructor), `sysfs_ops` (show/store handlers), `default_attrs` (NULL-terminated array of default sysfs attributes).

**Q: What is a kset?**
A: A collection of related kobjects with its own embedded kobject, a spinlock-protected list of members, and uevent operations.

**Q: What is the critical difference between ktype and kset?**
A: ktype defines shared BEHAVIOR (operations/vtable) for kobjects; kset GROUPS related kobjects together. They are orthogonal. There are few ktypes but many ksets.

**Q: What is kref?**
A: A struct wrapping atomic_t for type-safe reference counting. init=1, kref_get increments, kref_put decrements and calls release() when the count reaches zero.

**Q: Why can't you pass kfree directly as kref_put's release argument?**
A: kref_put's release receives struct kref *. You need container_of() to get the full struct before calling kfree on it. Passing kfree directly would free from the wrong address.

**Q: What does sysfs_create_file() do?**
A: Creates a new attribute file for a kobject in sysfs, beyond the default attributes defined by the ktype.

**Q: What is the sysfs "one value per file" convention?**
A: Each sysfs attribute file should contain exactly one value in text format, mapping to a simple C type. This makes sysfs readable from shell and easy to parse.

**Q: What is the maximum size of data that a sysfs show() function can write to its buffer?**
A: PAGE_SIZE bytes (typically 4096 bytes on x86).

---

### Advanced Group

**Q: What triggers ktype->release() and what must it do?**
A: It is triggered by kobject_put() when the reference count reaches zero. It must free all memory and resources associated with the kobject and its containing structure.

**Q: What happens if ktype->release is NULL and kobject's refcount reaches zero?**
A: The kernel will crash (BUG_ON or similar). Every kobject must have a release function if it will ever be put.

**Q: How does kobject_add() determine where to place a kobject in the sysfs tree?**
A: (1) If parent is set → subdirectory under parent. (2) If kset is set but parent is not → subdirectory under kset->kobj. (3) If neither → root-level sysfs directory.

**Q: What is the relationship between kobjects and sysfs dentries?**
A: Each kobject has a sysfs_dirent pointer (sd field) that links it to a VFS inode in the sysfs filesystem. kobject_add() creates this link, making the kobject appear as a sysfs directory.

**Q: How does EXPORT_SYMBOL_GPL enforcement work at load time?**
A: Each exported symbol in the kernel's symbol table carries a license flag. When a module is loaded, the kernel checks MODULE_LICENSE against every symbol the module uses. If a non-GPL module uses a GPL-only symbol, the load fails.

**Q: What does kobject_uevent() emit and how does it reach user-space?**
A: It constructs a message containing the kobject's sysfs path, the action string (add/remove/change/etc.), and environment variable payload, then sends it over a netlink multicast socket. udevd receives it and executes device management rules.

**Q: What is the tristate Kconfig option?**
A: Allows a feature to be built into the kernel (Y), built as a module (M), or not built at all (N). The `bool` directive allows only Y or N.

**Q: How does module_param() expose parameters in sysfs?**
A: The perm argument to module_param() sets the file mode for the parameter's sysfs entry at `/sys/module/<modname>/parameters/<paramname>`. A perm of 0 disables the sysfs entry.

**Q: What is the purpose of the `select` directive in Kconfig versus `depends`?**
A: `depends on X` prevents your option from being enabled unless X is enabled (user must enable X first). `select X` automatically enables X if your option is enabled (forces the dependency on). `select` should be used sparingly.

**Q: After kobject_del() removes a kobject from sysfs, is the kobject freed?**
A: No. kobject_del() only removes the sysfs representation. The kobject itself is freed only when the reference count reaches zero via kobject_put(). Correct order: kobject_del() then kobject_put().

---

### Scenario-Based Group

**Q: A module loads successfully but a modprobe of a dependent module fails with "Unknown symbol". What is the likely cause?**
A: The required function exists in the first module but was not exported with EXPORT_SYMBOL(). Without export, it's invisible to other modules at dynamic link time.

**Q: You reload a module 10 times in a test, and after each reload, memory use increases. What is the most likely bug?**
A: The module_exit() function is not fully cleaning up resources allocated in module_init(). Each load leaves behind leaked memory/resources.

**Q: A device driver's sysfs show() function produces correct output when the buffer is small but corrupts kernel memory for large output. Why?**
A: The show() function is writing more than PAGE_SIZE bytes. The output must never exceed PAGE_SIZE; the buffer is exactly that size.

**Q: You need to notify user-space when a sensor value crosses a threshold. How do you do this without polling?**
A: Call `kobject_uevent(&sensor_kobj, KOBJ_CHANGE)`. User-space (udevd or a custom netlink listener) receives the event. Optionally, update a sysfs attribute before sending the uevent so the new value is immediately readable.

**Q: Your driver needs both a per-device kobject in sysfs and a class-wide view. How does sysfs support both?**
A: The device kobject lives under `/sys/devices/...`. A kset for the class lives under `/sys/class/myclass/`. Create a symlink with `sysfs_create_link()` from the class directory back to the device directory, giving a class-organized view while the canonical location is in `/sys/devices/`.

**Q: You're writing a module parameter for a char array. What macro do you use and what does perm=0 mean?**
A: Use `module_param_string(name, string, len, perm)`. perm=0 means no sysfs entry is created; the parameter can only be set at module load time, not changed at runtime.

---

## SECTION 11: KNOWLEDGE GRAPH

### Backward Dependencies (What Chapter 17 Depends On)

```
Chapter 17: Devices and Modules
        │
        ├── Chapter 12 (VFS) — sysfs uses dentry/inode structures
        │   └── Every sysfs directory entry IS a VFS dentry
        │
        ├── Chapter 13 (Filesystems) — sysfs IS a filesystem (ramfs-based)
        │   └── sysfs_ops maps to file_operations
        │
        ├── Chapter 14 (Block I/O Layer) — block devices use kobject
        │   └── struct block_device embeds kobject
        │
        ├── Chapter 10 (Synchronization) — kset uses spinlock_t
        │   └── list_lock in kset, atomic_t in kref
        │
        └── C language struct embedding — container_of() macro
```

### Forward Dependencies (What Depends on Chapter 17)

```
Chapter 17: Devices and Modules
        │
        ├── All device drivers (char, block, net, USB, PCI, ...)
        │   └── Every driver uses module_init/exit + kobject/sysfs
        │
        ├── udev / systemd-udevd (user-space)
        │   └── Built entirely on uevent / netlink from kobject_uevent
        │
        ├── HAL / udisks / NetworkManager (user-space)
        │   └── All rely on sysfs attributes for device discovery
        │
        └── Power management (PM subsystem)
            └── kobject parent hierarchy used to walk tree for power-down order
```

### Cross-Subsystem Interactions

```
┌─────────────────────────────────────────────────────────────────┐
│                    CROSS-SUBSYSTEM MAP                           │
│                                                                  │
│  kobject ←──────────────────────────────────────────────────┐   │
│     │                                                        │   │
│     ├──► sysfs (fs/sysfs/) ──► VFS (fs/) ──► user read/write│   │
│     │                                                        │   │
│     ├──► kref ──► atomic_t ──► arch atomic ops              │   │
│     │                                                        │   │
│     ├──► uevent ──► netlink ──► socket layer ──► udevd      │   │
│     │                                                        │   │
│     └──► kset/ktype ──► device model (drivers/base/)        │   │
│               │                                              │   │
│               └──► struct device ──► bus/driver/class ───────┘   │
│                                                                  │
│  Modules ──► ELF loader ──► vmalloc ──► memory management        │
│          └──► symbol table ──► kallsyms ──► /proc/kallsyms       │
└─────────────────────────────────────────────────────────────────┘
```

### Important Chains

**Hot-plug device insertion chain:**
```
Hardware interrupt
→ Bus driver (PCI/USB) detects device
→ alloc struct device + embedded kobject
→ kobject_add() → sysfs directory created
→ kobject_uevent(KOBJ_ADD)
→ netlink message → udevd
→ /dev/sdX created, permissions set
→ User-space sees new device
```

**Module unload chain:**
```
modprobe -r fishing
→ check: is module refcount = 0?
→ call fishing_exit()
→ fishing_exit() calls kobject_del() → removes sysfs dirs
→ fishing_exit() calls kobject_put() → triggers release() → frees memory
→ fishing_exit() returns
→ module unlinked from kernel symbol table
→ module memory freed (vfree)
```

**sysfs read chain:**
```
cat /sys/devices/sda/size
→ VFS read() on sysfs inode
→ sysfs_read_file()
→ ktype->sysfs_ops->show(kobj, attr, buffer)
→ driver fills buffer with value
→ buffer returned to user-space
```

### Where Chapter 17 Sits in the Kernel Big Picture

```
                    USER SPACE
                        |
          ┌─────────────┼──────────────┐
          │        socket API          │
       /dev/xxx     (network)      /sys/...
    (char/block)                  (sysfs)
          │                           │
          └─────────┬─────────────────┘
                    │
          ┌─────────▼──────────────┐
          │   DEVICE MODEL         │◄── Chapter 17
          │  (kobject/kset/ktype)  │
          └─────────┬──────────────┘
                    │
          ┌─────────▼──────────────┐
          │   DRIVER FRAMEWORK     │
          │  (bus/device/driver)   │
          └─────────┬──────────────┘
                    │
          ┌─────────▼──────────────┐
          │   HARDWARE             │
          └────────────────────────┘
```

---

## SECTION 12: FINAL RETENTION FRAMEWORK

### 5-Minute Review (High-Level Pass)

1. Three device types: block (seekable), char (stream), network (socket only)
2. Module = .ko file; module_init returns int (0=ok); module_exit returns void
3. kobject = embedded base object with refcount + parent + sysfs link
4. ktype = behavior (ops); kset = grouping (collection)
5. sysfs at /sys = kobject tree rendered as filesystem; attrs = files; 1 value per file
6. uevent = kobject_uevent → netlink → udevd → /dev

### 30-Minute Review (Concept Depth)

1. Re-read "Device Types" section — know the examples and why network devices break "everything is a file"
2. Trace a Hello World module: what each macro does, what module_init IS (a macro, not a function call)
3. Draw the kobject/ktype/kset triangle from memory with the key fields of each struct
4. Trace the sysfs read path: user `cat` → VFS → sysfs_read_file → show() → buffer
5. Understand kref pitfalls: zero before init, no bare kfree, container_of in release
6. Review uevent pipeline: kobject_uevent → netlink → udevd → rules → /dev
7. Work through the kbuild section: obj-m, obj-$(CONFIG_FOO), multi-file modules

### 2-Hour Deep Review

1. Read the actual struct kobject definition and map each field to its purpose
2. Study lib/kobject.c: kobject_init, kobject_add, kobject_del, kobject_put
3. Study lib/kref.c: understand kref_put with atomic_dec_and_test
4. Study fs/sysfs/file.c: understand how sysfs_create_file creates a VFS inode
5. Study kernel/module.c: module loading sequence, symbol resolution
6. Read a real driver (e.g., drivers/char/misc.c) and identify: module_init, module_exit, kobject usage, sysfs attributes, EXPORT_SYMBOL
7. Review all Interview Cheat Sheet questions and practice 2-minute verbal answers
8. Practice all Scenario-Based flashcards

### Source Code Exploration Tasks (Specific and Practical)

**Task 1: Find the kobject struct definition**
```bash
grep -n "struct kobject {" include/linux/kobject.h
# Read the full struct; map each field to this document
```

**Task 2: Read a complete ktype example**
```bash
grep -rn "struct kobj_type" drivers/base/core.c | head -20
# Find a real ktype with a real release() function
```

**Task 3: Trace kobject_add source**
```bash
vim lib/kobject.c
# Find kobject_add(), kobject_create_and_add()
# See how they call sysfs_create_dir()
```

**Task 4: Read kref_put to understand the release pattern**
```bash
vim lib/kref.c
# Note: WARN_ON(release == kfree)
# Understand atomic_dec_and_test
```

**Task 5: Find a real sysfs show/store implementation**
```bash
grep -rn "static ssize_t.*show.*kobject" drivers/ | head -10
# Pick one and read it; understand the buffer size discipline
```

**Task 6: Watch a uevent in real time**
```bash
# On a live Linux system:
udevadm monitor --kernel &
# Plug in a USB device and watch the kobject_uevent output
```

**Task 7: Examine sysfs on a live system**
```bash
ls -la /sys/devices/
ls -la /sys/class/block/sda/
cat /sys/block/sda/size
ls /sys/module/usbcore/parameters/
```

**Task 8: Examine a loaded module's sysfs entries**
```bash
ls /sys/module/usbcore/
ls /sys/module/usbcore/parameters/
cat /sys/module/usbcore/parameters/autosuspend
```

---

## SECTION 13: WHAT I MUST REMEMBER FOREVER

### Most Important Concepts

1. **kobject is the foundation of the entire Linux device model.** Every device, bus, driver, and class in Linux is built on a kobject. Understanding kobject = understanding the device model.

2. **sysfs is not a separate system.** It is just a filesystem rendering of the kobject tree that already exists in memory for operational reasons (power management, device tracking). Kobjects → sysfs directories. Attributes → sysfs files.

3. **Modules are dynamically linked kernel extensions.** The kernel enforces strict symbol visibility: ONLY exported symbols are accessible from modules. GPL enforcement happens at link time.

4. **ktype and kset are orthogonal.** ktype = WHAT operations a kobject supports. kset = WHERE a group of kobjects lives. Never confuse them.

5. **The reference count (kref) determines object lifetime.** init=1 (pinned). Get = increment. Put = decrement → release at zero. The release function runs with no references held. After release, the object is gone.

### Most Interview-Relevant Facts

- `module_init` is a MACRO that stores a function pointer; the registered function returns `int` (0=success)
- Non-GPL modules set the kernel tainted flag AND cannot use `EXPORT_SYMBOL_GPL` symbols
- sysfs show() buffer = PAGE_SIZE (4096 bytes) max; one value per file is the convention
- kobject_del() removes from sysfs; kobject_put() decrements refcount. Do del BEFORE put.
- `modprobe` resolves dependencies; `insmod` does not
- `/lib/modules/$(uname -r)/modules.dep` is generated by `depmod`
- kobject must be zeroed before `kobject_init()` — use `kobject_create()` to avoid this pitfall
- kref_put's release function CANNOT be bare kfree; use container_of inside a wrapper

### Common Conceptual Traps

```
TRAP 1: "module_init() is a function call"
REALITY: It is a macro that registers the function pointer.

TRAP 2: "ktype and kset are the same thing"
REALITY: ktype = ops/behavior, kset = grouping. Orthogonal.

TRAP 3: "kobject is used standalone"
REALITY: kobject is almost always embedded in a larger struct.

TRAP 4: "kobject_del() frees the kobject"
REALITY: del = remove from sysfs only. put() handles memory.

TRAP 5: "sysfs is a separate system from kobjects"
REALITY: sysfs IS the kobject tree rendered as a filesystem.

TRAP 6: "EXPORT_SYMBOL exports to all code"
REALITY: Core kernel code can call any nonstatic function directly.
         EXPORT_SYMBOL makes it accessible to MODULES specifically.

TRAP 7: "insmod resolves dependencies like modprobe"
REALITY: insmod is dumb. modprobe resolves deps. Always use modprobe.

TRAP 8: "The release function in kref_put can be kfree"
REALITY: kref_put explicitly WARN_ONs this. Use container_of in a wrapper.
```

### One-Liner Mental Hooks

```
kobject  = DNA strand embedded in every device structure
ktype    = DNA function (what the DNA does) = ops/vtable
kset     = DNA family album (groups related DNA) = collection
kref     = badge counter (last badge returned = room is freed)
sysfs    = window into the kernel's device tree (/sys)
module   = kernel plugin (.ko = kernel object)
uevent   = kernel's doorbell (ring it → udevd answers → /dev created)
tainted  = "crime scene" flag (non-GPL module = don't trust this oops)
modprobe = smart loader (resolves family tree of deps)
insmod   = dumb loader (just loads, no questions asked)
```

---

*End of Chapter 17 Study Notes — Linux Kernel: Devices and Modules*
*Source: Linux Kernel Development (Robert Love), Chapter 17*
*Study artifact format: High-retention, interview-ready, source-code-oriented*
