# Compiler Pipeline

> **Icarus Nova** | Complete compiler pipeline visualization.

## Overview

This diagram shows the complete compiler pipeline from source code to target code.

## Compiler Pipeline Diagram

```mermaid
graph LR
    Source[Source Code] --> Lexer[Lexical Analysis]
    Lexer --> Tokens[Tokens]
    Tokens --> Parser[Syntax Analysis]
    Parser --> AST[Abstract Syntax Tree]
    AST --> Semantic[Semantic Analysis]
    Semantic --> ValidAST[Validated AST]
    ValidAST --> IRGen[IR Generation]
    IRGen --> IR[Intermediate Representation]
    IR --> Opt[Optimization]
    Opt --> OptIR[Optimized IR]
    OptIR --> CodeGen[Code Generation]
    CodeGen --> Target[Target Code]
    
    style Source fill:#90EE90
    style Target fill:#FFE4B5
    style IR fill:#87CEEB
```

## Pipeline Phases

### 1. Lexical Analysis
- **Input:** Source code (character stream)
- **Output:** Tokens
- **Purpose:** Break source into meaningful units

### 2. Syntax Analysis
- **Input:** Tokens
- **Output:** Abstract Syntax Tree (AST)
- **Purpose:** Understand program structure

### 3. Semantic Analysis
- **Input:** AST
- **Output:** Validated AST with type information
- **Purpose:** Type checking, symbol resolution

### 4. IR Generation
- **Input:** Validated AST
- **Output:** Intermediate Representation (IR)
- **Purpose:** Platform-independent representation

### 5. Optimization
- **Input:** IR
- **Output:** Optimized IR
- **Purpose:** Improve code efficiency

### 6. Code Generation
- **Input:** Optimized IR
- **Output:** Target code
- **Purpose:** Generate executable code

## Related Documents

- [Introduction](../docs/00-introduction.md)
- [Lexical Analysis](../docs/02-lexical-analysis.md)
- [Syntax Analysis](../docs/03-syntax-analysis.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
