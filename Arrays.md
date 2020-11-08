# Arrays in Jasmin programs

*Caveat: this describes the current situation at the time of writing (2020-11-07) in branch `global_array3`*

## Declaration

Arrays may be allocated in registers, in the stack, or in global memory (i.e., in the code segment, which is immutable).
A declaration of (local) array variables has the following shape:

    stack u64[5] a b c;

 -  storage class (`reg` or `stack`);
 -  type of the elements;
 -  number of elements, between square brackets;
 -  variable names.

## Access

The common way to access (read or write) an array cell is to use indexing, as in `a[3]` meaning “access the fourth element of array `a`”.

The first element has index zero.

Indexes into register arrays should be statically known
(after inlining, unrolling, and constant propagation).
Otherwise compilation fails.
Indeed, each array cell is allocated to a specific (named) register.

Arrays that are in memory (stack or global) may be indexed by run-time values
(i.e., values that are not statically known).
Such an index may be stored in a register as a machine word;
it must be syntactically cast into an integer:

    reg u64 r i;
    stack u64[4] a;
    …
    r = a[(int)i];

### Explicit scaling

When computing the address of an array element, the index is *implicitly* scaled by the declared sized of the elements in the array.
Consider for instance the following snippet:

    stack u64[4] a;
    a[3] = 1;
    
The second line accesses the 64 bits in memory at offset 3 × 8 after the beginning of the array `a`.
Indeed, according to the declared type of the array, each element is 8 bytes wide, therefore the fourth elements starts at offset 24.
If the index is statically known, scaling is computed at compile-time.

The Jasmin language allows to disable the implicit scaling through the following syntax for direct access (i.e., not scaled):

    a.[24] = 1;
    
Notice the dot before the opening square bracket.

This feature is specially useful when the instruction set does not provide the addressing mode with appropriate scaling.
For instance, on x86-64, scales may only be 1, 2, 4, or 8:
arrays of elements that are 128-bit wide (or more) cannot be accessed using run-time indices that are implicitly scaled.
In the following snippet, the first array access is rejected (“invalid scale”) thus the second form must be used
(with explicit scaling, done as a separate instruction):

    stack u128[2] b;
    reg u64 i;
    reg u128 x;
    …
    x = b[(int)i]; // rejected: invalid scale
    i <<= 4;
    x = b.[(int)i];

### Type punning

Arrays that are in memory are in fact just a plain sequence of contiguous bytes, of some total byte size.
During the lifetime of an array, this byte sequence might be seen in several ways:
as an array of `u8`, or an array of `u16` (if the byte size is even), and so on.
The type chosen at declaration time gives the default view:
an expression `a[i]` means: “access to the *element* at position `i` in array `a`, according to its declared type”.

But on every access, one may use a different view.
For instance, the expression `a[u128 0]` represents an access to the first element of array `a` seen as an array of 128-bit values.

The type written after the left bracket tells the type of the elements of the array for this access.
It is also the type of the value being read or written through said access.

This facility may be used with run-time indices (`a[u16 (int)i]`)
and with explicit scaling (`a.[u128 (int)i]`).
