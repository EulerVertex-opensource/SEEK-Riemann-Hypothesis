---
type: lemma
title: "Scaling of the frame Gram discriminant at an infinite place"
status: draft
source:
  kind: note
depends_on: [grh_map_term_disc_eq_norm, grh_det_submatrix_real_frame_gram_rat_to_inf]
uses_definitions: [grh_gram_disc_real, grh_real_frame_gram, grh_rat_to_inf, grh_shape_n, grh_frame_scale_sq, grh_term_disc, grh_frame_disc, grh_frame_products]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.gramDiscReal_realFrameGram_ratToInf"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "233-236"
  statement_hash: "051b766aa36a"
  proof_hash: "b11a25aa054a"
---

## Statement

Let $`\mathfrak s`$ be a shape of hyperbolic rank $`\rho`$, let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$, and let $`S`$ be a filling datum for $`E`$ and $`\mathfrak s`$. For every $`\gamma\in G_S(E)`$ and every infinite place $`v`$ of $`E`$, let $`y_v=(\gamma_\infty)_v`$ be the $`v`$-component of the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\gamma`$. Put $`Z_v=Z_{\mathfrak s}(y_v)`$, the [frame Gram matrix](../definitions/grh_real_frame_gram.md), that is, the complex matrix of pairings of the frame $`(e_1,\ldots,e_\rho,z)`$ with its translate by $`y_v`$ in the form with middle block $`\mathrm{diag}(I,-1)`$. Write $`D_j(M)`$ for the determinant of the leading $`j\times j`$ submatrix of $`M`$, with $`D_0(M)=1`$. For $`a\in\{0,\ldots,\rho\}`$, put $`s_a=\lambda_v(e_a)^2=\kappa_v^{2(\rho-a)}/N`$, the [squared frame scale](../definitions/grh_frame_scale_sq.md), where $`N`$ is the prime of $`S`$ and $`\kappa_v=\mathrm{Re}(g\,\Phi_v(\varpi)/(2\pi i))`$, with $`g`$ and $`\varpi`$ the level element and the generator of the different specified by $`S`$. Then

```math
|\det Z_v|^2-|D_\rho(Z_v)|^2
=\left(\prod_{a=0}^{\rho}s_a\right)^2
\left|\Phi_v\bigl(\mathfrak d_S(\gamma)\bigr)\right|.
```

Here the [term discriminant](../definitions/grh_term_disc.md) is $`\mathfrak d_S(\gamma)=d\bar d-N^2e\bar e\in E`$, where $`d=\det Z(\gamma)`$, $`e=D_\rho(Z(\gamma))`$, and the bars on $`d,e`$ denote the CM involution. The rational [frame product matrix](../definitions/grh_frame_products.md) $`Z(\gamma)`$ consists of the pairings of the same frame with its translate by $`\gamma`$ in the form with middle block $`\mathrm{diag}(I,-N)`$.

## Proof

Set $`P=\prod_{a=0}^{\rho}s_a`$ and $`Q=\prod_{a=0}^{\rho-1}s_a`$, with the empty product equal to $`1`$. Apply [the determinant scaling for frame Gram submatrices at an infinite place](grh_det_submatrix_real_frame_gram_rat_to_inf.md) first to the identity on $`\{0,\ldots,\rho\}`$ and then to the inclusion of its first $`\rho`$ indices. These two applications give

```math
\det Z_v=P\,\Phi_v(d),\qquad D_\rho(Z_v)=Q\,\Phi_v(e),
```

where the real factors $`P`$ and $`Q`$ are viewed in $`\mathbb C`$. The final index is $`a=\rho`$, so $`s_\rho=1/N`$. Since $`N`$ is prime, $`N\ne 0`$. Splitting off the final factor in $`P`$ yields $`Q=NP`$.

Since $`P`$ and $`Q`$ are real, complex conjugation fixes them. Also, the compatibility of complex embeddings with CM conjugation gives $`\overline{\Phi_v(x)}=\Phi_v(\bar x)`$ for every $`x\in E`$. Using the two determinant identities and the fact that $`\Phi_v`$ preserves multiplication, subtraction, and natural-number scalars, we obtain the following equality in $`\mathbb C`$ for the [frame discriminant](../definitions/grh_frame_disc.md) $`\mathfrak d_1(Z_v)`$ with parameter $`1`$.

```math
\begin{aligned}
\mathfrak d_1(Z_v)
&=P^2\Phi_v(d\bar d)-Q^2\Phi_v(e\bar e)\\
&=P^2\Phi_v(d\bar d-N^2e\bar e)\\
&=P^2\Phi_v\bigl(\mathfrak d_S(\gamma)\bigr).
\end{aligned}
```

By [the identification of the term discriminant with its complex absolute value](grh_map_term_disc_eq_norm.md), the embedded term discriminant equals the complex coercion of its absolute value. Taking real parts therefore gives $`P^2|\Phi_v(\mathfrak d_S(\gamma))|`$ on the right. On the left, the real part of $`\mathfrak d_1(Z_v)`$ is the [real Gram discriminant](../definitions/grh_gram_disc_real.md) of $`Z_v`$, which is $`|\det Z_v|^2-|D_\rho(Z_v)|^2`$, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L233-L236)

```lean
lemma gramDiscReal_realFrameGram_ratToInf : gramDiscReal (realFrameGram (S.ratToInf γ v)) = (∏ a :
  Fin 𝔰.n, S.frameScaleSq v a) ^ 2 * ‖Φ v (S.termDisc γ)‖ := congrArg _ (by simp [↓ofReal_mul,
  ↓← map_termDisc_eq_norm, leadingMinor, ↓det_submatrix_realFrameGram_ratToInf, frameScaleSq,
  prod_univ_add, pow_add, field] : frameDisc 1 ((realFrameGram _).submatrix id id) = ofReal _)
```
