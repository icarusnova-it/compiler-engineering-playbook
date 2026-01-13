# Intermediate Representation

> **Icarus Nova** | IR design and optimization.

## Overview

Intermediate Representation (IR) is a platform-independent representation of the program that enables optimization and multi-target code generation. A well-designed IR is crucial for compiler flexibility and performance.

## What is IR?

**Intermediate Representation (IR)** is a language between the source language and target code. It abstracts away platform-specific details while preserving program semantics.

**Benefits:**
- Platform independence
- Enables optimization
- Multi-target code generation
- Simplifies compiler architecture

## IR Design Principles

### 1. Platform Independence

**Principle:** IR should not depend on target architecture.

**Benefits:**
- Same IR for multiple targets
- Architecture-agnostic optimizations
- Easier porting

### 2. Expressiveness

**Principle:** IR should express all source language features.

**Requirements:**
- Control flow
- Data structures
- Functions
- Memory operations

### 3. Optimization-Friendly

**Principle:** IR should enable effective optimizations.

**Features:**
- SSA form
- Explicit control flow
- Clear data dependencies

## IR Forms

### 1. Abstract Syntax Tree (AST)

**Characteristics:**
- Tree structure
- High-level
- Source-like

**Use Cases:**
- Source-to-source translation
- High-level optimizations
- Language transformations

### 2. Three-Address Code (TAC)

**Characteristics:**
- Linear representation
- Three operands per instruction
- Explicit temporaries

**Example:**
```
t1 = a + b
t2 = t1 * c
x = t2
```

### 3. Static Single Assignment (SSA)

**Characteristics:**
- Each variable assigned once
- Phi functions for merges
- Clear data flow

**Example:**
```
x1 = 10
if (condition) {
    x2 = 20
} else {
    x3 = 30
}
x4 = phi(x2, x3)  // Merge point
```

### 4. Control Flow Graph (CFG)

**Characteristics:**
- Basic blocks
- Edges represent control flow
- Explicit branches

**Structure:**
```
Block 1:
  x = 10
  if (x > 5) goto Block 3
  goto Block 2

Block 2:
  y = 20
  goto Block 4

Block 3:
  y = 30
  goto Block 4

Block 4:
  return y
```

## IR Implementation

### IR Node Types

**1. Instructions:**
```java
class IRInstruction {
    Opcode opcode;
    List<Operand> operands;
    Operand result;
}
```

**2. Basic Blocks:**
```java
class BasicBlock {
    List<IRInstruction> instructions;
    List<BasicBlock> predecessors;
    List<BasicBlock> successors;
}
```

**3. Functions:**
```java
class IRFunction {
    String name;
    List<Parameter> parameters;
    Type returnType;
    List<BasicBlock> blocks;
}
```

### IR Generation

**From AST to IR:**
```java
class IRGenerator {
    public IRFunction generateFunction(FunctionNode node) {
        IRFunction function = new IRFunction(node.getName());
        BasicBlock entry = new BasicBlock();
        
        for (StatementNode stmt : node.getBody()) {
            generateStatement(stmt, entry);
        }
        
        function.addBlock(entry);
        return function;
    }
    
    private void generateExpression(ExpressionNode expr, BasicBlock block) {
        if (expr instanceof BinaryExpressionNode) {
            BinaryExpressionNode bin = (BinaryExpressionNode) expr;
            Operand left = generateExpression(bin.getLeft(), block);
            Operand right = generateExpression(bin.getRight(), block);
            Operand result = new Temporary();
            block.addInstruction(new IRInstruction(Opcode.ADD, left, right, result));
            return result;
        }
        // ... more cases
    }
}
```

## SSA Form

### Conversion to SSA

**Steps:**
1. Insert phi functions at merge points
2. Rename variables
3. Ensure single assignment

**Example:**
```
Original:
x = 10
if (condition) {
    x = 20
}
y = x

SSA:
x1 = 10
if (condition) {
    x2 = 20
} else {
    x3 = x1
}
x4 = phi(x2, x3)
y1 = x4
```

## IR Optimization

### Optimization Passes

**1. Dead Code Elimination:**
- Remove unused instructions
- Remove unreachable blocks

**2. Constant Folding:**
- Evaluate constant expressions
- Propagate constants

**3. Common Subexpression Elimination:**
- Reuse computed values
- Reduce redundant computations

**4. Loop Optimizations:**
- Loop invariant code motion
- Induction variable elimination
- Loop unrolling

## Multi-Target Code Generation

### Target Abstraction

**IR → Target Code:**
```
IR (Platform Independent)
    ↓
Target-Specific Code Generator
    ↓
Target Code (x86, ARM, JVM, etc.)
```

**Example:**
```java
interface CodeGenerator {
    void generate(IRFunction function);
}

class X86CodeGenerator implements CodeGenerator {
    public void generate(IRFunction function) {
        // Generate x86 assembly
    }
}

class JVMCodeGenerator implements CodeGenerator {
    public void generate(IRFunction function) {
        // Generate JVM bytecode
    }
}
```

## Best Practices

### 1. Clear IR Design

- Well-defined instruction set
- Clear semantics
- Good documentation

### 2. Efficient Representation

- Compact encoding
- Fast traversal
- Easy manipulation

### 3. Optimization-Friendly

- SSA form
- Explicit dependencies
- Clear control flow

### 4. Multi-Target Support

- Target abstraction
- Platform-specific passes
- Consistent interface

## Next Steps

1. **Optimizations**: [07-optimizations.md](./07-optimizations.md)
2. **Code Generation**: [08-code-generation.md](./08-code-generation.md)

## Related Documents

- [IR Example](../examples/ir-example.md)
- [IR Flow Diagram](../diagrams/ir-flow.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team  
**Version:** 1.0
