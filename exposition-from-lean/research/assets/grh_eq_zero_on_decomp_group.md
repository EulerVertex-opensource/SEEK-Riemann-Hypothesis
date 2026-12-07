---
type: lemma
title: "Vanishing of a continuous cocycle on the decomposition group"
status: draft
source:
  kind: note
depends_on: [grh_decomp_group_spec, grh_frobenius_spec]
uses_definitions: [grh_is_pro_galois, grh_is_frob_2, grh_is_place_over_2, grh_is_local_galois]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteModule.Z1.eq_zero_on_decompGroup"
  module: "Lib.ClassField.GreenbergWiles.SelmerBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerBasic.lean"
  lines: "46-48"
  statement_hash: "44aa1e77511e"
  proof_hash: "a776fdfdbdbb"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`G`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms such that $`G`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, $`G`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, and $`G`$ is a compact, totally disconnected topological group in which the stabilizer of each element of $`\Omega`$ is open.

Let $`R`$ be a commutative ring and $`M`$ a discrete $`R`$-module with an $`R`$-linear representation $`\rho`$ of $`G`$ whose action map $`G\times M\to M`$ is jointly continuous. Let $`x:G\to M`$ be a continuous $`1`$-cocycle, so that $`x(gh)=x(g)+\rho(g)x(h)`$ for all $`g,h\in G`$.

Let $`v`$ be a finite place of $`K`$, viewed as a nonzero prime ideal of $`\mathcal O_K`$, and let $`q=q_v=|\mathcal O_K/v|`$. Let $`B`$ be a valuation subring of $`\Omega`$ lying over $`v`$, meaning that an element of $`\mathcal O_K`$ belongs to $`v`$ exactly when its image in $`\Omega`$ belongs to the maximal ideal $`\mathfrak m_B`$ of $`B`$. Write $`D_B`$ for the stabilizer of $`B`$ in $`G`$ and $`I_B`$ for the subgroup of $`D_B`$ acting trivially on $`B/\mathfrak m_B`$. Fix an arithmetic Frobenius element $`\varphi`$ at $`B`$ for $`v`$, meaning that $`\varphi\in D_B`$ and $`\varphi(b)\equiv b^q\pmod{\mathfrak m_B}`$ for every $`b\in B`$. If $`x(g)=0`$ for every $`g\in I_B`$ and $`x(\varphi)=0`$, then $`x(g)=0`$ for every $`g\in D_B`$.

## Proof

Let $`U=\{g\in G:x(g)=0\}`$ be the zero set of $`x`$. Then $`U`$ is a subgroup of $`G`$ by the cocycle law, and it is open because $`x`$ is continuous and $`M`$ is discrete. An open subgroup is closed in $`G`$. Let $`F=\Omega^{D_B}`$ be the fixed field of $`D_B`$ in $`\Omega`$. By parts (1) and (2) of [Decomposition group of a place over v: local Galois structure, residue cardinality, and uniformisers](grh_decomp_group_spec.md), $`D_B=\mathrm{Gal}(\Omega/F)`$, equipped with the subspace topology from $`G`$, is a [local Galois group](../definitions/grh_is_local_galois.md) at $`B`$ whose underlying valuation ring $`B\cap F`$ has residue field of cardinality $`q_v=q`$. Since $`\varphi\in D_B`$ satisfies $`\varphi(b)\equiv b^q\pmod{\mathfrak m_B}`$ for all $`b\in B`$ and $`I_B\subseteq D_B`$ is the inertia group of $`B`$ in $`D_B`$, $`\varphi`$ is an arithmetic Frobenius at $`B`$ for the residue cardinality $`q`$, so [Existence of arithmetic Frobenius, density modulo inertia, and integrality](grh_frobenius_spec.md) implies that the set $`\{\varphi^n i : n\ge 0,\, i\in I_B\}`$ is dense in $`D_B`$. By hypothesis $`U`$ contains $`I_B`$ and $`\varphi`$, and since $`U`$ is a subgroup it contains $`\varphi^n i`$ for all $`n\ge 0`$ and $`i\in I_B`$. Because $`U`$ is closed in $`G`$, $`U\cap D_B`$ is closed in $`D_B`$ for the subspace topology; containing a dense subset of $`D_B`$, it equals $`D_B`$. Thus $`x(g)=0`$ for every $`g\in D_B`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerBasic.lean#L46-L48)

```lean
/-- A continuous 1-cocycle that vanishes on the inertia group and at a Frobenius element of a
place B above the prime v vanishes on the decomposition group of B. -/
lemma DiscreteModule.Z1.eq_zero_on_decompGroup {φ} (h : IsPlaceOver B v) (f : IsFrob B v.q φ) :
  (∀ g ∈ inertiaGroup G B, x.1 g = 0) → x.1 φ = 0 → ∀ g ∈ decompGroup G B, x.1 g = 0 :=
  h.decompGroup_le f (U := cocycleKer M.ρ x.2.2) (x.2.1.1 {0} (by simp))
```
