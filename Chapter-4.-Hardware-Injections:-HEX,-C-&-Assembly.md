# Chapter 4. Hardware Injections: HEX, C & Assembly

---

## 4.1. The Principle of Bypassing Abstractions

The central weakness of modern programming languages is their attempt to completely insulate the developer from the underlying silicon. In conventional high-level environments, executing a specialized CPU instruction is impossible unless compiler vendors have explicitly exposed it through intrinsic functions or standard library wrappers.

**RamisScript** is architected on the concept of **direct abstraction bypass**. When you need to execute unmapped CPU instructions, harvest true random hardware seeds, or benchmark execution cycles, the compiler provides native injection blocks:

```
                  +-----------------------------------+
                  |        Source Code (.rsmc)        |
                  +-----------------+-----------------+
                                    |
            +-----------------------+-----------------------+
            |                       |                       |
            v                       v                       v
   +-----------------+     +-----------------+     +-----------------+
   |    call hex     |     |    call asm     |     |     call C      |
   | Raw microcode   |     | Pure FASM       |     | Lexer intercept |
   | bytes in RAM    |     | mnemonics       |     | & framing (WIP) |
   +-----------------+     +-----------------+     +-----------------+
            |                       |                       |
            +-----------------------+-----------------------+
                                    |
                                    v
                  +-----------------------------------+
                  |    Native CPU Machine Execution   |
                  +-----------------------------------+
```

---

## 4.2. Direct x86_64 Opcode Injection: `call hex`

The `call hex(end=LABEL):{ ... }LABEL` block allows you to inject raw hexadecimal instruction bytes directly into the generated binary stream without intermediary translation layers.

### 1. CPU Timestamp Counter Measurement (RDTSC)
Reading the hardware Time Stamp Counter (TSC) into the register pair `edx:eax` and packing it into the 64-bit `rax`:

```ramisscript
mode "sys"

main :: sub()
    # Cycle-accurate hardware benchmarking
    call hex(end=EOITSC):{
        0f 31          # rdtsc -> read TSC into edx:eax
        48 c1 e2 20    # shl rdx, 32 -> shift high bits
        48 09 d0       # or rax, rdx -> pack into unified 64-bit counter
    }EOITSC

    # rax now holds the exact CPU cycle count since power-on
    sys.exit(0)
end
```

### 2. Hardware Random Number Generator (RDRAND)
Directly invoking the on-die Intel/AMD true random seed generator:

```ramisscript
main :: sub()
    # Read a random 64-bit integer straight from the silicon die
    call hex(end=EOIRAND):{
        48 0f c7 f0    # rdrand rax (load random hardware value into rax)
    }EOIRAND

    sys.exit(0)
end
```

### 3. Fast 64-bit Opcode Division (IDIV)
```ramisscript
# Divide 64-bit integer in rax by rbx
call hex(end=EOIDIV):{
    48 99              # cqo (sign-extend rax into rdx:rax)
    48 f7 fb           # idiv rbx (divide rdx:rax by rbx, quotient -> rax, remainder -> rdx)
}EOIDIV
```

---

## 4.3. Assembly Mnemonics Injection: `call asm`

The `call asm` block allows you to embed pure Flat Assembler mnemonics directly into your routines. This is essential when fine-tuning execution pipelines or issuing bus-locking instructions:

```ramisscript
main :: sub()
    rax = 0x1000

    call asm(end=EOIASM):{
        lock inc qword [rax]   # Atomic increment with memory bus lock
        pause                  # Optimize CPU spinloop pipeline execution
    }EOIASM

    sys.exit(0)
end
```

---

## 4.4. C-Integration Status: `call C` and `[C] Inline Interrupted`

In version `v0.7.0`, the `call C(end=LABEL):{ ... }LABEL` syntax is fully embedded into the lexer and parser as an **architectural foundation for future releases**.

```ramisscript
main :: sub()
    call C(end=ENDC):{
        #include <stdio.h>
        printf("Hello from C\n");
    }ENDC
end
```

### Why does the compiler output `[C] Inline Interrupted`?
When compiling a `call C` block, the compiler detects the start of the C-payload, cleanly isolates it from the surrounding code, and emits a status notification:
```text
[C] Inline Interrupted
```

**This is neither a crash nor an error:**
1. **Zero Hacks & Zero Hidden Tools:** `ramisc` maintains a strict zero-dependency design and does not secretly invoke an external GCC or Clang toolchain behind your back.
2. **Lexical Interception:** The lexer successfully locates the block boundaries, isolates the C source, and safely interrupts the C processing pipeline (`Interrupted`), allowing the rest of the RamisScript program to compile normally.
3. **Roadmap:** Full in-memory JIT execution of C blocks will be activated in upcoming versions alongside an embedded lightweight C-backend built directly into the assembly core.

---

## 4.5. Common System Instructions Opcode Reference

| Instruction | Opcode (HEX) | Hardware-Level Operation |
| :--- | :--- | :--- |
| `rdtsc` | `0F 31` | Read CPU Time Stamp Counter into `edx:eax` |
| `rdrand rax` | `48 0F C7 F0` | Store hardware random seed into `rax` |
| `syscall` | `0F 05` | Transition to Linux kernel mode (Ring 0) |
| `cqo` | `48 99` | Sign-extend `rax` into the `rdx:rax` register pair |
| `pause` | `F3 90` | Hint to CPU pipeline to optimize spinloop latency |
| `cli` | `FA` | Clear Interrupt Flag (disable maskable interrupts) |
| `sti` | `FB` | Set Interrupt Flag (enable maskable interrupts) |
| `hlt` | `F4` | Halt CPU execution until next external interrupt |