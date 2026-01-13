# IR Example

> **Icarus Nova** | Example Intermediate Representation.

## Overview

This document shows an example IR for the mini language.

## Source Code

```
let x = 10 + 20;
print x;
```

## IR Representation

```
Function: main
  Block 0:
    t1 = 10
    t2 = 20
    t3 = ADD t1, t2
    STORE x, t3
    LOAD t4, x
    PRINT t4
    RETURN
```

## SSA Form

```
Function: main
  Block 0:
    t1 = 10
    t2 = 20
    t3 = ADD t1, t2
    x1 = t3
    t4 = LOAD x1
    PRINT t4
    RETURN
```

## Related Documents

- [Intermediate Representation](../docs/06-intermediate-representation.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team
