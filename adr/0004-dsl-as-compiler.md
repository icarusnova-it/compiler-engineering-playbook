# ADR-0004: DSL as Compiler

## Status

**Accepted** - This decision establishes DSL approach.

## Context

When building Domain-Specific Languages (DSLs), we need to decide on the approach:
- Embed in host language
- Build separate compiler
- Use template engine

Embedded DSLs are easier but limited. Separate compilers are more powerful but more complex.

## Decision

**We will treat DSLs as full compilers. This provides maximum flexibility and enables advanced features.**

The approach will:
1. **Full Compiler**: Build complete compiler for DSL
2. **Lexer/Parser**: Full lexical and syntax analysis
3. **Semantic Analysis**: Type checking and validation
4. **Code Generation**: Generate target code

## Consequences

### Positive

✅ **Flexibility**: Full language features  
✅ **Power**: Advanced features possible  
✅ **Control**: Full control over language  
✅ **Optimization**: Can optimize DSL code  
✅ **Tooling**: Full tooling support  

### Negative

❌ **Complexity**: More complex than embedded  
❌ **Development Time**: Longer development  
❌ **Maintenance**: More to maintain  

### Mitigation

- Start simple, add features incrementally
- Reuse compiler infrastructure
- Good documentation
- Clear use cases

## Implementation

### DSL Compiler Structure

**Components:**
- Lexer for DSL syntax
- Parser for DSL grammar
- Semantic analyzer
- Code generator

### Target Code

**Options:**
- Generate host language code
- Generate bytecode
- Generate machine code
- Generate other DSLs

## Related Decisions

- [Enterprise Use Cases](../docs/11-enterprise-use-cases.md)

## References

- [Language Design](../docs/01-language-design.md)
- [Enterprise Use Cases](../docs/11-enterprise-use-cases.md)

---

**Date**: 2026  
**Deciders**: Icarus Nova Architecture Team  
**Status**: Accepted
