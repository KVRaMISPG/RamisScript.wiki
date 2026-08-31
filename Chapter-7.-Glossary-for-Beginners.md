# Chapter 7. Glossary for Beginners (Specially for Grandparents & Newcomers)

---

## 7.1. Introduction: Why This Glossary Exists

Low-level systems programming is often saturated with jargon, abbreviations, and complex technical terms. This chapter is written in simple, accessible language specifically for grandparents, relatives, friends, and newcomers who want to understand how **RamisScript** works and how programs communicate with raw hardware.

---

## 7.2. Core Hardware Concepts

* **CPU (Central Processing Unit / Silicon):** The main computing "brain" of the computer. An intricate microchip consisting of billions of microscopic transistors that executes basic arithmetic and logical commands at extreme speeds.
* **CPU Registers:** Ultra-fast "memory slots" located directly inside the silicon die. When the processor needs to add two numbers, it loads them from RAM into registers (such as `rax` and `rbx`), performs the operation instantaneously, and passes the result along.
* **Stack:** A dedicated region of memory organized on a Last-In, First-Out (LIFO) basis, similar to a stack of plates. It temporarily stores local function variables and return addresses using `push` (place on top) and `pop` (remove from top) instructions.
* **Clock Cycles:** The individual ticks or heartbeats of the processor chip. The fewer cycles a processor spends executing an instruction, the faster the application runs.

---

## 7.3. Languages & Software Architecture

* **Assembly Language:** The lowest level of human-readable programming. Unlike languages like Python, where a single line triggers many hidden steps, each assembly statement maps directly to a single physical processor instruction.
* **FASM (Flat Assembler):** A fast, compact, and completely independent assembler used to write the RamisScript compiler from scratch.
* **Compiler (`ramisc`):** A translation program that ingests source code written by a developer, validates its syntax, and converts it into native binary machine instructions for the CPU.
* **Machine Code & Opcodes:** Numerical instruction bytes (represented in hexadecimal) read and executed directly by the processor.
* **JIT (Just-In-Time Compilation):** A technique where code is translated directly inside the computer's RAM in fractions of a second and run immediately, skipping intermediate disk files.
* **Runtime:** A hidden background support library that many modern languages run alongside your application. RamisScript has zero runtime overhead.
* **Overhead:** Extra work performed by the computer to maintain the language's internal abstractions rather than solving the user's actual task. In RamisScript, overhead is strictly zero.
* **Inline Injections:** Embedding snippets of code from another language (or raw hexadecimal bytes) directly inside a program without external helper files.
* **Garbage Collector (GC):** An automatic memory manager that tracks and cleans unused allocations. Traditional garbage collectors often pause the program to clean up. RamisScript provides surgical, local arena management (`enable GC`) only where explicitly requested.

---

## 7.4. Real-World Analogies

| Technical Term | Everyday Analogy |
| :--- | :--- |
| **CPU (Processor)** | A chef in a kitchen, executing simple culinary actions at lightning speed. |
| **Registers** | The chef's hands and the cutting board directly in front of them (fastest access). |
| **RAM (Main Memory)** | The shelves and refrigerator across the kitchen (takes a step to retrieve). |
| **Stack Memory** | A stack of clean plates: to reach the bottom one, you must remove the top plates first. |
| **Compiler** | A translator converting engineering recipes into direct electrical signals. |
| **Runtime & Overhead** | A heavy backpack full of reference manuals that a chef unnecessarily carries while cooking. |
| **JIT Engine** | Reading a fresh recipe and preparing the meal immediately without drafting a cookbook first. |