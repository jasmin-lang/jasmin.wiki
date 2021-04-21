# How to pretty-print a Jasmin program

When processing a Jasmin program, the `jasmin` compiler can write a LATEX representation of the program:

    jasminc -latex output.tex input.jazz

The produced LATEX snippet is meant to be included in a `jasmincode` environment provided by the `jasmin` package defined in the following file: [jasmin.sty](./resources/jasmin.sty).
