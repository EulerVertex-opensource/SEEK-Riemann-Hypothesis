---
type: lemma
title: "The integrated Heisenberg action on the vacuum model is evaluation at zero"
status: draft
source:
  kind: note
depends_on: [grh_norm_apply_le, grh_is_vacuum_hom_ext, grh_weil_model_complete_schwartz_bruhat, grh_map_integrated_eq_integral]
uses_definitions: [grh_heisenberg_2, grh_heisenberg_is_vacuum, grh_is_vacuum_model, grh_is_vacuum_heis_rep, grh_rep_integrated, grh_model_eval]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.integrated_eq_smul"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "213-215"
---

## Statement

Let $`W`$ be a second-countable topological additive group with its Borel $`\sigma`$-algebra, let $`H`$ be a [Heisenberg structure](../definitions/grh_heisenberg_2.md) on $`W`$, let $`\mu`$ be an additive Haar measure on $`W`$, and let $`e`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Let $`\mathcal S(H)`$ be the [vacuum model](../definitions/grh_is_vacuum_model.md), with its [Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md) $`\varrho`$, and let $`I_\varrho`$ be the [integrated form](../definitions/grh_rep_integrated.md) of $`\varrho`$. Then for all $`v,w\in\mathcal S(H)`$,

```math
I_\varrho(v)(w)=\int_W v(y)\,\varrho(y)w\,d\mu(y)=w(0)\,v .
```

## Proof

Write $`\beta=\beta_H`$ and $`M=\mathcal S(H)`$. By part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md) (which applies under the given hypotheses on $`W`$, $`H`$, $`\mu`$, and $`e`$), $`M`$ is a complex Banach space for its $`L^1`$ norm, and therefore the space $`\mathcal L_{\mathbb C}(M,M)`$ of bounded complex-linear operators on $`M`$ is also a complex Banach space (since its codomain $`M`$ is complete). Both sides are bounded and bilinear in $`(v,w)`$: the map $`v\mapsto I_\varrho(v)`$ is a bounded complex-linear map $`M\to\mathcal L_{\mathbb C}(M,M)`$ by definition of the [integrated form](../definitions/grh_rep_integrated.md), and so is $`v\mapsto(w\mapsto w(0)v)`$, since $`|w(0)|\le\|w\|`$ by [the pointwise bound](grh_norm_apply_le.md) gives $`\|w(0)v\|\le\|w\|\,\|v\|`$. Since $`\mathcal L_{\mathbb C}(M,M)`$ and $`M`$ are complex Banach spaces, [the uniqueness of bounded maps agreeing on translates of the vacuum](grh_is_vacuum_hom_ext.md), applied first in $`v`$ (with target $`\mathcal L_{\mathbb C}(M,M)`$) and then in $`w`$ (with target $`M`$), reduces the claim to $`v=\varrho(y)\varphi^\circ_H`$ and $`w=\varrho(y')\varphi^\circ_H`$ with $`y,y'\in W`$. Evaluation at a point $`x\in W`$ is a bounded complex-linear functional on $`M`$ (the [evaluation maps](../definitions/grh_model_eval.md)), so because $`M`$ and $`\mathbb C`$ are complete, [commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) gives $`(I_\varrho(v)w)(x)=\int_W v(z)\,(\varrho(z)w)(x)\,d\mu(z)`$; two elements of $`M`$ are equal if they agree at every point. We use repeatedly that $`\beta(a,b)\beta(b,a)=\beta(a+b,a+b)=1`$.

Fix $`x\in W`$. Using $`(\varrho(z)u)(x)=\beta(z,x)u(x-z)`$, substituting $`z=t+y`$ (Haar measure is translation invariant), and collecting the factors that depend on $`t`$,

```math
\bigl(I_\varrho(v)w\bigr)(x)=\int_W\beta(y,z)e(z-y)\,\beta(z,x)\beta(y',x-z)e(x-z-y')\,d\mu(z)
=\beta(y,x)\beta(y',x-y)\int_W e(t)\,\beta(t,x-y+y')\,e(x-y-y'-t)\,d\mu(t).
```

The [vacuum](../definitions/grh_heisenberg_is_vacuum.md) identity at $`(Y,X)=(y',x-y)`$, after writing $`\beta(t,Y)\beta(t+Y,X)=\beta(t,X+Y)\beta(Y,X)`$, says that the last integral equals $`e(y')e(x-y)\beta(y',x-y)^{-1}`$. Hence

```math
\bigl(I_\varrho(v)w\bigr)(x)=e(y')\,\beta(y,x)e(x-y)=w(0)\,v(x),
```

since $`w(0)=\beta(y',0)e(-y')=e(y')`$ by evenness of $`e`$. This holds for every $`x`$, which proves the claim on these vectors and hence for all $`v,w`$. The middle expression in the statement is the definition of the [integrated form](../definitions/grh_rep_integrated.md).

## Formalization

```lean
@[simp] lemma integrated_eq_smul : he.heisRep.integrated v w =
  w 0 • v :=
```
