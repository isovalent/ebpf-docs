# ELF (Executable Link-able Format)

!!! example "Docs could be improved"
    This part of the docs is incomplete, contributions are very welcome

# ELF (Executable and Link-able Format)

ELF is a standard file format used by Unix-like operating systems for executable files, relocatable object files, shared libraries, and core dumps.

In eBPF, compilers such as Clang generate ELF object files containing compiled BPF instructions and additional information required by user space loaders. This information includes program sections, map definitions, symbols, relocation entries, and BTF metadata.

The loader processes the ELF object to identify programs, create maps, resolve references, and prepare programs for loading into the kernel.

## ELF sections

ELF sections organize the contents of an object file. Some sections commonly found in eBPF ELF objects include:

* `xdp`, `kprobe`, `tracepoint`, etc.: Contain BPF program instructions. Their names are interpreted by loaders to determine the program type and attachment information.
* `.text`: Contains executable code, including functions and subprograms.
* `.maps`: Contains BTF-style map definitions.
* `maps`: Used for legacy map definitions.
* `license`: Contains the license string associated with the BPF program.
* `.BTF`: Contains BPF Type Format metadata.
* `.BTF.ext`: Contains function information, source line information, and CO-RE relocation information.

The sections present in an ELF object depend on the program and compiler options. Their interpretation also depends on the loader.

## ELF relocations

Relocation entries describe references in the compiled object file that need to be resolved before loading. For example, a BPF program can reference a map or another function.

The loader processes these entries to resolve references and prepare the BPF instructions for loading. Relocations are also used by [BPF CO-RE](core.md) to adjust references to kernel data structures using BTF information from the target kernel.
