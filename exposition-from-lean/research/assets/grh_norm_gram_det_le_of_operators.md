---
type: lemma
title: "An ℓ-adic determinant bound from linear operators on a spanning set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_gram_det_le_of_operators"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "111-127"
  statement_hash: "72c9f066cf25"
  proof_hash: "49312ab85f13"
---

## Statement

Let $`\ell`$ be a prime, let $`K=\overline{\mathbb Q_\ell}`$ with its $`\ell`$-adic norm, and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\to K`$. Let $`V`$ and $`W`$ be complex vector spaces. Let $`A\subseteq V`$ and let $`Z`$ be a finite-dimensional subspace of $`V`$ with $`\mathrm{span}_{\mathbb C}A=Z`$. Set $`r=\dim_{\mathbb C}Z`$ and $`I=\{0,\ldots,r-1\}`$, with $`I=\varnothing`$ if $`r=0`$. Let $`j\colon V\to W`$ be complex-linear, let $`(\eta_a)_{a\in I}`$ be a family of complex-linear functionals on $`V`$, and let $`(x_b)_{b\in I}`$ be a family of vectors in $`V`$ with $`x_b\in Z`$ for every $`b\in I`$. Fix $`\gamma\in\mathbb R`$ and $`m\in K`$. Suppose that for every nonzero $`p\in A`$ there exists a complex-linear map $`G\colon V\to W`$ such that

- For every $`v\in A`$, there exists $`\lambda\in\mathbb C`$ with $`G(v)=\lambda j(v)`$.
- For every $`\lambda\in\mathbb C`$ with $`G(p)=\lambda j(p)`$, one has $`\exp(-\gamma)\le \|\iota_\ell(\lambda)m\|`$.
- For every $`a,b\in I`$ and every $`w\in Z`$ with $`j(w)=G(x_b)`$, one has $`\|m\,\iota_\ell(\eta_a(w))\|\le 1`$.

Then

```math
\bigl\|\iota_\ell\bigl(\det(\eta_a(x_b))_{a,b\in I}\bigr)\bigr\|\le \exp(r\gamma).
```

The determinant of the empty matrix is $`1`$.

## Proof

If $`r=0`$, both sides equal $`1`$. Assume $`r>0`$ and write $`\iota=\iota_\ell`$. Choose a basis $`(\omega_k)_{k\in I}`$ of $`Z`$ from $`A`$. Such a basis can be built by adjoining a vector of $`A`$ outside the span of those already chosen whenever that span is proper in $`Z`$. The spanning hypothesis guarantees an available vector at each such step, and the dimension gives exactly $`r`$ steps. For each $`i\in I`$, apply the operator hypothesis to the nonzero vector $`\omega_i`$ and choose a corresponding map $`G_i`$. For each $`i,k\in I`$, choose $`\lambda_{ik}\in\mathbb C`$ with $`G_i(\omega_k)=\lambda_{ik}j(\omega_k)`$. In particular, $`\|\iota(\lambda_{kk})m\|\ge\exp(-\gamma)`$ for every $`k\in I`$.

Let $`R=\{z\in K:\|z\|\le 1\}`$, the valuation subring for the valuation given by the norm with values in the nonnegative reals. For each $`k\in I`$, form the polynomial in variables $`(X_i)_{i\in I}`$ given by

```math
f_k(X)=\sum_{i\in I}\iota(\lambda_{ik})mX_i.
```

For each $`k`$, the coefficient of $`X_k`$ in $`f_k`$ is $`\iota(\lambda_{kk})m`$, whose norm is at least $`\exp(-\gamma)>0`$. Choose a coefficient $`c_k`$ of maximal norm in $`f_k`$. Then $`g_k=f_k/c_k`$ has coefficients in $`R`$, and one coefficient is $`1`$, so its reduction $`\bar g_k`$ over the residue field $`\kappa`$ of $`R`$ is nonzero.

The field $`\kappa`$ is algebraically closed. Indeed, lift any monic polynomial of positive degree over $`\kappa`$ to a monic polynomial over $`R`$. It has a root in $`K`$, and this root lies in $`R`$ because $`R`$ is integrally closed in $`K`$. Reducing the root gives a root of the original polynomial. Thus $`\kappa`$ is infinite. The product $`\prod_{k\in I}\bar g_k`$ is a nonzero polynomial over $`\kappa`$, so it is nonzero at some point of $`\kappa^I`$. Lift that point coordinatewise to $`d\in R^I`$. For every $`k`$, the reduction of $`g_k(d)`$ is nonzero, so $`g_k(d)`$ is a unit of $`R`$ and has norm $`1`$. Hence $`\|f_k(d)\|=\|c_k\|`$ for every $`k`$ at this same tuple. Thus, setting $`s_k=f_k(d)`$, we obtain

```math
\|s_k\|\ge\|\iota(\lambda_{kk})m\|\ge\exp(-\gamma)
\qquad(k\in I).
```

Write $`x_b=\sum_{k\in I}P_{bk}\omega_k`$ with $`P_{bk}\in\mathbb C`$. For $`i,b\in I`$, put $`w_{ib}=\sum_{k\in I}P_{bk}\lambda_{ik}\omega_k`$. This vector belongs to $`Z`$, and linearity gives

```math
j(w_{ib})=\sum_{k\in I}P_{bk}G_i(\omega_k)=G_i(x_b).
```

The third operator condition therefore gives $`m\,\iota(\eta_a(w_{ib}))\in R`$ for every $`a,i,b\in I`$.

Define matrices over $`K`$ by $`U_{ak}=\iota(\eta_a(\omega_k))`$, $`Q_{kb}=\iota(P_{bk})`$, and $`M=U\mathrm{diag}(s_k)Q`$. Expanding $`s_k`$ and interchanging the finite sums gives

```math
M_{ab}=\sum_{k\in I}\iota(\eta_a(\omega_k))s_k\iota(P_{bk})
=\sum_{i\in I}d_i\,m\,\iota(\eta_a(w_{ib})).
```

Both $`d_i`$ and $`m\,\iota(\eta_a(w_{ib}))`$ lie in $`R`$. Since $`R`$ is a subring, every entry of $`M`$ lies in $`R`$, and the determinant of a matrix with entries in a subring lies in that subring, so $`\det M\in R`$. Hence $`\|\det M\|\le 1`$.

By the coordinate expansion of $`x_b`$ and the linearity of $`\eta_a`$, the $`(a,b)`$ entry of $`UQ`$ is $`\iota(\eta_a(x_b))`$. A ring homomorphism commutes with the determinant by the Leibniz formula. Multiplicativity of determinants and of the norm now gives

```math
\|\det M\|
=\bigl\|\iota\bigl(\det(\eta_a(x_b))_{a,b\in I}\bigr)\bigr\|\prod_{k\in I}\|s_k\|.
```

The product on the right is at least $`\exp(-r\gamma)>0`$. Combining this lower bound with $`\|\det M\|\le 1`$ gives the claimed bound $`\exp(r\gamma)`$.




## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L111-L127)

```lean
/-- Let A span Z, of finite dimension, x_b ∈ Z. Suppose each nonzero p ∈ A has a map G, a multiple
of j on each v ∈ A, whose scalars ι⁻¹(l) at p have ‖lm‖ ≥ e^{−γ}, and ‖m·ιη_a(w)‖ ≤ 1 if w ∈ Z,
jw = Gx_b. Then ‖ι det η_a(x_b)‖ ≤ e^{γ dim Z}. -/
lemma norm_gram_det_le_of_operators {V W : Type} [AddCommGroup V] [Module ℂ V] [AddCommGroup W]
  [Module ℂ W] {A Z} (hZ : span ℂ A = Z) [Module.Finite ℂ Z] (j : V →ₗ[ℂ] W) (η : Fin (finrank ℂ
  Z) → Dual ℂ V) {x : _ → V} (hx : ∀ b, x b ∈ Z) {γ} m (h : ∀ p ∈ A, p ≠ 0 → ∃ G : V →ₗ[ℂ] W, (∀ v ∈
  A, ∃ l : ℂ, G v = l • j v) ∧ (∀ l, G p = l • j p → exp (-γ) ≤ ‖ιℓ l * m‖) ∧ ∀ a b, ∀ w ∈ Z, j w =
  G (x b) → ‖m * ιℓ (η a w)‖ ≤ 1) : ‖ιℓ (of fun a b ↦ η a (x b)).det‖ ≤ exp (finrank ℂ Z * γ) := by
  subst Z; let ⟨ω, hω, e, i⟩ := exists_fun_fin_finrank_span_eq ℂ A
  choose G l hl h using (h _ (hω _) <| i.ne_zero ·); choose l hG using (l · _ <| hω ·)
  let ⟨d, hd⟩ := exists_val_coeff_le_val_eval NormedField.valuation (∑ p, (ιℓ ∘ l p) · • C m * X p)
  have hd k := by simpa [coeff_sum, ← norm_mul] using NNReal.coe_mono (hd k (.single k 1))
  choose P hP using by simpa [← e, mem_span_range_iff_exists_fun] using hx
  have t : ‖_‖ ≤ 1 := IsIntMatrix.det_mem (M := of (ιℓ ∘ η · ∘ ω) * diagonal
    (fun k ↦ ∑ p, ιℓ (l p k) * (m * d p)) * (of P)ᵀ.map ιℓ) fun a b ↦ by
    convert Subring.sum_mem _ (t := univ) fun p _ ↦ mul_mem (d p).2 (h p a b
      (∑ k, P b k • l p k • ω k) (sum_mem (by bound)) (by simp [← hP, hG]))
    simpa [mul_apply, diagonal, mul_sum, sum_mul] using sum_comm.trans (by ac_rfl)
  grw [det_mul_right_comm, det_mul, det_diagonal, norm_mul, norm_prod, ← hd, ← hl _ _ (hG ..)] at t
  simpa [det_apply', ← hP, mul_apply, exp_neg, exp_nat_mul, field, mul_comm (P ..)] using t
```
