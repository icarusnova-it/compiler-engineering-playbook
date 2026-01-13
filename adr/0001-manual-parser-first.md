# ADR-0001: Manual Parser First

## Status

**Accepted** - This decision establishes the parsing approach.

## Context

When building a compiler, we need to decide on the parsing approach:
- Use a parser generator (ANTLR, Yacc, etc.)
- Build a manual parser
- Use a library

Parser generators are powerful but add complexity and dependencies. Manual parsers give full control but require more implementation.

## Decision

**We will start with a manual recursive descent parser for learning and understanding. Parser generators can be used later for production compilers.**

The approach will:
1. **Manual First**: Build parser manually to understand parsing
2. **Recursive Descent**: Use recursive descent for clarity
3. **Generator Later**: Consider generators for complex grammars
4. **Full Control**: Understand every step

## Consequences

### Positive

✅ **Understanding**: Deep understanding of parsing  
✅ **Control**: Full control over parsing logic  
✅ **No Dependencies**: No external tools needed  
✅ **Learning**: Better learning experience  
✅ **Flexibility**: Easy to customize  

### Negative

❌ **More Code**: More code to write  
❌ **Manual Work**: More manual implementation  
❌ **Error Handling**: Manual error handling  
❌ **Grammar Changes**: Manual updates needed  

### Mitigation

- Start with simple grammar
- Use parser generators for complex cases
- Document parsing logic clearly
- Test thoroughly

## Implementation

### Recursive Descent Parser

**Approach:**
- One function per grammar rule
- Recursive calls for nested structures
- Clear error handling
- Good error messages

### When to Use Generators

**Consider generators when:**
- Grammar is complex
- Multiple targets needed
- Rapid development required
- Team familiar with tools

## Related Decisions

- [ADR-0002: IR Before Optimization](./0002-ir-before-optimization.md)

## References

- [Syntax Analysis](../docs/03-syntax-analysis.md)

---

**Date**: 2026  
**Deciders**: Icarus Nova Architecture Team  
**Status**: Accepted
