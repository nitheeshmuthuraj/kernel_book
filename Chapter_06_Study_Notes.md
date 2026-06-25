# Chapter 6: Kernel Data Structures — Complete Study Notes

---

## SECTION 1: CHAPTER SNAPSHOT

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CHAPTER SNAPSHOT                                 │
├──────────────────────────┬──────────────────────────────────────────────┤
│ Chapter Name             │ Kernel Data Structures                       │
├──────────────────────────┼──────────────────────────────────────────────┤
│ Primary Subsystem/Theme  │ Generic kernel infrastructure / lib/         │
├──────────────────────────┼──────────────────────────────────────────────┤
│ Why This Chapter Matters │ Every kernel subsystem — scheduler, VFS,    │
│                          │ networking, device drivers — depends on      │
│                          │ these data structures. Understanding them is │
│                          │ mandatory before reading any kernel source.  │
├──────────────────────────┼──────────────────────────────────────────────┤
│ Top 10 Kernel Terms      │ list_head, container_of, list_entry,        │
│                          │ kfifo, idr, rb_root, rb_node, rbtree,       │
│                          │ circular doubly linked list, Big-O notation  │
├──────────────────────────┼──────────────────────────────────────────────┤
│ Top APIs/Structs/Files   │ list_add(), list_for_each_entry(),          │
│                          │ list_for_each_entry_safe(), kfifo_in(),     │
│                          │ kfifo_out(), idr_init(), idr_pre_get(),     │
│                          │ idr_get_new(), idr_find(), rb_link_node(),  │
│                          │ rb_insert_color(), container_of()            │
│                          │ Files: <linux/list.h>, <linux/kfifo.h>,     │
│                          │ <linux/rbtree.h>, kernel/kfifo.c,           │
│                          │ lib/rbtree.c                                 │
├──────────────────────────┼──────────────────────────────────────────────┤
│ Prerequisites            │ C pointers, struct offsetof, kernel memory  │
│                          │ allocation (kmalloc/GFP flags), basic tree  │
│                          │ and graph theory                             │
├──────────────────────────┼──────────────────────────────────────────────┤
│ Most Interview-Relevant  │ How container_of works; why kernel uses     │
│ Topics                   │ embedded list_head instead of pointer-in-   │
│                          │ struct; list_for_each_entry_safe vs safe;   │
│                          │ red-black tree properties; when to use each │
│                          │ data structure; O(1) vs O(n) operations;    │
│                          │ idr two-phase allocation (pre_get/get_new)  │
└──────────────────────────┴──────────────────────────────────────────────┘
```

---

## SECTION 2: CHAPTER SUMMARY

### 2.1 Linked Lists

**What is it?**
The Linux kernel implements a circular doubly linked list as its universal list primitive. The key design choice: instead of embedding data pointers inside a list node, the kernel embeds a small `struct list_head` (containing only `next` and `prev` pointers) inside any data structure that needs to participate in a list.

**Why does it exist?**
Before kernel 2.1, multiple ad-hoc linked list implementations existed across the tree, causing code duplication and subtle bugs. A single canonical implementation in `<linux/list.h>` was introduced to eliminate this. The design is type-agnostic: the same list machinery works for any struct that embeds `struct list_head`.

**Where is it used?**
Practically everywhere: process lists (`struct task_struct`), inode watches (inotify), network packet queues, module lists, timer lists, file descriptor tables, and hundreds of other subsystems.

**What breaks if misunderstood?**
- Using `list_for_each_entry()` while deleting entries causes use-after-free bugs.
- Not holding the correct lock while iterating leads to races.
- Forgetting `INIT_LIST_HEAD()` leaves dangling pointers.
- Misunderstanding `container_of()` leads to incorrect struct recovery.

**Interview relevance:**
"Explain how the Linux kernel linked list works and how you get back to the containing structure." This is one of the most common kernel interview questions.

---

### 2.2 Queues (kfifo)

**What is it?**
`kfifo` is the kernel's generic FIFO queue implementation. It maintains an `in` offset (write pointer) and an `out` offset (read pointer) into a circular byte buffer. The buffer size must always be a power of two — this enables the kernel to use fast bitmask-based wrapping instead of modulo.

**Why does it exist?**
The producer/consumer pattern is ubiquitous in kernel code (interrupt handlers producing data, kernel threads consuming it). A lock-free ring buffer with power-of-two sizing is both simple and fast.

**Where is it used?**
Serial drivers, audio subsystem ring buffers, networking, any producer/consumer scenario with a fixed-size buffer.

**What breaks if misunderstood?**
- `kfifo_alloc()` size must be a power of two; passing other values is a bug.
- `kfifo_out_peek()` does not consume data; confusing it with `kfifo_out()` leads to logic bugs.
- `kfifo_free()` only applies to kfifos allocated with `kfifo_alloc()`; if you used `kfifo_init()` with your own buffer, you must free it yourself.

**Interview relevance:**
"How does the kernel implement a FIFO? What are the constraints on kfifo buffer size and why?"

---

### 2.3 Maps (idr)

**What is it?**
`idr` is a specialized map: it maps integer UIDs (user-space-visible identifiers) to kernel pointers. It is backed by a radix-tree-like structure (not a hash table). The allocation is split into two phases: `idr_pre_get()` pre-allocates memory (can sleep, no lock needed), then `idr_get_new()` does the actual UID assignment (must be called under lock, does not allocate).

**Why does it exist?**
User space often needs integer handles (file descriptors, watch descriptors, timer IDs) that map to kernel objects. The idr provides a safe, lock-friendly allocator for these IDs.

**Where is it used?**
inotify watch descriptors, POSIX timer IDs, epoll file descriptors, network namespace IDs, and many driver subsystems.

**What breaks if misunderstood?**
- Calling `idr_get_new()` without first calling `idr_pre_get()` can fail with `-EAGAIN`.
- Mapping a UID to NULL makes `idr_find()` return NULL on both success and failure — indistinguishable.
- `idr_destroy()` only frees unused memory; call `idr_remove_all()` first to remove all live UIDs.
- `idr_pre_get()` returns 1 on success and 0 on failure — the inverse of most kernel conventions.

**Interview relevance:**
"How would you safely allocate a user-visible integer ID in the kernel? Describe the two-phase idr allocation."

---

### 2.4 Binary Trees / Red-Black Trees (rbtrees)

**What is it?**
The kernel's primary balanced BST implementation. Red-black trees satisfy six coloring properties that guarantee the deepest leaf is at most twice the depth of the shallowest leaf, giving O(log n) search/insert/delete. Linux's rbtree deliberately omits generic search and insert — each user must implement their own comparison operators.

**Why does it exist?**
When O(n) linear search is too slow and a hash table's O(1) amortized cost is acceptable but worst-case or ordering matters, a red-black tree is the right tool. It also supports efficient in-order traversal (O(n)), which a hash table cannot do.

**Where is it used?**
The VM page cache (mapping file offsets to pages), the CFS scheduler (mapping virtual runtimes to tasks via `rb_root` in the run queue), timer subsystem, epoll, ext4 extents, memory management.

**What breaks if misunderstood?**
- Forgetting to call `rb_insert_color()` after `rb_link_node()` leaves the tree unbalanced.
- Not implementing correct comparison logic corrupts the tree invariant silently.
- Confusing `rb_entry()` (analogous to `list_entry()`) with direct struct access.

**Interview relevance:**
"How does the CFS scheduler use a red-black tree?" and "What are the six properties of a red-black tree?"

---

### 2.5 Algorithmic Complexity

**What is it?**
Big-O (technically Big-Theta in common usage) notation describes the asymptotic upper bound of an algorithm's resource consumption as input grows to infinity.

**Why does it exist (as a section)?**
Kernel developers must reason about scalability. A O(n!) algorithm is fine for 5 elements and catastrophic for 500. The chapter uses this to justify data structure choices.

**Key operations table:**

| Data Structure | Insert | Delete | Search | Iterate |
|----------------|--------|--------|--------|---------|
| Linked list    | O(1)   | O(1)   | O(n)   | O(n)    |
| kfifo          | O(1)   | O(1)   | N/A    | O(n)    |
| idr            | O(log n)| O(log n)| O(log n)| O(n) |
| rbtree         | O(log n)| O(log n)| O(log n)| O(n) |

---

## SECTION 3: MEMORY MAP

```
Chapter 6: Kernel Data Structures
│
├── Linked Lists
│   ├── Variants
│   │   ├── Singly linked (next only)
│   │   ├── Doubly linked (next + prev)
│   │   └── Circular doubly linked ← Linux uses this
│   │
│   ├── Core struct: list_head {next, prev}
│   │   └── Embedded INSIDE user structs (not the other way)
│   │
│   ├── Key macro: container_of(ptr, type, member)
│   │   └── Recovers parent struct from embedded list_head pointer
│   │
│   ├── Initialization
│   │   ├── Static:  LIST_HEAD(name) / LIST_HEAD_INIT(var.list)
│   │   └── Dynamic: INIT_LIST_HEAD(&ptr->list)
│   │
│   ├── Manipulation (all O(1))
│   │   ├── list_add()            — insert after head (stack behavior)
│   │   ├── list_add_tail()       — insert before head (queue behavior)
│   │   ├── list_del()            — unlink node
│   │   ├── list_del_init()       — unlink + reinitialize
│   │   ├── list_move()           — move to another list after head
│   │   ├── list_move_tail()      — move to another list before head
│   │   ├── list_empty()          — check if empty
│   │   ├── list_splice()         — join two lists
│   │   └── list_splice_init()    — join + reinitialize source
│   │
│   └── Traversal (O(n))
│       ├── list_for_each()                  — low-level, gives list_head *
│       ├── list_for_each_entry()            — high-level, gives typed ptr
│       ├── list_for_each_entry_reverse()    — backward iteration
│       ├── list_for_each_entry_safe()       — safe for deletion during loop
│       └── list_for_each_entry_safe_reverse()
│
├── Queues (kfifo)
│   ├── Type: circular byte ring buffer, FIFO semantics
│   ├── Key fields: in offset, out offset, buffer, size (power of 2)
│   ├── Create
│   │   ├── kfifo_alloc(fifo, size, gfp_mask)  — kernel allocates buffer
│   │   ├── kfifo_init(fifo, buffer, size)      — caller provides buffer
│   │   └── DECLARE_KFIFO / INIT_KFIFO          — static
│   ├── Enqueue: kfifo_in(fifo, from, len)
│   ├── Dequeue: kfifo_out(fifo, to, len)
│   ├── Peek:    kfifo_out_peek(fifo, to, len, offset)
│   ├── Status:  kfifo_len(), kfifo_avail(), kfifo_size()
│   │            kfifo_is_empty(), kfifo_is_full()
│   └── Destroy: kfifo_reset(), kfifo_free()
│
├── Maps (idr)
│   ├── Type: UID (int) → pointer mapping, backed by radix tree
│   ├── Unique: also ALLOCATES the UID for you
│   ├── Initialize: idr_init(idp)
│   ├── Allocate UID (two-phase)
│   │   ├── Phase 1: idr_pre_get(idp, gfp)     — resize tree, no lock needed
│   │   └── Phase 2: idr_get_new(idp, ptr, &id) — assign UID, needs lock
│   ├── Variant: idr_get_new_above(idp, ptr, min_id, &id)
│   ├── Lookup:  idr_find(idp, id) → ptr
│   ├── Remove:  idr_remove(idp, id)
│   └── Destroy: idr_remove_all(idp) → idr_destroy(idp)
│
├── Binary Trees
│   ├── Binary Tree → BST → Balanced BST → Self-balancing BST
│   ├── Red-Black Tree (rbtree)
│   │   ├── 6 properties enforce semi-balance
│   │   │   ├── Nodes are red or black
│   │   │   ├── Leaves are black (empty sentinel nodes)
│   │   │   ├── Leaf nodes hold no data
│   │   │   ├── Non-leaf nodes have two children
│   │   │   ├── Red node's children are both black
│   │   │   └── All paths to leaves have same black-node count
│   │   ├── Guarantee: deepest leaf ≤ 2× shallowest leaf
│   │   ├── struct rb_root — tree anchor (initialize with RB_ROOT)
│   │   ├── struct rb_node — individual node (embed in user struct)
│   │   ├── rb_entry()     — recover parent struct (like list_entry)
│   │   ├── rb_link_node() — insert node at found position
│   │   ├── rb_insert_color() — rebalance after insert
│   │   └── Search/insert MUST be user-defined (no generic version)
│   └── Source: lib/rbtree.c, <linux/rbtree.h>
│
└── Algorithmic Complexity
    ├── Big-O: upper bound on growth
    ├── Big-Theta: tight bound (what people usually mean by "Big-O")
    ├── O(1) < O(log n) < O(n) < O(n²) < O(2ⁿ) < O(n!)
    └── Constant factor matters for small inputs
```

---

## SECTION 4: MENTAL MODELS

### 4.1 Linked List — The Chain of Name Tags

**Analogy:** Imagine a group of employees each wearing a name tag that has a "next person to talk to" arrow and a "previous person" arrow printed on it. The tag is part of the person — it doesn't replace the person. When you want to find someone's full profile (their job title, salary), you look at the name tag to navigate to them, then read the full profile attached to them.

- The name tag = `struct list_head`
- The person's full profile = the containing struct (e.g., `struct fox`)
- The arrows = `next` / `prev` pointers
- Finding the full profile from the name tag = `container_of()` / `list_entry()`

**Where analogy holds:** Perfectly captures the "embedded node" design philosophy and the concept of navigating via the node then recovering the data.

**Where it breaks:** In real life you'd look at the tag and then look at the person. In the kernel, you do arithmetic (subtract offset) to get from the tag address to the struct start address.

**Cross-subsystem interaction:** Every process in the kernel has `struct task_struct` which contains `struct list_head tasks` — the global process list uses exactly this model.

---

### 4.2 kfifo — The Baggage Carousel

**Analogy:** Think of an airport baggage carousel. Bags are loaded at one end (`kfifo_in`) and passengers pick them up at the other end (`kfifo_out`). The first bag loaded is the first bag retrieved. The carousel is circular and has a fixed capacity.

- Loading a bag = enqueue (`in` pointer advances)
- Picking up a bag = dequeue (`out` pointer advances)
- Carousel capacity = `kfifo_size()`
- Bags currently on carousel = `kfifo_len()`
- Empty space remaining = `kfifo_avail()`
- Peeking at the first bag without removing it = `kfifo_out_peek()`

**Where analogy holds:** FIFO ordering, fixed size, circular wrap.

**Where it breaks:** Bags have variable sizes; kfifo works with raw bytes. Also, in kfifo, the "in pointer never passes the out pointer" — a carousel can loop indefinitely.

---

### 4.3 idr — The Hotel Key Card System

**Analogy:** A hotel issues numbered key cards (UIDs) to guests. When a guest arrives (`idr_get_new`), the front desk assigns the next available room number and links it to the guest's data. When the guest needs to call room service, they quote their room number (`idr_find`). When they check out (`idr_remove`), the number is freed. The hotel's management system (`idr_pre_get`) restocks keys before a busy weekend without requiring that every guest be already checked in.

- Room number = UID (integer)
- Guest's data = pointer stored in idr
- Front desk pre-stocking keys = `idr_pre_get()` (memory allocation phase)
- Assigning a specific room = `idr_get_new()` (actual assignment under lock)

**Where analogy holds:** Two-phase allocation (preparation without contention, assignment under protection) maps exactly to the real design motivation.

**Where it breaks:** Hotel room numbers are usually small and sequential. idr can handle any 32-bit UID and manages a sparse backing tree.

---

### 4.4 Red-Black Tree — The Traffic Light Road Network

**Analogy:** Think of a road network where intersections are either red-lit or green-lit. Rules: (1) A red intersection is always flanked by green intersections. (2) Every route from start to end passes through the same number of red intersections. These rules prevent "long one-way routes" from forming — the network stays roughly balanced.

- Intersections = nodes
- Red/green lights = red/black color attribute
- Route from root to leaf = path in the tree
- Rebalancing = changing light colors and rotating intersections after adding/removing roads

**Where analogy holds:** The coloring invariant and path-length guarantee are well captured.

**Where it breaks:** Road networks are 2D; trees are 1D ordered. Also, rotations (the actual rebalancing mechanism) have no clean physical analogy.

---

### 4.5 container_of — Knowing Which House Your Front Door Belongs To

**Analogy:** You find a door handle lying on the floor. You know it belongs to a specific house style (type), you know it's always installed at exactly 1m from the left wall (fixed offset of `member` within `type`). So you subtract 1m from where you're standing and you're at the front of the house.

```
container_of(ptr, type, member):
  house_address = ptr - offsetof(type, member)
```

**Where analogy holds:** The fixed compile-time offset is the key insight. `offsetof()` is computed by the compiler from struct layout, not at runtime.

**Where it breaks:** In real life offsets vary. In C with a fixed ABI, struct member offsets are deterministic and computed at compile time.

---

## SECTION 5: FIRST-PRINCIPLES EXPLANATION

### 5.1 Why Embed list_head Inside Structs (Not the Other Way)?

**Problem:** If you put a `void *data` pointer in the list node, every list traversal requires two pointer dereferences: one to the list node, one to the data. Cache lines are wasted. Also, a struct can only be in one such list.

**The Linux solution:** Embed `struct list_head` (just two pointers, 16 bytes on 64-bit) into the user's struct. The struct can now contain multiple `list_head` members and thus participate in multiple lists simultaneously.

**What would happen without it:** Each subsystem would implement its own list, leading to code duplication, subtle bugs, and incompatible APIs across subsystems. Pre-2.1 Linux had exactly this problem.

**Trade-off:** The recovery mechanism (`container_of`) requires knowing the struct type and member name at compile time. The list itself is completely typeless at runtime — you cannot dynamically discover what type lives at a list node.

**Performance implication:** With embedded nodes, the list_head and the data are in the same cache line (for small structs), making traversal more cache-friendly than the void-pointer approach.

---

### 5.2 Why kfifo Size Must Be a Power of Two

**Problem:** In a ring buffer, when the write pointer reaches the end of the buffer it must wrap around to the beginning. The naive implementation uses modulo: `index = offset % size`. Modulo is expensive on most CPUs (requires division).

**The constraint:** If `size` is a power of two, then `offset % size == offset & (size - 1)`. Bitwise AND is a single-cycle instruction. This makes every enqueue and dequeue operation faster.

**Consequence:** You cannot create a kfifo of size 6. You must use 4 or 8. This is an explicit API contract enforced by the implementation.

---

### 5.3 Why idr Uses Two-Phase Allocation

**Problem:** Allocating a new UID might require growing the backing tree, which requires memory allocation (which can sleep, cannot be done under a spinlock). But actually assigning the UID to a pointer must be atomic relative to other UID allocations (requires a lock).

**The constraint:** You cannot call `kmalloc(GFP_KERNEL)` while holding a spinlock because kmalloc may sleep waiting for memory. But you must hold a lock to prevent two callers from getting the same UID.

**The solution:** Split into two phases:
1. `idr_pre_get()` — allocates memory if needed, **no lock required**, can sleep.
2. `idr_get_new()` — assigns the UID, **must be called under lock**, never allocates.

**Consequence:** Callers loop: call `idr_pre_get()` outside lock, grab lock, call `idr_get_new()`, if `-EAGAIN`, drop lock and repeat. This is the only way to correctly use idr with spinlocks.

---

### 5.4 Why rbtree Doesn't Provide Generic Search/Insert

**Problem:** C has no templates or generics. A generic search requires a comparison callback (function pointer), which adds indirection overhead and prevents inlining.

**The design choice:** The Linux kernel developers decided that for performance-critical data structures, the best approach is to let each user implement their own search and insert, manually inlining the comparison. This lets the compiler optimize the comparison directly.

**Consequence:** Every rbtree user writes boilerplate search/insert. The helpers `rb_link_node()` and `rb_insert_color()` handle the mechanical parts (pointer wiring and rebalancing). The user only writes the traversal and comparison logic.

**Alternative:** A C++ template or a callback-based generic search (as seen in some BSDs). The trade-off is compile-time code generation vs. boilerplate.

---

### 5.5 Why Six Properties Make Red-Black Trees Semi-Balanced

**The mathematical guarantee:**
- Property 5: A red node cannot have a red child. So any path cannot have two consecutive red nodes.
- Property 6: All root-to-leaf paths have the same number of black nodes (the "black height").

The shortest possible root-to-leaf path consists entirely of black nodes (length = black height, call it `h`). The longest possible path alternates red and black (length = `2h`). Therefore, `max_depth <= 2 * min_depth`, which guarantees O(log n) operations.

**Why these specific properties?** They are relatively easy to restore after an insert or delete (using rotations and recoloring), without requiring a full tree rebuild.

---

## SECTION 6: DEEP DIVE BY MAJOR CONCEPT

### 6.1 Linked List (struct list_head)

#### A. What it is
A circular doubly linked list where the list plumbing (`struct list_head`) is embedded inside the user's data structure, not the other way around.

#### B. Why it exists
Code reuse, cache efficiency, type-agnostic generic implementation for the entire kernel.

#### C. Core Mechanism (Step-by-Step)

**Adding a node (list_add):**
```
Before: head <-> A <-> B <-> head (circular)
Call:   list_add(&new->list, &head)
After:  head <-> new <-> A <-> B <-> head
```
Implementation:
```c
static inline void __list_add(struct list_head *new,
                               struct list_head *prev,
                               struct list_head *next) {
    next->prev = new;
    new->next = next;
    new->prev = prev;
    prev->next = new;
}
```
Four pointer assignments — always O(1).

**Removing a node (list_del):**
```c
static inline void __list_del(struct list_head *prev, struct list_head *next) {
    next->prev = prev;
    prev->next = next;
}
```
Two pointer assignments — O(1).

**container_of mechanics:**
```c
#define container_of(ptr, type, member) ({
    const typeof(((type *)0)->member) *__mptr = (ptr);
    (type *)((char *)__mptr - offsetof(type, member));
})
```
Step by step:
1. `offsetof(type, member)` = compile-time byte offset of `member` within `type`
2. Cast `ptr` to `char *` for byte arithmetic
3. Subtract offset → address of the containing struct's start
4. Cast to `type *`

#### D. Important APIs

| API | Purpose | Params | Pitfall |
|-----|---------|--------|---------|
| `INIT_LIST_HEAD(ptr)` | Initialize list node | `struct list_head *` | Forgetting this leaves garbage pointers |
| `LIST_HEAD(name)` | Declare+init head | name (variable) | Static only; not for embedded fields |
| `list_add(new, head)` | Insert after head | two `list_head *` | Acts as stack push if head is tail |
| `list_add_tail(new, head)` | Insert before head | two `list_head *` | Acts as queue enqueue |
| `list_del(entry)` | Remove from list | `list_head *` | Does NOT free memory |
| `list_del_init(entry)` | Remove + reinitialize | `list_head *` | Use when struct may be reused |
| `list_empty(head)` | Test if empty | `list_head *` | Returns nonzero if empty (not zero!) |
| `list_for_each_entry(pos, head, member)` | Type-safe iteration | typed ptr, head, member name | Do NOT delete inside this loop |
| `list_for_each_entry_safe(pos, n, head, member)` | Safe iteration | pos, next tmp, head, member | n must be same type as pos; still needs lock for concurrent access |
| `list_entry(ptr, type, member)` | Recover containing struct | list_head *, type, member | Just a wrapper for container_of |

#### E. Source Code Orientation
- `include/linux/list.h` — all list APIs, macros, iteration macros
- `include/linux/types.h` — `struct list_head` definition (sometimes)
- Real usage example: `kernel/sched/core.c` (process lists), `fs/inotify.c`

#### F. Runtime Behavior
All manipulation operations are O(1). Traversal is O(n). The list is always circular — even a single-element list points to itself:
```
single->next = single;
single->prev = single;
```
The head sentinel node is a `list_head` that is not embedded in any data struct — it is the canonical "start" of the list. When the list is empty, head.next == head.prev == &head.

#### G. Debugging View
```bash
# In kernel debugger (crash/gdb with KGDB):
# Given address of a list_head, walk it:
list <address_of_list_head>

# Check if a list_head is properly initialized:
# next and prev should both be non-NULL and non-garbage
# For an empty list: next == prev == address_of_head
```
In a kernel crash dump, a corrupted `next` or `prev` pointer (pointing outside kernel address space) usually indicates a use-after-free on a list node.

#### H. Interview Lens
**Q:** Why does Linux embed `list_head` inside structs rather than having list nodes contain data pointers?
**A:** Multiple benefits: (1) a struct can participate in multiple lists by having multiple `list_head` members; (2) better cache locality since list metadata and data are co-located; (3) no extra allocation for the list node itself; (4) single generic implementation works for all types.

**Q:** How does `container_of` work?
**A:** It uses `offsetof()` to get the compile-time byte offset of the member within the struct, then subtracts that offset from the member's address to get the struct's base address.

#### I. Memory Hook
"**Node in struct, not struct in node**" — the kernel inverts the usual list pattern.

---

### 6.2 kfifo (Kernel FIFO Queue)

#### A. What it is
A circular, byte-oriented, fixed-size FIFO ring buffer. Two offsets (`in` and `out`) track where data was last written and from where it should next be read. When `in == out`, the queue is empty.

#### B. Why it exists
Producer/consumer patterns require FIFO semantics with efficient O(1) enqueue/dequeue. A ring buffer with power-of-two size achieves this without expensive modulo operations.

#### C. Core Mechanism
```
Buffer (8 bytes example):
[ 0 ][ 1 ][ 2 ][ 3 ][ 4 ][ 5 ][ 6 ][ 7 ]
  ^out                       ^in

kfifo_in(fifo, data, 3):
[ A ][ B ][ C ][ 3 ][ 4 ][ 5 ][ 6 ][ 7 ]
  ^out            ^in

kfifo_out(fifo, buf, 2):
[ A ][ B ][ C ][ 3 ][ 4 ][ 5 ][ 6 ][ 7 ]
            ^out    ^in
```
Wrapping is handled by: `index = offset & (size - 1)` (valid only when size is power of 2).

#### D. Important APIs

| API | Returns | Notes |
|-----|---------|-------|
| `kfifo_alloc(fifo, size, gfp)` | 0 or -errno | size must be power of 2 |
| `kfifo_init(fifo, buf, size)` | void | You own the buffer |
| `kfifo_in(fifo, from, len)` | bytes copied | May copy less than len |
| `kfifo_out(fifo, to, len)` | bytes copied | Data removed from queue |
| `kfifo_out_peek(fifo, to, len, offset)` | bytes read | Data NOT removed; out unchanged |
| `kfifo_len(fifo)` | bytes in queue | Confusingly named (not total size) |
| `kfifo_avail(fifo)` | free bytes | = size - len |
| `kfifo_size(fifo)` | total buffer size | |
| `kfifo_reset(fifo)` | void | Discards all data, resets offsets |
| `kfifo_free(fifo)` | void | Only if allocated with kfifo_alloc |

#### E. Source Code Orientation
- `kernel/kfifo.c` — implementation
- `include/linux/kfifo.h` — API declarations, inline helpers
- API changed significantly in kernel 2.6.33; verify header before using

#### F. Runtime Behavior
Single producer / single consumer: the power-of-two trick makes this naturally lock-free on architectures with coherent memory writes (a common pattern in interrupt handlers and softirqs). Multiple producers or consumers require external locking.

#### G. Debugging View
```bash
# kfifo doesn't have a direct /proc or debugfs entry by default
# In crash/kgdb, print the struct kfifo fields:
#   fifo.in  = write position
#   fifo.out = read position
#   fifo.size = buffer capacity
#   fifo.in - fifo.out = bytes available (note: offsets don't wrap; mask to get actual index)
```

#### H. Interview Lens
**Q:** Why must kfifo size be a power of two?
**A:** To replace expensive modulo with a fast bitwise AND for index wrapping: `offset & (size-1)`.

**Q:** What is the difference between kfifo_out and kfifo_out_peek?
**A:** `kfifo_out` consumes (removes) the data by advancing the out pointer. `kfifo_out_peek` reads without advancing the out pointer, so subsequent calls see the same data.

#### I. Memory Hook
"**Power of two = AND mask, not MOD**" — the fundamental performance trick.

---

### 6.3 idr (ID Radix Map)

#### A. What it is
A kernel-internal map from integer UIDs to pointers, backed by a radix-tree-like structure. It also generates the UIDs for you.

#### B. Why it exists
User space needs integer handles for kernel objects. The idr separates the UID allocation (which may require memory allocation, cannot hold locks) from the UID assignment (which is fast, runs under lock).

#### C. Core Mechanism

**Two-phase UID allocation:**
```
Phase 1 (no lock):
  idr_pre_get(&my_idr, GFP_KERNEL)
    → may call kmalloc, may sleep
    → pre-populates a free list of idr_layer nodes
    → returns 1 on success, 0 on failure

Phase 2 (under lock):
  idr_get_new(&my_idr, ptr, &id)
    → uses pre-allocated nodes only (no allocation)
    → assigns UID, stores ptr
    → returns 0 on success, -EAGAIN if more nodes needed

Pattern:
  do {
      if (!idr_pre_get(&idr, GFP_KERNEL))
          return -ENOSPC;
      ret = idr_get_new(&idr, ptr, &id);
  } while (ret == -EAGAIN);
```

#### D. Important APIs

| API | Returns | Pitfall |
|-----|---------|---------|
| `idr_init(idp)` | void | Must call before use |
| `idr_pre_get(idp, gfp)` | **1=success, 0=fail** | INVERTED return convention! |
| `idr_get_new(idp, ptr, &id)` | 0=success, -EAGAIN, -ENOSPC | Call under lock; loop on -EAGAIN |
| `idr_get_new_above(idp, ptr, min, &id)` | same | Use for monotonically increasing IDs |
| `idr_find(idp, id)` | ptr or NULL | NULL on both error AND if you stored NULL |
| `idr_remove(idp, id)` | void | No error return if id not found |
| `idr_remove_all(idp)` | void | Call before idr_destroy |
| `idr_destroy(idp)` | void | Only frees unused memory |

#### E. Source Code Orientation
- `lib/idr.c` — implementation
- `include/linux/idr.h` — API declarations
- Usage: `fs/notify/inotify/inotify_user.c`, `kernel/posix-timers.c`

#### F. Runtime Behavior
The backing radix tree grows as UIDs are allocated. The tree is effectively a trie keyed on the binary representation of the UID. Lookup is O(log n) in practice but bounded by the UID bit width (32 bits → at most 32 levels, making it effectively O(1) for practical purposes).

#### G. Debugging View
```bash
# idr structure can be inspected in crash:
# struct idr { struct idr_layer *top; ... }
# Walk the idr_layer tree to enumerate all live UIDs
```

#### H. Interview Lens
**Q:** Why is idr allocation split into two phases?
**A:** Memory allocation (Phase 1) may sleep and cannot be done under a spinlock. UID assignment (Phase 2) must be atomic with respect to other allocations, so it needs a lock but must never allocate.

**Q:** What is wrong with mapping a UID to NULL in idr?
**A:** `idr_find()` returns NULL both on "not found" and on "found, but value is NULL" — you cannot distinguish the two cases.

#### I. Memory Hook
"**Pre-get outside lock, get-new inside lock — loop on EAGAIN**"

---

### 6.4 Red-Black Tree (rbtree)

#### A. What it is
A self-balancing BST where each node has a color attribute (red or black) and six invariants ensure the tree stays semi-balanced (deepest leaf ≤ 2× shallowest leaf depth).

#### B. Why it exists
O(log n) search, insert, and delete with O(n) in-order traversal. Better worst-case than hash tables, supports ordered iteration, no hash function needed.

#### C. Core Mechanism

**Six Properties:**
```
1. Every node is Red or Black
2. Leaf (NULL sentinel) nodes are Black
3. Leaf nodes contain no data
4. Every non-leaf node has exactly two children
5. Red node → both children are Black (no red-red adjacency)
6. All paths from root to any leaf have equal black-node count (black height)
```

**Why these guarantee semi-balance:**
- Shortest path: all black nodes = black height `h`
- Longest path: alternating R-B-R-B = `2h` nodes
- Therefore: `max_depth ≤ 2 × min_depth` → O(log n) guaranteed

**Search pattern:**
```c
struct rb_node *n = root.rb_node;
while (n) {
    struct my_struct *data = rb_entry(n, struct my_struct, node);
    if (key < data->key)       n = n->rb_left;
    else if (key > data->key)  n = n->rb_right;
    else                       return data;
}
return NULL;
```

**Insert pattern:**
```c
struct rb_node **p = &root.rb_node;
struct rb_node *parent = NULL;
while (*p) {
    parent = *p;
    data = rb_entry(parent, struct my_struct, node);
    if (key < data->key)       p = &(*p)->rb_left;
    else if (key > data->key)  p = &(*p)->rb_right;
    else                       return;  /* duplicate */
}
rb_link_node(&new->node, parent, p);
rb_insert_color(&new->node, &root);
```

#### D. Important APIs

| API | Purpose |
|-----|---------|
| `RB_ROOT` | Initializer for `struct rb_root` |
| `rb_entry(ptr, type, member)` | Recover containing struct (like container_of) |
| `rb_link_node(node, parent, rb_link)` | Wire new node at found position |
| `rb_insert_color(node, root)` | Fix up colors/rotations after insert |
| `rb_erase(node, root)` | Remove node and rebalance |
| `rb_first(root)`, `rb_last(root)` | Leftmost/rightmost node |
| `rb_next(node)`, `rb_prev(node)` | In-order traversal |

#### E. Source Code Orientation
- `lib/rbtree.c` — implementation (rotations, recoloring)
- `include/linux/rbtree.h` — struct definitions, API
- Real usages:
  - `mm/rmap.c` — reverse mapping
  - `kernel/sched/fair.c` — CFS scheduler (`struct cfs_rq.tasks_timeline`)
  - `fs/ext4/extents.c` — ext4 extent tree

#### F. Runtime Behavior
- Insert: O(log n) traversal + O(log n) or O(1) amortized rebalancing
- Delete: O(log n)
- Search: O(log n)
- In-order traversal: O(n)
- The kernel does NOT provide a generic traversal macro (unlike list_for_each); users use `rb_first()` + `rb_next()` loop or write their own.

#### G. Debugging View
```bash
# In crash or gdb:
# Traverse the rbtree by following rb_left/rb_right
# rb_color(node) tells you if a node is red or black
# Verify black-height is consistent across all root-to-leaf paths
# A corrupted rbtree often manifests as an infinite loop or kernel BUG() in rb_insert_color
```

#### H. Interview Lens
**Q:** How does the CFS scheduler use an rbtree?
**A:** Each CPU's run queue maintains an rbtree keyed by `vruntime` (virtual runtime). The leftmost node (smallest vruntime = least-run task) is cached in `cfs_rq->rb_leftmost` for O(1) next-task selection.

**Q:** Why doesn't the kernel provide generic rbtree search/insert?
**A:** C lacks generics/templates. Function pointer callbacks add overhead and prevent inlining. Each user implements their own, manually inlining the comparison for maximum performance.

**Q:** What is the black-height guarantee and why does it matter?
**A:** All root-to-leaf paths have the same number of black nodes. Combined with the "no adjacent red nodes" rule, this bounds tree depth at 2×log₂(n+1), guaranteeing O(log n) operations.

#### I. Memory Hook
"**No two reds in a row; same black count to every leaf**"

---

### 6.5 Algorithmic Complexity

#### A. What it is
A notation system (Big-O / Big-Theta) for describing how an algorithm's resource usage grows as input size approaches infinity.

#### B. Common Complexities in Kernel Context

```
O(1)     — list_add(), list_del(), kfifo_in(), kfifo_out()
O(log n) — rbtree search/insert, idr_find()
O(n)     — list traversal, rbtree in-order traversal
O(n²)    — (avoid) naive duplicate detection on unsorted list
```

#### C. Big-O vs Big-Theta
- **Big-O**: upper bound (f(x) grows no faster than g(x) × constant)
- **Big-Theta**: tight bound (g(x) is both upper and lower bound for f(x))
- What people call "Big-O" in practice is usually Big-Theta (the least upper bound)

#### D. Practical Warning
O(1) does not mean "fast." An O(1) algorithm with a constant of 10^9 is slower than an O(n) algorithm for any n < 10^9. Always consider: (1) the constant factor, (2) the typical input size, (3) cache effects not captured by asymptotic notation.

---

## SECTION 7: INTERVIEW CHEAT SHEET

### Beginner Questions

**Q: What is a linked list and why does the kernel use circular doubly linked lists?**
30-second answer: A linked list stores elements with pointers to neighbors. Circular doubly linked lists allow O(1) insertion/deletion anywhere, forward and backward traversal, and no special-casing for end-of-list conditions because the last element points back to the head.

**Q: What is FIFO? How does the kernel implement it?**
30-second answer: First-In, First-Out — the first element enqueued is the first dequeued. The kernel uses `kfifo`, a circular ring buffer. It maintains an `in` (write) offset and `out` (read) offset. Buffer size must be a power of two for efficient modulo-free wrapping.

---

### Intermediate Questions

**Q: Explain `container_of`. How does it work internally?**
2-minute answer:
`container_of(ptr, type, member)` recovers a pointer to a `type` struct given a pointer `ptr` to a `member` field inside it. It works in three steps: (1) use `offsetof(type, member)` to get the compile-time byte offset of `member` within `type`; (2) cast `ptr` to `char *` for byte-level arithmetic; (3) subtract the offset to get the struct base address; (4) cast to `type *`. The kernel uses this pervasively because `struct list_head` is embedded inside data structs — every list traversal yields a `list_head *` which must be converted back to the containing struct.

**Follow-up trap:** "What happens if `ptr` is NULL?" → undefined behavior; the kernel assumes callers never pass NULL.

---

**Q: Why does idr allocation use two phases (idr_pre_get / idr_get_new)?**
2-minute answer:
Allocating a new UID may require growing the backing radix tree, which requires `kmalloc()`. `kmalloc(GFP_KERNEL)` can sleep, so it cannot be called while holding a spinlock. But the actual UID assignment must be atomic with respect to other allocations — it needs a lock. The split separates these concerns: `idr_pre_get()` does all memory allocation outside the lock; `idr_get_new()` does only the lock-protected assignment using pre-allocated memory. If `idr_get_new()` returns `-EAGAIN`, it means the pre-allocation was insufficient and the caller must loop back to `idr_pre_get()`.

**Trap:** `idr_pre_get()` returns 1 on success and 0 on failure — the **inverse** of almost all other kernel functions.

---

**Q: What are the six properties of a red-black tree?**
Answer:
1. All nodes are red or black
2. Leaf (NULL sentinel) nodes are black
3. Leaf nodes contain no data
4. All non-leaf nodes have two children
5. A red node's children are both black (no red-red adjacency)
6. All paths from root to any leaf contain the same number of black nodes (equal black height)

**Follow-up:** "How do these guarantee semi-balance?" → Properties 5+6 together mean the longest path (alternating R-B) is at most twice the shortest path (all-B). So max depth ≤ 2 × log₂(n), giving O(log n).

---

### Advanced Questions

**Q: The CFS scheduler uses an rbtree. Explain how and why.**
Answer:
CFS (Completely Fair Scheduler) maintains a per-CPU run queue (`struct cfs_rq`) containing an rbtree keyed by `vruntime` (virtual runtime — how much CPU time each task has used, normalized by priority). When the scheduler needs to pick the next task, it selects the task with the smallest `vruntime` (the "least-run" task). Since an rbtree is ordered, the leftmost node is always the minimum. CFS caches this in `cfs_rq->rb_leftmost` for O(1) task selection. When a task is enqueued or its vruntime changes, it is inserted/reinserted into the rbtree. This provides O(log n) enqueue/dequeue while keeping the "pick next" operation O(1).

---

**Q: What is the difference between list_for_each_entry and list_for_each_entry_safe? When is "safe" not enough?**
Answer:
`list_for_each_entry_safe(pos, n, head, member)` saves the `next` pointer in `n` before each iteration, so if `pos` is deleted from the list during the loop body, the iteration can still advance to `n`. The "unsafe" variant relies on `pos->next` remaining valid, which breaks if `pos` is freed.

"Safe" is still NOT enough when: (1) concurrent threads or interrupt handlers may delete arbitrary list entries (not just the current one); (2) the `next` entry saved in `n` may itself be deleted by concurrent code. In these cases, you must hold a lock covering the entire iteration, not just individual entries.

---

**Q: Explain the performance trade-off between a linked list, hash table, and red-black tree for storing 10,000 kernel objects that need both fast lookup and sorted iteration.**
Answer:
- Linked list: O(1) insert/delete, O(n) lookup, O(n) sorted iteration. With 10,000 objects, lookup is too slow for high-frequency access.
- Hash table: O(1) average lookup, O(1) insert/delete, but O(n) for sorted iteration (must sort the output). Worst-case lookup is O(n) on hash collision.
- Red-black tree: O(log n) lookup (~13 operations for 10,000 nodes), O(log n) insert/delete, O(n) in-order traversal already sorted. Best choice when both fast lookup AND sorted traversal are needed.

For 10,000 objects needing both fast lookup and sorted traversal: **rbtree** is the right choice. This is exactly why the page cache and CFS use it.

---

### Common Traps

| Trap | Correct Understanding |
|------|----------------------|
| Using `list_for_each_entry` while deleting | Use `list_for_each_entry_safe` |
| Thinking "safe" versions need no locking | They only protect against the loop body's own deletions; concurrent access still needs a lock |
| `idr_pre_get` returns 0 on success | WRONG: it returns **1** on success, **0** on failure |
| Not calling `rb_insert_color` after `rb_link_node` | Tree is structurally linked but coloring invariant is violated; subsequent operations may corrupt the tree |
| kfifo size not a power of two | `kfifo_alloc` / `kfifo_init` silently rounds up or behaves incorrectly |
| Calling `idr_destroy` without `idr_remove_all` | Memory leak: only unused/pre-allocated nodes are freed, live UID nodes remain allocated |
| Mapping NULL to idr | `idr_find` returns NULL for both error and "found NULL value" — indistinguishable |

---

## SECTION 8: KERNEL DEVELOPER NOTES

### A. Frequently Used APIs (with Locking/Sleepability Context)

| API | Can Sleep? | Locking Required? | Notes |
|-----|------------|-------------------|-------|
| `list_add()` / `list_del()` | No | Yes, if list is shared | Caller must hold appropriate lock |
| `list_for_each_entry_safe()` | No | Yes, for concurrent access | "Safe" only for loop-body deletions |
| `kfifo_in()` / `kfifo_out()` | No | Single producer/consumer: lock-free | Multi-producer or multi-consumer needs lock |
| `kfifo_alloc()` | Yes (GFP_KERNEL) | No (on alloc) | Do not call under spinlock with GFP_KERNEL |
| `idr_pre_get()` | Yes (if GFP_KERNEL) | No | Call outside lock |
| `idr_get_new()` | No | Yes | Call under lock; loops on -EAGAIN |
| `idr_find()` | No | Yes (read lock sufficient) | RCU-safe variants exist in newer kernels |
| `rb_insert_color()` | No | Yes | Call under the tree's lock |
| `rb_erase()` | No | Yes | Call under the tree's lock |

### B. Important Structs/Fields

```c
/* Linked list node - embedded in data structs */
struct list_head {
    struct list_head *next, *prev;
};

/* kfifo queue object */
struct kfifo {
    unsigned char *buffer;   /* byte buffer */
    unsigned int  size;      /* buffer size (power of 2) */
    unsigned int  in;        /* write offset (never wraps) */
    unsigned int  out;       /* read offset (never wraps) */
};
/* Note: in & out are absolute counters; actual index = offset & (size-1) */

/* idr map object */
struct idr {
    struct idr_layer *top;   /* root of backing radix tree */
    struct idr_layer *id_free; /* free list for pre-allocated nodes */
    int               layers; /* tree height */
    int               id_free_cnt; /* count of free nodes */
    spinlock_t        lock;
};

/* Red-black tree root */
struct rb_root {
    struct rb_node *rb_node;  /* root node; NULL for empty tree */
};

/* Red-black tree node - embedded in data structs */
struct rb_node {
    unsigned long  __rb_parent_color;  /* parent ptr + color (lowest bit) */
    struct rb_node *rb_right;
    struct rb_node *rb_left;
};
```

### C. Important Source Files

| File | Content |
|------|---------|
| `include/linux/list.h` | All linked list APIs, macros, iteration macros |
| `include/linux/kfifo.h` | kfifo API, inline helpers |
| `kernel/kfifo.c` | kfifo implementation |
| `include/linux/idr.h` | idr API |
| `lib/idr.c` | idr implementation |
| `include/linux/rbtree.h` | rb_root, rb_node structs, rb_entry macro |
| `lib/rbtree.c` | rbtree rotation and recoloring logic |
| `include/linux/types.h` | struct list_head definition |

### D. Relevant Kernel Directories

```
include/linux/    — all data structure headers
lib/              — generic data structure implementations (rbtree.c, idr.c)
kernel/           — kfifo.c, other core implementations
```

### E. Debugging Commands/Tools

```bash
# List all kernel modules (uses list internally):
cat /proc/modules

# View kernel symbols (useful for locating data structure instances):
cat /proc/kallsyms | grep <symbol>

# In crash utility (post-mortem analysis):
list -H <list_head address> -s <struct_name>.<field_name>
struct list_head <address>

# With KGDB:
p *((struct my_struct *)( (char*)&<list_head_addr> - offsetof(struct my_struct, list) ))

# Check rbtree integrity (if you have debug builds):
# CONFIG_DEBUG_LIST enables list_head corruption detection
# CONFIG_DEBUG_BUGVERBOSE helps trace list corruption BUG()s

# ftrace can trace list manipulation functions if CONFIG_FUNCTION_TRACER is enabled
echo list_add > /sys/kernel/debug/tracing/set_ftrace_filter
echo function > /sys/kernel/debug/tracing/current_tracer
```

### F. Common Mistakes Engineers Make

1. **Using `list_for_each_entry` while deleting entries** → use `_safe` variant
2. **Forgetting `INIT_LIST_HEAD()`** on dynamically allocated structs → corrupted list on first operation
3. **Mixing up `list_add` (stack) and `list_add_tail` (queue)** semantics
4. **Not calling `rb_insert_color()` after `rb_link_node()`** → silently broken tree
5. **Ignoring `idr_pre_get()` return value or misreading it** (`1=success, 0=fail` is inverted)
6. **Calling `kfifo_free()` on a kfifo initialized with `kfifo_init()`** → double-free of user buffer
7. **Non-power-of-two size for kfifo** → incorrect masking, data corruption
8. **Thinking "safe" list iteration is concurrency-safe** → still need proper locks for concurrent access
9. **Calling `idr_destroy()` without `idr_remove_all()` first** → memory leak
10. **Not using `container_of`/`list_entry` and instead doing manual pointer arithmetic** → non-portable, fragile

---

## SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

### The 20% That Gives 80% Understanding

```
┌──────────────────────────────────────────────────────────────────────┐
│  1. list_head is EMBEDDED in structs. Use container_of to get back.  │
│  2. All list manipulation is O(1). All traversal is O(n).            │
│  3. Use list_for_each_entry_safe() when deleting inside a loop.      │
│  4. kfifo size MUST be power of 2 (bitwise AND masking).             │
│  5. idr_pre_get() returns 1 on success (inverted!); call outside lock│
│     idr_get_new() returns 0 on success; call inside lock; loop -EAGAIN│
│  6. Red-black tree: no adjacent reds + equal black-height = O(log n) │
│  7. rbtree has NO generic search/insert — implement your own.        │
│  8. After rb_link_node(), ALWAYS call rb_insert_color().             │
│  9. Never map NULL to idr (idr_find returns NULL for both hit+miss). │
│ 10. "Safe" iteration != concurrent safety; still need locks.         │
└──────────────────────────────────────────────────────────────────────┘
```

### Must Memorize Exactly

- `struct list_head { struct list_head *next, *prev; };`
- `container_of(ptr, type, member)` — subtract `offsetof(type,member)` from `ptr`
- `list_entry(ptr, type, member)` — wrapper around `container_of`
- `LIST_HEAD(name)` — declare+init; `INIT_LIST_HEAD(ptr)` — runtime init
- `list_for_each_entry(pos, head, member)` — normal iteration
- `list_for_each_entry_safe(pos, n, head, member)` — deletion-safe
- `idr_pre_get()` returns **1** on success (not 0!)
- rbtree insert: `rb_link_node()` then `rb_insert_color()` — two calls always

### Conceptual Understanding Only (Don't Memorize Exact Signatures)

- The six red-black tree properties (understand the reasoning, not verbatim)
- Why kfifo offsets never wrap (they're unsigned ints; the masking happens only when computing the actual buffer index)
- The performance argument for embedded vs. pointer-in-node list design
- Big-O vs Big-Theta distinction

### Easy-to-Confuse Items

| Item A | Item B | Difference |
|--------|--------|------------|
| `list_add()` | `list_add_tail()` | add: insert after head (stack); add_tail: insert before head (queue) |
| `list_for_each_entry` | `list_for_each_entry_safe` | safe version has extra `n` (next) parameter; safe for loop-body deletion |
| `kfifo_len()` | `kfifo_size()` | len = bytes currently queued; size = total buffer capacity |
| `kfifo_out()` | `kfifo_out_peek()` | out: consumes data; peek: reads without consuming |
| `idr_pre_get()` 0/1 | `idr_get_new()` 0/-err | pre_get: 1=success; get_new: 0=success |
| `rb_link_node()` | `rb_insert_color()` | link: wire pointers; color: rebalance — BOTH needed for insert |
| `list_del()` | `list_del_init()` | del: unlinks only; del_init: unlinks AND reinitializes list_head |

### 10-Minute Pre-Interview Revision

1. Draw a circular doubly linked list with 3 nodes. Show what `list_add()` does.
2. Trace `container_of(ptr, struct fox, list)` — what arithmetic happens?
3. Write the `list_for_each_entry_safe` loop pattern from memory.
4. State the idr two-phase pattern: `do { pre_get; get_new; } while (-EAGAIN)`.
5. Recite the 5 most important red-black tree properties (omit property 3 if short on time).
6. Draw a kfifo with in=5, out=2, size=8. How many bytes are available?

---

## SECTION 10: SPACED-REPETITION FLASHCARDS

### Beginner

**Q:** What is `struct list_head` and where is it defined?
**A:** A struct containing only `next` and `prev` pointers to other `list_head` nodes. Defined in `<linux/list.h>`. It is embedded inside user structs to make them part of a circular doubly linked list.

---

**Q:** How do you initialize a `list_head` at runtime?
**A:** `INIT_LIST_HEAD(&myptr->list);` — sets both `next` and `prev` to point to `&myptr->list` itself (empty circular list).

---

**Q:** What does `list_del()` do to memory?
**A:** It only adjusts the `prev->next` and `next->prev` pointers to bypass the deleted node. It does NOT free any memory. The caller is responsible for freeing the node and its containing struct.

---

**Q:** What is FIFO and which kernel data structure implements it?
**A:** First-In, First-Out ordering. The `kfifo` structure (in `kernel/kfifo.c`, declared in `<linux/kfifo.h>`) implements a FIFO queue in the Linux kernel.

---

**Q:** What constraint must kfifo's size satisfy?
**A:** The size must be a power of two. This allows the use of bitwise AND (`offset & (size-1)`) for fast index wrapping instead of modulo division.

---

**Q:** What does `idr_init()` do?
**A:** Initializes an `idr` structure, preparing it for use. Must be called before any other idr operations.

---

**Q:** What is a binary search tree (BST)?
**A:** A binary tree where each node's left subtree contains only values less than the node's value, and the right subtree contains only values greater. Enables O(log n) search in a balanced tree.

---

**Q:** What does O(1) mean?
**A:** Constant time — the operation takes the same amount of time regardless of the input size. All Linux linked list add/delete operations are O(1).

---

### Intermediate

**Q:** Explain `container_of(ptr, type, member)` in one sentence.
**A:** It subtracts the compile-time offset of `member` within `type` from `ptr` to compute and return a pointer to the enclosing `type` struct.

---

**Q:** What is `list_entry()` and how does it relate to `container_of()`?
**A:** `list_entry(ptr, type, member)` is a simple macro wrapper around `container_of(ptr, type, member)`. They are functionally identical.

---

**Q:** When should you use `list_for_each_entry_safe()` instead of `list_for_each_entry()`?
**A:** When you may delete the current entry (`pos`) from the list inside the loop body. The safe version saves `pos->next` before each iteration so deletion of `pos` doesn't break the loop's ability to advance.

---

**Q:** Why does `list_add()` implement stack behavior, while `list_add_tail()` implements queue behavior?
**A:** `list_add()` inserts after the head (LIFO: last added is first encountered when iterating from head). `list_add_tail()` inserts before the head (FIFO: first added is first encountered when iterating from head).

---

**Q:** What is the two-phase pattern for allocating a new UID with idr?
**A:**
```c
do {
    if (!idr_pre_get(&my_idr, GFP_KERNEL))
        return -ENOSPC;
    ret = idr_get_new(&my_idr, ptr, &id);
} while (ret == -EAGAIN);
```
`idr_pre_get()` allocates memory (outside lock), `idr_get_new()` assigns the UID (inside lock).

---

**Q:** What does `idr_pre_get()` return on success vs. failure?
**A:** Returns **1** on success, **0** on failure. This is inverted compared to nearly all other kernel functions.

---

**Q:** What are the two calls needed to insert a node into an rbtree after finding the insertion point?
**A:** `rb_link_node(new_node, parent, link_ptr)` to wire the new node's pointers, then `rb_insert_color(new_node, root)` to restore the red-black coloring invariant.

---

**Q:** Why does the rbtree implementation not provide a generic search or insert function?
**A:** C lacks generics/templates. Providing a generic search via a function pointer callback would prevent inlining and add overhead. The kernel developers chose to have each user implement their own comparison logic, manually inlining it for maximum performance.

---

**Q:** What does `kfifo_out_peek()` do differently from `kfifo_out()`?
**A:** `kfifo_out_peek()` copies data from the queue to the caller's buffer without advancing the `out` pointer, so the data remains in the queue and can be read again. `kfifo_out()` advances the `out` pointer, consuming the data.

---

### Advanced

**Q:** Explain why properties 5 and 6 together guarantee a red-black tree is semi-balanced.
**A:** Property 6 ensures all root-to-leaf paths have the same number of black nodes (black height `h`). The shortest path has only black nodes (length = `h`). Property 5 prevents two consecutive red nodes, so the longest path must alternate red and black (length ≤ `2h`). Therefore max depth ≤ 2 × min depth, bounding tree height at 2×log₂(n), giving O(log n) operations.

---

**Q:** The CFS scheduler uses an rbtree. What is the key? What operation is O(1) and why?
**A:** The key is `vruntime` (virtual runtime, CPU time normalized by priority). Task selection ("pick next to run") is O(1) because CFS caches the leftmost node (minimum vruntime = least-run task) in `cfs_rq->rb_leftmost`. Enqueue/dequeue are O(log n).

---

**Q:** You're iterating a list with `list_for_each_entry_safe()`. Another CPU deletes the entry currently held in the "next" pointer `n`. What happens?
**A:** Undefined behavior / use-after-free. The "safe" variants only protect against deletion of the *current* entry (`pos`) within the loop body on the same thread. Concurrent deletions on other CPUs require a lock protecting the entire list for the duration of the iteration.

---

**Q:** What is wrong with this code? `if (!idr_pre_get(&my_idr, GFP_KERNEL)) { /* handle success */ }`
**A:** `idr_pre_get()` returns **1** on success and **0** on failure — the inverse of the normal kernel convention. The `!` operator inverts this, so the condition is true on *failure*, not success. The comment should say "handle failure."

---

**Q:** A kfifo has `in=2147483653`, `out=2147483645`, `size=16`. How many bytes are available to read, and what is the actual read index into the buffer?
**A:** Bytes available = `in - out = 8`. Read index = `out & (size-1) = 2147483645 & 15`. Since 2147483645 mod 16 = 13 (2147483645 = 134217727×16 + 13), read index = 13. The offsets are designed never to wrap (they are large unsigned ints that overflow past 2^32), and the actual buffer index is always extracted via masking.

---

### Scenario-Based

**Q:** You're writing a kernel module that maps inotify-style watch descriptors (integers) to per-watch data structures. Which kernel data structure do you use and why?
**A:** Use `idr`. It is specifically designed for mapping integer UIDs to kernel pointers. It allocates the UID for you, handles the backing radix tree, and provides the two-phase allocation pattern for lock-safe use. Using a plain linked list would give O(n) lookup. Using an rbtree would require managing integer key ordering yourself.

---

**Q:** You need to remove all entries from a linked list and free their containing structs. Write the correct loop pattern.
**A:**
```c
struct my_struct *entry, *tmp;
list_for_each_entry_safe(entry, tmp, &my_list, list) {
    list_del(&entry->list);
    kfree(entry);
}
```
Must use `_safe` because `entry` is freed inside the loop.

---

**Q:** You're implementing a new kernel subsystem that needs to store up to 100,000 objects, searched frequently by a 64-bit key. What data structure do you choose?
**A:** An rbtree (red-black tree). With 100,000 entries, O(log n) ≈ 17 comparisons per lookup, which is acceptable. Linked list search would be O(n) = up to 100,000 comparisons. A hash table would offer O(1) average but: (1) requires a good hash function; (2) has O(n) worst case; (3) doesn't support ordered iteration. If sorted traversal is also needed, rbtree is clearly superior.

---

**Q:** An interrupt handler produces data 100,000 times per second; a kernel thread consumes it. What synchronization is needed with kfifo?
**A:** With a single producer (interrupt handler) and single consumer (kernel thread), `kfifo_in()` and `kfifo_out()` are naturally lock-free on architectures where memory writes are coherent — no explicit lock is needed. If there are multiple producers or multiple consumers, a spinlock or mutex around the respective operation is required.

---

## SECTION 11: KNOWLEDGE GRAPH

### Backward Dependencies (What This Chapter Depends On)
```
Chapter 6 requires understanding of:
├── C pointers and pointer arithmetic           (prerequisite)
├── C struct layout and ABI (offsetof)          (prerequisite)
├── kmalloc / GFP flags (memory allocation)    (Chapter 12)
│   └── Needed for: kfifo_alloc, idr_pre_get
├── Spinlocks / mutexes                         (Chapters 9, 10)
│   └── Needed for: safe list traversal, idr_get_new
└── Basic data structure theory (CS101)         (prerequisite)
```

### Forward Dependencies (What Uses This Chapter's Content)
```
Chapter 6 feeds into:
├── Process Management (Chapter 3)
│   └── struct task_struct uses list_head for process lists
├── Scheduler (CFS)
│   └── Per-CPU run queue uses rb_root keyed by vruntime
├── Virtual Filesystem (VFS)
│   └── Inode lists, dentry caches use list_head
│   └── inotify uses idr for watch descriptors
├── Memory Management (Chapter 12)
│   └── Page cache uses rbtree for offset→page mapping
│   └── Reverse mapping uses rbtree
├── Networking
│   └── Socket buffers (sk_buff) use list_head
│   └── Route cache uses rbtree / hash tables
├── Device Drivers
│   └── Driver registration lists use list_head
├── Timers
│   └── High-resolution timers use rbtree keyed by expiry time
└── Every kernel subsystem (list_head is ubiquitous)
```

### Cross-Subsystem Interactions
```
list_head  ←→  task_struct   (process list, sibling list, children list)
list_head  ←→  sk_buff       (network packet queues)
list_head  ←→  inode         (inotify_watches list)
idr        ←→  inotify       (watch descriptor → inotify_watch)
idr        ←→  POSIX timers  (timer ID → k_itimer)
rbtree     ←→  CFS scheduler (vruntime → sched_entity)
rbtree     ←→  page cache    (file offset → page)
rbtree     ←→  hrtimer       (expiry → hrtimer)
rbtree     ←→  ext4 extents  (logical block → extent)
kfifo      ←→  serial drivers (byte streams)
kfifo      ←→  audio drivers  (PCM ring buffers)
```

### Important Chains
```
Producer/Consumer Chain:
  IRQ Handler → kfifo_in() → [kfifo buffer] → kfifo_out() → kernel thread

Process Lookup Chain:
  PID → idr → task_struct → task_struct.tasks (list_head) → next task_struct

CFS Task Selection Chain:
  cfs_rq.rb_leftmost → rb_node → rb_entry() → sched_entity → task_struct

Page Cache Lookup Chain:
  (inode, offset) → inode.i_rb_page_cache (rb_root) → rb_search → page struct

Inotify Watch Lookup Chain:
  inode.inotify_watches (list_head) → list_for_each_entry → inotify_watch → ih
```

### Where This Chapter Sits in the Kernel Big Picture
```
┌─────────────────────────────────────────────────────────────────┐
│                     LINUX KERNEL                                │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              HIGH-LEVEL SUBSYSTEMS                        │  │
│  │  Scheduler │ VFS │ Networking │ Memory Mgmt │ Drivers     │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                          │ use                                   │
│  ┌───────────────────────▼───────────────────────────────────┐  │
│  │         CHAPTER 6: KERNEL DATA STRUCTURES                 │  │
│  │                                                            │  │
│  │   list_head   kfifo   idr   rbtree   (+ radix tree, etc.) │  │
│  └───────────────────────┬───────────────────────────────────┘  │
│                          │ built on                              │
│  ┌───────────────────────▼───────────────────────────────────┐  │
│  │      LOWER PRIMITIVES                                      │  │
│  │  Memory Alloc (kmalloc) │ Locking (spinlock, mutex)        │  │
│  │  Compiler (offsetof, typeof) │ CPU memory model            │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## SECTION 12: FINAL RETENTION FRAMEWORK

### 5-Minute Review
1. Look at the Memory Map (Section 3) — trace the tree with your finger.
2. Read the "Must Memorize Exactly" block in Section 9.
3. Check the "Easy-to-Confuse" table in Section 9.
4. Recall: `container_of` formula, `idr_pre_get` return convention, `rb_insert_color` requirement.

### 30-Minute Review
1. Re-read Section 6 (Deep Dive) for `list_head` and `rbtree` — focus on sections C (mechanism) and H (interview lens).
2. Work through the Intermediate flashcards in Section 10 without looking at answers first.
3. Draw from memory: a circular doubly linked list with 3 nodes. Mark head, next, prev.
4. Write the idr two-phase loop from memory.
5. State the 6 red-black tree properties without looking.

### 2-Hour Deep Review
1. Read the full First-Principles section (Section 5) for all four data structures.
2. Attempt all Advanced and Scenario-Based flashcards in Section 10.
3. Read the Interview Cheat Sheet (Section 7) Advanced Questions section and practice 2-minute answers aloud.
4. Review the Knowledge Graph (Section 11) and trace three complete subsystem chains from memory.
5. Revisit Section 8F (Common Mistakes) and for each, identify the correct pattern.
6. Source Code Exploration (see below).

### Source Code Exploration Tasks (Specific and Practical)

**Task 1 — list_head mechanics:**
```bash
grep -n "struct list_head" include/linux/sched.h | head -20
# Find where task_struct uses list_head
# Identify: tasks, sibling, children, ptraced — understand what each list contains
```

**Task 2 — container_of in action:**
```bash
grep -n "list_entry\|container_of" kernel/sched/core.c | head -20
# Pick one instance, trace it manually:
# What type does it recover? What member is it using?
```

**Task 3 — CFS rbtree:**
```bash
grep -n "rb_root\|rb_leftmost\|__enqueue_entity\|__dequeue_entity" kernel/sched/fair.c | head -30
# Read __enqueue_entity() — see how rb_link_node + rb_insert_color are used
# Read pick_next_task_fair() — see how rb_leftmost gives O(1) next task
```

**Task 4 — idr real usage:**
```bash
grep -n "idr_get_new\|idr_pre_get\|idr_find\|idr_remove" fs/notify/inotify/inotify_user.c
# Read the watch descriptor allocation code
# Verify the two-phase loop pattern
```

**Task 5 — kfifo in a driver:**
```bash
grep -rn "kfifo_in\|kfifo_out" drivers/tty/ | head -10
# Pick one driver, read its kfifo usage
# Identify: where is kfifo_alloc called? Who is the producer? Who is the consumer?
# Is locking present? Why or why not?
```

**Task 6 — rbtree header:**
```bash
cat include/linux/rbtree.h
# Understand rb_node.__rb_parent_color: the lowest bit stores the color
# This is a classic bit-packing optimization in the kernel
# The pointer itself stores both the parent pointer AND the color in a single word
```

**Task 7 — list.h comprehensively:**
```bash
cat include/linux/list.h
# Count how many list_for_each variants exist
# Find list_for_each_entry_continue() and list_for_each_entry_from() — understand when they're used
# Find hlist_head and hlist_node — understand why there's a separate hash-table list variant
```

---

## SECTION 13: WHAT I MUST REMEMBER FOREVER

### Most Important Concepts

1. **The kernel inverts the usual list design**: data structs embed `list_head`, not the other way. `container_of()` recovers the struct from the embedded node.

2. **`list_for_each_entry_safe()` is not concurrency-safe** — it only protects against the loop body's own deletions. Real concurrent access still needs a lock.

3. **kfifo size must be a power of two** because the implementation uses `offset & (size-1)` for O(1) index wrapping. This is a hard constraint, not a suggestion.

4. **idr has inverted return convention**: `idr_pre_get()` returns 1 on success (not 0). Every other kernel function returns 0 on success.

5. **rbtree requires TWO calls for insert**: `rb_link_node()` (wire the pointer) and `rb_insert_color()` (restore coloring invariant). Omitting the second silently corrupts the tree.

6. **idr two-phase allocation exists because** you cannot call `kmalloc` under a spinlock. Phase 1 allocates outside the lock; Phase 2 assigns under the lock.

### Most Interview-Relevant Facts

- `container_of` formula: subtract `offsetof(type, member)` from the member pointer
- Red-black tree properties 5 and 6 are why depth ≤ 2×log n
- CFS uses rbtree keyed by vruntime; leftmost node is cached for O(1) task selection
- `list_add()` = after head (stack), `list_add_tail()` = before head (queue)
- All linked list add/delete operations are O(1); traversal is O(n)
- rbtree: O(log n) search/insert/delete; O(n) in-order traversal (and it IS sorted)
- When to use what: iterate everything → list; producer/consumer fixed buffer → kfifo; UID→pointer → idr; fast lookup + sorted → rbtree

### Common Conceptual Traps

| Trap | Reality |
|------|---------|
| "list_for_each_entry_safe is thread-safe" | It is NOT. You still need a lock for concurrent access from other threads/CPUs. |
| "idr_pre_get() returns 0 on success like every other function" | It returns 1 on success, 0 on failure. Memorize the exception. |
| "I can skip rb_insert_color() if I don't care about balance" | You cannot. An uncolored tree violates invariants; subsequent operations will produce incorrect results or crash. |
| "kfifo_len() gives total buffer capacity" | kfifo_len() = bytes currently queued. kfifo_size() = total capacity. |
| "list_del() frees the node" | It only adjusts pointers. Memory management is always the caller's responsibility. |
| "Big-O lower is always better" | Not always — a constant factor matters. An O(1) operation taking 10ms may be worse than O(n) for small n. |

### One-Liner Mental Hooks

```
list_head:    "Node in struct, not struct in node"
container_of: "Subtract offset, recover struct"
list_safe:    "Safe from self, not safe from others"
kfifo:        "Power of two = AND mask, not MOD"
idr:          "Pre-get outside lock (returns 1!), get-new inside lock"
rbtree:       "Link then color — always both"
rbtree props: "No adjacent reds, equal black paths"
Big-O:        "How bad can it get as n → infinity"
Data choice:  "Iterate=list, FIFO=kfifo, UID→ptr=idr, fast+sorted=rbtree"
```

---

*Notes generated from: "Linux Kernel Development" Chapter 6 — Kernel Data Structures*
*Covers: linked lists (list_head), kfifo queues, idr maps, red-black trees (rbtree), algorithmic complexity*
*Primary header: `<linux/list.h>`, `<linux/kfifo.h>`, `<linux/idr.h>`, `<linux/rbtree.h>`*
*Primary source: `kernel/kfifo.c`, `lib/idr.c`, `lib/rbtree.c`*
