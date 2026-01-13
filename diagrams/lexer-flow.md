# Lexer Flow

> **Icarus Nova** | Lexical analysis flow diagram.

## Overview

This diagram shows how a lexer processes source code into tokens.

## Lexer Flow Diagram

```mermaid
graph TD
    Start[Start] --> Read[Read Character]
    Read --> Check{Character Type?}
    Check -->|Letter| Identifier[Read Identifier]
    Check -->|Digit| Number[Read Number]
    Check -->|Quote| String[Read String]
    Check -->|Operator| Operator[Read Operator]
    Check -->|Whitespace| Skip[Skip Whitespace]
    Check -->|EOF| End[End]
    
    Identifier --> Keyword{Is Keyword?}
    Keyword -->|Yes| Token1[Keyword Token]
    Keyword -->|No| Token2[Identifier Token]
    
    Number --> Token3[Number Token]
    String --> Token4[String Token]
    Operator --> Token5[Operator Token]
    Skip --> Read
    
    Token1 --> Read
    Token2 --> Read
    Token3 --> Read
    Token4 --> Read
    Token5 --> Read
    
    style Start fill:#90EE90
    style End fill:#FFE4B5
```

## Related Documents

- [Lexical Analysis](../docs/02-lexical-analysis.md)
- [Tokens Example](../examples/tokens-example.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
