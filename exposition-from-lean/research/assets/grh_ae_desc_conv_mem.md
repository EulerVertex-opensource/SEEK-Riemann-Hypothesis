---
type: lemma
title: "Almost-everywhere membership in a floor subgroup under descending convolution"
status: draft
source:
  kind: note
depends_on: [grh_mem_floor_group, grh_measurable_set_floor_group]
uses_definitions: [grh_desc_conv, grh_place_2, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ae_descConv_mem"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "442-443"
  statement_hash: "b773ab952d79"
  proof_hash: "33beab2056bc"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md). Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix $`\ell\in\mathbb N`$ and a square matrix $`T`$ over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) on the full basis, with $`T`$ on the middle block and identity blocks pairing the two hyperbolic families. Write $`U(J_T)`$ for the group of invertible matrices $`g`$ on this basis satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose.

For $`a\in\mathbb N`$, write $`H_a`$ for the subgroup of $`U(J_T)`$ whose matrices agree with the identity in each column whose basis index has floor less than $`a`$. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ is $`r`$ for $`e_{r+1}`$ and $`e^*_{r+1}`$ ($`0\le r<\rho`$), $`\rho`$ for $`z`$, and $`\rho+1`$ for the basis indices in $`\kappa`$.

Let $`(\sigma_a)_{a\in\mathbb N}`$ be a family of s-finite measures on $`U(J_T)`$, and fix $`i\in\mathbb N`$. Write $`D(a,n)=\sigma_{a+n-1}\ast_m\cdots\ast_m\sigma_a`$ for the [descending convolution](../definitions/grh_desc_conv.md), given by

```math
D(a,0)=\delta_1,\qquad D(a,n+1)=D(a+1,n)*_{m}\sigma_a,
```

where $`\delta_1`$ is the Dirac measure at the identity of $`U(J_T)`$ and $`*_{m}`$ is multiplicative convolution. If, for every $`a\in\mathbb N`$, $`x\in H_a`$ for $`\sigma_a`$-almost every $`x\in U(J_T)`$, then $`x\in H_\ell`$ for $`D(\ell,i)`$-almost every $`x\in U(J_T)`$.

## Proof

Induct on $`n`$, for all starting indices $`a`$ at once. The base measure $`D(a,0)=\delta_1`$ is carried by $`H_a`$ because the identity belongs to every subgroup. For the successor step, the [entrywise membership criterion](grh_mem_floor_group.md) gives $`H_{a+1}\subseteq H_a`$, since every column of floor less than $`a`$ also has floor less than $`a+1`$. Thus $`D(a+1,n)`$ is carried by $`H_a`$ by induction, and $`\sigma_a`$ is carried by $`H_a`$ by hypothesis.

The given place structure makes $`H_a`$ [measurable](grh_measurable_set_floor_group.md) in $`U(J_T)`$. Multiplication is continuous and therefore measurable for the Borel structure on $`U(J_T)`$. Since $`\sigma_a`$ is s-finite, the pushforward and product-measure section formulas give

```math
D(a,n+1)(H_a^c)
=\int_{U(J_T)}\sigma_a\bigl(\{y\in U(J_T):xy\in H_a^c\}\bigr)\,dD(a+1,n)(x).
```

For each $`x\in H_a`$, the section $`\{y:xy\in H_a^c\}`$ is contained in $`H_a^c`$ by subgroup closure, so it has $`\sigma_a`$-measure zero. By induction and $`H_{a+1}\subseteq H_a`$, this holds for $`D(a+1,n)`$-almost every $`x`$. The integral therefore vanishes, so $`D(a,n+1)`$ is carried by $`H_a`$. Taking $`a=\ell`$ and $`n=i`$ gives the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L442-L443)

```lean
lemma ae_descConv_mem (h : ∀ {l}, ∀ᵐ x ∂σ l, x ∈ GT l) : ∀ᵐ x ∂descConv σ l i, x ∈ GT l := by
  fun_induction descConv; simp; exact ae_mem_mconv (.mono ‹_› (by grind)) h
```
