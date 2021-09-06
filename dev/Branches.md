# Branches in the jasmin git repository

## Major branches

### master

[![pipeline status](https://gitlab.com/jasmin-lang/jasmin/badges/master/pipeline.svg)](https://gitlab.com/jasmin-lang/jasmin/-/commits/master)

This is Jasmin, with all theorems proved

## Current development

### glob_array3

[![pipeline status](https://gitlab.com/jasmin-lang/jasmin/badges/glob_array3/pipeline.svg)](https://gitlab.com/jasmin-lang/jasmin/-/commits/glob_array3)

Global variables may be arrays; functions; sub-arrays; more precise semantics of low-level languages

The big development of 2020

### arm

[![pipeline status](https://gitlab.com/jasmin-lang/jasmin/badges/arm/pipeline.svg)](https://gitlab.com/jasmin-lang/jasmin/-/commits/arm)

Make the languages and the compiler “generic” w.r.t. the target micro-architecture.
Add support for 64-bit ARM architectures.

Branched from global_array3 in February 2021.

### generic

Generic functions, branched from glob_array3

### safety-array-lenient

More recent safety checker. To be eventually merged into master.

### copy-op

Array copy is explicit and requires the array contents to be initialized.

Branched from global_array3 in October 2020.

## Side projects

### constant-time

Preservation of the Constant-Time security property

Branched from master on 2020-02-13

### checking-sct

Checking for speculative safety and speculative constant-time

### pipeline-analysis

Cost analysis of low-level Jasmin programs using precise models of the micro-architecture

## Utility branches

### mathcomp-1.12

Check compatibility (of the master branch) with version 1.12 of math-comp (needs version 8.14 of Coq).

### dpdgraph

Use dpdgraph to find dead code and unused lemmas.
