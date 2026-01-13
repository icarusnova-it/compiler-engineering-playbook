# ADR-0003: Multi-Target Backend

## Status

**Accepted** - This decision establishes the code generation approach.

## Context

We need to decide on code generation strategy:
- Single target only
- Multiple targets from IR
- Target-specific optimizations

Single target is simpler but limits flexibility. Multi-target enables broader applicability.

## Decision

**We will design for multi-target code generation from IR. The IR will be target-agnostic, and code generators will be target-specific.**

The approach will:
1. **IR Design**: IR is platform-independent
2. **Target Abstraction**: Abstract target details
3. **Code Generators**: Separate generator per target
4. **Consistent Interface**: Same interface for all targets

## Consequences

### Positive

✅ **Flexibility**: Support multiple targets  
✅ **Reusability**: IR reusable across targets  
✅ **Portability**: Easy to add new targets  
✅ **Optimization**: Target-independent optimizations  

### Negative

❌ **Complexity**: More complex architecture  
❌ **Abstraction**: May limit target-specific optimizations  
❌ **Maintenance**: More code to maintain  

### Mitigation

- Clear target abstraction
- Target-specific optimization passes
- Good documentation
- Incremental target support

## Implementation

### Target Abstraction

**Interface:**
```java
interface CodeGenerator {
    void generate(IRFunction function);
    void generateInstruction(IRInstruction inst);
    void allocateRegisters(BasicBlock block);
}
```

### Target Implementations

**Examples:**
- X86CodeGenerator
- ARMCodeGenerator
- JVMCodeGenerator
- JavaScriptCodeGenerator

## Related Decisions

- [ADR-0002: IR Before Optimization](./0002-ir-before-optimization.md)

## References

- [Code Generation](../docs/08-code-generation.md)

---

**Date**: 2026  
**Deciders**: Icarus Nova Architecture Team  
**Status**: Accepted
