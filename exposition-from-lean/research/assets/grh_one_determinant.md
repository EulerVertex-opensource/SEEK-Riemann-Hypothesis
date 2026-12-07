---
type: lemma
title: "Height bound for squared-volume ratios from a Gram determinant"
status: draft
source:
  kind: note
depends_on: [grh_height_le_pow_2, grh_height_le_mul]
uses_definitions: [grh_height_le, grh_prime_padic_iso, grh_complex_to_cp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "one_determinant"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "129-149"
  statement_hash: "6fa116ece1d5"
  proof_hash: "f859794a9d2b"
---

## Statement

Let $`\mathcal I`$ [↗](../definitions/grh_prime_padic_iso.md) be the set of pairs $`\iota=(p,\phi)`$ where $`p`$ is prime and $`\phi\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_p`$ is a field isomorphism. Write $`\mathbb C_p`$ for the completion of $`\overline{\mathbb Q}_p`$. For $`c\in\mathbb R`$ and $`y\colon\mathcal I\to\mathbb C`$, recall that $`y`$ [has height at most](../definitions/grh_height_le.md) $`c`$ if there exist $`D\in\mathbb C\setminus\{0\}`$, $`a\in\mathbb R`$, and $`b\colon\mathbb N\to\mathbb R`$ such that $`|\sigma(D)|\le \exp(a)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, $`|\phi(Dy(\iota))|_p\le \exp(b(p))`$ for every $`\iota=(p,\phi)\in\mathcal I`$, and $`a+\sum_{p< M,\ p\text{ prime}} b(p)\le c`$ for all sufficiently large $`M\in\mathbb N`$.

Let $`W`$ be a finite-dimensional complex inner product space, let $`\theta\colon\mathcal I\to\Theta`$, and let $`H_\vartheta`$ be a complex inner product space for each $`\vartheta\in\Theta`$. Let $`u_\vartheta\colon W\to H_\vartheta`$ be complex-linear for each $`\vartheta`$. Fix $`o\in\Theta`$ and assume $`u_o`$ is injective. Let $`S`$ be a finite set and $`x\colon S\to W`$ a linearly independent family with $`|S|=\dim_{\mathbb C}W`$. Write $`G_\vartheta`$ for the Gram matrix of $`(u_\vartheta(x_s))_{s\in S}`$, taking the inner product to be linear in its second variable. For a linear map $`T`$ from a finite-dimensional complex inner product space, $`\lvert\det T\rvert`$ denotes the nonnegative volume factor whose square is the Gram determinant of the images of an orthonormal basis, viewed as a real number. The Gram determinant of an empty family is $`1`$.

Let $`\alpha,\delta,g\in\mathbb R`$. Assume $`|\sigma(\det G_o)|\le \exp(\alpha)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. Let $`\gamma\colon\mathcal I\to\mathbb C`$ satisfy $`\gamma(\iota)\ne 0`$ for every $`\iota`$, and assume that the family $`\iota\mapsto (|\gamma(\iota)|^2)^{-1}`$, with the inverse viewed in $`\mathbb C`$, has height at most $`g`$. Let $`e\colon\mathbb N\to\mathbb R`$ satisfy $`\sum_{p\in U}e(p)\le\delta`$ for every finite subset $`U\subseteq\mathbb N`$.

For each $`\iota=(p,\phi)\in\mathcal I`$ and each unital ring homomorphism $`j\colon\mathbb C\to\mathbb C_p`$, let $`\Lambda_{\iota,j}`$ be a subset of $`H_{\theta(\iota)}`$. Fix $`k\in\mathbb N`$ and let $`c_{\mathbb C}`$ denote complex conjugation. Assume that for every $`\iota`$ and every such $`j`$, each $`v\in\Lambda_{\iota,j\circ c_{\mathbb C}}`$ and each $`w\in\Lambda_{\iota,j}`$ satisfy $`|j(\langle v,w\rangle)|_p\le 1`$. Assume also that for every $`\iota=(p,\phi)`$ and every such $`j`$, there exists an $`S\times S`$ complex matrix $`M`$ such that

```math
\exp(-e(p))|j(\gamma(\iota))|_p^k\le |j(\det M)|_p
\quad\text{and}\quad
\sum_{t\in S} M_{st}u_{\theta(\iota)}(x_t)\in\Lambda_{\iota,j}
\quad\text{for every }s\in S.
```

Then the family

```math
\iota\mapsto\frac{\lvert\det u_{\theta(\iota)}\rvert^2}{\lvert\det u_o\rvert^2},
```

with the ratio viewed in $`\mathbb C`$, has height at most $`\alpha+2\delta+kg`$.

## Proof

The family $`x`$ is a basis by linear independence and the dimension equality. Injectivity of $`u_o`$ makes the family $`(u_o(x_s))_{s\in S}`$ linearly independent, so $`D_o:=\det G_o`$ is nonzero, since a Gram determinant is nonzero exactly when the family is linearly independent. Let $`F\colon\mathbb C^S\to W`$ send the standard orthonormal coordinate basis to $`x`$, with $`\mathbb C^S`$ carrying its Euclidean inner product. For every $`\vartheta`$, the Gram determinant identity identifies $`\det G_\vartheta`$ with $`\lvert\det(u_\vartheta\circ F)\rvert^2`$, viewed in $`\mathbb C`$. Because $`\mathbb C^S`$ and $`W`$ have the same dimension, multiplicativity of the volume factor under composition gives

```math
\det G_\vartheta=\lvert\det u_\vartheta\rvert^2\,\lvert\det F\rvert^2.
```

Applying this formula at $`o`$ shows that both factors there are nonzero. Hence $`\det G_\vartheta/D_o`$ is the squared-volume ratio in the conclusion, including when $`u_\vartheta`$ has dependent basis images.

Fix $`\iota=(p,\phi)`$ and take $`j=j_\iota`$, the [composite](../definitions/grh_complex_to_cp.md) of $`\phi`$ with the isometric inclusion of $`\overline{\mathbb Q}_p`$ into its completion. Put $`j_-=j\circ c_{\mathbb C}`$. Choose matrices $`M_-`$ and $`M_+`$ from the recombination hypothesis at $`j_-`$ and $`j`$, respectively. Write $`v_t=u_{\theta(\iota)}(x_t)`$ and set $`v_s^-=\sum_{t\in S}(M_-)_{st}v_t`$ and $`v_r^+=\sum_{t\in S}(M_+)_{rt}v_t`$. By their memberships in $`\Lambda_{\iota,j_-}`$ and $`\Lambda_{\iota,j}`$, the matrix $`B=(\langle v_s^-,v_r^+\rangle)_{s,r\in S}`$ satisfies $`|j(B_{sr})|_p\le 1`$ entrywise. The elements of $`\mathbb C_p`$ of norm at most $`1`$ form its valuation subring, so the determinant of the matrix obtained by applying $`j`$ entrywise also lies in that subring. This is the fact that the determinant of a matrix with entries in a subring lies in that subring. The determinant commutes with $`j`$, giving $`|j(\det B)|_p\le 1`$.

Conjugate linearity in the first slot and linearity in the second give $`B=\overline{M_-}\,G_{\theta(\iota)}M_+^{\mathsf T}`$, with entrywise conjugation on $`M_-`$. Set $`D_\iota=\det G_{\theta(\iota)}`$ and $`r_\iota=|\gamma(\iota)|^2`$, viewed in $`\mathbb C`$ where appropriate. Taking determinants and using $`\det(\overline{M_-})=\overline{\det M_-}`$ and $`\det(M_+^{\mathsf T})=\det M_+`$ gives

```math
|j_-(\det M_-)|_p\,|j(D_\iota)|_p\,|j(\det M_+)|_p\le 1.
```

Multiplying the two lower bounds supplied by the recombination hypothesis and using $`\overline{\gamma(\iota)}\gamma(\iota)=r_\iota`$ now yields

```math
\exp(-2e(p))|j(D_\iota r_\iota^k)|_p
=\exp(-2e(p))|j(D_\iota)|_p\,|j_-(\gamma(\iota))|_p^k\,|j(\gamma(\iota))|_p^k\le 1.
```

Since $`j`$ preserves the norm of the image under $`\phi`$, this is $`|\phi(D_\iota r_\iota^k)|_p\le \exp(2e(p))`$.

For the family $`A(\iota)=D_\iota r_\iota^k/D_o`$, use $`D_o`$, $`\alpha`$, and $`p\mapsto 2e(p)`$ as the witnesses in the definition of a height bound. The local bound follows from the preceding calculation because $`D_oA(\iota)=D_\iota r_\iota^k`$. The automorphism bound is the given bound on $`D_o`$. For every $`M\in\mathbb N`$, the primes below $`M`$ form a finite subset of $`\mathbb N`$, so

```math
\alpha+\sum_{p< M,\ p\text{ prime}}2e(p)\le\alpha+2\delta.
```

Thus $`A`$ has height at most $`\alpha+2\delta`$. The hypothesis on $`\gamma`$ and [the height bound for a natural power](grh_height_le_pow_2.md) show that $`\iota\mapsto(r_\iota^{-1})^k`$ has height at most $`kg`$. Applying [subadditivity of height under pointwise multiplication](grh_height_le_mul.md) adds the bounds and multiplies the families pointwise. Since each $`r_\iota`$ is nonzero, the product at $`\iota`$ is $`D_\iota/D_o`$, which is the required squared-volume ratio.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L129-L149)

```lean
/-- One determinant. Let x be a basis of W, u o injective, all conjugates of the Gram determinant of
u o ∘ x of modulus ≤ exp α, γ nonzero with |γ|⁻² of height ≤ g, all finite sums of e at most δ. If
for all ι at l and j : ℂ → ℂ_l the pairing of Λ ι (j∘conj) with Λ ι j is j-integral and a complex
matrix m with |j(det m)| ≥ exp(−e l)·|j(γ ι)|^k recombines u (θ ι) ∘ x into Λ ι j, then the
squared-volume ratios of u (θ ι) to u o have height ≤ α + 2δ + kg. -/
lemma one_determinant {θ : _ → Θ} {H : Θ → Type} [∀ ϑ, NormedAddCommGroup (H ϑ)] [∀ ϑ,
  InnerProductSpace ℂ (H ϑ)] (u : ∀ ϑ, W →ₗ[ℂ] H ϑ) {o} (hu : (⇑(u o)).Injective) [Fintype S] {x :
  S → W} (i : LinearIndependent ℂ x) (hk : finrank ℂ W = card S) {α δ g} (hα : ∀ σ : ℂ ≃+* ℂ, ‖σ
  (gram ℂ (u o ∘ x)).det‖ ≤ Real.exp α) {γ : _ → ℂ} (γ0 : ∀ ι, γ ι ≠ 0) (hγ : HeightLe g fun ι ↦ (‖γ
  ι‖ ^ 2 :)⁻¹) {e : ℕ → ℝ} (he : ∀ U, ∑ l ∈ U, e l ≤ δ) (Λ : ∀ ι : PrimePadicIso, (ℂ →+* ℂ_[ι.1]) →
  Set (H (θ ι))) (k : ℕ) (w : ∀ ι j, ∀ x ∈ Λ ι (j.comp (starRingEnd ℂ)), ∀ y ∈ Λ ι j, ‖j ⟪x, y⟫_ℂ‖ ≤
  1) (l : ∀ ι j, ∃ m, Real.exp (-e ι.1) * ‖j (γ ι)‖ ^ k ≤ ‖j (det m)‖ ∧ ∀ i, ∑ l, m i l • u _ (x
  l) ∈ Λ ι j) : HeightLe (α + 2 * δ + k * g) fun ι ↦ (u (θ ι)).normDet ^ 2 / (u o).normDet ^ 2 := by
  have Z := det_gram_ne_zero_iff_linearIndependent.2 (i.map_injOn _ hu.injOn)
  refine (IsUnit.div_mul_cancel (by simp [Pi.isUnit_iff, *]) _).subst
    (.mul ⟨_, α, 2 • e, Z, hα, fun ι ↦ ?_, by simp [← mul_sum, *]⟩ (hγ.pow k))
  -- at `ι`, the products of the integral combinations for `j ∘ conj` and for `j` are integral
  choose m a b using l ι
  let j := complexToCp ι.2
  have : ‖j (_ᴴᵀ * (_ * (m j)ᵀ)).det‖ ≤ 1 := IsIntMatrix.det_mem (R := valuation.integer.comap j)
    fun i k ↦ star_dotProduct_gram_mulVec (u _ ∘ x) (m _ i) _ ▸ w ι j _ (b ..) _ (b ..)
  -- the Gram determinant is the squared volume (`⟨.neg _⟩`: minus the standard orthonormal basis)
  simp [gram, ← by simpa [normDet_comp_of_finrank_eq, gram, *] using (u · ∘ₗ
    (PiLp.basisFun 2 ..).constr ℂ x |>.normDet_sq_eq_det_gram ⟨.neg _⟩), ← (γ ι).conj_mul'] at *
  grw [← j.comp_apply, ← a, ← a] at *
  simp [j, Z, field, mul_pow, Real.exp_neg, ← Real.exp_nsmul] at *; bound
```
