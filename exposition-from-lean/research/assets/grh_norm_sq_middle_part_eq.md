---
type: lemma
title: "Norm identity for the middle component of a transformed frame vector"
status: draft
source:
  kind: note
depends_on: [grh_frame_image_mul_vec, grh_frame_image_one_mul_vec, grh_frame_gram_eq_frame_image]
uses_definitions: [grh_frame_products, grh_shape_top, grh_frame_image, grh_e_star, grh_shape_z, grh_index_x0, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.norm_sq_middle_part_eq"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "215-223"
  statement_hash: "85ce4fb5f033"
  proof_hash: "043a508f1d65"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape with hyperbolic rank $`\varrho`$, finite index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Fix filling data $`S`$ for $`E`$ and $`\mathfrak s`$ and let $`N\in\mathbb N`$ be its prime. Let $`I=\{0,\dots,\varrho\}`$ with last index $`\mathrm{top}=\varrho`$. Let $`B=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$, with basis labels $`e_a`$ and $`e_a^*`$ in the first and last blocks and $`X_i`$ for $`i\in\kappa`$ in the middle block. In $`E^B`$, use the Hermitian form $`H(u,w)=u^*Jw`$ with identity pairings between the $`e_a`$ and $`e_a^*`$ blocks, identity on the $`X_i`$ block, and $`H(z,z)=-N`$. All other pairings of basis vectors vanish. Write $`f=(e_0,\dots,e_{\varrho-1},z)`$ for the frame and use basis labels as subscripts for coordinates.

Let $`\gamma\in G_S(E)=\{g\in\mathrm{GL}_B(E):g^*Jg=J\}`$, $`y:I\to E`$, $`D\in E`$, and $`t:B\to E`$. Put $`Z(\gamma)_{j\ell}=H(f_j,\gamma f_\ell)`$. Suppose $`Z(\gamma)y=D\delta_{\mathrm{top}}`$, where $`\delta_{\mathrm{top}}`$ is the coordinate vector at the last index of $`I`$, and suppose $`t=\sum_{\ell\in I}y_\ell\gamma f_\ell`$. Then $`t_{e_a^*}=0`$ for every $`a\in\{0,\ldots,\varrho-1\}`$ and $`-Nt_z=D`$. Moreover, for every infinite place $`v`$ of $`E`$, with

```math
s_v=N\sum_{i\in\kappa}|\Phi_v(t_{X_i})|^2,
```

one has

```math
s_v=|\Phi_v(D)|^2-\bigl(N|\Phi_v(y_{\mathrm{top}})|\bigr)^2.
```

For each such $`v`$, if $`s_v\le 0`$, there exists $`x:I\to E`$ such that $`t=\sum_{\ell\in I}x_\ell f_\ell`$. Here $`N`$ is viewed in $`E`$ in the coordinate identity and in $`\mathbb R`$ in the norm identity and the definition of $`s_v`$.

## Proof

For every $`j\in I`$, linearity in the second argument gives

```math
H(f_j,t)=\sum_{\ell\in I}H(f_j,\gamma f_\ell)y_\ell=(Z(\gamma)y)_j.
```

This is the coordinate form of [the expression of the frame Gram matrix through frame images](grh_frame_gram_eq_frame_image.md). The Gram matrix gives $`H(e_a,t)=t_{e_a^*}`$ and $`H(z,t)=-Nt_z`$. The hypothesis on $`Z(\gamma)y`$ therefore yields both coordinate assertions.

Set $`w=\sum_{\ell\in I}y_\ell f_\ell`$. By [matrix–vector multiplication using the frame columns](grh_frame_image_mul_vec.md), $`t=\gamma w`$, so the preservation of the form by the unitary group gives $`H(t,t)=H(w,w)`$. The vector $`w`$ has only $`e_a`$ and $`z`$ coordinates, with $`w_z=y_{\mathrm{top}}`$. On the other side, the $`e_a^*`$ coordinates of $`t`$ have just been shown to vanish, so both hyperbolic cross terms in $`H(t,t)`$ vanish. Thus, writing a bar for the CM involution, we have

```math
\sum_{i\in\kappa}\overline{t_{X_i}}t_{X_i}-N\overline{t_z}t_z=-N\overline{y_{\mathrm{top}}}y_{\mathrm{top}}.
```

Fix an infinite place $`v`$. Apply $`\Phi_v`$ to this equality. The embedding fixes the image of $`N`$, and the compatibility of complex embeddings with CM conjugation identifies the image of the CM involution with complex conjugation. Using $`\overline{c}c=|c|^2`$ and viewing the resulting real quantities in $`\mathbb R`$ gives

```math
\sum_{i\in\kappa}|\Phi_v(t_{X_i})|^2=N|\Phi_v(t_z)|^2-N|\Phi_v(y_{\mathrm{top}})|^2.
```

Since $`D=-Nt_z`$, multiplicativity of complex modulus gives $`|\Phi_v(D)|^2=N^2|\Phi_v(t_z)|^2`$. Multiplying the preceding equality by $`N`$ proves the asserted formula for $`s_v`$.

If $`s_v\le 0`$, the nonnegativity of the squared moduli and the positivity of $`N`$, which is prime, force $`s_v=0`$. Dividing by $`N`$ shows that the finite sum of squared moduli is zero. Each summand is nonnegative, so every $`\Phi_v(t_{X_i})`$ is zero. Injectivity of $`\Phi_v`$ gives $`t_{X_i}=0`$ for all $`i\in\kappa`$. Now choose $`x_\ell`$ to be the coordinate of $`t`$ at the basis index of $`f_\ell`$. By [the action of the identity matrix restricted to the frame columns](grh_frame_image_one_mul_vec.md), $`\sum_{\ell\in I}x_\ell f_\ell`$ has exactly those frame coordinates and is zero at the $`X_i`$ and $`e_a^*`$ indices. It therefore equals $`t`$. Since $`v`$ was arbitrary, both assertions hold at every infinite place.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L215-L223)

```lean
/-- Let t = γf·y be orthogonal to e₁, …, e_ϱ, with h(z, t) = D. Then t has no e*-part,
z-coordinate −D/N, and X₀-part t₀ with N|t₀|_v² = |D|_v² − N²|y_z|_v² at each infinite v; if
this is ≤ 0 somewhere, t lies in the span of f. -/
lemma norm_sq_middle_part_eq {D t} (h : S.frameProducts γ *ᵥ y = Pi.single 𝔰.top D) (e :
  frameImage γ.1.1 *ᵥ y = t) : ((∀ a, t (eStar a) = 0) ∧ -(S.N * t 𝔰.z) = D) ∧
  ∀ v, let s := S.N * ∑ i, ‖Φ v (t (𝔰.indexX₀ i))‖ ^ 2
  s = ‖Φ v D‖ ^ 2 - (S.N * ‖Φ v (y 𝔰.top)‖) ^ 2 ∧ (s ≤ 0 → ∃ x, frameImage 1 *ᵥ x = t) := by
  have := (congr(Φ · $(frameImage_mulVec γ y ▸ U.form_mulVec_mulVec ..)))
  simp_all [↓e, ↓frameImage_one_mulVec, frameGram_eq_frameImage, middleGram, @eq_comm _ _ D,
    ← ofReal_inj]
  use fun _ ↦ ⟨by grind [conj_mul'], (⟨t ∘ 𝔰.besselFrame, by
    simpa [init, @eq_comm E] using ·.antisymm (by positivity)⟩)⟩
```
