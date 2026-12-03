---
title: "Map Type 'BPF_MAP_TYPE_RHASH'"
description: "This page documents the resizable BPF_MAP_TYPE_RHASH eBPF map type."
---
# Map type `BPF_MAP_TYPE_RHASH`

<!-- [FEATURE_TAG](BPF_MAP_TYPE_RHASH) -->
[:octicons-tag-24: v7.2](https://github.com/torvalds/linux/commit/16b4d3e2fb24aac3e68a8d86e3bc5e302e1b5cb7)
<!-- [/FEATURE_TAG] -->

`BPF_MAP_TYPE_RHASH` is a general-purpose hash map whose bucket table grows and shrinks as entries are added and removed. Like [`BPF_MAP_TYPE_HASH`](BPF_MAP_TYPE_HASH.md), it stores key/value pairs shared between CPUs, but it uses the kernel's resizable hash table and allocates entries on demand. This can be useful when the number of entries varies substantially over the map's lifetime.

## Attributes

* [`key_size`](../syscall/BPF_MAP_CREATE.md#key_size) and [`value_size`](../syscall/BPF_MAP_CREATE.md#value_size) must both be nonzero. The key size cannot exceed 65535 bytes; the combined key and value size is also subject to the kernel's allocation limits.
* [`max_entries`](../syscall/BPF_MAP_CREATE.md#max_entries) must be between 1 and `2^31`, inclusive. It limits the number of entries, not the initial table size. Inserting a new key into a full map fails with `-E2BIG`; existing keys can still be updated.
* [`map_extra`](../syscall/BPF_MAP_CREATE.md#map_extra) is an initial element count hint used to size the bucket table. Zero selects the <nospell>rhashtable</nospell> default. The hint must not exceed either `max_entries` or 65535, and the upper 32 bits must be zero. It is not a reservation or a capacity limit.

If BTF types are supplied, a key type must be specified. Values can contain supported special fields such as BPF spin locks, timers, and kernel pointers; BPF list heads and red-black tree roots are not supported in `RHASH` values.

## Syscall commands

The following syscall commands work with this map type:

* [`BPF_MAP_LOOKUP_ELEM`](../syscall/BPF_MAP_LOOKUP_ELEM.md)
* [`BPF_MAP_LOOKUP_AND_DELETE_ELEM`](../syscall/BPF_MAP_LOOKUP_AND_DELETE_ELEM.md)
* [`BPF_MAP_UPDATE_ELEM`](../syscall/BPF_MAP_UPDATE_ELEM.md)
* [`BPF_MAP_DELETE_ELEM`](../syscall/BPF_MAP_DELETE_ELEM.md)
* [`BPF_MAP_GET_NEXT_KEY`](../syscall/BPF_MAP_GET_NEXT_KEY.md)
* [`BPF_MAP_LOOKUP_BATCH`](../syscall/BPF_MAP_LOOKUP_BATCH.md)
* [`BPF_MAP_LOOKUP_AND_DELETE_BATCH`](../syscall/BPF_MAP_LOOKUP_AND_DELETE_BATCH.md)
* [`BPF_MAP_UPDATE_BATCH`](../syscall/BPF_MAP_UPDATE_BATCH.md)
* [`BPF_MAP_DELETE_BATCH`](../syscall/BPF_MAP_DELETE_BATCH.md)

Batch lookup and lookup-and-delete use a cursor containing a key; allocate at least `key_size` bytes for each cursor buffer. If the next cursor key is no longer present, the next batch call returns `-EAGAIN`; restart with a null `in_batch` cursor. A final batch can return `-ENOENT` while still returning entries in `count`.

Iteration is not a snapshot. Concurrent insertion, deletion, or resizing may cause [`bpf_for_each_map_elem`](../helper-function/bpf_for_each_map_elem.md) to miss or revisit entries. Under sustained resizing, iteration may not terminate; a callback can stop it after a bounded number of visits. The map also supports BPF map element iterators.

## Helper functions

The following helper functions work with this map type, subject to program type restrictions:

<!-- DO NOT EDIT MANUALLY -->
<!-- [MAP_HELPER_FUNC_REF] -->
 * [`bpf_for_each_map_elem`](../helper-function/bpf_for_each_map_elem.md)
 * [`bpf_map_delete_elem`](../helper-function/bpf_map_delete_elem.md)
 * [`bpf_map_lookup_elem`](../helper-function/bpf_map_lookup_elem.md)
 * [`bpf_map_update_elem`](../helper-function/bpf_map_update_elem.md)
<!-- [/MAP_HELPER_FUNC_REF] -->

## Flags

* [`BPF_F_NO_PREALLOC`](../syscall/BPF_MAP_CREATE.md#bpf_f_no_prealloc) is mandatory. Entries are allocated on demand.
* [`BPF_F_RDONLY`](../syscall/BPF_MAP_CREATE.md#bpf_f_rdonly) and [`BPF_F_WRONLY`](../syscall/BPF_MAP_CREATE.md#bpf_f_wronly) restrict syscall access.
* [`BPF_F_RDONLY_PROG`](../syscall/BPF_MAP_CREATE.md#bpf_f_rdonly_prog) and [`BPF_F_WRONLY_PROG`](../syscall/BPF_MAP_CREATE.md#bpf_f_wronly_prog) restrict BPF program access.
* [`BPF_F_NUMA_NODE`](../syscall/BPF_MAP_CREATE.md#bpf_f_numa_node) is accepted, but the `RHASH` allocator does not use the requested node for its table or element allocations.

`BPF_F_ZERO_SEED` and `BPF_F_NO_COMMON_LRU` are not supported.

## Example

```c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

struct {
	__uint(type, BPF_MAP_TYPE_RHASH);
	__uint(map_flags, BPF_F_NO_PREALLOC);
	__uint(max_entries, 1024);
	__type(key, __u32);
	__type(value, __u64);
} counts SEC(".maps");
```

## Kernel sources

* [`RHASH` implementation and map operations](https://github.com/torvalds/linux/blob/v7.3/kernel/bpf/hashtab.c)
* [`map_extra` definition](https://github.com/torvalds/linux/blob/v7.3/include/uapi/linux/bpf.h)
* [`RHASH` selftests](https://github.com/torvalds/linux/blob/v7.3/tools/testing/selftests/bpf/prog_tests/rhash.c)
