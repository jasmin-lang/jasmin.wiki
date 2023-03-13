# ARMv7-M target

The Jasmin compiler can produce ARMv7-M code.
This file is a compilation of the special considerations you need to compile
programs to this architecture.


## Expressions

### Binary operators

- `>>`: Right shift. Right shifts by 0 are compiled to `MOV`s.
- `>>s`: Arithmetic right shift. Arithmetic right shifts by 0 are compiled to
  `MOV`s.
- `>>r`: Right rotations. Right rotations by 0 are compiled to `MOV`s.
