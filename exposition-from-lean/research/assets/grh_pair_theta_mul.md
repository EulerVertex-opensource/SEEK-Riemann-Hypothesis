---
type: lemma
title: "Right translation of the theta kernel by the pair Weil representation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_pair_theta, grh_pair_weil, grh_space_2, grh_weil_data, grh_space_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairTheta_mul"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "179-180"
  statement_hash: "cec7efd4e5cb"
  proof_hash: "260928624e97"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$ be sign vectors, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ and $`s'`$, respectively. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$ that are trivial on the diagonally embedded norm-one elements of $`E`$. Assume $`E`$ is equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$.

Write $`V=\mathrm{Hom}(S,T)`$ for the framed [Hom space](../definitions/grh_space_hom.md). For a sign vector $`t`$, write $`G_t`$ for the adelic unitary group with standard form $`\mathrm{diag}(t)`$ at each infinite place and the identity at the finite adeles. Let $`\omega_{a,b}`$ denote the [pair Weil representation](../definitions/grh_pair_weil.md) on the Heisenberg Banach model $`\mathcal S(V)`$, and let $`\theta^{S,T}_{a,b}`$ denote the [theta kernel of the pair](../definitions/grh_pair_theta.md). For every $`f\in\mathcal S(V)`$ and every $`p,q\in G_s\times G_{s'}`$, with componentwise multiplication in the product group,

```math
\theta^{S,T}_{a,b}(f)(pq)
=\theta^{S,T}_{a,b}\bigl(\omega_{a,b}(q)f\bigr)(p).
```

## Proof

By the definition of the [theta kernel](../definitions/grh_pair_theta.md), $`\theta^{S,T}_{a,b}(u)(r)=\theta_V(\omega_{a,b}(r)u)`$ for the theta functional $`\theta_V`$ of $`V`$. Since $`\omega_{a,b}`$ is multiplicative, $`\omega_{a,b}(pq)f=\omega_{a,b}(p)(\omega_{a,b}(q)f)`$, which gives the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L179-L180)

```lean
lemma pairTheta_mul f p q : pairTheta S T a b f (p * q) =
  pairTheta S T a b (pairWeil S T a b q f) p := by simp [pairTheta]
```
