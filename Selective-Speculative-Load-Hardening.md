## Selective Speculative Load Hardening (DRAFT)
---
Jasmin's Selective Speculative Load Hardening is an optimized version
of [Speculative Load Hardening](https://llvm.org/docs/SpeculativeLoadHardening.html)
mitigation method to protect against [Spectre v1](https://spectreattack.com/spectre.pdf)
transient execution attack.

### Background
---
### Spectre v1 (Bounds check Bypass) attack [brief]
Modern CPUs performs some optimizations like speculation on certain
program behavior to improve the execution speed. One such speculation
is branch prediction, where the CPU will speculate the branch outcome
based on heuristics and starts pre-computing the instructions within
that branch. When the branch condition is resolved, CPU will compare
with its speculation. If the speculation is correct, it will commit
the pre-computation results. Else, it will discard. Though these
speculation does not violate the program semantics, it modifies the
micro-architectural state and the attacker can observer these
information leak and obtain secret information.

Spectre v1 vulnerable code example:
```
if (idx < arrLen) {
    // can enter true branch speculatively
    // even when idx >= arrlen
    idx2 = arr[idx];        // speculative out of bound access
    val = arr2[idx2];       // speculative information leak
}
```
### Speculative Load Hardening (SLH) [simplified]
[SLH](https://llvm.org/docs/SpeculativeLoadHardening.html#high-level-mitigation-approach)
mitigates the Spectre v1 attack by masking the loads(like 0xFFFFFF)
when the CPU is misspeculating with the help of branchless code check.

SLH protection for the above code example:
```
zeros = 0x00000000;
mask = 0xFFFFFFFF;
predicate = zeros;

if (idx < arrLen) {
    // assuming that ternary operator will lower to
    // branchless CMOV instruction
    predicate = (idx < arrLen) ? predicate : mask;
    idx2 = arr[idx];
    idx2 = idx2 | predicate;    // mask if misspeculating
    val = arr2[idx2];           // no speculative information leak
}
```
### Constant-Time Programming
A program is said to be a Constant-Time program if it follows below rules.

1. Secrets do no influence the branch condition.
2. Memory access's index is not influenced by secret.
3. Secrets should not influence the execution time of Time-Variable
   instructions.

### Selective Speculative Load Hardening (in Jasmin)
---

### Jasmin primitives to perform SLH
TODO

### Annotations supported to perform selective SLH
TODO

### Examples
TODO

### Additional examples and test cases
TODO: point to sslh tests in the source code

### Common errors
TODO:

### FAQ???
---
TODO:
