---
title: "Helper Function 'bpf_redirect_peer'"
description: "This page documents the 'bpf_redirect_peer' eBPF helper function, including its definition, usage, program types that can use it, and examples."
---
# Helper function `bpf_redirect_peer`

<!-- [FEATURE_TAG](bpf_redirect_peer) -->
[:octicons-tag-24: v5.10](https://github.com/torvalds/linux/commit/9aa1206e8f48222f35a0c809f33b2f4aaa1e2661)
<!-- [/FEATURE_TAG] -->

## Definition

> Copyright (c) 2015 The Libbpf Authors. All rights reserved.


<!-- [HELPER_FUNC_DEF] -->
Redirect the packet to another net device of index _ifindex_. This helper is somewhat similar to **bpf_redirect**(), except that the redirection happens to the _ifindex_' peer device. The helper is currently only supported for tc BPF program types for veth and netkit target device types. The peer device must reside in a different network namespace.

By default, when _flags_ is 0, the netns switch takes place from ingress to ingress without going through the CPU's backlog queue. In this mode, the helper is only supported on the ingress hook of devices.

<!-- [FEATURE_TAG](bpf_redirect_peer) -->
[:octicons-tag-24: v7.2](https://github.com/torvalds/linux/commit/509ca545d425512f83ca70093f6d836ec8ab5bd1)
<!-- [/FEATURE_TAG] -->
The **BPF_F_EGRESS** value in _flags_ tells **bpf_redirect_peer**() to emit the packet in the *egress* direction of the peer device. This can be a useful alternative to **bpf_redirect**() with `BPF_F_INGRESS` when using netkit, allowing you to emit traffic from another namespace such that it is processed by the netkit peer device's BPF attachment.

### Returns

The helper returns **TC_ACT_REDIRECT** on success or **TC_ACT_SHOT** on error.

`#!c static long (* const bpf_redirect_peer)(__u32 ifindex, __u64 flags) = (void *) 155;`
<!-- [/HELPER_FUNC_DEF] -->

## Usage

!!! example "Docs could be improved"
    This part of the docs is incomplete, contributions are very welcome

!!! note
    [:octicons-tag-24: v6.15](https://github.com/torvalds/linux/commits/c4327229948879814229b46aa26a750718888503)
    With this patch, `bpf_redirect_peer` now calls `skb_scrub_packet`. `pkt_type` is set to `PACKET_HOST` by default.

### Program types

This helper call can be used in the following program types:

<!-- DO NOT EDIT MANUALLY -->
<!-- [HELPER_FUNC_PROG_REF] -->
 * [`BPF_PROG_TYPE_SCHED_ACT`](../program-type/BPF_PROG_TYPE_SCHED_ACT.md)
 * [`BPF_PROG_TYPE_SCHED_CLS`](../program-type/BPF_PROG_TYPE_SCHED_CLS.md)
<!-- [/HELPER_FUNC_PROG_REF] -->

### Example

```c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

SEC("tc/ingress") // redirect_peer works only on ingress direction
int bpf_redirect_peer_example(struct __sk_buff *skb) {
    __u32 if_index = 2; // interface index to redirect to

    // kernel version < 6.15,
    // you must explicitly call bpf_skb_change_type to update the pkt_type.
    return bpf_redirect_peer(if_index, 0);
}

char LICENSE[] SEC("license") = "Dual BSD/GPL";
```
