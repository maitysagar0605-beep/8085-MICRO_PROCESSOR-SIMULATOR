Intel 8085 Microprocessor Simulator & Two-Pass AssemblerA zero-dependency, browser-based Intel 8085 Microprocessor Simulator & Assembler built in vanilla HTML5, CSS3, and ES6+ JavaScript. Designed for real-time register telemetry, flag-level ALU inspection, and step-by-step assembly debugging without external toolchains or emulators.Key FeaturesTwo-Pass 8085 Assembler: Supports symbolic labels (LOOP:, SKIP:), hex/binary/decimal literals (34H, 00101010B, 10), ORG directives, and inline ; comments.Complete 64KB Address Space (0000H–FFFFH): Backed by a flat Uint8Array(65536) memory model with an interactive live memory inspector and active PC row highlighting.Real-Time Register & Flag Telemetry: Inspect 8-bit general-purpose registers (A, B, C, D, E, H, L), 16-bit pointers (SP, PC), Program Status Word (PSW), and individual ALU status flags (S, Z, AC, P, CY) on every clock step.Built-In Lab Presets: Includes preloaded programs for 16-Bit Addition, Block Memory Transfer, and Array Largest-Element Search.Infinite-Loop Guard: Automatically halts batch execution after 10,000 cycles to prevent browser lockups on unhalted loops.How to UseLoad a Preset or Write Assembly:
Pick one of the preloaded lab programs from the dropdown menu (such as 16-bit addition, block transfer, or finding the largest element), or write your own 8085 assembly using mnemonics like MVI, LXI, ADD, SUB, STA, LDA, JMP, JNZ, and HLT.Assemble:
Click Assemble & Load to run the two-pass assembler.Verification: The status bar turns green and displays the compiled machine hex opcodes alongside their starting memory addresses (defaulting to 2000H or your ORG directive) in the Assembled Machine Code Listing.Execute:Click Step (F10) to execute one instruction at a time and watch PC (Program Counter), SP (Stack Pointer), general registers (A, B, C, D, E, H, L), and the 5 status flags (S, Z, AC, P, CY) update live.Click Run All to execute the full program until HLT.Verify Memory:
Enter the target output address (e.g., 2050 or 2200) in the 64KB Memory Inspector search box and click Go to inspect hexadecimal, decimal, and binary values stored in memory.Supported Instruction SetCategoryMnemonicsData TransferMOV, MVI, LXI, LDA, STA, LHLD, SHLD, LDAX, STAX, XCHGArithmeticADD, ADI, SUB, SUI, INR, DCR, INX, DCX, DADLogical & CompareCMP, CPIBranchingJMP, JZ, JNZ, JC, JNC, CALL, RETMachine ControlNOP, HLTAssembler DirectivesORG (e.g., ORG 2000H)Architecture Overview+-------------------------------------------------------------------+
|                        Assembly Source Code                       |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                 Two-Pass Assembler Engine (JS)                    |
|  Pass 1: Strip comments, resolve ORG & symbolic labels            |
|  Pass 2: Encode 1/2/3-byte opcodes into 64KB Uint8Array memory    |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                   8085 Execution & ALU Core                       |
|  Fetch (PC) -> Decode Opcode -> Execute -> Update Flags (SZAPCY)  |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               Live Telemetry DOM Renderer                         |
|  Registers (A-L, SP, PC) | PSW Flags | 64KB Memory Inspector      |
+-------------------------------------------------------------------+
Local Setup & DeploymentRun Locallygit clone https://github.com/maitysagar0605-beep/intel-8085-web-simulator.git
cd intel-8085-web-simulator
# Open index.html directly in any modern browser or serve via VS Code Live Server

Author: Sagar Maity, GitHub: @maitysagar0605-beep