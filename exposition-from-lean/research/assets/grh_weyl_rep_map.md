---
type: lemma
title: "The determinant-twisted Weyl representation commutes with change of coefficients"
status: draft
source:
  kind: note
depends_on: [grh_schur_map]
uses_definitions: [grh_weyl_rep, grh_std_tableau, grh_is_std_tableau_set, grh_schur_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylRep_map"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "95-97"
  statement_hash: "75cda778d94d"
  proof_hash: "5a6acef85098"
---

## Statement

Let $`n`$ and $`T`$ be finite sets, let $`R`$ and $`S`$ be commutative rings with identity, and let $`\kappa:T\to(\mathbb N\to\mathbb N)`$ and $`e:T\to\mathbb Z`$. For every unital ring homomorphism $`f:R\to S`$ and every family $`g:T\to\mathrm{GL}_n(R)`$, put $`g^f_t=f_*(g_t)`$, where $`f_*`$ applies $`f`$ entrywise and $`\mathrm{GL}_n(A)`$ is the group of invertible matrices with rows and columns indexed by $`n`$ over $`A`$. Then
```math
\rho^S_{\kappa,e}(g^f)
=f_*\bigl(\rho^R_{\kappa,e}(g)\bigr).
```
Both sides are matrices over $`S`$ indexed in both dimensions by $`I=\prod_{t\in T}\mathcal T^{\mathrm{std}}(n,|n|,\kappa(t))`$. Here $`\mathcal T^{\mathrm{std}}(n,|n|,\kappa(t))`$ is the set of [chosen standard tableaux](../definitions/grh_std_tableau.md), the fillings in the chosen [standard tableau set](../definitions/grh_is_std_tableau_set.md). Over a coefficient ring $`A`$, the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md) $`\rho^A_{\kappa,e}`$ is the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa`$ of the underlying matrix family multiplied by the scalar $`\prod_{t\in T}\det(g_t)^{e(t)}`$. The powers and product are taken in $`A^\times`$, and the resulting unit acts by multiplication by its value in $`A`$.

## Proof

[Schur matrices commute with extension of coefficients](./grh_schur_map.md), the rank-fit condition being trivial for equal row families, and $`f`$ commutes with determinants and with integer powers and products in the unit groups; so both factors of $`\rho_{\kappa,e}`$ are compatible with $`f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L95-L97)

```lean
lemma weylRep_map (f : R →+* S) (g : T → GL n R) : weylRep κ e (.map f <| g ·) =
  (weylRep κ e g).map f :=
  Matrix.ext (by simp [weylRep, schur_map, ← map_zpow, Units.smul_def, f.map_det, -coe_units_zpow])
```
