---
type: definition
title: "Mirabolic congruence subgroup at a split level"
status: draft
depends_on: [lib_mirabolic_congruence_subgroup]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.mirabolic"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "111-112"
  statement_hash: "9808e63b4d11"
  proof_hash: "1a577dcd1583"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place. Let $`P`$ be a finite set of finite places of $`E`$, viewed as nonzero prime ideals of its ring of integers, and let $`N`$ be a prime natural number. Assume $`P`$ has split level $`N`$, and denote the split-level conditions by $`\Lambda`$: for every $`w\in P`$, its conjugate $`\bar w`$ lies outside $`P`$, its residue field has cardinality $`N`$, and $`N`$ has additive valuation $`1`$ in the completion $`E_w`$ (multiplicative valuation $`\exp(-1)`$). For every finite place $`w`$ of $`E`$, the image of $`N`$ in the ring of integers of $`E`$ belongs to the prime ideal $`w`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Let $`n`$ be a finite index set and set $`I=n\sqcup\{*\}`$, with $`*`$ the added index. Set $`F=\prod_{w\in P}E_w`$, $`O=\prod_{w\in P}\mathcal O_{E_w}`$, and $`R=\prod_{w\in P}\mathbb Z/N\mathbb Z`$. Let $`\rho:O\to R`$ reduce each local component to its residue field and then identify that residue field with $`\mathbb Z/N\mathbb Z`$, $`k_w\cong\mathbb Z/N\mathbb Z`$. Write $`\mathrm{red}_\Lambda:\mathrm{GL}_I(O)\to\mathrm{GL}_I(R)`$ for the entrywise application of $`\rho`$, and regard $`\mathrm{GL}_I(O)\subseteq\mathrm{GL}_I(F)`$ through the inclusion induced by $`O\hookrightarrow F`$. Define $`e_*\in R^I`$ by $`(e_*)_*=1_R`$ and $`(e_*)_i=0_R`$ for every $`i\ne *`$, where $`1_R`$ has value $`1`$ at each $`w\in P`$.

We write $`K_1(N)`$ for the mirabolic congruence subgroup of $`\mathrm{GL}_I(F)`$:

```math
K_1(N)=\bigl\{g\mid g\in\mathrm{GL}_I(O),\ \mathrm{red}_\Lambda(g)e_*=e_*\bigr\}\subseteq\mathrm{GL}_I(F).
```

Thus its elements come from matrices invertible over $`O`$ whose column indexed by $`*`$ reduces to $`e_*`$ at every place in $`P`$. The same formula applies when $`n`$ or $`P`$ is empty, with the empty product of rings interpreted as the one-element ring.

## Relation to the standard definition

Since $`\mathrm{GL}_I(O)=\prod_{w\in P}\mathrm{GL}_I(\mathcal O_{E_w})`$, the group $`K_1(N)`$ is the product over $`w\in P`$ of the transposed form of the mirabolic congruence subgroup $`K_1(\mathfrak p_w)`$ of [Mirabolic congruence subgroup](../library/jacquet_conducteur_representations_groupe/definitions/lib_mirabolic_congruence_subgroup.md) $`K_1(\mathfrak p^m)`$ of $`\mathrm{GL}_n(\mathcal O)`$, with $`F=E_w`$, level $`m=1`$, the index $`*`$ placed last, and the residue field $`\mathcal O_{E_w}/\mathfrak p_w`$ identified with $`\mathbb Z/N\mathbb Z`$. That is, the factor at $`w`$ consists of the $`g\in\mathrm{GL}_I(\mathcal O_{E_w})`$ whose column indexed by $`*`$ is congruent to $`e_*`$ modulo $`\mathfrak p_w`$. It is carried to the row form $`K_1(\mathfrak p_w)`$ by $`g\mapsto({}^tg)^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L111-L112)

```lean
/-- The group of integral invertible matrices over ∏_{w∈P} E_w whose last column is congruent to
e₁ = (0, …, 0, 1) modulo N. -/
def mirabolic := ((stabilizer (GL (n ⊕ Unit) _) (lastBasisVector : n ⊕ _ → P → ZMod N)).comap
  Λ.reductionGL).map inclGL
```
