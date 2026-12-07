---
type: lemma
title: "Cocompactness of the rational unitary subgroup when all signs agree"
status: draft
source:
  kind: note
depends_on: [lib_adelic_compactness_criterion, grh_mahler_criterion, grh_one_le_first_minimum]
uses_definitions: [grh_space_gamma, grh_space_height, grh_space_2, grh_space_move, grh_first_minimum]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Space.exists_isCompact_of_definite"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "156-157"
  statement_hash: "9e598542d2f7"
  proof_hash: "a584b78e2169"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set and let $`s:n\to\mathbb Z^\times=\{\pm1\}`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md), consisting of a matrix $`J\in M_n(E)`$ and an element $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A}x`$ equals $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix at the finite adeles. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and $`*`$ denotes conjugate transpose.

Let $`G`$ be the product of one copy of $`U(\mathrm{diag}(s))(\mathbb C)`$ for each infinite place and the finite adelic unitary group $`U(I_n)(\mathbb A_{E,f})`$. Here $`U(H)(R)`$ consists of the matrices $`a\in\mathrm{GL}_n(R)`$ satisfying $`a^*Ha=H`$. Let $`\Gamma_V=x^{-1}U(J)(E)x\subseteq G`$ be the [image of the rational unitary group](../definitions/grh_space_gamma.md), with the rational matrices embedded adelically. Assume $`s(i)=s(j)`$ for every $`i,j\in n`$, a condition that is vacuous when $`n`$ is empty. Then there is a compact set $`C\subseteq G`$ such that for every $`g\in G`$ there exists $`\gamma\in\Gamma_V`$ with $`\gamma g\in C`$.

## Proof

We deduce this from [the adelic Mahler criterion for spaces](grh_mahler_criterion.md), which is the project's form of the cited [compactness criterion](../library/borel_finiteness_properties/assets/lib_adelic_compactness_criterion.md) for the unitary group presented through $`E`$-points. It gives a compact set $`C\subseteq G`$ such that every $`g\in G`$ with $`\mathrm{ht}_V(g)\le1`$ admits $`\gamma\in\Gamma_V`$ with $`\gamma g\in C`$. So it suffices to show $`\mathrm{ht}_V(g)\le1`$ for every $`g\in G`$.

By definition, $`\mathrm{ht}_V(g)`$ is the inverse of the first minimum, capped at one, of the [moved space](../definitions/grh_space_move.md) $`V\cdot g=(J,xg)`$, which is again a space with the same signs $`s`$. Since all the signs are equal, [the first minimum of a definite space is at least one](grh_one_le_first_minimum.md), applied to $`V\cdot g`$, gives first minimum at least $`1`$. Hence $`\mathrm{ht}_V(g)\le1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L156-L157)

```lean
/-- If all signs of V are equal, G is compact modulo Γ: there is a compact C ⊂ G such that every
g has γg in C for some γ in Γ. -/
lemma Space.exists_isCompact_of_definite (h : ∀ i j, s i = s j := by simp) : V.Γ.Cocpt := by
  peel V.mahler_criterion 1; grind [height, inv_le_one₀, one_le_firstMinimum]
```
