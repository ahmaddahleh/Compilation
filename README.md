# Scheme Compiler in OCaml

Final project for the **Compilation Principles / Compiler Construction** course.

This project implements a compiler for a Scheme-like language in **OCaml**, following the full compilation pipeline from source code parsing to **x86-64 assembly generation**. The compiler receives Scheme code, performs parsing and semantic analysis, and emits assembly code that can be assembled and linked into an executable using the provided runtime and `makefile`.

## Overview

The project is built as a complete compiler pipeline with the following major stages:

1. **Reader / Parser**  
   Parses textual Scheme source code into S-expressions.

2. **Tag Parser**  
   Converts S-expressions into a structured abstract syntax tree (AST).

3. **Semantic Analysis**  
   Performs:
   - lexical address annotation
   - tail-call annotation
   - boxing analysis for mutable variables

4. **Code Generation**  
   Generates **x86-64 assembly** for the analyzed program.

In addition to the compiler itself, the project includes assembly runtime support, initialization code for built-in Scheme procedures, and a makefile for building executables from generated assembly.

## Main Features

- Parsing Scheme S-expressions
- Tag parsing into an internal AST
- Support for core Scheme expressions such as:
  - constants
  - variables
  - `if`
  - sequences
  - `or`
  - `define`
  - `set!`
  - lambdas
  - applications
  - macro-expanded forms such as `let`, `let*`, `letrec`, `cond`, `and`, and quasiquote-related forms
- Semantic analysis including:
  - lexical scoping
  - tail-call handling
  - variable boxing
- Closure generation
- Optional-argument lambdas
- Runtime support in assembly
- Built-in Scheme support through `init.scm`
- Primitive support for `apply`

## How It Works

The compiler reads Scheme source code, prepends the built-in initialization code from init.scm, and then runs the following flow:

Scheme source → Reader → Tag Parser → Semantic Analysis → Code Generator → x86-64 Assembly

The generated assembly is combined with the provided runtime support files and can then be assembled and linked into an executable.

## Authors
Ahmad Dahleh

Ebrahim Taha

