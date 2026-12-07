---
type: lemma
title: "Support and squared norm of the scaled level indicator"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_level_indicator, grh_rank_diff, grh_level_residue_at, grh_aux_pair_2, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.levelIndicator_support_and_normSq"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "62-75"
  statement_hash: "079978d50879"
  proof_hash: "389870083f72"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`\iota\colon r\hookrightarrow n`$ for its inclusion, and put $`t=\Delta_O=|n|-|r|`$, the [rank difference](../definitions/grh_rank_diff.md), which is positive by the rank inequality of $`O`$. Let $`I_M`$ and $`I_Q`$ be its chosen and twist index sets, respectively. For $`i\in I_M\sqcup I_Q`$, write $`w_i`$ for the corresponding finite place, $`\mathfrak p_i`$ for its prime ideal in $`\mathcal O_E`$, and $`k_i`$ for the residue field of the completion at $`w_i`$. Put $`q_i=|k_i|`$. The level-one residue ring is $`R=\mathcal O_E/\prod_{i\in I_M\sqcup I_Q}\mathfrak p_i`$. For a ring $`A`$, let $`P_\iota`$ be the $`n\times r`$ inclusion matrix over $`A`$, whose column indexed by $`b\in r`$ is the standard basis vector at $`\iota(b)`$; the ring will be clear from context.

Let $`L=\mathbf 1^{\mathrm{lev}}_O\colon\mathrm{Mat}_{n\times r}(R)\to\mathbb C`$ be the [indicator of the level conditions](../definitions/grh_level_indicator.md) of $`O`$. Thus $`L(y)=1`$ if the reduction of $`y`$ at every chosen place is $`P_\iota`$ and the rows indexed by $`\iota`$, in $`r`$-index order, of the reduction at every twist place form the identity matrix. Otherwise $`L(y)=0`$. Set $`\gamma=\left|\prod_{i\in I_Q}\mathrm{GL}_r(k_i)\right|`$ and $`F(y)=\gamma L(y)`$, with $`\gamma`$ viewed in $`\mathbb C`$. Then for every $`y\in\mathrm{Mat}_{n\times r}(R)`$, if $`F(y)\ne0`$, then $`P_\iota^{\mathsf T}y=I_r`$. Moreover, as an equality in $`\mathbb C`$,

```math
\sum_{y\in\mathrm{Mat}_{n\times r}(R)}\overline{F(y)}F(y)
=\gamma^2\left(\prod_{i\in I_Q}q_i\right)^{t|r|}.
```

## Proof

Write $`I=I_M\sqcup I_Q`$, let $`\rho_i=\mathrm{red}_{\mathfrak m,i}\colon R\to k_i`$ be the [reduction from the level residue ring](../definitions/grh_level_residue_at.md) at level one, and let $`y_i`$ denote the entrywise reduction of $`y`$ by $`\rho_i`$. The map $`e`$ sending $`y`$ to $`(y_i)_{i\in I}`$ is injective by the detection of matrix equality by reduction at distinct finite places. Indeed, the family of places is injective since the level places of $`O`$ are distinct and pairwise non-conjugate, the level-one ideal is the product of the prime ideals of this family, and the reductions in that lemma are the maps $`\rho_i`$.

Suppose $`F(y)\ne0`$. Then $`L(y)=1`$. For any row index $`a\in r`$ and column index $`b\in r`$, the $`(a,b)`$ entry of $`P_\iota^{\mathsf T}y`$ is $`y_{\iota(a),b}`$. In the matrix product, the coefficient at the summation index $`\iota(a)`$ is $`1`$ and all other coefficients are $`0`$. At a chosen place, $`y_i=P_\iota`$, so $`(y_i)_{\iota(a),b}`$ is the $`(a,b)`$ entry of the identity by injectivity of $`\iota`$. At a twist place the same entry is prescribed by the definition of $`L`$. Therefore the reductions of $`P_\iota^{\mathsf T}y`$ and $`I_r`$ agree at every place in $`I`$. Applying the same detection result to these $`r\times r`$ matrices gives $`P_\iota^{\mathsf T}y=I_r`$.

To count the matrices with $`L(y)=1`$, first observe that $`e`$ is bijective. By the cardinality of the residue ring of the level modulus at exponent $`1`$ and the cardinality of the residue field, the cardinality of $`R`$ is $`\prod_{i\in I}q_i`$. Each matrix has $`|n||r|`$ entries, so the source of $`e`$ has cardinality $`(\prod_{i\in I}q_i)^{|n||r|}`$. Its target has cardinality $`\prod_{i\in I}q_i^{|n||r|}`$, the same number. Both sets are finite, so injectivity implies bijectivity.

Under this bijection, at each chosen place there is exactly one allowed matrix, namely $`P_\iota`$. At each twist place, the $`|r|`$ rows indexed by $`\iota(r)`$ are fixed. The other $`t`$ rows are arbitrary, with $`|r|`$ entries in $`k_i`$ per row, giving $`q_i^{t|r|}`$ choices. All these local choices are independent because $`e`$ is bijective. The total number of matrices with $`L(y)=1`$ is consequently $`\prod_{i\in I_Q}q_i^{t|r|}=(\prod_{i\in I_Q}q_i)^{t|r|}`$. Empty products and choices of zero entries contribute one, so the count also applies to empty place families or an empty column index set.

For each of the counted matrices, $`F(y)=\gamma`$ and $`\overline{F(y)}F(y)=\gamma^2`$, since $`\gamma`$ is a natural number viewed in $`\mathbb C`$. Every other summand vanishes. Multiplying the count by $`\gamma^2`$ gives the stated identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L62-L75)

```lean
/-- Let F be γ times `AuxPair.levelIndicator`, γ = ∏_{w∈Q} #GL_r(𝔽_w), on n × r matrices modulo the
product of the places of M and Q. Where F(y) ≠ 0, the rows of y indexed by ι form the identity, and
∑|F(y)|² = γ²(∏_{w∈Q} Nw)^{tr}. -/
lemma AuxPair.levelIndicator_support_and_normSq : let F :=
    (Nat.card (O.TwistGL r) : ℂ) • O.levelIndicator
  (∀ y, F y ≠ 0 → (inclMatrix (O.levelModulus 1).ResRing O.incl)ᵀ * y = 1) ∧ star F ⬝ᵥ F =
    Nat.card (O.TwistGL r) ^ 2 * (∏ i, (O.twistPlace i).q) ^ (O.rankDiff * card r) := by
  let e := Equiv.ofBijective (fun (y : Matrix n r _) i ↦ (y.map (levelResidueAt i) ·))
    (Injective.bijective_of_nat_card_le (fun _ _ ↦
    ((O.levelModulus 1).matrix_ext_modulusResidue O.apart.1).2 ∘ congrFun)
    (by simp [Matrix, ↓Nat.card_pi, O.card_levelModulus_resRing, ↓card_ResField, prod_pow]))
  use ?_, (?_ : O.levelIndicator = (if e · ∈ piFinset fun i ↦ piFinset fun a ↦ ite (i.isRight ∧ a ∈
    (univ.map O.incl)ᶜ) univ {inclMatrix _ O.incl a} then 1 else 0)) ▸ by simp [dotProduct,
    ← e.symm.sum_comp,
    prod_pow, apply_ite, ← card_ResField, card_compl, -mem_compl, -mem_piFinset]; ring!
  repeat simp_all [levelIndicator, (O.levelModulus 1).matrix_ext_modulusResidue O.apart.1, e,
    mem_ite, ← ext_iff, funext_iff, mul_apply, inclMatrix, -elim_inl, -elim_inr]
```
