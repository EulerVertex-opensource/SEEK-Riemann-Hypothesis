---
type: definition
title: "Weyl isometry on selected hyperbolic pairs"
status: draft
depends_on: [grh_floor_of, grh_opposite_index, grh_fi_level, grh_shape_2, grh_bessel_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylOn"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "45-50"
  statement_hash: "6894f13e94e0"
  proof_hash: "890d8340eae7"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any matrix over $`A`$ with rows and columns indexed by $`\kappa\sqcup\{z\}`$. The full basis index set $`B=I_{\mathrm{Bessel}}`$ (the [Bessel index set](grh_bessel_index.md)) consists of the first block $`e_a`$, the middle block $`\kappa\sqcup\{z\}`$, and the last block $`e_a^*`$, with $`a\in\{0,\ldots,\varrho-1\}`$ in each outer block. Write $`J_T`$ for the [split Gram matrix](grh_split_gram.md). Its middle block is $`T`$, the entries pairing $`e_a`$ with $`e_b^*`$ in either order are $`\delta_{ab}`$, and all other entries are zero. The group $`U(J_T)`$ consists of invertible matrices $`g`$ indexed by $`B`$ with $`g^\dagger J_Tg=J_T`$, where $`\dagger`$ denotes conjugate transpose.

Given a predicate $`P`$ on $`\mathbb N`$ and a function $`p\colon\mathbb N\to A`$, consider the [floor](grh_floor_of.md) $`\mathrm{fl}(j)`$ and the [level](grh_fi_level.md) $`\ell(j)`$ of a basis index $`j`$. Both $`e_a`$ and $`e_a^*`$ have floor $`a`$. The index $`z`$ has floor $`\varrho`$, and each index in $`\kappa`$ has floor $`\varrho+1`$. The levels of $`e_a`$ and $`e_a^*`$ are $`a`$ and $`2\varrho-a`$, respectively. Every middle index has level $`\varrho`$. Write $`j^{\mathrm{op}}`$ for the [opposite index](grh_opposite_index.md), which exchanges $`e_a`$ with $`e_a^*`$ and fixes every middle index.

For any $`q\colon\mathbb N\to A`$, let $`S_q(j)`$ mean that $`P(\mathrm{fl}(j))`$ holds, $`\mathrm{fl}(j)<\varrho`$, and $`q(\mathrm{fl}(j))`$ is a unit in $`A`$. Define the entries of $`M(q)`$ by

```math
M(q)_{ij}=\begin{cases}
q(\mathrm{fl}(j)), & S_q(j),\ i=j^{\mathrm{op}},\ \ell(j)<\varrho,\\
\bigl(\overline{q(\mathrm{fl}(j))}\bigr)^{-1}, & S_q(j),\ i=j^{\mathrm{op}},\ \ell(j)\ge\varrho,\\
1, & \neg S_q(j),\ i=j,\\
0, & \text{otherwise}.
\end{cases}
```

The inverse in this formula is the multiplicative inverse of a unit. Thus on a selected pair at floor $`a`$, the matrix $`M(p)`$ sends $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`\overline{p(a)}^{-1}e_a`$. It fixes every other basis vector.

Writing $`\bar p(a)=\overline{p(a)}`$, we write $`w_P(p)\in U(J_T)`$ for the Weyl isometry on the pairs selected by $`P`$: the element with matrix $`M(p)`$ and inverse matrix $`M(\bar p)`$. One has $`M(p)M(\bar p)=I_B`$ and $`M(\bar p)M(p)=I_B`$, and $`M(p)^\dagger J_T M(p)=J_T`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L45-L50)

```lean
/-- The isometry e ↦ ce*, e* ↦ e/c̄, c = p(a), on the hyperbolic pair of each floor a < ϱ
satisfying P with p(a) a unit; it fixes the other basis vectors. -/
def weylOn (P : ℕ → Prop) (p : ℕ → A) :
  T.G := let M (p : ℕ → A) := of fun i j ↦ let s := P (floorOf j) ∧ floorOf j < 𝔰.ϱ ∧ IsUnit (p
      (floorOf j)); ite (i = ite s (oppositeIndex j) j) (ite s (ite (level j <
      𝔰.ϱ) (p (floorOf j)) (star (p (floorOf j)))⁻¹ʳ) 1) 0; by use ⟨M p,
    M (star p), ?_, ?_⟩ <;> ext <;> simp [M, mul_apply, apply_ite star,
    inverse_star] <;> grind [splitGram_eq_ite_oppositeIndex, oppositeIndex_spec, inverse_mul_cancel]
```
