# Loader

An eBPF loader is a user space component responsible for loading BPF programs into the kernel. It processes compiled BPF object files, prepares the required kernel objects, and loads programs using the `bpf()` system call.

Loaders can use libraries such as [libbpf] to handle ELF parsing, map creation, relocation processing, and program loading.

## Loading process

When loading an eBPF ELF object, a loader generally performs the following operations:

* Opens and parses the ELF object to identify BPF programs, maps, and metadata.
* Creates the maps defined in the object.
* Processes relocation entries to resolve references to maps, functions, and other symbols.
* Loads BPF programs into the kernel using the `BPF_PROG_LOAD` command.
* Attaches the programs to their intended hooks when required.

During program loading, the kernel verifier checks whether the program is safe to execute. The verifier checks properties such as memory access, register usage, and control flow.

## Libbpf

[libbpf] is a commonly used library for developing and loading eBPF programs. It provides APIs to open BPF ELF objects, load programs, create maps, and attach programs to supported kernel hooks.

The `bpf_object__open_file()` function opens an ELF object, while `bpf_object__load()` loads its programs and maps into the kernel.

[libbpf]: https://github.com/libbpf/libbpf
