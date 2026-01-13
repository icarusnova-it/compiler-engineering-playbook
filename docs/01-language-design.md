# Language Design

> **Icarus Nova** | Principles and patterns for designing languages.

## Overview

Before building a compiler, you need to design the language. Language design is the foundation of compiler construction. This chapter covers principles and patterns for designing languages that are both powerful and practical.

## Design Principles

### 1. Clarity

**Principle:** The language should be easy to read and understand.

**Application:**
- Clear syntax
- Intuitive keywords
- Consistent naming
- Minimal ambiguity

**Example:**
```javascript
// Clear
if (age >= 18) {
    allowAccess();
}

// Less clear
age >= 18 ? allowAccess() : denyAccess();
```

### 2. Consistency

**Principle:** Similar constructs should work similarly.

**Application:**
- Consistent syntax patterns
- Uniform naming conventions
- Predictable behavior
- Regular grammar

**Example:**
```python
# Consistent: all function calls use parentheses
print("Hello")
len([1, 2, 3])
max(1, 2, 3)

# Inconsistent would be:
print "Hello"  # No parentheses
len([1, 2, 3])  # Parentheses
```

### 3. Expressiveness

**Principle:** The language should allow concise expression of common patterns.

**Application:**
- High-level abstractions
- Domain-specific constructs
- Syntactic sugar
- Powerful primitives

**Example:**
```python
# Expressive: list comprehension
squares = [x**2 for x in range(10)]

# Less expressive: explicit loop
squares = []
for x in range(10):
    squares.append(x**2)
```

### 4. Safety

**Principle:** The language should prevent common errors.

**Application:**
- Type checking
- Null safety
- Bounds checking
- Memory safety

**Example:**
```rust
// Safe: compiler prevents null pointer
let x: Option<i32> = Some(5);
match x {
    Some(value) => println!("{}", value),
    None => println!("No value"),
}
```

### 5. Extensibility

**Principle:** The language should be extensible.

**Application:**
- Macros
- Metaprogramming
- Plugin systems
- DSL embedding

## Language Components

### 1. Lexical Structure

**Tokens:**
- Keywords: `if`, `while`, `function`
- Identifiers: variable names, function names
- Literals: numbers, strings, booleans
- Operators: `+`, `-`, `*`, `/`
- Punctuation: `(`, `)`, `{`, `}`, `;`

**Design Considerations:**
- Reserved words vs. contextual keywords
- Operator precedence and associativity
- String and comment delimiters
- Whitespace handling

### 2. Syntax Structure

**Grammar:**
- Expressions: arithmetic, logical, function calls
- Statements: assignments, conditionals, loops
- Declarations: variables, functions, types
- Modules: organization and scoping

**Design Considerations:**
- Ambiguity resolution
- Operator precedence
- Statement vs. expression
- Block structure

### 3. Semantic Structure

**Type System:**
- Static vs. dynamic typing
- Type inference
- Type safety
- Polymorphism

**Scoping:**
- Global vs. local scope
- Block scope
- Function scope
- Module scope

**Memory Management:**
- Manual vs. automatic
- Garbage collection
- Ownership (Rust)
- Reference counting

## Language Design Patterns

### Pattern 1: Expression-Oriented

**Characteristics:**
- Everything is an expression
- Statements return values
- Functional style

**Example:**
```rust
let result = if condition {
    value1
} else {
    value2
};
```

### Pattern 2: Statement-Oriented

**Characteristics:**
- Clear separation of statements and expressions
- Imperative style
- Explicit control flow

**Example:**
```java
if (condition) {
    return value1;
} else {
    return value2;
}
```

### Pattern 3: Declarative

**Characteristics:**
- Describe what, not how
- High-level abstractions
- Domain-specific

**Example:**
```sql
SELECT name, age
FROM users
WHERE age >= 18
ORDER BY name;
```

## Design Process

### Step 1: Define Requirements

**Questions:**
- What problem does the language solve?
- Who is the target audience?
- What are the key use cases?
- What are the constraints?

### Step 2: Design Syntax

**Activities:**
- Define lexical tokens
- Design grammar
- Create syntax examples
- Validate readability

### Step 3: Define Semantics

**Activities:**
- Define type system
- Specify scoping rules
- Define evaluation order
- Specify error handling

### Step 4: Prototype

**Activities:**
- Build minimal compiler
- Test with examples
- Iterate on design
- Gather feedback

## Common Pitfalls

### Pitfall 1: Over-Engineering

**Problem:** Adding too many features too early.

**Solution:** Start simple, add features incrementally.

### Pitfall 2: Ambiguity

**Problem:** Grammar allows multiple interpretations.

**Solution:** Use precedence rules, left-to-right evaluation, or explicit disambiguation.

### Pitfall 3: Inconsistency

**Problem:** Similar constructs work differently.

**Solution:** Establish design principles and follow them consistently.

### Pitfall 4: Ignoring Users

**Problem:** Designing for theoretical purity, not practical use.

**Solution:** Involve users early, gather feedback, iterate.

## Example: Mini Language Design

### Requirements

**Purpose:** Simple calculator with variables.

**Features:**
- Arithmetic operations
- Variables
- Assignment
- Print statements

### Syntax Design

**Tokens:**
- Keywords: `let`, `print`
- Operators: `+`, `-`, `*`, `/`, `=`
- Literals: numbers
- Identifiers: variable names
- Punctuation: `;`, `(`, `)`

**Grammar:**
```
program := statement*
statement := let_statement | print_statement
let_statement := 'let' identifier '=' expression ';'
print_statement := 'print' expression ';'
expression := term (('+' | '-') term)*
term := factor (('*' | '/') factor)*
factor := number | identifier | '(' expression ')'
```

### Example Program

```
let x = 10;
let y = 20;
let sum = x + y;
print sum;
```

## Next Steps

1. **Lexical Analysis**: [02-lexical-analysis.md](./02-lexical-analysis.md)
2. **Syntax Analysis**: [03-syntax-analysis.md](./03-syntax-analysis.md)

## Related Documents

- [Mini Language Specification](../examples/mini-language-spec.md)
- [Lexer Flow Diagram](../diagrams/lexer-flow.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team  
**Version:** 1.0
