# Parser AST Flow

> **Icarus Nova** | Parser and AST construction flow.

## Overview

This diagram shows how a parser builds an AST from tokens.

## Parser AST Flow Diagram

```mermaid
graph TD
    Start[Start] --> Tokens[Token Stream]
    Tokens --> Parse[Parse Expression]
    Parse --> Term[Parse Term]
    Term --> Factor[Parse Factor]
    Factor --> Check{Token Type?}
    
    Check -->|Number| Num[Number Node]
    Check -->|Identifier| Id[Identifier Node]
    Check -->|Operator| Op[Operator Node]
    Check -->|Parenthesis| Paren[Parse Expression]
    
    Num --> Build[Build AST Node]
    Id --> Build
    Op --> Build
    Paren --> Build
    
    Build --> Combine[Combine Nodes]
    Combine --> AST[Abstract Syntax Tree]
    AST --> End[End]
    
    style Start fill:#90EE90
    style AST fill:#87CEEB
    style End fill:#FFE4B5
```

## Related Documents

- [Syntax Analysis](../docs/03-syntax-analysis.md)
- [AST Design](../docs/04-ast-design.md)
- [AST Example](../examples/ast-example.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
