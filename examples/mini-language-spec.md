# Mini Language Specification

> **Icarus Nova** | Example language specification.

## Overview

This document defines a minimal programming language for learning compiler construction.

## Language Features

### 1. Variables

**Declaration:**
```
let x = 10;
```

**Assignment:**
```
x = 20;
```

### 2. Arithmetic

**Operations:**
- Addition: `+`
- Subtraction: `-`
- Multiplication: `*`
- Division: `/`

**Example:**
```
let sum = 10 + 20;
let product = 5 * 6;
```

### 3. Print Statement

**Syntax:**
```
print expression;
```

**Example:**
```
print 42;
print x;
print x + y;
```

## Grammar

```
program := statement*

statement := let_statement | print_statement | assignment_statement

let_statement := 'let' identifier '=' expression ';'

assignment_statement := identifier '=' expression ';'

print_statement := 'print' expression ';'

expression := term (('+' | '-') term)*

term := factor (('*' | '/') factor)*

factor := number | identifier | '(' expression ')'
```

## Example Program

```
let x = 10;
let y = 20;
let sum = x + y;
print sum;
```

## Tokens

- Keywords: `let`, `print`
- Identifiers: `[a-zA-Z_][a-zA-Z0-9_]*`
- Numbers: `[0-9]+`
- Operators: `+`, `-`, `*`, `/`, `=`
- Punctuation: `;`

## Related Documents

- [Language Design](../docs/01-language-design.md)
- [Tokens Example](./tokens-example.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
