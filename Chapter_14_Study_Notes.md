# Chapter 14: The Block I/O Layer — Complete Study Notes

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

### Overview Table

| Field                          | Content                                                                                           |
|-------------------------------|---------------------------------------------------------------------------------------------------|
| **Chapter Name**               | The Block I/O Layer                                                                               |
| **Primary Subsystem/Theme**    | Block device management, I/O scheduling, in-kernel I/O data structures                           |
| **Why This Chapter Matters**   | Block devices are critical for all persistent storage; the block I/O layer sits between filesystems and hardware drivers; understanding it is essential for storage, filesystem, and driver work |
| **Top 10 Kernel Terms**        | sector, block, buffer, buffer_head, bio, bio_vec, request, request_queue, I/O scheduler, elevator |
| **Top APIs/Structs/Files**     | `struct bio`, `struct buffer_head`, `struct request`, `struct request_queue`, `get_bh()`/`put_bh()`, `bio_get()`/`bio_put()` |
| **Prerequisites**              | Memory management (page, page cache), VFS/filesystem concepts, device driver basics, process scheduling concepts |
| **Most Interview-Relevant Topics** | bio vs buffer_head distinction, scatter-gather I/O, I/O scheduler algorithms (Deadline, CFQ, Anticipatory, Noop), read vs write starvation, elevator analogy |

### Top APIs / Structs / Files

```
Structs:         struct buffer_head  (<linux/buffer_head.h>)
                 struct bio          (<linux/bio.h>)
                 struct bio_vec      (<linux/bio.h>)
                 struct request      (<linux/blkdev.h>)
                 struct request_queue (<linux/blkdev.h>)

Key APIs:        get_bh() / put_bh()       -- buffer_head refcount
                 bio_get() / bio_put()     -- bio refcount

Source Files:    block/elevator.c          -- Linus Elevator
                 block/deadline-iosched.c  -- Deadline I/O Scheduler
                 block/as-iosched.c        -- Anticipatory I/O Scheduler
                 block/cfq-iosched.c       -- CFQ I/O Scheduler
                 block/noop-iosched.c      -- Noop I/O Scheduler
```

---

## 2. Chapter Summary

### 2.1 Block Devices vs. Character Devices

**What is it?**
A block device is hardware that stores data in fixed-size chunks (blocks) addressable randomly. A character device streams data sequentially, one byte at a time.

**Why does it exist?**
The kernel needs fundamentally different abstractions for random-access storage (disk, flash) versus stream-access hardware (serial ports, keyboards). Block devices must support seeking; character devices do not.

**Where is it used?**
Hard disks, SSDs, flash cards, CD-ROMs, floppy drives — all block devices. Serial ports, keyboards, mice — all char devices. Filesystems are mounted only on block devices.

**What breaks if misunderstood?**
Confusing the two leads to incorrect driver architecture. A block device driver that does not implement request queuing will be slow and incorrect; treating a char device as random-access is impossible.

**Interview question:**
"What is the difference between a block device and a character device? Why does the kernel need a dedicated subsystem for block devices but not for char devices?"

---

### 2.2 Sectors and Blocks

**What is it?**
- **Sector**: the smallest physically addressable unit on a block device. Typically 512 bytes, a physical property of hardware.
- **Block**: the kernel's software abstraction of addressable storage for filesystems. Must be a power-of-two multiple of the sector size and no larger than the page size. Common sizes: 512B, 1KB, 4KB.

**Why does it exist?**
Hardware works in sectors; software (filesystems) works in blocks. The block abstraction hides hardware granularity from filesystems while still aligning to hardware constraints.

**What breaks if misunderstood?**
Attempting to issue I/O below sector granularity is impossible. Blocks larger than a page would require complex multi-page management; the kernel forbids this for simplicity.

**Interview question:**
"Explain the sector-to-block relationship. Why must a block be a power-of-two multiple of the sector size? Why can it not exceed the page size?"

---

### 2.3 Buffers and Buffer Heads (`struct buffer_head`)

**What is it?**
When a disk block is resident in memory, it lives in a buffer. A `struct buffer_head` is the descriptor that maps the in-memory buffer (a sequence of bytes within a page) to its corresponding on-disk block. It tracks state (dirty, locked, uptodate, etc.) and reference counts.

**Why does it exist?**
The kernel needs metadata to manage a cached disk block: which device, which block number, what state, what page it lives on. `buffer_head` encapsulates all of this.

**Where is it used?**
Page cache, filesystem code, writeback machinery. Still required as a descriptor even in 2.6 after `bio` took over as the I/O unit.

**What breaks if misunderstood?**
Failing to call `get_bh()` before manipulating a buffer head can cause use-after-free if another path deallocates it. Using buffer heads as I/O containers (old 2.4 style) is now wrong and inefficient.

**Interview question:**
"What is a buffer head? Why was it replaced as the primary I/O container in 2.6? What role does it still play?"

---

### 2.4 The `bio` Structure

**What is it?**
`struct bio` is the fundamental in-flight block I/O container in the 2.6 kernel. It represents one block I/O operation as a list of segments (`bio_vec` structures), where each segment is a `<page, offset, length>` tuple. This enables scatter-gather I/O across non-contiguous memory pages.

**Why does it exist?**
The old `buffer_head` forced every I/O to be split into single-block operations, causing overhead and reassembly. `bio` is lightweight, supports scatter-gather, handles high memory, represents both page I/O and direct I/O, and avoids the unnecessary fragmentation.

**Where is it used?**
Between filesystems/block layer code and device drivers. Every block I/O operation (read/write) in the kernel is represented as one or more `bio` structures enqueued as a `request`.

**What breaks if misunderstood?**
Not calling `bio_get()` before working with an in-flight bio leads to use-after-free. Misunderstanding `bi_idx` means losing track of partial completion or failing to implement correct RAID splitting.

**Interview question:**
"What is a bio? What is a bio_vec? How does scatter-gather I/O work in the kernel? How does the RAID driver use bi_idx to split a bio?"

---

### 2.5 Request Queues and Requests

**What is it?**
A `request_queue` is a per-block-device doubly-linked list of pending `struct request` objects. A `request` represents a single pending I/O operation, which can contain multiple `bio` structures (so the blocks on disk must be adjacent, but the buffers in memory need not be).

**Why does it exist?**
To decouple I/O submission from I/O dispatch. Higher-level code (filesystems) enqueues requests; the I/O scheduler reorders and merges them; the device driver consumes them from the head. This separation enables optimization.

**What breaks if misunderstood?**
Bypassing the request queue violates the ordering guarantees and eliminates all scheduler optimizations, ruining performance. Misunderstanding that a request can contain multiple bios causes incorrect driver logic.

**Interview question:**
"What is the relationship between a bio, a request, and a request_queue?"

---

### 2.6 I/O Schedulers

**What is it?**
The I/O scheduler manages the request queue: deciding the order of requests and when to dispatch them, with the goal of minimizing disk seeks and maximizing throughput while maintaining fairness.

**Why does it exist?**
Disk seeks are orders of magnitude slower than the actual data transfer. Without scheduling, naive FIFO dispatch would cause excessive head movement, destroying performance under concurrent I/O load.

**Four schedulers in 2.6:**
- **Linus Elevator** (historical, default in 2.4): merge + sector-sorted insertion. Simple but causes starvation.
- **Deadline**: adds FIFO deadline queues per request type (read: 500ms, write: 5s). Prevents starvation, especially read starvation. Three queues: sorted, read FIFO, write FIFO.
- **Anticipatory**: Deadline + 6ms wait after each read to anticipate adjacent reads. Best for servers. Eliminates seek storms but may waste time if prediction fails.
- **CFQ (Complete Fair Queuing)**: per-process queues, round-robin dispatch. Default in 2.6. Ideal for desktops/multimedia.
- **Noop**: only merging, FIFO otherwise. For random-access devices (flash/SSD) where seeks are free.

**What breaks if misunderstood?**
Choosing the wrong I/O scheduler for a workload causes severe performance regression. Using Noop on a hard disk; using Anticipatory on a database server with random seeks — both are bad.

**Interview question:**
"Compare the Deadline and Anticipatory I/O schedulers. When would you choose each? What is the reads-starving-writes vs. writes-starving-reads problem?"

---

## 3. Memory Map

```
CHAPTER 14: THE BLOCK I/O LAYER
│
├── HARDWARE LAYER
│   ├── Block device (random access, fixed-size chunks)
│   │   ├── Sector = smallest hw-addressable unit (512B typical)
│   │   └── Examples: HDD, SSD, CD-ROM, flash card
│   └── Character device (stream, sequential)
│       └── Examples: serial port, keyboard
│
├── ABSTRACTION LAYER
│   └── Block = kernel's sw unit (power-of-2 × sector, <= page size)
│       └── Common: 512B, 1KB, 4KB
│
├── IN-MEMORY REPRESENTATION
│   ├── struct buffer_head  (<linux/buffer_head.h>)
│   │   ├── Maps: disk block <-> in-memory page region
│   │   ├── State: b_state (BH_Dirty, BH_Lock, BH_Uptodate, ...)
│   │   ├── Refcount: b_count (get_bh / put_bh)
│   │   └── Role: descriptor only (not I/O container since 2.6)
│   │
│   └── struct bio  (<linux/bio.h>)
│       ├── In-flight I/O container (replaces buffer_head for I/O)
│       ├── bi_io_vec -> array of struct bio_vec
│       │   └── bio_vec = <page, offset, len> (one segment)
│       ├── bi_vcnt = total segments
│       ├── bi_idx = current segment (tracks progress / RAID split)
│       ├── bi_cnt refcount (bio_get / bio_put)
│       └── Supports scatter-gather I/O
│
├── I/O QUEUEING
│   ├── struct request_queue  (<linux/blkdev.h>)
│   │   └── Doubly-linked list of pending requests
│   └── struct request  (<linux/blkdev.h>)
│       └── Contains one or more bio structures (adjacent disk blocks)
│
└── I/O SCHEDULING
    ├── Goal: minimize seeks, balance fairness vs. throughput
    ├── Operations: MERGING (coalesce adjacent) + SORTING (sector order)
    │
    ├── Linus Elevator (2.4, block/elevator.c)
    │   ├── Merge + sector-sorted insert
    │   └── Problem: starvation (write-heavy -> read starvation)
    │
    ├── Deadline (block/deadline-iosched.c)
    │   ├── Sorted queue + Read FIFO (500ms) + Write FIFO (5s)
    │   ├── Dispatch from sorted normally; switch to FIFO on expiry
    │   └── Fixes starvation, especially read starvation
    │
    ├── Anticipatory (block/as-iosched.c)
    │   ├── Deadline base + 6ms wait after read (anticipate adjacent)
    │   ├── Best: servers, sequential workloads
    │   └── Bad: random-seek-heavy databases
    │
    ├── CFQ (block/cfq-iosched.c)  [DEFAULT in 2.6]
    │   ├── Per-process queues, round-robin (4 reqs/queue default)
    │   └── Best: desktops, multimedia, general workloads
    │
    └── Noop (block/noop-iosched.c)
        ├── Merge only, near-FIFO
        └── Best: flash/SSD/random-access devices (no seek cost)
```

---

## 4. Mental Models

### 4.1 Sectors and Blocks: Inch vs. Foot

**Analogy:** A sector is like an inch — the smallest unit a ruler (hardware) can measure. A block is like a foot — a higher-level unit software uses because it is more practical. You can't measure less than an inch (sector), and you always measure in whole feet (blocks) for planning purposes.

**Where it helps:** Understanding why you cannot issue sub-sector I/O, and why blocks must align to sectors.

**Where it breaks down:** The analogy doesn't capture the power-of-two constraint or the upper bound (page size).

---

### 4.2 buffer_head: A Library Card Catalog Entry

**Analogy:** The `buffer_head` is like a card catalog entry in a library. It describes where a book (disk block) is located (b_blocknr, b_bdev), where it is currently shelved in the reading room (b_page, b_data), its condition (b_state: dirty/clean/locked), and how many people are reading it (b_count).

**Where it helps:** Understanding that `buffer_head` is a descriptor/metadata structure, not the data itself.

**Where it breaks down:** A real catalog entry is passive; `buffer_head` also has I/O completion callbacks (b_end_io).

**Interaction with other subsystems:** Page cache manages the pages `buffer_head` points to. The writeback subsystem uses the dirty flag. Filesystems use `buffer_head` to track individual block mappings.

---

### 4.3 bio: A Postal Parcel with Multiple Packages

**Analogy:** A `bio` is like a shipping label attached to a multi-package delivery. The label (bio) describes the destination (bi_sector, bi_bdev) and the complete delivery job. Each package in the shipment is a `bio_vec` — it might come from a different warehouse (page) but they all go to the same recipient (disk region) in one trip.

**Where it helps:** Understanding scatter-gather: multiple non-contiguous memory regions combined into a single I/O operation.

**Where it breaks down:** In a real parcel, all packages travel together physically; in scatter-gather, the data is physically scattered in RAM but logically treated as one I/O.

**Interaction:** bio structures flow through the request queue → I/O scheduler → block device driver.

---

### 4.4 I/O Scheduler: The Elevator

**Analogy:** An elevator services floor requests. Without scheduling, it would jump randomly between floors — incredibly slow. Instead, it moves in one direction, picking up passengers (requests) along the way, until it reaches the top or bottom, then reverses. This sweeping motion minimizes total travel distance (disk seeks).

**Where it helps:** Understanding why sorting by sector is the dominant optimization.

**Where it breaks down:** Real elevators don't starve floors — they always come back. Naive I/O elevators (Linus Elevator) DO starve: if new requests keep arriving near the head's current position, far-away requests never get served.

**The starvation fix:** Deadline adds expiry timers (like a fire alarm: if you've been waiting too long, the elevator MUST come to your floor now, regardless of direction).

---

### 4.5 CFQ: Round-Robin Bus Service

**Analogy:** The CFQ scheduler is like a bus that stops at every neighborhood (process queue) in rotation, picking up a fixed number of passengers (requests, default 4) before moving to the next stop. No neighborhood gets all the bus capacity; everyone gets fair service.

**Where it helps:** Understanding per-process queues and fairness.

**Where it breaks down:** Fair doesn't mean fast — if one process has time-critical I/O, giving it only 4 requests per turn may not be enough.

---

### 4.6 Anticipatory Scheduler: The Waiter Who Waits for the Next Dish

**Analogy:** A waiter delivers a dish to a table, but instead of running straight back to the kitchen, pauses for a few seconds at the table, anticipating the customer might order something else nearby. If they do, the waiter handles it immediately without an extra trip. If not, the waiter returns.

**Where it helps:** Understanding why waiting 6ms after a read can reduce total seeks.

**Where it breaks down:** If the customer (process) is unpredictable (e.g., a database issuing random reads), the waiter wastes time waiting for an order that never comes.

---

## 5. First-Principles Explanation

### 5.1 Why Does the Block I/O Layer Exist?

**Problem it solves:** Hardware speaks in sectors; software speaks in blocks; performance demands batching and reordering; correctness demands state tracking. These are four distinct problems requiring dedicated infrastructure.

**Constraints that forced this design:**
1. Disk seeks are 5-15ms each — catastrophically slow at the scale of modern I/O rates.
2. Memory is byte-addressable; disk is sector-addressable — a translation layer is mandatory.
3. Filesystems need larger, power-of-two blocks for efficiency; hardware has fixed sector sizes.
4. Multiple concurrent I/O requests (from multiple processes, filesystems) must be serialized to one disk.

**What would happen without it:**
- No merging: every 4KB write to adjacent disk blocks becomes two separate seek+write cycles.
- No scheduling: disk head thrashes randomly, throughput collapses.
- No bio: every multi-page I/O must be decomposed into buffer_head chains, bloating memory and CPU overhead.
- No deadline enforcement: reads starve forever under write-heavy workload.

---

### 5.2 Why Was buffer_head Replaced as I/O Container?

**Old design (2.4):** `buffer_head` was both descriptor AND I/O unit. To do a 64KB write, the kernel created ~16 buffer_heads (for 4KB blocks), each describing one block, and issued 16 separate I/O operations.

**Problems:**
1. Large struct: wasteful for representing a simple I/O unit.
2. Forces I/O decomposition: cannot represent discontiguous pages in one operation.
3. No scatter-gather: all data must be contiguous — impossible with high memory or direct I/O.
4. Per-buffer descriptor: doesn't scale for large I/O, causes fragmentation.

**New design (2.6):** `bio` is the I/O unit. `buffer_head` is retained only as a descriptor (disk-block-to-page mapping), separate from the I/O machinery. `bio` supports multiple `bio_vec` segments, enabling scatter-gather across arbitrary memory regions.

**Trade-off:** The split into two structures (`bio` + `buffer_head`) adds conceptual complexity but reduces per-struct size and enables more flexible I/O.

---

### 5.3 Why Does the I/O Scheduler Not Guarantee Latency?

**Deadline scheduler nuance:** Deadline provides *soft* deadlines. It attempts to service requests before their expiry, but does not guarantee it (it is not a real-time scheduler). Under extreme I/O pressure, even deadline scheduling can miss a deadline.

**Trade-off:** Hard guarantees would require reserving disk bandwidth, which wastes throughput when deadlines are not tight. Soft deadlines provide good average-case behavior without reserving capacity.

**Alternative designs:** Real-time disk scheduling (e.g., BFQ — Budget Fair Queuing, introduced later) provides stronger per-request latency bounds but at higher scheduler overhead.

---

### 5.4 Why is Read Starvation Worse Than Write Starvation?

**Root cause:**
- Write operations are asynchronous with respect to the issuing application: the kernel can buffer writes and flush them later without blocking the application.
- Read operations are synchronous: the application blocks until the read completes. A starved read directly blocks the application.

**Compounding factor:** Reads are often dependent chains. Process A reads inode -> then reads data block -> then reads next file. If any read starves, the entire chain stalls.

**Design implication:** The Deadline scheduler gives reads a 10x tighter deadline (500ms vs 5s) compared to writes, explicitly prioritizing read latency.

---

### 5.5 bio_vec Scatter-Gather: Why Non-Contiguous Memory?

**Problem:** A 1MB read may fill memory pages scattered across physical RAM (due to fragmentation). Older I/O required contiguous physical memory buffers (DMA limitations on early hardware). Modern hardware and DMA engines support scatter-gather lists.

**Design:** Each `bio_vec` in the `bi_io_vec` array points to a different page (non-contiguous). The DMA engine walks the `bio_vec` list and assembles the data from/to scattered pages. The disk sees one logical I/O; the DMA engine handles the scatter-gather.

**Implication:** The kernel can satisfy I/O requests from fragmented memory without copying data into contiguous buffers — a major performance win.

---

## 6. Deep Dive by Major Concept

---

### 6.1 struct buffer_head

**A. What it is**
A descriptor structure representing the mapping between a single on-disk block and its in-memory location (a region within a page).

**B. Why it exists**
The kernel needs per-block metadata: which device, which block number, current state (dirty/locked/uptodate), page pointer, reference count, I/O completion callback. All of this lives in `struct buffer_head`.

**C. Core mechanism (step-by-step)**
1. Filesystem requests a block from a device.
2. Page cache checks if the block is already in memory.
3. If not, allocates a page, creates a `buffer_head` pointing to a region within the page.
4. Sets `b_bdev` (device), `b_blocknr` (disk block number), `b_page` (page), `b_data` (ptr within page), `b_size`.
5. Issues I/O via the `bio` layer (not directly via `buffer_head` in 2.6).
6. On completion, sets `BH_Uptodate`, clears `BH_Lock`, runs `b_end_io`.
7. Filesystem accesses data via `b_data` pointer.

**D. Important APIs/structs/enums/macros**

| API/Field | Purpose | Usage | Pitfall |
|-----------|---------|-------|---------|
| `get_bh(bh)` | Increment b_count | Before any manipulation | Forgetting this causes use-after-free |
| `put_bh(bh)` | Decrement b_count | After done with bh | Forgetting causes memory leak |
| `b_state` | Bitmask of `bh_state_bits` flags | Check with test_bit() | Don't access directly; use helpers |
| `BH_Dirty` | Buffer is newer than disk | Set by writes | Must eventually be written back |
| `BH_Lock` | I/O in progress | Prevents concurrent access | Respect the lock |
| `BH_Uptodate` | Data is valid | Safe to read | Don't read without this flag set |
| `BH_New` | Freshly mapped, not accessed | Set by get_block() | Not yet safe to read |
| `BH_Delay` | Delayed allocation — no on-disk block yet | Set before block is allocated | Block number may not be valid |
| `BH_PrivateStart` | First bit usable by drivers | Base for custom flags | Don't use bits below this in drivers |
| `b_count` | Reference count | atomic_t | Always get/put correctly |

**E. Source code orientation**
- Header: `include/linux/buffer_head.h` — struct definition, bh_state_bits enum, get_bh/put_bh inlines
- Main implementation: `fs/buffer.c`

**F. Runtime behavior**
Multiple `buffer_head` objects can coexist on one page (one per block, when block < page size). The `b_this_page` field links them into a list.

**G. Debugging view**
```
# View buffer cache stats
cat /proc/bufferinfo   (older kernels)
cat /proc/meminfo | grep -i buffer
# Per-device buffer state is not directly exposed; use blktrace/strace + kernel debugfs
```

**H. Interview lens**
- "Why does the kernel still use buffer_heads in 2.6 if bio replaced them?"
  Answer: bio is the I/O unit; buffer_head is the descriptor. They solve different problems. Bio carries in-flight I/O; buffer_head tracks block-to-page mapping and block state.

**I. Memory hook**
`buffer_head` = **library card catalog entry** for a disk block in memory.

---

### 6.2 struct bio and struct bio_vec

**A. What it is**
`struct bio` = the in-flight I/O container. Represents one block I/O operation (read or write) as an array of `bio_vec` segments, each describing a contiguous chunk of data in a specific memory page.

**B. Why it exists**
Replaced `buffer_head` as the I/O unit in 2.6 to support: scatter-gather I/O, high memory, direct I/O, lightweight representation, and splitting for RAID.

**C. Core mechanism (step-by-step)**
1. Filesystem or driver calls `bio_alloc()` to allocate a bio.
2. Fills `bi_bdev` (target device), `bi_sector` (starting sector), `bi_rw` (read or write).
3. Fills `bi_io_vec` array with `bio_vec` entries: each is `{bv_page, bv_offset, bv_len}`.
4. Sets `bi_vcnt` (number of vectors), `bi_size` (total bytes).
5. Calls `submit_bio()` to submit to the block layer.
6. Block layer enqueues as a `request` into `request_queue`.
7. I/O scheduler merges/sorts the request.
8. Device driver takes request from queue, walks `bi_io_vec[bi_idx ... bi_vcnt-1]`, issues DMA.
9. On completion, calls `bi_end_io` callback, decrements `bi_cnt` via `bio_put()`.

**D. Important APIs/structs/enums/macros**

| API/Field | Purpose | Usage | Pitfall |
|-----------|---------|-------|---------|
| `bio_alloc(gfp, nvecs)` | Allocate bio with nvecs vectors | Before building an I/O op | Use correct gfp flags (no GFP_KERNEL in atomic context) |
| `bio_get(bio)` | Increment bi_cnt | Before working with in-flight bio | Forgetting causes use-after-free |
| `bio_put(bio)` | Decrement bi_cnt; free if zero | After done with bio | Double-put causes double-free |
| `submit_bio(rw, bio)` | Submit bio to block layer | After filling bio | Must be fully initialized first |
| `bi_io_vec` | Pointer to bio_vec array | Core data | Don't index beyond bi_vcnt |
| `bi_vcnt` | Total number of segments | Bounds for bi_io_vec | bi_idx must not exceed bi_vcnt |
| `bi_idx` | Current segment index | Tracks progress; used for RAID split | RAID: copy bio, update bi_idx on each sub-device |
| `bi_cnt` | Reference count | atomic_t; managed by bio_get/put | Always balanced |
| `bi_private` | Owner-private data | Only the bio's creator may use | Do not read/write if you didn't allocate it |
| `bi_end_io` | I/O completion callback | Called when I/O completes | Must handle errors |
| `bv_page` | Page containing this segment | Physical page pointer | Must be valid pinned page |
| `bv_len` | Length of segment in bytes | <= PAGE_SIZE | Sum of all bv_len = bi_size |
| `bv_offset` | Byte offset within page | Where segment starts | bv_offset + bv_len must not exceed PAGE_SIZE |

**E. Source code orientation**
- Header: `include/linux/bio.h`
- Allocation/management: `block/bio.c`

**F. Runtime behavior**
Multiple `bio_vec` entries can reference different physical pages. When bi_idx < bi_vcnt, I/O is partially completed. DMA engines walk the bio_vec list via scatter-gather. For RAID: the parent bio is copied N times for N disks; each copy has its bi_idx advanced to the portion relevant to its disk.

**G. Debugging view**
```
# blktrace captures bio-level events
blktrace -d /dev/sda -o - | blkparse -i -
# bpftrace: trace bio submissions
bpftrace -e 'tracepoint:block:block_bio_queue { printf("%s %d\n", comm, args->nr_sector); }'
```

**H. Interview lens**
- "How does bio enable scatter-gather I/O?"
  Answer: bi_io_vec is an array of bio_vec, each describing a <page, offset, len> segment. These pages need not be physically contiguous. The DMA engine walks the array.
- "What is bi_idx used for?"
  Answer: Tracks the current segment during partial completion. Used by RAID to split a bio by adjusting bi_idx on copies.

**I. Memory hook**
`bio` = **shipping manifest** listing the scattered memory locations that make up one I/O operation.

---

### 6.3 Request Queue and Requests

**A. What it is**
`struct request_queue`: per-block-device container for pending I/O requests. `struct request`: one pending I/O operation, containing one or more `bio` structures for adjacent disk sectors.

**B. Why it exists**
Decouples I/O submission from dispatch. Enables the I/O scheduler to reorder, merge, and batch requests before they hit hardware.

**C. Core mechanism (step-by-step)**
1. Filesystem calls submit_bio().
2. Block layer creates or merges into a `request` in the device's `request_queue`.
3. I/O scheduler examines queue: merges with adjacent requests, sorts by sector.
4. Device driver's `request_fn` is called; grabs request from queue head.
5. Driver processes bio_vec list in the request, issues DMA to hardware.
6. On completion, removes request from queue, calls bio completion callbacks.

**D. Key fields**
- `request_queue.queue_head`: head of the request list.
- `request.bio`: pointer to the first bio in this request.
- `request.biotail`: pointer to the last bio (for appending).
- `request.sector`: starting sector.
- `request.nr_sectors`: total sectors.

**E. Source code orientation**
- Header: `include/linux/blkdev.h`
- Core: `block/blk-core.c`, `block/blk-merge.c`

**F. Runtime behavior**
A request can span multiple bios if they target adjacent disk sectors. The per-bio memory need not be contiguous. The block layer may merge two bios into one request if their sectors are adjacent.

**G. Debugging view**
```
# iostat shows per-device queue depth and throughput
iostat -x 1
# /proc/diskstats shows merged, queued, in-flight counts
cat /proc/diskstats
# blktrace shows request-level events
```

**H. Interview lens**
- "What is the relationship between bio and request?"
  Answer: A request is one entry in the request queue. It can contain multiple bios if they target adjacent sectors. The I/O scheduler operates on requests.

---

### 6.4 I/O Scheduler: Linus Elevator

**A. What it is**
The original 2.4 default I/O scheduler. Implements merge + sector-sorted insertion. When a new request arrives: try to merge with existing; if queue has a very old request, append to tail (anti-starvation heuristic); otherwise insert at the sorted position; or append to tail.

**B. Core mechanism**
```
New request arrives:
  1. Try front/back merge with existing queue entries
  2. If existing request is too old -> append to tail (anti-starvation)
  3. Else find insertion point (sector-sorted) -> insert there
  4. If no insertion point found -> append to tail
```

**C. Problem**
Starvation: a heavy stream of requests to one disk region can delay requests to other regions indefinitely. The "too old" check is imprecise and not guaranteed.

**D. Source file:** `block/elevator.c`

**E. Memory hook:** Elevator moving in one direction but never guaranteed to reverse in time.

---

### 6.5 I/O Scheduler: Deadline

**A. What it is**
Designed to prevent request starvation. Maintains three queues per device:
1. **Sorted queue**: requests sorted by sector (like Linus Elevator). Normal dispatch.
2. **Read FIFO queue**: all read requests in arrival order, with 500ms expiry.
3. **Write FIFO queue**: all write requests in arrival order, with 5s expiry.

**B. Core mechanism**
```
Normal operation:
  -> Dispatch from sorted queue (minimizes seeks)

On each dispatch cycle:
  -> Check head of read FIFO: if expired (age > 500ms), switch to FIFO dispatch
  -> Check head of write FIFO: if expired (age > 5s), switch to FIFO dispatch
  -> Otherwise: dispatch from sorted queue

New request:
  -> Insert into sorted queue (with merging)
  -> Also add to tail of appropriate FIFO queue (by type: read/write)
  -> Assign expiry timestamp
```

**C. Dispatch queue:** The sorted or FIFO queue feeds the dispatch queue, which is what the device driver actually consumes.

**D. Source file:** `block/deadline-iosched.c`

**E. Key parameters**
- Read expiry: 500ms (default)
- Write expiry: 5s (default)
- Reads get 10x tighter deadline because read latency directly blocks applications.

**F. Memory hook:** Hospital triage: patients (requests) wait in sorted order normally, but anyone who has waited too long gets rushed to the front regardless of position.

---

### 6.6 I/O Scheduler: Anticipatory

**A. What it is**
Extends Deadline with an anticipation heuristic. After servicing a read request, waits 6ms before returning to other work, anticipating another read to an adjacent sector from the same process. If one arrives, handles it immediately — saving a seek pair.

**B. Core mechanism**
```
After serving a read request:
  Wait up to 6ms (configurable)
  If adjacent read arrives within wait period:
    -> Service it immediately (no seek needed)
  Else:
    -> Seek back, resume normal operation

Tracks per-process I/O statistics to improve anticipation accuracy.
```

**C. Win condition:** Adjacent read arrives within 6ms — saves two seeks (to read, back from read).
**D. Loss condition:** No adjacent read arrives — wastes 6ms.
**E. Best for:** Servers with sequential read workloads.
**F. Worst for:** Databases with random reads (heuristics fail; wastes time).

**G. Source file:** `block/as-iosched.c`

**H. Memory hook:** The waiter who lingers at your table for 6 seconds expecting another order.

---

### 6.7 I/O Scheduler: CFQ (Complete Fair Queuing)

**A. What it is**
Assigns one queue per process. Services queues round-robin, dispatching a configurable number of requests (default: 4) per queue per turn. Provides per-process I/O fairness.

**B. Core mechanism**
```
For each I/O request:
  -> Assign to submitting process's queue
  -> Within queue: merge with adjacent, sort by sector

Dispatch:
  -> Round-robin over all non-empty process queues
  -> Take up to 4 requests from each queue per turn
```

**C. Why it is the default:** Good general-purpose performance. No pathological worst cases (unlike Anticipatory with random-seek databases). Fair for all processes.

**D. Best for:** Desktop workloads, multimedia (audio players guaranteed fair disk access).
**E. Worst for:** Workloads where one process should dominate (scientific computing).

**F. Source file:** `block/cfq-iosched.c`

**G. Memory hook:** Round-robin bus that stops at every process stop equally.

---

### 6.8 I/O Scheduler: Noop

**A. What it is**
Minimal scheduler: only merging, no sorting. Requests dispatched in near-FIFO order.

**B. Why it exists**
For devices where seeks are free or near-free (flash memory, SSDs, RAM disks). On such devices, sorting by sector provides no benefit; the overhead of sorting wastes CPU.

**C. Core mechanism**
```
New request:
  -> Try to merge with adjacent existing requests
  -> If no merge: append to tail of queue (FIFO)
```

**D. Source file:** `block/noop-iosched.c`

**E. Memory hook:** Bouncer who only checks if two tickets are for the same area (merge) — otherwise just waves everyone in.

---

## 7. Interview Cheat Sheet

### Beginner Questions

**Q: What is a block device?**
A: A hardware device accessed as fixed-size, randomly addressable chunks (blocks). Examples: HDD, SSD, flash card. Distinguished from character devices (stream-based, sequential). Filesystems are mounted on block devices.

**Q: What is the difference between a sector and a block?**
A: A sector is the smallest physically addressable unit on a block device (typically 512 bytes) — a hardware property. A block is the kernel's software abstraction for filesystem access — must be a power-of-two multiple of the sector size and no larger than the page size.

**Q: What is a buffer? What is a buffer head?**
A: A buffer is a disk block cached in memory. A `buffer_head` is the descriptor structure that maps this in-memory buffer to its on-disk block — it tracks which device, which block number, which page, state flags, and reference count.

**Q: What is the purpose of the b_state field in buffer_head?**
A: It is a bitmask of `bh_state_bits` flags (BH_Dirty, BH_Lock, BH_Uptodate, BH_New, BH_Mapped, etc.) that describe the current state of the buffer. BH_Dirty means write-back is needed; BH_Lock means I/O is in progress; BH_Uptodate means data is valid.

---

### Intermediate Questions

**Q: What is struct bio? How does it improve on buffer_head?**

*30-second answer:* `struct bio` is the in-flight block I/O container in the 2.6 kernel. It represents one I/O operation as an array of `bio_vec` segments (`<page, offset, len>`), enabling scatter-gather I/O across non-contiguous memory pages. It is more lightweight than `buffer_head`, supports high memory, direct I/O, and scatter-gather, and doesn't force I/O decomposition into per-block operations.

*2-3 minute answer:* In 2.4, `buffer_head` served as both the block descriptor AND the I/O container. This was problematic: `buffer_head` described only a single block, so large I/O operations had to be decomposed into many `buffer_head` structures — wasteful and slow. In 2.6, `bio` became the I/O unit. It contains a `bi_io_vec` array of `bio_vec` structures, each being a `<page, offset, len>` tuple. This array describes the entire I/O operation across possibly non-contiguous physical pages — scatter-gather I/O. `buffer_head` is retained in 2.6 but only as a descriptor (disk-block-to-page mapping), not as an I/O container. The split keeps each structure minimal and focused.

**Follow-up:** "What is bi_idx used for?" — Tracks current segment during partial I/O; also used by RAID drivers to split a bio by copying it and updating bi_idx on each copy.

**Trap:** "Doesn't bio contain state flags like buffer_head?" — No. `bio` contains no state about the buffer itself; it only describes the I/O vectors and operation metadata. State lives in `buffer_head`.

---

**Q: What is an I/O scheduler? What operations does it perform?**

*30-second answer:* An I/O scheduler manages a block device's request queue, deciding the order and timing of dispatch to minimize disk seeks and maximize throughput. Its two primary operations are merging (coalescing adjacent requests into one) and sorting (keeping the queue sorted by sector, like an elevator).

*2-3 minute answer:* Disk seeks — the physical movement of the disk head — take milliseconds and dominate disk I/O latency. The I/O scheduler addresses this by operating on the request queue before dispatching to hardware. Merging combines two requests to adjacent sectors into one, eliminating extra seeks and overhead. Sorting inserts new requests at their sector-order position in the queue, so the disk head sweeps across the disk in a single direction (like an elevator). The I/O scheduler trades per-request fairness for global throughput — some requests may wait longer so the overall system I/O rate is higher. Different schedulers balance this trade-off differently.

---

**Q: Compare the Deadline and Anticipatory I/O schedulers.**

| Aspect | Deadline | Anticipatory |
|--------|---------|--------------|
| Base | Sorted queue + FIFO queues | Deadline + wait period |
| Read expiry | 500ms | 500ms |
| Write expiry | 5s | 5s |
| Anti-starvation | Yes (FIFO expiry) | Yes (inherits Deadline) |
| Extra feature | None | 6ms wait after read |
| Best for | General server I/O | Sequential reads, servers |
| Worst for | Nothing specific | Random-seek databases |
| Overhead | Low | Slightly higher (heuristics) |
| Seek optimization | Good | Better (fewer back-and-forth) |

**Q: Why do reads have tighter deadlines than writes (500ms vs 5s)?**
A: Reads are synchronous with respect to the issuing application (the application blocks waiting for the result). Writes are asynchronous (the kernel buffers them). Therefore read latency directly impacts application responsiveness; write latency does not. Also, reads are often chained (each read depends on data from the previous), compounding any delays.

---

### Advanced Questions

**Q: How does the RAID driver use bio splitting via bi_idx?**
A: The RAID driver receives a single bio intended for a logical volume. To distribute it across N physical drives, it copies the bio N times (keeping bi_io_vec pointing to the same array). Each copy has its bi_idx and bi_sector updated to point to the portion of the I/O relevant to that physical drive. Each copy is then submitted independently to its respective physical device.

**Q: Why must a block not exceed the page size?**
A: Artificial constraint for simplicity. If blocks could span pages, cross-page block management would be complex — handling partial blocks at page boundaries, managing cross-page reference counts, etc. By keeping blocks <= page size, one page can hold one or more complete blocks, and the buffer_head's `b_page` pointer unambiguously identifies the page.

**Q: What is BH_PrivateStart and why does it exist?**
A: It is the first bit in `bh_state_bits` that is NOT used by the block I/O layer proper. It exists so device drivers can safely define their own custom state flags in b_state starting from this bit, without conflicting with official kernel flags. Drivers use it as a base for their own bitmasks.

**Q: What happens if I submit a bio without calling bio_get()?**
A: When the I/O completes, bio_put() is called internally, which decrements bi_cnt. If you're still using the bio pointer after submission but didn't increment bi_cnt, bi_cnt can reach zero, the bio is freed, and your code has a use-after-free bug.

---

### Common Traps

1. **Trap:** "bio replaces buffer_head entirely." — Wrong. bio replaced buffer_head as the I/O *container* only. buffer_head still exists as a *descriptor*.

2. **Trap:** "The Deadline scheduler guarantees latency." — Wrong. It provides *soft* deadlines — best-effort, not hard real-time guarantees.

3. **Trap:** "CFQ is fair globally (across all block devices)." — Wrong. CFQ provides fairness per-block-device, among processes submitting to that device.

4. **Trap:** "The Noop scheduler does nothing at all." — Wrong. It performs merging; it just skips sorting.

5. **Trap:** "Sectors and blocks are the same thing." — Wrong. Sector = hardware unit, fixed by device. Block = software unit, set by filesystem (within constraints).

---

## 8. Kernel Developer Notes

### A. Frequently Used APIs

| API | Context | Sleepable? | Notes |
|-----|---------|-----------|-------|
| `get_bh(bh)` | Before any buffer_head manipulation | No (atomic_inc) | Always call before using bh |
| `put_bh(bh)` | After done with buffer_head | No (atomic_dec) | Don't forget or leak |
| `bio_alloc(gfp, nvecs)` | Allocate new bio | Depends on gfp | Use GFP_NOIO in I/O paths to avoid recursion |
| `bio_get(bio)` | Before working with in-flight bio | No (atomic_inc) | Critical for safety |
| `bio_put(bio)` | After done with bio | May sleep if last ref (triggers destructor) | May free bio |
| `submit_bio(rw, bio)` | Submit bio to block layer | No | bio must be fully initialized |
| `bio_add_page(bio, page, len, offset)` | Add a segment to bio | No | Returns 0 if full |

**Locking/concurrency notes:**
- `b_state` flags should be manipulated with atomic bit operations (`set_bit`, `clear_bit`, `test_bit`).
- `b_count` / `bi_cnt` are `atomic_t` — always use the provided get/put APIs.
- The `BH_Lock` flag indicates I/O is in progress; use `lock_buffer()` / `unlock_buffer()` for proper synchronization.
- Do not hold spinlocks while calling `bio_put()` if the bio destructor might sleep.

---

### B. Important Structs / Fields

**struct buffer_head** (`include/linux/buffer_head.h`)
```
b_state         -- bitmask of bh_state_bits flags
b_page          -- page containing this buffer
b_data          -- pointer to block data within page
b_blocknr       -- on-disk block number
b_size          -- block size in bytes
b_bdev          -- associated block device
b_count         -- reference count (atomic_t)
b_end_io        -- I/O completion callback
b_this_page     -- links all buffers on same page
```

**struct bio** (`include/linux/bio.h`)
```
bi_sector       -- starting sector on disk
bi_bdev         -- target block device
bi_rw           -- direction (READ/WRITE) and flags
bi_io_vec       -- pointer to bio_vec array (the segments)
bi_vcnt         -- number of bio_vec entries
bi_idx          -- current segment index
bi_size         -- total bytes in this bio
bi_cnt          -- reference count (atomic_t)
bi_end_io       -- completion callback
bi_private      -- creator-private data
```

**struct bio_vec** (`include/linux/bio.h`)
```
bv_page         -- physical page for this segment
bv_len          -- length of segment
bv_offset       -- offset within page
```

---

### C. Important Source Files

| File | Purpose |
|------|---------|
| `include/linux/buffer_head.h` | struct buffer_head, bh_state_bits, get/put_bh |
| `include/linux/bio.h` | struct bio, struct bio_vec, bio_alloc/get/put |
| `include/linux/blkdev.h` | struct request, struct request_queue |
| `fs/buffer.c` | Core buffer_head management |
| `block/bio.c` | Core bio management |
| `block/blk-core.c` | Request queue core logic |
| `block/blk-merge.c` | Bio/request merging logic |
| `block/elevator.c` | Linus Elevator (historical) |
| `block/deadline-iosched.c` | Deadline I/O scheduler |
| `block/as-iosched.c` | Anticipatory I/O scheduler |
| `block/cfq-iosched.c` | CFQ I/O scheduler (default) |
| `block/noop-iosched.c` | Noop I/O scheduler |

---

### D. Relevant Kernel Directories

```
block/          -- all I/O scheduler implementations, block layer core
include/linux/  -- buffer_head.h, bio.h, blkdev.h
fs/             -- buffer.c (buffer_head management)
drivers/block/  -- specific block device drivers
```

---

### E. Debugging Commands / Tools

```bash
# Block device stats
cat /proc/diskstats
iostat -x 1 /dev/sda

# Current I/O scheduler for a device
cat /sys/block/sda/queue/scheduler
# Output: [cfq] deadline anticipatory noop
# Brackets show the active scheduler

# Change I/O scheduler at runtime
echo deadline > /sys/block/sda/queue/scheduler

# Set via kernel command line (boot-time)
elevator=cfq

# Scheduler tuning parameters
ls /sys/block/sda/queue/iosched/

# Trace block I/O at bio/request level
blktrace -d /dev/sda -o trace
blkparse trace.blktrace.* -o parsed.txt

# bpftrace: trace bio events
bpftrace -e 'tracepoint:block:block_bio_queue { @ = count(); }'
bpftrace -e 'tracepoint:block:block_rq_insert { printf("sector=%lld size=%d\n", args->sector, args->nr_sector); }'

# View buffer/page cache memory usage
cat /proc/meminfo | grep -E "Buffers|Cached"
vmstat 1

# Check block device sector size
cat /sys/block/sda/queue/hw_sector_size
cat /sys/block/sda/queue/logical_block_size
cat /sys/block/sda/queue/physical_block_size
```

---

### F. Common Mistakes Engineers Make

1. **Using buffer_head for I/O in 2.6:** The 2.6 block I/O layer uses `bio` for I/O. Using `buffer_head` directly for I/O operations is incorrect.

2. **Forgetting get_bh/put_bh:** Causes use-after-free or memory leaks. Always bracket buffer_head access with get_bh/put_bh.

3. **Forgetting bio_get/bio_put:** Same issue with in-flight bios. submit_bio() holds a reference; if you hold your own reference past submission, you must have called bio_get().

4. **Accessing bi_private without ownership:** bi_private is for the bio's creator only. Drivers that didn't allocate the bio must not touch bi_private.

5. **Using GFP_KERNEL in I/O paths for bio_alloc:** Can cause memory allocation to trigger writeback, which tries to allocate more bios — deadlock. Use GFP_NOIO or GFP_NOFS.

6. **Using wrong I/O scheduler for workload:** Anticipatory on a seek-heavy database = terrible. Noop on a spinning disk = terrible.

7. **Assuming Deadline gives hard latency guarantees:** It is a soft deadline scheduler, not a real-time one.

8. **Confusing sectors, blocks, and pages:** Sector (hw, 512B) != Block (fs, 512B-4KB) != Page (kernel memory, 4KB typical). They are related but distinct.

9. **Not checking BH_Uptodate before reading buffer data:** If not set, the data in the buffer may be garbage/stale.

10. **Exceeding bi_vcnt when indexing bi_io_vec:** Always check bi_idx < bi_vcnt before accessing bio_vec entries.

---

## 9. Revision Notes (One-Page Sheet)

### The 20% That Gives 80% Understanding

```
SECTOR = hardware unit (512B typical, fixed by device)
BLOCK  = software unit (512B-4KB, set by filesystem, must be power-of-2 multiple of sector, <= page size)
BUFFER = a block cached in memory
BUFFER_HEAD = descriptor: maps disk block <-> page region; tracks state/refcount
BIO = in-flight I/O container; has bio_vec array (scatter-gather); replaced buffer_head as I/O unit in 2.6
BIO_VEC = <page, offset, len> — one segment of an I/O operation
REQUEST = one pending I/O (may have multiple bios for adjacent sectors)
REQUEST_QUEUE = per-device list of pending requests; I/O scheduler manages it
I/O SCHEDULER = reorders/merges requests to minimize disk seeks
```

### Must-Memorize-Exactly Items

```
1. Sector: physical unit; Block: software unit; Block must be power-of-2 multiple of sector, <= page size
2. buffer_head: descriptor only in 2.6 (NOT I/O container); bio: I/O container
3. bio_vec = {bv_page, bv_len, bv_offset} — one scatter-gather segment
4. bio.bi_idx: current segment; bi_vcnt: total segments
5. Read deadline default: 500ms; Write deadline default: 5s
6. CFQ: default I/O scheduler in 2.6 kernel
7. Noop: for flash/SSD (no seek penalty; only merges)
8. Anticipatory: wait 6ms after read; bad for random-seek databases
9. get_bh/put_bh: buffer_head refcount; bio_get/bio_put: bio refcount
10. BH_PrivateStart: first bit drivers may safely use for custom flags
```

### Conceptual-Understanding-Only Items

```
- Why scatter-gather: DMA engines can handle non-contiguous pages; no need to copy to contiguous buffer
- Why reads have tighter deadlines: reads block applications synchronously; writes are async
- Why bio replaced buffer_head for I/O: bh forces per-block decomposition; bio can represent multi-page I/O in one structure
- Why blocks <= page size: simplifies cross-page management; single page can hold one or more complete blocks
- Anticipatory heuristic: per-process I/O statistics guide whether to wait; benefit > cost when reads are sequential
- CFQ round-robin: per-process queues ensure no process monopolizes disk bandwidth
```

### Easy-to-Confuse Items

```
CONFUSION 1: bio vs buffer_head
  buffer_head: descriptor (block-to-page mapping, state) — persistent
  bio: I/O transport (scatter-gather list, device/sector, completion) — transient (in-flight)

CONFUSION 2: sector vs block
  sector = hardware granularity (immutable)
  block = filesystem granularity (tunable, within constraints)

CONFUSION 3: bi_vcnt vs bi_idx
  bi_vcnt = total number of segments (fixed when bio is built)
  bi_idx = current segment being processed (advances as I/O completes)

CONFUSION 4: Deadline vs Anticipatory
  Deadline: fixes starvation with FIFO expiry queues
  Anticipatory: also fixes starvation BUT adds 6ms wait to reduce seek storms

CONFUSION 5: read FIFO expiry vs write FIFO expiry
  Read: 500ms (tighter — apps block on reads)
  Write: 5000ms (looser — writes are async to apps)

CONFUSION 6: request vs bio
  bio: one I/O operation across possibly multiple pages (scatter-gather)
  request: one queued entry which may contain multiple bios (all targeting adjacent disk sectors)
```

### 10-Minute Pre-Interview Revision

```
1. Block device: random-access, fixed chunks; char device: sequential stream
2. Sector (hw) < Block (sw) <= Page — all powers of two
3. buffer_head: descriptor (block <-> page), state flags, refcount → get_bh/put_bh
4. bio: scatter-gather I/O container, bi_io_vec array of bio_vec → bio_get/bio_put
5. bio_vec = {page, offset, len}; bi_idx tracks current; bi_vcnt is total
6. request_queue: per-device I/O queue; request: one pending I/O (may have multiple bios)
7. I/O scheduler: merges adjacent + sorts by sector (elevator algorithm)
8. Linus Elevator: simple merge+sort, starvation problem
9. Deadline: sorted + read FIFO (500ms) + write FIFO (5s), prevents starvation
10. Anticipatory: Deadline + 6ms wait after read (reduces seek storms; bad for random DB I/O)
11. CFQ: per-process queues, round-robin, 4 req/turn — DEFAULT in 2.6
12. Noop: merge only, FIFO — for flash/SSD
13. Select scheduler: echo cfq > /sys/block/sdX/queue/scheduler
```

---

## 10. Spaced-Repetition Flashcards

### Beginner Group

**Q: What defines a block device?**
A: It is accessed as fixed-size, randomly addressable chunks of data (blocks). The device can seek to any position non-sequentially. Examples: hard disk, SSD, flash memory.

**Q: What defines a character device?**
A: It is accessed as a stream of sequential bytes, one at a time. Examples: serial ports, keyboards. Position is always the "current" byte — no random access.

**Q: What is a sector?**
A: The smallest physically addressable unit on a block device. 512 bytes is the most common size. A physical property of the hardware — the device cannot address anything smaller.

**Q: What is a block?**
A: The smallest addressable unit for the kernel's block I/O operations / filesystem abstraction. Must be a power-of-two multiple of the sector size. Cannot exceed the page size. Common: 512B, 1KB, 4KB.

**Q: What is a buffer?**
A: A disk block stored in memory (either just read from disk, or pending a write to disk).

**Q: What is a buffer_head?**
A: A kernel data structure (`struct buffer_head`) that acts as a descriptor, mapping an on-disk block to its in-memory location (a region within a page). It also tracks the block's state and reference count.

**Q: Name five bh_state_bits flags and their meanings.**
A:
- BH_Uptodate: data is valid and current
- BH_Dirty: buffer is newer than disk; must be written back
- BH_Lock: I/O in progress, buffer is locked
- BH_Mapped: buffer is mapped to an on-disk block
- BH_New: freshly mapped via get_block(), not yet accessed

**Q: What do get_bh() and put_bh() do?**
A: Increment and decrement the buffer_head's b_count reference counter (atomically). Call get_bh() before manipulating a buffer_head to prevent it from being freed; call put_bh() when done.

---

### Intermediate Group

**Q: What is struct bio?**
A: The primary container for in-flight block I/O in the 2.6 kernel. It represents one block I/O operation as a list of bio_vec segments, enabling scatter-gather I/O across non-contiguous memory pages.

**Q: What is a bio_vec?**
A: A structure containing `{bv_page, bv_len, bv_offset}` describing one segment of a bio's I/O: which physical page, how many bytes, at what byte offset within the page.

**Q: What are bi_vcnt and bi_idx in struct bio?**
A: bi_vcnt is the total number of bio_vec segments in this bio (the count). bi_idx is the index of the current segment being processed. Starts at 0, advances as I/O completes.

**Q: Why was struct bio introduced in 2.6 to replace buffer_head as the I/O unit?**
A: buffer_head described only one block and forced large I/O operations to be decomposed into many buffer_heads (overhead, inefficiency). bio is lightweight, supports scatter-gather (non-contiguous pages), handles high memory, and represents both page I/O and direct I/O. Keeps each structure focused on its role.

**Q: What is scatter-gather I/O?**
A: An I/O operation where the data is sourced from (or written to) multiple non-contiguous memory regions (pages). The bio structure enables this via its bio_vec array — each element points to a different page. The DMA engine walks this list.

**Q: What is a request? How does it relate to bio?**
A: A `struct request` is one entry in the device's request_queue. It may contain multiple bio structures, provided all bios target adjacent sectors on disk. The I/O scheduler operates on requests (not bios directly).

**Q: What is the request_queue?**
A: A per-block-device data structure (`struct request_queue`) containing a doubly-linked list of pending `struct request` objects. Higher-level code enqueues requests; the I/O scheduler manages ordering; the device driver dequeues and dispatches.

**Q: What two primary operations does an I/O scheduler perform?**
A: Merging (coalescing two requests to adjacent disk sectors into one, reducing overhead and seeks) and Sorting (keeping the request queue ordered by sector position, so the disk head sweeps in a single direction like an elevator).

**Q: What is the "elevator" analogy for I/O scheduling?**
A: An elevator services floor requests by moving in one direction and servicing requests along the way, then reversing. Similarly, an I/O scheduler keeps requests sorted by disk sector and the disk head sweeps through them sequentially rather than jumping randomly, minimizing total seek distance.

---

### Advanced Group

**Q: How does bi_idx enable RAID bio splitting?**
A: A RAID driver receives one bio for the logical volume. It copies the bio N times for N physical drives. Each copy shares the same bi_io_vec array but has its bi_idx and bi_sector updated to point to the portion of the I/O allocated to that physical drive. Each copy is submitted to its respective device independently.

**Q: Why is read latency more critical than write latency for application performance?**
A: Read I/O is synchronous — the application blocks until data is returned. Write I/O is asynchronous — the kernel buffers writes and flushes later; the application continues immediately. Reads also chain (each read may depend on data from the previous), so starvation compounds.

**Q: What is BH_PrivateStart and why is it important for driver development?**
A: It is the last defined value in bh_state_bits, representing the first bit NOT used by the block I/O layer. Drivers can safely define their own custom flags in b_state starting at BH_PrivateStart (and above) without colliding with kernel-reserved bits.

**Q: Why can a block not be larger than the page size?**
A: It is an artificial simplification: if blocks could span multiple pages, cross-page buffer management would require complex handling (split reference counts, partial-page locks, cross-page DMA). Keeping blocks <= page size ensures each block fits entirely within one page, simplifying all associated logic.

**Q: What is BH_Delay and when is it set?**
A: BH_Delay indicates the buffer has been allocated but does NOT yet have an associated on-disk block (delayed allocation). The filesystem has not yet assigned a physical disk location to the data. The block number (b_blocknr) is not valid until the allocation is committed.

**Q: What does BH_Unwritten mean?**
A: Space on disk has been allocated for this buffer (b_blocknr is valid), but the data from memory has NOT yet been written to disk. The on-disk location exists but contains stale/uninitialized data.

**Q: What GFP flags should be used for bio_alloc() in I/O code paths and why?**
A: Use GFP_NOIO (or GFP_NOFS). Using GFP_KERNEL in an I/O path can trigger memory reclaim, which may initiate more I/O (writeback), which tries to allocate more bios — causing a deadlock. GFP_NOIO prevents this recursion.

---

### Scenario-Based Group

**Q: You are running a PostgreSQL database server with many random-read queries. The system uses the Anticipatory I/O scheduler and performance is poor. What is happening and how do you fix it?**
A: The Anticipatory scheduler waits 6ms after each read, anticipating adjacent sequential reads. Databases issue random seeks — the adjacent reads never arrive, so the 6ms wait is wasted on every single read. Switch to the Deadline scheduler (`echo deadline > /sys/block/sdX/queue/scheduler`), which provides low read latency without the wasted anticipation.

**Q: You discover that a block device driver is manipulating a buffer_head without calling get_bh() first. What is the risk?**
A: If another kernel path decrements b_count to zero concurrently (via put_bh()), the buffer_head is freed. The driver is now accessing freed memory — use-after-free bug. This can cause memory corruption, kernel panics, or security vulnerabilities.

**Q: An application that plays audio is experiencing stuttering on a heavily loaded Linux 2.6 server. What I/O scheduler would you investigate first?**
A: CFQ (Complete Fair Queuing). It is the default in 2.6 and provides per-process fairness. If the audio player is getting too few I/O slots per round-robin turn, investigate the per-process queue dispatch count (default 4). Alternatively, consider real-time I/O priority via `ionice` to give the audio player priority.

**Q: You are implementing a new block device driver for an NVMe SSD. Which I/O scheduler should you use and why?**
A: Noop. NVMe SSDs have negligible seek latency (no physical head movement). Sorting requests by sector provides no benefit. Noop's FIFO+merge approach minimizes scheduler overhead while still coalescing adjacent requests for efficiency.

**Q: A filesystem submits a 1MB write to the block layer. The pages containing the data are scattered across physical memory due to fragmentation. How does the kernel handle this efficiently?**
A: The block layer creates a `bio` with multiple `bio_vec` entries, each pointing to a different physical page. The total operation is represented as one bio (one I/O request). The DMA engine uses scatter-gather: it walks the bio_vec list and DMA-transfers from each page to disk without requiring data to be copied into a contiguous buffer.

**Q: Under heavy write I/O to /dev/sda, you notice that read operations from a process are taking 10+ seconds. Which I/O scheduler is most likely in use and what should you switch to?**
A: Likely the Linus Elevator (if running an old 2.4 kernel) or possibly a misconfigured Anticipatory scheduler. The symptom is write starvation of reads. Switch to the Deadline scheduler, which gives reads a tight 500ms expiry and explicitly prevents writes from starving reads.

---

## 11. Knowledge Graph

### Backward Dependencies (What This Chapter Builds On)

```
Memory Management (Chapter 12)
  -> struct page: bio_vec.bv_page, buffer_head.b_page
  -> Page size constraint: block <= page_size
  -> Page cache: home for buffers and bios

Process Scheduling (Chapter 4)
  -> I/O scheduler is analogous to process scheduler
  -> Both virtualize a shared resource (disk vs CPU)
  -> CFQ fairness mirrors CFS fairness

VFS / Filesystem Concepts
  -> Filesystems mount on block devices
  -> Filesystems operate in units of blocks
  -> Filesystems submit I/O via buffer_heads and bios

Device Driver Model
  -> Block drivers register request_queue with kernel
  -> Drivers consume requests from queue head
  -> Drivers issue DMA using bio_vec scatter-gather lists
```

### Forward Dependencies (What Builds on This Chapter)

```
Page Cache and Page Writeback (Chapter 16)
  -> Dirty buffer_heads drive writeback
  -> pdflush writes dirty pages via bio layer
  -> address_space maps pages to block devices via buffer_heads

Filesystems (ext2/ext3/ext4, etc.)
  -> Allocate blocks, create buffer_heads
  -> Submit bios for data and metadata I/O
  -> Depend on I/O scheduler for performance

Block Device Drivers
  -> Consume requests from request_queue
  -> Issue scatter-gather DMA using bio_vec
  -> Call bio completion callbacks

RAID / LVM / Device Mapper
  -> Split bios across physical devices using bi_idx
  -> Create virtual request_queues on top of physical ones
  -> Remap sectors between logical and physical addresses

Swap Subsystem
  -> Swap uses block devices for anonymous memory backing
  -> Swap I/O goes through bio layer
```

### Cross-Subsystem Interactions

```
Block I/O Layer
    |
    |-- <reads/writes pages> --> Page Cache (address_space)
    |-- <tracked by>         --> buffer_head (fs/buffer.c)
    |-- <transported by>     --> bio (block/bio.c)
    |-- <queued in>          --> request_queue (block/blk-core.c)
    |-- <scheduled by>       --> I/O Scheduler (block/[cfq|deadline|as|noop]-iosched.c)
    |-- <consumed by>        --> Block Device Driver
    |-- <DMA via>            --> scatter-gather (bio_vec array)
    |-- <refcounted via>     --> get/put_bh, bio_get/bio_put
```

### Important Chains

```
WRITE PATH:
  Filesystem write()
    -> dirty page in page cache
    -> create/mark buffer_head BH_Dirty
    -> pdflush daemon wakes
    -> create bio, fill bio_vec
    -> submit_bio()
    -> block layer enqueues as request
    -> I/O scheduler merges/sorts
    -> device driver consumes request
    -> DMA scatter-gather write
    -> bi_end_io callback
    -> buffer_head: clear BH_Dirty

READ PATH:
  Filesystem read()
    -> check page cache (miss)
    -> create bio, fill bio_vec
    -> submit_bio(READ, bio)
    -> block layer enqueues request
    -> I/O scheduler dispatches
    -> device driver: DMA read into pages
    -> bi_end_io callback
    -> set BH_Uptodate on buffer_heads
    -> wake waiting process
    -> application resumes with data
```

### Where This Chapter Sits in the Kernel Big Picture

```
                    User Space
                        |
                   System Calls (read/write)
                        |
                   Virtual File System (VFS)
                        |
              +----------+----------+
              |                     |
         Filesystems            Direct I/O
         (ext4, xfs...)              |
              |                     |
         Page Cache            (bypass cache)
              |                     |
         buffer_head <---------> bio layer  <-- YOU ARE HERE (Chapter 14)
              |
         request_queue
              |
         I/O Scheduler
              |
         Block Device Driver
              |
         DMA Engine
              |
         Physical Block Device (HDD/SSD/Flash)
```

---

## 12. Final Retention Framework

### 5-Minute Review

Read only the "Must-Memorize-Exactly" items from Section 9 and the "Chapter Snapshot" table. Mentally answer:
1. What is the difference between sector, block, and page?
2. What replaced buffer_head as the I/O unit in 2.6?
3. Name the four I/O schedulers and their use cases.
4. What are the read/write deadlines in the Deadline scheduler?

---

### 30-Minute Review

1. Re-read Sections 2 (Chapter Summary), 3 (Memory Map), and 9 (Revision Notes).
2. Draw the bio structure from memory: bi_sector, bi_bdev, bi_rw, bi_io_vec, bi_vcnt, bi_idx, bi_cnt.
3. Draw the Deadline scheduler's three-queue diagram from memory.
4. Work through the flashcard sections for Beginner and Intermediate groups.
5. Answer these questions without notes:
   - How does RAID split a bio using bi_idx?
   - Why do reads have a 500ms deadline but writes have 5s?
   - When would you use Noop vs. CFQ?

---

### 2-Hour Deep Review

1. Re-read the full chapter text.
2. Study Section 6 (Deep Dive) for all eight concepts.
3. Work through ALL flashcard groups including Scenario-Based.
4. Study the Knowledge Graph (Section 11): trace the full read path and write path.
5. Study Section 7 (Interview Cheat Sheet) — answer all questions without looking.
6. Review Section 8 (Kernel Developer Notes): debugging commands and common mistakes.
7. Attempt to explain the following without notes:
   - The evolution from buffer_head to bio in the 2.4 → 2.6 transition.
   - Why the Anticipatory scheduler fails for databases but excels for servers.
   - The four insertion rules of the Linus Elevator.
   - The exact sequence when a read bio is submitted and completed.

---

### Source Code Exploration Tasks

These are specific, practical tasks to perform on actual kernel source code.

**Task 1: Explore struct buffer_head**
```
File: include/linux/buffer_head.h
- Locate struct buffer_head and all its fields
- Find the bh_state_bits enum — note BH_PrivateStart at the end
- Find the get_bh() and put_bh() inline functions
- Find lock_buffer() and unlock_buffer() — how do they use BH_Lock?
```

**Task 2: Explore struct bio and struct bio_vec**
```
File: include/linux/bio.h
- Locate struct bio_vec — verify {bv_page, bv_len, bv_offset}
- Locate struct bio — find bi_io_vec, bi_vcnt, bi_idx, bi_cnt, bi_end_io
- Find the bio_alloc() function declaration
- Find bio_get() and bio_put() — how does bio_put() handle bi_cnt reaching zero?
```

**Task 3: Explore the Deadline Scheduler**
```
File: block/deadline-iosched.c
- Find the data structure for the read/write FIFO queues
- Find where request expiry times are set (look for read_expire, write_expire)
- Find the dispatch function — where does it decide to use FIFO vs sorted queue?
- Note the default values: READ_EXPIRE (500ms), WRITE_EXPIRE (5000ms)
```

**Task 4: Explore the CFQ Scheduler**
```
File: block/cfq-iosched.c
- Find the per-process queue structure
- Find the round-robin dispatch logic
- Find where the per-queue request limit (default 4) is defined/used
```

**Task 5: Explore the I/O Scheduler Interface**
```
File: /sys/block/<device>/queue/scheduler  (runtime, on a running system)
- cat /sys/block/sda/queue/scheduler to see available/active schedulers
- cat /sys/block/sda/queue/iosched/ to see tunable parameters
- Try: echo deadline > /sys/block/sda/queue/scheduler (on a test system)
- Verify: cat /sys/block/sda/queue/scheduler — check brackets changed
```

**Task 6: Trace bio lifecycle with bpftrace**
```bash
# On a running Linux system with bpftrace:
bpftrace -e '
  tracepoint:block:block_bio_queue {
    printf("bio queued: dev=%d sector=%lld size=%d by %s\n",
           args->dev, args->sector, args->nr_sector, comm);
  }
  tracepoint:block:block_bio_complete {
    printf("bio done: dev=%d sector=%lld error=%d\n",
           args->dev, args->sector, args->error);
  }
'
# Observe the bio queue/complete lifecycle
```

**Task 7: Examine request merging**
```
File: block/blk-merge.c
- Find attempt_back_merge() and attempt_front_merge()
- Understand the condition: when are two requests mergeable? (adjacent sectors)
- Find the function that checks if a bio can be merged into a request
```

---

## 13. What I Must Remember Forever

### Most Important Concepts

```
1. The block I/O layer is the kernel subsystem between filesystems and block device drivers.
   It provides: sector/block abstraction, buffer caching, in-flight I/O representation (bio),
   request queueing, and I/O scheduling.

2. SECTOR = hardware minimum unit (512B, fixed by device)
   BLOCK  = software minimum unit (fs-level, power-of-2 × sector, <= page)
   BUFFER = a block in memory; BUFFER_HEAD = its descriptor

3. bio = in-flight I/O container; bio_vec = one scatter-gather segment {page, offset, len}
   bio replaced buffer_head as I/O unit in Linux 2.6 (buffer_head is still a descriptor)

4. The I/O scheduler minimizes disk seeks via MERGING and SORTING (elevator algorithm)
   - Merge: coalesce adjacent requests into one
   - Sort: keep queue ordered by sector (disk head sweeps in one direction)

5. Four I/O schedulers in 2.6:
   Linus Elevator: simple, starvation risk (historical, 2.4 default)
   Deadline: FIFO expiry queues (read 500ms, write 5s), prevents starvation
   Anticipatory: Deadline + 6ms wait (reduces seek storms; bad for random-seek DBs)
   CFQ: per-process queues, round-robin — DEFAULT in 2.6, general use
   Noop: merge only — for flash/SSD/random-access devices
```

### Most Interview-Relevant Facts

```
- bio vs buffer_head: bio = I/O transport; buffer_head = block state descriptor
- Scatter-gather: bi_io_vec array of {page, offset, len} segments; non-contiguous pages OK
- bi_idx: current segment; used by RAID to split bio across drives
- Read deadline 500ms vs write 5s: reads block apps synchronously; writes are async
- CFQ is the 2.6 default; change with: echo cfq > /sys/block/sdX/queue/scheduler
- Noop for SSD: no seeks = no sorting benefit
- Anticipatory: wins with sequential reads; loses with random seeks (databases)
- get_bh/put_bh and bio_get/bio_put: MUST be called correctly or use-after-free
```

### Common Conceptual Traps

```
TRAP 1: "bio replaced buffer_head" — PARTIAL. bio replaced it as I/O CONTAINER.
         buffer_head still exists as a DESCRIPTOR.

TRAP 2: "Deadline guarantees latency" — NO. Soft deadline, not hard real-time.

TRAP 3: "Sector = block" — NO. Sector is hardware; block is software. Can differ.

TRAP 4: "Noop does nothing" — It still MERGES. It just doesn't sort.

TRAP 5: "CFQ is fair globally" — Fair per-DEVICE. Not across devices.

TRAP 6: "Larger blocks are always better" — They must not exceed page size, and larger
         blocks waste space when files are small.
```

### One-Liner Mental Hooks

```
buffer_head   = "the card catalog entry for a disk block"
bio           = "the shipping manifest for one I/O delivery"
bio_vec       = "one package in the shipment (page, offset, size)"
bi_idx        = "how far through the delivery we are"
request_queue = "the post office loading dock (pending deliveries)"
I/O scheduler = "the delivery route optimizer"
Deadline      = "the hospital triage nurse (everyone gets seen in time)"
Anticipatory  = "the waiter who lingers hoping for another order"
CFQ           = "the round-robin bus (every neighborhood gets equal service)"
Noop          = "the lazy clerk (just merges, then first-come-first-served)"
Linus Elevator= "the original elevator: good but can ignore some floors forever"
```

---

*End of Chapter 14 Study Notes — Linux Kernel Block I/O Layer*

*Generated for: Linux Kernel Development (Robert Love), Chapter 14*
*Coverage: All major concepts from the chapter text, including anatomy of block devices, buffer_head, bio/bio_vec, request queues, and all five I/O schedulers (Linus Elevator, Deadline, Anticipatory, CFQ, Noop).*
