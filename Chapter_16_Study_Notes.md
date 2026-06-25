# Chapter 16: The Page Cache and Page Writeback
## Complete High-Retention Study Notes

---

# SECTION 1: CHAPTER SNAPSHOT

```
+---------------------------+------------------------------------------------------------+
| Chapter Name              | The Page Cache and Page Writeback                          |
+---------------------------+------------------------------------------------------------+
| Primary Subsystem/Theme   | Memory Management (mm/) + VFS + Block I/O Layer           |
+---------------------------+------------------------------------------------------------+
| Why This Chapter Matters  | Every file read/write goes through the page cache.         |
|                           | Understanding it explains system performance, I/O         |
|                           | behavior, dirty memory pressure, and data durability.     |
+---------------------------+------------------------------------------------------------+
| Top 10 Kernel Terms       | 1.  Page Cache                                            |
|                           | 2.  address_space                                         |
|                           | 3.  Dirty Page / Writeback                                |
|                           | 4.  Two-List Strategy (Active/Inactive LRU)               |
|                           | 5.  Flusher Threads (bdi_writeback)                       |
|                           | 6.  Radix Tree (page_tree)                                |
|                           | 7.  address_space_operations (a_ops)                      |
|                           | 8.  Backing Store / backing_dev_info                      |
|                           | 9.  Write-Back Caching Strategy                           |
|                           | 10. Temporal Locality                                     |
+---------------------------+------------------------------------------------------------+
| Top APIs/Structs/Files    | struct address_space (<linux/fs.h>)                       |
|                           | struct address_space_operations (<linux/fs.h>)            |
|                           | find_get_page(), page_cache_alloc_cold()                  |
|                           | add_to_page_cache_lru(), radix_tree_lookup()              |
|                           | SetPageDirty(), wakeup_flusher_threads()                  |
|                           | bdi_writeback_all(), wb_writeback()                       |
|                           | mm/page-writeback.c, mm/backing-dev.c, fs/fs-writeback.c  |
|                           | lib/radix-tree.c, <linux/radix-tree.h>                    |
+---------------------------+------------------------------------------------------------+
| Prerequisites             | Ch 12: Memory Management fundamentals                     |
|                           | Ch 13: VFS (inode, file, vm_area_struct)                  |
|                           | Ch 14: Block I/O Layer (buffers, bio, request queues)     |
|                           | Ch 15: Process Address Space (vm_area_struct, mmap)       |
+---------------------------+------------------------------------------------------------+
| Most Interview-Relevant   | What is the page cache and why does it exist?             |
| Topics                    | Write-back vs write-through vs no-write strategies        |
|                           | How dirty pages get written back (flusher threads)        |
|                           | Two-list LRU eviction strategy                            |
|                           | address_space structure and its role                      |
|                           | Radix tree vs old global hash table                       |
|                           | Per-spindle flusher threads vs pdflush/bdflush            |
|                           | sysctl tunables for writeback behavior                    |
|                           | What happens during low-memory conditions                 |
|                           | Buffer cache unification in 2.4                           |
+---------------------------+------------------------------------------------------------+
```

---

# SECTION 2: CHAPTER SUMMARY

## 2.1 The Page Cache

**What is it?**
An in-memory cache of disk data, consisting of physical RAM pages whose contents correspond to blocks on backing storage (disks). It is the central mechanism through which the Linux kernel mediates all file I/O.

**Why does it exist?**
Two fundamental hardware realities: (1) disk access is orders of magnitude slower than RAM (milliseconds vs. nanoseconds), and (2) data exhibits temporal locality—data accessed once is very likely to be accessed again soon. The page cache exploits these properties to dramatically reduce disk I/O.

**Where is it used?**
Every read() and write() system call goes through the page cache. Regular file I/O, block device file access, and memory-mapped files all populate and query the page cache.

**What breaks if misunderstood?**
- Misunderstanding dirty page lifecycle leads to data loss assumptions
- Not understanding writeback pressure leads to OOM surprises
- Conflating buffer cache with page cache causes confusion on 2.4+ systems
- Not knowing the two-list strategy leads to wrong eviction reasoning

**Interview question this is likely to appear in:**
"Explain what happens when a process calls read() on a file that is already open by another process."

---

## 2.2 Write Caching Strategies

**What is it?**
Three strategies for handling writes to cached data: no-write (bypass), write-through (synchronous update), and write-back (deferred, asynchronous update).

**Why does it exist?**
Trade-off between consistency, performance, and complexity. Linux uses write-back for performance (coalescing writes, reducing I/O operations).

**Where is it used?**
All write() system calls on regular files use write-back. The page is marked dirty and writeback is deferred.

**What breaks if misunderstood?**
Assuming writes are synchronous (they are not by default). After write() returns, the data is in the page cache but may not be on disk. A crash before writeback = data loss.

**Interview question:**
"What is the difference between write-through and write-back caching? Which does Linux use and why?"

---

## 2.3 Cache Eviction: Two-List Strategy

**What is it?**
Linux's modified LRU algorithm using two lists: the active list (hot pages, not evictable) and the inactive list (cold pages, eviction candidates).

**Why does it exist?**
Classic single-list LRU fails for files accessed only once—they pollute the LRU list and push out frequently-used pages. The two-list strategy (LRU/2) handles this by requiring two accesses before a page becomes "hot."

**Where is it used?**
Page reclaim subsystem (mm/vmscan.c), triggered during memory pressure.

**What breaks if misunderstood?**
Assuming that recently-read pages are immediately safe from eviction. A single-access page stays on the inactive list and can be evicted quickly.

**Interview question:**
"What is the two-list LRU strategy and why is a single LRU list insufficient?"

---

## 2.4 The address_space Structure

**What is it?**
A kernel object (struct address_space) that represents the set of pages belonging to a cached object (usually a file/inode). It is the physical-page analogue of vm_area_struct (which is virtual).

**Why does it exist?**
To make the page cache generic—not tied to inodes or specific file types. Allows caching of any page-based object including files, block device pages, swap pages.

**Where is it used?**
Every inode has one. All page cache lookups go through it. All I/O operations use its a_ops function table.

**What breaks if misunderstood?**
Assuming page cache is indexed by device+block number (it is not; it is indexed by address_space + page offset).

**Interview question:**
"What is the relationship between address_space and inode? What about address_space and vm_area_struct?"

---

## 2.5 Radix Tree

**What is it?**
A per-address_space binary radix tree (struct radix_tree_root, field page_tree) used to efficiently look up pages by file offset.

**Why does it exist?**
Replaced the old global hash table (pre-2.6) which had high lock contention, excess memory use, and poor miss performance.

**Where is it used?**
find_get_page() calls radix_tree_lookup() to check if a page is already cached.

**What breaks if misunderstood?**
Underestimating the performance importance of this O(log n) per-address_space lookup vs. the old O(1) but globally-locked hash.

**Interview question:**
"Why did Linux replace the global page cache hash table with per-address_space radix trees?"

---

## 2.6 The Flusher Threads

**What is it?**
A gang of per-block-device kernel threads (introduced in 2.6.32) that perform writeback of dirty pages in three scenarios: low memory, aged dirty data, and explicit sync calls.

**Why does it exist?**
Deferred writeback (write-back strategy) requires a mechanism to eventually flush dirty pages to disk. Per-device threads avoid the congestion problems of the old single-thread (bdflush) and global-pool (pdflush) approaches.

**Where is it used?**
Triggered by memory pressure (wakeup_flusher_threads), by a periodic timer (wb_writeback), and by sync()/fsync() system calls.

**What breaks if misunderstood?**
Assuming dirty data is always safe from loss (it isn't—a crash before writeback loses it). Assuming one flusher thread handles all disks (it doesn't—one per spindle since 2.6.32).

**Interview question:**
"Walk me through the evolution of Linux dirty page writeback from bdflush to flusher threads. What problems did each generation solve?"

---

## 2.7 Laptop Mode

**What is it?**
A writeback mode that defers disk activity by piggybacking writeback onto any disk spin-up event, configured via /proc/sys/vm/laptop_mode.

**Why does it exist?**
Battery optimization—keeping the disk spun down as long as possible.

**Trade-off:**
More data loss risk in case of crash (larger writeback window).

---

## 2.8 Buffer Cache Unification (2.4)

**What is it?**
Prior to Linux 2.4, there were two separate caches: a page cache (for file data) and a buffer cache (for block device buffers). In 2.4, they were unified into a single page cache.

**Why does it matter?**
Eliminated double-caching of the same data, reduced memory waste, eliminated the synchronization overhead between two caches.

---

# SECTION 3: MEMORY MAP — HIERARCHICAL TREE

```
Chapter 16: Page Cache and Page Writeback
|
+-- Motivation
|   +-- Disk vs RAM speed gap (ms vs ns)
|   +-- Temporal locality principle
|
+-- Caching Strategies
|   +-- No-write (not used by Linux)
|   +-- Write-through (not used by Linux)
|   +-- Write-back (LINUX USES THIS)
|       +-- Pages marked dirty on write
|       +-- Writeback happens asynchronously
|       +-- "Dirty" = disk is stale, cache is current
|
+-- Page Cache Data Structures
|   +-- struct address_space
|   |   +-- host (inode *)
|   |   +-- page_tree (radix_tree_root)
|   |   +-- tree_lock (spinlock)
|   |   +-- nrpages
|   |   +-- writeback_index
|   |   +-- a_ops (address_space_operations *)
|   |   +-- backing_dev_info *
|   |   +-- i_mmap (priority search tree)
|   |
|   +-- struct address_space_operations (a_ops)
|   |   +-- readpage / readpages
|   |   +-- writepage / writepages
|   |   +-- write_begin / write_end
|   |   +-- set_page_dirty
|   |   +-- invalidatepage / releasepage
|   |   +-- direct_IO
|   |   +-- bmap, migratepage, launder_page
|   |
|   +-- Radix Tree (per address_space)
|       +-- Indexed by page offset (pgoff_t)
|       +-- find_get_page() -> radix_tree_lookup()
|       +-- lib/radix-tree.c
|
+-- Cache Eviction
|   +-- Two-List Strategy (LRU/2)
|   |   +-- Active List (hot, not evictable)
|   |   +-- Inactive List (cold, eviction candidates)
|   |   +-- Page moves: inactive -> active on 2nd access
|   |   +-- Balance maintained: active head -> inactive tail
|   |
|   +-- Goal: approximate clairvoyant algorithm
|   +-- Solves: one-time-access file pollution of LRU
|
+-- Buffer Cache
|   +-- Unified with page cache since 2.4
|   +-- Buffers map disk blocks -> in-memory pages
|   +-- bread() for low-level single-block read
|
+-- Dirty Page Writeback
|   +-- When triggered:
|   |   +-- Free memory < dirty_background_ratio
|   |   +-- Dirty page age > dirty_expire_interval
|   |   +-- sync() / fsync() system call
|   |
|   +-- Flusher Threads (since 2.6.32)
|   |   +-- Per block device (per spindle)
|   |   +-- wakeup_flusher_threads() -> bdi_writeback_all()
|   |   +-- Periodic: wb_writeback()
|   |   +-- Code: mm/page-writeback.c, mm/backing-dev.c
|   |           fs/fs-writeback.c
|   |
|   +-- Sysctl Tunables (/proc/sys/vm/)
|   |   +-- dirty_background_ratio
|   |   +-- dirty_expire_interval
|   |   +-- dirty_ratio
|   |   +-- dirty_writeback_interval
|   |   +-- laptop_mode
|   |
|   +-- Historical Evolution
|       +-- bdflush (single thread, buffer-based)
|       +-- kupdated (periodic aging, pre-2.6)
|       +-- pdflush (2.6, dynamic 2-8 threads, global, congestion avoidance)
|       +-- flusher threads (2.6.32+, per-spindle, no congestion avoidance needed)
```

---

# SECTION 4: MENTAL MODELS

## 4.1 Page Cache as a Library Reading Room

**Analogy:**
Imagine a large library (disk) and a small reading room (RAM). The page cache is the reading room. When a scholar (process) wants a book (file page):
- If the book is already on the reading room table: instant access (cache hit)
- If not: a librarian fetches it from the stacks (disk I/O), adds it to the table (page cache population)
- When the reading room is full: the least-recently-consulted books are returned to the stacks (eviction)
- When a scholar annotates a book (write): they annotate the copy on the table (dirty page). Later, a janitor (flusher thread) copies the annotations back to the master copy in the stacks (writeback).

**Where analogy helps:** Understanding read paths, cache population, eviction, and deferred writeback.

**Where analogy breaks down:** Does not capture the complexity of partial page dirtiness, concurrent access by multiple processes, or memory pressure dynamics.

---

## 4.2 address_space as a Filing Cabinet

**Analogy:**
Each file has one filing cabinet (address_space). Inside the cabinet, pages are stored in numbered slots (radix tree indexed by page offset). Many desks (vm_area_struct, virtual memory mappings) can have a reference to the same filing cabinet—10 processes can all map the same file, but there is still only one filing cabinet for that file's physical pages.

**Where analogy helps:** Understanding the 1-to-many relationship between address_space and vm_area_struct.

**Where analogy breaks down:** Does not capture the locking semantics or the radix tree structure itself.

---

## 4.3 Two-List LRU as a VIP Queue

**Analogy:**
There is a VIP lounge (active list) and a general waiting area (inactive list). When you first arrive (first file access), you go to the waiting area (inactive list). If you visit again while still in the waiting area (second access), you get upgraded to the VIP lounge (active list). Only people in the waiting area can be asked to leave (evicted). If the VIP lounge gets too crowded, the longest-sitting VIPs get demoted back to the waiting area (active head -> inactive tail).

**Where analogy helps:** Understanding why one-time reads don't pollute the hot list and why frequently accessed pages are protected.

**Where analogy breaks down:** Does not perfectly model the pseudo-LRU (queue) behavior within each list.

---

## 4.4 Flusher Threads as Shift Workers at a Post Office

**Analogy:**
The page cache is an outbox at a post office. Letters (dirty pages) accumulate there. Flusher threads are postal workers (one per delivery route / one per disk) who take letters from the outbox to their specific destinations (disks). They work when:
1. The outbox is getting too full (low memory / dirty_background_ratio)
2. Letters have been sitting too long (dirty_expire_interval)
3. Someone explicitly demands immediate delivery (sync/fsync)

**Where analogy helps:** Understanding the three writeback triggers and the per-device nature of flusher threads.

**Where analogy breaks down:** Real postal workers don't have "congestion avoidance" — the analogy doesn't capture the I/O queue saturation problems that drove the evolution from bdflush to flusher threads.

---

## 4.5 Write-Back vs Write-Through: The Notebook Analogy

**Write-through:** Every time you edit your draft (RAM), you immediately update the official document (disk). No lag, but slower because every change requires a full update trip.

**Write-back:** You edit your draft freely, mark changed pages with a sticky note (dirty flag), and at the end of the day, you update all the marked pages in the official document at once (writeback). Faster (batched), but if you lose your draft before end-of-day (crash), you lose those changes.

---

## 4.6 Radix Tree vs Global Hash: The Card Catalog Analogy

**Old global hash:** One enormous index card catalog for the entire library. Everyone (all CPUs) has to line up to use it. If your book isn't there, you have to check every card in the category.

**Radix tree:** Each filing cabinet (address_space) has its own small, private index. You only access the index for the specific file you care about. No sharing = no contention.

---

# SECTION 5: FIRST-PRINCIPLES EXPLANATION

## 5.1 Why Does the Page Cache Exist?

**Problem:** CPU and RAM operate at ~GHz frequencies (nanosecond access). Spinning hard disks have seek times of 5-15ms and rotational latency of similar magnitude. This is a 5-7 orders of magnitude gap. Without caching, a system doing regular file I/O would spend the vast majority of its time waiting for disk.

**Constraint that forced this design:** Physical law — disk mechanics cannot be sped up arbitrarily. The only solution is to avoid disk access when possible.

**What would happen without it:** Every read() would require a disk seek and rotation, every write() would stall the process until the disk confirmed the write. Performance would be catastrophically slow for typical workloads.

**Trade-off:** Memory is consumed to store disk data. On a system with little RAM, the page cache may provide minimal benefit. On a system with abundant RAM, the cache can hold entire working sets, nearly eliminating disk I/O.

---

## 5.2 Why Write-Back Over Write-Through?

**Problem being solved:** Write-through requires one disk write for every memory write. For a compiler, editor, or any application doing many writes, this serializes every write to the disk speed.

**Key insight:** Multiple writes to the same page can be coalesced — if a process writes to the same file offset 100 times, only the final version needs to go to disk.

**What would happen without it (using write-through):** Every write() call would block until the disk confirmed the write. Interactive responsiveness would degrade significantly.

**Trade-off:** Complexity (need to track dirty pages, manage writeback timing, handle crash recovery), and data durability risk (crash before writeback = data loss).

**Alternative:** Journaling filesystems (ext3/ext4, XFS) add additional durability on top of write-back caching by logging metadata and optionally data changes.

---

## 5.3 Why Two-List LRU Over Single LRU?

**Problem with single LRU:** If a process reads a large file once (sequential scan, backup, `grep` over all files), it populates the LRU with pages that will never be accessed again, evicting pages that are actively being used.

**Design constraint:** The kernel cannot know the future. It cannot know if a page will be accessed again. It must use heuristics.

**Two-list insight:** Require two accesses before a page is considered "hot." This means one-time reads never reach the active list and are quickly reclaimed. Repeatedly accessed pages are protected.

**What would happen without it:** Working-set pages of long-running applications would be evicted by streaming reads, causing dramatic performance degradation.

**Performance/correctness trade-off:** The two-list approach is a heuristic. A process doing exactly two passes through a large file would "pollute" the active list. More sophisticated algorithms (like ARC — Adaptive Replacement Cache) exist but add complexity.

---

## 5.4 Why Per-Spindle Flusher Threads?

**Problem with bdflush (single thread):** One thread doing writeback could block on one disk's congested I/O queue, while other disks sat idle. Single point of serialization.

**Problem with pdflush (global pool):** Multiple threads, but they could all end up waiting for the same congested disk. Congestion avoidance logic was incomplete. Not associated with specific disks.

**Insight behind flusher threads:** Associate one thread per block device (per spindle). Each thread only writes to its own device. No cross-device contention. No need for complex congestion avoidance — synchronous I/O to a single device queue is naturally ordered.

**Trade-off:** More threads (one per disk), but much simpler code and better fairness guarantees.

---

## 5.5 Why Radix Trees Over Global Hash?

**Problems with global hash (4 explicit problems from the chapter):**
1. Single global lock = high contention on multi-CPU systems
2. Hash contained all pages across all files = unnecessarily large
3. Cache misses required walking hash chains = slow
4. Higher memory consumption

**Radix tree design:** Per-address_space tree, indexed by page offset (pgoff_t). Lock is per-address_space (tree_lock spinlock). Lookup is O(k) where k is the depth of the tree (bounded by the key size = offset bits), effectively O(1) in practice for typical file sizes.

---

# SECTION 6: DEEP DIVE BY MAJOR CONCEPT

## 6.1 struct address_space

### A. What It Is
A kernel data structure representing the set of pages in the page cache associated with a specific kernel object (usually a file/inode). Defined in `<linux/fs.h>`.

### B. Why It Exists
To make the page cache generic and not tied to inodes. A single abstraction manages page I/O for files, block devices, swap, and anonymous mappings.

### C. Core Mechanism (Step-by-Step)
1. When a file is opened, its inode has an `address_space` embedded (or pointed to).
2. The `address_space` contains a radix tree (`page_tree`) of all currently-cached pages of that file.
3. Any page I/O (read or write) first queries the `address_space`'s radix tree via `find_get_page()`.
4. If not present (cache miss), a new page is allocated and inserted via `add_to_page_cache_lru()`.
5. The filesystem's `a_ops->readpage()` is called to populate the page from disk.
6. For writes, `SetPageDirty()` marks the page dirty and adds it to the writeback list.
7. `writeback_index` tracks where to resume writeback in the file.

### D. Important APIs/Structs/Fields

| Field/API | Type | Purpose | Notes |
|---|---|---|---|
| `host` | `struct inode *` | Owning inode | NULL for swapper |
| `page_tree` | `struct radix_tree_root` | Per-file page index | Searched by page offset |
| `tree_lock` | `spinlock_t` | Protects page_tree | Must hold when modifying tree |
| `nrpages` | `unsigned long` | Total cached pages for this mapping | |
| `writeback_index` | `pgoff_t` | Next page offset to writeback | Used by writeback to resume |
| `a_ops` | `struct address_space_operations *` | FS-specific I/O ops | Core interface |
| `backing_dev_info` | `struct backing_dev_info *` | Readahead/congestion info | BDI layer |
| `i_mmap` | `struct prio_tree_root` | All VM mappings (shared/private) | For reverse mapping |
| `flags` | `unsigned long` | gfp_mask + error flags | Controls allocation behavior |
| `find_get_page()` | API | Look up page in cache by mapping+offset | Returns NULL on miss |
| `page_cache_alloc_cold()` | API | Allocate a new cold page for the cache | |
| `add_to_page_cache_lru()` | API | Insert page into cache + LRU list | GFP_KERNEL context |
| `SetPageDirty()` | Macro | Mark a page as dirty | Must be called after write |

**Pitfalls:**
- `address_space` is called "mapping" in kernel code — confusing because it is the physical object, not a virtual mapping.
- One file has exactly ONE `address_space`, but may have MANY `vm_area_struct` (virtual mappings).
- The `tree_lock` spinlock cannot be held across sleeping operations.

### E. Source Code Orientation
- Definition: `include/linux/fs.h`
- Usage in reads: `mm/filemap.c`
- Usage in writes: `mm/filemap.c` (generic write path)
- FS-specific implementation: `fs/ext3/inode.c` (example)

### F. Runtime Behavior
- On a cache hit: `find_get_page()` returns the page, reference count incremented, data served from RAM.
- On a cache miss: page allocated, inserted into radix tree, `readpage()` called, I/O submitted, process may sleep waiting for I/O completion.

### G. Debugging View
```
# View page cache stats
cat /proc/meminfo | grep -E "Cached|Dirty|Writeback|Active|Inactive"

# Per-process memory maps (shows file-backed mappings)
cat /proc/<pid>/maps

# Page cache usage by file (requires tools)
vmtouch -v /path/to/file
fincore /path/to/file
```

### H. Interview Lens
- "What is the difference between address_space and vm_area_struct?"
  - address_space = physical (one per file), vm_area_struct = virtual (one per mapping per process)
- "Can you modify the page cache without going through the filesystem?"
  - Technically via direct block device access, but this bypasses VFS coherency.

### I. Memory Hook
**"One body, many shadows"** — One `address_space` (the body/physical reality), many `vm_area_struct` (the shadows/virtual projections). The body is in one place; the shadows appear everywhere.

---

## 6.2 struct address_space_operations

### A. What It Is
A function pointer table (vtable) in `address_space->a_ops` that each filesystem/backend provides to implement page-level I/O operations. The interface between the generic page cache and filesystem-specific code.

### B. Why It Exists
Same VFS polymorphism principle as `file_operations` and `inode_operations`. Different filesystems (ext4, XFS, tmpfs, NFS) have fundamentally different on-disk layouts but must all provide the same page I/O interface to the kernel.

### C. Core Mechanism
When the kernel needs to read a page, it calls `mapping->a_ops->readpage(file, page)`. The filesystem-specific implementation knows how to convert the page offset to disk block numbers, submit the appropriate `bio`, and mark the page uptodate when done.

### D. Important Operations

| Operation | Signature | Purpose | Who Calls It |
|---|---|---|---|
| `readpage` | `(file *, page *)` | Read one page from disk into cache | `do_generic_file_read()` |
| `readpages` | `(file *, mapping *, list *, nr)` | Read multiple pages (readahead) | Readahead code |
| `writepage` | `(page *, writeback_control *)` | Write one dirty page to disk | Writeback code |
| `writepages` | `(mapping *, writeback_control *)` | Write multiple dirty pages | Writeback code |
| `set_page_dirty` | `(page *)` | Mark page dirty + add to dirty list | After write |
| `write_begin` | Complex | Prepare a page for write (lock, alloc) | Generic write path |
| `write_end` | Complex | Commit a completed write | Generic write path |
| `invalidatepage` | `(page *, offset)` | Drop a page from cache | Truncate, direct I/O |
| `releasepage` | `(page *, gfp)` | Release private data on page | Page reclaim |
| `direct_IO` | `(rw, kiocb *, iovec *, pos, segs)` | Bypass page cache (O_DIRECT) | O_DIRECT read/write |
| `bmap` | `(mapping *, sector)` | Map file offset to disk block | Swap, bootloader |
| `launder_page` | `(page *)` | Force writeback before releasing | NFS, complex FS |
| `migratepage` | `(mapping *, new, old)` | Move page to different physical frame | NUMA migration |

**Pitfall:** `prepare_write`/`commit_write` shown in the text are older API names; current kernels use `write_begin`/`write_end`.

### E. Source Code Orientation
- Interface definition: `include/linux/fs.h`
- ext3 implementation: `fs/ext3/inode.c`
- Generic filemap implementation: `mm/filemap.c`
- Writeback control: `include/linux/writeback.h`

### F. Memory Hook
**"The FS Translator"** — `a_ops` is the translator between the generic page cache language and the specific dialect of each filesystem.

---

## 6.3 Radix Tree (page_tree)

### A. What It Is
A per-`address_space` data structure mapping page offsets (pgoff_t = unsigned long) to `struct page *` pointers. Implemented as a trie/radix tree where each node fans out by a fixed number of bits of the key.

### B. Why It Exists
Replaces the pre-2.6 global hash table. Provides O(log n) lookup per address_space with only per-address_space locking (spinlock `tree_lock`), eliminating the global lock bottleneck.

### C. Core Mechanism
1. Key = page offset in file (e.g., page 0, page 1, page 2... each is 4KB of file)
2. Radix tree stores `(offset -> struct page *)` mappings
3. `radix_tree_lookup(root, offset)` traverses tree nodes using successive bit groups of `offset`
4. `radix_tree_insert(root, offset, page)` adds an entry
5. Range lookups (`radix_tree_gang_lookup`) retrieve multiple sequential pages efficiently — critical for writeback

### D. Important APIs

| API | Purpose |
|---|---|
| `radix_tree_lookup(root, index)` | Find page by offset |
| `radix_tree_insert(root, index, item)` | Insert page |
| `radix_tree_delete(root, index)` | Remove page |
| `radix_tree_gang_lookup(root, results, first, max)` | Bulk lookup for writeback |
| `radix_tree_tag_set/clear/get` | Tag pages (dirty, writeback) |

### E. Source Code Orientation
- Core implementation: `lib/radix-tree.c`
- Header: `include/linux/radix-tree.h`

### F. Old Hash Table Problems (for comparison)
1. Single global lock — catastrophic on SMP
2. Hash over ALL pages in system — unnecessarily large search space
3. Failed lookups required chain walking
4. More memory usage

### G. Memory Hook
**"Private phone book vs. city directory"** — Radix tree is each file's private phone book; the old hash was one giant city directory everyone had to share.

---

## 6.4 Dirty Page Writeback and Flusher Threads

### A. What It Is
The process of writing dirty (modified) pages from the page cache back to their backing storage (disk), performed by a gang of per-block-device kernel threads called flusher threads.

### B. Why It Exists
Write-back caching defers disk writes for performance. But dirty pages must eventually be written back or data is lost on crash, and dirty pages cannot be evicted (only clean pages can be evicted or reused).

### C. Three Writeback Triggers

```
TRIGGER 1: Low Memory
   free memory drops below dirty_background_ratio
   --> wakeup_flusher_threads()
   --> bdi_writeback_all(pages_to_write)
   --> continues until: (pages_written >= minimum) AND (free_mem > dirty_background_ratio)

TRIGGER 2: Page Age (Periodic)
   System boot: timer initialized
   Timer fires every dirty_writeback_interval ms
   --> wb_writeback()
   --> writes pages modified > dirty_expire_interval ms ago
   --> timer re-armed for next dirty_writeback_interval ms

TRIGGER 3: Explicit User Request
   Process calls sync() or fsync()
   --> kernel performs immediate writeback on demand
```

### D. Important Sysctl Variables

| Variable | Path | Description | Default |
|---|---|---|---|
| `dirty_background_ratio` | `/proc/sys/vm/` | % of memory; flusher threads start writeback when dirty pages exceed this | 10% |
| `dirty_ratio` | `/proc/sys/vm/` | % of memory; processes start writeback when they generate this many dirty pages | 20% |
| `dirty_expire_interval` | `/proc/sys/vm/` | ms; how old a dirty page must be before periodic writeback | 3000ms |
| `dirty_writeback_interval` | `/proc/sys/vm/` | ms; how often flusher threads wake up for periodic writeback | 500ms |
| `laptop_mode` | `/proc/sys/vm/` | 0/1; enables battery-saving disk spindown strategy | 0 |

### E. Flusher Thread Evolution

```
GENERATION 1: bdflush + kupdated (pre-2.6)
  bdflush:   single thread, buffer-based, low-memory writeback
  kupdated:  single thread, periodic aging writeback
  Problem:   single thread blocks on congested disk; other disks idle

GENERATION 2: pdflush (2.6.0 - 2.6.31)
  Multiple threads (2-8, dynamic)
  Global — not associated with specific disks
  Congestion avoidance logic (avoid congested queues)
  Problem:   all threads can still queue up on same disk
             congestion avoidance was imperfect
             no other I/O subsystem cooperated with congestion avoidance

GENERATION 3: flusher threads (2.6.32+)
  One thread per block device (per spindle)
  Per-device dirty list (not global)
  Synchronous I/O to own device queue
  No congestion avoidance needed (each thread owns its queue)
  Result:    fairness, no starvation, simpler code, better throughput
```

### F. Source Code Files
- `mm/page-writeback.c` — writeback logic, sysctl variables, flusher thread wakeup
- `mm/backing-dev.c` — backing_dev_info, per-device state
- `fs/fs-writeback.c` — writeback mechanism, wb_writeback()

### G. Debugging View
```bash
# See dirty page counts
cat /proc/meminfo | grep -E "Dirty|Writeback"

# Watch dirty pages changing
watch -n 1 'cat /proc/meminfo | grep -E "Dirty|Writeback"'

# Trigger immediate writeback
sync

# View sysctl writeback settings
sysctl -a | grep dirty

# Observe flusher threads
ps aux | grep flush
# Format: "flush-<major>:<minor>" e.g., "flush-8:0" for /dev/sda

# iotop to see per-device I/O
iotop -o

# blktrace for block-level I/O tracing
blktrace -d /dev/sda -o - | blkparse -i -

# /proc/sys/vm/ contents
ls /proc/sys/vm/ | grep dirty
```

### H. Interview Lens
Q: "What happens when a system runs low on memory?"
A: The kernel tries to reclaim pages. It can only reclaim clean pages (evict without writing). If too many pages are dirty, it wakes flusher threads to write dirty pages back to disk (make them clean), then evicts the now-clean pages.

Q: "What is the difference between dirty_background_ratio and dirty_ratio?"
A: `dirty_background_ratio` triggers background flusher thread writeback (async, system continues normally). `dirty_ratio` is the hard limit — when a process's writes push dirty pages above this, the process itself is throttled/blocks until writeback brings levels down.

### I. Memory Hook
**"The 3-alarm fire department"** — Three alarms can ring: (1) memory running low, (2) pages too old, (3) user explicitly calls. Three separate reasons to dispatch the flusher threads (fire trucks) to the dirty pages (fires).

---

## 6.5 Laptop Mode

### A. What It Is
A power-saving writeback mode (`/proc/sys/vm/laptop_mode`) that piggybacks writeback onto any disk activity, maximizing the time the disk stays spun down.

### B. Mechanism
When enabled:
- Flusher threads also flush all dirty buffers whenever the disk is accessed for any reason (disk is already spinning = free writeback opportunity)
- Most effective when `dirty_expire_interval` and `dirty_writeback_interval` are set to very large values (e.g., 10 minutes)

### C. Trade-off

| Benefit | Cost |
|---|---|
| Disk spun down for long periods = battery savings | Large crash window = significant data loss risk |
| I/O coalesced efficiently | Latency between write() and disk commit is large |

### D. Memory Hook
**"Hitchhiking writeback"** — Dirty pages hitchhike on whatever disk trip is already happening, rather than forcing their own separate disk spin-up.

---

## 6.6 Buffer Cache Unification

### A. What It Is
In Linux 2.4, the previously separate page cache (for file data) and buffer cache (for block device buffers) were unified into a single page cache.

### B. Pre-2.4 Problem
Same disk data could exist in both caches simultaneously. Synchronization overhead. Wasted memory. Complexity.

### C. Post-2.4 Architecture
- One disk cache: the page cache
- Buffers still exist as `struct buffer_head` descriptors that map disk blocks to in-memory pages
- `bread()` reads a single block; the result is cached in the page cache via a buffer mapping
- Buffers describe the mapping of a block onto a page (block = sub-page granularity descriptor)

### D. Memory Hook
**"One warehouse, different-sized bins"** — One page cache (warehouse), but blocks within pages are tracked by buffer_heads (bin labels).

---

# SECTION 7: INTERVIEW CHEAT SHEET

## Beginner Questions

**Q: What is the page cache?**
30-second answer: The page cache is an in-memory cache of disk data, made of physical RAM pages. When a process reads a file, the kernel first checks the page cache. On a hit, data comes from RAM; on a miss, the kernel reads from disk and adds the page to the cache for future hits.

2-minute answer: The Linux page cache exploits two principles: (1) disks are orders of magnitude slower than RAM, and (2) temporal locality means accessed data will likely be accessed again. The cache stores recently-used file data in RAM pages. It's dynamic — it grows to fill free memory and shrinks under memory pressure. It caches reads, buffers writes (write-back strategy), and all I/O goes through it. The `address_space` structure per-file manages the cached pages via a radix tree for fast lookup.

**Q: What is a dirty page?**
A page in the page cache whose in-memory content is newer than the corresponding on-disk content. The name is confusing — the cache data is correct/current; it's the disk copy that is "dirty" (stale). Dirty pages cannot be evicted until written back to disk.

**Q: What is the difference between write-through and write-back caching?**
Write-through: every write immediately updates both cache and disk. Consistent but slow (every write waits for disk). Write-back (used by Linux): writes go to cache only, pages are marked dirty, disk is updated asynchronously by flusher threads. Faster (batches writes), but data can be lost between write() returning and actual disk write.

---

## Intermediate Questions

**Q: Explain the two-list LRU strategy. Why not a simple LRU?**
Simple LRU fails when files are accessed only once (backup, grep, sequential scan) — they fill the LRU and evict frequently-used pages. Linux uses two lists: Active (hot, protected from eviction) and Inactive (cold, eviction candidates). A page must be accessed twice before entering the Active list. Pages in the Inactive list can be evicted. Lists are balanced — if Active grows too large, pages move from Active head to Inactive tail. This is called LRU/2 and can be generalized to LRU/n.

**Q: What is address_space and how does it relate to inode and vm_area_struct?**
- `address_space`: physical representation — one per file, manages the file's cached pages in RAM
- `inode`: represents the file's metadata; has an embedded/pointed-to `address_space`
- `vm_area_struct`: virtual representation — one per process-mapping; multiple processes can mmap the same file, creating many `vm_area_struct` all pointing to the same `address_space`

Relationship: 1 file = 1 inode = 1 address_space, but possibly N vm_area_structs.

**Q: Why was the global page cache hash table replaced with per-file radix trees?**
The global hash had four problems: (1) single global lock causing SMP contention, (2) unnecessarily large (all pages, not just the file's pages), (3) slow on misses (required chain walking), (4) higher memory usage. Per-address_space radix trees are private (no global lock), smaller (only file's pages), and O(log n) for both hits and misses.

**Q: When are dirty pages written back to disk?**
Three triggers: (1) Memory pressure — when free memory drops below `dirty_background_ratio`, flusher threads wake up and write dirty pages. (2) Age — periodically, flusher threads wake every `dirty_writeback_interval` ms and write pages older than `dirty_expire_interval` ms. (3) On demand — when a process calls `sync()` or `fsync()`.

---

## Advanced Questions

**Q: Explain the evolution from bdflush to flusher threads and the motivation for each change.**

| Generation | Mechanism | Problem Solved | Problem Introduced |
|---|---|---|---|
| bdflush + kupdated | Single thread each | Basic writeback + aging | Single thread = disk congestion |
| pdflush | 2-8 dynamic global threads | Multiple disks | All threads can queue on same disk; congestion avoidance imperfect |
| flusher threads (2.6.32+) | One thread per block device | Per-spindle, synchronous I/O | More threads, but simpler code |

Key insight for flusher threads: by binding one thread to one device, I/O is synchronous to that device's queue. No need for complex congestion avoidance because cross-device contention is structurally impossible.

**Q: How does dirty_background_ratio differ from dirty_ratio? What happens when dirty_ratio is exceeded?**
`dirty_background_ratio`: when total dirty pages as % of RAM exceeds this, background flusher threads start writing asynchronously. The writing process is not affected.
`dirty_ratio`: when a single process's generated dirty pages push total past this, the writing process itself is throttled — it blocks in write() until writeback brings the dirty level below the threshold. This is the "process-level throttle" — the last resort before data or memory corruption.

**Q: What is backing_dev_info and what role does it play?**
`struct backing_dev_info` (BDI) contains per-device information for the page cache including: readahead parameters, congestion state, writeback capability. The `address_space->backing_dev_info` field links a page cache object to its device's capabilities. The flusher threads are organized per-BDI (per backing device).

**Q: What is laptop mode and what are the trade-offs?**
Laptop mode piggybacks writeback onto any disk activity, allowing dirty pages to accumulate for long periods (configured via `dirty_expire_interval`/`dirty_writeback_interval` set to large values, e.g., 10 minutes). Benefit: disk stays spun down = battery savings. Cost: large crash window = up to 10 minutes of data loss on system failure. Typically automatically enabled by udev/NetworkManager when on battery power.

---

## Traps to Avoid

1. **"write() guarantees disk persistence"** — FALSE. After write() returns, data is in page cache (dirty). It is NOT on disk. Use fsync() to guarantee persistence.

2. **"The buffer cache is separate from the page cache"** — FALSE since Linux 2.4. They are unified. Buffers are descriptors within the page cache.

3. **"Dirty means the cached data is corrupted"** — FALSE. Dirty means the DISK copy is out of date. The cache has the authoritative (most recent) data.

4. **"One flusher thread per system"** — FALSE since 2.6.32. One per block device (per spindle).

5. **"address_space is a virtual memory object"** — FALSE. It manages PHYSICAL pages. `vm_area_struct` is the virtual object.

6. **"LRU lists are sorted by exact timestamp"** — FALSE. They are pseudo-LRU queues (FIFO within active/inactive). Not exact timestamp-sorted.

---

# SECTION 8: KERNEL DEVELOPER NOTES

## A. Frequently Used APIs

| API | File | Can Sleep? | Lock Required | Notes |
|---|---|---|---|---|
| `find_get_page(mapping, index)` | mm/filemap.c | No | Internally acquires tree_lock | Returns page with refcount incremented; NULL on miss |
| `page_cache_alloc_cold(mapping)` | mm/filemap.c | Yes (GFP_KERNEL) | None | May block for memory |
| `add_to_page_cache_lru(page, mapping, index, gfp)` | mm/filemap.c | Maybe | Acquires tree_lock internally | Adds to radix tree and LRU list |
| `SetPageDirty(page)` | include/linux/page-flags.h | No | Page lock recommended | Marks page dirty; use set_page_dirty() for more complete marking |
| `set_page_dirty(page)` | mm/page-writeback.c | No | Page lock | Calls a_ops->set_page_dirty; also marks inode dirty |
| `wakeup_flusher_threads(nr_pages, reason)` | mm/page-writeback.c | No | None | Wakes flusher threads; nr_pages = target pages to write |
| `bdi_writeback_all(wb, nr_pages)` | mm/backing-dev.c | Yes | None | Called by flusher thread; performs actual writeback |
| `wb_writeback(wb, work)` | fs/fs-writeback.c | Yes | None | Periodic writeback function |
| `radix_tree_lookup(root, index)` | lib/radix-tree.c | No | Caller must hold tree_lock (RCU or spinlock) | Fast O(log n) lookup |
| `radix_tree_insert(root, index, item)` | lib/radix-tree.c | Maybe (GFP) | Caller must hold tree_lock | Can fail if preloading not done |
| `bread(bdev, block, size)` | fs/buffer.c | Yes | None | Low-level single-block read; uses page cache |

## B. Important Structs and Key Fields

```c
// address_space — the heart of page cache management
struct address_space {
    struct inode                 *host;           // owning inode; NULL for swapper
    struct radix_tree_root        page_tree;       // the cached pages, indexed by offset
    spinlock_t                    tree_lock;       // protects page_tree
    unsigned long                 nrpages;         // count of cached pages
    pgoff_t                       writeback_index; // writeback resume point
    const struct address_space_operations *a_ops; // FS-specific ops
    unsigned long                 flags;           // gfp_mask + errors
    struct backing_dev_info      *backing_dev_info;// BDI for this device
};

// address_space_operations — the FS vtable for page I/O
struct address_space_operations {
    int (*readpage)(struct file *, struct page *);
    int (*writepage)(struct page *, struct writeback_control *);
    int (*writepages)(struct address_space *, struct writeback_control *);
    int (*set_page_dirty)(struct page *);
    int (*readpages)(struct file *, struct address_space *,
                     struct list_head *, unsigned);
    int (*write_begin)(...);
    int (*write_end)(...);
    int (*invalidatepage)(struct page *, unsigned long);
    int (*releasepage)(struct page *, gfp_t);
    int (*direct_IO)(...);
    // ... more
};

// writeback_control — parameters for a writeback operation
struct writeback_control {
    long                nr_to_write;        // pages to write
    long                pages_skipped;      // pages not written
    loff_t              range_start;        // file range start
    loff_t              range_end;          // file range end
    unsigned            for_kupdate:1;      // periodic writeback
    unsigned            for_background:1;   // background writeback
    unsigned            tagged_writepages:1;// use tags
    // ...
};
```

## C. Important Source Files

| File | Purpose |
|---|---|
| `mm/filemap.c` | Core page cache read/write paths, find_get_page, add_to_page_cache_lru |
| `mm/page-writeback.c` | Writeback logic, sysctl variables, flusher thread wakeup, dirty accounting |
| `mm/backing-dev.c` | backing_dev_info, per-BDI state, BDI registration |
| `fs/fs-writeback.c` | Writeback mechanism: wb_writeback, writeback_inodes |
| `lib/radix-tree.c` | Generic radix tree implementation |
| `mm/vmscan.c` | Page reclaim, active/inactive list management, eviction |
| `include/linux/fs.h` | address_space, address_space_operations definitions |
| `include/linux/radix-tree.h` | Radix tree API |
| `include/linux/writeback.h` | writeback_control, writeback-related declarations |
| `include/linux/page-flags.h` | PG_dirty, PG_writeback, PG_uptodate, etc. |

## D. Relevant Kernel Directories

```
mm/           - Memory management: filemap.c, page-writeback.c, backing-dev.c, vmscan.c
fs/           - Filesystem layer: fs-writeback.c, buffer.c
lib/          - Generic data structures: radix-tree.c
include/linux/- Headers: fs.h, radix-tree.h, writeback.h, page-flags.h, mm.h
```

## E. Debugging Commands and Tools

```bash
# === Page Cache Statistics ===
cat /proc/meminfo | grep -E "^Cached:|^Dirty:|^Writeback:|^Active:|^Inactive:"

# === Flusher Thread Activity ===
ps aux | grep "\bflush\b"                    # List flusher threads
cat /proc/sys/vm/dirty_background_ratio       # Current threshold
cat /proc/sys/vm/dirty_expire_interval        # Current aging threshold

# === Force Writeback ===
sync                                          # Sync all filesystems
echo 3 > /proc/sys/vm/drop_caches            # Drop clean caches (CAREFUL: affects perf)

# === Per-File Page Cache Inspection ===
# vmtouch (install separately)
vmtouch -v /path/to/file                     # Show which pages are cached

# === Block I/O Tracing ===
blktrace -d /dev/sda -o trace
blkparse trace.blktrace.0

# === iotop ===
iotop -o -P                                  # Show only active I/O processes

# === /proc/sys/vm/ Tunables ===
sysctl vm.dirty_background_ratio             # Read current value
sysctl -w vm.dirty_background_ratio=5        # Change value

# === ftrace for writeback events ===
echo 1 > /sys/kernel/debug/tracing/events/writeback/enable
cat /sys/kernel/debug/tracing/trace_pipe

# === Dynamic page flags ===
# Requires kernel with CONFIG_PAGE_OWNER or custom tracing
```

## F. Common Mistakes Engineers Make

1. **Not calling fsync() after write() when durability is required.** write() only goes to page cache. fsync() ensures disk persistence.

2. **Assuming drop_caches clears dirty pages.** `/proc/sys/vm/drop_caches` only drops CLEAN pages (value 1 = page cache, 2 = dentries/inodes, 3 = both). Dirty pages are NOT dropped.

3. **Setting dirty_ratio too low.** Can cause processes to block in write() as writeback can't keep up. Counter-productive for write-heavy workloads.

4. **Enabling laptop_mode on production servers.** Designed for battery conservation; on servers it just adds crash risk with no benefit.

5. **Confusing address_space with virtual address space.** The kernel naming is misleading. address_space manages PHYSICAL pages. The virtual equivalent is `mm_struct`/`vm_area_struct`.

6. **Holding tree_lock across sleeping operations.** tree_lock is a spinlock. Cannot sleep while holding it.

7. **Not accounting for writeback threads when sizing memory.** Dirty pages count as used memory. Peak dirty pages can be dirty_ratio% of RAM.

8. **Forgetting to handle write_begin failure.** write_begin can fail (e.g., ENOSPC during delayed allocation). Proper error handling required.

---

# SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

## The 20% That Gives 80% Understanding

```
1. ALL file I/O goes through the page cache. No exceptions for normal I/O.
   (O_DIRECT bypasses it, but that's a special case.)

2. Linux uses WRITE-BACK caching:
   write() -> page cache (dirty) -> flusher threads -> disk
   fsync() forces immediate: write() -> page cache -> sync to disk NOW

3. address_space = 1 per file = manages physical cached pages via radix tree
   vm_area_struct = 1 per process-mapping = virtual view

4. Eviction = 2-list LRU:
   INACTIVE list -> ACTIVE list (on 2nd access)
   Only INACTIVE pages can be evicted
   Only CLEAN pages can be evicted without writeback first

5. 3 writeback triggers:
   (1) free memory < dirty_background_ratio
   (2) page age > dirty_expire_interval  (periodic, every dirty_writeback_interval)
   (3) sync() / fsync()

6. Flusher threads: ONE PER DISK (since 2.6.32). Per-spindle = no cross-disk congestion.

7. Radix tree (per address_space) replaced global hash in 2.6: no global lock, faster.

8. "Dirty" = disk is stale, cache is authoritative. Confusing but standard usage.
```

## Must-Memorize-Exactly Items

- `dirty_background_ratio` = % at which BACKGROUND flusher threads wake up
- `dirty_ratio` = % at which WRITING PROCESS itself is throttled
- `dirty_expire_interval` = ms before a dirty page is "too old" (must be written)
- `dirty_writeback_interval` = ms between periodic flusher wakeups
- `address_space` members: `host`, `page_tree`, `tree_lock`, `nrpages`, `writeback_index`, `a_ops`, `backing_dev_info`
- Source files: `mm/page-writeback.c`, `mm/backing-dev.c`, `fs/fs-writeback.c`
- Flusher thread API: `wakeup_flusher_threads()` -> `bdi_writeback_all()` -> `wb_writeback()`

## Conceptual-Understanding-Only Items

- Why temporal locality justifies caching (don't memorize numbers, understand the principle)
- Why two-list LRU is better than one-list (understand the one-time-access problem)
- Why per-spindle flusher > global pdflush (understand congestion)
- Why buffer+page cache unification was good (understand the duplicate-caching problem)

## Easy-to-Confuse Items

| Confusion | Clarification |
|---|---|
| address_space vs. vm_area_struct | address_space = physical, vm_area_struct = virtual |
| "dirty" = stale cache | "dirty" = stale DISK, cache is current |
| dirty_background_ratio vs. dirty_ratio | background = async flusher wake; ratio = process blocked |
| bdflush vs. pdflush vs. flusher | bdflush=single/buffer; pdflush=global/page; flusher=per-device/page |
| writeback vs. write-back | write-back = caching strategy (noun); writeback = the action (verb) |
| Buffer cache vs. page cache | Unified since 2.4. Buffer cache IS part of page cache. |

## 10-Minute Pre-Interview Revision

```
1. Read the "20% that gives 80%" box above.
2. Mentally trace: process calls write("hello") to file.txt
   - Goes to page cache, page marked dirty, write() returns
   - Later: flusher thread wakes (memory/age/sync), calls writepage()
   - Page written to disk, marked clean, available for eviction
3. Mentally trace: process calls read() on same file, second process
   - find_get_page(mapping, offset) -> radix tree lookup
   - Cache hit: return page from RAM
   - Cache miss: allocate page, call readpage(), sleep for I/O, wake up, return
4. Remember 3 writeback triggers. Remember 5 sysctl names.
5. Remember: 1 flusher thread per block device since 2.6.32.
```

---

# SECTION 10: SPACED-REPETITION FLASHCARDS

## Beginner Group

**Q: What is the Linux page cache?**
A: An in-memory cache of disk data consisting of physical RAM pages. It stores recently-accessed file data so subsequent accesses can be served from RAM instead of disk.

**Q: What is a cache hit vs. cache miss in the context of the page cache?**
A: Cache hit = requested data is in the page cache, served from RAM instantly. Cache miss = data not in cache, kernel must read from disk and add the page to the cache.

**Q: What does "dirty page" mean in the page cache?**
A: A page whose in-memory content is newer than the on-disk copy. The DISK data is stale/out-of-date. The page cache has the authoritative current data.

**Q: What is page writeback?**
A: The process of writing dirty pages from the page cache back to disk, making the on-disk and in-memory copies consistent.

**Q: What is temporal locality?**
A: The principle that data accessed once is likely to be accessed again in the near future. This justifies caching, since a recently-read page has a high probability of being a cache hit.

**Q: What are the three write caching strategies?**
A: (1) No-write: cache bypassed for writes, invalidates cached data. (2) Write-through: writes update both cache and disk immediately. (3) Write-back: writes go to cache only; disk updated asynchronously. Linux uses write-back.

**Q: What is cache eviction?**
A: The process of removing pages from the page cache to free memory for other uses or more relevant cache entries.

**Q: Why can't dirty pages be evicted directly?**
A: Because evicting them would lose data that hasn't been written to disk yet. The kernel must first write dirty pages back to disk (making them clean) before they can be evicted.

---

## Intermediate Group

**Q: What is the two-list LRU strategy?**
A: Linux maintains two lists: Active (hot pages, protected from eviction) and Inactive (cold pages, eviction candidates). A page must be accessed while on the Inactive list to be promoted to the Active list. If Active grows too large, Active-head pages demote to Inactive-tail.

**Q: What problem does two-list LRU solve over single-list LRU?**
A: One-time access files (backup reads, grep scans) would pollute a single LRU list, evicting hot pages. Two-list requires two accesses before promotion, so one-time reads stay on the inactive list and are quickly evicted.

**Q: What is struct address_space and what does it contain?**
A: The kernel object managing a file's cached pages. Key fields: `host` (inode *), `page_tree` (radix tree of cached pages), `tree_lock` (protects tree), `nrpages` (count), `writeback_index` (resume point), `a_ops` (ops table), `backing_dev_info`.

**Q: What is the relationship between address_space and vm_area_struct?**
A: One-to-many. One address_space (physical pages) per file, but many vm_area_struct (virtual mappings) can point to it — one per process-file-mapping. A file mmap'd by 5 processes has 5+ vm_area_structs but only 1 address_space.

**Q: Why did Linux switch from a global hash to per-file radix trees for page cache lookup?**
A: Global hash had: (1) single global lock = SMP contention, (2) covered all pages = unnecessary, (3) slow on misses = chain walking, (4) high memory usage. Radix trees are per-address_space with private lock, smaller scope, and O(log n) for both hit and miss.

**Q: What are the three triggers for dirty page writeback?**
A: (1) Low memory: free pages < dirty_background_ratio triggers flusher threads. (2) Page age: periodic flusher wakeup writes pages older than dirty_expire_interval. (3) On demand: sync() or fsync() system call.

**Q: What is dirty_background_ratio vs. dirty_ratio?**
A: dirty_background_ratio: % of memory at which background flusher threads start (process unaffected). dirty_ratio: % at which the writing PROCESS itself is throttled/blocked until writeback catches up.

**Q: What source files contain the writeback implementation?**
A: mm/page-writeback.c (writeback logic, sysctl tunables), mm/backing-dev.c (BDI, per-device state), fs/fs-writeback.c (writeback mechanism, wb_writeback).

---

## Advanced Group

**Q: Why are flusher threads per-block-device instead of global?**
A: Per-device threads avoid cross-device I/O queue contention. Each thread owns exactly one disk's queue, so I/O is synchronous to that device. No congestion avoidance logic needed. Prevents one busy disk from starving others and improves fairness.

**Q: What were the two main differences between bdflush and flusher threads?**
A: (1) bdflush was a single thread; flusher threads are multiple (one per disk spindle). (2) bdflush operated on buffers; flusher threads operate on whole pages, which is a more general and manageable unit.

**Q: What problem did pdflush introduce that flusher threads solve?**
A: pdflush used a global thread pool not associated with specific disks. Multiple pdflush threads could all queue up behind the same congested disk, while other disks sat idle. Flusher threads are per-device, so this cross-device congestion is structurally impossible.

**Q: What is backing_dev_info and its role?**
A: struct backing_dev_info (BDI) holds per-device information: readahead parameters, congestion state, writeback lists. address_space->backing_dev_info links a file's page cache object to the device it lives on. Flusher threads are organized per-BDI.

**Q: How does laptop mode interact with writeback intervals?**
A: Laptop mode adds a behavior: flush all dirty buffers whenever the disk is accessed for any reason. Most effective when dirty_expire_interval and dirty_writeback_interval are set large (e.g., 10 minutes), so the disk stays spun down. The piggybacking ensures writeback occurs without a separate disk spin-up.

**Q: What is the address_space_operations write path (old API)?**
A: (1) __grab_cache_page() — find or allocate page in cache. (2) a_ops->prepare_write() — set up write. (3) filemap_copy_from_user() — copy data from user space. (4) a_ops->commit_write() — finalize write. (Modern API uses write_begin/write_end.)

**Q: What is writeback_index in address_space?**
A: The page offset at which to resume writeback for this file. When writeback is interrupted (e.g., enough pages written), it records where it stopped so the next invocation can continue from that point rather than restarting from the beginning of the file.

**Q: How does the radix tree support efficient writeback range operations?**
A: radix_tree_gang_lookup() retrieves multiple sequential pages in one call. Tags (PG_dirty, PG_writeback) can be set on radix tree entries, enabling radix_tree_gang_lookup_tag() to efficiently find all dirty pages in a range without scanning non-dirty pages.

---

## Scenario-Based Group

**Q: A process writes a 1MB file and the system crashes 2 seconds later. Is the data on disk?**
A: Not necessarily. With write-back caching, the data is in the page cache (dirty) but writeback may not have occurred yet. If dirty_writeback_interval is 500ms and 2 seconds passed, a periodic writeback may have run. But there is no guarantee. To ensure persistence, the process should call fsync() after the write.

**Q: You observe that `cat /proc/meminfo` shows 4GB of "Dirty" pages and writes are becoming slow. What is likely happening and how would you diagnose?**
A: Dirty pages at 4GB suggests writeback is not keeping up. Likely dirty_ratio is being hit, causing writing processes to block. Diagnose: check `iostat -x` for disk saturation, `ps aux | grep flush` to verify flusher threads are running, `sysctl vm.dirty_ratio` to see the threshold. Fix: increase dirty_background_ratio to trigger earlier writeback, or check if the disk is healthy.

**Q: You compile a large codebase and it's fast the second time. Why?**
A: The first compilation reads all source files from disk (cold cache). The page cache stores all these pages in RAM. The second compilation finds them all in cache (warm cache). Since compilation involves reading the same files multiple times (preprocessor, compiler, linker each read headers/sources), the cache hit rate is very high. No disk seeks needed.

**Q: A server has 8 NVMe SSDs. How many flusher threads does it have?**
A: One per block device. With 8 SSDs, there would be (at minimum) 8 flusher threads, one per device. (In practice, each partition or LVM volume may also have associated BDI state, but the fundamental answer is one per physical spindle/device.)

**Q: You set laptop_mode=1 and dirty_writeback_interval=600000 on a production database server. What risks do you introduce?**
A: Dirty pages can accumulate for up to 10 minutes before writeback. A system crash (power failure, kernel panic) would lose up to 10 minutes of committed write() data. For a database this is catastrophic — transactions that returned success could be lost. This setting is completely inappropriate for production databases which require fsync() durability guarantees.

**Q: drop_caches is set to 3. Does this clear dirty pages?**
A: No. `echo 3 > /proc/sys/vm/drop_caches` drops (1) page cache CLEAN pages and (2) dentry/inode caches. It explicitly does NOT evict dirty pages. To clear dirty pages you must write them back (sync) first, then drop.

---

# SECTION 11: KNOWLEDGE GRAPH

## Backward Dependencies (What This Chapter Depends On)

```
Chapter 16: Page Cache & Writeback
    |
    +-- DEPENDS ON: Chapter 13 (VFS)
    |   +-- struct inode (has embedded address_space)
    |   +-- struct file (has f_op->read/write)
    |   +-- vm_area_struct (virtual mappings, contrast with address_space)
    |   +-- VFS read/write path dispatching to fs-specific methods
    |
    +-- DEPENDS ON: Chapter 14 (Block I/O Layer)
    |   +-- struct bio (I/O requests submitted by readpage/writepage)
    |   +-- struct request_queue (device queue; flusher threads write to it)
    |   +-- struct buffer_head (block-within-page descriptors, buffer cache)
    |   +-- bread() (single-block read, uses page cache)
    |
    +-- DEPENDS ON: Chapter 15 (Process Address Space)
    |   +-- vm_area_struct (virtual mapping; contrast with address_space physical)
    |   +-- mmap() semantics (multiple virtual mappings -> one address_space)
    |
    +-- DEPENDS ON: Chapter 12 (Memory Management)
        +-- struct page (page cache stores struct page objects)
        +-- Page allocator (page_cache_alloc_cold uses GFP_KERNEL allocation)
        +-- LRU lists (active/inactive lists live in memory management)
```

## Forward Dependencies (What This Chapter Enables)

```
Chapter 16: Page Cache & Writeback
    |
    +-- ENABLES: Device Drivers (Ch 17)
    |   +-- Understanding block device I/O paths
    |   +-- buffer_head and block layer interactions
    |
    +-- ENABLES: Filesystem Implementation
    |   +-- Every FS must implement address_space_operations
    |   +-- readpage/writepage are core FS responsibilities
    |   +-- Journaling interacts with dirty page tracking
    |
    +-- ENABLES: Understanding System Performance
        +-- Page cache hit rate is the #1 driver of I/O performance
        +-- Understanding OOM conditions (dirty pages resist eviction)
        +-- Tuning writeback for specific workloads
```

## Cross-Subsystem Interactions

```
Page Cache
    |
    +-- <-> Memory Management (mm/)
    |       Active/inactive LRU lists are mm/ managed
    |       Page reclaim (kswapd) interacts with page cache
    |       GFP flags control allocation behavior
    |
    +-- <-> VFS Layer (fs/)
    |       inode owns address_space
    |       VFS read/write calls land in filemap.c
    |       Filesystem implements a_ops
    |
    +-- <-> Block I/O Layer (block/)
    |       readpage submits bio requests
    |       writepage submits bio requests
    |       BDI (backing_dev_info) links page cache to device
    |
    +-- <-> Swap Subsystem (mm/swap.c)
    |       Swap uses address_space too (swapper_space)
    |       Anonymous pages can be swapped; swap pages are page-cached
    |
    +-- <-> Process Scheduler
            Flusher threads are kernel threads, scheduled normally
            Processes blocked on dirty_ratio are sleep-waiting
```

## Important Chains

```
READ PATH:
read() -> sys_read() -> vfs_read() -> file->f_op->read()
       -> do_generic_file_read() -> find_get_page()
       -> [HIT] return page data
       -> [MISS] page_cache_alloc_cold() -> add_to_page_cache_lru()
               -> a_ops->readpage() -> submit bio -> wait for I/O
               -> page marked uptodate -> return data

WRITE PATH:
write() -> sys_write() -> vfs_write() -> file->f_op->write()
        -> generic_file_write() -> __grab_cache_page()
        -> a_ops->write_begin() -> filemap_copy_from_user()
        -> a_ops->write_end() -> SetPageDirty() -> return to user

WRITEBACK PATH (memory pressure):
kswapd() detects low memory -> wakeup_flusher_threads()
-> bdi_writeback_all() -> writeback_inodes_wb()
-> writeback_sb_inodes() -> writeback_single_inode()
-> a_ops->writepages() or a_ops->writepage()
-> submit bio -> disk write -> mark page clean

PERIODIC WRITEBACK:
timer fires (dirty_writeback_interval) -> flusher thread wakes
-> wb_writeback() -> find inodes with dirty pages > dirty_expire_interval
-> same writeback chain as above

EVICTION PATH:
kswapd() -> shrink_inactive_list() -> find cold pages on inactive list
-> [clean] -> remove from page cache (radix tree), free page
-> [dirty] -> move to writeback queue first, then evict when clean
```

## Where This Chapter Sits in the Kernel Big Picture

```
+-----------------+     +-----------------+     +------------------+
|   User Space    |     |   User Space    |     |   User Space     |
|   (read/write)  |     |   (mmap)        |     |   (sync/fsync)   |
+--------+--------+     +--------+--------+     +--------+---------+
         |                       |                       |
         v                       v                       v
+--------+--------+     +--------+--------+     +--------+---------+
|       VFS       |<----|  Process Addr   |     |  Writeback       |
|   (sys_read/    |     |  Space (vm_area |     |  (flusher thd)   |
|    sys_write)   |     |  _struct)       |     +--------+---------+
+--------+--------+     +--------+--------+              |
         |                       |                       |
         v                       v                       v
+--------+-------+-------+-------+-------+--------------+---------+
|                   PAGE CACHE (address_space + radix tree)        |
|          struct address_space  ->  struct page (physical)        |
+--------+-----------------------------------------------------------+
         |
         v
+--------+--------+
|   Block I/O     |
|  Layer (bio,    |
|  request queue) |
+--------+--------+
         |
         v
+--------+--------+
|   Block Device  |
|   Driver        |
+--------+--------+
         |
         v
+--------+--------+
|   Physical Disk |
+-----------------+
```

---

# SECTION 12: FINAL RETENTION FRAMEWORK

## 5-Minute Review

1. Re-read Section 9 "Revision Notes (One-Page Sheet)" completely.
2. Say aloud: "All file I/O goes through the page cache. Writes are write-back: dirty pages written later by flusher threads. One flusher per disk since 2.6.32. Three triggers: low memory, page age, sync()."
3. Trace the read path mentally: find_get_page -> hit/miss -> radix tree lookup.

---

## 30-Minute Review

1. Read Section 1 (Chapter Snapshot) — refresh the top-level structure.
2. Read Section 4 (Mental Models) — rebuild intuitive understanding.
3. Work through Section 10 Flashcards — Beginner + Intermediate groups only.
4. Read Section 8F (Common Mistakes) — imprint what NOT to do.
5. Trace both the read path and the writeback path chains from Section 11.

---

## 2-Hour Deep Review

1. Read Sections 1, 2, 3 completely (30 min) — full conceptual foundation.
2. Deep dive Section 6 for address_space, a_ops, radix tree, and flusher threads (45 min) — the four core concepts.
3. Work through ALL flashcard groups in Section 10 (20 min).
4. Review Section 7 Interview Cheat Sheet (15 min) — practice answers aloud.
5. Review Section 11 Knowledge Graph backward/forward dependencies (10 min).

---

## Source Code Exploration Tasks

These are practical, specific tasks to do in a kernel source tree:

**Task 1: Find and read the address_space definition**
```
grep -n "struct address_space {" include/linux/fs.h
```
Compare the fields to the list in Section 8B. Notice what has changed between the 2.6 version in the chapter and current mainline.

**Task 2: Trace the read path from filemap.c**
```
vim mm/filemap.c
# Search for: generic_file_read_iter (modern) or do_generic_file_read (older)
# Follow the call to find_get_page, then to readpage
```
Identify exactly where the cache lookup happens and where a_ops->readpage is called.

**Task 3: Inspect writeback sysctl variables**
```
grep -n "dirty_background_ratio\|dirty_expire_interval\|dirty_ratio\|dirty_writeback_interval" mm/page-writeback.c
```
Find where these are declared, their default values, and the sysctl table entry.

**Task 4: Find the flusher thread creation**
```
grep -rn "wb_workfn\|bdi_writeback" mm/backing-dev.c
grep -rn "flusher\|bdi_start" mm/backing-dev.c
```
Understand how flusher threads are created when a block device is registered.

**Task 5: Explore the radix tree implementation**
```
vim lib/radix-tree.c
# Find: radix_tree_lookup, radix_tree_insert, radix_tree_gang_lookup
```
Understand the node structure and how the key (page offset) is decomposed to traverse tree levels.

**Task 6: Examine an a_ops implementation**
```
grep -n "address_space_operations" fs/ext4/inode.c
```
Find how ext4 implements readpage and writepage. Notice the call to mpage_readpages and ext4_writepages.

**Task 7: Live system inspection**
```bash
# On a running Linux system:
cat /proc/meminfo | grep -E "Dirty|Writeback|Cached|Active|Inactive"
sysctl -a | grep dirty
ps -eo pid,comm | grep flush
# After running: find / -name "*.txt" > /dev/null 2>&1  (warm the cache)
# Re-check /proc/meminfo Cached line
```

**Task 8: Trace the dirty page lifecycle with ftrace**
```bash
# On a test system (not production):
echo function > /sys/kernel/debug/tracing/current_tracer
echo 1 > /sys/kernel/debug/tracing/events/writeback/writeback_dirty_page/enable
echo 1 > /sys/kernel/debug/tracing/events/writeback/wbc_writepage/enable
echo 1 > /sys/kernel/debug/tracing/tracing_on
# Do some file writes
sync
echo 0 > /sys/kernel/debug/tracing/tracing_on
cat /sys/kernel/debug/tracing/trace | head -100
```

---

# SECTION 13: WHAT I MUST REMEMBER FOREVER

## Most Important Concepts

1. **The page cache is the central mediator of ALL file I/O.** Understanding it means understanding Linux I/O performance.

2. **Write-back caching: write() goes to RAM (dirty page), not to disk.** The disk is updated later, asynchronously. This is why write() is fast and why fsync() exists.

3. **address_space is the physical page cache anchor.** One per file. Many virtual mappings (vm_area_struct) may point to one. The radix tree inside it enables O(log n) page lookup by file offset.

4. **Eviction uses two-list LRU.** Inactive = cold = evictable. Active = hot = protected. One access = inactive. Two accesses = active. Only CLEAN pages can be evicted; dirty pages must be written first.

5. **Flusher threads are per block device since 2.6.32.** One thread per spindle ensures fairness and eliminates cross-disk congestion. Triggered by: low memory, page age, sync().

## Most Interview-Relevant Facts

- write() does NOT guarantee disk persistence. fsync() does.
- "Dirty" = disk is stale, cache is current. (Counterintuitive naming.)
- dirty_background_ratio triggers async flusher. dirty_ratio throttles the writing process.
- Buffer cache is NOT separate from page cache in Linux 2.4+. They are unified.
- Flusher threads replaced pdflush in 2.6.32. The key difference: per-spindle vs global.
- address_space has exactly ONE per file, but can have MANY vm_area_structs.
- The radix tree (per address_space) replaced a global hash in 2.6 for 4 specific reasons.

## Common Conceptual Traps

| Trap | Truth |
|---|---|
| "Dirty page = corrupted data" | Dirty page = stale disk. Cache is correct. |
| "write() went to disk" | write() went to page cache. Use fsync() for disk. |
| "Eviction removes any page" | Eviction only works on CLEAN pages from INACTIVE list |
| "One flusher thread total" | One per block device since 2.6.32 |
| "address_space is virtual memory" | It is PHYSICAL memory management for a file |
| "Buffer cache is separate" | Unified since Linux 2.4 |
| "drop_caches clears everything" | Only clears CLEAN pages; dirty pages are untouched |

## One-Liner Mental Hooks

- **Page Cache:** "RAM stands between process and disk — all I/O negotiates through it."
- **Write-back:** "Write fast to RAM, reconcile with disk later."
- **Dirty page:** "The disk owes the cache an update, not the other way around."
- **Two-list LRU:** "Prove yourself twice to earn VIP status; one-timers stay in the lobby."
- **Flusher threads:** "One janitor per building — no janitor should clean two buildings at once."
- **address_space:** "One physical reality, many virtual shadows."
- **Radix tree:** "Every file has its own private index — no need to share the city directory."
- **fsync():** "The promise you make to the disk: yes, I really mean it."

---

*End of Chapter 16 Study Notes — Page Cache and Page Writeback*
*Source: Linux Kernel Development (Robert Love), Chapter 16*
*Study artifact generated for maximum retention: 13 sections, all major concepts covered.*
