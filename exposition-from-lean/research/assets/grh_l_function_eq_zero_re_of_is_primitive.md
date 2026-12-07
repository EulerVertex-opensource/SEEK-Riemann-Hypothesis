---
type: theorem
title: "Zeros of primitive Dirichlet L-functions in the critical strip lie on the critical line"
status: draft
source:
  kind: note
depends_on: [grh_l_function_eq_zero_re]
uses_definitions: [lib_riemann_hypothesis_grh_dirichlet, grh_primitive_dirichlet_l_zeros_on_line]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LFunction_eq_zero_re_of_isPrimitive"
  module: "Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Main.lean"
  lines: "12-13"
  statement_hash: "865e4f144501"
  proof_hash: "b203542dc5a0"
---

## Statement

For every nonzero natural number $`N`$ and every complex-valued Dirichlet character $`\chi`$ modulo $`N`$, if $`\chi`$ is primitive, then for every $`s\in\mathbb C`$ with $`0<\mathrm{Re}(s)<1`$ and $`L(\chi,s)=0`$, one has $`\mathrm{Re}(s)=\tfrac12`$.

## Proof

Fix a nonzero natural number $`N`$ and a complex-valued Dirichlet character $`\chi`$ modulo $`N`$. Assume that $`\chi`$ is primitive. Let $`s\in\mathbb C`$ satisfy $`0<\mathrm{Re}(s)<1`$ and $`L(\chi,s)=0`$. The fact that [Dirichlet](grh_l_function_eq_zero_re.md) $`L`$-function zeros in the critical strip lie on the critical line applies to every complex-valued Dirichlet character of nonzero natural modulus. Specializing it to $`N`$, $`\chi`$, and $`s`$ and supplying the two strict inequalities and the vanishing condition gives $`\mathrm{Re}(s)=\tfrac12`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Main.lean#L12-L13)

```lean
theorem LFunction_eq_zero_re_of_isPrimitive : PrimitiveDirichletLZerosOnLine :=
  fun N _ χ _ ↦ LFunction_eq_zero_re N χ
```
