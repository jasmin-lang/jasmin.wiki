The Jasmin compiler is formally proven in Coq, this means that we have a formal proof ensuring that it preserves the semantics of safe programs. But how can we prove that a source Jasmin program satisfies properties that will be preserved by the compiler?
To that end, the compiler allows to extract Jasmin program to an equivalent EasyCrypt model. This extraction is correct on safe programs. 
# Command line for extraction
The command to extract EasyCrypt programs is the following: 

          jasminc -ec funname -oec ecFileName jasminFileName

* _funname_ is the name of the Jasmin function to extract, notice that if _funname_ uses other functions they will be extracted as well. It is possible to provide different functions to extract by adding more "-ec" arguments.
* _ecFileName_ is the EasyCrypt file that will be generated.
* _jasminFileName_ is the name of the Jasmin source file containing _funname_

## Example 

# Extraction for checking cryptographic constant time.
It is possible to extract a EasyCrypt model allowing that a Jasmin program satisfies the cryptographic constant time property.

For this we need to add a -CT argument to the command line.

          jasminc -CT -ec funname -oec ecFileName jasminFileName

For more explanation on how to verify that a program is constant time, see [Constant time verification](https://github.com/jasmin-lang/jasmin/wiki/Constant-time-verification) page.