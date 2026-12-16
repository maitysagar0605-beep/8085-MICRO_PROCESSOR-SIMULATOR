# Intel 8085 Microprocessor Simulator & Two-Pass Assembler

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Architecture](https://img.shields.io/badge/Architecture-Intel%208085%20(8--Bit)-ffcc00?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-4ade80?style=flat-square)

A zero-dependency, browser-based **Intel 8085 Microprocessor Simulator & Assembler** built in vanilla HTML5, CSS3, and ES6+ JavaScript. Designed for real-time register telemetry, flag-level ALU inspection, and step-by-step assembly debugging without external toolchains or emulators.

---

## Key Features

* **Two-Pass 8085 Assembler:** Supports symbolic labels (`LOOP:`, `SKIP:`), hex/binary/decimal literals (`34H`, `00101010B`, `10`), `ORG` directives, and inline `;` comments.
* **Complete 64KB Address Space (`0000H–FFFFH`):** Backed by a flat `Uint8Array(65536)` memory model with an interactive live memory inspector and active `PC` row highlighting.
* **Real-Time Register & Flag Telemetry:** Inspect 8-bit general-purpose registers (`A`, `B`, `C`, `D`, `E`, `H`, `L`), 16-bit pointers (`SP`, `PC`), Program Status Word (`PSW`), and individual ALU status flags (`S`, `Z`, `AC`, `P`, `CY`) on every clock step.
* **Built-In Lab Presets:** Includes preloaded programs for **16-Bit Addition**, **Block Memory Transfer**, and **Array Largest-Element Search**.
* **Infinite-Loop Guard:** Automatically halts batch execution after 10,000 cycles to prevent browser lockups on unhalted loops.

---

## How to Use

1. **Load a Preset or Write Assembly:**
   Pick one of the preloaded lab programs from the dropdown menu (such as 16-bit addition, block transfer, or finding the largest element), or write your own 8085 assembly using mnemonics like `MVI`, `LXI`, `ADD`, `SUB`, `STA`, `LDA`, `JMP`, `JNZ`, and `HLT`.
2. **Assemble:**
   Click **Assemble & Load** to run the two-pass assembler.
   * *Verification:* The status bar turns green and displays the compiled machine hex opcodes alongside their starting memory addresses (defaulting to `2000H` or your `ORG` directive) in the **Assembled Machine Code Listing**.
3. **Execute:**
   * Click **Step (`F10`)** to execute one instruction at a time and watch `PC` (Program Counter), `SP` (Stack Pointer), general registers (`A`, `B`, `C`, `D`, `E`, `H`, `L`), and the 5 status flags (`S`, `Z`, `AC`, `P`, `CY`) update live.
   * Click **Run All** to execute the full program until `HLT`.
4. **Verify Memory:**
   Enter the target output address (e.g., `2050` or `2200`) in the **64KB Memory Inspector** search box and click **Go** to inspect hexadecimal, decimal, and binary values stored in memory.

---

## Supported Instruction Set

| Category | Mnemonics |
| :--- | :--- |
| **Data Transfer** | `MOV`, `MVI`, `LXI`, `LDA`, `STA`, `LHLD`, `SHLD`, `LDAX`, `STAX`, `XCHG` |
| **Arithmetic** | `ADD`, `ADI`, `SUB`, `SUI`, `INR`, `DCR`, `INX`, `DCX`, `DAD` |
| **Logical & Compare** | `CMP`, `CPI` |
| **Branching** | `JMP`, `JZ`, `JNZ`, `JC`, `JNC`, `CALL`, `RET` |
| **Machine Control** | `NOP`, `HLT` |
| **Assembler Directives** | `ORG` (e.g., `ORG 2000H`) |

---

## Execution Pipeline

1. **Assembly Source Code** — User inputs raw 8085 assembly mnemonics, labels, and `ORG` directives.
2. **Two-Pass Assembler Engine (JS)**
   * *Pass 1:* Strip comments, resolve `ORG` addresses, and map symbolic labels.
   * *Pass 2:* Encode 1-, 2-, and 3-byte opcodes directly into the 64KB `Uint8Array` memory space.
3. **8085 Execution & ALU Core** — Fetches opcode at `PC`, decodes instruction, executes operation, and updates status flags (`S`, `Z`, `AC`, `P`, `CY`).
4. **Live Telemetry DOM Renderer** — Synchronizes Registers (`A–L`, `SP`, `PC`), PSW flags, and the 64KB Memory Inspector in real time.

---

## Local Setup & Deployment

```bash
# Clone the repository
git clone [https://github.com/maitysagar0605-beep/intel-8085-web-simulator.git](https://github.com/maitysagar0605-beep/intel-8085-web-simulator.git)

# Navigate into the project folder
cd intel-8085-web-simulator

# Open index.html directly in any modern browser or serve via VS Code Live Server