Very work in progress, we're happy to answer questions

# Language Design

## Language Specification

This document is super important and right now it's not super well-put together. The spec has now moved to the dep-lang user's spec repo. You can see it at dep-lang.github.io/spec

## Syntax

## Contracts (AKA Properties)

This is the unique thing about Dep! A lot of time was put into ensuring that properties are robust and scalable. A hypothetical >10k LoC project should be able to easily add new definitions that will enhance its correctness guarantees

# Compiler

## Lexer

Alpha. Big features to look out for are custom input streams and multi-character operators

## Parser

Pre-Alpha. Parsing of statements & blocks is still in development

## Type-Checker

Pre-Alpha. Just started making the symbol table

## Code Gen

Not started. I'm familiar with LLVM IR generation, but the front-end is not quite there yet

## Emitter

Not started. 