---
title: "Syscall command 'BPF_RAW_TRACEPOINT_OPEN'"
description: "This page documents the 'BPF_RAW_TRACEPOINT_OPEN' eBPF syscall command, including its definition, usage, program types that can use it, and examples."
---
# BPF Syscall `BPF_RAW_TRACEPOINT_OPEN` command

<!-- [FEATURE_TAG](BPF_RAW_TRACEPOINT_OPEN) -->

[:octicons-tag-24: v4.17](https://github.com/torvalds/linux/commit/c4f6699dfcb8558d138fe838f741b2c10f416cf9)

[:octicons-tag-24: v6.10](http://github.com/torvalds/linux/commit/68ca5d4eebb8c4de246ee5f634eee26bc689562d)

<!-- [/FEATURE_TAG] -->
  
The `BPF_RAW_TRACEPOINT_OPEN` command attaches a loaded eBPF program to a raw tracepoint identified by its name. Raw tracepoint programs receive the kernel tracepoint arguments in their raw form.
 
The program must be of type [BPF_PROG_TYPE_RAW_TRACEPOINT](../program-type/BPF_PROG_TYPE_RAW_TRACEPOINT.md).
 
## Return type
 
This command returns a file descriptor (positive integer) associated with the raw tracepoint attachment, or an error number if the attachment failed.
 
Closing the returned file descriptor detaches the program from the raw tracepoint.
 
## Attributes

```c
union bpf_attr {
     struct {
         __u64 name;
         __u32 prog_fd;
         __u32 :32;
         __aligned_u64 cookie;
     } raw_tracepoint;
 };
```
 
### `name`
 
This attribute specifies a pointer to a null-terminated string containing the name of the raw tracepoint to attach to.
 
### `prog_fd`
 
This attribute specifies the file descriptor of an already loaded eBPF program. The program must be of type `BPF_PROG_TYPE_RAW_TRACEPOINT`.
 
### `cookie`
 
This attribute specifies an optional 64-bit value associated with the attachment. BPF programs can retrieve this value using the [bpf_get_attach_cookie](../helper-function/bpf_get_attach_cookie.md) helper.
 
Support for raw tracepoint attach cookies was introduced in Linux 6.10.
 
Raw tracepoint arguments do not have stable ABI guarantees, so their types and meanings may change between kernel versions.
