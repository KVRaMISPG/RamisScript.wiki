# Chapter 1. From an OS Dream to a FASM Compiler

---

## 1.1. The Illusion of Modern Toolchains & the Systems Deadlock

Every operating system begins not with a bootloader, not with switching the CPU into 64-bit Long Mode, and not with keyboard drivers. It begins with the **toolchain** used to build its core kernel logic.

For a long time, my primary ambition was to construct a custom 64-bit monolithic operating system completely from scratch. However, any systems programmer attempting to write an operating system kernel using standard modern tools (GCC, Clang, Rust) inevitably slams into a concrete wall:

1. **The Tyranny of Foreign Calling Conventions (ABI):** Standard industrial compilers strictly adhere to System V ABI or Microsoft x64 ABI. They generate redundant function prologues and epilogues, push callee-saved registers onto the stack even when completely unnecessary, and prevent surgical hardware register allocation tailored for kernel performance.
2. **Hidden C-Runtime (CRT / Libc Overhead):** The vast majority of compilers implicitly expect the presence of a standard runtime environment. Disabling the runtime with flags like `-ffreestanding` or `-nostdlib` turns development into an endless fight against the compiler, which persistently attempts to emit calls to `memcpy`, `memset`, or exception-unwinding frames.
3. **Uncontrolled Optimization Overhead:** While `gcc -O3` produces brilliant mathematical optimizations, it remains bound to three-decade-old language specifications. The kernel developer loses deterministic control over the output stream: a single line of high-level code can explode into dozens of branch instructions and unpredictable stack operations.

Attempting to build a bespoke operating system on top of a compiler whose internals you cannot control is like constructing a skyscraper on someone else's bloated, shifting foundation.

---

## 1.2. Solitude, Silicon & the Birth of the Manifesto

Realizing this architectural deadlock led to a decisive pivot: put raw kernel hacking on pause and first create an uncompromising, bespoke programming language and standalone compiler.

Growing up in an environment of solitude and silence filters out external noise. The only reliable, honest conversational partner becomes the physical processor — the silicon die, its general-purpose registers, condition flags, and the memory bus. In such an environment, an uncompromising desire emerges: strip away hundreds of megabytes of third-party abstractions and master the raw, pristine perfection of machine execution.

**The RamisScript Manifesto is defined by three core pillars:**

* **The Principle of Absolute Transparency:** Not a single CPU instruction shall ever be emitted into the binary stream unless the programmer has explicitly requested it.
* **The Principle of Zero Runtime:** No hidden garbage collectors, no implicit array bounds checks, no arithmetic overflow panics, and zero background management threads.
* **The Principle of the Standalone Monolith:** The compiler must exist as an independent, self-contained executable that requires zero external dependencies — no GCC, no Clang, no LLVM infrastructure, and no GNU `ld` or `gold` linkers.

---

## 1.3. Why Pure Flat Assembler (FASM)?

The entire **RamisScript** ecosystem, language architecture, and compiler (`ramisc`) were designed, implemented, and debugged entirely by me from scratch at the age of 15. To eliminate any reliance on foreign runtimes and bloated toolchains, pure **FASM** (Flat Assembler) was chosen as the implementation language.

### Architectural Comparison: Modern Toolchains vs. RamisScript

| Criterion | Conventional Compilers (C++ / LLVM) | RamisScript Compiler (`ramisc` on FASM) |
| :--- | :--- | :--- |
| **External Dependencies** | Requires `libc`, `libstdc++`, `llvm-core`, `liblld` | **0 dependencies.** Direct raw Linux kernel syscalls |
| **Compiler Binary Footprint** | 50 MB to several gigabytes | **Ultra-compact monolith** (a few dozen kilobytes) |
| **Translation Velocity** | Seconds or minutes (heavy AST, hundreds of passes) | **Instantaneous** (direct 1-pass/2-pass opcode emission) |
| **JIT Memory Execution** | Complex layers (`llvm::ExecutionEngine`) | Direct `mmap(PROT_EXEC)` syscall & native `call` |
| **Output Formats** | Dependent on system linkers (`ld`, `lld`) | Native standalone **ELF64** and **RSE** builders |

---

## 1.4. The Translation Pipeline

The `ramisc` compiler ingests a source file (`.rsmc`) and independently manages the full lifecycle of tokenization, semantic analysis, and binary execution:

```
                      +-----------------------------+
                      |   Source Code (*.rsmc)      |
                      +--------------+--------------+
                                     |
                                     v
                 +---------------------------------------+
                 |       Lexical Analyzer (Lexer)        |
                 |  - Keyword recognition & Tokenizing   |
                 |  - INDENT / DEDENT scope processing   |
                 |  - Raw Hexadecimal payload parsing    |
                 +-------------------+-------------------+
                                     |
                                     v
                 +---------------------------------------+
                 |       Syntactic Analyzer (AST)        |
                 |  - Validation of active `mode` flags  |
                 |  - Subroutine parsing (`sub` / `fn`)  |
                 |  - Stack frame offsets [rbp - offset] |
                 +-------------------+-------------------+
                                     |
                                     v
                 +---------------------------------------+
                 |       x86_64 Opcode Generator         |
                 |  - Direct silicon instruction encoding|
                 |  - Relative jump resolution (`jmp`)   |
                 +-------------------+-------------------+
                                     |
         +---------------------------+---------------------------+
         |                           |                           |
         v                           v                           v
+------------------+       +-------------------+       +-------------------+
|  ELF64 Builder   |       |    JIT Engine     |       |    RSE Builder    |
| - Header emitt-  |       | - Direct mmap()   |       | - 32-byte header  |
|   ing & sections |       | - In-RAM opcode   |       | - Compact module  |
| - Standalone     |       |   streaming       |       | container for     |
|   Linux binary   |       | - Direct execution|       | future RamisOS    |
|   without linkers|       |   via CPU `call`  |       | microkernel tasks |
+------------------+       +-------------------+       +-------------------+
```

---

## 1.5. Three Modes of Code Generation

1. **Native Standalone ELF64 Binary (AOT):** The compiler produces fully compliant ELF64 headers, `.text` code segments, and data sections, outputting a zero-dependency executable ready for Linux.
2. **Instant Just-In-Time Engine (JIT):** Using the Linux `sys_mmap` system call, the compiler allocates an anonymous memory page with read, write, and execute permissions (`PROT_READ | PROT_WRITE | PROT_EXEC`). Generated opcodes are written directly to RAM, and the CPU executes a hardware `call` to the entry point.
3. **Custom RSE Format (RamisScript Executable):** A custom binary container featuring a minimal 32-byte header (`RSE\x01`), tailored specifically for rapid loading and execution within the upcoming RamisOS kernel.