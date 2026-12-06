# 1. Toolchain & Build Environment

- **Host Architecture:** x86_64 Linux
- **Target Architecture:** AArch64 (64-bit ARM Linux)
- **Toolchain Prefix:** `aarch64-linux-`
- **Dynamic Linker / Interpreter:** `/lib/ld-linux-aarch64.so.1`

# 2. Reproducible Build & Host-Side Verification Commands

Run the following commands in order from the `hello-shared/` project directory (ensure the Bootlin toolchain `bin/` directory is in your `PATH`):

```bash
export CROSS_COMPILE=aarch64-linux-
make clean
make
file hello libmessage.so
${CROSS_COMPILE}readelf -d hello
${CROSS_COMPILE}readelf -d libmessage.so
${CROSS_COMPILE}readelf -s hello | grep -E "print_message|puts|printf"
${CROSS_COMPILE}readelf -s libmessage.so | grep -E "print_message|puts|printf"
```

# 3. Homework Questions

## Position-Independent Code

- **Compiler option:** `-fPIC` (Position-Independent Code).
- **Why it is used:** Shared libraries can be loaded at arbitrary virtual memory addresses at runtime. `-fPIC` instructs the compiler to emit relative addressing, instead of hardcoded absolute memory addresses, allowing a single physical copy of the library's code pages in RAM to be safely mapped into multiple processes without relocation patching.

## Cross-Compilation vs. Host Execution

- **Why `hello` cannot run natively on the x86_64 PC:** Compilation translates C source code into machine-specific binary opcodes and ABI calling conventions. Because `hello` was compiled for **ARM aarch64**, an x86_64 host processor cannot decode ARM64 machine instructions, and the host kernel rejects direct execution (`Exec format error`).

## Dynamic Linkage Inspection

- **`NEEDED` entry in `hello`:** `Shared library: [libmessage.so]` (alongside `Shared library: [libc.so.6]`).
- **`print_message` symbol definition vs. reference:**
  - In `hello`, `print_message` is **undefined** (`Ndx: UND`), recording an external symbol dependency to be resolved by the dynamic loader at startup.
  - In `libmessage.so`, `print_message` is **defined** (`Ndx: 11`, `.text` section, offset `0x5c0`, size `12` bytes).
- **Library supplying the C output routine:** `libc.so.6` (GNU C Library). Although `message.c` calls `printf("Hello from a shared library!\n")`, GCC optimizes a newline-terminated constant string `printf` into `puts@GLIBC_2.17`, which is marked `UND` in `libmessage.so` and provided by `libc.so.6` (`(NEEDED) Shared library: [libc.so.6]`).
- **Runtime dynamic loader search path (`$ORIGIN`):** By default, `/lib/ld-linux-aarch64.so.1` searches standard system directories (`/lib`, `/usr/lib`) and does not search the current working directory. Linking `hello` with `-Wl,-rpath,'$ORIGIN'` embeds `RPATH: [$ORIGIN]` in its `.dynamic` section without hardcoding any host build path. When `hello` and `libmessage.so` are copied into the same directory on an AArch64 target, the runtime loader expands `$ORIGIN` to the directory containing the `hello` executable and loads `libmessage.so` automatically without requiring `LD_LIBRARY_PATH`.

# 4. Verification Outputs

## Architecture Verification (`file`)

```text
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

## Dynamic Section Inspection (`readelf -d`)

```text
=== aarch64-linux-readelf -d hello ===

Dynamic section at offset 0xd70 contains 30 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
 0x000000000000000c (INIT)               0x5f8
 0x000000000000000d (FINI)               0x7d4
 0x0000000000000019 (INIT_ARRAY)         0x1d60
 0x000000000000001b (INIT_ARRAYSZ)       8 (bytes)
 0x000000000000001a (FINI_ARRAY)         0x1d68
 0x000000000000001c (FINI_ARRAYSZ)       8 (bytes)
 0x0000000000000004 (HASH)               0x278
 0x000000006ffffef5 (GNU_HASH)           0x2b8
 0x0000000000000005 (STRTAB)             0x3c8
 0x0000000000000006 (SYMTAB)             0x2d8
 0x000000000000000a (STRSZ)              177 (bytes)
 0x000000000000000b (SYMENT)             24 (bytes)
 0x0000000000000015 (DEBUG)              0x0
 0x0000000000000003 (PLTGOT)             0x1f90
 0x0000000000000002 (PLTRELSZ)           120 (bytes)
 0x0000000000000014 (PLTREL)             RELA
 0x0000000000000017 (JMPREL)             0x580
 0x0000000000000007 (RELA)               0x4c0
 0x0000000000000008 (RELASZ)             192 (bytes)
 0x0000000000000009 (RELAENT)            24 (bytes)
 0x0000000000000018 (BIND_NOW)
 0x000000006ffffffb (FLAGS_1)            Flags: NOW PIE
 0x000000006ffffffe (VERNEED)            0x490
 0x000000006fffffff (VERNEEDNUM)         1
 0x000000006ffffff0 (VERSYM)             0x47a
 0x000000006ffffff9 (RELACOUNT)          4
 0x0000000000000000 (NULL)               0x0

=== aarch64-linux-readelf -d libmessage.so ===

Dynamic section at offset 0xdb8 contains 27 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000c (INIT)               0x468
 0x000000000000000d (FINI)               0x5cc
 0x0000000000000019 (INIT_ARRAY)         0x1da8
 0x000000000000001b (INIT_ARRAYSZ)       8 (bytes)
 0x000000000000001a (FINI_ARRAY)         0x1db0
 0x000000000000001c (FINI_ARRAYSZ)       8 (bytes)
 0x0000000000000004 (HASH)               0x190
 0x000000006ffffef5 (GNU_HASH)           0x1c8
 0x0000000000000005 (STRTAB)             0x2c8
 0x0000000000000006 (SYMTAB)             0x1f0
 0x000000000000000a (STRSZ)              125 (bytes)
 0x000000000000000b (SYMENT)             24 (bytes)
 0x0000000000000003 (PLTGOT)             0x1fa8
 0x0000000000000002 (PLTRELSZ)           72 (bytes)
 0x0000000000000014 (PLTREL)             RELA
 0x0000000000000017 (JMPREL)             0x420
 0x0000000000000007 (RELA)               0x378
 0x0000000000000008 (RELASZ)             168 (bytes)
 0x0000000000000009 (RELAENT)            24 (bytes)
 0x0000000000000018 (BIND_NOW)
 0x000000006ffffffb (FLAGS_1)            Flags: NOW
 0x000000006ffffffe (VERNEED)            0x358
 0x000000006fffffff (VERNEEDNUM)         1
 0x000000006ffffff0 (VERSYM)             0x346
 0x000000006ffffff9 (RELACOUNT)          3
 0x0000000000000000 (NULL)               0x0
```

## Symbol Table Inspection (`readelf -s`)

```text
=== aarch64-linux-readelf -s hello | grep -E "print_message|puts|printf"===
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    75: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

=== aarch64-linux-readelf -s libmessage.so | grep -E "print_message|puts|printf"===
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
     8: 00000000000005c0    12 FUNC    GLOBAL DEFAULT   11 print_message
    63: 00000000000005c0    12 FUNC    GLOBAL DEFAULT   11 print_message
    65: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17
```

# 5. Optional Target Execution (User-Mode QEMU Verification)

It is separated from the required host-side build/verification commands above. Requires `AARCH64_SYSROOT` to point to the Bootlin toolchain's sysroot directory.

## Command Executed

```bash
make run
# Expands to:
# qemu-aarch64 -L "$(AARCH64_SYSROOT)" ./hello
```

## Output

```text
Hello from a shared library!
```
