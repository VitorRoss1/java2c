**English** | [Português (BR)](README.pt-BR.md)
 
# Java2c
 
**A transpiler from a procedural subset of Java to C**, written in C with Flex and Bison. It performs full lexical, syntactic and semantic analysis, generates an intermediate representation (three-address code), optimizes it and emits compilable C.
 
Group project for the Compilers 1 course (Software Engineering, University of Brasília, UnB).
 
[![Docs](https://img.shields.io/badge/docs-MkDocs-blue)](https://thatsrenan.github.io/java2c/)
![C](https://img.shields.io/badge/C-Flex%20%2B%20Bison-informational)
![Tests](https://img.shields.io/badge/tests-make%20check-success)
 
## What it does
 
Java goes in, C comes out. The generated C compiles and behaves like the original.
 
## Pipeline
 
```mermaid
flowchart LR
    A[Java] --> B[Lexer<br/>Flex]
    B --> C[Parser<br/>Bison]
    C --> D[AST + Symbol table]
    D --> E[Semantic and<br/>flow analysis]
    E --> F[IR / TAC]
    F --> G[Optimizer]
    G --> H[C code]
```
 
## Technical highlights
 
- **Complete front-end:** Flex lexer, Bison parser, AST construction.
- **Symbol table** built as a stack of scopes with one hash table per scope (global, implicit `main`, method, block/`for`), tracking category, type, line, initialization state and function signatures.
- **`javac`-style semantic checks:**
  - undeclared variables/functions, redeclaration and shadowing;
  - type mismatches in assignments, returns, operators and conditions;
  - `break`/`continue` outside loops;
  - non-`void` methods that don't return on every path;
  - unreachable code;
  - variables read before being initialized, considering all paths.
- **Three-address code (TAC) IR** with automatic renaming (same-named variables in different blocks, clashes with C reserved words and with temporaries).
- **IR optimizations** and **two C generation modes:** with temporaries (`--c`) or with inlined expressions (`--c-clean`).
- **Constant folding** (`const_eval`) and Java-like conversion rules such as `char c = 65;`.
- **Automated tests:** each phase has its own suite (lexer, scope, IR and codegen). For codegen, the generated C is compiled and executed against the expected output.
- **Technical documentation** built with MkDocs, including token, syntax/semantics and symbol table specifications.

## Team
 
| Name | GitHub |
|---|---|
| Caio | [@CaioMota16](https://github.com/CaioMota16) |
| Felype | [@Flyxs](https://github.com/Flyxs) |
| Renan | [@thatsrenan](https://github.com/thatsrenan) |
| Vitor | [@VitorRoss1](https://github.com/VitorRoss1) |


## Getting started
 
Requirements: `flex`, `bison` and a C compiler.
 
```bash
sudo apt update && sudo apt install flex bison build-essential git -y
 
git clone https://github.com/thatsrenan/java2c.git
cd java2c
make
```
 
Usage:
 
```bash
./protoparser examples/exemplo1.java                          # validate the program
./protoparser --tabela examples/escopo/E09.java               # print the symbol table
./protoparser --ir examples/ir/I03.java                       # print the IR (TAC)
./protoparser --c -o saida.c examples/codegen/C01.java        # generate C with temporaries
./protoparser --c-clean -o saida.c examples/codegen/C01.java  # generate C with inlined expressions
```
 
The exit code is `0` only when there are no lexical, syntactic or semantic errors. Semantic errors are reported in this format (messages are in Portuguese, since the project was built for a Brazilian course):
 
```text
ERRO SEMANTICO na linha N: <description>
```
 
## Tests
 
```bash
make check               # full suite
make test-check          # lexer against examples/lexico/esperado.txt
make test-escopo-check   # parser + symbol table against examples/escopo/esperado.txt
make test-ir-check       # IR (TAC) against examples/ir/*.tac
make test-codegen-check  # generated C, compiled and executed against examples/codegen
```
 
## Repository structure
 
```
java2c
├── lexer/lexer.l           # lexical analysis (Flex)
├── parser/parser.y         # syntax analysis (Bison)
├── src/
│   ├── main.c
│   ├── symbol_table.{c,h}  # scope stack + hash tables
│   ├── semantic_flow.{c,h} # returns, reachability, initialization
│   ├── const_eval.{c,h}    # constant expressions
│   ├── ir.{c,h}            # TAC structures and printing
│   ├── ir_gen.{c,h}        # AST -> TAC
│   ├── ir_opt.{c,h}        # IR optimizations
│   └── codegen.{c,h}       # IR -> C
├── tests/                  # check scripts
├── examples/               # test cases per phase
├── docs/                   # MkDocs documentation (in Portuguese)
└── Makefile
```
 
## Documentation
 
Full technical documentation lives in [`docs/`](docs/) and is written in Portuguese. To run it locally:
 
```bash
pip install -r requirements-docs.txt
mkdocs serve
```
 
Published version: <https://thatsrenan.github.io/java2c/>
 
## AI usage statement
 
Because the subject is hard to grasp and involves complex programming, AI was used throughout the project, across different models, as support for the team. No decision was made by the AI: every deliverable was reviewed by the maintainers and received corrections, including adjustments beyond the original scope. Full statement in [`docs/development/ai-usage.md`](docs/development/ai-usage.md).
 
## Contributing
 
1. Fork the repository.
2. Create a branch: `git checkout -b my-feature`
3. Commit and open a pull request.
 
 
