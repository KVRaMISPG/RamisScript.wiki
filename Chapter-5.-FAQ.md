# Chapter 5. FAQ (Technical Questions & Answers)

---

## 5.1. Compiler Architecture & Origins

### Q: Why is the compiler written in pure FASM instead of C++ or Rust?
**A:** The primary goal of the project is **absolute independence and deterministic predictability**.
* Compilers built with C++ or Rust typically carry gigabytes of LLVM infrastructure, require hundreds of dynamic shared libraries, and enforce the standard C runtime (`libc` / `glibc`).
* The `ramisc` compiler, written in pure Flat Assembler (FASM), is a self-contained, ultra-compact monolithic binary of just a few dozen kilobytes. It communicates directly with Linux kernel system calls and requires zero third-party utilities or runtime libraries to function.

---

### Q: How exactly is the Just-In-Time (JIT) engine implemented?
**A:** In RamisScript, JIT execution follows a transparent, baremetal pipeline without heavy intermediate bytecode virtual machines:
1. The compiler ingests the `.rsmc` source file and lexically tokenizes it into an abstract syntax structure.
2. An anonymous memory page is requested directly from the Linux kernel using `sys_mmap` (syscall 9 on x86_64) configured with `PROT_READ | PROT_WRITE | PROT_EXEC` and `MAP_PRIVATE | MAP_ANONYMOUS` flags.
3. The opcode generator emits raw x86_64 instruction bytes directly into the allocated memory buffer.
4. The CPU executes a native hardware `call` instruction jumping straight to the entry point address.
5. Upon program termination, the memory page is cleanly returned to the operating system via `sys_munmap`.

---

### Q: How does the custom RSE (`.rse`) format differ from standard ELF64?
**A:**
* **ELF64 (`Executable and Linkable Format`):** The standard executable container for Unix/Linux systems. It includes large Program Headers, Section Header tables, symbol tables, and link-time metadata.
* **RSE (`RamisScript Executable`):** A custom binary micro-container created specifically for this project. It features an ultra-lean 32-byte header with the `RSE\x01` magic signature, entry point offsets, and segment sizing. It is engineered so the bootloader of the upcoming **RamisOS** kernel can parse and run an executable module with only a handful of CPU instructions.

---

## 5.2. Performance & Optimization

### Q: Can code written in RamisScript really outperform C++ with `gcc -O3`?
**A:** In specific low-level system scenarios, hardware interfacing, and tight loop executions — **yes**.

* While `gcc -O3` performs state-of-the-art loop vectorization and aggressive unrolling, it remains bound to System V ABI calling conventions, mandatory callee-saved register spills to the stack, frame allocations, and language safety guarantees.
* In RamisScript, there is **zero hidden code**. If you don't declare local variables or stack alignment, your routine compiles directly to raw machine instructions without a single surplus byte. You have total deterministic control over every CPU register and clock cycle.

---

## 5.3. Syntax & Subsystem Behavior

### Q: Why does using `call C` display `[C] Inline Interrupted`?
**A:** This is the designed and intended behavior in `v0.7.0`. The syntax is already built into the lexer and parser as an architectural foundation. The compiler detects the C block, cleanly isolates it from the surrounding code, and safely halts C translation (`Interrupted`) while continuing normal compilation of the rest of the file. Full C translation will be introduced alongside an integrated standalone C backend in future releases.

---

### Q: Why does the language separate `mode` and `enable` directives?
**A:**
* **`mode` (Global File Directives):** Unlocks global language syntax modules for the entire file (`mode "sys"` for system calls, `mode "vars"` for local stack variables).
* **`enable` (Surgical Target Directives):** Unlocks heavy features strictly for specific individual functions (`enable GC for: FuncName`). This guarantees that functions requiring raw, baremetal speed are never polluted by unwanted background mechanisms.