# Code Generation

> **Icarus Nova** | Generating target code from IR.

## Overview

Code generation is the final phase of compilation. It translates optimized IR into target code (machine code, bytecode, or another high-level language).

## Code Generation Strategies

### 1. Direct Code Generation

**Approach:** Generate code directly from AST or IR.

**Characteristics:**
- Simple implementation
- One pass
- Limited optimization

**Use Cases:**
- Simple compilers
- Prototypes
- Template-based generation

### 2. IR-Based Generation

**Approach:** Generate code from optimized IR.

**Characteristics:**
- Multi-pass
- Better optimization
- More complex

**Use Cases:**
- Production compilers
- Multi-target compilers
- Optimizing compilers

## Target Code Types

### 1. Machine Code

**Characteristics:**
- Native instructions
- Platform-specific
- Direct execution

**Examples:**
- x86 assembly
- ARM assembly
- RISC-V assembly

### 2. Bytecode

**Characteristics:**
- Virtual machine instructions
- Platform-independent
- Interpreted or JIT compiled

**Examples:**
- JVM bytecode
- .NET IL
- WebAssembly

### 3. High-Level Languages

**Characteristics:**
- Source-to-source translation
- Human-readable
- Further compilation needed

**Examples:**
- TypeScript → JavaScript
- CoffeeScript → JavaScript
- Kotlin → JVM bytecode

## Code Generation Process

### 1. Instruction Selection

**Purpose:** Choose target instructions for IR operations.

**Example:**
```
IR: ADD t1, t2, t3
x86: mov eax, t2
     add eax, t3
     mov t1, eax
```

### 2. Register Allocation

**Purpose:** Assign variables to registers.

**Strategies:**
- Linear scan
- Graph coloring
- Spilling

### 3. Instruction Scheduling

**Purpose:** Order instructions for efficiency.

**Considerations:**
- Pipeline stalls
- Dependencies
- Resource constraints

### 4. Code Emission

**Purpose:** Output final code.

**Formats:**
- Assembly text
- Object files
- Executables

## Implementation

### Code Generator

```java
class CodeGenerator {
    private TargetArchitecture target;
    
    public String generate(IRFunction function) {
        StringBuilder code = new StringBuilder();
        
        code.append(generateFunctionHeader(function));
        
        for (BasicBlock block : function.getBlocks()) {
            code.append(generateBlock(block));
        }
        
        code.append(generateFunctionFooter(function));
        
        return code.toString();
    }
    
    private String generateBlock(BasicBlock block) {
        StringBuilder code = new StringBuilder();
        code.append(block.getLabel() + ":\n");
        
        for (IRInstruction inst : block.getInstructions()) {
            code.append(generateInstruction(inst));
        }
        
        return code.toString();
    }
    
    private String generateInstruction(IRInstruction inst) {
        switch (inst.getOpcode()) {
            case ADD:
                return generateAdd(inst);
            case SUB:
                return generateSub(inst);
            // ... more cases
        }
    }
}
```

## Register Allocation

### Problem

**Challenge:** More variables than registers.

**Solution:** Spill to memory.

### Strategies

**1. Linear Scan:**
- Simple and fast
- Good for JIT compilers
- Less optimal

**2. Graph Coloring:**
- More optimal
- Slower
- Better for AOT compilers

## Best Practices

### 1. Target Abstraction

- Abstract target details
- Support multiple targets
- Consistent interface

### 2. Efficient Code

- Use target features
- Minimize instructions
- Optimize for target

### 3. Correctness

- Verify generated code
- Test thoroughly
- Handle edge cases

### 4. Maintainability

- Clear code structure
- Good documentation
- Easy to extend

## Next Steps

1. **Runtime and Linking**: [09-runtime-and-linking.md](./09-runtime-and-linking.md)
2. **Testing and Validation**: [10-testing-and-validation.md](./10-testing-and-validation.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team  
**Version:** 1.0
