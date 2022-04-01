# Branches in the jasmin git repository

## Major branches

### main

[![pipeline status](https://gitlab.com/jasmin-lang/jasmin/badges/main/pipeline.svg)](https://gitlab.com/jasmin-lang/jasmin/-/commits/main)

This is Jasmin, with all theorems proved

## Current development

### get_random

[![pipeline status](https://gitlab.com/jasmin-lang/jasmin/badges/get_random/pipeline.svg)](https://gitlab.com/jasmin-lang/jasmin/-/commits/get_random)

Provides a `#randombytes` primitive.

### arm

[![pipeline status](https://gitlab.com/jasmin-lang/jasmin/badges/arm/pipeline.svg)](https://gitlab.com/jasmin-lang/jasmin/-/commits/arm)

Make the languages and the compiler “generic” w.r.t. the target micro-architecture.
Add support for 64-bit ARM architectures.

Branched from global_array3 in February 2021.

### generic

Generic functions, branched from glob_array3

## Side projects

### constant-time, constant-time-op

Preservation of the Constant-Time security property

Branched from master on 2020-02-13, following release-21

### checking-sct

Checking for speculative safety and speculative constant-time

### pipeline-analysis

Cost analysis of low-level Jasmin programs using precise models of the micro-architecture

## Utility branches

### mathcomp-1.13

Check compatibility (of the main branch) with version 1.13 of math-comp.

### dpdgraph

Use dpdgraph to find dead code and unused lemmas.
