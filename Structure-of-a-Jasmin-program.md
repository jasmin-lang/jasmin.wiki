A Jasmin program is a collection of:

  - parameters;
  - global variables;
  - functions.

## Parameters

A parameter is a named value. The name can be used within types (e.g., as the size of an array):
as such, they can be used to provide a limited form of genericity.

Parameters are removed by the compiler right after parsing; in particular, they do not appear 
in the Coq abstract syntax. Therefore, they have no formal semantics.

A parameter is introduced by the `param` keyword, followed by a type, a name, and the value.
For instance:

    param int cROUNDS = 2;

## Global variables

A global variable is a named valued. Unlike parameters, said value is not available at compile-time
(i.e., it cannot be used as part of a type), but it is available at run-time.

Technically, global variables are stored in the code segment and are accessed to using PC-relative addressing mode.

There is no keyword to introduce a global variable declaration at the top-level,
only its type, name, and value.
For instance:

    u128 rotate24pattern = (16u8)[ 12, 15, 14, 13, 8, 11, 10, 9, 4, 7, 6, 5, 0, 3, 2, 1 ];

In this example, the value is a 128-bit machine-word, described as a vector of 16 8-bit machine-words.

## Functions

A function is introduced using the `fn` keyword, followed by the function name,
the list of its parameters, its return type (if any), and its body.
The body begins with the declaration of local variables and ends with a `return` statement.

Here is an example function:

    inline
    fn shift(reg u128 x, inline int count) -> reg u128 {
      reg u128 r;
      r = #VPSLL_4u32(x, count);
      return r;
    }

A function definition may be prefixed with either the `inline` keyword or the `export` keyword
to denote, respectively, that the function will be removed by the compiler or that it will be present in
the final assembly code and respect the target calling conventions.

Functions that are not marked with `inline` or `export` are local functions:
they will be preserved by the compiler but are not visible from the outside
(i.e, they cannot be called from non-Jasmin code). This feature has been
introduced in version 2022.04.0.
