---
type: lemma
title: "Absolute determinant of the lower Lie part after triangular conjugation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_skew_coords, grh_lower_lie_part, grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "abs_det_lowerLiePart"
  module: "Lib.DiscreteSeries.Character.SectorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/SectorBound.lean"
  lines: "30-45"
  statement_hash: "5fefd3817683"
  proof_hash: "fa729b639a23"
---

## Statement

Let $`n`$ be a finite index type, let $`o:n\to\mathbb Z`$ be injective, and fix a sign function $`\varepsilon:n\to\{\pm1\}`$. Let $`b\in\mathrm{Mat}_n(\mathbb C)`$ be invertible and $`o`$-upper triangular, $`b\in\mathsf B_o`$, so $`b_{ij}=0`$ whenever $`o(j)< o(i)`$. Assume that each $`b_{ii}`$ is a strictly positive real number, viewed in $`\mathbb C`$. For every sign function $`\varepsilon':n\to\{\pm1\}`$, let $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ and $`J_{\varepsilon'}=\mathrm{diag}(\varepsilon')`$ be the diagonal matrices of signs.

Let $`\mathrm{sk}:\mathrm{Mat}_n(\mathbb R)\to\mathrm{Mat}_n(\mathbb C)`$ be the [real-linear map to skew-Hermitian matrices](../definitions/grh_skew_of_real.md) and $`\mathrm{sc}:\mathrm{Mat}_n(\mathbb C)\to\mathrm{Mat}_n(\mathbb R)`$ the [real coordinate map](../definitions/grh_skew_coords.md), given by

```math
\mathrm{sk}(Y)_{ii}=\mathrm iY_{ii},\qquad
\mathrm{sk}(Y)_{ij}=\frac{(1+\mathrm i)Y_{ij}-(1-\mathrm i)Y_{ji}}{\sqrt2}\quad(i\ne j),
```

```math
\mathrm{sc}(X)_{ii}=\Re X_{ii}+\Im X_{ii},\qquad
\mathrm{sc}(X)_{ij}=\frac{\Re X_{ij}+\Im X_{ij}}{\sqrt2}\quad(i\ne j).
```

For $`X\in\mathrm{Mat}_n(\mathbb C)`$, let $`N(X)`$ have entries $`X_{ij}`$ when $`o(j)< o(i)`$, $`X_{ii}/2`$ on the diagonal, and $`0`$ otherwise. Let $`L=L_{\varepsilon,\mathbf 1,o}`$ be the [lower Lie part](../definitions/grh_lower_lie_part.md) for the all-ones sign vector $`\mathbf 1`$, so that $`L(X)=N(X)-J_\varepsilon N(X)^*J_\varepsilon`$, where $`*`$ is conjugate transpose, and define the real-linear endomorphism $`T`$ of $`\mathrm{Mat}_n(\mathbb R)`$ by $`T(Y)=\mathrm{sc}\bigl(J_\varepsilon L(bJ_{\varepsilon'}\mathrm{sk}(Y)b^{-1})\bigr)`$. For

```math
r_i=2\rho_\top(i)=\#\{j\in n:o(j)< o(i)\}-\#\{j\in n:o(i)< o(j)\}\in\mathbb Z,
```

the count difference for the full relation $`\top`$ and the level function $`o`$, one has

```math
|\det_{\mathbb R}T|=\left|\mathrm{diag}(b)^{2\rho_\top}\right|^2=\prod_{i\in n} b_{ii}^{2r_i}.
```

Here $`\mathrm{diag}(b)^{2\rho_\top}=\prod_{i\in n}b_{ii}^{r_i}`$ is the diagonal character, and the modulus in the middle expression is the complex modulus.

## Proof

Write $`d_i=b_{ii}\in\mathbb R_{>0}`$ and $`\delta(i,j)=o(i)-o(j)`$. The inverse $`b^{-1}`$ is upper triangular for $`o`$ and has diagonal entries $`d_i^{-1}`$, by inversion preserving block upper triangularity and the diagonal entries of the inverse of a Borel matrix. For a complex matrix $`A`$, expand

```math
(bAb^{-1})_{ij}=\sum_{k,l\in n} b_{ik}A_{kl}(b^{-1})_{lj}.
```

A summand can be nonzero only if $`o(k)\ge o(i)`$ and $`o(l)\le o(j)`$. These inequalities imply $`\delta(k,l)\ge\delta(i,j)`$. Equality forces $`o(k)=o(i)`$ and $`o(l)=o(j)`$, hence $`k=i`$ and $`l=j`$ by injectivity. Thus if $`A_{kl}=0`$ whenever $`\delta(k,l)>\delta(i,j)`$, then

```math
(bAb^{-1})_{ij}=\frac{d_i}{d_j}A_{ij}.
```

If $`A`$ vanishes also at difference $`\delta(i,j)`$, this entry is zero.

Order the real matrix units $`E_{uv}`$ by increasing $`g(u,v)=|\delta(u,v)|`$, breaking ties arbitrarily. For $`Y=E_{uv}`$, put $`A=J_{\varepsilon'}\mathrm{sk}(Y)`$ and $`X=bAb^{-1}`$. The support of $`A`$ lies in $`\{(u,v),(v,u)\}`$, so its signed differences are at most $`g(u,v)`$. For an off-diagonal pair, write it as $`(a,b_0)`$ with $`o(a)>o(b_0)`$ and also consider its reverse $`(b_0,a)`$. The only entry of $`X`$ that enters the two corresponding output coordinates is $`X_{a b_0}`$. Indeed, the definition of $`L`$ gives

```math
(J_\varepsilon L(X))_{a b_0}=\varepsilon_a X_{a b_0},\qquad
(J_\varepsilon L(X))_{b_0 a}=-\varepsilon_a\overline{X_{a b_0}}.
```

If $`g(a,b_0)>g(u,v)`$, the expansion above gives $`X_{a b_0}=0`$. This proves that all entries below the blocks of equal gap in the matrix of $`T`$ vanish.

For a positive output gap equal to the input gap, the same expansion gives $`X_{a b_0}=(d_a/d_{b_0})A_{a b_0}`$. This vanishes unless the input matrix unit is $`E_{a b_0}`$ or $`E_{b_0 a}`$. For either of these inputs, write $`y=Y_{a b_0}`$, $`z=Y_{b_0 a}`$, and $`s=\varepsilon_a\varepsilon'_a d_a/d_{b_0}`$. Substituting the formula for $`\mathrm{sk}`$ into the two entries of $`J_\varepsilon L(X)`$ gives

```math
(J_\varepsilon L(X))_{a b_0}=\frac{s}{\sqrt2}\bigl((y-z)+\mathrm i(y+z)\bigr),\qquad
(J_\varepsilon L(X))_{b_0 a}=\frac{s}{\sqrt2}\bigl((z-y)+\mathrm i(y+z)\bigr).
```

Taking the sum of the real and imaginary parts and dividing by $`\sqrt2`$ gives the two output coordinates $`sy`$ and $`sz`$. Thus each matrix unit of positive gap contributes only to its own coordinate within its gap block, with diagonal coefficient $`s`$ for both orientations of the pair.

For gap zero, injectivity makes both input and output coordinates diagonal. On such input $`Y`$, the conjugation formula gives $`X_{ii}=A_{ii}=\mathrm i\varepsilon'_iY_{ii}`$. The diagonal of $`J_\varepsilon L(X)`$ is $`\varepsilon_i(X_{ii}-\overline{X_{ii}})/2`$, so applying $`\mathrm{sc}`$ gives $`(T(Y))_{ii}=\varepsilon_i\varepsilon'_iY_{ii}`$. This makes the gap-zero block diagonal with coefficients of absolute value one.

The matrix of $`T`$ in the ordered basis is therefore upper triangular, with determinant equal to the product of its diagonal entries. Taking absolute values gives

```math
|\det_{\mathbb R}T|=\prod_{\substack{a,b_0\in n\\o(b_0)< o(a)}}\left(\frac{d_a}{d_{b_0}}\right)^2.
```

For a fixed $`i`$, the factor $`d_i`$ occurs in the numerator for each $`j`$ with $`o(j)< o(i)`$ and in the denominator for each $`j`$ with $`o(i)< o(j)`$, with multiplicity two in each case. Its net exponent is $`2r_i`$. The full relation $`\top`$ in $`2\rho_\top`$ counts exactly these two sets, so $`\mathrm{diag}(b)^{2\rho_\top}`$ is $`\prod_i d_i^{r_i}`$ viewed in $`\mathbb C`$. This product is positive, and its complex modulus squared is $`\prod_i d_i^{2r_i}`$. All products use the empty-product convention, so the same computation covers an empty index type.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/SectorBound.lean#L30-L45)

```lean
/-- For o injective, b invertible and upper triangular for o with positive diagonal, J = diag ε,
J' = diag ε': the real map y ↦ co(J·lo(bJ'·sk(y)·b⁻¹)), lo = `lowerLiePart` ε 1 o,
co = `skewCoords`, sk = `skewOfReal`, has |det| = ∏
b_ii^{2r_i}, r_i = #{j : o_j < o_i} − #{j : o_i < o_j}. -/
lemma abs_det_lowerLiePart (h : IsBorelMatrix o b) (p : ∀ i, 0 < b i i) ε' :
  |(skewCoords ∘ₗ mulLeft ℝ (signMatrix ε) ∘ₗ lowerLiePart ε 1 o ∘ₗ mulLeftRight ℝ (b,
  b⁻¹) ∘ₗ mulLeft ℝ (signMatrix ε') ∘ₗ skewOfReal).det| = ‖diagChar (twoRho o ⊤) b‖ ^ 2 := by
  let := LinearOrder.lift' (fun (i, j) ↦ [|o i - o j|, o i, o j]) (by aesop_cat)
  choose d u e using (RCLike.pos_iff_exists_ofReal.1 <| p ·); let x i j := ε i * ε' i * d i / d j
  rw [← det_toMatrix (stdBasis ..)]; show ‖(?T : Matrix (n × n) _ ℝ).det‖ = _
  have z i j (y : Matrix n n ℂ) (H : ∀ k l, o i - o j < o k - o l → y k l = 0) : (b * y * b⁻¹) i j =
      b i i * y i j / b j j := by simp [entrywise, sum_mul, ← sum_product']; rw [sum_eq_single
    (j, i)] <;> grind [h.inv, h.inv_apply_diag, IsBorelMatrix, BlockTriangular]
  have E p q (H : q ≤ p) : ?T p q = ite (p = q) (ite (o p.1 < o p.2) (x p.2 p.1) (x p.1 p.2)) 0 :=
    by simp [toMatrix_apply, stdBasis, lowerLiePart, skewCoords, signMatrix]; split_ifs <;>
    (try lia) <;> (repeat rw [z]) <;> simp [skewOfReal, ← e, ite_apply] <;> grind [ofReal_zero,
    H.imp_right List.head_le_of_lt, abs_unit_intCast (α := ℝ) (ε p.1)]
  rw [det_of_isUpperTriangular fun _ ↦ by grind]; simp [E, ← e, x, sq, diagChar, twoRho, u,
    ne_of_gt, zpow_sub₀, ← prod_const, prod_filter, apply_ite norm, ← prod_div_distrib,
    Fintype.prod_prod_type]; nth_rw 2 [prod_comm]; simp_rw [← prod_mul_distrib]; rcongr; grind
```
