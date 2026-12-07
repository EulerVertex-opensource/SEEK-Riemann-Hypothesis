---
type: definition
title: "Closed-disk gauge for the complex level"
status: draft
depends_on: [grh_real_place_sizes, grh_gauge, grh_complex_basis, grh_flat_chart, grh_shape_2, grh_cell_law, grh_cell_density, grh_cell_chart_2, grh_volume_exponent]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealPlaceSizes.gauge"
  module: "New.RealPlace.ComplexGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexGauge.lean"
  lines: "158-214"
  statement_hash: "875799644520"
  proof_hash: "989647a885e1"
uses_definitions: []
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Put $`k=|\kappa|`$, $`n=\varrho+1`$, and $`r=2\varrho+k+1`$. Let $`V`$ be the full coordinate space with successive blocks indexed by $`\{0,\ldots,\varrho-1\}`$, $`\kappa\sqcup\{z\}`$, and $`\{0,\ldots,\varrho-1\}`$. Write $`X_0=\mathbb C^\kappa`$. The middle Gram matrix is $`T=\mathrm{diag}(I_k,-1)`$. The full Gram matrix $`J_1`$ has middle block $`T`$ and pairs the first and last blocks by identity matrices. Let $`G_1=\{x\in\mathrm{GL}(V):x^*J_1x=J_1\}`$, with $`*`$ denoting conjugate transpose.

Fix $`\rho\in\mathbb R`$, $`s\in\mathbb N`$, and $`b,R\in\mathbb R`$. Assume that $`(\rho,s,b)`$ satisfies the [real-place size conditions](grh_real_place_sizes.md) for $`\mathfrak s`$, and that $`\rho\le R`$. The seven size conditions are

```math
\rho=b^{6n+2},\qquad 8r\le\rho,\qquad k=s+3n+2,\qquad 10^9n^3< s,\qquad n^7\le k,\qquad 10^8\le\varrho,\qquad 2\le b.
```

Let $`L_{\mathbb C}`$ be the complex level attached to these conditions. This level has $`\iota=\kappa\setminus\{k_0\}`$ and $`m=0`$. Its middle-space basis consists of the hyperbolic pair $`\frac{1+i}{2}(x_{k_0}+z)`$ and $`\frac{1+i}{2}(x_{k_0}-z)`$ and the orthonormal coordinate vectors $`x_a`$ for $`a\in\iota`$. Let $`e:\mathbb C^\iota\to V`$ be the matrix of the orthonormal columns embedded in $`V`$. The level measure $`\mu_H`$ is the pushforward of Haar probability on $`U(X_0)`$ by the embedding acting as the identity off $`X_0`$. The other measure is the multiplicative convolution $`\theta=\omega^{\mathrm{cell}}_\varrho*\mu_H`$, where the [cell law](grh_cell_law.md) $`\omega^{\mathrm{cell}}_\varrho`$ is the pushforward of complex Lebesgue measure weighted by the [cell density](grh_cell_density.md) $`D^{\mathrm{cell}}_\varrho`$ under $`a\mapsto s^{\mathrm{cell}}_\varrho(a)^{-1}`$, with $`s^{\mathrm{cell}}_\varrho`$ the [cell chart](grh_cell_chart_2.md). The scalar unit is $`g=1`$, the ball is $`\mathcal B=\{w\in V:\|w\|_2<1/4\}`$, the box is $`\mathcal X=\{x\in G_1:\|x\|_{2\to2}\le\rho\}`$, and the positions are all of $`G_1`$.

We write $`\mathsf G_R`$ for the following [gauge](grh_gauge.md) of $`L_{\mathbb C}`$, the closed-disk gauge. Its size sets and constant are

```math
B_j=\{a\in\mathbb C:|a|\le R^j\}\quad(j\in\mathbb N),\qquad \Lambda=\bigl(\max(R,0)\bigr)^2\in[0,\infty].
```

Here $`\max(R,0)`$ is taken in the extended nonnegative reals. The hypotheses imply $`R\ge4`$, so $`\Lambda=R^2<\infty`$. For a finite index set $`I`$, $`B_j^I`$ denotes the vectors in $`\mathbb C^I`$ whose coordinates belong to $`B_j`$. Write $`\mathrm{vol}`$ for Lebesgue measure on $`\mathbb C`$ or its finite products, according to the ambient space.

- The size conditions give $`B_i B_j\subseteq B_{i+j}`$ for all $`i,j\in\mathbb N`$. For each $`i\in\mathbb N`$, the sum of any family of elements of $`B_i`$ indexed by a finite set of cardinality at most $`r+1`$ belongs to $`B_{i+1}`$. Membership in each $`B_i`$ is invariant under negation and complex conjugation. Each $`B_i`$ contains $`0`$ and $`1`$. Every entry of $`J_1`$ and of $`J_1^{-1}`$ belongs to $`B_1`$.
- Each $`B_j`$ is compact. The constant conditions give $`2\le\Lambda`$, $`m\le9n`$ with $`m=0`$, $`1\le c(\mathbb C)=\pi^2`$, and $`\Lambda\ne\infty`$.
- The level data conditions place $`g=1`$, every entry of the middle-space basis matrix, and $`\tau\delta^{-1}`$ in $`B_1`$. At the complex place $`\tau=1/2`$ and $`\delta=i/2`$, so $`\tau\delta^{-1}=-i`$. Every entry of every matrix in $`\mathcal X`$ and every coordinate of every vector in $`\mathcal B`$ belongs to $`B_1`$.
- For every $`j\in\mathbb N`$ and every $`a\in\mathbb C^\times`$ with $`a\in B_j`$, the modulus satisfies $`\mathrm{md}(a)=|a|^2\le\Lambda^j`$. For every $`j\in\mathbb N`$, $`\mathrm{vol}(B_j)\le\Lambda^{j+1}`$.
- For every finite index set $`\sigma`$ and every $`j\in\mathbb N`$, if $`0\le|\sigma|\le\varrho`$, the quadric measure for the hyperbolic Gram matrix $`H_\sigma=J_{\sigma,0}`$ at parameter zero assigns mass at most $`\Lambda^{99n(j+1)}`$ to $`B_j^{\{0,1\}\sqcup(\sigma\sqcup\sigma)}`$. Here $`H_\sigma`$ pairs the two copies of $`\sigma`$ by the identity and has an empty middle block. The measure is the pushforward of product Lebesgue measure on $`\mathbb C\times\mathbb C^{\sigma\sqcup\sigma}\times\mathbb R`$ by the chart

  $`\displaystyle (t,w,a)\longmapsto\left(-\tfrac12(\overline t)^{-1}w^*H_\sigma w+ita,\ t,\ w\right).`$

  The inverse at $`t=0`$ is $`0`$, and $`\sigma=\varnothing`$ is included.

For the final gauge condition, let

```math
\mathcal P=\{(p_1,p_2)\in V^2:p_1\in\mathcal B,\ p_1-p_2\in\mathcal B\}.
```

For each $`x\in\mathcal X`$, each $`y\in G_1`$, and each $`v\in\mathrm{Mat}_{\{0,\ldots,\varrho-1\},\iota}(\mathbb C)`$, put

```math
W=\{w\in\mathbb C^\iota:vw=0,\ (x^{-1}ew,(xy)^{-1}ew)\in\mathcal P\}.
```

Let $`N`$ be the submatrix of $`I-J_1`$ obtained by retaining the first hyperbolic row block and the middle row indexed by $`z`$, with all columns retained. The construction applies [a lemma on orthonormal kernel bases with an integral bound](../assets/grh_gap_exists_orthonormal_ker_lintegral_le.md) to the stacked matrix

```math
C=\begin{pmatrix}v\\ Nx^{-1}e\\ N(xy)^{-1}e\end{pmatrix}.
```

Use the witnesses furnished by that lemma, a finite column index set $`D`$ and a matrix $`O:\mathbb C^D\to\mathbb C^\iota`$ satisfying $`CO=0`$ and $`O^*O=I_D`$, where $`I_D`$ acts on the coefficient space $`\mathbb C^D`$. The measurable majorant for this $`x,y,v`$ is

```math
\phi:\mathbb C^\iota\to[0,\infty],\qquad \phi(u)=\left(\frac{\|O^*u\|_2^2}{36}\right)^{-1}.
```

For every $`u\in\mathbb C^\iota`$ it satisfies both

```math
\bigl(\mathrm{vol}\{u^*w:w\in W\}\bigr)^{-1}\le\phi(u)
```

and

```math
\mathrm{vol}\{a\in\mathbb C:\ \forall w\in W,\ \exists p\in\mathcal P,\ \exists q\in\mathcal P,\ (au)^*w=p_1^*J_1q_1-p_2^*J_1q_2\}\le\phi(u).
```

For every $`j\in\mathbb N`$ the same majorant satisfies the nonnegative integral bound

```math
\int_{B_j^\iota}\phi(u)^s\,d\mathrm{vol}(u)\le\Lambda^{99n(j+1)}.
```

The [volume exponent](grh_volume_exponent.md) $`s_{L_{\mathbb C}}`$ is $`\max\{|\iota|-(3n+1+m),0\}`$, which equals $`s`$ since $`m=0`$ and $`|\iota|=k-1=s+3n+1`$. The reciprocals of volumes and the reciprocal in $`\phi`$ use extended nonnegative real arithmetic, with $`0^{-1}=\infty`$ and $`\infty^{-1}=0`$. In particular $`\phi(u)=\infty`$ when $`O^*u=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexGauge.lean#L158-L214)

```lean
/-- For L ≥ ρ, the gauge of the level at ℂ with sizes B_j = {x : |x| ≤ L^j} and constant Λ = L². -/
noncomputable def RealPlaceSizes.gauge (hF : RealPlaceSizes 𝔰 ρ s b) (hρ : ρ ≤ L := by rfl) :
  Gauge hF.complexLevel := by
  obtain ⟨hk, _, h4⟩ := hF.k_eq, hF.eight_mul_r_le_rho, hF.ten_le.trans hρ
  refine ⟨⟨fun j ↦ {x | ‖x‖ ≤ L ^ j}, ?_, fun c k ↦ by
    rify at c; simp_all [pow_succ']; grw [norm_sum_le, k]; simp; bound, ?_, ?_, by simp [
    inv_eq_left_inv IsHermInvolution.mul_self,
    (entry_norm_bound_of_unitary IsHermInvolution.mem_unitary ..).trans, h4.trans']⟩,
    .ofReal L ^ 2, fun _ ↦ by simpa [closedBall] using isCompact_closedBall (0 : ℂ) _, ?_, ?_, by
    simp [HasMatSize, apply_ite, complexBasis]
    grind [norm_add_le, norm_one, norm_I], by simp +contextual [HasMatSize, (norm_apply_le_l2_opNorm
    ..).trans, hρ.trans'], fun u h i ↦ by simp_all; grind [PiLp.norm_apply_le (toLp 2 u) i], ?_, by
    simp (disch := positivity) [← mem_closedBall_zero_iff, -mem_closedBall]
    grw [pi_le_four, h4]; ring; bound, fun σ _ j _ h ↦ .trans_eq ?_ (mul_one _), ?_⟩
  iterate 6 simp (disch := positivity) [pow_add, ← ofReal_norm, pow_right_comm, abs_of_pos] <;>
    bound [two_le_pi, sq_nonneg (L - 1)]
  · grw [Measure.map_apply, prod_apply_symm, complexPlace_skewMeasure, lintegral_map_le,
      ← lintegral_cauchyPDF_eq_one 0 one_ne_zero, ← lintegral_const_mul]
    gcongr with r; grw [measure_mono (t := closedBall 0 (2 * L ^ j / ‖r + Complex.I‖) ×ˢ
      closedBall 0 (L ^ j)) fun p h ↦ ?_]
    · simp (disch := positivity) [norm_eq_sqrt_sq_add_sq, volume_eq_prod, cauchyPDF,
        cauchyPDFReal, field]
      ring; grw [pi_le_four, pi_le_four, h4, h4, h4]; ring; bound
    simp (disch := positivity) [Place.flatChart, neg_add_eq_sub, mul_assoc,
      inv_def (starRingEnd ℂ _), ← mul_sub] at h ⊢; nth_grw 1 [← abs_im_le_norm (_ - _),
      le_div_iff₀ (by simp [Complex.ext_iff]), norm_add_le] at *
    simp_all [entrywise, ← Finset.sum_add_distrib, mul_comm]; linarith
    all_goals measurability
  let N := (1 - 𝔰.J₁).submatrix (.map id (inl ∘ inr)) id
  set e := hF.complexLevel.orthonormalPart
  intro x _ y _ v W
  refine (exists_orthonormal_ker_lintegral_le (fromRows v (fromRows (N * x⁻¹.1.1 * e) (N * (x *
    y)⁻¹.1.1 * e))) (by simp [volumeExponent, hk]; lia) h4 (by grw [rank_le_card_height]; simp; lia)
    (by simp_all; bound)).elim fun _ ⟨O, z, o, I⟩ ↦ ⟨_, by fun_prop, fun u ↦ ?_, I⟩
  clear * - z o
  generalize hr : star _ ⬝ᵥ Oᴴ *ᵥ u = r
  by_cases r = 0; simp [*]
  have B : closedBall 0 (|√‖r‖| / 9) ⊆ (star u ⬝ᵥ ·) '' W := fun t h ↦ by
    let w := O *ᵥ (t / r) • Oᴴ *ᵥ u
    have k {g : 𝔰.G₁} (a : N * g.1.1 * e * O = 0) : ‖toLp 2 (g.1.1 *ᵥ e *ᵥ w)‖ ≤ 9⁻¹ := by
      have n := congr(‖$(U.form_mulVec_mulVec g (e *ᵥ w) (e *ᵥ w))‖)
      rw [(by clear * -; simp [mulVec_eq_sum, funext_iff, N, splitGram, middleGram]; grind : ∀ z,
        N *ᵥ z = 0 →
        𝔰.J₁ *ᵥ z = z) _ (by simp [w, ← Matrix.mul_assoc, a]), star_dot_self_eq_norm_sq] at n
      simp [show eᴴ *
        (𝔰.J₁ * e) = 1 by ext; simp [e, complexBasis, mul_apply, splitGram, middleGram]; grind] at n
      simp_all [-mulVec_smul, w, ← Matrix.mul_assoc]; grw [← sq_le_sq₀, n, h, h] <;> simp [field]
    use w, ⟨by simp [-mulVec_smul, w, show v * O = 0 from congr(toRows₁ $z)], (by simp; grind
      [norm_sub_le] : _ → _ → _) (k congr($z ∘ inr ∘ inl)) (k congr($z ∘ inr ∘ inr))⟩; simp_all [w]
  grw [← B, measure_mono (t := closedBall 0 (3 / |√‖r‖|)) fun t h ↦ ?_]
  simp (disch := positivity) [field]; bound [pi_le_four, pi_gt_three]
  obtain ⟨c, w, ⟨z, a, y, b, o⟩, e⟩ := @norm_inner_J₁_le 𝔰,
    (@B (|√‖r‖| / 9) (by simp)).imp (And.imp_left <| h ·)
  replace o := congr(‖$o‖).le
  simp [e, ← mem_ball_iff_norm', dotProduct_comm (star _), inner_toLp_toLp,
    (toLp_surjective 2).forall] at *
  grw [norm_sub_le, c, c, (norm_lt_of_mem_ball a.2).le, a.1.le, norm_lt_of_mem_ball b.2] at o
  simp [field]; bound
```
