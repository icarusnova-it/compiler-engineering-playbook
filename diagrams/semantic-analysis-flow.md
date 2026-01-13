# Semantic Analysis Flow

> **Icarus Nova** | Semantic analysis flow diagram.

## Overview

This diagram shows the semantic analysis process including type checking and symbol resolution.

## Semantic Analysis Flow Diagram

```mermaid
graph TD
    Start[Start] --> AST[AST]
    AST --> Build[Build Symbol Table]
    Build --> Resolve[Resolve Names]
    Resolve --> TypeCheck[Type Check]
    TypeCheck --> Validate[Validate Rules]
    Validate --> Check{Valid?}
    
    Check -->|Yes| Annotate[Annotate AST]
    Check -->|No| Error[Report Error]
    
    Annotate --> ValidAST[Validated AST]
    Error --> End[End]
    ValidAST --> End
    
    style Start fill:#90EE90
    style ValidAST fill:#87CEEB
    style Error fill:#FF6B6B
    style End fill:#FFE4B5
```

## Related Documents

- [Semantic Analysis](../docs/05-semantic-analysis.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
