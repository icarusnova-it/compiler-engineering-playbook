# Tokens Example

> **Icarus Nova** | Example token stream.

## Overview

This document shows example token streams for the mini language.

## Source Code

```
let x = 10;
print x;
```

## Token Stream

```
Token(LET, "let", line=1, column=1)
Token(IDENTIFIER, "x", line=1, column=5)
Token(EQUALS, "=", line=1, column=7)
Token(NUMBER, "10", line=1, column=9)
Token(SEMICOLON, ";", line=1, column=11)
Token(PRINT, "print", line=2, column=1)
Token(IDENTIFIER, "x", line=2, column=7)
Token(SEMICOLON, ";", line=2, column=8)
Token(EOF, null, line=3, column=1)
```

## Token Types

- `LET`: Keyword "let"
- `PRINT`: Keyword "print"
- `IDENTIFIER`: Variable names
- `NUMBER`: Numeric literals
- `EQUALS`: Assignment operator
- `SEMICOLON`: Statement terminator
- `EOF`: End of file

## Related Documents

- [Lexical Analysis](../docs/02-lexical-analysis.md)
- [Mini Language Specification](./mini-language-spec.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
