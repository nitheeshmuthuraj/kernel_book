# Chapter 13: The Virtual Filesystem — Complete Study Artifact

---

## SECTION 1: CHAPTER SNAPSHOT

```
+------------------------------+---------------------------------------------------+
| Chapter Name                 | The Virtual Filesystem (VFS)                      |
+------------------------------+---------------------------------------------------+
| Primary Subsystem / Theme    | VFS abstraction layer; filesystem interface design |
+------------------------------+---------------------------------------------------+
| Why This Chapter Matters     | The VFS is the architectural foundation for ALL   |
|                              | filesystem activity in Linux. Every open(), read(),|
|                              | write(), close() call goes through VFS objects.   |
|                              | Understanding VFS is mandatory for filesystem      |
|                              | development, device drivers, and kernel internals. |
+------------------------------+---------------------------------------------------+
| Top 10 Kernel Terms          | 1. superblock                                     |
|                              | 2. inode                                          |
|                              | 3. dentry (directory entry)                       |
|                              | 4. file object                                    |
|                              | 5. dcache (dentry cache)                          |
|                              | 6. file_system_type                               |
|                              | 7. vfsmount                                       |
|                              | 8. inode_operations / file_operations             |
|                              | 9. namespace (mnt_namespace)                      |
|                              | 10. files_struct / fs_struct                      |
+------------------------------+---------------------------------------------------+
| Top APIs / Structs / Files   | struct super_block        <linux/fs.h>            |
|                              | struct inode              <linux/fs.h>            |
|                              | struct dentry             <linux/dcache.h>        |
|                              | struct file               <linux/fs.h>            |
|                              | struct file_system_type   <linux/fs.h>            |
|                              | struct vfsmount           <linux/mount.h>         |
|                              | struct files_struct       <linux/fdtable.h>       |
|                              | struct fs_struct          <linux/fs_struct.h>     |
|                              | struct mnt_namespace      <linux/mnt_namespace.h>|
|                              | alloc_super()             fs/super.c             |
|                              | d_lookup()                fs/dcache.c            |
+------------------------------+---------------------------------------------------+
| Prerequisites                | - Process descriptor (task_struct)                |
|                              | - Slab allocator (chapter 12)                     |
|                              | - Basic Unix filesystem concepts                  |
|                              | - Locking primitives (spinlocks, semaphores, RCU) |
|                              | - Reference counting (atomic_t, kref)             |
+------------------------------+---------------------------------------------------+
| Most Interview-Relevant      | 1. Four primary VFS objects and their roles       |
| Topics                       | 2. dentry vs inode distinction                    |
|                              | 3. dcache purpose, states, and eviction policy    |
|                              | 4. How write() flows from userspace to media      |
|                              | 5. file_system_type vs vfsmount                  |
|                              | 6. Per-process VFS structures and CLONE flags     |
|                              | 7. Negative dentries and why they are cached      |
|                              | 8. ioctl vs unlocked_ioctl vs compat_ioctl        |
|                              | 9. How non-Unix FSes emulate VFS abstractions     |
|                              | 10. Namespace isolation (CLONE_NEWNS)             |
+------------------------------+---------------------------------------------------+
```

---

## SECTION 2: CHAPTER SUMMARY

### 2.1 What Is the VFS?

**What is it?**
The Virtual Filesystem (VFS), also called the Virtual File Switch, is the kernel subsystem that implements a unified file and filesystem interface for user-space programs. It sits between user-space system calls and concrete filesystem implementations.

**Why does it exist?**
Without VFS, every program would need filesystem-specific code. With VFS, a single `cp(1)` can copy data from an ext3-formatted hard disk to an ext2-formatted USB drive using identical system calls — the VFS translates those calls to filesystem-specific operations transparently.

**Where is it used?**
Every file-related system call (`open`, `read`, `write`, `close`, `stat`, `link`, `rename`, etc.) passes through VFS before reaching the concrete filesystem.

**What breaks if misunderstood?**
- Implementing a new filesystem without properly filling in VFS operation tables causes kernel panics or silent data corruption.
- Confusing the inode (metadata, permanent) with the file object (process-view, transient) leads to wrong assumptions about reference counting, locking, and lifetime.

**Interview relevance:** "How does write() get from user-space to disk?" — describes the entire VFS dispatch chain.

---

### 2.2 Filesystem Abstraction Layer

**What is it?**
An abstraction layer that presents a uniform programming model to the kernel regardless of the underlying filesystem type (ext4, FAT, NTFS, proc, nfs, tmpfs, etc.).

**Why does it exist?**
Different filesystems have radically different on-disk formats, yet user programs must not know or care which one they are using. The abstraction layer defines common interfaces (structs with function pointers) that every filesystem must implement.

**What breaks if misunderstood?**
Non-Unix filesystems like FAT have no real inode concept. They must fabricate inode objects in memory at mount/access time. If a driver omits this, inode operations will dereference null or stale pointers.

**Interview relevance:** "How does Linux support FAT which has no inodes?" — answered here.

---

### 2.3 Unix Filesystem Concepts

**What are they?**
Four core abstractions that Linux VFS is designed around:
1. **File** — ordered byte stream, identified by name.
2. **Directory entry (dentry)** — one path component; directories are files containing dentry references.
3. **Inode** — metadata store for a file (permissions, size, timestamps, pointers to data blocks). Separate from file data.
4. **Superblock** — filesystem-level metadata (block size, magic number, mount flags, inode tables, etc.).

**Why do they exist?**
Separating metadata (inode) from data and from naming (dentry) allows hard links (multiple names for one inode), efficient metadata queries without reading file data, and clean lifecycle management.

**What breaks if misunderstood?**
- Hard links: two dentries, one inode, one `i_nlink` counter. Deleting one dentry does NOT delete the inode until `i_nlink` hits zero.
- Treating dentry as directory: a dentry is ANY path component including regular files.

**Interview relevance:** "What is an inode?" "What is the difference between a hard link and a soft link at the kernel level?"

---

### 2.4 The Four Primary VFS Objects

| Object     | Struct             | Scope                        | On-disk equivalent?          |
|------------|--------------------|------------------------------|------------------------------|
| superblock | `struct super_block` | Mounted filesystem instance  | Yes (or constructed in RAM)  |
| inode      | `struct inode`     | Individual file/directory    | Yes (or constructed in RAM)  |
| dentry     | `struct dentry`    | Single path component        | No — pure in-memory object   |
| file       | `struct file`      | Open-file view per process   | No — pure in-memory object   |

Each object carries an operations table (function pointer struct) that the filesystem fills in.

---

### 2.5 Superblock Object

**What is it?**
Represents a mounted filesystem. Contains the filesystem's global metadata and the `super_operations` dispatch table.

**Important fields:** `s_list`, `s_dev`, `s_blocksize`, `s_maxbytes`, `s_type`, `s_op`, `s_flags`, `s_magic`, `s_root`, `s_inodes`, `s_dirty`, `s_bdev`.

**Key operations:** `alloc_inode`, `destroy_inode`, `dirty_inode`, `write_inode`, `drop_inode`, `delete_inode`, `put_super`, `write_super`, `sync_fs`, `statfs`, `remount_fs`, `umount_begin`.

**Lifecycle:** Created by `alloc_super()` in `fs/super.c` when a filesystem is mounted. Freed on unmount.

---

### 2.6 Inode Object

**What is it?**
Represents all metadata for a specific file or directory. Constructed in memory when a file is first accessed.

**Important fields:** `i_ino` (inode number), `i_count` (reference count), `i_nlink` (hard link count), `i_uid/i_gid`, `i_size`, `i_atime/i_mtime/i_ctime`, `i_mode`, `i_op`, `i_fop`, `i_sb`, `i_mapping`, `i_pipe/i_bdev/i_cdev` (union).

**Key operations:** `create`, `lookup`, `link`, `unlink`, `symlink`, `mkdir`, `rmdir`, `mknod`, `rename`, `readlink`, `follow_link`, `truncate`, `permission`, `setattr`, `getattr`, `setxattr/getxattr/listxattr/removexattr`.

**Pitfall:** The inode is shared across all processes that have the file open; the file object is per open-file-description.

---

### 2.7 Dentry Object

**What is it?**
A directory entry: a single component of a filesystem path. Created on-the-fly during pathname resolution. Has no on-disk representation.

**Three states:**
- **Used** — `d_inode` valid, `d_count > 0`. Actively used, cannot be evicted.
- **Unused** — `d_inode` valid, `d_count == 0`. Cached but evictable.
- **Negative** — `d_inode == NULL`. Caches failed lookups. Evictable.

**The dcache (dentry cache):**
- Used-dentry list per inode (via `i_dentry`)
- LRU list for unused+negative dentries (eviction from tail = oldest)
- Hash table (`dentry_hashtable`) for fast path-to-dentry lookup via `d_lookup()`

**Why cache negative dentries?**
A daemon repeatedly calling `open()` on a non-existent config file would cause repeated expensive directory traversals. Negative caching makes `ENOENT` fast on repeated attempts.

---

### 2.8 File Object

**What is it?**
The per-process, per-open-description representation of an open file. Created on `open()`, destroyed on `close()`. Not on disk.

**Important fields:** `f_path` (contains dentry), `f_op` (file operations), `f_count` (reference count), `f_flags`, `f_mode`, `f_pos` (current file offset), `f_mapping` (page cache).

**Key operations:** `llseek`, `read`, `write`, `aio_read`, `aio_write`, `readdir`, `poll`, `ioctl`, `unlocked_ioctl`, `compat_ioctl`, `mmap`, `open`, `flush`, `release`, `fsync`, `fasync`, `lock`, `flock`, `splice_read/splice_write`, `sendfile/sendpage`.

**Pitfall:** Multiple processes can have multiple file objects pointing at the same inode. `f_pos` is per-file-object; `i_size` is per-inode.

---

### 2.9 file_system_type and vfsmount

**file_system_type:**
- One per registered filesystem type (e.g., one for ext4, one for vfat).
- Contains `get_sb()` (read superblock from disk) and `kill_sb()`.
- Registered/unregistered via `register_filesystem()` / `unregister_filesystem()`.

**vfsmount:**
- One per mounted instance of a filesystem.
- Links `mnt_parent`, `mnt_mountpoint`, `mnt_root`, `mnt_sb`, mount flags.
- Tracks slave/shared/master mount relationships for bind mounts and namespaces.

---

### 2.10 Per-Process VFS Structures

| Struct           | Header                    | Pointed to by      | Purpose                          |
|------------------|---------------------------|--------------------|----------------------------------|
| `files_struct`   | `<linux/fdtable.h>`       | `task_struct.files`| Open file descriptors table      |
| `fs_struct`      | `<linux/fs_struct.h>`     | `task_struct.fs`   | Root dir + CWD of process        |
| `mnt_namespace`  | `<linux/mnt_namespace.h>` | `task_struct.nsproxy` | Mount namespace (filesystem view)|

**CLONE flags:**
- `CLONE_FILES` — share `files_struct` (threads)
- `CLONE_FS` — share `fs_struct` (threads)
- `CLONE_NEWNS` — get a NEW, private `mnt_namespace` (containers, unshare)

Default: processes inherit parent's namespace. Most processes share one global namespace.

---

## SECTION 3: MEMORY MAP

```
Chapter 13 — The Virtual Filesystem
|
+-- WHY VFS EXISTS
|   +-- Uniform syscall interface (open/read/write/close)
|   +-- Filesystem-agnostic user programs
|   +-- Multiple FS types on same system (ext4 + FAT + NFS + proc)
|   +-- Object-oriented abstraction in pure C (structs + function pointers)
|
+-- UNIX FILESYSTEM ABSTRACTIONS
|   +-- File (byte stream)
|   +-- Directory entry / dentry (path component)
|   +-- Inode (file metadata)
|   +-- Superblock (FS-wide metadata)
|   +-- Mount point
|
+-- FOUR PRIMARY VFS OBJECTS
|   |
|   +-- superblock  [struct super_block]
|   |   +-- s_op  --> super_operations
|   |   |           alloc_inode / destroy_inode / dirty_inode
|   |   |           write_inode / drop_inode / delete_inode
|   |   |           put_super / write_super / sync_fs
|   |   |           statfs / remount_fs / umount_begin
|   |   +-- lifecycle: alloc_super() in fs/super.c
|   |
|   +-- inode  [struct inode]
|   |   +-- i_op  --> inode_operations
|   |   |           create / lookup / link / unlink / symlink
|   |   |           mkdir / rmdir / mknod / rename
|   |   |           readlink / follow_link / put_link
|   |   |           truncate / permission / setattr / getattr
|   |   |           setxattr / getxattr / listxattr / removexattr
|   |   +-- i_fop  --> file_operations (default)
|   |   +-- i_pipe / i_bdev / i_cdev (union — one at a time)
|   |
|   +-- dentry  [struct dentry]  <linux/dcache.h>
|   |   +-- d_op  --> dentry_operations
|   |   |           d_revalidate / d_hash / d_compare
|   |   |           d_delete / d_release / d_iput / d_dname
|   |   +-- STATES: used | unused | negative
|   |   +-- dcache
|   |       +-- used list (per inode via i_dentry)
|   |       +-- LRU list (unused + negative, evict from tail)
|   |       +-- hash table (dentry_hashtable, lookup via d_lookup())
|   |
|   +-- file  [struct file]
|       +-- f_op  --> file_operations
|       |           llseek / read / write / aio_read / aio_write
|       |           readdir / poll / ioctl / unlocked_ioctl / compat_ioctl
|       |           mmap / open / flush / release / fsync
|       |           fasync / lock / flock / splice_* / sendfile / sendpage
|       +-- f_path  --> dentry --> inode
|       +-- f_pos (per open-file-description offset)
|
+-- ADDITIONAL STRUCTURES
|   +-- file_system_type  [struct file_system_type]  <linux/fs.h>
|   |   +-- one per FS type (not per mount)
|   |   +-- get_sb() / kill_sb()
|   |
|   +-- vfsmount  [struct vfsmount]  <linux/mount.h>
|       +-- one per mounted instance
|       +-- mnt_parent / mnt_mountpoint / mnt_root / mnt_sb
|       +-- mount flags: MNT_NOSUID / MNT_NODEV / MNT_NOEXEC
|
+-- PER-PROCESS STRUCTURES
    +-- files_struct  (open FDs, fd_array[NR_OPEN_DEFAULT=64])
    +-- fs_struct     (root dir, CWD, umask)
    +-- mnt_namespace (mount table view)
    +-- CLONE_FILES / CLONE_FS / CLONE_NEWNS
```

---

## SECTION 4: MENTAL MODELS

### 4.1 VFS as a Plugin Architecture

**Analogy:** VFS is like a graphics driver framework (e.g., OpenGL). The kernel defines a standard interface (`glDrawArrays()`). Individual GPU vendors (nvidia, AMD) provide implementations. Programs call the standard interface; they never call GPU-specific code. Similarly, programs call `read()` — VFS dispatches it to ext4's `read`, or nfs's `read`, or proc's `read`.

**What maps to what:**
- OpenGL API = VFS system call interface
- GPU driver = filesystem implementation
- `glDrawArrays` = `vfs_read()`
- GPU-specific shader = filesystem's `file->f_op->read()`

**Where analogy helps:** Understanding why function pointer tables exist. Why you can swap filesystems without recompiling apps.

**Where it breaks down:** In OpenGL, only one driver is active. In VFS, dozens of filesystems are active simultaneously on the same tree.

---

### 4.2 Inode vs Dentry: Filing Cabinet Analogy

**Analogy:** An inode is like a filing cabinet drawer containing the actual document and its metadata label (owner, date, size). A dentry is a sticky note on the outside of the building's index board saying "Room 302, Drawer 7 contains file X." You can have many sticky notes (dentries/hard links) pointing to the same drawer (inode). The sticky note doesn't hold the document; it's just a name-to-location mapping.

**Where it breaks down:** Dentries also cache failed lookups (negative dentries). You can have a sticky note pointing to a drawer that doesn't exist (yet), just to remember "we looked, it's not here."

**How it interacts with other subsystems:** The page cache is indexed by inode. Dentries pin inodes. Inodes hold `i_mapping` pointing to the address_space for page cache entries.

---

### 4.3 File Object: The Library Book Checkout Card

**Analogy:** An inode is the actual book. A dentry is the catalog entry by name. A file object is the checkout record specific to one patron's borrowing session — it tracks their current page (`f_pos`), their borrowing mode (read-only or read-write), and when they got it. Multiple patrons can check out the same book simultaneously (multiple file objects per inode).

**Where it breaks down:** Unlike a library, multiple checkouts of the same book do NOT create copies — they all see the same pages (same inode data).

---

### 4.4 dcache: The Navbar/Breadcrumb Cache

**Analogy:** Walking a filesystem path is like navigating a website. Without caching, every click requires DNS + TCP + HTTP from scratch. With browser caching, the path `/home/user/project/src/main.c` is cached so repeated access is near-instant. The dcache IS that browser cache for path components. The LRU eviction policy is like the browser evicting old cache entries when storage fills.

**Where it breaks down:** A browser cache has expiry times. Dentries don't expire automatically — network filesystems must implement `d_revalidate()` to check freshness.

---

### 4.5 file_system_type vs vfsmount: Class vs Instance

**Analogy:** `file_system_type` is a C++ class definition (ext4). `vfsmount` is an object instance (a specific ext4 partition mounted at `/home`). You can have one class definition and many instances (multiple ext4 partitions all mounted simultaneously). The class defines capabilities; the instance holds per-mount state.

---

## SECTION 5: FIRST-PRINCIPLES EXPLANATION

### 5.1 Why Does VFS Exist?

**Problem without VFS:** Each program would need to know which filesystem it is talking to and call FS-specific APIs. Adding a new filesystem would require modifying every program.

**Constraint that forced this design:** Unix design philosophy — "everything is a file." If you want `cat`, `cp`, `grep` to work uniformly on ext4, NFS, and procfs, you need a uniform interface.

**What would happen without it:** DOS/Windows pre-NT model — drive letters, FS-specific APIs, no cross-FS operations without special tools.

**Trade-offs:** The indirection through function pointers adds a small per-syscall overhead. This is universally judged worthwhile. The VFS also biases toward Unix semantics, making certain non-Unix filesystems (FAT, NTFS) awkward to implement correctly.

**Alternative designs:** Plan 9's 9P protocol — everything is a network protocol, even local FS. MS-DOS file handles — no abstraction, FS baked in. Windows IFS (Installable File System) — similar abstraction but more complex.

---

### 5.2 Why Separate inode from dentry?

**Problem:** Files can have multiple names (hard links). If metadata were stored in the name/dentry, you'd need to keep them synchronized across all names. This is the hard-link synchronization problem.

**Solution:** Store metadata once in the inode, identified by inode number (not name). Names (dentries) just point at inodes. N dentries, 1 inode: `i_nlink` tracks how many dentries reference this inode.

**What would break without it:** Hard links would require duplicating or synchronizing all metadata. `stat()` would return inconsistent results depending on which name you used.

**Concurrency concern:** Because multiple processes can hold file objects pointing at the same inode, inode fields that change (e.g., `i_size`, `i_mtime`) require proper locking (`i_lock` spinlock, `i_sem` semaphore, `i_size_seqcount`).

---

### 5.3 Why Cache Dentries (dcache)?

**Problem:** Path resolution for `/home/user/project/src/main.c` requires 5 directory lookups. If each lookup hits disk, repeated access (open, save, compile cycle) is expensive.

**Solution:** Cache every resolved dentry. On cache hit, skip disk I/O entirely. Since files are accessed with temporal locality (same file repeatedly) and spatial locality (files in same directory), cache hit rates are very high.

**Why cache negative dentries?**
Missing-file lookups (like a daemon polling for a config file) are also expensive. Caching "this path does not exist" avoids repeated directory traversals. Negative dentries are cheap (no inode allocation needed).

**Trade-off:** dcache consumes kernel memory. The LRU eviction (from the tail of the LRU list) ensures least recently used entries are freed first when memory pressure occurs.

---

### 5.4 Why Have Both file_system_type and vfsmount?

**Problem:** You can mount the same filesystem type (e.g., ext4) many times. Each mount needs its own state (mount flags, mount point location, parent mount relationship). But the filesystem-type capabilities (how to read a superblock) are shared.

**Solution:** Split into type-level descriptor (`file_system_type`, one per FS type) and mount-level descriptor (`vfsmount`, one per mounted instance). This is a classic type-vs-instance split.

---

### 5.5 Why Per-Process VFS Structures?

**Problem:** Processes need their own CWD, root directory, and open file table. Threads within a process need to share these. Containers need complete isolation of the mount namespace.

**Solution:**
- `files_struct` — per-process or shared among threads (CLONE_FILES). Contains the file descriptor table.
- `fs_struct` — per-process or shared (CLONE_FS). Contains root + CWD.
- `mnt_namespace` — per-process only when explicitly isolated (CLONE_NEWNS). Default is shared.

**Performance optimization:** `fd_array[NR_OPEN_DEFAULT]` provides a static 64-entry array for small FD counts. Overflow allocates a dynamic array. This avoids heap allocation for the common case.

---

## SECTION 6: DEEP DIVE BY MAJOR CONCEPT

### 6.1 The Superblock Object

**A. What it is:**
A kernel object representing one mounted filesystem instance. Holds filesystem-global metadata and the dispatch table for FS-level operations.

**B. Why it exists:**
The kernel needs a single coherent descriptor for "the state of this mounted filesystem." It tracks inodes, dirty state, block size, max file size, and provides a way to invoke FS-level operations without knowing the specific FS type at the call site.

**C. Core mechanism (step-by-step):**
1. User calls `mount(8)` → kernel calls `sys_mount()`
2. Kernel calls `file_system_type->get_sb()` for the named FS type
3. `get_sb()` calls `alloc_super()` (`fs/super.c`) to allocate and zero-initialize `struct super_block`
4. FS reads its on-disk superblock (or constructs in-memory for pseudo-FSes)
5. FS fills `sb->s_op`, `sb->s_magic`, `sb->s_blocksize`, `sb->s_root`, etc.
6. Superblock is added to the global superblock list (`sb->s_list`)
7. On unmount: `sb->s_op->put_super(sb)` called, then `kill_super()`

**D. Important APIs/structs:**

| Item | Purpose | Pitfall |
|------|---------|---------|
| `alloc_super()` | Allocate + init superblock | Call only from `get_sb()`; FS must fill required fields |
| `sb->s_op->write_inode()` | Flush inode to disk | `wait` param: 0=async, 1=sync |
| `sb->s_op->sync_fs()` | Sync FS metadata | Called before freeze; `wait` controls sync vs async |
| `sb->s_op->dirty_inode()` | Mark inode dirty | Journaling FSes (ext3/ext4) do journal updates here |
| `sb->s_op->drop_inode()` | Last inode ref dropped | Default: VFS deletes inode; override for delayed deletion |
| `sb->s_lock` | Semaphore for superblock | Must hold for `write_super`, `put_super`, `remount_fs` |

**E. Source code orientation:**
- `fs/super.c` — superblock lifecycle (`alloc_super`, `deactivate_super`, `generic_shutdown_super`)
- `include/linux/fs.h` — `struct super_block`, `struct super_operations`
- `fs/ext4/super.c` — example: ext4's `ext4_fill_super()`

**F. Runtime behavior:**
- Dirty inodes accumulate in `sb->s_dirty` list
- `pdflush`/`writeback` threads periodically call `sync_fs()` and iterate `s_dirty`
- `freeze_fs()` / `unfreeze_fs()` used by LVM for consistent snapshots

**G. Debugging view:**
```bash
cat /proc/mounts          # mounted filesystems
cat /proc/filesystems     # registered FS types
stat -f /path             # calls statfs() via VFS
debugfs /dev/sdXN         # ext2/3/4 superblock inspection
```

**H. Interview lens:**
Q: "What happens in the kernel when you mount a filesystem?"
A: `sys_mount()` → find `file_system_type` → call `get_sb()` → `alloc_super()` → FS reads disk superblock → fills `super_block` struct → creates root `vfsmount` → attaches to namespace.

**I. Memory hook:**
Superblock = "The filesystem's birth certificate and operations manual, kept in a binder at the front desk."

---

### 6.2 The Inode Object

**A. What it is:**
In-memory representation of all metadata for one file (or directory, device, symlink, pipe, socket). Constructed when first accessed; not always present in RAM.

**B. Why it exists:**
Separates file metadata (who owns it, how big it is, what blocks it uses) from file naming (dentries) and from per-process open state (file objects). Enables hard links, efficient caching, and clean ownership semantics.

**C. Core mechanism:**
1. Path resolution reaches a dentry whose `d_inode` is NULL (or lookup misses dcache)
2. VFS calls `inode_operations->lookup()` on parent directory's inode
3. Filesystem allocates inode via `sb->s_op->alloc_inode()` (often slab-allocated)
4. Filesystem reads on-disk inode, fills `struct inode` fields
5. Inode inserted into inode cache (icache), pinned by dentry via `d_inode`
6. On last reference drop: `sb->s_op->drop_inode()` → `delete_inode()` if `i_nlink == 0`

**D. Important APIs/structs:**

| Field/API | Purpose | Pitfall |
|-----------|---------|---------|
| `i_ino` | Inode number (unique per FS) | Not globally unique; different FSes can have same i_ino |
| `i_count` | Reference count | Use `iget()`/`iput()` to manage; never manipulate directly |
| `i_nlink` | Hard link count | Only free inode data when i_nlink AND i_count both reach 0 |
| `i_size` | File size in bytes | Protected by `i_size_seqcount` for readers, `i_mutex` for writers |
| `i_mode` | File type + permissions | Upper bits encode file type (S_ISREG, S_ISDIR, etc.) |
| `i_op->permission()` | Check access | NULL → use generic (compare mode bits); override for ACL |
| `i_op->lookup()` | Resolve name in dir | Must return dentry; negative dentry on ENOENT |
| `i_fop` | Default file_operations | Filesystem sets this; VFS copies to file->f_op on open |

**E. Source code orientation:**
- `include/linux/fs.h` — `struct inode`, `struct inode_operations`
- `fs/inode.c` — inode cache management (`iget_locked`, `insert_inode_hash`, `iput`)
- `fs/ext4/inode.c` — ext4 inode read/write implementation

**F. Runtime behavior:**
- Inodes are cached in `icache` (hash table + LRU)
- Dirty inodes sit in `sb->s_dirty` until writeback
- `i_count > 0` means inode is in use (pinned)
- `i_nlink == 0 && i_count == 0` triggers actual on-disk deletion

**G. Debugging view:**
```bash
stat <file>                          # shows inode number, nlink, size, times
ls -i <file>                         # show inode number
cat /proc/sys/fs/inode-nr           # total inodes allocated / free
find . -inum <N>                     # find all dentries for inode N (hard links)
```

**H. Interview lens:**
Q: "When is an inode actually deleted?"
A: When `i_nlink` drops to zero (last directory entry removed) AND `i_count` drops to zero (last file object closed). Both conditions must be true simultaneously.

**I. Memory hook:**
Inode = "The file's permanent ID card + property deed. The name on the mailbox is a dentry. Many mailbox labels (dentries) can point to one property deed (inode)."

---

### 6.3 The Dentry Object and dcache

**A. What it is:**
A directory entry — one component of a filesystem path. An in-memory-only object with no direct on-disk counterpart. Bridges human-readable names to inodes.

**B. Why it exists:**
Path resolution is slow (string processing, disk I/O, per-component hashing). Caching completed lookups as dentry objects eliminates repeated work. The dcache also serves as an implicit inode cache front-end: as long as a dentry is cached, its inode is pinned in memory.

**C. Core mechanism:**
```
Path: /home/alice/file.c
                |
     VFS d_lookup("/") -> hit dcache -> root dentry
                |
     VFS d_lookup("home") -> hit dcache -> home dentry
                |
     VFS d_lookup("alice") -> hit dcache -> alice dentry
                |
     VFS d_lookup("file.c") -> MISS -> call lookup() on alice's inode
                                    -> FS reads directory block
                                    -> finds "file.c" -> inode 4721
                                    -> allocate new dentry, d_inode = inode 4721
                                    -> add to dcache (hash + LRU)
```

**D. Important APIs/structs:**

| Item | Purpose | Pitfall |
|------|---------|---------|
| `d_lookup(parent, name)` | Hash table lookup | Returns with ref; caller must `dput()` |
| `d_add(dentry, inode)` | Add dentry+inode to dcache | For positive dentries |
| `d_instantiate(dentry, inode)` | Associate inode with dentry | Must be called during lookup |
| `d_alloc(parent, name)` | Allocate a new dentry | Returns with ref count 1 |
| `dput(dentry)` | Release dentry ref | Moves to LRU if d_count hits 0 |
| `d_op->d_revalidate()` | Check if cached dentry is valid | Network FSes MUST implement this |
| `d_op->d_compare()` | Custom name comparison | FAT: case-insensitive; needs dcache_lock |
| `d_op->d_hash()` | Custom hash function | FAT: case-fold before hashing |

**E. Source code orientation:**
- `include/linux/dcache.h` — `struct dentry`, `struct dentry_operations`
- `fs/dcache.c` — dcache implementation (`d_lookup`, `d_alloc`, `dput`, `shrink_dcache_sb`)

**F. Runtime behavior:**
- Dentry states: used (d_count>0) → unused (d_count=0, on LRU) → freed (slab)
- Negative dentry: `d_inode == NULL`, on LRU list
- When memory is low: `shrink_dcache_memory()` evicts from tail of LRU (oldest)
- `d_count` prevents eviction; `dget()`/`dput()` manage it

**G. Debugging view:**
```bash
cat /proc/sys/fs/dentry-state     # nr_dentry, nr_unused, age_limit, want_pages
slabtop                           # shows dentry_cache slab usage
echo 3 > /proc/sys/vm/drop_caches # drop dcache (unused/negative dentries)
```

**H. Interview lens:**
Q: "What is a negative dentry and why does Linux cache it?"
A: A negative dentry is one where `d_inode == NULL` — the path component was looked up but not found. Linux caches it so that repeated failed lookups (e.g., access to a non-existent config file) don't require repeated disk I/O. The negative dentry stays in the LRU and is evicted under memory pressure.

**I. Memory hook:**
Dentry = "A breadcrumb on a trail. Used breadcrumbs are in your hand. Stale breadcrumbs sit on the ground (LRU). Crumbled breadcrumbs (negative) mark dead ends — also useful to remember."

---

### 6.4 The File Object

**A. What it is:**
Per-process, per-open-description view of an open file. Created by `open()`, destroyed by `close()`. Holds the current file position and the process's access mode for this open instance.

**B. Why it exists:**
Multiple processes (and multiple `open()` calls by the same process) must independently track their position in the file, their access mode, and their flags. The inode is shared; the file object is per-open-description.

**C. Core mechanism:**
```
open("/path/to/file", O_RDWR)
    |
    VFS path resolution -> dentry -> inode
    |
    Allocate struct file (slab)
    |
    file->f_path.dentry = dentry  (dget)
    file->f_op = inode->i_fop
    file->f_mode = O_RDWR
    file->f_pos = 0
    |
    Call file->f_op->open(inode, file)  [optional, filesystem-specific setup]
    |
    Install in current->files->fd_array[fd]
    Return fd to userspace
```

**D. Important fields/APIs:**

| Item | Purpose | Pitfall |
|------|---------|---------|
| `f_pos` | Current file offset | Per file-object; shared if fd is dup()'d or inherited |
| `f_count` | Reference count | Multiple fd's can ref same file object (dup/fork) |
| `f_flags` | O_RDONLY, O_NONBLOCK, etc. | Set at open time; some changeable via fcntl(F_SETFL) |
| `f_mode` | FMODE_READ / FMODE_WRITE | Checked by VFS before dispatching read/write |
| `f_op->release()` | Called when f_count → 0 | Not called on every close if fd is dup'd |
| `f_op->flush()` | Called on every close() | Even before f_count → 0; NFS uses this for error reporting |
| `f_op->unlocked_ioctl()` | Preferred ioctl (no BKL) | Implement this, NOT ioctl() |
| `f_mapping` | Page cache for this file | Points to inode->i_mapping; used for mmap |

**E. Source code orientation:**
- `include/linux/fs.h` — `struct file`, `struct file_operations`
- `fs/open.c` — `do_filp_open()`, `filp_open()`
- `fs/read_write.c` — `vfs_read()`, `vfs_write()`
- `fs/file.c` — file descriptor table management

**F. Runtime behavior:**
- `dup(fd)` increments `f_count`; both FDs share same `f_pos`
- `fork()` with CLONE_FILES shares `files_struct`; both processes share FDs and `f_pos`
- `fork()` without CLONE_FILES: child gets copy of `files_struct` with `f_count` bumped on each file object

**G. Debugging view:**
```bash
ls -la /proc/<pid>/fd/       # open file descriptors per process
lsof -p <pid>                 # open files, modes, offsets
cat /proc/<pid>/fdinfo/<fd>   # f_pos and flags for a specific fd
```

**H. Interview lens:**
Q: "If two processes open the same file independently, do they share the file offset?"
A: No. Each `open()` creates a distinct `struct file` with its own `f_pos`. However, if FDs are shared via `dup()` or inherited after `fork()` (without exec), the same `struct file` is shared, so they DO share `f_pos`.

**I. Memory hook:**
File object = "Your personal bookmark in a shared book. Each reader holds their own bookmark at their own page, even though everyone reads the same book (inode)."

---

### 6.5 file_system_type and vfsmount

**A. What they are:**
- `file_system_type`: Descriptor for a filesystem type (capabilities, name, how to read superblock).
- `vfsmount`: Descriptor for one mounted instance of a filesystem.

**B. Why they exist:**
Separate the static description of a FS type from the dynamic state of a mounted instance. This allows multiple mounts of the same FS type.

**C. Core mechanism:**
```
register_filesystem(&ext4_fs_type)   [at module load or boot]
    |
    Adds to global singly-linked list of file_system_types
    |
mount("ext4", "/dev/sda1", "/home", ...)
    |
    find_filesystem("ext4") -> ext4_fs_type
    |
    ext4_fs_type.get_sb() -> reads disk superblock -> fills struct super_block
    |
    alloc_vfsmnt("/dev/sda1") -> struct vfsmount
    vfsmount->mnt_sb = superblock
    vfsmount->mnt_mountpoint = dentry_of("/home")
    vfsmount->mnt_parent = parent vfsmount
    |
    Attach to current process's mnt_namespace->list
```

**D. Mount flags (vfsmount->mnt_flags):**

| Flag | Meaning |
|------|---------|
| `MNT_NOSUID` | Ignore setuid/setgid bits on binaries |
| `MNT_NODEV` | Disallow device file access |
| `MNT_NOEXEC` | Disallow execution of binaries |

**E. Source code orientation:**
- `include/linux/fs.h` — `struct file_system_type`
- `include/linux/mount.h` — `struct vfsmount`, mount flags
- `fs/filesystems.c` — `register_filesystem()`, `unregister_filesystem()`
- `fs/namespace.c` — mount/unmount logic

**F. Interview lens:**
Q: "How many `file_system_type` structures exist for ext4 if you have 3 ext4 partitions mounted?"
A: One. There is exactly one `file_system_type` per filesystem type regardless of mount count. There would be 3 `vfsmount` structures and 3 `super_block` structures.

---

### 6.6 Per-Process VFS Structures

**A. files_struct:**
- Contains `fd_array[NR_OPEN_DEFAULT]` — static array of `struct file*` pointers, size 64 on 64-bit systems
- For processes with >64 open FDs, `fdt` pointer is allocated dynamically
- `close_on_exec_init` bitmap tracks O_CLOEXEC FDs
- Shared between threads when created with `CLONE_FILES`

**B. fs_struct:**
- Holds `root` (process's root directory, changeable by `chroot()`) and `pwd` (current working directory)
- `umask` — default permission mask
- Shared between threads when `CLONE_FS`

**C. mnt_namespace:**
- Contains the list of all mounted filesystems visible to this process
- Default: all processes share the same namespace (inherited from parent)
- `CLONE_NEWNS`: creates a private namespace copy — foundational to Linux containers (Docker, LXC)

**D. Interview lens:**
Q: "How does Docker achieve filesystem isolation?"
A: Primarily via `CLONE_NEWNS` (mount namespaces) combined with pivot_root/chroot. Each container gets its own `mnt_namespace`, so mounts inside the container are invisible to the host and vice versa.

---

## SECTION 7: INTERVIEW CHEAT SHEET

### Beginner Questions

**Q: What is the VFS and why does it exist?**
30-second answer: The VFS (Virtual Filesystem) is a kernel abstraction layer that provides a uniform interface for all filesystem operations. It lets programs use standard system calls like `read()` and `write()` regardless of whether the underlying filesystem is ext4, FAT, NFS, or procfs. Without it, programs would need filesystem-specific code.

2-3 minute answer: The VFS works by defining a common object model — superblock, inode, dentry, file — each with an associated operations table (function pointer struct). Every filesystem registers itself by implementing these operations. When user-space calls `write(fd, buf, len)`, the kernel translates this to `file->f_op->write(file, buf, len)`, dispatching to the correct filesystem's implementation. This design (object-oriented in pure C) allows 60+ different filesystem types to coexist transparently.

---

**Q: What is an inode?**
30-second answer: An inode is an in-memory (and on-disk) data structure that stores all metadata about a file: owner, permissions, size, timestamps, and pointers to data blocks. It does NOT store the filename — names are stored in dentries.

2-3 minute answer: Separating the name (dentry) from the metadata (inode) enables hard links — multiple filenames can point to one inode. The inode has a link count (`i_nlink`); the actual file data is freed only when both `i_nlink` reaches zero (all names removed) AND `i_count` reaches zero (all open file descriptors closed). Non-Unix filesystems like FAT have no real inode concept, so their VFS drivers manufacture inode objects in memory on-the-fly.

---

**Q: What is a file descriptor and how does it relate to struct file?**
Answer: A file descriptor is an integer index into the process's `fd_array` (in `files_struct`). Each non-NULL entry in that array points to a `struct file` object. The `struct file` holds the current position (`f_pos`), access mode, and a pointer to the dentry. Multiple FDs (from `dup()` or fork with CLONE_FILES) can reference the same `struct file`, sharing `f_pos`.

---

### Intermediate Questions

**Q: What is the difference between a dentry and an inode?**
Answer: An inode represents a file's metadata and has a fixed inode number. A dentry represents one component of a path (a name) and maps that name to an inode. One inode can be referenced by multiple dentries (hard links). Dentries are purely in-memory objects with no on-disk equivalent; inodes have on-disk representations (except for pseudo-filesystem inodes).

**Follow-up trap:** "Is a directory a special kind of inode?" — Yes and no. A directory IS an inode (i_mode has S_ISDIR set), but the VFS doesn't have a separate "directory object." Directory entries within the directory are represented as dentries pointing to other inodes.

---

**Q: What is a negative dentry?**
Answer: A dentry where `d_inode == NULL` — it caches the result of a failed path lookup. Linux keeps negative dentries in the LRU list so that repeated lookups for non-existent files (like a daemon polling for a missing config file) can return `ENOENT` quickly without repeated disk I/O. They are evicted under memory pressure.

---

**Q: What are the three states of a dentry?**
Answer:
- **Used**: `d_inode` valid, `d_count > 0`. Actively referenced; cannot be evicted.
- **Unused**: `d_inode` valid, `d_count == 0`. In LRU list; can be evicted under memory pressure.
- **Negative**: `d_inode == NULL`. Caches failed lookups. In LRU list; evictable.

---

**Q: How does Linux support FAT/NTFS which have no inodes?**
Answer: The VFS requires that every filesystem present inode objects. Non-Unix filesystems that lack native inodes must construct fake inode objects in memory from wherever they store file metadata (e.g., FAT stores file metadata inline in directory entries). This construction happens on-the-fly when the file is accessed. The overhead is acceptable because the alternative — modifying every kernel subsystem to handle inode-less filesystems — is far worse.

---

### Advanced Questions

**Q: Walk me through what happens in the kernel when you call write(fd, buf, len).**
Answer:
1. `write()` syscall → `sys_write()` in the kernel.
2. `sys_write()` calls `vfs_write()`.
3. `vfs_write()` looks up `file = current->files->fd_array[fd]`.
4. Checks permissions: `file->f_mode & FMODE_WRITE`.
5. Calls `file->f_op->write(file, buf, len, &file->f_pos)`.
6. This is the filesystem-specific write function (e.g., ext4's write).
7. Filesystem writes to page cache (via address_space operations).
8. Writeback threads eventually flush dirty pages to the block layer.
9. Block layer submits I/O to the device driver.
10. Data physically written to media.

---

**Q: How does CLONE_NEWNS enable container filesystem isolation?**
Answer: Each process has a `mnt_namespace` struct listing all mounted filesystems visible to it. By default all processes share one namespace (inherited from parent). When a new process is created with `CLONE_NEWNS`, it gets a private copy of the namespace. Mount/unmount operations within that namespace are invisible to the parent namespace. Docker uses this + `pivot_root()` (or `chroot()`) to give containers their own root filesystem.

**Follow-up trap:** "Does CLONE_NEWNS copy all existing mounts?" — Yes, the new namespace starts as a copy of the parent's namespace. Subsequent mounts/unmounts in the new namespace do not affect the parent.

---

**Q: What is the difference between ioctl, unlocked_ioctl, and compat_ioctl?**
Answer:
- `ioctl`: Legacy; caller must hold the Big Kernel Lock (BKL). Deprecated.
- `unlocked_ioctl`: Same functionality but WITHOUT BKL. The driver is responsible for its own locking. This is the correct one to implement.
- `compat_ioctl`: Called when a 32-bit process uses ioctl on a 64-bit kernel. Must handle size differences (e.g., `long` is 4 bytes in 32-bit, 8 bytes in 64-bit). New drivers that use explicitly-sized types can point `compat_ioctl` and `unlocked_ioctl` to the same function.

**Trap:** "Should new drivers implement ioctl()?" — No. New drivers should implement `unlocked_ioctl()` exclusively. The old `ioctl()` path holds the BKL, which is a global lock and a performance bottleneck.

---

**Q: When is a file's data actually deleted from disk?**
Answer: When both of these conditions are simultaneously true:
1. `i_nlink == 0` (all directory entries/hard links removed)
2. `i_count == 0` (all file descriptors for this inode closed)

Until both conditions are met, the data persists. This is why you can `unlink()` an open file — the file disappears from the directory but the data remains on disk until the last `close()`. The `drop_inode()` superblock operation handles this transition.

---

### Scenario-Based Questions

**Q: A process opens a file, then another process deletes it (unlink). What happens?**
Answer: `unlink()` removes the dentry and decrements `i_nlink` to 0. But the inode's `i_count` is still >0 (first process has it open). So the inode and data blocks are NOT freed. The first process continues to read/write normally. When it calls `close()`, `i_count` drops to 0, and since `i_nlink` is already 0, `delete_inode()` is called and data is freed. This is standard Unix semantics and is used intentionally in programs like `tmpfile()`.

**Q: Describe a scenario where you'd see dcache pressure and how to diagnose it.**
Answer: A process doing massive recursive `find` or `ls -laR` across a deep filesystem tree will populate the dcache with millions of dentries. Memory pressure from other workloads will trigger `shrink_dcache_memory()` to evict from the LRU tail. Symptoms: high `VmRSS` attributed to kernel, high `Slab` in `/proc/meminfo`. Diagnose with `slabtop` (look for `dentry` entries), `cat /proc/sys/fs/dentry-state`.

---

## SECTION 8: KERNEL DEVELOPER NOTES

### A. Frequently Used APIs (with locking/sleepability context)

| API | Description | Can sleep? | Locking notes |
|-----|------------|------------|---------------|
| `vfs_read(file, buf, count, pos)` | Read through VFS | Yes | No lock needed at VFS level |
| `vfs_write(file, buf, count, pos)` | Write through VFS | Yes | No lock needed at VFS level |
| `iget_locked(sb, ino)` | Get/create inode | May sleep | Returns locked inode |
| `iput(inode)` | Release inode ref | May sleep | Calls drop_inode/delete_inode |
| `igrab(inode)` | Get inode ref (if i_count>0) | No | Atomic increment |
| `d_lookup(parent, name)` | Lookup dentry in hash | No | RCU-safe; caller must dput() |
| `d_alloc(parent, name)` | Allocate new dentry | May sleep | Returns ref-counted dentry |
| `dget(dentry)` | Increment dentry refcount | No | Atomic |
| `dput(dentry)` | Release dentry ref | May sleep | Moves to LRU or frees |
| `mntget(mnt)` | Increment vfsmount ref | No | Atomic |
| `mntput(mnt)` | Release vfsmount ref | May sleep | May trigger unmount |
| `alloc_super(type)` | Allocate superblock | May sleep | Called from get_sb() |
| `register_filesystem(fs)` | Register FS type | May sleep | Called at module init |

### B. Important Structs and Key Fields

```
struct super_block:
  s_op     — operations table (MOST IMPORTANT field)
  s_magic  — filesystem magic number (used to detect FS type)
  s_root   — dentry of filesystem root
  s_dirty  — list of dirty inodes needing writeback
  s_bdev   — backing block device

struct inode:
  i_ino    — inode number
  i_count  — reference count (use iget/iput)
  i_nlink  — hard link count
  i_size   — file size (protected by i_size_seqcount)
  i_mode   — type + permissions (S_ISREG, S_ISDIR, etc.)
  i_op     — inode operations
  i_fop    — default file operations
  i_mapping — address_space (page cache)

struct dentry:
  d_inode  — associated inode (NULL for negative)
  d_count  — reference count (use dget/dput)
  d_name   — struct qstr (name + hash)
  d_parent — parent dentry
  d_op     — dentry operations (d_revalidate critical for network FS)
  d_flags  — state flags

struct file:
  f_path   — contains dentry pointer
  f_op     — file operations (dispatched on read/write/ioctl etc.)
  f_pos    — current file position
  f_count  — reference count (shared across dup/fork)
  f_mode   — FMODE_READ / FMODE_WRITE
  f_flags  — O_RDONLY, O_NONBLOCK, etc.

struct vfsmount:
  mnt_sb          — superblock
  mnt_mountpoint  — dentry where this FS is mounted
  mnt_root        — root dentry of this FS
  mnt_parent      — parent vfsmount
  mnt_flags       — MNT_NOSUID, MNT_NODEV, MNT_NOEXEC
```

### C. Important Source Files

| File | Contents |
|------|----------|
| `fs/super.c` | Superblock lifecycle: alloc_super, kill_super, sync_supers |
| `fs/inode.c` | Inode cache: iget_locked, iput, evict_inode, inode_init |
| `fs/dcache.c` | Dentry cache: d_lookup, d_alloc, dput, shrink_dcache |
| `fs/open.c` | do_filp_open, filp_open, filp_close |
| `fs/read_write.c` | vfs_read, vfs_write, vfs_llseek |
| `fs/namei.c` | Path resolution: path_lookup, link_path_walk, do_path_lookup |
| `fs/namespace.c` | Mount/unmount: do_mount, do_umount, copy_namespace |
| `fs/filesystems.c` | register_filesystem, unregister_filesystem |
| `fs/file.c` | fd table management: get_unused_fd, fd_install |
| `include/linux/fs.h` | Core VFS structs: super_block, inode, file, file_operations, inode_operations |
| `include/linux/dcache.h` | dentry, dentry_operations, d_lookup, d_alloc |
| `include/linux/mount.h` | vfsmount, mount flags |
| `include/linux/fdtable.h` | files_struct, fdtable |
| `include/linux/fs_struct.h` | fs_struct |

### D. Relevant Kernel Directories

```
fs/                  — core VFS + all built-in filesystem implementations
fs/ext4/             — ext4 filesystem
fs/fat/              — FAT filesystem
fs/nfs/              — NFS client
fs/proc/             — procfs
fs/sysfs/            — sysfs
fs/tmpfs/            — tmpfs (RAM-based)
include/linux/       — VFS headers
kernel/fork.c        — CLONE_FILES, CLONE_FS, CLONE_NEWNS handling
```

### E. Debugging Commands/Tools

```bash
# Filesystem info
cat /proc/filesystems           # registered filesystem types
cat /proc/mounts                # current mount table
findmnt                         # tree view of mounts
mount -v                        # verbose mount info

# Inode info
stat <file>                     # inode number, nlinks, times, size
ls -i                           # show inode numbers
find . -inum <N>                # find all hard links to inode N
cat /proc/sys/fs/inode-nr       # inode allocations

# Dentry cache
cat /proc/sys/fs/dentry-state   # nr_dentry, nr_unused, want_pages
slabtop                         # slab usage including dentry_cache, inode_cache
echo 2 > /proc/sys/vm/drop_caches   # drop dcache + icache
echo 3 > /proc/sys/vm/drop_caches   # drop pagecache + dcache + icache

# Per-process file info
ls /proc/<pid>/fd/              # open file descriptors
cat /proc/<pid>/fdinfo/<fd>     # file position, flags for fd
lsof -p <pid>                   # open files, modes
lsof <file>                     # which processes have file open
cat /proc/<pid>/mountinfo       # mount namespace info

# FS-specific
debugfs /dev/sdXN               # ext2/3/4 internal structures
dumpe2fs /dev/sdXN              # ext2/3/4 superblock dump
xfs_info /mountpoint            # XFS superblock info
```

### F. Common Mistakes Engineers Make

1. **Confusing dentry and directory**: A dentry is ANY path component — files and directories alike. A directory is a file (inode with S_ISDIR set) whose data contains dentry information.

2. **Forgetting that dentry has no on-disk representation**: You cannot "dirty" a dentry and write it back to disk. The on-disk directory entry is managed by the filesystem's inode/directory implementation.

3. **Confusing file object lifecycle with inode lifecycle**: The file object exists only for the duration of an `open()`/`close()` pair. The inode persists as long as either `i_nlink > 0` or `i_count > 0`.

4. **Implementing ioctl() instead of unlocked_ioctl()**: New drivers should implement `unlocked_ioctl`. The old `ioctl` path holds the BKL, which was removed in kernel 2.6.39.

5. **Not implementing d_revalidate() in network filesystems**: Without `d_revalidate()`, a network filesystem will serve stale cached dentries after the server-side file is deleted or renamed.

6. **Forgetting that f_pos is shared after dup()/fork()**: `dup()` creates a new FD pointing to the same `struct file`, sharing `f_pos`. Many bugs arise from assuming independent positions.

7. **Assuming NR_OPEN_DEFAULT is always large enough**: It is 64 by default. High-concurrency servers opening thousands of files need either a larger `NR_OPEN_DEFAULT` or awareness of the dynamic `fdt` fallback.

8. **Not calling iput() after iget_locked()**: Every `iget_locked()` that returns a new inode must be paired with `iput()`. Missing this causes inode memory leaks.

---

## SECTION 9: REVISION NOTES (ONE-PAGE SHEET)

### The 20% That Gives 80% Understanding

```
VFS = kernel-level plugin system for filesystems
Four primary objects: superblock, inode, dentry, file
Each object has an operations table (struct of function pointers)
Dentry is pure in-memory; inode has on-disk backing
dcache = dentry + inode cache (LRU eviction, hash lookup)
Negative dentry = cached "not found" result
file object = per-process per-open-description view (has f_pos)
file_system_type = one per FS type | vfsmount = one per mounted instance
files_struct = FD table | fs_struct = CWD+root | mnt_namespace = mount view
CLONE_NEWNS = container mount isolation
```

### Must Memorize Exactly

- **Four VFS objects**: `super_block`, `inode`, `dentry`, `file` (in this order: hierarchy matches disk layout)
- **Three dentry states**: used (d_count>0), unused (d_count=0, LRU), negative (d_inode=NULL, LRU)
- **Inode deletion condition**: `i_nlink == 0 AND i_count == 0`
- **dcache three parts**: used-dentry list (per inode), LRU list (unused+negative), hash table
- **CLONE flags**: `CLONE_FILES` shares `files_struct`, `CLONE_FS` shares `fs_struct`, `CLONE_NEWNS` creates new namespace
- **Mount flags**: `MNT_NOSUID`, `MNT_NODEV`, `MNT_NOEXEC`
- **Inode fields for interview**: `i_ino`, `i_count`, `i_nlink`, `i_size`, `i_mode`, `i_op`, `i_fop`
- **file_system_type** has `get_sb()` and `kill_sb()`. ONE per FS type.
- **NR_OPEN_DEFAULT = 64** (BITS_PER_LONG on 64-bit)

### Conceptual Understanding Only

- Why VFS uses function pointer tables (C-based OOP)
- Why FAT filesystems synthesize inodes in memory
- Temporal and spatial locality arguments for dcache
- Why `flush()` ≠ `release()` (flush on every close, release on last close)
- How dcache pins the icache (dentry holding d_inode keeps inode in RAM)

### Easy-to-Confuse Items

```
CONFUSION 1: dentry vs directory
  dentry = any path component (file OR directory)
  directory = inode with S_ISDIR set; its data contains other dentries

CONFUSION 2: file object vs inode
  inode = permanent, one per file, on-disk metadata
  file object = transient, one per open(), per-process view

CONFUSION 3: file_system_type vs vfsmount vs super_block
  file_system_type: one per FS type (e.g., "ext4")
  super_block: one per mounted filesystem instance
  vfsmount: one per mount point (links mount location to superblock)

CONFUSION 4: i_count vs i_nlink
  i_nlink = number of hard links (dentries pointing to inode)
  i_count = number of in-memory references (open file objects + dcache pins)

CONFUSION 5: flush() vs release() in file_operations
  flush() = called every time an fd is closed (even if f_count > 0)
  release() = called only when f_count reaches 0 (truly last close)

CONFUSION 6: ioctl vs unlocked_ioctl
  ioctl() = holds BKL, deprecated
  unlocked_ioctl() = no BKL, preferred; driver handles its own locking
```

### 10-Minute Pre-Interview Revision

```
1. VFS = abstraction layer, 4 objects, each has ops table
2. superblock: per-mount, on-disk or in-RAM, s_op dispatch
3. inode: per-file, on-disk metadata, i_nlink+i_count for deletion
4. dentry: per-path-component, in-memory only, 3 states, dcache
5. file: per-open, in-memory only, f_pos per object
6. file_system_type (1/type) vs vfsmount (1/mount)
7. files_struct (FDs) + fs_struct (root/cwd) + mnt_namespace
8. CLONE_FILES/CLONE_FS/CLONE_NEWNS = sharing vs isolation
9. write() path: syscall → vfs_write → f_op->write → page cache → block layer
10. Negative dentry, dcache LRU eviction, inode pinning by dentry
```

---

## SECTION 10: SPACED-REPETITION FLASHCARDS

### Beginner

Q: What does VFS stand for and what is its primary purpose?
A: Virtual Filesystem (also Virtual File Switch). Its primary purpose is to provide a uniform system call interface (`open`, `read`, `write`, `close`, etc.) that works across all filesystem types and storage media, abstracting away filesystem-specific implementation details from user-space programs.

---

Q: Name the four primary VFS objects.
A: superblock, inode, dentry, file (struct super_block, struct inode, struct dentry, struct file).

---

Q: What is an inode?
A: An in-memory (and on-disk) data structure that stores all metadata for a file: permissions, owner (uid/gid), size, timestamps (atime/mtime/ctime), hard link count, and pointers to data. It does NOT store the filename.

---

Q: What is a dentry?
A: A directory entry object — a kernel structure representing one component of a filesystem path. It maps a filename component to an inode. It is purely in-memory with no direct on-disk counterpart.

---

Q: What information does a struct file contain that a struct inode does not?
A: The current file position (`f_pos`), access mode for this open instance (`f_mode`), open flags (`f_flags`), and per-process/per-open-description state. The inode holds permanent metadata shared by all openers.

---

Q: What is the dcache?
A: The dentry cache — a subsystem that caches resolved dentry objects to speed up repeated path lookups. Consists of a hash table for fast lookup, an LRU list for eviction, and per-inode lists of used dentries.

---

Q: What is the difference between file_system_type and vfsmount?
A: `file_system_type` describes a type of filesystem (one per type, e.g., one for all ext4). `vfsmount` represents a specific mounted instance (one per mount point). You can have many `vfsmount` objects for the same `file_system_type`.

---

Q: What are the three dentry states?
A: Used (d_inode valid, d_count > 0, actively referenced), Unused (d_inode valid, d_count = 0, on LRU, evictable), Negative (d_inode = NULL, caches failed lookup, on LRU, evictable).

---

### Intermediate

Q: Under what two conditions is a file's inode (and data blocks) finally freed from disk?
A: When BOTH (1) `i_nlink == 0` (all hard links/directory entries removed) AND (2) `i_count == 0` (all open file descriptors closed) are simultaneously true.

---

Q: What is a negative dentry and why does the kernel cache it?
A: A negative dentry has `d_inode == NULL` and caches a failed path lookup. It is kept in the LRU to avoid repeated expensive disk I/O for paths that don't exist (e.g., a daemon repeatedly trying to open a missing config file). It returns `ENOENT` quickly from cache.

---

Q: What happens to a file's data if a process calls unlink() while another process has it open?
A: `unlink()` removes the dentry and decrements `i_nlink` to 0, but `i_count` remains > 0 because the second process holds an open file descriptor. The data is NOT deleted. The data is only freed when that process's `close()` causes `i_count` to reach 0.

---

Q: How do non-Unix filesystems like FAT operate with the VFS which requires inode objects?
A: Their VFS driver synthesizes inode objects in memory when files are accessed. FAT stores file metadata inline in directory entries; the driver reads this information and constructs a `struct inode` in RAM to satisfy VFS requirements. This construction happens on-the-fly with acceptable overhead.

---

Q: What is the difference between `flush()` and `release()` in file_operations?
A: `flush()` is called every time an fd is closed, even if the file object's `f_count` is still > 0 (e.g., after `dup()`). `release()` is called only when `f_count` reaches 0 — the truly final close. NFS uses `flush()` to report write errors on close.

---

Q: What does CLONE_NEWNS do and why is it significant?
A: `CLONE_NEWNS` creates a new, private copy of the mount namespace for the new process. Mounts/unmounts in the new namespace are invisible to the parent. This is the kernel mechanism underlying Linux container (Docker, LXC) filesystem isolation.

---

Q: Why does d_revalidate() exist in dentry_operations and when must it be implemented?
A: `d_revalidate()` checks whether a cached dentry is still valid (i.e., the underlying file/directory still exists on the server/disk in its expected state). Local filesystems (ext4) set it to NULL (dentries always valid). Network filesystems (NFS) MUST implement it because the server state can change independently of the client's dcache.

---

Q: What is the purpose of NR_OPEN_DEFAULT and what happens when exceeded?
A: `NR_OPEN_DEFAULT` (= `BITS_PER_LONG` = 64 on 64-bit) is the size of the static `fd_array` in `files_struct`. For the common case of ≤64 open files, this avoids heap allocation. If a process opens more files, the kernel allocates a dynamic `fdtable` and points `fdt` at it.

---

### Advanced

Q: Describe the complete call chain from write(fd, buf, len) in userspace to data on physical media.
A: `write()` syscall → `sys_write()` → `vfs_write()` → validate `file->f_mode & FMODE_WRITE` → call `file->f_op->write(file, buf, len, &f_pos)` (filesystem-specific) → write to page cache via address_space operations → mark pages dirty → pdflush/writeback threads call `writepage()` → submit bio to block layer → device driver → physical media.

---

Q: How does the dcache serve as an implicit front-end to the inode cache?
A: When a dentry is cached and has `d_inode` pointing to an inode, that dentry holds a reference (`i_count > 0`) on the inode. This prevents the inode from being evicted from the inode cache (icache). So as long as a path is in the dcache, its inode is guaranteed to be in the icache too — no re-reading from disk needed.

---

Q: What is the relationship between ioctl, unlocked_ioctl, and compat_ioctl?
A: `ioctl()`: legacy, called with Big Kernel Lock held — deprecated. `unlocked_ioctl()`: same as ioctl but without BKL; the driver handles its own synchronization; preferred for all new drivers. `compat_ioctl()`: provides 32-bit compatible ioctl for 64-bit kernels; must handle type size differences; new drivers using explicitly-sized types can point both `compat_ioctl` and `unlocked_ioctl` to the same function.

---

Q: If you call dup(fd), do the two FDs share f_pos? If you fork(), do parent and child share f_pos?
A: `dup(fd)` creates a new FD pointing to the SAME `struct file` — yes, they share `f_pos`. `fork()` without `CLONE_FILES` creates a copy of `files_struct` but the copied FDs point to the same `struct file` objects (with incremented `f_count`) — yes, they share `f_pos`. Only `open()` (creating a new `struct file`) gives an independent `f_pos`.

---

### Scenario-Based

Q: You are writing a network filesystem driver. A file exists in the dcache but has been deleted on the server. What VFS hook prevents serving stale data, and what must it do?
A: `d_op->d_revalidate()`. It is called by the VFS before using a dentry from the cache. For a deleted server file, `d_revalidate()` should return 0 (invalid), causing the VFS to invalidate and discard the dentry and trigger a fresh lookup. Without this, the filesystem would serve a stale negative or stale positive dentry indefinitely.

---

Q: You need to implement a custom filesystem that stores metadata in a database (not traditional inodes). What VFS requirement must you satisfy regarding inodes?
A: You must implement `super_operations->alloc_inode()` to allocate a `struct inode` and populate it from your database. Even though your on-disk format has no inodes, VFS requires that every file be represented by an in-memory `struct inode`. You typically embed `struct inode` in a larger filesystem-specific struct and use `container_of()` to get to your private data.

---

Q: A production server is running low on kernel memory. You notice slabtop shows enormous dentry_cache usage. What is likely happening and how do you address it?
A: Likely cause: a workload doing massive recursive directory traversal (e.g., `find`, backup software, antivirus) has populated the dcache with millions of dentries. Many may be negative (failed lookups) or unused. Address: (1) increase memory or reduce workload; (2) tune `/proc/sys/vm/vfs_cache_pressure` (default 100; higher values reclaim dcache more aggressively); (3) `echo 2 > /proc/sys/vm/drop_caches` for immediate relief (cache-cold penalty follows); (4) investigate if the workload is accessing non-existent paths in a loop (negative dentry storm).

---

## SECTION 11: KNOWLEDGE GRAPH

### Backward Dependencies (what Chapter 13 requires)

```
Chapter 13 (VFS) DEPENDS ON:
  ├── Slab Allocator (Ch.12)
  │     dentries, inodes, file objects are slab-allocated
  ├── Process Descriptor (task_struct)
  │     files, fs, nsproxy fields link process to VFS
  ├── Locking Primitives
  │     spinlock_t (dentry d_lock, inode i_lock)
  │     semaphore (inode i_sem, superblock s_lock)
  │     rwsemaphore (superblock s_umount)
  │     RCU (dentry d_rcu for lockless lookups)
  │     seqcount (i_size_seqcount)
  ├── Reference Counting
  │     atomic_t (inode i_count, file f_count, dentry d_count)
  ├── Linked Lists
  │     list_head used throughout for inode lists, dentry LRU, etc.
  └── Address Space / Page Cache
        inode->i_mapping connects VFS to page cache
```

### Forward Dependencies (what depends on Chapter 13)

```
Chapter 13 (VFS) IS REQUIRED BY:
  ├── Chapter 14 (Block I/O Layer)
  │     VFS sits above block I/O; filesystem writes flow down through VFS to block layer
  ├── Filesystem Implementations (ext4, btrfs, xfs, fat, nfs, tmpfs, procfs)
  │     All must implement VFS interfaces
  ├── Device Drivers (character, block)
  │     /dev files are VFS inodes; ioctl/read/write dispatch via file_operations
  ├── Network Filesystems (NFS, CIFS, FUSE)
  │     d_revalidate, network-aware inode operations
  ├── Security Modules (SELinux, AppArmor)
  │     Hook into VFS via i_security, f_security, s_security fields
  ├── Quota System
  │     dq_op, s_qcop in superblock; i_dquot in inode
  ├── inotify / dnotify / fanotify
  │     File change notifications via inode fields (inotify_watches, i_dnotify)
  ├── Memory Mapping (mmap)
  │     file_operations->mmap(), file->f_mapping -> page cache
  └── Containers / Namespaces
        mnt_namespace enables filesystem namespace isolation (cgroups, Docker)
```

### Cross-Subsystem Interactions

```
VFS <---> Page Cache (address_space, inode->i_mapping)
VFS <---> Block I/O Layer (via filesystem's submit_bio calls)
VFS <---> Scheduler (blocking I/O puts process to sleep via wait queues)
VFS <---> MM (slab allocator for objects; page cache for file data)
VFS <---> Security (LSM hooks on open, read, write, exec, mmap)
VFS <---> Quota (inode->i_dquot, superblock->s_dquot)
VFS <---> Notification (inotify/fanotify watch via inode)
VFS <---> Network (NFS/CIFS translate VFS ops to network RPC calls)
```

### Important Chains

```
open() call chain:
  sys_open → do_sys_open → do_filp_open → path_openat → 
  link_path_walk → [dcache lookup OR filesystem lookup] →
  inode_permission → f_op->open → fd_install → return fd

write() call chain:
  sys_write → vfs_write → rw_verify_area → f_op->write →
  generic_file_write → generic_file_buffered_write →
  address_space->write_begin/write_end → mark_inode_dirty →
  [writeback later: pdflush → submit_bio → block layer → driver → media]

Path resolution chain:
  "a/b/c" → start at CWD dentry →
  d_lookup("a") [dcache hit?] or i_op->lookup(inode, "a") →
  d_lookup("b") or i_op->lookup →
  d_lookup("c") or i_op->lookup →
  return final dentry/inode pair

Inode deletion chain:
  unlink() → dentry_unhash → inode_dec_link_count (i_nlink--) →
  [if i_nlink==0 && i_count==0] → drop_inode → delete_inode →
  [filesystem frees data blocks, bitmap updates] → destroy_inode
```

### Where Chapter 13 Sits in the Kernel Big Picture

```
User Space
    ↕ (system calls: open, read, write, close, stat, mkdir...)
┌─────────────────────────────────────────────────────┐
│              VFS Layer (Chapter 13)                  │
│  superblock ─ inode ─ dentry ─ file                 │
│  file_system_type ─ vfsmount                        │
│  files_struct ─ fs_struct ─ mnt_namespace           │
└─────────┬───────────────────────────────────────────┘
          ↓ (filesystem-specific operations)
┌─────────────────────────────────────────────────────┐
│     Concrete Filesystems (ext4, xfs, btrfs, nfs...) │
└─────────┬───────────────────────────────────────────┘
          ↓ (submit_bio, block device operations)
┌─────────────────────────────────────────────────────┐
│          Block I/O Layer (Chapter 14)                │
└─────────┬───────────────────────────────────────────┘
          ↓
┌─────────────────────────────────────────────────────┐
│         Device Drivers / Storage Hardware            │
└─────────────────────────────────────────────────────┘

Sideways interactions:
VFS ←→ Page Cache (MM)
VFS ←→ Security (LSM)
VFS ←→ Slab Allocator (Memory Management)
VFS ←→ Process Scheduler (blocking I/O)
VFS ←→ Namespace subsystem (containers)
```

---

## SECTION 12: FINAL RETENTION FRAMEWORK

### 5-Minute Review

Read and internalize this mental picture:

```
User calls write(fd, buf, len)
    ↓
Kernel looks up struct file via fd_array[fd] in current->files
    ↓
Calls file->f_op->write() — dispatched to the filesystem
    ↓
Filesystem writes to page cache (inode->i_mapping)
    ↓
Dirty pages flushed later to block device

The four VFS objects form a hierarchy:
  super_block (FS instance)
      └── inode (file metadata)
              └── dentry (path name → inode)
                      └── file (process open handle)

Each object has an ops table. Filesystem fills in the pointers.
Dentry cache (dcache): used | unused | negative — LRU eviction.
inode kept alive while dentry cached OR while file object open.
```

### 30-Minute Review

Work through these topics in order:

1. Draw the four VFS objects and their relationships from memory. Include which headers define them.
2. Write out the key fields of `struct inode` from memory (10 most important).
3. Describe the three dentry states and the dcache's three components.
4. Explain the complete lifecycle of a file: `open()` → `read()` → `write()` → `close()` at the kernel level, naming each struct touched.
5. Explain `file_system_type` vs `vfsmount` with a concrete example (3 ext4 mounts).
6. Explain `files_struct`, `fs_struct`, `mnt_namespace` and their CLONE flag relationships.
7. Trace through the inode deletion path (unlink + close).
8. Explain why FAT needs to fabricate inodes and how it does so.

### 2-Hour Deep Review

1. Read `include/linux/fs.h` completely: identify every field in `super_block`, `inode`, `file`, `file_operations`, `inode_operations`, `super_operations`.
2. Read `include/linux/dcache.h`: understand `struct dentry`, `struct dentry_operations`, `struct qstr`.
3. Read `fs/dcache.c`: trace `d_lookup()`, `d_alloc()`, `dput()`, `shrink_dcache_memory()`.
4. Read `fs/super.c`: trace `alloc_super()`, `generic_shutdown_super()`, `sync_supers()`.
5. Read `fs/inode.c`: trace `iget_locked()`, `iput()`, `evict_inode()`.
6. Read `fs/open.c`: trace `do_filp_open()` — this is the heart of the open() system call.
7. Read `fs/namei.c`: trace `link_path_walk()` to understand path resolution.
8. Compare two filesystem implementations: `fs/ext4/super.c` (disk-based) vs `fs/proc/inode.c` (pseudo-FS) to see how differently VFS interfaces can be implemented.

### Source Code Exploration Tasks (Specific and Practical)

**Task 1: Find how ext4 allocates its inodes**
```
File: fs/ext4/super.c
Function: ext4_alloc_inode()
Note: It allocates ext4_inode_info (which EMBEDS struct inode) via kmem_cache_alloc
Use container_of() to get from struct inode back to ext4_inode_info
```

**Task 2: Trace a negative dentry creation**
```
File: fs/namei.c
Function: do_last() or path_openat()
When lookup() returns NULL or -ENOENT, trace how a negative dentry is allocated
via d_alloc() and added via d_add(dentry, NULL)
```

**Task 3: Understand dcache LRU eviction**
```
File: fs/dcache.c
Function: shrink_dentry_list() (or prune_dcache_sb() in older kernels)
Trace how entries are removed from the LRU tail and freed
```

**Task 4: Find where CLONE_NEWNS is handled**
```
File: kernel/fork.c + fs/namespace.c
Function: copy_namespaces() in kernel/fork.c calls copy_mnt_ns() in fs/namespace.c
Trace how the new namespace gets a copy of the parent's mount list
```

**Task 5: Find where file_operations.write is dispatched**
```
File: fs/read_write.c
Function: vfs_write()
Trace from vfs_write() through f_op->write to see the dispatch
```

**Task 6: Understand how mount flags are checked**
```
File: fs/namei.c
Look for MNT_NOEXEC, MNT_NOSUID checks during exec and inode_permission()
```

---

## SECTION 13: WHAT I MUST REMEMBER FOREVER

### Most Important Concepts

1. **VFS is an object-oriented abstraction layer in pure C.** Four primary objects (superblock, inode, dentry, file), each with a function-pointer operations table. Filesystems implement the interfaces; VFS dispatches.

2. **The four objects form a chain:** superblock contains the filesystem → inode contains file metadata → dentry maps a name to an inode → file object represents a process's open instance.

3. **Dentry vs inode distinction:** dentry is a name (in-memory only, path component), inode is metadata (on-disk or synthesized). Hard links = multiple dentries, one inode. An inode is deleted only when `i_nlink == 0 AND i_count == 0`.

4. **dcache design:** hash table for fast lookup, LRU for eviction (oldest at tail), negative dentries cache failed lookups. Cached dentries pin inodes in RAM (implicit icache).

5. **file_system_type is ONE per FS type; vfsmount is ONE per mounted instance.** Do not confuse them.

6. **Per-process VFS:** `files_struct` (FD table), `fs_struct` (root+CWD), `mnt_namespace` (mount view). `CLONE_NEWNS` creates container isolation.

### Most Interview-Relevant Facts

- The complete write() path: syscall → vfs_write → f_op->write → page cache → writeback → block layer → hardware
- Inode deletion: `i_nlink == 0 AND i_count == 0` BOTH required
- Negative dentry: `d_inode == NULL`, caches ENOENT, in LRU, evictable
- `dup()` / `fork()` SHARE `f_pos` (same `struct file`); `open()` creates new `struct file` with independent `f_pos`
- `unlocked_ioctl()` is the correct modern implementation (not `ioctl()` which holds BKL)
- `CLONE_NEWNS` = new mount namespace = container filesystem isolation
- `d_revalidate()` is MANDATORY for network filesystems
- Non-Unix FSes (FAT, NTFS) must synthesize inode objects in memory

### Common Conceptual Traps

```
TRAP 1: "dentry == directory"
  WRONG. A dentry is ANY path component. /home/alice/file.c has
  4 dentries: /, home, alice, file.c — all four are dentries.

TRAP 2: "deleting a file frees its data immediately"
  WRONG. Data is freed only when i_nlink==0 AND i_count==0.
  An open file with i_nlink=0 keeps its data until closed.

TRAP 3: "each filesystem has its own file_system_type"
  CORRECT, but: "each MOUNT has its own file_system_type" is WRONG.
  One file_system_type exists per FS type regardless of mount count.

TRAP 4: "the file object is dirty when data is written"
  WRONG. The file object has no dirty flag. The INODE is dirty.
  The file object just tracks f_pos and mode.

TRAP 5: "ioctl() should be implemented in new drivers"
  WRONG. unlocked_ioctl() should be implemented. ioctl() holds BKL,
  which was removed in kernel 2.6.39.

TRAP 6: "CLONE_NEWNS creates a new empty namespace"
  WRONG. CLONE_NEWNS COPIES the parent's namespace. The new process
  starts with all parent's mounts visible, then can diverge.
```

### One-Liner Mental Hooks

```
VFS:          "The universal translator between programs and filesystems."
superblock:   "The filesystem's birth certificate — one per mount."
inode:        "The file's permanent ID card. Names are on the door, not the card."
dentry:       "A breadcrumb: any path piece, cached in RAM, maps names to inodes."
dcache:       "The breadcrumb cache. Negative breadcrumbs remember dead ends."
file object:  "Your personal bookmark in the shared library book."
file_system_type: "The blueprint — one per FS type, not per mount."
vfsmount:     "The building constructed from the blueprint — one per mount point."
files_struct: "Your personal file cabinet with 64 default drawers."
CLONE_NEWNS:  "Your own private listing of what buildings exist. The container's key."
unlocked_ioctl: "ioctl without the global lock. Always use this one."
negative dentry: "A 'NOT HERE' sign cached in RAM to save disk trips."
i_nlink == 0 AND i_count == 0: "The only time a file truly dies."
```

---

*Study notes generated for Linux Kernel Development, Chapter 13: The Virtual Filesystem.*
*Source text: Robert Love, "Linux Kernel Development," 3rd Edition.*
*Based on kernel version discussed in text (approximately 2.6.x series).*
