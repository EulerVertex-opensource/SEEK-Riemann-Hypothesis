---
type: lemma
title: "Extending a linearly independent family using a spanning set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "exists_extend_basis_of_span_eq_top"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "115-122"
  statement_hash: "cc5648ce598e"
  proof_hash: "16357a684a7f"
---

## Statement

Let $`V`$ be a finite-dimensional complex vector space. For every $`n\in\mathbb N`$, every subset $`S\subseteq V`$, and every family $`y:\mathrm{Fin}(n)\to V`$, suppose that $`y`$ is linearly independent over $`\mathbb C`$ and $`\mathrm{span}_{\mathbb C}S=V`$. Then there exist $`k\in\mathbb N`$ and $`z:\mathrm{Fin}(k)\to V`$ such that $`z(a)\in S`$ for every $`a\in\mathrm{Fin}(k)`$, the concatenated family
```math
y\oplus z:\mathrm{Fin}(n)\sqcup\mathrm{Fin}(k)\longrightarrow V
```
is linearly independent over $`\mathbb C`$, and
```math
\dim_{\mathbb C}V=n+k.
```
Here $`\mathrm{Fin}(r)=\{0,\ldots,r-1\}`$, and the concatenated family equals $`y`$ on the first summand and $`z`$ on the second.

## Proof

Put $`U=\mathrm{span}_{\mathbb C}\{y(i):i\in\mathrm{Fin}(n)\}`$, and let $`q:V\to V/U`$ be the quotient map. By the identity that a linear map takes the span of a set onto the span of its image, the hypothesis that $`S`$ spans $`V`$, and the surjectivity of $`q`$,
```math
\mathrm{span}_{\mathbb C}(q(S))
=q(\mathrm{span}_{\mathbb C}S)
=q(V)=V/U.
```
Set $`k=\dim_{\mathbb C}(V/U)`$. Applying the theorem that a spanning set in a finite-dimensional vector space contains a basis to $`q(S)`$ gives a linearly independent family $`w:\mathrm{Fin}(k)\to V/U`$ with every $`w(a)\in q(S)`$. For each $`a`$, choose $`z(a)\in S`$ such that $`q(z(a))=w(a)`$. This yields the required family $`z`$ and its membership property.

To prove independence of the concatenation, take complex coefficients $`\alpha_i`$ and $`\beta_a`$ satisfying
```math
\sum_{i\in\mathrm{Fin}(n)}\alpha_i y(i)
+\sum_{a\in\mathrm{Fin}(k)}\beta_a z(a)=0.
```
Apply the linear map $`q`$. Each $`y(i)`$ belongs to $`U`$, so its image is zero, giving
```math
\sum_{a\in\mathrm{Fin}(k)}\beta_a w(a)=0.
```
Independence of $`w`$ forces every $`\beta_a=0`$. The original relation therefore reduces to a relation among the $`y(i)`$, and independence of $`y`$ forces every $`\alpha_i=0`$. Thus $`y\oplus z`$ is linearly independent.

By the dimension formula for the span of a finite linearly independent family, independence of $`y`$ gives $`\dim_{\mathbb C}U=n`$. Additivity of dimension for a subspace and its quotient now gives
```math
\dim_{\mathbb C}V
=\dim_{\mathbb C}(V/U)+\dim_{\mathbb C}U
=k+n=n+k.
```
All these arguments include empty index sets, so they also cover $`n=0`$ or $`k=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L115-L122)

```lean
lemma exists_extend_basis_of_span_eq_top {n S} {y : Fin n → V} (i : LinearIndependent ℂ y) (h :
  span ℂ S = ⊤) :
  ∃ k z, (∀ a : Fin k, z a ∈ S) ∧ LinearIndependent ℂ (y ⊕ᵥ z) ∧ finrank ℂ V = n + k := by
  choose w a _ j using exists_fun_fin_finrank_span_eq ℂ ((span ℂ (.range y)).mkQ '' S)
  choose z hz e using a
  exists _, z, hz, (linearIndependent_span i).sumElim_of_quotient z (funext e ▸ j :)
  rw [span_image, h, ← range_eq_map, range_mkQ, ← finrank_quotient_add_finrank,
    finrank_span_eq_card i]; simp; lia
```
