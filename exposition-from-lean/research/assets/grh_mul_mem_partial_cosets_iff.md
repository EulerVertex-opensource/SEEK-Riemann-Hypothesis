---
type: lemma
title: "Left parahoric and right integral invariance of partial Hecke cosets"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_standard_parahoric_gln, grh_partial_cosets, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mul_mem_partialCosets_iff"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "78-86"
  statement_hash: "d2014d33a4bb"
  proof_hash: "58be9558d162"
---

## Statement

Let $`E`$ be a number field, let $`w`$ be a finite place of $`E`$, and let $`N,j\in\mathbb N`$. Write $`E_w`$ for the completion, $`v`$ for its multiplicative valuation, and $`\mathcal O_w=\{x\in E_w:v(x)\le 1\}`$ for its ring of integers. Write $`\exp(n)`$ for the element corresponding to $`n\in\mathbb Z`$ in the nonzero part of the value group, so that $`\exp(0)=1`$ and $`\exp(n+n')=\exp(n)\exp(n')`$. Index matrices by $`I=\{0,\ldots,N-1\}`$, with $`I=\varnothing`$ when $`N=0`$, and let $`K_w=\mathrm{GL}_I(\mathcal O_w)`$ inside $`\mathrm{GL}_I(E_w)`$ be the integral general linear subgroup.

For every $`g,k\in\mathrm{GL}_I(E_w)`$ and every $`m\in\mathbb N`$, define $`\ell_m(i)=\max(i+1-m,0)`$ and let $`\mathcal P_{\ell_m}`$ be the [block parahoric](../library/iwahori_bruhat_decomposition/definitions/lib_standard_parahoric_gln.md) attached to $`\ell_m`$, the subgroup of $`K_w`$ consisting of the matrices $`p`$ such that $`v(p_{ab})<1`$ whenever $`\ell_m(b)<\ell_m(a)`$. Let the [partial Hecke locus](../definitions/grh_partial_cosets.md) $`P^m_j`$ consist of the matrices $`h\in\mathrm{GL}_I(E_w)`$ satisfying

```math
v(h_{ab})\le 1,\qquad v((h^{-1})_{ab})\le\exp(1)\qquad(a,b\in I),\qquad v(\det h)=\exp(-j),
```

and $`v((h^{-1})_{ab})\le 1`$ for every $`a,b\in I`$ with $`b< m`$. Then both implications hold:

```math
\bigl(k\in \mathcal P_{\ell_m}\ \Longrightarrow\ (kg\in P^m_j\ \Longleftrightarrow\ g\in P^m_j)\bigr)
\quad\text{and}\quad
\bigl(k\in K_w\ \Longrightarrow\ (gk\in P^m_j\ \Longleftrightarrow\ g\in P^m_j)\bigr).
```

## Proof

Since $`\mathcal P_{\ell_m}`$ and $`K_w`$ are groups, it suffices to show that $`g\in P^m_j`$ implies $`kg\in P^m_j`$ and $`gk\in P^m_j`$. The conditions defining the basic double coset are invariant under multiplication by $`K_w`$ on either side, and the columns $`b< m`$ of $`(gk)^{-1}=k^{-1}g^{-1}`$ are $`k^{-1}`$ times those of $`g^{-1}`$, hence integral. For $`(kg)^{-1}=g^{-1}k^{-1}`$ and $`b< m`$, each term of $`\sum_i(g^{-1})_{ai}(k^{-1})_{ib}`$ is integral: for $`i< m`$ both factors are integral, and for $`i\ge m`$ we have $`\ell_m(b)=0<\ell_m(i)`$, so $`v((k^{-1})_{ib})\le\exp(-1)`$ while $`v((g^{-1})_{ai})\le\exp(1)`$; the ultrametric inequality finishes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/HeckeCounts.lean#L78-L86)

```lean
@[simp] lemma mul_mem_partialCosets_iff : (k ∈ blockParahoric (· + 1 - m) →
  (k * g ∈ partialCosets m j ↔ g ∈ partialCosets m j)) ∧
  (k ∈ Kw (Fin N) w → (g * k ∈ partialCosets m j ↔ g ∈ partialCosets m j)) := by
  have H g k l o (p : k ∈ blockParahoric (· + 1 - m)) (h : g ∈ @partialCosets _ _ _ w N m j) :
    _ * l ∈ partialCosets m j := ⟨mul_mul_mem_basicDoubleCoset h.1 p.1 o, fun b a c ↦
    sum_mem fun i _ ↦ mul_mem (o.isIntMatrix_inv ..)
    (sum_mem fun l _ ↦ (map_mul ..).trans_le (if e : _ then mul_le_one' (h.2 l i e)
    (p.1.isIntMatrix_inv ..) else by grw [h.1.2.1]; simp [← lt_mul_exp_iff_le]; grind [inv_mem p]))⟩
  obtain _ := H (k * g) k⁻¹ 1, H (g * k) 1 k⁻¹, H g k 1, H g 1; aesop
```
