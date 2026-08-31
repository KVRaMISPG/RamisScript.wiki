# Chapter 3. Zero-Overhead Philosophy: mode & enable Systems

---

## 3.1. Why Are High-Level Languages Slow?

The primary bottleneck in modern programming languages (C#, Java, Python, Go) is **implicit overhead**.

When declaring a standard function or instantiating a variable in high-level runtimes, dozens of unseen operations occur behind the scenes:
1. Mandatory stack frame construction and 16-byte boundary alignment.
2. Background arithmetic overflow traps and array boundary validation (bounds checking).
3. Object registration in garbage collection tracking tables (GC safepoints).
4. Indirection through dynamic virtual method tables (vtable dispatch).

**RamisScript** is designed around a fundamental premise: **"You only pay for what you explicitly request."** By default, the compiler operates as pure, unadorned assembly. High-level capabilities are unlocked intentionally via `mode` and `enable` directives.

---

## 3.2. Global `mode` Directives

`mode` directives are declared at the very top of an `.rsmc` source file to unlock specific parser modules and code generator pipelines.

```ramisscript
mode "sys"
mode "vars"
mode "logic"
mode "kids"
```

### Directive Overview:

| Mode Directive | Unlocked Capabilities | Underlying Machine Code |
| :--- | :--- | :--- |
| **`mode "sys"`** | System call macros `sys.read`, `sys.write`, `sys.exit`, raw `syscall` | Direct register mapping (`rax`, `rdi`, `rsi`, `rdx`) and native Linux `syscall` instruction (zero `libc`) |
| **`mode "vars"`** | Stack-allocated local variables `mut name: type = val` | Base-pointer relative addressing `[rbp - offset]` and automatic frame prologue `push rbp; mov rbp, rsp` |
| **`mode "logic"`** | Operators `&&`, `\|\|`, `!`, parenthesized grouping `()` | Optimized branching chains and bitwise test instructions (`and`, `or`, `test`) |
| **`mode "kids"`** | `repeat N do {}` loops, high-level `say` output statement | Automatic counter loop generation using `rcx` and string buffer output with automated `\n` |
| **`mode "osdev"`** | Privileged instructions `inb`, `outb`, `cli`, `sti`, `hlt`, `lgdt` | Direct I/O port instructions and hardware control commands for baremetal OS kernels |
| **`mode "yeah, i am a loser"`** | Classic C-like `print` statement without trailing newline | Raw stdout buffer write wrapper |

---

## 3.3. Directive Examples & Use Cases

### 1. Direct Kernel Syscalls: `mode "sys"`
Interfaces with the host OS directly via the native x86_64 POSIX syscall interface:

```ramisscript
mode "sys"

main :: sub()
    # sys.write(fd, buffer_address, length)
    rdi = 1                # stdout file descriptor
    rsi = 0x400000         # memory buffer address
    rdx = 14               # byte count
    sys.write(rdi, rsi, rdx)

    # sys.exit(exit_code)
    sys.exit(0)
end
```

### 2. Typed Local Variables: `mode "vars"`
Provides named stack memory cells without manual tracking of raw offsets:

```ramisscript
mode "sys"
mode "vars"

main :: sub()
    mut total: qword = 1000
    mut step: qword = 25
    mut active: byte = 1

    # Read and mutate stack variables
    rax = total
    rbx = step
    rax = rax + rbx
    total = rax

    sys.exit(total)
end
```

Supported primitive data types:
* `byte` — 8 bits (1 byte)
* `word` — 16 bits (2 bytes)
* `dword` — 32 bits (4 bytes)
* `qword` — 64 bits (8 bytes)

### 3. Rapid Prototyping: `mode "kids"`
Syntactic sugar designed for fast tooling and architectural testing:

```ramisscript
mode "kids"
mode "sys"

main :: sub()
    # Output strings without manual buffer length calculation
    say "Starting RamisScript baremetal task..."

    # Iteration loop
    repeat 5 do {
        say "Iterating through hardware registers..."
    }

    sys.exit(0)
end
```

---

## 3.4. Surgical Resource Management: The `enable` System

Instead of imposing global runtime burdens across the entire binary, the `enable` directive activates heavy features **surgically** for individual functions.

```
+-------------------------------------------------------------+
|                        Source File                          |
|                                                             |
|   enable GC for: allocate_tree                              |
|   enable BLOCKS for: process_matrix                         |
|                                                             |
|   +-----------------------------------------------------+   |
|   | calculate_fast :: sub()                             |   |
|   | -> Pure Assembly (0 bytes overhead, No GC)          |   |
|   +-----------------------------------------------------+   |
|                                                             |
|   +-----------------------------------------------------+   |
|   | allocate_tree :: sub()                              |   |
|   | -> Local Arena Allocator, new() enabled             |   |
|   +-----------------------------------------------------+   |
|                                                             |
|   +-----------------------------------------------------+   |
|   | process_matrix :: sub()                             |   |
|   | -> Indentation-based Scope Isolation                |   |
|   +-----------------------------------------------------+   |
+-------------------------------------------------------------+
```

### 1. Targeted Garbage Collection: `enable GC for: Name`
Activates an isolated arena allocator (Region-based Memory) and unlocks the `new(bytes)` dynamic allocation operator strictly inside the targeted procedure. Memory is reclaimed automatically upon procedure exit:

```ramisscript
enable GC for: parse_payload

parse_payload :: sub()
    # Allocate a 512-byte block in local arena
    rax = new(512)
    qword [rax] = 0xDEADBEEF
    # Arena memory is instantly reclaimed on procedure return
end
```

### 2. Indented Block Scopes: `enable BLOCKS for: Name`
Enables indentation parsing (`INDENT` / `DEDENT` tokens) within the function. This provides isolated register contexts where the compiler manages temporary registers across nested scopes:

```ramisscript
enable BLOCKS for: process_matrix

process_matrix :: sub()
    rax = 100
        # Nested block: compiler isolates rbx/rcx register usage
        rbx = rax + 20
        rcx = rbx * 2
    rax = rcx
end
```