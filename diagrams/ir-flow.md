# IR Flow

> **Icarus Nova** | Intermediate representation flow.

## Overview

This diagram shows how IR is generated and optimized.

## IR Flow Diagram

```mermaid
graph LR
    AST[Validated AST] --> IRGen[IR Generation]
    IRGen --> IR[Intermediate Representation]
    IR --> Opt1[Dead Code Elimination]
    Opt1 --> Opt2[Constant Folding]
    Opt2 --> Opt3[Common Subexpression Elimination]
    Opt3 --> Opt4[Loop Optimizations]
    Opt4 --> OptIR[Optimized IR]
    OptIR --> CodeGen[Code Generation]
    CodeGen --> Target[Target Code]
    
    style AST fill:#90EE90
    style IR fill:#87CEEB
    style OptIR fill:#FFD700
    style Target fill:#FFE4B5
```

## Related Documents

- [Intermediate Representation](../docs/06-intermediate-representation.md)
- [Optimizations](../docs/07-optimizations.md)
- [IR Example](../examples/ir-example.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
