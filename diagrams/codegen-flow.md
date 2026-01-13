# Code Generation Flow

> **Icarus Nova** | Code generation flow diagram.

## Overview

This diagram shows the code generation process from IR to target code.

## Code Generation Flow Diagram

```mermaid
graph TD
    Start[Start] --> IR[Optimized IR]
    IR --> Select[Instruction Selection]
    Select --> Alloc[Register Allocation]
    Alloc --> Schedule[Instruction Scheduling]
    Schedule --> Emit[Code Emission]
    Emit --> Target[Target Code]
    Target --> End[End]
    
    style Start fill:#90EE90
    style IR fill:#87CEEB
    style Target fill:#FFE4B5
    style End fill:#90EE90
```

## Related Documents

- [Code Generation](../docs/08-code-generation.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
