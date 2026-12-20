---
title: "Libbpf userspace function 'bpf_program__attach_xdp'"
description: "This page documents the 'bpf_program__attach_xdp' libbpf userspace function, including its definition, usage, and examples."
---
# Libbpf userspace function `bpf_program__attach_xdp`

<!-- [LIBBPF_TAG] -->
[:octicons-tag-24: 0.1.0](https://github.com/libbpf/libbpf/releases/tag/v0.1.0)
<!-- [/LIBBPF_TAG] -->

Attach a [`BPF_PROG_TYPE_XDP`](../../../linux/program-type/BPF_PROG_TYPE_XDP.md) program to a network interface.

## Definition

`#!c struct bpf_link * bpf_program__attach_xdp(const struct bpf_program *prog, int ifindex);`

**Parameters**

- `prog`: BPF program to attach
- `ifindex`: index of the network interface to attach the program to

**Return**

Reference to the newly created BPF link; or `NULL` is returned on error, error code is stored in [`errno`](https://man7.org/linux/man-pages/man3/errno.3.html)

## Usage

Pass a loaded XDP program and the network interface index returned by [`if_nametoindex`](https://man7.org/linux/man-pages/man3/if_nametoindex.3.html) to `bpf_program__attach_xdp`.
The program detaches when the last reference to the returned BPF link is released.

### Example

This example assumes that `prog` points to a loaded XDP program and `eth0` is the name of an existing network interface.
Call [`bpf_link__destroy`](bpf_link__destroy.md) to release the link when you no longer need the program attached.

```c
#include <bpf/libbpf.h>
#include <net/if.h>
#include <stdio.h>

int main() {
    // ...

    // after loading prog
    unsigned int ifindex = if_nametoindex("eth0");
    if (ifindex == 0) {
        perror("if_nametoindex");
        return 1;
    }

    struct bpf_link *link = bpf_program__attach_xdp(prog, ifindex);
    if (!link) {
        perror("bpf_program__attach_xdp");
        return 1;
    }

    // ...

    int err = bpf_link__destroy(link);

    // ...
}
```
