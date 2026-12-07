---
type: lemma
title: "The Hecke polynomial on finite adelic unitary invariants"
status: draft
source:
  kind: note
depends_on: [grh_hecke_poly_op_eq_sum, grh_q_binomial_submodule]
uses_definitions: [grh_is_spherical_with, grh_trivial_hecke, grh_hecke_poly_op, grh_max_compact_at, grh_cm_type_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isSphericalWith_trivialHecke"
  module: "Lib.Weil.Unramified.HeckeTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeTransfer.lean"
  lines: "43-45"
---

## Statement

Let $`E`$ be a [CM number field equipped with a choice of complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md). Let $`n`$ be a finite index set, $`W`$ a complex vector space, and $`\pi`$ a complex representation of the finite adelic unitary group $`G_f(E,n)`$ on $`W`$. Let $`w`$ be a split finite place of $`E`$ with residue field cardinality $`q_w`$. Suppose $`v\in W`$ satisfies $`\pi(g)v=v`$ for every $`g\in G_f(E,n)`$. Then $`v`$ is [spherical with Hecke polynomial](../definitions/grh_is_spherical_with.md) equal to the [trivial Hecke polynomial](../definitions/grh_trivial_hecke.md) $`X\mapsto \prod_{l=0}^{|n|-1}(1 - q_w^l X)`$ at $`w`$.

## Proof

Since $`v`$ is fixed by all of $`G_f(E,n)`$, it is in particular fixed by the [integral subgroup supported](../definitions/grh_max_compact_at.md) at $`w`$ and $`\bar w`$, so it is spherical at $`w`$. By the [coset-sum formula for the Hecke polynomial operator](../assets/grh_hecke_poly_op_eq_sum.md), for every $`X\in\mathbb C`$,
```math
H_{\pi,w}(X)v = \sum_U c_X(U)\,\pi\bigl(\iota_w(g_U^\top)\bigr)v = \Bigl(\sum_U c_X(U)\Bigr)v,
```
where $`U`$ ranges over all subspaces of $`k_w^n`$ and $`c_X(U) = (-X)^{\dim U} q_w^{\binom{\dim U}{2}}`$. Since $`|k_w|=q_w`$, the $`q`$-binomial [identity for subspaces](../assets/grh_q_binomial_submodule.md) applied to the top subspace $`k_w^n`$ evaluates $`\sum_U c_X(U)`$ to $`\prod_{l=0}^{|n|-1}(1 - q_w^l X)`$, which is the trivial Hecke polynomial at $`(q_w, |n|)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeTransfer.lean#L43-L45)

```lean
lemma isSphericalWith_trivialHecke {v} (hv : ∀ g, π g v = v) : IsSphericalWith π hw
  (trivialHecke w.q (card n)) v := by simp [IsSphericalWith, heckePolyOp_eq_sum, *,
  ← sum_smul, by simpa [card_ResField] using q_binomial_submodule n (ResField w) ⊤]
```
