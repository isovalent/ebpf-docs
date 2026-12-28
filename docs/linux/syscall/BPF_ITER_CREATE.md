---
title: "Syscall command 'BPF_ITER_CREATE'"
description: "This page documents the 'BPF_ITER_CREATE' eBPF syscall command, including its definition, usage, program types that can use it, and examples."
---
# BPF Syscall `BPF_ITER_CREATE` command

\<!-- [FEATURE_TAG]\(BPF_ITER_CREATE) -->

[:octicons-tag-24: v5.8](https://github.com/torvalds/linux/commit/ac51d99bf81caac8d8881fe52098948110d0de68)

\<!-- [/FEATURE_TAG] -->

The `BPF_ITER_CREATE` command creates an iterator from an existing BPF iterator link and returns a file descriptor that can be used to read the iterator output.

The iterator link must have been previously created using `BPF_LINK_CREATE`.

## Return type

This command returns a file descriptor (positive integer) associated with the iterator, or an error number if the iterator could not be created.

## Attributes

```c
union bpf_attr {
    struct {
        __u32 link_fd;
        __u32 flags;
    } iter_create;
};
```

### `link_fd`

This attribute specifies the file descriptor of the BPF iterator link created using `BPF_LINK_CREATE`.

### `flags`

This attribute specifies additional flags for iterator creation. Currently, this field must be set to `0`.

