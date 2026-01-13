# AST Design

> **Icarus Nova** | Designing effective Abstract Syntax Trees.

## Overview

The Abstract Syntax Tree (AST) is the core data structure of a compiler. A well-designed AST makes all subsequent phases (semantic analysis, optimization, code generation) easier and more efficient.

## AST Principles

### 1. Abstraction

**Principle:** AST should abstract away syntax details.

**Example:**
```
Source: x = 1 + 2 * 3;

AST (abstract):
AssignmentExpression
  target: Identifier("x")
  value: BinaryExpression
    operator: +
    left: NumberLiteral(1)
    right: BinaryExpression
      operator: *
      left: NumberLiteral(2)
      right: NumberLiteral(3)
```

**Not in AST:**
- Parentheses (handled by precedence)
- Semicolons (statement boundaries)
- Whitespace
- Comments

### 2. Structure

**Principle:** AST should reflect program structure.

**Hierarchy:**
- Program → Statements
- Statement → Expressions
- Expression → Terms, Factors
- Term → Operators, Operands

### 3. Immutability

**Principle:** AST nodes should be immutable.

**Benefits:**
- Safe sharing
- Easier reasoning
- Thread safety
- Enables caching

**Example:**
```java
class BinaryExpressionNode {
    private final ExpressionNode left;
    private final Token operator;
    private final ExpressionNode right;
    
    public BinaryExpressionNode(ExpressionNode left, Token operator, ExpressionNode right) {
        this.left = left;
        this.operator = operator;
        this.right = right;
    }
    
    // No setters - immutable
}
```

### 4. Typed Nodes

**Principle:** Each node type should be explicit.

**Benefits:**
- Type safety
- Clear structure
- Easy traversal
- Pattern matching

## Node Design Patterns

### Pattern 1: Visitor Pattern

**Purpose:** Separate operations from structure.

**Structure:**
```java
interface ASTVisitor<T> {
    T visitProgram(ProgramNode node);
    T visitLetStatement(LetStatementNode node);
    T visitBinaryExpression(BinaryExpressionNode node);
    // ... more visit methods
}

class ASTNode {
    abstract <T> T accept(ASTVisitor<T> visitor);
}

class BinaryExpressionNode extends ASTNode {
    @Override
    <T> T accept(ASTVisitor<T> visitor) {
        return visitor.visitBinaryExpression(this);
    }
}
```

**Usage:**
```java
class TypeChecker implements ASTVisitor<Type> {
    @Override
    public Type visitBinaryExpression(BinaryExpressionNode node) {
        Type leftType = node.getLeft().accept(this);
        Type rightType = node.getRight().accept(this);
        return checkTypes(leftType, rightType, node.getOperator());
    }
}
```

### Pattern 2: Composite Pattern

**Purpose:** Represent tree structures uniformly.

**Structure:**
```java
abstract class ASTNode {
    abstract void accept(Visitor visitor);
}

class ProgramNode extends ASTNode {
    private List<StatementNode> statements;
}

class StatementNode extends ASTNode {
    // Base for all statements
}

class ExpressionNode extends ASTNode {
    // Base for all expressions
}
```

### Pattern 3: Builder Pattern

**Purpose:** Construct complex ASTs easily.

**Example:**
```java
ASTBuilder builder = new ASTBuilder();
ProgramNode program = builder
    .letStatement("x", number(10))
    .printStatement(identifier("x"))
    .build();
```

## Common Node Types

### 1. Program Node

```java
class ProgramNode {
    private List<StatementNode> statements;
    
    public ProgramNode(List<StatementNode> statements) {
        this.statements = statements;
    }
}
```

### 2. Statement Nodes

```java
class LetStatementNode {
    private String name;
    private ExpressionNode value;
}

class PrintStatementNode {
    private ExpressionNode value;
}

class IfStatementNode {
    private ExpressionNode condition;
    private StatementNode thenBranch;
    private StatementNode elseBranch;
}

class WhileStatementNode {
    private ExpressionNode condition;
    private StatementNode body;
}
```

### 3. Expression Nodes

```java
class BinaryExpressionNode {
    private ExpressionNode left;
    private Token operator;
    private ExpressionNode right;
}

class UnaryExpressionNode {
    private Token operator;
    private ExpressionNode operand;
}

class NumberLiteralNode {
    private Number value;
}

class StringLiteralNode {
    private String value;
}

class IdentifierNode {
    private String name;
}

class FunctionCallNode {
    private IdentifierNode name;
    private List<ExpressionNode> arguments;
}
```

## AST Traversal

### 1. Depth-First Traversal

**Pre-order:**
```java
void traversePreOrder(ASTNode node) {
    visit(node);
    for (ASTNode child : node.getChildren()) {
        traversePreOrder(child);
    }
}
```

**Post-order:**
```java
void traversePostOrder(ASTNode node) {
    for (ASTNode child : node.getChildren()) {
        traversePostOrder(child);
    }
    visit(node);
}
```

### 2. Visitor Pattern Traversal

**Implementation:**
```java
class ASTPrinter implements ASTVisitor<String> {
    @Override
    public String visitBinaryExpression(BinaryExpressionNode node) {
        String left = node.getLeft().accept(this);
        String right = node.getRight().accept(this);
        return "(" + left + " " + node.getOperator() + " " + right + ")";
    }
}
```

## AST Transformations

### 1. Simplification

**Purpose:** Simplify AST for optimization.

**Examples:**
- Constant folding: `1 + 2` → `3`
- Dead code elimination
- Common subexpression elimination

### 2. Normalization

**Purpose:** Normalize AST structure.

**Examples:**
- Flatten nested expressions
- Normalize operator precedence
- Standardize node types

### 3. Annotation

**Purpose:** Add metadata to nodes.

**Examples:**
- Type information
- Symbol references
- Optimization hints

## Best Practices

### 1. Clear Node Types

- One class per node type
- Descriptive names
- Consistent structure

### 2. Immutable Nodes

- No setters
- Final fields
- Copy-on-write for modifications

### 3. Efficient Traversal

- Visitor pattern for operations
- Caching for repeated traversals
- Lazy evaluation when possible

### 4. Good Documentation

- Document node purpose
- Document relationships
- Document invariants

## Next Steps

1. **Semantic Analysis**: [05-semantic-analysis.md](./05-semantic-analysis.md)
2. **Intermediate Representation**: [06-intermediate-representation.md](./06-intermediate-representation.md)

## Related Documents

- [AST Example](../examples/ast-example.md)
- [Parser AST Flow Diagram](../diagrams/parser-ast-flow.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team  
**Version:** 1.0
