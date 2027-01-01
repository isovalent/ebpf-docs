# BTF

BTF (BPF Type Format) is a metadata format used to describe types and other information related to BPF programs and maps. It initially described data types and was later extended to include function information and source code line information.

This information is used by BPF tooling for map visualization, function signatures, annotated translated instructions, JIT-compiled code, and verifier logs.

The BTF specification consists of two main parts:

* BTF Kernel API: Defines the interface between user space and the kernel. The kernel validates BTF information before using it.
* BTF ELF File Format: Defines how BTF information is stored in ELF object files and interpreted by user space loaders such as libbpf.

## BTF ELF sections

BTF information is commonly stored in two ELF sections:

* `.BTF`: Contains type information and the associated string table.
* `.BTF.ext`: Contains additional information, including function information, source line information, and CO-RE relocation records.

The `.BTF` section provides type information used by the kernel and BPF tooling, while `.BTF.ext` provides additional information that loaders process before loading BPF programs.

## BTF and DWARF

BTF was introduced as a more compact alternative to DWARF debug information. It uses a deduplication algorithm to reduce redundant type information while retaining the information required by BPF programs and tooling.

For more information about the deduplication algorithm, see [BTF deduplication].

[BTF deduplication]: https://nakryiko.com/posts/btf-dedup/
