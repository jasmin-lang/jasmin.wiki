The Jasmin compiler comes with a static analyzer that attempts to automatically prove the safety of the program to be compiled.

To use it, just call the compiler with the `-checksafety` flag on the command line:
it will check the safety of the *export* function rather than compiling them.

Safety is formally defined as “to have a well defined semantics”, according to the Coq specification that is given in the `proofs/lang/sem.v` file:
a function is safe to call from an initial memory with some arguments whenever there exist a final memory and result values such that running this function from that initial state terminates in that final state.

Broadly speaking, safety entails:

  - termination;
  - array accesses are in bounds;
  - memory accesses are valid, i.e., are properly aligned and target allocated memory;
  - arithmetic operations are applied to valid arguments.

Jasmin functions are usually not *absolutely* safe: it may be possible to find initial states from which the execution is not properly defined. For instance, if a function accesses memory by dereferencing a pointer given as argument, said pointer must target allocated memory.

Therefore, the safety checker outputs a *safety precondition*: a property of the initial state
(initial memory and arguments) that, when satisfied, ensures that the execution is safe.


