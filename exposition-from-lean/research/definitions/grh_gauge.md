---
type: definition
title: "A gauge for a level"
status: draft
depends_on: [grh_size_2, grh_shape_n, grh_vecs_of_size, grh_quadric_measure, grh_orthonormal_part, grh_close_pairs, grh_volume_exponent, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "283-301"
  statement_hash: "a79491592914"
  proof_hash: "fa9b66a0fcf1"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto\bar a`$, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Write $`\delta\in A^\times`$ for its skew unit, $`\tau\in A`$ for its trace-one element, $`\mathrm{mod}_A`$ for its modulus, $`\mathrm{vol}_{A^-}`$ for its Haar measure on $`A^-=\{a\in A:\bar a=-a\}`$, and $`c(A)`$ for its Plancherel constant. Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, and let $`T`$ be a square matrix on its middle index set $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$. Let $`J_T`$ be the [split Gram matrix](grh_split_gram.md) and assume that $`J_T`$ is Hermitian and invertible. Fix $`m\in\mathbb N`$ and a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$.

Write $`I=\{0,\ldots,\varrho-1\}\sqcup I_{\mathrm{mid}}\sqcup\{0,\ldots,\varrho-1\}`$ for the full basis index set, $`r=|I|`$, and $`n=\varrho+1`$. Write $`G=U(J_T)`$ for the unitary group of $`J_T`$ and $`M(x)`$ for the underlying matrix of $`x\in G`$. Denote the box, positions, ball, basis matrix, and orthonormal-part matrix of $`F`$ by $`B_{\mathrm{box}}\subseteq G`$, $`C_{\mathrm{pos}}\subseteq G`$, $`\mathcal B\subseteq A^I`$, $`B_F`$, and $`\mathsf O\in A^{I\times\iota}`$ (the [orthonormal part](grh_orthonormal_part.md)). Let $`g\in A^\times`$ be the unit of $`F`$. We use units as scalars via their underlying elements of $`A`$. A bar on a vector applies the involution entrywise, and $`p\cdot q=\sum_i p_iq_i`$ denotes the dot product without conjugation. Write $`\mathrm{vol}`$ for the ambient measure on the indicated space.

A gauge for $`F`$, usually denoted $`\Gamma`$, consists of a [size](grh_size_2.md) on $`T`$ and a number $`\Lambda\in[0,\infty]`$, subject to the conditions below. The size consists of sets $`B_j\subseteq A`$ for $`j\in\mathbb N`$. Every $`B_j`$ contains $`0`$ and $`1`$. For every $`a\in A`$, membership of $`a`$ in $`B_j`$ is equivalent both to membership of $`-a`$ in $`B_j`$ and to membership of $`\bar a`$ in $`B_j`$. For all $`i,j\in\mathbb N`$, $`a\in B_i`$ and $`b\in B_j`$ imply $`ab\in B_{i+j}`$. For each $`i\in\mathbb N`$ and each finite index set $`L`$ with $`|L|\le r+1`$, the sum of any family $`(a_\ell)_{\ell\in L}`$ with all $`a_\ell\in B_i`$ lies in $`B_{i+1}`$. All entries of $`J_T`$ and $`J_T^{-1}`$ lie in $`B_1`$. For a finite index set $`L`$, write $`B_j^L=\{w\in A^L:\forall\ell\in L,\ w_\ell\in B_j\}`$ for the [vectors of size](grh_vecs_of_size.md) $`j`$. A matrix has size $`j`$ if every entry belongs to $`B_j`$. It is required that:

- Every $`B_j`$ is compact. The scalar and numerical bounds are $`2\le\Lambda<\infty`$, $`m\le 9n`$, and $`1\le c(A)`$.
- The elements $`g`$ and $`\tau\delta^{-1}`$ belong to $`B_1`$, and $`B_F`$ has size $`1`$. For every $`x\in B_{\mathrm{box}}`$, $`M(x)`$ has size $`1`$. Also $`\mathcal B\subseteq B_1^I`$.
- For each $`j\in\mathbb N`$ and every $`u\in A^\times`$ whose underlying element belongs to $`B_j`$, one has $`\mathrm{mod}_A(u)\le\Lambda^j`$. For each $`j\in\mathbb N`$, $`\mathrm{vol}(B_j)\le\Lambda^{j+1}`$.
- For every finite index set $`\sigma`$ and every $`j\in\mathbb N`$ with $`m\le |\sigma|\le m+\varrho`$, put $`K_\sigma=\sigma\sqcup\varnothing\sqcup\sigma`$ and let $`H_\sigma=J_{\sigma,0}`$ be the hyperbolic Gram matrix with empty middle block. The matrix $`H_\sigma`$ pairs the two copies of $`\sigma`$ by identity blocks, with all other entries zero. The required bound on the [quadric measure](grh_quadric_measure.md) at quadric parameter zero is

  $`\displaystyle \delta_{H_\sigma,0}\bigl(B_j^{\{0,1\}\sqcup K_\sigma}\bigr) \le \Lambda^{99n(j+1)}.`$

  Here $`\delta_{H_\sigma,0}`$ is the pushforward of $`\mathrm{vol}\otimes\mathrm{vol}_{A^-}`$ on $`(A\times A^{K_\sigma})\times A^-`$ by the flat chart

  $`\displaystyle ((t,w),a)\longmapsto \bigl((-\mathrm{inv}_A(\bar t)\,\tau\,(\bar w\cdot(H_\sigma w))+ta,\ t),\ w\bigr).`$

  Here $`\mathrm{inv}_A`$ is the ring inverse, which is the inverse on units and is zero on nonunits.

- Consider the set $`\mathcal B^{(2)}`$ of [close pairs](grh_close_pairs.md) and the natural-number [volume exponent](grh_volume_exponent.md) $`s_F`$:

  $`\displaystyle \mathcal B^{(2)}=\{(p,q)\in A^I\times A^I:p\in\mathcal B,\ g^{-1}(p-q)\in\mathcal B\}, \qquad s_F=\max\{|\iota|-(3n+1+m),0\}.`$

  For every $`x\in B_{\mathrm{box}}`$, every $`y\in C_{\mathrm{pos}}`$, and every matrix $`v\in A^{\{0,\ldots,\varrho-1\}\times\iota}`$, set

  $`\displaystyle W=\{w\in A^\iota:vw=0,\ (M(x^{-1})\mathsf Ow,M((xy)^{-1})\mathsf Ow)\in\mathcal B^{(2)}\}.`$

  For each such choice of $`x,y,v`$, there exists a measurable function $`\phi:A^\iota\to[0,\infty]`$ such that for every $`u\in A^\iota`$ both inequalities hold

  $`\displaystyle \bigl(\mathrm{vol}(\{\bar u\cdot w:w\in W\})\bigr)^{-1}\le\phi(u), \qquad \mathrm{vol}(E_u)\le\phi(u),`$

  where

  $`\displaystyle E_u=\left\{a\in A:\ \forall w\in W,\ \exists (p,q)\in\mathcal B^{(2)},\ \exists(p',q')\in\mathcal B^{(2)},\quad \overline{a u}\cdot w=g^{-1}\bigl(\bar p\cdot(J_Tp')-\bar q\cdot(J_Tq')\bigr)\right\}.`$

  In both inequalities, $`\mathrm{vol}`$ denotes the outer measure induced by the additive Haar measure on $`A`$, evaluated on arbitrary subsets of $`A`$. The reciprocal of a volume is taken in the extended nonnegative reals, so $`0^{-1}=\infty`$ and $`\infty^{-1}=0`$. The same $`\phi`$ must satisfy, for every $`j\in\mathbb N`$,

  $`\displaystyle \int_{B_j^\iota}\phi(u)^{s_F}\,d\mathrm{vol}(u)\le\Lambda^{99n(j+1)}.`$

  The integral is the nonnegative Lebesgue integral over the indicated set, and the natural power with exponent zero is $`1`$ everywhere.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L283-L301)

```lean
/-- A gauge of exponent s: a size with compact B_j giving the level's data size 1, and a finite
Λ ≥ 2 whose powers bound moduli, volumes, cone masses and integrals of φ^s, where s =
`Level.volumeExponent` and φ is the majorant of inverse volumes in the field `com`. -/
structure Gauge extends Size T where
  Λ : ℝ≥0∞
  isCompact_ofSize j : IsCompact (ofSize j)
  two_le_and_pairs_le : 2 ≤ Λ ∧ m ≤ 9 * 𝔰.n
  one_le_c_and_ne_top : 1 ≤ c A ∧ Λ ≠ ∞
  data_mem_ofSize : ↑F.g ∈ ofSize 1 ∧ toSize.HasMatSize 1 F.basisMatrix ∧
    τ * skewUnit⁻¹.1 ∈ ofSize 1
  hasMatSize_box ⦃x⦄ : x ∈ F.boxSet → toSize.HasMatSize 1 x.1.1
  hasVecSize_ball : F.𝔅 ⊆ Size.vecsOfSize 1
  md_le j (u : Aˣ) : ↑u ∈ ofSize j → P.md u ≤ Λ ^ j
  volume_le j : volume (ofSize j) ≤ Λ ^ (j + 1)
  fib σ [Fintype σ] j : m ≤ card σ → card σ ≤ m + 𝔰.ϱ → quadricMeasure
    (hyperbolicGram σ (0 : Matrix _ Empty A)) 0 (Size.vecsOfSize j) ≤ Λ ^ (99 * 𝔰.n * (j + 1))
  com : ∀ x ∈ F.boxSet, ∀ y ∈ F.positions, ∀ v : Matrix (Fin 𝔰.ϱ) _ A, let W := {w | v *ᵥ w = 0 ∧
               (x⁻¹.1.1 *ᵥ F.orthonormalPart *ᵥ w, (x * y)⁻¹.1.1 *ᵥ F.orthonormalPart *ᵥ w) ∈
      F.closePairs}; ∃ φ, Measurable φ ∧ (∀ u, (volume ((star u ⬝ᵥ ·) '' W))⁻¹ ≤ φ u ∧
      volume {c : A | ∀ w ∈ W, ∃ z ∈ F.closePairs, ∃ z' ∈ F.closePairs, star (c • u) ⬝ᵥ w =
      F.g⁻¹ * (star z.1 ⬝ᵥ T.splitGram *ᵥ z'.1 - star z.2 ⬝ᵥ T.splitGram *ᵥ z'.2)} ≤
      φ u) ∧ ∀ j, ∫⁻ u in toSize.vecsOfSize j, φ u ^ F.volumeExponent ≤ Λ ^ (99 * 𝔰.n * (j + 1))
```
