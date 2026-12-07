---
type: lemma
title: "Nonvanishing of the finite multiplier"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_multiplier, grh_chi_fin, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finMultiplier_ne_zero"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "178-178"
  statement_hash: "9c5959460403"
  proof_hash: "71569f351c3a"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`I`$ be any finite index set, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$. For every $`g\in\mathrm{GL}_I(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$, where $`*`$ is transpose with the involution induced by CM conjugation, the associated complex [finite multiplier](../definitions/grh_fin_multiplier.md) $`\Delta_f(g)`$ is nonzero.

## Proof

By definition $`\Delta_f(g)=\chi_f(a)`$, where $`a=\det u_g`$ is the determinant of the chosen saturating matrix of $`g`$. Since $`u_g`$ is invertible, $`a`$ is a finite idele, and the monoid homomorphism $`\chi_f`$ satisfies $`\chi_f(a)\chi_f(a^{-1})=\chi_f(1)=1`$, so $`\chi_f(a)\neq0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L178-L178)

```lean
lemma finMultiplier_ne_zero : finMultiplier g ≠ 0 := (chiFin.toHomUnits _).ne_zero
```
