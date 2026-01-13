# ADR-0002: IR Before Optimization

## Status

**Accepted** - This decision establishes the optimization approach.

## Context

We need to decide when to perform optimizations:
- Optimize directly on AST
- Optimize on IR
- Optimize at multiple levels

Optimizing on AST is simpler but limited. IR enables more powerful optimizations and multi-target code generation.

## Decision

**We will generate IR before optimization. All optimizations will operate on IR, not AST.**

The approach will:
1. **AST → IR**: Convert AST to IR first
2. **IR Optimization**: Optimize on IR
3. **IR → Target**: Generate target code from optimized IR
4. **Separation**: Keep optimization separate from code generation

## Consequences

### Positive

✅ **Better Optimizations**: More optimization opportunities  
✅ **Multi-Target**: Same IR for multiple targets  
✅ **Separation**: Clear separation of concerns  
✅ **Flexibility**: Easy to add new optimizations  
✅ **Reusability**: IR reusable across targets  

### Negative

❌ **Additional Step**: Extra conversion step  
❌ **Complexity**: More complex pipeline  
❌ **Performance**: Additional overhead  

### Mitigation

- Efficient IR representation
- Optimize IR conversion
- Cache IR when possible
- Profile and optimize

## Implementation

### IR Generation

**Process:**
1. Traverse AST
2. Generate IR instructions
3. Build control flow graph
4. Convert to SSA form

### Optimization Passes

**Passes:**
1. Dead code elimination
2. Constant folding
3. Common subexpression elimination
4. Loop optimizations

## Related Decisions

- [ADR-0003: Multi-Target Backend](./0003-multi-target-backend.md)

## References

- [Intermediate Representation](../docs/06-intermediate-representation.md)
- [Optimizations](../docs/07-optimizations.md)

---

**Date**: 2026  
**Deciders**: Icarus Nova Architecture Team  
**Status**: Accepted
