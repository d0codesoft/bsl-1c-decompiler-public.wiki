# Decompilation Architecture

This page describes the architecture of the **BSL Decompiler** pipeline and the logical layers used to reconstruct compiled 1C:Enterprise BSL modules.

The decompiler is designed as a multi-stage analysis pipeline. Instead of translating bytecode directly into BSL statements, it gradually transforms low-level compiled representation into progressively higher-level models.

The main reconstruction pipeline is:

```text
1C Container
     │
     ▼
Container Extraction
     │
     ▼
Module Discovery & Classification
     │
     ▼
Compiled Module Image
     │
     ▼
Bytecode Decoder / Disassembler
     │
     ▼
Control Flow Graph
     │
     ▼
Symbolic / Abstract Execution
     │
     ▼
Intermediate Representation
     │
     ▼
SSA Analysis
     │
     ▼
High-Level AST
     │
     ▼
Control-Flow Structuring
     │
     ▼
Deobfuscation / Cleanup
     │
     ▼
BSL Source Generation
```

The CFG-based engine follows the conceptual transformation:

```text
Bytecode
   ↓
CFG
   ↓
Symbolic Execution
   ↓
IR
   ↓
SSA
   ↓
AST
   ↓
BSL
```

The architecture is intentionally conservative. When the decompiler cannot prove that a low-level control-flow pattern can be safely converted into a structured BSL construct, it prefers preserving explicit labels and jumps rather than generating potentially incorrect source code.

---

## 1. High-Level Architecture

The complete processing stack can be divided into several logical layers.

```mermaid
flowchart TD
    A["1C Containers<br/>CF / CFE / EPF / ERF"]
    B["Container Processing Layer"]
    C["Module Discovery & Classification"]
    D["Compiled Module Image"]
    E["Bytecode Decoder"]
    F["Instruction Stream"]
    G["CFG Builder"]
    H["Control Flow Graph"]
    I["Symbolic / Abstract Execution"]
    J["Intermediate Representation"]
    K["SSA Analysis"]
    L["High-Level AST"]
    M["Control-Flow Structuring"]
    N["Deobfuscation & Cleanup"]
    O["BSL Source Generator"]
    P["Recovered .bsl"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N
    N --> O
    O --> P
```

Each layer solves a different reverse-engineering problem.

The lower layers understand the binary representation and virtual-machine instructions.

The middle layers reconstruct program semantics and data flow.

The upper layers recover structured programming constructs and generate readable BSL source code.

---

# 2. Container Processing Layer

## Purpose

The first layer is responsible for accessing 1C:Enterprise container formats.

Supported container types include:

```text
CF
CFE
EPF
ERF
```

Container processing is performed using the bundled **saby v8unpack 1.2.11** component.

The container layer is intentionally separated from the decompiler itself.

```text
CF / CFE / EPF / ERF
        │
        ▼
   v8unpack
        │
        ▼
Extracted container objects
        │
        ▼
   BSL Decompiler
```

The container component handles the physical representation of 1C containers.

The BSL Decompiler starts its own analysis after module objects have been discovered.

This separation is important because container parsing and bytecode decompilation are fundamentally different tasks.

---

# 3. Module Discovery and Classification Layer

After the container has been opened, the decompiler discovers BSL modules contained inside it.

Modules are classified before reconstruction begins.

One of the most important classifications is:

```text
compiled_only
```

A `compiled_only` module contains compiled representation but does not contain usable source BSL.

Only modules classified as `compiled_only` are written by the `disasm` and `decompile` commands.

Modules that already contain source code may still be reported by:

```powershell
bsl-decompiler-x64.exe scan configuration.cf
```

but are not copied into the decompilation output.

Conceptually:

```text
Container
   │
   ├── Source module
   │      └── detected, not decompiled
   │
   ├── Compiled-only module
   │      └── sent to decompiler
   │
   └── Other objects
          └── ignored or classified separately
```

This prevents the decompiler from unnecessarily rewriting modules whose original source is already available.

---

# 4. Compiled Module Image Layer

A compiled module is converted into an internal representation suitable for instruction decoding.

At this stage the input is still very close to the original compiled form.

The layer provides the boundary between:

```text
1C storage representation
```

and:

```text
BSL virtual-machine instruction representation
```

The resulting module image becomes the input for the bytecode decoder.

This separation allows the decompilation engine to operate independently from the original container.

Extracted compiled module images may therefore be analyzed without repeatedly processing the entire CF, CFE, EPF, or ERF container.

---

# 5. Bytecode Decoder and Disassembly Layer

The bytecode decoder transforms the compiled module image into a stream of instructions.

Conceptually:

```text
Compiled bytes
      │
      ▼
Opcode decoder
      │
      ▼
Decoded instructions
```

A decoded instruction may contain information such as:

```text
instruction address
opcode
operands
references
branch target
constant references
variable references
```

At this level the program is still expressed in low-level execution terms.

For example, source-level logic similar to:

```bsl
If Value > 10 Then
    Result = 1;
Else
    Result = 0;
EndIf;
```

may internally correspond to a sequence resembling:

```text
LOAD Value
LOAD_CONST 10
COMPARE_GT
JUMP_IF_FALSE L1
LOAD_CONST 1
STORE Result
JUMP L2

L1:
LOAD_CONST 0
STORE Result

L2:
```

The purpose of the following layers is to reconstruct the original high-level meaning from this low-level representation.

The raw instruction representation can be inspected using the `disasm` command.

```powershell
bsl-decompiler-x64.exe disasm configuration.cf output
```

---

# 6. Basic Block Construction

Before building a Control Flow Graph, the linear instruction stream is divided into **basic blocks**.

A basic block is a sequence of instructions with:

- one entry point;
- no internal branches;
- one control-transfer operation at the end.

Example:

```text
Block B0
    LOAD Value
    LOAD_CONST 10
    COMPARE_GT
    JUMP_IF_FALSE B2
```

```text
Block B1
    LOAD_CONST 1
    STORE Result
    JUMP B3
```

```text
Block B2
    LOAD_CONST 0
    STORE Result
```

```text
Block B3
    RETURN
```

Basic blocks are the fundamental units used by the CFG layer.

---

# 7. Control Flow Graph Layer

The **Control Flow Graph (CFG)** converts the linear instruction sequence into a graph describing all possible execution paths.

Each node represents a basic block.

Each edge represents a possible transfer of control.

Example:

```mermaid
flowchart TD
    B0["B0<br/>Value > 10 ?"]
    B1["B1<br/>Result = 1"]
    B2["B2<br/>Result = 0"]
    B3["B3<br/>Return"]

    B0 -->|true| B1
    B0 -->|false| B2
    B1 --> B3
    B2 --> B3
```

The CFG allows the decompiler to reason about structures that cannot be reliably reconstructed from individual instructions alone.

Typical patterns include:

```text
If / Else
Loops
Early returns
Conditional jumps
Nested conditions
Shared exit blocks
Irreducible control flow
Obfuscation-generated branches
```

The CFG is one of the central structures of the modern decompilation engine.

A Graphviz representation can be produced with:

```powershell
bsl-decompiler-x64.exe decompile configuration.cf output \
    --engine cfg \
    --dump-cfg
```

The generated diagnostic file is:

```text
Module.v2.cfg.dot
```

It contains basic blocks and control-flow edges.

---

# 8. Symbolic / Abstract Execution Layer

The CFG describes **where execution can go**, but not necessarily **what the program means**.

The symbolic analysis layer propagates abstract values through the graph.

Instead of executing the program with concrete runtime values, the decompiler operates on symbolic expressions.

For example:

```text
LOAD A
LOAD_CONST 10
ADD
```

can conceptually become:

```text
A + 10
```

rather than an unknown runtime number.

This allows instruction sequences to be reconstructed as higher-level expressions.

Example:

```text
LOAD A
LOAD B
ADD
LOAD_CONST 2
MUL
STORE C
```

can eventually become:

```bsl
C = (A + B) * 2;
```

The symbolic layer can also reason about branch conditions.

```text
COMPARE X > 0
JUMP_IF_FALSE
```

may become the semantic condition:

```text
X > 0
```

---

## Abstract State

Conceptually, each CFG location can be associated with an abstract execution state.

```text
State
 ├── evaluation stack
 ├── variables
 ├── symbolic values
 ├── known constants
 └── control-flow information
```

When multiple CFG paths merge, their abstract states must also be merged.

This is one of the reasons SSA analysis becomes useful later in the pipeline.

---

## Conservative Dead-Branch Removal

Symbolic analysis may prove that some conditions are constant.

For example:

```text
if FALSE
    unreachable code
```

or an equivalent obfuscated bytecode sequence.

If a branch can be proven unreachable, it can be removed.

The important rule is **proof**.

The decompiler uses conservative branch elimination:

```text
provably unreachable
        ↓
      remove
```

but:

```text
unknown / ambiguous
        ↓
     preserve
```

This reduces the risk of changing program semantics during reconstruction.

The symbolic CFG layer is enabled by default and can be controlled explicitly:

```powershell
bsl-decompiler-x64.exe decompile configuration.cf output --abstract-execution
```

or:

```powershell
bsl-decompiler-x64.exe decompile configuration.cf output --no-abstract-execution
```

---

# 9. Intermediate Representation Layer

Decoded instructions are too low-level for convenient source reconstruction.

The decompiler therefore transforms them into an **Intermediate Representation (IR)**.

The IR acts as a semantic bridge between virtual-machine instructions and BSL syntax.

Conceptually:

```text
Bytecode instruction

LOAD_LOCAL 3
LOAD_CONST 10
ADD
STORE_LOCAL 4
```

becomes something closer to:

```text
v4 = v3 + 10
```

An IR operation expresses **what the program does** rather than exactly how the virtual machine performs it.

Typical conceptual IR categories include:

```text
Assignment
Expression
Call
Conditional branch
Jump
Return
Variable access
Constant
Unary operation
Binary operation
```

The IR provides a more convenient representation for:

- data-flow analysis;
- SSA construction;
- expression reconstruction;
- control-flow structuring;
- AST generation.

IR diagnostics can be generated using:

```powershell
bsl-decompiler-x64.exe decompile configuration.cf output \
    --engine cfg \
    --dump-ir
```

which produces:

```text
Module.ir.txt
```

The same diagnostic mode also emits:

```text
Module.ast.json
```

containing the reconstructed BSL syntax tree before source printing.

---

# 10. SSA Layer

The next major stage is **Static Single Assignment (SSA)** analysis.

SSA assigns a unique version to every logical assignment of a variable.

For example:

```text
x = 1
x = x + 1
x = x * 2
```

may conceptually become:

```text
x1 = 1
x2 = x1 + 1
x3 = x2 * 2
```

This makes data dependencies explicit.

---

## Why SSA Is Useful

Decompiler input frequently loses some of the high-level variable relationships visible in original source code.

SSA helps recover them.

It allows the engine to answer questions such as:

```text
Where was this value defined?

Which assignment reaches this expression?

Which values can reach this CFG merge point?

Are two expressions using the same logical value?

Can a temporary variable be collapsed?

Can an expression safely be propagated?
```

---

## Phi Values

When several control-flow paths assign different values to the same variable and later merge, SSA introduces a conceptual **Phi value**.

Example:

```bsl
If Condition Then
    X = 10;
Else
    X = 20;
EndIf;

Result = X;
```

SSA may represent this approximately as:

```text
if Condition
    X1 = 10
else
    X2 = 20

X3 = Phi(X1, X2)

Result1 = X3
```

Graphically:

```mermaid
flowchart TD
    A["Condition"]
    B["X1 = 10"]
    C["X2 = 20"]
    D["X3 = Phi(X1, X2)"]
    E["Result = X3"]

    A -->|true| B
    A -->|false| C
    B --> D
    C --> D
    D --> E
```

Phi values are not emitted directly as BSL.

They are analysis constructs used to determine how values from different execution paths should be represented in reconstructed source code.

SSA diagnostics can be generated with:

```powershell
bsl-decompiler-x64.exe decompile configuration.cf output \
    --engine cfg \
    --dump-ssa
```

The resulting file is:

```text
Module.ssa.txt
```

It exposes variable versions, merge points, and unresolved Phi values useful for decompiler diagnostics.

---

# 11. AST Reconstruction Layer

Once expressions, assignments, and control-flow relationships have been analyzed, the decompiler builds a higher-level **Abstract Syntax Tree (AST)**.

The AST represents program constructs rather than virtual-machine operations.

For example:

```text
IfStatement
 ├── Condition
 │    └── BinaryExpression ">"
 │         ├── Variable "Value"
 │         └── Constant 10
 │
 ├── Then
 │    └── Assignment
 │         ├── Result
 │         └── 1
 │
 └── Else
      └── Assignment
           ├── Result
           └── 0
```

This can then be rendered as BSL:

```bsl
If Value > 10 Then
    Result = 1;
Else
    Result = 0;
EndIf;
```

The AST provides a language-oriented representation suitable for final source generation.

Diagnostic AST output is available in:

```text
Module.ast.json
```

when `--dump-ir` is enabled.

---

# 12. Control-Flow Structuring Layer

One of the most difficult parts of decompilation is transforming arbitrary jumps into structured programming constructs.

The CFG may contain:

```text
conditional edges
unconditional jumps
back edges
shared blocks
multiple exits
nested branches
irreducible regions
```

The structuring layer attempts to recognize patterns corresponding to BSL constructs such as:

```text
If ... Then
If ... Then ... Else
loops
nested conditions
early exits
sequential blocks
```

Example CFG:

```text
       [Condition]
        /      \
       /        \
   [Then]      [Else]
       \        /
        \      /
         [Next]
```

can be reconstructed as:

```bsl
If Condition Then
    ...
Else
    ...
EndIf;

...
```

---

# 13. Conservative Structuring

Not every CFG can safely be converted into conventional structured code.

This is particularly important for:

- obfuscated modules;
- generated code;
- unusual compiler patterns;
- partially understood opcodes;
- irreducible control-flow graphs.

The decompiler follows a conservative rule:

> A transformation should only be performed when the engine can establish that the resulting structure preserves the original control flow.

If that cannot be established, the engine may preserve lower-level constructs such as:

```text
labels
jumps
explicit branch structure
```

rather than inventing an incorrect `If`, loop, or other high-level construct.

Conceptually:

```text
Recognized and proven CFG
          │
          ▼
Structured BSL
```

while:

```text
Ambiguous CFG
     │
     ▼
Preserved labels / jumps
```

Correctness therefore takes priority over cosmetic reconstruction.

---

# 14. Deobfuscation Layer

Compiled BSL may contain control-flow or expression patterns that make reconstructed code unnecessarily difficult to understand.

The deobfuscation layer attempts to simplify such patterns while preserving semantics.

Potential transformations at this architectural level include semantic categories such as:

```text
constant propagation
dead-branch elimination
redundant temporary elimination
expression simplification
control-flow simplification
unreachable-code removal
```

A critical property of the implementation is conservative behavior.

A transformation should only be applied when the analysis has sufficient information to prove it safe.

The goal is not merely to produce syntactically valid BSL.

The goal is to produce BSL that is as close as reasonably possible to the semantics of the compiled program.

---

# 15. BSL Source Generation Layer

The final stage converts the reconstructed AST into textual BSL.

Conceptually:

```text
AST
 │
 ▼
BSL Printer
 │
 ▼
.bsl
```

The source generator is responsible for converting high-level nodes into BSL syntax.

For example:

```text
Assignment(
    Variable("Result"),
    BinaryExpression(
        Variable("Value"),
        "+",
        Constant(1)
    )
)
```

becomes:

```bsl
Result = Value + 1;
```

The printer also produces reconstructed control-flow syntax such as:

```bsl
If ... Then
...
Else
...
EndIf;
```

and other recovered BSL constructs.

---

# 16. Complete CFG Engine Pipeline

The complete modern pipeline can be represented as:

```mermaid
flowchart LR
    A["Compiled Module"]
    B["Bytecode"]
    C["Basic Blocks"]
    D["CFG"]
    E["Symbolic Analysis"]
    F["IR"]
    G["SSA"]
    H["AST"]
    I["Structuring"]
    J["Deobfuscation"]
    K["BSL"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
```

Or, in compact form:

```text
Compiled Module
      │
      ▼
   Bytecode
      │
      ▼
 Basic Blocks
      │
      ▼
     CFG
      │
      ▼
Symbolic Analysis
      │
      ▼
      IR
      │
      ▼
     SSA
      │
      ▼
     AST
      │
      ▼
Control-Flow Structuring
      │
      ▼
 Deobfuscation
      │
      ▼
     BSL
```

---

# 17. Legacy and CFG Engines

The decompiler currently exposes two reconstruction engines.

## Legacy Engine

```powershell
--engine legacy
```

The legacy engine provides the stable sequential reconstruction path.

Conceptually:

```text
Bytecode
    │
    ▼
Sequential analysis
    │
    ▼
BSL reconstruction
```

It is useful as a stable baseline and for comparison with the newer graph-based reconstruction engine.

---

## CFG Engine

```powershell
--engine cfg
```

The CFG engine performs graph-based reconstruction.

Its principal pipeline is:

```text
Bytecode
   ↓
CFG
   ↓
Symbolic Execution
   ↓
IR
   ↓
SSA
   ↓
AST
   ↓
BSL
```

It provides substantially more information about:

- control-flow relationships;
- branch structure;
- data flow;
- variable definitions;
- merge points;
- reconstructed expressions.

Both engines can be compared using:

```powershell
bsl-decompiler-x64.exe compare-engines configuration.cf
```

This is particularly useful when investigating difficult modules or regression cases.

---

# 18. Diagnostic Architecture

The decompiler exposes several intermediate stages for analysis.

```text
                     ┌── Module.v2.cfg.dot
                     │
Bytecode → CFG ──────┤
                     │
                     └── Control-flow diagnostics


IR ───────────────────── Module.ir.txt


SSA ──────────────────── Module.ssa.txt


AST ──────────────────── Module.ast.json


AST → Printer ────────── Reconstructed .bsl
```

A typical diagnostic command is:

```powershell
bsl-decompiler-x64.exe decompile configuration.cf output \
    --engine cfg \
    --dump-cfg \
    --dump-ir \
    --dump-ssa
```

The diagnostic options do not themselves change the reconstructed BSL.

They expose internal representations for troubleshooting and decompiler development.

---

# 19. Diagnostic Files

| File | Layer | Purpose |
|---|---|---|
| `Module.v2.cfg.dot` | CFG | Graphviz representation of basic blocks and control-flow edges |
| `Module.ir.txt` | IR | Intermediate semantic operations |
| `Module.ssa.txt` | SSA | Variable versions, merge points, and unresolved Phi values |
| `Module.ast.json` | AST | Reconstructed BSL syntax tree before printing |
| `*.bsl` | Output | Final reconstructed BSL source |

These artifacts make it possible to determine at which stage a reconstruction problem was introduced.

For example:

```text
Wrong branch
   ↓
Inspect CFG

Correct CFG but wrong expression
   ↓
Inspect symbolic analysis / IR

Correct IR but wrong variable value
   ↓
Inspect SSA

Correct SSA but wrong If structure
   ↓
Inspect AST / structuring

Correct AST but malformed source
   ↓
Inspect BSL printer
```

This layered debugging model is one of the major advantages of the CFG architecture.

---

# 20. Textual BSL Restoration Pipeline

The project also provides a separate `restore` mode for already extracted textual BSL.

It does not require a CF container or compiled module image.

Example:

```powershell
bsl-decompiler-x64.exe restore module.bsl
```

or:

```powershell
bsl-decompiler-x64.exe restore module.bsl \
    -o module.restored.bsl \
    --report \
    --diff
```

Conceptually this path starts above the container and bytecode layers:

```text
Textual BSL
     │
     ▼
BSL Analysis
     │
     ▼
Control-Flow Reconstruction
     │
     ▼
Cleanup / Restoration
     │
     ▼
Restored BSL
```

This mode is useful when module text has already been extracted but still contains decompiler artifacts, obfuscation, or low-level control-flow constructs.

---

# 21. Separation of Responsibilities

A useful way to understand the project is to divide it into four architectural domains.

```mermaid
flowchart TD
    A["Storage Domain"]
    B["Execution Domain"]
    C["Analysis Domain"]
    D["Language Domain"]

    A --> B
    B --> C
    C --> D
```

### Storage Domain

Responsible for:

```text
CF
CFE
EPF
ERF
container extraction
module discovery
```

### Execution Domain

Responsible for:

```text
compiled module images
bytecode
opcodes
operands
instruction decoding
```

### Analysis Domain

Responsible for:

```text
basic blocks
CFG
symbolic execution
IR
SSA
data-flow analysis
control-flow analysis
```

### Language Domain

Responsible for:

```text
BSL expressions
BSL statements
AST
structured control flow
deobfuscation
source generation
```

The transformation between these domains can be summarized as:

```text
Storage
   ↓
Execution Representation
   ↓
Semantic Representation
   ↓
Language Representation
```

---

# 22. Information Level Across the Pipeline

Another way to view the architecture is by abstraction level.

```text
LOW LEVEL
────────────────────────────────────────

Container bytes
        ↓
Compiled module
        ↓
Bytecode
        ↓
Instructions
        ↓
Basic blocks
        ↓
CFG
        ↓
Symbolic expressions
        ↓
IR
        ↓
SSA
        ↓
AST
        ↓
Structured BSL

────────────────────────────────────────
HIGH LEVEL
```

Each stage removes implementation details and restores higher-level program meaning.

For example:

```text
Raw bytes
```

answer:

> What data was stored?

```text
Bytecode
```

answers:

> What operations will the virtual machine execute?

```text
CFG
```

answers:

> In what order can these operations execute?

```text
Symbolic analysis
```

answers:

> What values and expressions flow through those operations?

```text
SSA
```

answers:

> Which definitions produce each value?

```text
AST
```

answers:

> What source-level constructs represent those semantics?

```text
BSL
```

answers:

> How can those constructs be represented as readable source code?

---

# 23. Why the Pipeline Uses Multiple Layers

Direct translation:

```text
Bytecode → BSL
```

is attractive because it appears simple, but it loses important global information.

For example, a single conditional jump does not tell the decompiler whether it represents:

```text
If
Else
While
Loop exit
Short-circuit expression
Compiler-generated branch
Obfuscation
```

This information only becomes apparent after analyzing the surrounding control-flow graph.

Similarly, an individual load or store instruction does not reveal the complete source-level expression.

Therefore the decompiler uses:

```text
Bytecode
   ↓
Control-flow analysis
   ↓
Data-flow analysis
   ↓
Semantic reconstruction
   ↓
Source reconstruction
```

rather than direct instruction-to-source translation.

---

# 24. Reconstruction Principle

The central architectural principle of BSL Decompiler is:

> Reconstruct semantics first, syntax second.

Instead of immediately converting each opcode into textual BSL, the engine first attempts to reconstruct:

```text
control flow
data flow
expressions
variable relationships
branch conditions
merge points
source-level structures
```

Only after these relationships have been established is the final BSL source generated.

This significantly improves reconstruction quality for non-trivial compiled modules.

---

# 25. Correctness Before Readability

Decompiler output can theoretically be made more readable by aggressively rewriting control flow.

However, aggressive rewriting may change program behavior when the original structure cannot be reliably determined.

BSL Decompiler therefore follows another important principle:

> Semantic correctness has priority over visual similarity to the original source.

The preferred order is:

```text
Correct reconstructed code
        ↓
Structured code
        ↓
Readable code
```

not:

```text
Readable-looking code
        ↓
possibly incorrect semantics
```

As a result, unusual labels or explicit jumps may remain in difficult cases.

Their presence does not necessarily indicate a failure.

They may indicate that the decompiler deliberately preserved a control-flow relationship that could not be safely restructured.

---

# 26. Example End-to-End Reconstruction

Consider a conceptual compiled instruction sequence:

```text
0000 LOAD_LOCAL      0
0002 LOAD_CONST      10
0004 CMP_GT
0005 JUMP_FALSE      0012

0007 LOAD_CONST      1
0009 STORE_LOCAL     1
0010 JUMP            0015

0012 LOAD_CONST      0
0014 STORE_LOCAL     1

0015 LOAD_LOCAL      1
0017 RETURN
```

## Stage 1 — Instructions

```text
LOAD
COMPARE
BRANCH
STORE
JUMP
STORE
RETURN
```

## Stage 2 — Basic Blocks

```text
B0: comparison
B1: Result = 1
B2: Result = 0
B3: return
```

## Stage 3 — CFG

```text
        B0
       /  \
      B1  B2
       \  /
        B3
```

## Stage 4 — Symbolic Interpretation

```text
Condition = Value > 10
```

## Stage 5 — SSA

```text
Result1 = 1
Result2 = 0
Result3 = Phi(Result1, Result2)
```

## Stage 6 — AST

```text
IfStatement
    Condition: Value > 10

    Then:
        Result = 1

    Else:
        Result = 0

Return Result
```

## Stage 7 — BSL

```bsl
If Value > 10 Then
    Result = 1;
Else
    Result = 0;
EndIf;

Return Result;
```

This example demonstrates why successful decompilation requires several layers of analysis rather than simple opcode substitution.

---

# 27. Pipeline Summary

The complete architecture can be summarized as follows.

| Layer | Input | Output | Responsibility |
|---|---|---|---|
| Container Processing | CF/CFE/EPF/ERF | extracted objects | Access 1C container structures |
| Module Discovery | extracted objects | classified modules | Find compiled BSL modules |
| Module Image | compiled object | normalized compiled representation | Isolate decompiler input |
| Bytecode Decoder | compiled representation | instructions | Decode executable operations |
| Basic Blocks | instructions | blocks | Split code at control-flow boundaries |
| CFG | blocks | graph | Reconstruct execution paths |
| Symbolic Analysis | CFG | symbolic states | Recover expressions and known values |
| IR | symbolic operations | semantic operations | Remove VM-specific details |
| SSA | IR/CFG | versioned values | Reconstruct data dependencies |
| AST | analyzed IR | syntax tree | Recover language-level constructs |
| Structuring | AST/CFG | structured AST | Recover `If`, branches, loops, etc. |
| Deobfuscation | structured representation | simplified representation | Remove proven redundant constructs |
| BSL Printer | AST | `.bsl` | Generate final source code |

---

# 28. Command-Line Mapping

The architecture can also be mapped to the public CLI.

### Discover modules

```powershell
bsl-decompiler-x64.exe scan configuration.cf
```

### Inspect bytecode

```powershell
bsl-decompiler-x64.exe disasm configuration.cf output
```

### Run the CFG decompiler

```powershell
bsl-decompiler-x64.exe decompile configuration.cf output --engine cfg
```

### Inspect the CFG

```powershell
--dump-cfg
```

### Inspect IR and AST

```powershell
--dump-ir
```

### Inspect SSA

```powershell
--dump-ssa
```

### Compare reconstruction engines

```powershell
bsl-decompiler-x64.exe compare-engines configuration.cf
```

### Analyze opcode usage

```powershell
bsl-decompiler-x64.exe opcode-stats configuration.cf
```

---

# 29. Architecture at a Glance

```text
┌──────────────────────────────────────────────┐
│           1C Container Layer                │
│       CF / CFE / EPF / ERF                 │
└───────────────────┬──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────┐
│        Module Discovery Layer               │
│ source / compiled_only classification       │
└───────────────────┬──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────┐
│          Bytecode Layer                     │
│ decoder / instructions / operands           │
└───────────────────┬──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────┐
│       Control-Flow Analysis Layer           │
│ basic blocks / CFG / branches               │
└───────────────────┬──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────┐
│        Semantic Analysis Layer              │
│ symbolic execution / abstract values        │
└───────────────────┬──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────┐
│       Intermediate Representation           │
│                IR                           │
└───────────────────┬──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────┐
│          Data-Flow Layer                    │
│           SSA / Phi values                  │
└───────────────────┬──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────┐
│       Source Reconstruction Layer           │
│ AST / structuring / deobfuscation           │
└───────────────────┬──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────┐
│            BSL Generation                   │
│              *.bsl                          │
└──────────────────────────────────────────────┘
```

---

# See Also

- [Project README](https://github.com/d0codesoft/bsl-1c-decompiler-public)
- [Installation](https://github.com/d0codesoft/bsl-1c-decompiler-public/blob/main/docs/installation.md)
- [Usage](https://github.com/d0codesoft/bsl-1c-decompiler-public/blob/main/docs/usage.md)
- [Releases](https://github.com/d0codesoft/bsl-1c-decompiler-public/releases)
- [Third-Party Notices](https://github.com/d0codesoft/bsl-1c-decompiler-public/blob/main/THIRD_PARTY_NOTICES.md)

---

## Terminology

**BSL**  
Business Source Language, the programming language used by 1C:Enterprise.

**Bytecode**  
Low-level compiled representation executed by the platform.

**Basic Block**  
A linear sequence of instructions with a single entry point and no internal control-flow branches.

**CFG — Control Flow Graph**  
A graph representing possible execution paths between basic blocks.

**Symbolic Execution**  
Analysis where expressions are propagated symbolically instead of being evaluated only with concrete runtime values.

**IR — Intermediate Representation**  
A semantic representation between low-level bytecode and high-level source syntax.

**SSA — Static Single Assignment**  
A representation where each variable definition receives a unique version.

**Phi Value**  
An SSA construct representing a value selected from multiple incoming control-flow paths.

**AST — Abstract Syntax Tree**  
A hierarchical representation of source-level program constructs.

**Structuring**  
The process of converting arbitrary CFG regions and jumps into structured constructs such as conditions and loops.

**Deobfuscation**  
Semantics-preserving simplification of intentionally or incidentally complicated program representation.