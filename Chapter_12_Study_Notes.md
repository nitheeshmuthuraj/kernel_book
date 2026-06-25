# Chapter 12: Memory Management — Complete Study Artifact

---

## SECTION 1: CHAPTER SNAPSHOT

| Attribute | Detail |
|-----------|--------|
| **Chapter Name** | Memory Management |
| **Primary Subsystem / Theme** | Physical memory allocation: pages, zones, slab allocator, per-CPU data |
| **Why This Chapter Matters** | Every kernel subsystem allocates memory. Getting the wrong allocator, wrong GFP flag, or wrong context crashes the kernel or silently corrupts data. |
| **Book** | Linux Kernel Development (Robert Love) |
| **Chapter Number** | 12 |

### Top 10 Kernel Terms

| # | Term | One-Line Definition |
|---|------|---------------------|
| 1 | **struct page** | Kernel descriptor for one physical page frame |
| 2 | **Memory Zone** | Logical grouping of pages with similar hardware constraints |
| 3 | **GFP flags** | Bit-field controlling allocator behavior (can sleep? which zone? etc.) |
| 4 | **kmalloc** | Primary byte-granularity physically-contiguous kernel allocator |
| 5 | **vmalloc** | Virtually-contiguous but not necessarily physically-contiguous allocator |
| 6 | **Slab Allocator** | Object cache layer that eliminates per-subsystem free lists |
| 7 | **kmem_cache** | Slab cache descriptor for one specific object type |
| 8 | **High Memory** | Physical RAM not permanently mapped into the kernel virtual address space |
| 9 | **kmap / kmap_atomic** | APIs to temporarily map high-memory pages into kernel address space |
| 10 | **Per-CPU Data** | Per-processor variables that eliminate SMP locking |

### Top APIs / Structs / Files

| Category | Items |
|----------|-------|
| **Core allocation APIs** | `alloc_pages()`, `__get_free_pages()`, `kmalloc()`, `vmalloc()`, `kmem_cache_alloc()` |
| **Free APIs** | `__free_pages()`, `free_pages()`, `kfree()`, `vfree()`, `kmem_cache_free()` |
| **Slab lifecycle** | `kmem_cache_create()`, `kmem_cache_destroy()` |
| **High memory** | `kmap()`, `kunmap()`, `kmap_atomic()`, `kunmap_atomic()` |
| **Per-CPU** | `DEFINE_PER_CPU()`, `get_cpu_var()`, `put_cpu_var()`, `alloc_percpu()`, `free_percpu()` |
| **Key structs** | `struct page`, `struct zone`, `struct kmem_cache`, `struct slab` |
| **Key headers** | `<linux/mm_types.h>`, `<linux/gfp.h>`, `<linux/slab.h>`, `<linux/vmalloc.h>`, `<linux/highmem.h>`, `<linux/percpu.h>`, `<linux/mmzone.h>` |
| **Key source files** | `mm/page_alloc.c`, `mm/slab.c`, `mm/vmalloc.c`, `kernel/fork.c` |

### Prerequisites

- Virtual memory concepts (virtual vs. physical addresses, page tables, TLB)
- Process context vs. interrupt context
- Basic SMP / spinlock concepts
- `struct task_struct` and process lifecycle (Chapter 3)

### Most Interview-Relevant Topics

1. When to use `kmalloc` vs `vmalloc` vs slab allocator
2. GFP flags: `GFP_KERNEL` vs `GFP_ATOMIC` — when, why, what breaks
3. Physical memory zones on x86-32 (DMA / NORMAL / HIGHMEM)
4. How the slab allocator works (cache → slab → object hierarchy)
5. Why high memory exists and how `kmap` / `kmap_atomic` work
6. Per-CPU data: locking avoidance and cache invalidation reduction
7. Stack constraints in the kernel (single vs. two-page stacks, overflow consequences)
8. Why `vmalloc` is slower (TLB pressure, per-page mapping)

---

## SECTION 2: CHAPTER SUMMARY

### 2.1 Physical Pages (struct page)

**What:** The kernel represents every physical page frame with `struct page` (defined in `<linux/mm_types.h>`). Fields include `flags` (dirty, locked, etc.), `_count` (reference count), `_mapcount`, `private`, `mapping` (to `address_space`), `index`, `lru`, and `virtual`.

**Why it exists:** The MMU manages memory at page granularity. The kernel needs a per-frame metadata structure to track ownership, state, and mapping.

**Where used:** Everywhere — page allocator, slab allocator, page cache, swap subsystem, VMA mappings.

**What breaks if misunderstood:** Directly reading `_count` instead of using `page_count()` leads to off-by-one bugs. Confusing a virtual page descriptor with a physical page descriptor causes logic errors.

**Interview angle:** "What does struct page describe — virtual or physical memory?" Answer: physical. "How does the kernel track whether a page is free?" Answer: `page_count()` returns 0 when free (internally `_count == -1`).

---

### 2.2 Memory Zones

**What:** Hardware constraints force the kernel to partition physical memory into zones. On x86-32: `ZONE_DMA` (0–16 MB), `ZONE_NORMAL` (16–896 MB), `ZONE_HIGHMEM` (>896 MB). Represented by `struct zone` in `<linux/mmzone.h>`.

**Why it exists:** ISA DMA hardware can only reach the first 16 MB. On 32-bit x86, virtual address space limits mean pages above 896 MB cannot be permanently kernel-mapped. Zones provide a pooling mechanism to satisfy zone-specific allocation requests.

**Where used:** Every call to `alloc_pages()` eventually picks a zone. Zone watermarks drive the memory reclaim subsystem.

**What breaks if misunderstood:** Using `kmalloc` with `__GFP_HIGHMEM` is illegal because `kmalloc` returns a logical address and high memory pages may not have one. DMA allocations without `GFP_DMA` may allocate from ZONE_NORMAL, producing memory the device cannot reach.

**Interview angle:** "Why does x86-32 have a 896 MB split?" Answer: 32-bit kernel address space is 1 GB (3 GB–4 GB range), 128 MB is reserved for vmalloc + high-memory mappings, leaving 896 MB for direct low-memory.

---

### 2.3 Page Allocator (alloc_pages / __get_free_pages)

**What:** The lowest-level memory allocator. Returns 2^order physically contiguous pages. Core API: `alloc_pages(gfp_mask, order)` returns `struct page *`; `__get_free_pages(gfp_mask, order)` returns logical address.

**Why it exists:** Foundation of all kernel memory allocation. The buddy allocator at this level manages coalescing/splitting of page blocks.

**Where used:** Directly by drivers, slab layer, vmalloc, kernel module loader.

**What breaks if misunderstood:** Passing wrong `order` to free functions (`free_pages`) corrupts buddy allocator state. High memory allocations require `alloc_pages()`, not `__get_free_pages()`.

**Interview angle:** "What is the difference between `alloc_pages` and `__get_free_pages`?" Physical address vs. logical address return. Only `alloc_pages` works for high memory.

---

### 2.4 GFP Flags

**What:** A bitmask of type `gfp_t` that tells the allocator what it is allowed to do to satisfy a request. Three categories: action modifiers (can sleep? can do I/O?), zone modifiers (which zone?), and type flags (convenient combinations).

**Critical type flags:**

| Flag | Context | Sleep? | I/O? | FS? |
|------|---------|--------|------|-----|
| `GFP_KERNEL` | Process context | Yes | Yes | Yes |
| `GFP_ATOMIC` | IRQ / spinlock | No | No | No |
| `GFP_NOIO` | Block I/O path | Yes | No | No |
| `GFP_NOFS` | Filesystem path | Yes | Yes | No |
| `GFP_DMA` | DMA allocations | — | — | — |

**Why it exists:** The allocator must know if it is safe to sleep (schedule), swap pages, or call into the filesystem. Getting this wrong deadlocks or BUGs the kernel.

**What breaks if misunderstood:** Using `GFP_KERNEL` in an interrupt handler → kernel may sleep in interrupt context → `BUG()`. Using `GFP_NOFS` incorrectly in filesystem code → recursive filesystem calls → deadlock.

**Interview angle:** "You are in an interrupt handler and need to allocate memory. Which flag?" `GFP_ATOMIC`. "What happens if GFP_KERNEL is used in interrupt context?" The allocator may try to sleep, hitting a BUG() assertion.

---

### 2.5 kmalloc

**What:** `void *kmalloc(size_t size, gfp_t flags)` — allocates physically (and virtually) contiguous memory of at least `size` bytes. Declared in `<linux/slab.h>`. Built on top of the slab layer's general-purpose caches.

**Why it exists:** Provides byte-granular allocation without requiring callers to work at page granularity.

**Properties:** Physically contiguous, virtually contiguous, never returns less than requested, may return more (rounded up). Returns NULL on failure — always check.

**Interview angle:** "Is kmalloc memory physically contiguous?" Yes. "Why does that matter?" Required for DMA. "Is vmalloc memory physically contiguous?" No.

---

### 2.6 kfree

**What:** `void kfree(const void *ptr)` — frees a kmalloc allocation. `kfree(NULL)` is safe and explicitly handled.

**Pitfalls:** Double-free, freeing memory not from kmalloc, freeing with wrong size (not applicable here unlike free_pages), using memory after free. All are memory corruption bugs.

---

### 2.7 vmalloc

**What:** `void *vmalloc(unsigned long size)` — allocates virtually contiguous but not necessarily physically contiguous memory. Defined in `mm/vmalloc.c`, declared in `<linux/vmalloc.h>`.

**Why it exists:** Large allocations (module loading, large buffers) often cannot find large physically contiguous regions. vmalloc maps scattered physical pages into a contiguous virtual range.

**Performance cost:** Each vmalloc page requires individual page-table entries, causing TLB thrashing. Far slower than kmalloc for hot paths.

**Cannot sleep rule:** `vmalloc()` and `vfree()` may sleep — cannot be called from interrupt context.

**Interview angle:** "Why not always use vmalloc?" TLB pressure, per-page mapping overhead. "When is vmalloc appropriate?" Large allocations where physical contiguity is unnecessary (module loading, some driver firmware buffers).

---

### 2.8 Slab Allocator

**What:** An object-caching layer that sits between the page allocator and the kernel subsystems. Each type of frequently allocated object gets its own cache (`kmem_cache`). Each cache contains slabs (one or more contiguous pages). Each slab holds multiple objects.

**Why it exists:** Eliminates per-subsystem free lists, reduces fragmentation, improves allocation speed via object reuse, enables per-CPU object caches, supports NUMA-awareness and cache coloring.

**Three slab states:** full (no free objects), partial (some free), empty (all free). Allocations come from partial slabs first, then empty, creating new slabs only when needed.

**Key APIs:**
- `kmem_cache_create()` — create a cache (cannot be called from interrupt context)
- `kmem_cache_destroy()` — destroy a cache (all slabs must be empty first)
- `kmem_cache_alloc()` — allocate one object
- `kmem_cache_free()` — return one object to cache

**Interview angle:** "Why does task_struct use the slab allocator?" Processes are created and destroyed frequently. The slab cache keeps warm task_struct objects ready, avoiding repeated page allocation.

---

### 2.9 Kernel Stack

**What:** Each process has a small, fixed kernel stack (1 or 2 pages: 4–16 KB). Single-page stacks (4 KB on 32-bit) were introduced in 2.6 to reduce memory pressure from contiguous page allocation.

**Interrupt stacks:** When single-page stacks are enabled, interrupt handlers get their own per-CPU interrupt stack (one page per CPU) rather than borrowing the interrupted process's stack.

**Stack overflow:** Silent. Excess data corrupts whatever is below the stack — typically the `thread_info` structure. No protection. Causes crashes or silent corruption.

**Rules:** No `alloca()`, no large on-stack arrays/structs, keep stack usage under a few hundred bytes per function.

---

### 2.10 High Memory Mappings

**What:** Pages in ZONE_HIGHMEM (>896 MB on x86-32) have no permanent kernel virtual address. To use them, they must be temporarily mapped.

**kmap(struct page *):** Creates a permanent mapping. Can sleep — process context only. Must call `kunmap()` when done. Limited pool of permanent mapping slots.

**kmap_atomic(struct page *, enum km_type):** Creates a temporary (atomic) mapping. Cannot sleep. Disables kernel preemption. Safe in interrupt context. Overwrites previous temporary mapping for that slot — `kunmap_atomic` re-enables preemption.

**Interview angle:** "Can you use kmap in an interrupt handler?" No — it may sleep. Use `kmap_atomic`. "Why are temporary mappings unique per-CPU?" Preemption is disabled to ensure the mapping slot is not reused on the same CPU.

---

### 2.11 Per-CPU Allocations

**What:** Data declared per-CPU exists in separate instances for each processor. Eliminates cache ping-pong and avoids SMP locks for per-processor state.

**Compile-time:** `DEFINE_PER_CPU(type, name)` + `get_cpu_var()` / `put_cpu_var()`. Lives in `.data.percpu` section — not available to modules.

**Runtime:** `alloc_percpu(type)` / `free_percpu()` + `get_cpu_var(ptr)` / `put_cpu_var(ptr)`. Works for modules.

**Safety rule:** Must disable kernel preemption while accessing per-CPU data (get_cpu_var does this automatically). Never sleep between `get_cpu_var` and `put_cpu_var`. Do not use `smp_processor_id()` alone — it does not disable preemption.

**Interview angle:** "Why does per-CPU data reduce locking?" Each CPU accesses only its own copy; no shared state to protect. "What does get_cpu_var do beyond returning the data?" Disables kernel preemption.

---

## SECTION 3: MEMORY MAP (Hierarchical Tree)

```
Chapter 12: Memory Management
│
├── Physical Memory Abstraction
│   ├── struct page  (one per physical page frame)
│   │   ├── flags (dirty, locked, ...)
│   │   ├── _count (reference count, use page_count())
│   │   ├── mapping (→ address_space)
│   │   └── virtual (NULL for high memory)
│   │
│   └── Memory Zones  (struct zone in <linux/mmzone.h>)
│       ├── ZONE_DMA        (x86: 0–16 MB)
│       ├── ZONE_DMA32      (32-bit DMA devices)
│       ├── ZONE_NORMAL     (x86: 16–896 MB)
│       └── ZONE_HIGHMEM    (x86-32: >896 MB)
│
├── Allocation Interfaces
│   │
│   ├── Page Allocator (low-level)  <linux/gfp.h>
│   │   ├── alloc_pages(gfp, order)     → struct page *
│   │   ├── __get_free_pages(gfp,order) → logical addr
│   │   ├── alloc_page(gfp)             → single page
│   │   ├── __get_free_page(gfp)        → single page addr
│   │   └── get_zeroed_page(gfp)        → zeroed page addr
│   │   Free: __free_pages / free_pages / free_page
│   │
│   ├── kmalloc  <linux/slab.h>
│   │   ├── Physically + virtually contiguous
│   │   ├── Byte-granular
│   │   ├── Built on slab general-purpose caches
│   │   └── kfree() to release
│   │
│   ├── vmalloc  <linux/vmalloc.h>  mm/vmalloc.c
│   │   ├── Virtually contiguous only
│   │   ├── Large allocations (modules, firmware)
│   │   ├── TLB pressure vs kmalloc
│   │   └── vfree() to release
│   │
│   └── Slab Allocator  mm/slab.c
│       ├── kmem_cache  (per-object-type cache)
│       │   ├── slabs_full
│       │   ├── slabs_partial  ← allocations prefer this
│       │   └── slabs_empty
│       ├── struct slab  (one or more contiguous pages)
│       └── Objects  (cached instances of specific types)
│
├── GFP Flags  <linux/gfp.h>
│   ├── Action Modifiers (__GFP_WAIT, __GFP_IO, __GFP_FS, ...)
│   ├── Zone Modifiers   (__GFP_DMA, __GFP_DMA32, __GFP_HIGHMEM)
│   └── Type Flags       (GFP_KERNEL, GFP_ATOMIC, GFP_NOIO, GFP_NOFS, GFP_DMA)
│
├── Kernel Stack
│   ├── 1 or 2 pages per process (4–16 KB)
│   ├── Single-page stacks: interrupt handlers get own stack
│   └── Overflow → silent corruption of thread_info + data below
│
├── High Memory Mappings  <linux/highmem.h>
│   ├── kmap(page)          → permanent, can sleep
│   ├── kunmap(page)
│   ├── kmap_atomic(page, km_type)  → temporary, no sleep, disables preempt
│   └── kunmap_atomic(kvaddr, km_type)
│
└── Per-CPU Data  <linux/percpu.h>
    ├── Compile-time: DEFINE_PER_CPU / get_cpu_var / put_cpu_var
    └── Runtime:      alloc_percpu / free_percpu / get_cpu_var / put_cpu_var
```

---

## SECTION 4: MENTAL MODELS

### 4.1 struct page — The Property Deed Analogy

**Analogy:** `struct page` is like a property deed in a city registry. The deed does not contain the building (data) — it records metadata: who owns it, its condition (dirty/clean), how many people hold a lease (reference count), and the address (virtual field).

**Where it helps:** Understanding that `struct page` is about physical pages, not virtual mappings. Data can be swapped out and the page reused; the deed gets a new owner.

**Where it breaks:** Unlike a real deed, one physical page can be transiently associated with different tenants over time (via swapping), and the "deed" is reused.

**Cross-subsystem interaction:** Page cache uses `mapping` field; swap uses `private`; process page tables point to the underlying physical page this structure describes.

---

### 4.2 Memory Zones — The Post Office Analogy

**Analogy:** Zones are like post office districts with special mail restrictions. ZONE_DMA is the "express lane" that only certain old delivery trucks can access. ZONE_NORMAL is the standard residential zone. ZONE_HIGHMEM is a remote suburb that regular city maps do not show — you need a special temporary map to find addresses there.

**Where it helps:** Understanding why allocations cannot cross zone boundaries, and why ZONE_DMA must be conserved.

**Where it breaks:** Unlike postal districts, a ZONE_DMA allocation can be used by anyone, but ZONE_NORMAL cannot be used for DMA — the restriction is one-directional.

---

### 4.3 GFP Flags — The Restaurant Order Analogy

**Analogy:** GFP flags are like dietary restrictions on a food order. `GFP_KERNEL` = "I'll eat anything, take your time." `GFP_ATOMIC` = "Allergy alert: cannot wait, no substitutions." `GFP_NOIO` = "No shellfish (no disk I/O)." `GFP_NOFS` = "No shellfish, no fish (no FS I/O)." `GFP_DMA` = "Must come from the special DMA kitchen."

**Where it helps:** Remembering which flag to use in which context.

**Where it breaks:** Unlike food allergies, misusing GFP flags does not cause immediate visible failure — it causes hard-to-debug kernel panics or deadlocks later.

---

### 4.4 Slab Allocator — The Restaurant Pre-Prep Analogy

**Analogy:** The slab allocator is like a kitchen that pre-preps ingredients. A `kmem_cache` is like a prep station for one specific dish (e.g., task_struct = a chopped salad station). Slabs are the prep containers. Objects are the pre-chopped portions. When a waiter (kernel code) needs a salad, the prep station instantly provides one from a partial container rather than starting from scratch. When the salad is returned (freed), it goes back to the partial container for reuse.

**Where it helps:** Understanding why creating and destroying many objects of the same type benefits from a dedicated cache.

**Where it breaks:** The slab allocator does not help with one-off large allocations — a `kmem_cache` is only worth creating if the object is frequently recycled.

**Cross-subsystem:** `kmalloc` itself is built on top of a family of slab caches for common sizes (32B, 64B, 128B, ...). The inode cache, task_struct cache, dentry cache are all slab caches.

---

### 4.5 vmalloc vs kmalloc — The Road Analogy

**Analogy:** `kmalloc` gives you a straight highway — physically contiguous, fast, DMA-able. `vmalloc` gives you a scenic route — stitches together disconnected country roads (physical pages) and puts up consistent mile markers (virtual addresses), but every car (memory access) needs to consult a large map (TLB), causing delays.

**Where it helps:** Understanding the performance trade-off.

**Where it breaks:** The analogy understates the severity — TLB misses cause cache flushes and stalls on every page boundary in a vmalloc region.

---

### 4.6 Per-CPU Data — The Local Storage Locker Analogy

**Analogy:** Per-CPU data is like a row of gym lockers, one per employee. Each employee only ever opens their own locker. No need for a key-sharing system (lock). The only rule: don't fall asleep in the locker room (don't sleep while accessing per-CPU data) or you might wake up at a different locker (CPU migration).

**Where it breaks:** The analogy fails when you need to read another CPU's locker (`per_cpu(name, cpu)++`), which requires explicit locking.

---

## SECTION 5: FIRST-PRINCIPLES EXPLANATION

### 5.1 Why Pages as the Unit of Management?

**Problem:** CPUs address bytes. Hardware MMUs translate virtual-to-physical at page granularity. Page tables exist per page. Hardware TLB caches page-sized mappings.

**Constraint:** If the kernel managed memory at byte granularity, every byte would need a metadata entry — billions of entries for a multi-GB system.

**Design:** Standardize on page size (4 KB or 8 KB). One `struct page` per frame. 40 bytes × 262,144 pages (4 GB / 4 KB pages) ≈ 10 MB overhead — acceptable.

**Trade-off:** Internal fragmentation for small allocations (solved by slab allocator). External fragmentation managed by buddy allocator.

**Without it:** No way to track page ownership, reference counts, or dirty/free state. Memory management becomes impossible.

---

### 5.2 Why Zones Exist

**Problem 1:** ISA DMA hardware physically wired to address only the first 16 MB.
**Problem 2:** On 32-bit x86, the kernel virtual address space is 1 GB (0xC0000000–0xFFFFFFFF). After reserving space for page tables, vmalloc, and fixed mappings, only ~896 MB can be permanently identity-mapped.

**Alternative design:** Mark each page with its DMA capability. Overhead: per-page flag already exists, but the allocator would need to search all memory for DMA-capable pages — O(n) worst case.

**Chosen design:** Pre-partition into zones so allocations from a zone are guaranteed to satisfy constraints. O(1) zone selection.

**Trade-off:** Zone fragmentation — ZONE_DMA can run out while ZONE_NORMAL has free pages. Managed via watermarks and zone reclaim.

---

### 5.3 Why GFP_ATOMIC Cannot Sleep

**Problem:** Memory allocation may require evicting cached pages, waiting for I/O, or calling into the scheduler. In interrupt context there is no process to reschedule — the interrupt handler runs on top of whatever process was interrupted, and calling `schedule()` there is undefined behavior that corrupts the run queue.

**Constraint:** The allocator must be usable from any context.

**Design:** GFP flags carry context capabilities. `GFP_ATOMIC` strips `__GFP_WAIT` — the allocator is limited to what is immediately available (reserved emergency pools, free objects). Higher failure rate, zero blocking.

**Without it:** Every interrupt handler would need to pre-allocate all memory, or the system would deadlock on the first IRQ-triggered allocation.

---

### 5.4 Why Slab Allocator Reduces Fragmentation

**Problem:** Frequent `alloc_pages/free_pages` of same-sized objects causes the buddy allocator to split and merge blocks repeatedly. After fragmentation, large contiguous blocks become unavailable even when total free memory is sufficient.

**First principle:** If objects are always the same size and always returned to the same pool, fragmentation within that pool is impossible — the free list always contains exactly-right-sized slots.

**Design:** Each cache is homogeneous. Slabs are reclaimed wholesale only when completely empty. Partial slabs remain warm — next allocation hits a pre-allocated object.

**Performance:** `kmem_cache_alloc` on a warm cache is essentially a list-pop operation plus a lock acquisition. Far cheaper than page allocator round-trips.

---

### 5.5 Why vmalloc Is Slower Than kmalloc

**Physical contiguity requires a large buddy-system block.** For a 1 MB allocation, kmalloc needs 256 contiguous 4 KB pages — increasingly rare as the system runs. vmalloc can use 256 scattered pages.

**Performance cost of vmalloc:**
1. Page table entries must be manually populated for each page.
2. The kernel's page tables (in the vmalloc range) must be synchronized across CPUs (on x86, a TLB shootdown or lazy sync).
3. Every virtual-to-physical translation crosses a page boundary: TLB miss rate is proportional to the number of distinct pages accessed, not the total bytes accessed. For a 256-page vmalloc buffer accessed sequentially, 256 TLB entries are needed vs. 1 for a physically contiguous buffer.

**Rule of thumb:** Use vmalloc only for large, infrequently accessed buffers (module text, firmware).

---

### 5.6 Why High Memory Exists and Why kmap Is Needed

**Root cause:** 32-bit virtual address space = 4 GB. Linux splits: 3 GB user, 1 GB kernel. The 1 GB kernel space must hold kernel text, data, page tables, vmalloc area, and direct-mapped physical memory. 896 MB is direct-mapped (identity-mapped at boot). Everything above 896 MB physical has no permanent virtual address.

**Solution:** A reserved window (128 MB on x86-32) is used for temporary and permanent high-memory mappings (`kmap` / `kmap_atomic`).

**Limitation:** kmap slots are finite. If all kmap slots are in use, `kmap()` blocks. This is why `kmap_atomic()` uses a different (reserved, per-CPU) set of slots and cannot block.

**64-bit systems:** ZONE_HIGHMEM is empty — all physical memory fits within the 64-bit virtual address space.

---

### 5.7 Per-CPU Data: Correctness Without Locking

**Problem:** SMP locks are expensive. Cache coherence protocols broadcast invalidations across all CPUs on every write to a shared cache line ("false sharing" or "cache thrashing").

**Insight:** If data is logically per-CPU (counters, current task pointer, scheduler runqueues), no synchronization is needed as long as only one CPU touches each instance.

**Design:** Allocate N copies, one per CPU. Align each to cache line boundaries to prevent false sharing between CPUs. Use CPU number as index.

**Safety invariant:** Only the current CPU modifies its instance. Enforced by: (a) the programmer following the convention, and (b) disabling preemption to prevent CPU migration mid-operation.

**Trade-off:** More memory (N copies). Worth it for frequently accessed data: eliminates atomic operations, spinlocks, and cache coherence traffic.

---

## SECTION 6: DEEP DIVE BY MAJOR CONCEPT

### 6.1 struct page

**A. What it is:** A 40-byte kernel structure representing one physical page frame. Defined in `<linux/mm_types.h>`.

**B. Why it exists:** The MMU manages memory at page granularity. The kernel needs metadata per frame for reference counting, state tracking, and allocation management.

**C. Core mechanism:**
1. At boot, `mem_map[]` array is populated with one `struct page` per physical frame.
2. Page allocator marks pages free/used by manipulating `_count`.
3. Page cache uses `mapping` to link a page to a file's `address_space`.
4. LRU subsystem uses `lru` list head for reclaim.

**D. Important fields:**

| Field | Type | Purpose |
|-------|------|---------|
| `flags` | `unsigned long` | Status bits (dirty, locked, referenced, uptodate, ...) |
| `_count` | `atomic_t` | Reference count; -1 = free; use `page_count()` |
| `_mapcount` | `atomic_t` | Number of page-table mappings |
| `mapping` | `struct address_space *` | Points to owner's address space |
| `private` | `unsigned long` | Private data (buffer_head pointers, etc.) |
| `lru` | `struct list_head` | LRU list linkage for reclaim |
| `virtual` | `void *` | Virtual address; NULL for high memory |

**E. Source files:** `<linux/mm_types.h>` (definition), `<linux/page-flags.h>` (flag definitions), `mm/page_alloc.c` (initialization).

**F. Runtime behavior:** `page_count(page)` reads `_count + 1`. When `_count` drops to -1 (page_count = 0), the page is returned to the free list.

**G. Debugging view:**
```
# Read /proc/meminfo for zone-level stats
cat /proc/meminfo
# For page-level debugging, use crash utility or /proc/kcore
# In kernel: dump_page(page, "reason") prints page flags, count
```

**H. Interview lens:** "What is the relationship between struct page and virtual addresses?" — struct page describes physical frames. Virtual addresses are in page tables. A physical page can be mapped at multiple virtual addresses simultaneously.

**I. Memory hook:** "struct page = physical frame's ID card." One per frame. Survives swaps. Data is transient; the descriptor is permanent.

---

### 6.2 Memory Zones

**A. What it is:** Logical partition of physical memory based on hardware constraints. Defined by `struct zone` in `<linux/mmzone.h>`.

**B. Why it exists:** Hardware (ISA DMA, 32-bit MMU limits) constrains which physical addresses are usable for which purposes.

**C. Core mechanism — Zone selection in alloc_pages:**
```
1. gfp_mask analyzed → zone modifier extracted
2. Zone list iterated (preferred zone first, then fallbacks)
3. Watermark check: is free memory above min watermark?
4. If yes: allocate from zone
5. If no: try next fallback zone or invoke reclaim (kswapd)
```

**D. Key struct zone fields:**

| Field | Purpose |
|-------|---------|
| `watermark[NR_WMARK]` | min/low/high watermarks for reclaim |
| `lowmem_reserve[]` | reserves to prevent zone exhaustion |
| `pageset[NR_CPUS]` | per-CPU page cache for hot pages |
| `free_area[MAX_ORDER]` | buddy system free lists per order |
| `lock` | spinlock protecting the structure |
| `name` | "DMA", "Normal", "HighMem" |

**E. Source files:** `<linux/mmzone.h>`, `mm/page_alloc.c`.

**F. Runtime behavior:** Zone watermarks trigger background reclaim (kswapd wakes when free pages drop below `low` watermark). Direct reclaim occurs below `min` watermark.

**G. Debugging:**
```
cat /proc/zoneinfo        # watermarks, free pages per zone
cat /proc/buddyinfo       # free blocks per order per zone
```

**H. Interview lens:** "On x86-64, does ZONE_HIGHMEM exist?" No — 64-bit address space can directly map all physical memory.

**I. Memory hook:** "Zone = postal district with delivery restrictions."

---

### 6.3 Page Allocator

**A. What it is:** The buddy-system-based low-level allocator. Allocates 2^order physically contiguous pages.

**B. Why it exists:** Foundation layer. All other allocators (slab, vmalloc, kmalloc) ultimately call into it.

**C. Core mechanism (buddy system):**
```
Freelist organized as MAX_ORDER lists (order 0 to 10 typically)
Order N list: blocks of 2^N contiguous pages

Allocation of order 3 (8 pages):
  1. Check order-3 free list
  2. If empty, split an order-4 block → two order-3 blocks
  3. Return one, put the other in order-3 free list
  4. If order-4 also empty, split order-5, etc.

Freeing:
  1. Place block in order-N free list
  2. Check if "buddy" block is also free
  3. If yes, merge into order-(N+1) block
  4. Repeat upward until no free buddy
```

**D. Important APIs:**

| API | Returns | Notes |
|-----|---------|-------|
| `alloc_pages(gfp, order)` | `struct page *` | Can allocate high memory |
| `__get_free_pages(gfp, order)` | `unsigned long` (logical addr) | Cannot allocate high memory |
| `alloc_page(gfp)` | `struct page *` | order=0 wrapper |
| `__get_free_page(gfp)` | `unsigned long` | order=0 wrapper |
| `get_zeroed_page(gfp)` | `unsigned long` | Zeroed, order=0, security |
| `page_address(page)` | `void *` | Convert struct page to virtual addr |
| `__free_pages(page, order)` | void | Free by struct page |
| `free_pages(addr, order)` | void | Free by logical address |

**E. Source files:** `mm/page_alloc.c`, `<linux/gfp.h>`.

**F. Runtime behavior:** Hot-path goes through per-CPU page cache (`pageset`) for order-0 allocations before touching the zone lock. Reduces contention on multicore systems.

**G. Debugging:**
```
cat /proc/buddyinfo     # free blocks per order per zone per node
echo m > /proc/sysrq-trigger   # dump memory info
```

**H. Interview lens:** "What order would you pass to allocate 64 KB on a 4 KB page system?" order=4 (2^4 = 16 pages × 4 KB = 64 KB).

**I. Memory hook:** "Power-of-two buddy blocks, always know your order."

---

### 6.4 GFP Flags

**A. What it is:** Bitmask controlling allocator behavior. `gfp_t` = `unsigned int`.

**B. Why it exists:** Same allocator code is called from wildly different contexts (interrupt handlers, filesystem, DMA drivers). Flags parameterize what the allocator is allowed to do.

**C. Core mechanism:**
```
Caller passes gfp_mask to alloc_pages()
  → Zone modifier extracted → target zone chosen
  → Action modifiers checked:
     - __GFP_WAIT set? → allocator may call schedule()
     - __GFP_IO set?   → may submit block I/O
     - __GFP_FS set?   → may call filesystem code
  → If allocation fails and retry permitted:
     - Try memory compaction
     - Try OOM killer (if desperate)
     - Block on wait queue (if __GFP_WAIT)
```

**D. Flag composition:**

```
GFP_KERNEL = __GFP_WAIT | __GFP_IO | __GFP_FS
GFP_ATOMIC = __GFP_HIGH                        (no wait)
GFP_NOIO   = __GFP_WAIT                        (no I/O)
GFP_NOFS   = __GFP_WAIT | __GFP_IO             (no FS)
GFP_DMA    = __GFP_DMA
```

**E. Source files:** `<linux/gfp.h>`, `<linux/slab.h>` (includes gfp.h).

**F. Runtime behavior:** `GFP_ATOMIC` draws from emergency memory reserves (`__GFP_HIGH`). GFP_ATOMIC failure is more common under memory pressure than GFP_KERNEL failure.

**G. Debugging:**
```
# OOM killer log in dmesg shows allocation context
dmesg | grep -A 20 "Out of memory"
# /proc/slabinfo shows slab allocation failures
```

**H. Interview lens:**

Common trap: "Can I use `__GFP_HIGHMEM` with `kmalloc`?" No — kmalloc needs a logical address; high memory may not have one. Use `alloc_pages()` + `kmap()` instead.

**I. Memory hook:** "GFP = Get Free Pages. The flags tell it how badly you want them and what sacrifices are allowed."

---

### 6.5 kmalloc and kfree

**A. What it is:** `void *kmalloc(size_t size, gfp_t flags)` — physically and virtually contiguous byte-granular allocator. Internally uses per-size slab caches.

**B. Why it exists:** Most kernel objects are small and do not require page-aligned, page-sized chunks.

**C. Core mechanism:**
```
kmalloc(size, flags):
  1. Round size up to nearest slab cache size class
     (32, 64, 128, 256, 512, 1024, 2048, ... bytes)
  2. Call kmem_cache_alloc() on appropriate general-purpose cache
  3. Return pointer to object

kfree(ptr):
  1. Find owning slab cache from page metadata
  2. Return object to that cache
  3. If slab becomes empty AND memory pressure → return pages
```

**D. API:**

| Function | Notes |
|----------|-------|
| `kmalloc(size, flags)` | Returns physically contiguous memory |
| `kfree(ptr)` | `kfree(NULL)` is safe |
| `kzalloc(size, flags)` | kmalloc + zero-fill (not in chapter but common) |
| `krealloc(ptr, size, flags)` | Resize (not in chapter) |

**E. Source files:** `<linux/slab.h>`, `mm/slab.c`.

**F. Runtime behavior:** Always check return value. No implicit retry on failure in production code. May return more memory than requested (rounded up).

**G. Debugging:**
```
cat /proc/slabinfo         # sizes, usage, per-CPU caches
slabinfo -s                # sorted by size
slabtop                    # top-like view of slab usage
kmemleak                   # kernel memory leak detector (CONFIG_DEBUG_KMEMLEAK)
KASAN                      # kernel address sanitizer
```

**H. Interview lens:** "What is the maximum size you can allocate with kmalloc?" Typically 4 MB (order-10 × 4 KB) — architecture and kernel config dependent. Larger allocations should use vmalloc.

**I. Memory hook:** "kmalloc = kernel malloc. Physically contiguous. Always check NULL."

---

### 6.6 vmalloc and vfree

**A. What it is:** `void *vmalloc(unsigned long size)` — virtually contiguous, physically non-contiguous allocator. Declared in `<linux/vmalloc.h>`, implemented in `mm/vmalloc.c`.

**B. Why it exists:** Large allocations fail if they require many physically contiguous pages. vmalloc uses scattered pages stitched together via page tables.

**C. Core mechanism:**
```
vmalloc(size):
  1. Determine number of pages needed
  2. Allocate individual pages via alloc_page() (order-0)
  3. Find free virtual address range in vmalloc area
     (VMALLOC_START to VMALLOC_END, 128 MB on x86-32)
  4. Populate kernel page tables to map scattered pages
  5. Return virtual address of the range

vfree(addr):
  1. Walk page tables of the vmalloc region
  2. Free each individual page
  3. Unmap and free the virtual address range
```

**D. API:**

| Function | Notes |
|----------|-------|
| `vmalloc(size)` | May sleep. Not for interrupt context. |
| `vfree(ptr)` | May sleep. Not for interrupt context. |
| `vmalloc_to_page(addr)` | Get struct page from vmalloc address |
| `is_vmalloc_addr(addr)` | Check if address is in vmalloc range |

**E. Source files:** `mm/vmalloc.c`, `<linux/vmalloc.h>`.

**F. Runtime behavior:** vmalloc range is between kernel direct-map and fixmap areas. On x86-32: VMALLOC_START = 0xF8000000 region (after high-memory kmap area). TLB entries for vmalloc range must be propagated to all CPUs on page-fault.

**G. Debugging:**
```
cat /proc/vmallocinfo     # all vmalloc allocations with size and caller
```

**H. Interview lens:** "Why is vmalloc not used for DMA?" DMA hardware needs physically contiguous memory. vmalloc regions are scattered. Use `kmalloc` or `dma_alloc_coherent()` for DMA.

**I. Memory hook:** "vmalloc = virtual illusion of contiguity. Like a map stitching disconnected roads."

---

### 6.7 Slab Allocator

**A. What it is:** An object-caching allocator. One `kmem_cache` per object type. Each cache holds slabs (1+ contiguous pages). Each slab holds N objects.

**B. Why it exists:** See Section 5.4. Eliminates fragmentation, reduces allocation latency via object reuse, enables NUMA awareness and cache coloring.

**C. Core mechanism:**
```
Cache hierarchy:
  kmem_cache
    ├── slabs_full   (list of fully used slabs)
    ├── slabs_partial (list of partially used slabs) ← preferred for alloc
    └── slabs_empty  (list of empty slabs)

Allocation path (kmem_cache_alloc):
  1. Check slabs_partial → if exists, take first free object
  2. Check slabs_empty   → if exists, take first free object
  3. Neither: call kmem_getpages() → __get_free_pages() → new slab
  4. Mark object allocated, return pointer

Free path (kmem_cache_free):
  1. Find owning slab via page struct
  2. Mark object free in slab
  3. Move slab from slabs_full → slabs_partial (or slabs_empty)
  4. If memory pressure: kmem_freepages() → free_pages() on empty slabs

Per-CPU cache (array cache):
  Each CPU has a local magazine of cached objects
  Alloc: drain from local cache (no lock needed)
  Free: return to local cache (no lock needed)
  Magazine swap triggers when local cache is full/empty
```

**D. Important APIs:**

| API | Notes | Context |
|-----|-------|---------|
| `kmem_cache_create(name, size, align, flags, ctor)` | Creates cache | Cannot sleep; may not call from IRQ |
| `kmem_cache_destroy(cachep)` | Destroys cache; all slabs must be empty | May sleep |
| `kmem_cache_alloc(cachep, flags)` | Allocates one object | GFP_KERNEL or GFP_ATOMIC |
| `kmem_cache_free(cachep, objp)` | Returns object to cache | Any context |

**kmem_cache_create flags:**

| Flag | Effect |
|------|--------|
| `SLAB_HWCACHE_ALIGN` | Align objects to hardware cache lines (performance) |
| `SLAB_POISON` | Fill with 0xa5a5a5a5 on free (debug: catches use-after-free) |
| `SLAB_RED_ZONE` | Insert red zones around objects (buffer overrun detection) |
| `SLAB_PANIC` | panic() on allocation failure (use for critical caches) |
| `SLAB_CACHE_DMA` | Allocate slabs from ZONE_DMA |

**E. Source files:** `mm/slab.c`, `<linux/slab.h>`, `<linux/kmem_cache.h>`.

**F. Runtime behavior — real example (task_struct):**
```c
// kernel/fork.c
task_struct_cachep = kmem_cache_create("task_struct",
    sizeof(struct task_struct),
    ARCH_MIN_TASKALIGN,
    SLAB_PANIC | SLAB_NOTRACK,
    NULL);

// do_fork() → dup_task_struct()
tsk = kmem_cache_alloc(task_struct_cachep, GFP_KERNEL);

// process exit → free_task_struct()
kmem_cache_free(task_struct_cachep, tsk);
```

**G. Debugging:**
```
cat /proc/slabinfo          # all caches: name, active_objs, total_objs, obj_size
slabtop                     # interactive, sorted by usage
cat /sys/kernel/slab/       # per-cache tuning (SLUB allocator in modern kernels)
CONFIG_SLAB_DEBUG           # enables SLAB_POISON and SLAB_RED_ZONE behavior
CONFIG_KASAN                # kernel address sanitizer (modern replacement)
```

**H. Interview lens:** "Why is the task_struct cache named task_struct_cachep with '_cachep'?" Convention: `_cachep` suffix signals this pointer refers to a slab cache. "What is slab coloring?" Objects are offset within slabs so that identically-positioned objects in different slabs don't all map to the same cache line, reducing cache line conflicts.

**I. Memory hook:** "Slab = pre-sliced bread. Grab a slice (object), eat it (use it), return it to the loaf (cache). Don't bake new bread (allocate pages) until the loaf is gone."

---

### 6.8 Kernel Stack

**A. What it is:** Fixed-size per-process stack in kernel space. Historically 2 pages (8 KB on 32-bit, 16 KB on 64-bit). 2.6 kernel introduced optional 1-page stacks.

**B. Why it exists:** Memory efficiency. No dynamic growth. Interrupt handlers historically shared the interrupted process's stack.

**C. Core mechanism:**
```
Stack layout (2-page, 32-bit):
  High address: top of stack (initial SP)
  [stack grows down]
  ...
  Low address: thread_info structure (at page boundary)

Single-page with interrupt stacks:
  Process stack: 1 page (4 KB)
  Interrupt stack: 1 page per CPU (in irq_ctx array)
  IRQ handler switches to interrupt stack on entry
```

**D. Important constraints:**
- No `alloca()` — variable-length stack allocation is forbidden
- No large stack arrays/structs (>200 bytes total per function rule of thumb)
- Stack overflow is silent — corrupts `thread_info` or data below
- Kernel does not guard pages or detect overflow automatically

**E. Source files:** `arch/x86/kernel/irq_32.c` (interrupt stacks), `arch/x86/include/asm/page_32.h` (THREAD_SIZE).

**F. Runtime behavior:** `thread_info` lives at the bottom of the kernel stack. Overflow writes over `thread_info.flags`, corrupting preempt count, task pointer, etc. — subtle and catastrophic.

**G. Debugging:**
```
CONFIG_DEBUG_STACKOVERFLOW  # warn on stack usage nearing limit
CONFIG_FRAME_POINTER        # enables stack unwinding
CONFIG_STACK_VALIDATION     # objtool static stack depth checking
/proc/*/wchan               # what kernel function a process is sleeping in
```

**H. Interview lens:** "What happens when the kernel stack overflows?" Silent corruption of thread_info and adjacent data. No signal, no fault. Machine may crash or silently misbehave. "Why is the stack so small?" Memory efficiency — thousands of processes, each with a kernel stack.

**I. Memory hook:** "Kernel stack = thin ice. Don't put elephants on it."

---

### 6.9 High Memory Mappings

**A. What it is:** Mechanism to access ZONE_HIGHMEM pages (>896 MB on x86-32) that have no permanent kernel virtual address.

**B. Why it exists:** 32-bit kernel address space cannot permanently map all physical RAM above 896 MB. A window of virtual address space is reserved for temporary mappings.

**C. Core mechanism:**

```
kmap(page):
  If page is in low memory:
    return page_address(page)   // already mapped
  Else (high memory):
    Wait for a slot in pkmap_page_table (permanent kmap area)
    Map the page into the slot
    Return virtual address
    [caller must eventually call kunmap()]

kmap_atomic(page, km_type):
  Disable preemption (per-CPU fixmap slots)
  Select fixmap slot based on km_type
  Update page table entry for that slot
  Flush TLB for that address
  Return virtual address
  [NO sleep allowed between kmap_atomic and kunmap_atomic]
```

**D. Important APIs:**

| API | Sleeps? | Context | Notes |
|-----|---------|---------|-------|
| `kmap(page)` | Yes | Process only | Permanent mapping; limited slots |
| `kunmap(page)` | No | Any | Release permanent mapping |
| `kmap_atomic(page, type)` | No | Any (IRQ safe) | Disables preemption |
| `kunmap_atomic(addr, type)` | No | Any | Re-enables preemption |

**E. Source files:** `<linux/highmem.h>`, `mm/highmem.c`.

**F. Runtime behavior:** Modern 64-bit kernels have ZONE_HIGHMEM empty. These APIs are primarily relevant for 32-bit embedded or legacy systems. On 64-bit, `kmap()` is essentially a no-op that returns `page_address()`.

**G. Debugging:** `/proc/meminfo` shows HighTotal/HighFree. `kmap` slot exhaustion shows up as `kmap()` blocking for extended periods.

**H. Interview lens:** "Why can't you use kmap in a softirq?" kmap may sleep (waiting for a free kmap slot). Softirqs cannot sleep. Use `kmap_atomic`. "What does kmap_atomic do that kmap does not?" Disables kernel preemption; never blocks; uses per-CPU fixmap slots.

**I. Memory hook:** "kmap = temporary visitor badge for high memory. Atomic kmap = instant badge, no waiting."

---

### 6.10 Per-CPU Data

**A. What it is:** Variables instantiated once per CPU to avoid SMP locking and cache line bouncing.

**B. Why it exists:** Shared data protected by locks causes cacheline transfers between CPUs. Per-CPU data eliminates sharing entirely for appropriate data.

**C. Core mechanism:**
```
Compile-time:
  DEFINE_PER_CPU(long, my_counter)
  → Creates my_counter__percpu[NR_CPUS] in .data.percpu section
  → Linker places each CPU's data in separate cache line

Access:
  cpu = get_cpu_var(my_counter)  // disables preemption
  my_counter++
  put_cpu_var(my_counter)        // re-enables preemption

Runtime (dynamic):
  ptr = alloc_percpu(struct foo)  // alloc N instances, one per CPU
  foo = get_cpu_var(ptr)          // get this CPU's instance
  /* use foo */
  put_cpu_var(ptr)
  free_percpu(ptr)
```

**D. Important APIs:**

| API | Notes |
|-----|-------|
| `DEFINE_PER_CPU(type, name)` | Declare compile-time per-CPU variable |
| `DECLARE_PER_CPU(type, name)` | External declaration |
| `get_cpu_var(name)` | Returns lvalue; disables preemption |
| `put_cpu_var(name)` | Re-enables preemption |
| `per_cpu(name, cpu)` | Access specific CPU's copy; NO preempt disable |
| `alloc_percpu(type)` | Runtime per-CPU allocation |
| `free_percpu(ptr)` | Free all instances |
| `smp_processor_id()` | Read CPU# WITHOUT disabling preemption (dangerous) |
| `get_cpu()` | Read CPU# AND disable preemption |
| `put_cpu()` | Re-enable preemption after get_cpu() |

**E. Source files:** `<linux/percpu.h>`, `<asm/percpu.h>`, `mm/slab.c`.

**F. Runtime behavior:** `alloc_percpu` aligns allocations to cache line boundaries to prevent false sharing. All per-CPU instances live in contiguous per-CPU sections in memory.

**G. Debugging:**
```
cat /proc/net/dev           # per-CPU network counters aggregated
/sys/bus/cpu/               # CPU info
CONFIG_DEBUG_PREEMPT        # catches uses of smp_processor_id() without preempt disabled
```

**H. Interview lens:** "What is the difference between `get_cpu_var` and `per_cpu`?" `get_cpu_var` disables preemption. `per_cpu` does not — use with explicit locking when accessing another CPU's data. "Can you sleep between get_cpu_var and put_cpu_var?" No — you might wake up on a different CPU.

**I. Memory hook:** "Per-CPU = each CPU has its own drawer. Lock the cabinet only when another CPU needs to look in your drawer."

---

## SECTION 7: INTERVIEW CHEAT SHEET

### Beginner Questions

**Q: What is struct page?**
30-sec: "A kernel data structure representing one physical page frame. It tracks flags (dirty, locked), reference count, owner (mapping), and virtual address. One exists per physical frame."
Trap: Saying it describes virtual pages — it describes physical frames.

**Q: What is kmalloc and how does it differ from malloc?**
30-sec: "kmalloc is the kernel equivalent of malloc — allocates byte-granular, physically contiguous memory. Unlike malloc, it requires a GFP flags parameter specifying allocation context (can we sleep? which zone?). Always returns physically contiguous memory."
Follow-up: "What happens on failure?" Returns NULL — must check.

**Q: What is GFP_KERNEL vs GFP_ATOMIC?**
30-sec: "GFP_KERNEL is for process context — can sleep, do I/O, invoke reclaim. GFP_ATOMIC is for interrupt context or spinlock context — cannot sleep, uses emergency reserves, has higher failure rate."
Trap: Using GFP_KERNEL in an interrupt handler — may try to sleep, triggering BUG().

---

### Intermediate Questions

**Q: Explain the slab allocator.**
2-min: "The slab allocator is an object caching layer. Each frequently allocated object type gets a kmem_cache. The cache holds slabs — one or more contiguous physical pages each containing N objects. Slabs are full, partial, or empty. Allocation always tries partial slabs first for speed. Freed objects return to the slab rather than the page allocator. Benefits: avoids fragmentation, improves allocation speed via reuse, supports per-CPU caches (reducing SMP locking), enables NUMA awareness and cache coloring."
Follow-up: "How does kmalloc relate to the slab allocator?" kmalloc is built on top of a family of general-purpose slab caches for power-of-two sizes.

**Q: What is vmalloc and when would you use it instead of kmalloc?**
2-min: "vmalloc allocates virtually contiguous but not physically contiguous memory. It maps scattered physical pages into a contiguous virtual range by explicitly setting page table entries. Use vmalloc when: (1) you need a large allocation that cannot find a physically contiguous block, and (2) the allocation is not used for DMA or other hardware that requires physical contiguity. Drawbacks: TLB pressure from per-page mapping, cannot be used in interrupt context (may sleep), higher overhead. Primary use case: kernel module loading."
Follow-up: "Can vmalloc memory be used for DMA?" No — DMA hardware requires physical contiguity.

**Q: What are memory zones and why do they exist on x86-32?**
2-min: "Memory zones partition physical RAM based on hardware constraints. On x86-32: ZONE_DMA (0–16 MB) for ISA DMA devices that can only access the first 16 MB; ZONE_NORMAL (16–896 MB) for general use; ZONE_HIGHMEM (>896 MB) for memory that cannot be permanently mapped in the 1 GB kernel virtual address space. The 896 MB limit exists because the kernel's 1 GB virtual address space must also hold vmalloc area, fixmaps, and other mappings — only 896 MB is available for direct physical mapping."

---

### Advanced Questions

**Q: How does kmap differ from kmap_atomic, and when would you use each?**
2-min: "kmap creates a permanent mapping of a high-memory page into the kernel's pkmap area. It can sleep (waiting for a free mapping slot) and thus can only be called from process context. kunmap releases the mapping. kmap_atomic creates a temporary per-CPU fixmap mapping. It disables kernel preemption, never sleeps, and can be used in interrupt context. The mapping is valid until the next kmap_atomic call on the same CPU. kunmap_atomic re-enables preemption. Rule: use kmap in process context when you can tolerate sleeping; use kmap_atomic anywhere, especially interrupt handlers."
Trap: kmap in a softirq — may sleep, causing BUG.

**Q: Why does per-CPU data reduce cache invalidation?**
2-min: "SMP cache coherence protocols broadcast write-invalidation messages when one CPU writes to a cacheline held in another CPU's cache. If all CPUs share a counter, every increment by one CPU invalidates the cacheline on all others — cache thrashing. With per-CPU data, each CPU reads and writes only its own copy, which stays in its own L1/L2 cache. The percpu interface also aligns data to cache line boundaries to prevent false sharing — where two CPUs have different per-CPU data but they happen to land on the same 64-byte cache line."

**Q: Explain the GFP_NOFS and GFP_NOIO flags and the problem they solve.**
2-min: "Both flags prevent the allocator from triggering I/O to satisfy memory requests. GFP_NOIO prevents all block I/O; GFP_NOFS prevents filesystem operations. These exist to break potential recursion/deadlock loops. Example: filesystem code holds a lock and calls kmalloc. Without GFP_NOFS, the allocator might try to reclaim memory by flushing filesystem buffers — which would try to acquire the same lock → deadlock. By using GFP_NOFS, the filesystem ensures the allocator won't re-enter filesystem code. Similarly, block drivers use GFP_NOIO to prevent the allocator from issuing more I/O while the driver is already processing I/O."

---

### Scenario-Based Questions

**Q: You are writing a network driver interrupt handler that needs to allocate a buffer for incoming data. Which allocator and flags do you use?**
Answer: `kmalloc(BUF_SIZE, GFP_ATOMIC)`. Interrupt handlers cannot sleep. GFP_ATOMIC specifies non-sleeping allocation. Check return value for NULL.

**Q: A kernel module needs a 2 MB buffer to store firmware. Which allocator?**
Answer: `vmalloc(2 * 1024 * 1024)`. Large allocation unlikely to have 2 MB physically contiguous. Not used for DMA. Firmware is accessed infrequently so TLB overhead is acceptable.

**Q: You have a kernel module that creates thousands of 256-byte objects per second. What is the best allocation strategy?**
Answer: Create a slab cache with `kmem_cache_create("myobj", 256, 0, SLAB_HWCACHE_ALIGN, NULL)`. Use `kmem_cache_alloc/free` for each object. This amortizes page allocation overhead across many objects, reduces fragmentation, and leverages per-CPU caches.

**Q: You need to access a high-memory page in a tasklet. How do you do it?**
Answer: Use `kmap_atomic(page, KM_SOFTIRQ0)`. Tasklets run in softirq context and cannot sleep. `kmap_atomic` disables preemption and never blocks. Use `kunmap_atomic` when done.

**Q: A colleague uses `smp_processor_id()` directly to index per-CPU data. What is wrong?**
Answer: `smp_processor_id()` returns the CPU number but does NOT disable kernel preemption. The process can be preempted and migrated to another CPU between reading the CPU number and using the data. Must use `get_cpu()` / `put_cpu()` or `get_cpu_var()` / `put_cpu_var()`.

---

### Common Traps

| Trap | Why It's Wrong | Correct Approach |
|------|----------------|------------------|
| `GFP_KERNEL` in IRQ/softirq | May sleep → BUG() | `GFP_ATOMIC` |
| `kmalloc` with `__GFP_HIGHMEM` | Returns logical addr; high mem may have none | `alloc_pages()` + `kmap()` |
| `kmalloc` for 4 MB+ | May fail; buddy system fragmentation | `vmalloc()` for large non-DMA |
| `vmalloc` for DMA | Not physically contiguous | `kmalloc(GFP_DMA)` or `dma_alloc_coherent()` |
| Passing wrong order to `free_pages` | Corrupts buddy allocator | Match order exactly |
| `smp_processor_id()` without preempt-disable | CPU migration race | `get_cpu()` / `put_cpu()` |
| Sleeping between `kmap_atomic` and `kunmap_atomic` | CPU migration invalidates fixmap slot | Never sleep in that window |
| `kmem_cache_destroy` with live objects | Undefined behavior / kernel panic | Ensure all objects freed first |
| Large allocations on kernel stack | Silent stack overflow, corrupts thread_info | Use `kmalloc` / `vmalloc` |
| `kmap()` in interrupt context | May sleep | `kmap_atomic()` |

---

## SECTION 8: KERNEL DEVELOPER NOTES

### 8A. Frequently Used APIs with Locking/Sleepability Context

| API | Can Sleep? | Locking Notes | Typical GFP Flag |
|-----|-----------|---------------|-----------------|
| `kmalloc(size, flags)` | Depends on flags | None required | `GFP_KERNEL` or `GFP_ATOMIC` |
| `kfree(ptr)` | No | None | — |
| `vmalloc(size)` | Yes | Cannot hold spinlock | N/A |
| `vfree(addr)` | Yes | Cannot hold spinlock | N/A |
| `kmem_cache_create()` | Yes | Cannot hold spinlock | N/A |
| `kmem_cache_destroy()` | Yes | Cannot hold spinlock | N/A |
| `kmem_cache_alloc(c, flags)` | Depends on flags | None required | `GFP_KERNEL` or `GFP_ATOMIC` |
| `kmem_cache_free(c, obj)` | No | None | — |
| `alloc_pages(flags, order)` | Depends on flags | None required | `GFP_KERNEL` or `GFP_ATOMIC` |
| `__free_pages(page, order)` | No | None | — |
| `kmap(page)` | Yes | Cannot hold spinlock | N/A |
| `kunmap(page)` | No | None | — |
| `kmap_atomic(page, type)` | No (disables preempt) | Disables preemption | N/A |
| `kunmap_atomic(addr, type)` | No | Re-enables preemption | N/A |
| `alloc_percpu(type)` | Yes | None | N/A |
| `free_percpu(ptr)` | No | None | — |
| `get_cpu_var(name)` | No | Disables preemption | — |
| `put_cpu_var(name)` | No | Re-enables preemption | — |

---

### 8B. Important Structs and Fields

| Struct | Header | Key Fields |
|--------|--------|------------|
| `struct page` | `<linux/mm_types.h>` | `flags`, `_count`, `mapping`, `lru`, `virtual` |
| `struct zone` | `<linux/mmzone.h>` | `watermark[]`, `free_area[]`, `pageset[]`, `lock`, `name` |
| `struct kmem_cache` | `<linux/slab.h>` | `slabs_full/partial/empty`, `objsize`, `name`, `gfpflags` |
| `struct slab` | `mm/slab.c` | `list`, `colouroff`, `s_mem`, `inuse`, `free` |
| `struct free_area` | `<linux/mmzone.h>` | `free_list[]`, `nr_free` — buddy system per order |
| `struct per_cpu_pageset` | `<linux/mmzone.h>` | Per-CPU hot/cold page cache |

---

### 8C. Important Source Files

| File | Purpose |
|------|---------|
| `mm/page_alloc.c` | Buddy allocator, zone init, watermarks, alloc_pages |
| `mm/slab.c` | Slab allocator implementation |
| `mm/vmalloc.c` | vmalloc/vfree implementation |
| `mm/highmem.c` | kmap/kunmap/kmap_atomic |
| `kernel/fork.c` | task_struct_cachep creation and usage |
| `mm/percpu.c` | Per-CPU allocator |
| `<linux/mm_types.h>` | struct page definition |
| `<linux/mmzone.h>` | struct zone, struct free_area |
| `<linux/gfp.h>` | GFP flags definitions |
| `<linux/slab.h>` | kmalloc/kfree/slab API declarations |
| `<linux/percpu.h>` | Per-CPU macros and prototypes |
| `<linux/highmem.h>` | kmap/kmap_atomic declarations |
| `<linux/page-flags.h>` | Page flag bit definitions |
| `<asm/percpu.h>` | Architecture-specific per-CPU primitives |
| `<asm-generic/kmap_types.h>` | km_type enum |

---

### 8D. Relevant Kernel Directories

```
mm/          - Core memory management
  page_alloc.c    - buddy/zone allocator
  slab.c          - slab allocator (or slub.c / slob.c for alternatives)
  vmalloc.c       - vmalloc
  highmem.c       - high memory mappings
  percpu.c        - dynamic per-CPU allocator
  mempool.c       - memory pools for guaranteed allocations
  
arch/x86/mm/      - x86-specific memory management
include/linux/    - headers: mm_types.h, gfp.h, slab.h, mmzone.h, etc.
include/asm-generic/ - kmap_types.h
```

---

### 8E. Debugging Commands and Tools

```bash
# Zone and buddy allocator state
cat /proc/zoneinfo          # watermarks, free pages per zone
cat /proc/buddyinfo         # free blocks per buddy order per zone
cat /proc/meminfo           # overall memory statistics

# Slab allocator
cat /proc/slabinfo          # all caches: name, counts, sizes
slabtop                     # interactive slab usage monitor (util-linux)
cat /sys/kernel/slab/*/     # per-cache tunable parameters

# vmalloc
cat /proc/vmallocinfo       # all vmalloc regions, sizes, callers

# High memory
grep High /proc/meminfo     # HighTotal, HighFree, LowTotal, LowFree

# Per-CPU (indirect)
cat /proc/net/softnet_stat  # per-CPU network stats

# Kernel panic / crash debug
echo m > /proc/sysrq-trigger  # dump memory info to dmesg
dmesg | grep -i "out of memory"

# Development/debug kernel config
CONFIG_DEBUG_KMEMLEAK       # kmemleak leak detector
CONFIG_KASAN                # kernel address sanitizer
CONFIG_SLAB_DEBUG           # enables slab debugging flags
CONFIG_DEBUG_STACKOVERFLOW  # stack overflow detection
CONFIG_FRAME_POINTER        # readable stack traces
CONFIG_DEBUG_PREEMPT        # detects smp_processor_id() misuse
```

---

### 8F. Common Mistakes Kernel Engineers Make

1. **Using GFP_KERNEL in atomic context** — causes "sleeping function called from invalid context" BUG.

2. **Not checking kmalloc/alloc_pages return value** — NULL dereference crash, often far from the allocation site.

3. **Passing wrong order to free_pages** — corrupts buddy allocator; leads to data corruption or crash later.

4. **Using vmalloc for DMA buffers** — DMA controller sees physical addresses; vmalloc is not physically contiguous.

5. **Using kmalloc with __GFP_HIGHMEM** — illegal; kmalloc needs logical address. Use alloc_pages().

6. **kmap() in interrupt/softirq context** — may sleep; use kmap_atomic().

7. **Sleeping between kmap_atomic and kunmap_atomic** — if preempted and migrated, fixmap slot is invalid.

8. **Destroying a slab cache with live objects** — undefined behavior; ensure all objects are freed.

9. **Using smp_processor_id() without disabling preemption** — CPU number stale after migration.

10. **Large stack variables in kernel functions** — silent overflow corrupts thread_info; use dynamic allocation.

11. **Memory leaks via imbalanced kmalloc/kfree** — kernel has no per-process cleanup; leaks are permanent until reboot.

12. **Not using SLAB_HWCACHE_ALIGN for hot paths** — false sharing degrades multi-core performance.

13. **Double kfree** — memory corruption; enable KASAN/slab debugging to catch.

14. **Forgetting kunmap after kmap** — exhausts finite kmap slots, causing kmap() to block indefinitely.

---

## SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

### The 20% That Gives 80% Understanding

```
1. struct page = physical frame descriptor (not virtual!)
2. Zones: DMA (0-16MB), NORMAL (16-896MB), HIGHMEM (>896MB) on x86-32
3. GFP_KERNEL = process context, can sleep
   GFP_ATOMIC  = interrupt/spinlock context, NO sleep, emergency pools
4. kmalloc = physically + virtually contiguous, byte-granular, NULL on fail
5. vmalloc = virtually contiguous only, may sleep, TLB-heavy, for large allocs
6. Slab: cache → slabs → objects. Prefer partial slabs. Object reuse = speed.
7. High memory: kmap() sleeps (process ctx), kmap_atomic() never sleeps (any ctx)
8. Per-CPU: get_cpu_var disables preemption, put_cpu_var re-enables. Never sleep between.
9. Stack = 1-2 pages, fixed, overflow is SILENT.
10. Always check NULL from any allocator.
```

---

### Must-Memorize-Exactly Items

```
GFP_KERNEL  = __GFP_WAIT | __GFP_IO | __GFP_FS
GFP_ATOMIC  = __GFP_HIGH
GFP_NOIO    = __GFP_WAIT
GFP_NOFS    = __GFP_WAIT | __GFP_IO

x86-32 zones:
  ZONE_DMA    = 0–16 MB
  ZONE_NORMAL = 16–896 MB
  ZONE_HIGHMEM = >896 MB

struct page fields: flags, _count (use page_count()), mapping, virtual
struct zone fields: watermark[], free_area[], pageset[], lock, name

kmem_cache_create(name, size, align, flags, ctor)
kmem_cache_alloc(cachep, gfp_flags)
kmem_cache_free(cachep, objp)
kmem_cache_destroy(cachep)  // must have empty slabs first

kmap()        → may sleep, process context only
kmap_atomic() → no sleep, disables preemption, any context
```

---

### Conceptual Understanding Only (No Need to Memorize Exact Syntax)

- How the buddy allocator merges/splits blocks (power-of-two coalescing)
- How slab coloring prevents cache line conflicts
- Why ZONE_HIGHMEM is empty on 64-bit architectures
- How per-CPU caches within the slab allocator reduce locking
- Why vmalloc TLB pressure is worse than kmalloc
- How interrupt stacks work with single-page kernel stacks
- NUMA-awareness in slab allocator (alloc_pages_node)

---

### Easy-to-Confuse Items

| Confusion | Clarification |
|-----------|--------------|
| `_count` vs `page_count()` | `_count == -1` means free; `page_count()` returns 0 for free, positive for in-use |
| `alloc_pages` vs `__get_free_pages` | alloc_pages returns `struct page *`; __get_free_pages returns logical address |
| `kmap` vs `kmap_atomic` | kmap sleeps and creates permanent mapping; kmap_atomic never sleeps, creates temporary mapping |
| `get_cpu()` vs `smp_processor_id()` | get_cpu() disables preemption; smp_processor_id() does not |
| `GFP_DMA` vs `__GFP_DMA` | GFP_DMA is a type flag (= __GFP_DMA); __GFP_DMA is the raw modifier |
| `vmalloc` contiguous? | Virtually yes; physically NO |
| `kmalloc` contiguous? | Both virtually AND physically yes |
| `struct page` describes | Physical pages, NOT virtual mappings |
| slab states: full means | No free objects (all in use); empty means all free |
| Zone modifiers with kmalloc | Cannot use __GFP_HIGHMEM with kmalloc — no logical address for high mem |

---

### 10-Minute Pre-Interview Revision

```
1. GFP flags: KERNEL=sleep OK, ATOMIC=no sleep (IRQ/spinlock), NOIO=no I/O, NOFS=no FS
2. kmalloc: physically contiguous, check NULL, kfree to release
3. vmalloc: NOT physically contiguous, TLB overhead, may sleep, vfree to release
4. Slab: cache->slabs->objects, partial slabs first, kmem_cache_create/alloc/free/destroy
5. Zones x86-32: DMA 0-16MB, NORMAL 16-896MB, HIGHMEM >896MB
6. High memory: kmap(process ctx, may sleep) vs kmap_atomic(any ctx, no sleep)
7. Per-CPU: get_cpu_var disables preempt; smp_processor_id() alone is UNSAFE
8. Stack: 1-2 pages, overflow is SILENT, no large stack allocs
9. Always check allocator return values for NULL
10. vmalloc for modules, kmalloc for most kernel allocations, slab for high-frequency objects
```

---

## SECTION 10: SPACED-REPETITION FLASHCARDS

### Beginner Group

**Q: What does struct page represent — physical or virtual memory?**
A: Physical memory. One struct page exists per physical page frame, regardless of how many virtual addresses map to it.

**Q: What function should you use to read a page's reference count?**
A: `page_count(page)`. Never read `_count` directly — it is -1 when free, but page_count() returns 0 for free pages.

**Q: What are the three memory zones on x86-32?**
A: ZONE_DMA (0–16 MB), ZONE_NORMAL (16–896 MB), ZONE_HIGHMEM (>896 MB).

**Q: What GFP flag do you use when allocating memory from an interrupt handler?**
A: `GFP_ATOMIC` — interrupt handlers cannot sleep.

**Q: What GFP flag do you use in normal process context kernel code?**
A: `GFP_KERNEL` — allows sleeping, I/O, and filesystem operations.

**Q: What does kmalloc guarantee about the returned memory?**
A: That it is physically and virtually contiguous, and at least the requested size. It does NOT guarantee it is exactly the requested size (may be rounded up).

**Q: What is kfree(NULL)?**
A: Safe — explicitly handled. Calling kfree on NULL does nothing.

**Q: What is the key difference between kmalloc and vmalloc?**
A: kmalloc returns physically AND virtually contiguous memory. vmalloc returns only virtually contiguous memory (physical pages may be scattered).

**Q: What are the three slab states?**
A: full (no free objects), partial (some free), empty (all free). Allocations prefer partial slabs.

**Q: Why is the kernel stack size small and fixed?**
A: Memory efficiency (one per process) and simplicity (no stack management code needed).

---

### Intermediate Group

**Q: What does alloc_pages() return? What does __get_free_pages() return?**
A: alloc_pages() returns `struct page *` (pointer to first page descriptor). __get_free_pages() returns `unsigned long` (logical/virtual address of first page).

**Q: Which of alloc_pages() or __get_free_pages() supports high memory allocation?**
A: Only alloc_pages() — because high memory pages may not have a logical address, so returning a logical address (as __get_free_pages does) would be invalid.

**Q: What is the formula for the number of pages in an alloc_pages() call?**
A: 2^order pages. alloc_pages(flags, 3) allocates 8 pages.

**Q: What is the purpose of GFP_NOFS?**
A: Used in filesystem code to prevent the allocator from triggering filesystem operations during reclaim, which could cause recursive calls and deadlock.

**Q: What is GFP_NOIO and when would you use it?**
A: Allows sleeping but prevents any block I/O during reclaim. Used in block I/O driver code to prevent recursive I/O operations.

**Q: Why does vmalloc cause more TLB pressure than kmalloc?**
A: vmalloc pages are physically scattered, so each page requires its own TLB entry. A physically contiguous kmalloc block can be covered by far fewer TLB entries.

**Q: What are the four kmem_cache_create flags discussed in the chapter?**
A: SLAB_HWCACHE_ALIGN (cache line align), SLAB_POISON (debug: fill with 0xa5), SLAB_RED_ZONE (buffer overrun detection), SLAB_PANIC (panic on failure), SLAB_CACHE_DMA (allocate from ZONE_DMA).

**Q: What must be true before calling kmem_cache_destroy()?**
A: All slabs in the cache must be empty (no allocated objects), and no code may be accessing the cache.

**Q: What happens when kernel stack overflows?**
A: Silent corruption. The excess data overwrites whatever is below the stack, typically the thread_info structure. May cause crashes or silent data corruption.

**Q: Why can vmalloc() not be called from interrupt context?**
A: vmalloc() may sleep (it calls alloc_page() for each individual page, which may invoke memory reclaim). Interrupt handlers cannot sleep.

---

### Advanced Group

**Q: What is slab coloring and why does it matter?**
A: Objects are placed at different offsets (colors) within different slabs so that identically-positioned objects across slabs don't all map to the same hardware cache line. Prevents hot cache lines from thrashing when multiple objects from different slabs are accessed concurrently.

**Q: What is false sharing in the context of per-CPU data, and how does the percpu interface prevent it?**
A: False sharing occurs when two CPUs' per-CPU data lands on the same hardware cache line, causing cache coherence traffic even though neither CPU is accessing the other's data. The percpu interface aligns each CPU's allocation to cache line boundaries.

**Q: Why can't you use __GFP_HIGHMEM with kmalloc()?**
A: kmalloc() returns a logical (virtual) address. Pages in high memory may not have a logical address because the kernel's direct mapping only covers up to 896 MB on x86-32. Using __GFP_HIGHMEM with kmalloc could result in kmalloc returning an address to an unmapped page.

**Q: What is the per-CPU page cache (pageset) in struct zone?**
A: Each zone maintains a per-CPU cache of recently freed pages (hot pages) and cold pages. Order-0 allocations can be satisfied from this per-CPU cache without holding the zone lock, reducing SMP contention on the page allocator.

**Q: Explain the NUMA-aware path in kmem_getpages().**
A: When nodeid != -1, the slab allocator uses alloc_pages_node(nodeid, flags, gfporder) to allocate pages from the same NUMA node that requested the allocation, minimizing cross-node memory access latency.

**Q: What is the km_type parameter in kmap_atomic() used for?**
A: It selects which per-CPU fixmap slot to use for the temporary mapping. Different km_type values (KM_IRQ0, KM_SOFTIRQ0, etc.) ensure that nested or concurrent temporary mappings (e.g., IRQ within softirq) don't overwrite each other's slots.

**Q: Why does kunmap_atomic() often do almost nothing on some architectures?**
A: Because a temporary mapping is only valid until the next kmap_atomic() call on the same CPU. The new mapping simply overwrites the slot. The primary purpose of kunmap_atomic() is re-enabling kernel preemption.

**Q: What is the role of lowmem_reserve[] in struct zone?**
A: Reserves a minimum number of pages in each zone to prevent lower zones (like ZONE_DMA) from being completely exhausted by allocations that could use higher zones. This ensures DMA allocations always have pages available.

---

### Scenario-Based Group

**Q: You are reviewing code that does `ptr = kmalloc(1024*1024*16, GFP_KERNEL)`. What concern do you raise?**
A: 16 MB physically contiguous allocation will likely fail on a running system due to memory fragmentation. Even if it succeeds at boot, it will fail under memory pressure. Suggest vmalloc() if physical contiguity is not needed, or pre-allocating at boot time if DMA is needed.

**Q: A driver's probe() function calls kmem_cache_create(). Is this correct?**
A: Yes — probe() runs in process context, can sleep, and is the right place to create a cache. Ensure kmem_cache_destroy() is called in the remove() function with all objects freed first.

**Q: You see this code: `cpu = smp_processor_id(); my_array[cpu]++;` What is the bug?**
A: The process can be preempted and migrated to a different CPU between reading smp_processor_id() and using the value. Should use `get_cpu()` to disable preemption, or use `get_cpu_var(my_array)++` with the percpu interface.

**Q: A filesystem developer writes: `buf = kmalloc(512, GFP_KERNEL)` inside a path that holds `inode->i_mutex`. Is this safe?**
A: GFP_KERNEL can invoke the page reclaim path, which may try to write dirty inodes and acquire inode->i_mutex — potential deadlock. Should use GFP_NOFS to prevent filesystem operations during reclaim.

**Q: Code maps a high-memory page with kmap_atomic, does some work, then calls schedule(). What is the problem?**
A: kmap_atomic disables kernel preemption. Calling schedule() with preemption disabled is illegal — the kernel will BUG(). kunmap_atomic() must be called before any sleeping/scheduling.

---

## SECTION 11: KNOWLEDGE GRAPH

### Backward Dependencies (What Chapter 12 Depends On)

```
Chapter 12 (Memory Management)
    ←── Virtual Memory Concepts (page tables, TLB, virtual/physical address spaces)
    ←── MMU Hardware (page size, address width, DMA constraints)
    ←── Process Management (Chapter 3: task_struct, process context, interrupt context)
    ←── Kernel Synchronization (Chapters 9-10: spinlocks, preemption, SMP)
    ←── Boot-time Memory Map (e820 table, mem_map[] initialization)
```

### Forward Dependencies (What Depends on Chapter 12)

```
Chapter 12 (Memory Management)
    ──► Chapter 13 (Virtual Filesystem): inode_cachep, dentry_cachep created by slab
    ──► Chapter 15 (Process Address Space): VMAs, page fault handling, mmap
    ──► Chapter 16 (Page Cache): struct page mapping field, page_cache_alloc
    ──► Chapter 17 (Devices/Modules): vmalloc for module loading, GFP_DMA for device drivers
    ──► Block I/O subsystem: bio allocation via slab, GFP_NOIO
    ──► Network subsystem: sk_buff allocation via slab, per-CPU counters
    ──► Swap subsystem: page reclaim, struct page state management
```

### Cross-Subsystem Interactions

```
Memory Management
    │
    ├──► Scheduler: kswapd (memory reclaim daemon), CPU selection for NUMA alloc
    │
    ├──► VFS: inode_cachep, dentry_cachep (slab caches), page cache (struct page)
    │
    ├──► Block I/O: GFP_NOIO to prevent reclaim from issuing I/O; bio slab caches
    │
    ├──► Networking: sk_buff slab cache; per-CPU packet counters
    │
    ├──► DMA Engine: ZONE_DMA reservation; dma_alloc_coherent() calls page allocator
    │
    ├──► NUMA: alloc_pages_node(); zone list per NUMA node; per-CPU data alignment
    │
    └──► Module Loader: vmalloc for .text/.data sections of kernel modules
```

### Important Chains

```
kmalloc chain:
  kmalloc(size, flags)
    → select size class cache
    → kmem_cache_alloc(cache, flags)
    → per-CPU magazine check
    → if empty: kmem_getpages()
    → __get_free_pages(flags, order)
    → alloc_pages(flags, order)
    → zone allocator (buddy system)

fork() memory chain:
  do_fork()
    → dup_task_struct()
    → kmem_cache_alloc(task_struct_cachep, GFP_KERNEL)
    → slab allocator
    → (if needed) __get_free_pages()
    → buddy allocator → ZONE_NORMAL

Module loading chain:
  load_module()
    → vmalloc(module_size)
    → alloc_page() × N (scattered pages)
    → buddy allocator
    → page tables set up for contiguous virtual mapping

kmap_atomic chain:
  kmap_atomic(page, KM_IRQ0)
    → disable preemption
    → select fixmap slot for this CPU + km_type
    → set_pte() on fixmap PTE
    → flush_tlb_one() on the fixmap virtual address
    → return virtual address
```

### Where Chapter 12 Sits in the Kernel Big Picture

```
Hardware (MMU, DMA controllers, NUMA nodes)
           ↑
    Zone Allocator / Buddy System   [Chapter 12 - foundational layer]
           ↑
     Slab Allocator / kmalloc        [Chapter 12 - general purpose]
           ↑                     ↑
      vmalloc               Per-CPU data    [Chapter 12 - special cases]
           ↑                     ↑
  VFS / Block / Net / Drivers (all built on Chapter 12 allocators)
           ↑
    Process Address Space [Chapter 15 - user-space view of memory]
```

---

## SECTION 12: FINAL RETENTION FRAMEWORK

### 5-Minute Review (Pure Recall)

Say out loud or write without notes:

1. Name the 3 memory zones on x86-32 and their address ranges.
2. State GFP_KERNEL vs GFP_ATOMIC — when to use each and what they expand to.
3. What does kmalloc guarantee? What does vmalloc guarantee?
4. Explain the slab hierarchy: cache → slab → object.
5. When do you use kmap vs kmap_atomic?
6. What does get_cpu_var() do beyond returning the data?
7. What happens on kernel stack overflow?

---

### 30-Minute Review

1. Re-read Section 1 (Chapter Snapshot table).
2. Work through Section 7 (Interview Cheat Sheet) — cover answers, recall them.
3. Re-read Section 9 (Revision Notes) — pay attention to "easy to confuse" table.
4. Do all Beginner and Intermediate flashcards from Section 10.
5. Draw the Memory Map (Section 3) from memory.

---

### 2-Hour Deep Review

1. Re-read Section 6 (Deep Dive) for each of the 10 concepts, focusing on:
   - Core mechanism step-by-step
   - API parameter pitfalls
   - Debugging commands
2. Work through all scenario-based flashcards (Section 10).
3. Study the Knowledge Graph (Section 11) — trace chains from system call to buddy allocator.
4. Review Section 8F (Common Mistakes) — for each mistake, state why it's wrong and the fix.
5. Re-read Section 5 (First Principles) for slab allocator and GFP flags.

---

### Source Code Exploration Tasks (Specific and Practical)

These tasks ground theory in actual kernel source code:

```
Task 1: Trace kmalloc to the buddy allocator
  grep -rn "kmalloc" mm/slab.c | head -20
  Read: mm/slab.c → kmalloc() → __do_kmalloc() → kmem_cache_alloc()
  Then: kmem_getpages() → __get_free_pages() → alloc_pages()
  Then: mm/page_alloc.c → __alloc_pages_nodemask()

Task 2: Find task_struct cache creation
  grep -n "task_struct_cachep" kernel/fork.c
  Read the kmem_cache_create() call and note SLAB_PANIC usage.
  Find kmem_cache_alloc(task_struct_cachep) in dup_task_struct().
  Find kmem_cache_free(task_struct_cachep) in free_task_struct().

Task 3: Examine struct page fields
  grep -n "struct page {" include/linux/mm_types.h
  Read the full struct. Note the unions (simplified in the book).
  Find page_count() macro/function: grep -n "page_count" include/linux/mm.h

Task 4: GFP flag definitions
  grep -n "__GFP_WAIT\|GFP_KERNEL\|GFP_ATOMIC" include/linux/gfp.h
  Verify GFP_KERNEL = __GFP_WAIT | __GFP_IO | __GFP_FS

Task 5: Explore zone watermarks
  grep -n "watermark\|WMARK" include/linux/mmzone.h
  cat /proc/zoneinfo  # on a running system

Task 6: vmalloc region
  grep -n "VMALLOC_START\|VMALLOC_END" arch/x86/include/asm/pgtable_32_areas.h
  cat /proc/vmallocinfo  # on a running system

Task 7: Per-CPU infrastructure
  grep -n "DEFINE_PER_CPU\|get_cpu_var" include/linux/percpu.h
  Find a real usage: grep -rn "DEFINE_PER_CPU" kernel/sched/ | head -10

Task 8: kmap_atomic implementation
  grep -n "kmap_atomic" mm/highmem.c
  Trace through to see fixmap slot assignment.
```

---

## SECTION 13: WHAT I MUST REMEMBER FOREVER

### Most Important Concepts

1. **struct page is per physical frame, not per virtual mapping.** It survives swapping; data does not.

2. **GFP_KERNEL sleeps; GFP_ATOMIC does not.** Wrong choice = kernel BUG or deadlock.

3. **kmalloc = physically contiguous. vmalloc = virtually contiguous only.** DMA needs physical contiguity.

4. **Slab allocator = object cache. cache → slabs → objects. Partial slabs first.** Eliminates free-list fragmentation.

5. **x86-32 split: 896 MB boundary.** ZONE_HIGHMEM pages have no permanent virtual address. kmap/kmap_atomic required.

6. **Per-CPU data eliminates SMP locking by eliminating sharing.** Preemption must be disabled during access.

7. **Kernel stack is tiny (1-2 pages) and overflow is silent.** Always use dynamic allocation for large structures.

---

### Most Interview-Relevant Facts

- GFP_KERNEL vs GFP_ATOMIC: use case, what they expand to, failure modes
- kmalloc vs vmalloc vs slab: when to use each and why
- Zone layout on x86-32: exact boundaries and why they exist
- Slab cache for task_struct: where created, where used (fork, exit)
- kmap vs kmap_atomic: sleeping, context, preemption
- Per-CPU preemption: get_cpu_var disables it; smp_processor_id alone is unsafe
- Stack overflow is silent and corrupts thread_info

---

### Common Conceptual Traps

| Trap | Truth |
|------|-------|
| "struct page has a virtual address" | virtual field is NULL for high memory; it describes physical |
| "vmalloc is safe for DMA" | No — not physically contiguous |
| "kmalloc with __GFP_HIGHMEM is fine" | Illegal — no logical address guaranteed for high mem |
| "Zone HIGHMEM exists on 64-bit" | Usually empty on 64-bit; all memory directly mapped |
| "GFP_ATOMIC never fails" | It can fail — higher failure rate than GFP_KERNEL |
| "slab full means fully allocated" | Yes — all objects in use, none available |
| "kmap is safe in softirq" | No — kmap may sleep; use kmap_atomic |
| "smp_processor_id() is safe for per-CPU indexing" | No — preemption not disabled; use get_cpu() |

---

### One-Liner Mental Hooks

| Concept | Mental Hook |
|---------|------------|
| struct page | "The frame's ID card — physical, not virtual" |
| ZONE_DMA | "Old truck can only reach the first 16 miles" |
| GFP_KERNEL | "Please and thank you — I can wait" |
| GFP_ATOMIC | "Emergency! No time to wait!" |
| kmalloc | "Kernel malloc: physically stuck together" |
| vmalloc | "Virtual glue: looks contiguous, isn't" |
| Slab allocator | "Pre-sliced bread: take a slice, return it, don't bake new loaves unless empty" |
| kmap | "Visitor badge: limited supply, may queue, must return" |
| kmap_atomic | "VIP instant badge: no queue, no sleeping, but one at a time per CPU" |
| Per-CPU data | "Your own drawer: lock the cabinet only when others need yours" |
| Kernel stack | "Thin ice: no elephants, no recursion, overflow kills silently" |

---

*End of Chapter 12 Study Notes — Linux Kernel Memory Management*
*Source chapter: Linux Kernel Development (Robert Love), Chapter 12*
*Study artifact version: comprehensive engineer-oriented study guide*
