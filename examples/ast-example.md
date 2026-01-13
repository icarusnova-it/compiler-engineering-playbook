# AST Example

> **Icarus Nova** | Example Abstract Syntax Tree.

## Overview

This document shows an example AST for the mini language.

## Source Code

```
let x = 10 + 20;
print x;
```

## AST Structure

```
ProgramNode
  statements:
    - LetStatementNode
        name: "x"
        value: BinaryExpressionNode
            operator: +
            left: NumberLiteralNode(10)
            right: NumberLiteralNode(20)
    - PrintStatementNode
        value: IdentifierNode("x")
```

## Visual Representation

```
Program
├── LetStatement
│   ├── name: "x"
│   └── value: BinaryExpression
│       ├── operator: +
│       ├── left: NumberLiteral(10)
│       └── right: NumberLiteral(20)
└── PrintStatement
    └── value: Identifier("x")
```

## Related Documents

- [Syntax Analysis](../docs/03-syntax-analysis.md)
- [AST Design](../docs/04-ast-design.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
