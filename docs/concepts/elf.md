# ELF (Executable and Linkable Format)

## What is ELF
ELF (Executable and Linkable Format) is a standard file format for compiled code, used by Linux, Android, the BSDs, <nospell>Solaris</nospell> and many embedded systems. Programs, shared libraries and the object files produced by a compiler can all be ELF files. An ELF file stores its contents in named sections, along with tables that describe where everything is.

eBPF programs written in C are compiled into ELF object files (`.o`). A [loader](loader.md) in userspace reads the file and passes its contents to the kernel with the `bpf()` syscall. A loader can be a command-line tool, such as `bpftool`, `ip` or `tc`, or an application that uses a loader library, such as `libbpf`.

An eBPF object file has three main parts:

- **ELF header:** a summary of the whole file
- **Sections:** the contents, such as bytecode, data and type information
- **Section header table:** a list describing each section

## ELF header
The ELF header is a 64-byte summary at the start of the file. It identifies the file type and target machine, and gives the location of the section header table. The [`elf(5)` man page](https://man7.org/linux/man-pages/man5/elf.5.html) describes every field.

## Program header
Program headers tell an operating system how to load an executable or shared library into memory. eBPF object files normally have none, because they are never executed directly. A loader passes the bytecode to the kernel, which decides where to place it.

## Sections
Sections are stored in the file one after another, using the **section header table** as an index to where each section starts within the ELF file. The table is an array of `Elf64_Shdr` structures, one per section. The `e_shoff` field in the ELF header gives its offset in the file.

Example of an ELF file layout:
```
  offset
  0x000   ELF header              one, for the whole file
          --------------------------------------------------
  0x040   xdp                     code           \
  0x070   .rodata                 data            |  the SECTIONS
  0x07c   license                 data            |  (the contents)
   ...    .BTF, .debug_*, ...                     |
  0xceb   .strtab                 section names  /
          --------------------------------------------------
  0xde8   SECTION HEADER TABLE    (descriptions, 64 bytes each)
            [0] empty
            [1] .strtab    at 0xceb, size 0xfc
            [2] .text      at 0x040, size 0
            [3] xdp        at 0x040, size 0x30
            ...
            [25] .symtab   at 0x868, size 0x150
```

## Example: inspecting an object file

The output in this example is from clang 18.1.3. Offsets and sizes may differ with other versions.

A minimal XDP program `hello.bpf.c`:
```c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

// Places the hello function in a section named "xdp".
// The argument tells the loader that it is an XDP program.
SEC("xdp")
int hello(struct xdp_md *ctx)
{
    bpf_printk("hello world");
    return XDP_PASS;
}

char LICENSE[] SEC("license") = "GPL";
```

!!! note
    The `license` section is required here because `bpf_printk` uses the `bpf_trace_printk` helper, which is only available to programs with a GPL-compatible license. Without it the program still compiles, but the verifier rejects it at load time.

Compile it:

```sh
clang -O2 -g -target bpf -c hello.bpf.c -o hello.bpf.o
```

!!! note
    `-target bpf` produces eBPF bytecode instead of code for the host CPU, and `-g` generates the `.BTF` and `.BTF.ext` sections. On Debian and Ubuntu, if the compiler cannot find `asm/types.h`, add `-I/usr/include/$(uname -m)-linux-gnu`.

Use `llvm-readelf -h hello.bpf.o` to display the ELF header:
```
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              REL (Relocatable file)
  Machine:                           EM_BPF
  Version:                           0x1
  Entry point address:               0x0
  Start of program headers:          0 (bytes into file)
  Start of section headers:          3560 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           0 (bytes)
  Number of program headers:         0
  Size of section headers:           64 (bytes)
  Number of section headers:         26
  Section header string table index: 1
```

Use `llvm-readelf -S hello.bpf.o` to list the sections. There is one section header for each section. The table shows the main ones and leaves out the `.debug_*` sections, which hold debug info that is not loaded into the kernel, and a few others.

| Section    | Type       | Offset  | Size    | Flags | Contents                                                                                                               |
| ---------- | ---------- | ------- | ------- | ----- | ---------------------------------------------------------------------------------------------------------------------- |
| `.text`    | `PROGBITS` | `0x40`  | `0x00`  | `AX`  | Empty, because `SEC("xdp")` placed the only function in `xdp`. With size 0, the next section starts at the same offset |
| `xdp`      | `PROGBITS` | `0x40`  | `0x30`  | `AX`  | Bytecode of `hello`: 6 instruction slots of 8 bytes each                                                               |
| `.relxdp`  | `REL`      | `0x9b8` | `0x10`  | `I`   | One relocation for `xdp`: the reference to the string in `.rodata`                                                     |
| `.rodata`  | `PROGBITS` | `0x70`  | `0x0c`  | `A`   | `"hello world"` and its null terminator                                                                                |
| `license`  | `PROGBITS` | `0x7c`  | `0x04`  | `WA`  | `"GPL"` and its null terminator                                                                                        |
| `.BTF`     | `PROGBITS` | `0x448` | `0x274` |       | Type information                                                                                                       |
| `.BTF.ext` | `PROGBITS` | `0x6bc` | `0x60`  |       | Function and line information                                                                                          |
| `.symtab`  | `SYMTAB`   | `0x868` | `0x150` |       | Symbol table                                                                                                           |
| `.strtab`  | `STRTAB`   | `0xceb` | `0xfc`  |       | Names of symbols and sections                                                                                          |

!!! note
    The flags show how each section is used: `AX` (allocated, executable) is code, `A` is read-only data and `WA` is writable data. `I` marks a relocation section that refers to another section.

## Maps

A program defines its maps in the `.maps` section:

```c
struct {
    __uint(type, BPF_MAP_TYPE_ARRAY);
    __uint(max_entries, 1);
    __type(key, __u32);
    __type(value, __u64);
} counter SEC(".maps");
```

The map's settings are stored as type information in the [`.BTF`](btf.md) section, not in `.maps` itself, so the program must be compiled with `-g`.

Each instruction that uses `counter` is recorded as a [relocation](https://docs.kernel.org/bpf/llvm_reloc.html). The loader creates the map, then writes the map's file descriptor into each of those instructions.

## Other eBPF sections

The section name of a program tells the loader its type, and can also include where to attach it, as in `SEC("tracepoint/<category>/<name>")`. The [libbpf documentation](https://docs.kernel.org/bpf/libbpf/program_types.html) lists the names it supports. See also [`SEC`](../ebpf-library/libbpf/ebpf/SEC.md).

Larger programs often use sections that the example leaves empty or does not have:

| Section         | Contents                                                                                                                                                                                                                                                             |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `.data`, `.bss` | Writable global and static variables. `.data` holds initialized variables and `.bss` holds uninitialized or zero-initialized ones. The loader [creates a map](../ebpf-library/libbpf/userspace/bpf_map__initial_value.md) for each section, as it does for `.rodata` |
| `.text`         | [Functions](../linux/concepts/functions.md) without a `SEC()`. The loader copies each one into every program that calls it                                                                                                                                           |
| `.kconfig`      | Variables marked with [`__kconfig`](../ebpf-library/libbpf/ebpf/__kconfig.md). The loader sets them from the kernel's configuration                                                                                                                                  |
| `.ksyms`        | Kernel symbols marked with [`__ksym`](../ebpf-library/libbpf/ebpf/__ksym.md). The loader looks up each symbol in the running kernel                                                                                                                                  |
| `.struct_ops`   | Structures of function pointers that let eBPF programs implement a kernel interface. The loader creates a [struct ops](../linux/program-type/BPF_PROG_TYPE_STRUCT_OPS.md) map for each one                                                                           |

`.kconfig` and `.ksyms` are not actual sections in the file, `llvm-readelf -S` does not list them. They are names recorded in `.BTF`, which tell the loader to get the values of those symbols from the running kernel.

## How loaders use the ELF file

Placing a function in a section does not run it. A [loader](loader.md) reads the ELF file, uses its sections to prepare the program and its maps, and passes them to the kernel, which verifies the program. The program runs only once it is attached to a hook.

| In the ELF file    | Used for                                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Section name `xdp` | Choosing the [program type](../linux/program-type/BPF_PROG_TYPE_XDP.md)                                                                     |
| Contents of `xdp`  | The bytecode given to the kernel                                                                                                            |
| `.relxdp`          | Patching the bytecode before loading                                                                                                        |
| `.rodata`          | Contents of a read-only map                                                                                                                 |
| `.maps`            | Finding which maps to create; their settings are in `.BTF`                                                                                  |
| `license`          | Deciding whether GPL-only helpers are allowed                                                                                               |
| `.BTF`, `.BTF.ext` | Type, function and line information, and [CO-RE](core.md) relocations, which the loader uses to adjust field offsets for the running kernel |
