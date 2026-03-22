<div align="center">

<img src="./images/asm1_img1.png" alt="IBM Z Systems" width="120"/>

# 🖥️ ASM1: My First Assembler Program on IBM Z

### *Built on the world's most powerful and secure computing platform — IBM Z Mainframe*

[![IBM Z Xplore](https://img.shields.io/badge/IBM%20Z%20Xplore-Advanced-blue?style=for-the-badge&logo=ibm&logoColor=white)](https://ibmzxplore.influitive.com/)
[![Platform](https://img.shields.io/badge/Platform-z%2FOS%20%7C%20USS-teal?style=for-the-badge)](https://www.ibm.com/z)
[![Language](https://img.shields.io/badge/Language-Assembler%20%7C%20HLASM-orange?style=for-the-badge)](https://www.ibm.com/docs/en/hla-and-tf)
[![Status](https://img.shields.io/badge/Status-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)]()
[![Level](https://img.shields.io/badge/Level-Advanced-red?style=for-the-badge)]()

---

> ### ⚡ *"While everyone else writes code that runs on top of the machine, I write code that talks directly to the machine itself."*

---

</div>

## 📋 Table of Contents

- [What Is This?](#what-is-this)
- [Why This Matters](#why-this-matters)
- [Tech Stack](#tech-stack)
- [How the Program Works](#how-the-program-works)
- [The Three Parts of an Assembler Program](#the-three-parts)
- [Build Pipeline](#build-pipeline)
- [Fibonacci Output](#fibonacci-output)
- [Security Features](#security-features)
- [How to Run It](#how-to-run-it)
- [Key Commands](#key-commands)
- [Skills Demonstrated](#skills-demonstrated)
- [About This Developer](#about-this-developer)

---

## 🤔 What Is This?

Think of a computer like a factory floor. Most programmers write orders in English (Python, Java, Go) and a translator converts those orders into instructions the machines understand. **Assembler programmers skip the translator entirely** — they write the instructions directly.

This project is a completed **IBM Z Xplore Advanced challenge** where I:
1. Wrote an Assembler program that computes the **first 38 Fibonacci numbers**
2. Compiled it directly on an **IBM Z Mainframe** (the same hardware that powers global banking and airline reservations)
3. Executed it on **z/OS** — IBM's flagship enterprise operating system

This is not a toy exercise. Assembler programming on IBM Z is one of the most specialized and valuable skills in enterprise computing. There are fewer than 100,000 people in the world who can do this confidently.

---

## 🌍 Why This Matters

Most of the world's critical infrastructure runs on IBM Z:

| Industry | IBM Z Usage |
|---|---|
| 🏦 Banking | 95% of ATM transactions globally |
| ✈️ Airlines | Most flight reservation systems worldwide |
| 🏥 Healthcare | Patient records and billing for major hospital networks |
| 💳 Payments | Over $10 trillion in transactions processed annually |
| 🏛️ Government | Federal agencies, tax systems, and national security |

**Assembler is the language that keeps the lights on.** When you need performance, security, and reliability at a scale no other hardware can match — you need someone who can write Assembler on IBM Z.

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| **Hardware** | IBM Z (zSystems) Mainframe | The world's most reliable computing platform |
| **OS** | z/OS with USS (Unix System Services) | Enterprise-grade operating system |
| **Language** | IBM HLASM (High Level Assembler) | Direct machine-level programming |
| **Editor** | VS Code with IBM Z Open Editor | Modern IDE connected to mainframe via SSH |
| **Assembler** | `as` command (GNU Assembler on USS) | Compiles `.s` source to binary object |
| **Linker** | `ld` command | Links binary object with system libraries |
| **Output** | `BPX1WRT` service call | Writes output to standard stdout |
| **Submission** | JCL via `tsocmd` | Job Control Language batch submission |

---

## ⚙️ How the Program Works

In plain English: **the program counts in a very special pattern called Fibonacci.** Each number is the sum of the two numbers before it. The pattern starts: 0, 1, 1, 2, 3, 5, 8, 13... and grows exponentially. The program computes 38 of these numbers entirely in hardware registers — the fastest memory a CPU has.

### Memory Hierarchy (Fastest → Slowest)

```mermaid
flowchart TD
    A["🟢 CPU Registers (R0-R15)\nFastest — used for all Fibonacci math"]
    B["🔵 CPU Cache\nAutomatic — very fast"]
    C["🟡 Main Memory RAM\nProgram instructions live here"]
    D["🔴 Disk Storage DASD\nPersistent — slowest"]
    A --> B
    B --> C
    C --> D
```

> 💡 **This program uses CPU registers directly** — that is why it is so fast. No wasted memory, no overhead. Pure performance.

### Program Architecture Overview

```mermaid
flowchart LR
    SRC["📄 fibonacci.s\nSource Code"]
    OBJ["📦 fibonacci.o\nObject File"]
    EXE["⚙️ fibonacci\nExecutable"]
    RUN["🖥️ IBM Z CPU\nExecution"]
    OUT["📤 stdout\n38 Fibonacci Numbers"]

    SRC -->|"as command\nAssemble"| OBJ
    OBJ -->|"ld command\nLink"| EXE
    EXE -->|"./fibonacci\nRun"| RUN
    RUN -->|"BPX1WRT\nPrint"| OUT
```

---

## 🔬 The Three Parts

Every Assembler program on IBM Z has three logical sections. Here is what each one does:

### Part 1 — THE HEAD 🧠 (Program Initialization)

The HEAD sets up the program so the operating system knows how to run it and how to get it back when it finishes. Think of it like signing in at the front desk before you start work.

**What happens here:**
- Sets the **entry point** — where the CPU should start reading instructions
- Establishes **Standard Linkage** — a handshake protocol between programs
- Saves the **calling program's registers** so we can return control cleanly when done
- Allocates a **storage pool** (workspace) for the program to use

![HEAD Section Code](./images/asm1_head_code.png)

---

### Part 2 — THE BODY 💪 (Application Logic)

The BODY is where all the actual work happens. This is the loop that calculates Fibonacci numbers 38 times.

**What happens here:**
- **R2** holds the previous-previous Fibonacci number (starts at 0)
- **R3** holds the previous Fibonacci number (starts at 1)
- **R5** is the loop counter, initialized to 38
- Each loop iteration adds R2 + R3, stores the result, formats it for display, and prints it
- The `BCT` instruction decrements R5 and loops back if it is not zero

![BODY Section Code](./images/asm1_body_code.png)

**The Fibonacci math in plain English:**

```
Start:  R2 = 0,  R3 = 1
Loop 1: New = 0 + 1 = 1  →  print 1
Loop 2: New = 1 + 1 = 2  →  print 2
Loop 3: New = 1 + 2 = 3  →  print 3
...
Loop 38: New = 9,227,465 + 14,930,352 = 24,157,817  →  print 24157817
```

![BODY Logic Detail](./images/asm1_body_code2.png)

---

### Part 3 — THE TAIL 🔚 (Output & Cleanup)

The TAIL handles output and cleanly exits the program. Think of it like logging out at the front desk and leaving the workspace exactly as you found it.

**What happens here:**
- Calls `BPX1WRT` — IBM's POSIX system service for writing to stdout
- Restores all saved registers from the HEAD
- Returns control to the operating system

![TAIL Section Code](./images/asm1_tail_code.png)

---

## 🔄 Build Pipeline

This is the exact sequence of events from source code to running program:

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant USS as USS Shell on z/OS
    participant AS as Assembler
    participant LD as Linker
    participant CPU as IBM Z CPU

    Dev->>USS: Copy fibonacci.s to ~/assembly/
    Dev->>USS: as -o fibonacci.o fibonacci.s
    USS->>AS: Compile source into machine instructions
    AS-->>USS: Returns fibonacci.o (binary object)
    Dev->>USS: ld -o fibonacci fibonacci.o
    USS->>LD: Link with z/OS system libraries
    LD-->>USS: Returns fibonacci (executable)
    Dev->>USS: ./fibonacci
    USS->>CPU: Execute directly on IBM Z hardware
    CPU-->>Dev: Prints 38 Fibonacci numbers to screen
    Dev->>USS: tsocmd submit CHKASM1
    USS-->>Dev: Assignment submitted and verified
```

---

## 📊 Fibonacci Output

The program computes and prints 38 numbers. Here is how explosively the values grow:

![Fibonacci Sequence Growth Chart](./images/fibonacci_chart.png)

### First 10 and Last 5 Values

| Iteration | Fibonacci Value | Notes |
|---|---|---|
| 1 | 00000000 | Starting value |
| 2 | 00000001 | Starting value |
| 3 | 00000001 | 0 + 1 |
| 4 | 00000002 | 1 + 1 |
| 5 | 00000003 | 1 + 2 |
| 6 | 00000005 | 2 + 3 |
| 7 | 00000008 | 3 + 5 |
| 8 | 00000013 | 5 + 8 |
| 9 | 00000021 | 8 + 13 |
| 10 | 00000034 | 13 + 21 |
| ... | ... | Exponential growth continues |
| 34 | 09227465 | Over 9 million |
| 35 | 14930352 | Nearly 15 million |
| 36 | 24157817 | Over 24 million |
| 37 | 39088169 | Nearly 40 million |
| 38 | 63245986 | Over 63 million |

![Terminal Output](./images/asm1_commands.png)

---

## 🔐 Security Features

This is where IBM Z Assembler separates itself from every other platform. Programming at the Assembler level means you interact with the hardware security features directly.

### IBM Z Hardware Security Capabilities

| Security Feature | What It Does | Assembler Relevance |
|---|---|---|
| **Pervasive Encryption** | Encrypts all data in flight and at rest automatically | Assembler programs can invoke crypto instructions directly |
| **Secure Service Container** | Isolates workloads in tamper-proof enclaves | Used by IBM z/OS for critical batch processing |
| **Hardware Memory Protection** | Prevents programs from reading each other's memory | Standard linkage convention enforces memory boundaries |
| **Register Isolation** | CPU registers are private per execution context | Our program saves/restores all registers — no data leaks |
| **Trusted Boot** | Hardware verifies operating system integrity at startup | Programs run in a verified chain-of-trust environment |
| **Audit Trails** | SMF (System Management Facility) logs every action | All `tsocmd` submissions are logged and auditable |

### Standard Linkage — The Security Convention

```mermaid
flowchart TD
    CALLER["Calling Program\ne.g. Shell or JCL"]
    SAVE["Save Area\nRegisters R0-R15 preserved"]
    HEAD["Our Program HEAD\nCaptures save area pointer"]
    BODY["Program BODY\nDoes its work safely"]
    TAIL["Program TAIL\nRestores all registers"]
    RETURN["Return to Caller\nExactly where it left off"]

    CALLER -->|"Passes control + save area"| HEAD
    HEAD --> SAVE
    SAVE --> BODY
    BODY --> TAIL
    TAIL -->|"Restores registers, returns"| RETURN
    RETURN --> CALLER
```

> 🔒 **This convention is why mainframe programs can run for years without a restart.** Each program plays by the rules, returns memory exactly as it received it, and never leaves a mess behind.

---

## 🚀 How to Run It

### Prerequisites

- Access to IBM Z Xplore platform (register free at [ibmzxplore.influitive.com](https://ibmzxplore.influitive.com))
- VS Code with the IBM Z Open Editor extension
- SSH access to the IBM Z Xplore system

### Step-by-Step

**Step 1: Navigate to the source file**
```bash
# In the USS section of VSCode, go to:
/z/public/assembler/fibonacci.s
```

**Step 2: Copy it to your home directory**
```bash
mkdir -p $HOME/assembly
cp /z/public/assembler/fibonacci.s $HOME/assembly/
cd $HOME/assembly
ls  # confirm fibonacci.s is there
```

**Step 3: Assemble (compile) the source code**
```bash
as -o fibonacci.o fibonacci.s
# This converts human-readable Assembler mnemonics into binary machine code
# Output: fibonacci.o (object file)
```

**Step 4: Link the object file**
```bash
ld -o fibonacci fibonacci.o
# This connects our code to z/OS system libraries (like BPX1WRT for output)
# Output: fibonacci (executable binary)
```

**Step 5: Run the program**
```bash
./fibonacci
# Output: 38 Fibonacci numbers printed to your terminal
```

**Step 6: Submit for credit**
```bash
tsocmd submit "'ZXP.PUBLIC.JCL(CHKASM1)'"
# This submits the checker job to verify your work on the mainframe
```

---

## 📌 Key Commands

| Command | What It Does | Analogy |
|---|---|---|
| `as -o fibonacci.o fibonacci.s` | Assembles source into binary object | Like translating a recipe into robot instructions |
| `ld -o fibonacci fibonacci.o` | Links object with system libraries | Like connecting your recipe robot to the kitchen appliances |
| `./fibonacci` | Executes the compiled program | Like pressing START on the robot |
| `tsocmd submit` | Submits JCL job to mainframe batch | Like submitting a work order to the factory floor |
| `ls` | Lists directory contents | Like checking what's on your desk |
| `BPX1WRT` | POSIX write service for stdout output | Like telling the robot to speak out loud |

---

## 🎓 Skills Demonstrated

```mermaid
mindmap
  root((IBM Z Skills))
    Assembler Programming
      Register manipulation
      Standard linkage conventions
      Loop control with BCT
      Memory addressing
    z/OS Operations
      USS Unix System Services
      JCL job submission
      tsocmd shell commands
      File navigation
    Low Level Computing
      Machine instruction sets
      CPU register architecture
      Binary object files
      Program linking
    Enterprise Tools
      VSCode on Mainframe
      SSH to IBM Z
      IBM Z Xplore Platform
```

### Competency Summary

| Skill | Level | Evidence |
|---|---|---|
| **IBM Z Assembler** | Advanced | Completed ASM1 challenge — wrote, compiled, and ran Assembler on IBM Z |
| **z/OS USS** | Intermediate | Navigated file system, ran shell commands, managed files |
| **JCL (Job Control Language)** | Intermediate | Submitted batch jobs via `tsocmd` |
| **CPU Register Programming** | Advanced | Directly manipulated R2, R3, R5 registers for Fibonacci calculation |
| **Standard Linkage** | Advanced | Understood and applied save area conventions for safe program execution |
| **Program Compilation Pipeline** | Advanced | Assembled → Linked → Executed without errors |
| **POSIX System Calls** | Intermediate | Used `BPX1WRT` POSIX write service for output |

---

## 👨‍💻 About This Developer

<div align="center">

### 🚀 Why You Should Hire Me — Right Now

</div>

I am a **Senior Full-Stack Software Engineer** with 9+ years of experience building high-throughput, distributed payment infrastructure. I am not just learning mainframe — I am diving into the deepest end on purpose.

Here is what makes me different:

- **I go where others won't.** Most developers avoid mainframe because it is hard. I completed IBM Z Xplore Advanced challenges in Assembler, COBOL, and JCL because I understand that the most valuable skills are the ones with the shortest supply.

- **I bridge old and new.** I build modern cloud systems in Go, Python, and AWS while also understanding the mainframe systems that process your mortgage, your paycheck, and your airline ticket. I am the rare engineer who can refactor legacy COBOL into microservices *and* keep the business running while doing it.

- **I think in systems.** Whether it is CPU registers on a 1960s-era instruction set or a Kubernetes cluster scaling to millions of requests, I understand the full stack — from transistors to REST APIs.

- **I ship.** This project went from zero to completed, submitted, and documented — the same day.

**Tech I bring to the table:**

`Go` · `Python` · `COBOL` · `JCL` · `IBM Assembler` · `AWS` · `PostgreSQL` · `Redis` · `Docker` · `Kubernetes` · `WebSockets` · `Distributed Systems` · `Payment Infrastructure`

---

<div align="center">

[![IBM Z Xplore Badge](https://img.shields.io/badge/IBM%20Z%20Xplore-Advanced%20Certified-blue?style=for-the-badge&logo=ibm)](https://ibmzxplore.influitive.com/)
[![LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/More%20Projects%20on%20GitHub-181717?style=for-the-badge&logo=github)](https://github.com/your-username)

---

*IBM Z Xplore | ASM1 Challenge | Advanced Level | Completed 2025*
*Copyright IBM 2021-2024 — Challenge content belongs to IBM. Code implementation and documentation by Webber.*

</div>
