# Semantic Analysis

> **Icarus Nova** | Type systems, symbol tables, and validation.

## Overview

Semantic analysis is the third phase of compilation. It validates the program's meaning, performs type checking, resolves symbols, and ensures the program follows language rules.

## What is Semantic Analysis?

**Semantic analysis** validates that the program is meaningful and correct according to the language's rules.

**Tasks:**
- Type checking
- Symbol resolution
- Scope analysis
- Name binding
- Constant evaluation

## Symbol Tables

### What is a Symbol Table?

A **symbol table** maps identifiers to their declarations and information.

**Information Stored:**
- Name
- Type
- Scope
- Kind (variable, function, type)
- Attributes

### Implementation

**Simple Symbol Table:**
```java
class SymbolTable {
    private Map<String, Symbol> symbols = new HashMap<>();
    private SymbolTable parent;
    
    public void define(String name, Symbol symbol) {
        symbols.put(name, symbol);
    }
    
    public Symbol lookup(String name) {
        Symbol symbol = symbols.get(name);
        if (symbol != null) {
            return symbol;
        }
        if (parent != null) {
            return parent.lookup(name);
        }
        return null;
    }
}
```

**Symbol Class:**
```java
class Symbol {
    private String name;
    private Type type;
    private SymbolKind kind;
    private int scopeLevel;
    
    public Symbol(String name, Type type, SymbolKind kind) {
        this.name = name;
        this.type = type;
        this.kind = kind;
    }
}
```

### Scoping

**Scope Types:**
- **Global Scope**: Top-level declarations
- **Function Scope**: Function parameters and locals
- **Block Scope**: Variables in blocks
- **Module Scope**: Module-level declarations

**Scope Implementation:**
```java
class ScopeManager {
    private SymbolTable currentScope;
    private Stack<SymbolTable> scopeStack = new Stack<>();
    
    public void enterScope() {
        SymbolTable newScope = new SymbolTable(currentScope);
        scopeStack.push(currentScope);
        currentScope = newScope;
    }
    
    public void exitScope() {
        currentScope = scopeStack.pop();
    }
}
```

## Type Systems

### Type Checking

**Purpose:** Ensure operations are type-safe.

**Checks:**
- Type compatibility
- Operator applicability
- Function argument types
- Return type consistency

**Example:**
```java
class TypeChecker {
    public Type checkBinaryExpression(BinaryExpressionNode node) {
        Type leftType = checkExpression(node.getLeft());
        Type rightType = checkExpression(node.getRight());
        
        if (!areCompatible(leftType, rightType, node.getOperator())) {
            throw new TypeError("Incompatible types for operator");
        }
        
        return getResultType(leftType, rightType, node.getOperator());
    }
}
```

### Type Inference

**Purpose:** Automatically determine types.

**Approach:**
- Analyze usage
- Propagate types
- Resolve constraints

**Example:**
```java
// Type inference
let x = 10;  // x: int
let y = x + 5;  // y: int
```

### Type Coercion

**Purpose:** Convert types when needed.

**Examples:**
- Implicit conversion: `int + float` → `float`
- Explicit conversion: `(int) 3.14`
- Type promotion

## Name Resolution

### Resolution Process

**Steps:**
1. Build symbol table
2. Resolve identifiers
3. Check for undefined names
4. Check for duplicate declarations

**Example:**
```java
class NameResolver {
    private SymbolTable symbolTable;
    
    public void resolve(ASTNode node) {
        if (node instanceof IdentifierNode) {
            IdentifierNode id = (IdentifierNode) node;
            Symbol symbol = symbolTable.lookup(id.getName());
            if (symbol == null) {
                throw new SemanticError("Undefined variable: " + id.getName());
            }
            id.setSymbol(symbol);
        }
        // Resolve children
        for (ASTNode child : node.getChildren()) {
            resolve(child);
        }
    }
}
```

## Semantic Checks

### 1. Variable Declaration

**Checks:**
- Variable not already declared in scope
- Initializer type matches variable type
- Variable used before declaration (if not allowed)

### 2. Function Calls

**Checks:**
- Function exists
- Argument count matches
- Argument types match
- Return type matches usage

### 3. Control Flow

**Checks:**
- Condition is boolean
- Break/continue in loops
- Return in functions

### 4. Type Safety

**Checks:**
- Operations on compatible types
- No null dereference
- Array bounds (if static)

## Error Reporting

### Error Types

**1. Undefined Variable:**
```
Error: Undefined variable 'x' at line 5, column 10
```

**2. Type Mismatch:**
```
Error: Type mismatch: expected int, found string at line 3, column 15
```

**3. Duplicate Declaration:**
```
Error: Variable 'x' already declared at line 2, column 5
```

**4. Wrong Argument Count:**
```
Error: Function 'add' expects 2 arguments, got 3 at line 7, column 12
```

## Implementation

### Semantic Analyzer

```java
class SemanticAnalyzer {
    private SymbolTable symbolTable;
    private TypeChecker typeChecker;
    private NameResolver nameResolver;
    
    public void analyze(ProgramNode program) {
        // Build symbol table
        buildSymbolTable(program);
        
        // Resolve names
        nameResolver.resolve(program);
        
        // Type check
        typeChecker.check(program);
        
        // Additional checks
        performAdditionalChecks(program);
    }
    
    private void buildSymbolTable(ProgramNode program) {
        for (StatementNode stmt : program.getStatements()) {
            if (stmt instanceof LetStatementNode) {
                LetStatementNode let = (LetStatementNode) stmt;
                Symbol symbol = new Symbol(let.getName(), inferType(let.getValue()), SymbolKind.VARIABLE);
                symbolTable.define(let.getName(), symbol);
            }
        }
    }
}
```

## Best Practices

### 1. Clear Error Messages

- Include location
- Show expected vs. actual
- Suggest fixes

### 2. Efficient Symbol Tables

- Use hash tables
- Scope-aware lookup
- Cache lookups

### 3. Comprehensive Checks

- Check all rules
- Report all errors
- Don't stop on first error

### 4. Type System Design

- Balance safety and flexibility
- Clear type rules
- Good error messages

## Next Steps

1. **Intermediate Representation**: [06-intermediate-representation.md](./06-intermediate-representation.md)
2. **Optimizations**: [07-optimizations.md](./07-optimizations.md)

## Related Documents

- [Semantic Analysis Flow Diagram](../diagrams/semantic-analysis-flow.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team  
**Version:** 1.0
