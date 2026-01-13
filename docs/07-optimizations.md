# Optimizations

> **Icarus Nova** | Compiler optimization techniques.

## Overview

Optimization improves code efficiency without changing program semantics. This chapter covers common optimization techniques and when to apply them.

## Optimization Principles

### 1. Correctness First

**Principle:** Optimizations must preserve program semantics.

**Rule:** When in doubt, don't optimize.

### 2. Profile-Guided

**Principle:** Optimize based on actual usage.

**Approach:**
- Measure performance
- Identify bottlenecks
- Optimize hot paths

### 3. Cost-Benefit

**Principle:** Consider optimization cost vs. benefit.

**Factors:**
- Compilation time
- Code size
- Runtime performance
- Maintainability

## Optimization Levels

### Level 0: No Optimization

**Characteristics:**
- Fast compilation
- Debuggable code
- No optimizations

**Use Cases:**
- Development
- Debugging
- Quick iteration

### Level 1: Basic Optimizations

**Optimizations:**
- Dead code elimination
- Constant folding
- Simple inlining

**Use Cases:**
- Development builds
- Quick compilation

### Level 2: Standard Optimizations

**Optimizations:**
- Common subexpression elimination
- Loop optimizations
- Register allocation

**Use Cases:**
- Production builds
- Balanced performance

### Level 3: Aggressive Optimizations

**Optimizations:**
- Advanced loop optimizations
- Inter-procedural optimization
- Profile-guided optimization

**Use Cases:**
- Performance-critical code
- Long compilation acceptable

## Common Optimizations

### 1. Dead Code Elimination

**Purpose:** Remove unreachable or unused code.

**Examples:**
```java
// Before
int x = 10;
int y = 20;
return x;  // y is unused

// After
int x = 10;
return x;
```

### 2. Constant Folding

**Purpose:** Evaluate constant expressions at compile time.

**Examples:**
```java
// Before
int x = 2 + 3;

// After
int x = 5;
```

### 3. Constant Propagation

**Purpose:** Replace variables with their constant values.

**Examples:**
```java
// Before
int x = 10;
int y = x + 5;

// After
int x = 10;
int y = 15;
```

### 4. Common Subexpression Elimination

**Purpose:** Reuse computed values.

**Examples:**
```java
// Before
int x = a + b;
int y = a + b;  // Redundant

// After
int t = a + b;
int x = t;
int y = t;
```

### 5. Loop Invariant Code Motion

**Purpose:** Move computations outside loops.

**Examples:**
```java
// Before
for (int i = 0; i < n; i++) {
    int x = expensive();  // Invariant
    result[i] = x + i;
}

// After
int x = expensive();  // Moved out
for (int i = 0; i < n; i++) {
    result[i] = x + i;
}
```

### 6. Loop Unrolling

**Purpose:** Reduce loop overhead.

**Examples:**
```java
// Before
for (int i = 0; i < 4; i++) {
    process(i);
}

// After
process(0);
process(1);
process(2);
process(3);
```

### 7. Inlining

**Purpose:** Replace function calls with function body.

**Examples:**
```java
// Before
int add(int a, int b) {
    return a + b;
}
int x = add(1, 2);

// After
int x = 1 + 2;
```

## Optimization Passes

### Pass Structure

**Typical Passes:**
1. Dead code elimination
2. Constant folding
3. Constant propagation
4. Common subexpression elimination
5. Loop optimizations
6. Register allocation

**Implementation:**
```java
class Optimizer {
    public IRFunction optimize(IRFunction function) {
        IRFunction optimized = function;
        
        optimized = deadCodeElimination(optimized);
        optimized = constantFolding(optimized);
        optimized = constantPropagation(optimized);
        optimized = commonSubexpressionElimination(optimized);
        optimized = loopOptimizations(optimized);
        
        return optimized;
    }
}
```

## When to Optimize

### Development Phase

**Approach:**
- Minimal optimization
- Fast compilation
- Good debugging

### Production Phase

**Approach:**
- Full optimization
- Performance critical
- Debugging less important

## Best Practices

### 1. Measure First

- Profile before optimizing
- Identify bottlenecks
- Optimize hot paths

### 2. Preserve Semantics

- Verify correctness
- Test thoroughly
- Document assumptions

### 3. Incremental Optimization

- Start with simple optimizations
- Add complex ones gradually
- Measure impact

### 4. Balance Trade-offs

- Compilation time vs. runtime
- Code size vs. performance
- Complexity vs. benefit

## Next Steps

1. **Code Generation**: [08-code-generation.md](./08-code-generation.md)
2. **Runtime and Linking**: [09-runtime-and-linking.md](./09-runtime-and-linking.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team  
**Version:** 1.0
