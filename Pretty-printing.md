# How to pretty-print a Jasmin program

The `jazz2tex` tool (distributed with the Jasmin compiler) can write LATEX representations of Jasmin programs:


    jazz2tex -o output.tex input.jazz

The produced LATEX snippet is meant to be included in a `jasmincode` environment provided by the `jasmin` package defined in the following file: [jasmin.sty](./resources/jasmin.sty).
