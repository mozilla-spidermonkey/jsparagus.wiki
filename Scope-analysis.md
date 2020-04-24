(work in progress)

This page describes what's done in scope crate.

# Goal

Correct scope/binding information used by emitter.

  * which binding is in which scope/environment
  * what kind of binding it is
  * which binding is closed over by inner functions

# Approach

## Pass

Currently, we're using separate pass to do scope analysis, than AST building and emitting,
so we have 3 passes:

  1. parse script, check early errors, and build AST
  2. traverse the AST and perform scope analysis
  3. traverse the AST and emit bytecode

eventually 2 will be merged into 1, by using grammar extension,
so the whole API used in scope analysis is implemented based on callback for certain step in parsing,
and currently scope analysis pass is using visitor to call them.

## Data collection

Each AST node that will hold bindings (global, block, function, etc) has corresponding `*Context` struct,
that collects information necessary for scope analysis.

Fields in the `*Context` mostly corresponds to local variable in spec
for example, `GlobalDeclarationInstantiation` has `functions_to_initialize`, `declared_function_names`, `declared_var_names` etc, that corresponds to `functionsToInitialize`, `declaredFunctionNames`, `declaredVarNames` etc in the spec.

https://github.com/mozilla-spidermonkey/jsparagus/blob/b1c798cdf250b3d1a41217c78d2e540843f7afa5/crates/scope/src/context.rs#L283-L307
https://tc39.es/ecma262/#sec-globaldeclarationinstantiation

While visiting sub-nodes inside the node, information is accumulated into those fields,
and after that, it performs corresponding spec steps and convert them into `ScopeData`, that is used by emitter.

## Assumption

TBD