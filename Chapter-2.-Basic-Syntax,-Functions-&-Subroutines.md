# Chapter 2. x86_64 Register Model, Syntax & Subroutines

---

## 2.1. Register-Oriented Paradigm

Most high-level programming languages (Python, JavaScript, Java) abstract the developer away from the underlying CPU architecture using virtual machines or complex intermediate representation layers.

**RamisScript** is founded on a fundamentally different philosophy: **the language is a direct reflection of the x86_64 microarchitecture**. CPU registers are not hidden resources allocated through complex graph coloring algorithms — they are first-class, visible syntactic elements.

### 64-bit General Purpose CPU Registers

| Register | Role / Designation | Description |
| :--- | :--- | :--- |
| **`rax`** | Accumulator | Calculation results and function return values |
| **`rbx`** | Base Register | Pointer base addressing and persistent scratch data |
| **`rcx`** | Counter Register | Loop iterations and string repeat counter |
| **`rdx`** | Data Register | Multiplication/division extension and I/O port data |
| **`rsi`** | Source Index | Source buffer memory pointer for streaming/copying |
| **`rdi`** | Destination Index | Destination buffer pointer; 1st calling argument |
| **`rbp`** | Base Pointer | Stack frame anchor for local variables |
| **`rsp`** | Stack Pointer | Pointer to the top of the runtime hardware stack |

---

### 128-bit SIMD Vector Registers (SSE / AVX)

| Register | Width | Primary Purpose |
| :--- | :--- | :--- |
| **`xmm0`** | 128-bit | Vector math, floating-point arguments & return values |
| **`xmm1`** | 128-bit | Parallel vectorized arithmetic operations |
| **`xmm2`** | 128-bit | Parallel vectorized arithmetic operations |
| **`xmm3`** | 128-bit | Parallel vectorized arithmetic operations |
| **`xmm4`** | 128-bit | Vectorized memory manipulation & matrix transformations |
| **`xmm5`** | 128-bit | Vectorized memory manipulation & matrix transformations |
| **`xmm6`** | 128-bit | Vectorized memory manipulation & matrix transformations |
| **`xmm7`** | 128-bit | Vectorized memory manipulation & matrix transformations |

---

## 2.2. Basic Arithmetic & Bitwise Operations

Operations closely mirror standard mathematical notation while mapping directly to native x86_64 instructions without redundant intermediate temporaries.

### Assignments & Math:
```ramisscript
# Register & literal assignments
rax = 100              # mov rax, 100
rbx = 0x2A             # mov rbx, 42
rcx = rbx              # mov rcx, rbx

# Basic arithmetic
rax = rax + rbx        # add rax, rbx
rax = rax - rcx        # sub rax, rcx
rax = rax * 4          # imul rax, 4

# Bitwise operations
rax = rax ^ rbx        # xor rax, rbx
rax = rax & 0xFF       # and rax, 0xFF
rax = rax | 0x01       # or rax, 0x01

# Bit shifts
rax = rax << 2         # shl rax, 2
rax = rax >> 1         # shr rax, 1
```

---

## 2.3. SIMD Vector Computing (SSE/AVX)

For high-throughput parallel data processing, physics calculations, and graphics pipelines, RamisScript provides raw access to 128-bit `xmm` registers:

```ramisscript
# Load 128 bits from memory addressed by rsi with a +16 byte offset
xmm0 = [rsi + 16]      # movups xmm0, [rsi + 16]

# Parallel vector operations
xmm0 = xmm0 + xmm1     # addps xmm0, xmm1
xmm0 = xmm0 ^ xmm2     # xorps xmm0, xmm2

# Store the vector result back to memory
[rdi] = xmm0           # movups [rdi], xmm0
```

---

## 2.4. Subroutines Organization: `sub` vs. `fn`

RamisScript eliminates the divide between procedural assembly styles and structured C-like syntax. Developers can freely choose the style that best fits the problem:

### 1. Assembly Procedural Style (`sub / end`)
Ideal for baremetal system routines, interrupt handlers, and drivers:

```ramisscript
# Subroutine: calculate sum of arguments
calculate_sum :: sub()
    rax = rdi
    rax = rax + rsi
end
```

### 2. Structured Block Style (`fn () { }`)
Ideal for application-level logic and high-level algorithms:

```ramisscript
# Program entry point
main :: fn () {
    rdi = 100
    rsi = 250
    call calculate_sum
    sys.exit(rax)
}
```

---

## 2.5. Control Flow: Labels, Conditions & Loops

Rather than introducing heavy conditional control flow abstractions, RamisScript relies on ultra-fast local labels prefixed with `@`. These compile directly to hardware relative jumps.

### Basic Counter-Controlled Loop:

```ramisscript
main :: sub()
    rcx = 10               # Initialize loop counter

@loop_head:
    # Loop payload
    rax = rax + rcx

    # Decrement and evaluate CPU condition flags
    rcx = rcx - 1
    cmp rcx, 0
    jg @loop_head          # Jump if rcx > 0

    sys.exit(rax)
end
```

### Conditional Jump Reference Table:

| Instruction | x86 Mnemonic | Hardware Condition |
| :--- | :--- | :--- |
| `jmp @label` | `jmp` | Unconditional jump to destination |
| `je @label` | `je` / `jz` | Jump if equal (Zero Flag ZF = 1) |
| `jne @label` | `jne` / `jnz`| Jump if not equal (Zero Flag ZF = 0) |
| `jg @label` | `jg` / `jnle`| Jump if greater (signed) |
| `jl` / `jnge` | `jl` | Jump if less (signed) |
| `jge @label` | `jge` / `jnl`| Jump if greater or equal |
| `jle @label` | `jle` / `jng`| Jump if less or equal |

---

## 2.6. Stack Frames & Calling Conventions

By default, RamisScript procedures do not construct redundant stack frames (`push rbp; mov rbp, rsp`) unless local variables are explicitly requested. This saves critical CPU cycles during tight routine loops.

```
       Top of Stack (rsp)
              |
              v
       +---------------+
       | Return Address|  <- Pushed automatically by the CPU `call` instruction
       +---------------+
       |  Old RBP      |  <- Preserved only when `mode "vars"` is explicitly activated
       +---------------+
       |  Local Vars   |  <- Local variable storage [rbp - 8], [rbp - 16]...
       +---------------+
```

For optimal execution speed, passing arguments through native registers is recommended:
* **1st Argument:** `rdi`
* **2nd Argument:** `rsi`
* **3rd Argument:** `rdx`
* **4th Argument:** `rcx`
* **Return Value:** `rax`