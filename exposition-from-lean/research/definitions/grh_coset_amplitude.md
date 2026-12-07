---
type: definition
title: "Coset amplitude over ordered unipotent pairs"
status: draft
depends_on: [grh_side_2, grh_term_position, grh_terms_over, grh_amplitude, grh_bessel_index, grh_filling_classes, grh_g_res, grh_rat_to_fin, grh_rat_to_inf, grh_class_cutoff, grh_bessel_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.cosetAmplitude"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "32-34"
  statement_hash: "acdfe00ea0b6"
  proof_hash: "287934d07dd3"
uses_definitions: [grh_is_integral_off]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$, with level $`N`$, let $`T`$ be a finite set of finite places of $`E`$, and fix a [Bessel side](grh_side_2.md) $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$.

Write $`G(E)`$ for the unitary group over $`E`$ of the form with $`\varrho`$ hyperbolic planes and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$. Its matrix index set is $`I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$, the [Bessel index set](grh_bessel_index.md), with each copy of $`\{0,\dots,\varrho-1\}`$ indexed from $`0`$ to $`\varrho-1`$. Let $`U(E)`$ be the subgroup of $`G(E)`$ that is block upper unitriangular for the levels $`j`$, $`\varrho`$, and $`2\varrho-j`$ on the first, middle, and last blocks, respectively. Entries whose row level exceeds their column level are zero, and each diagonal level block is the identity.

Take, in order, $`c\in \mathcal C_S`$, $`s\in \mathsf G_S`$, $`c'\in \mathcal C_S`$, and $`\gamma\in G(E)`$. Here $`\mathcal C_S`$ is the [double-coset space](grh_filling_classes.md) of the finite adelic unitary group of the standard form on $`\kappa`$, with the image of the rational unitary group on the left and the column level of $`S`$ on the right. The [residue group](grh_g_res.md) $`\mathsf G_S`$ is the product of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w)`$ over $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$, the chosen places over the level prime $`g_i`$, where $`k_w`$ is the residue field at $`w`$.

For a class $`a`$, let $`h_a`$ be the image of its chosen representative in the full finite adelic unitary group in the lattice basis. For $`g\in G(E)`$ write $`g_f`$ for its [finite adelic image](grh_rat_to_fin.md) in the same group. Let $`K`$ be the subgroup consisting of matrices whose entries and inverse entries are integral at every finite place. Its map $`\mathrm{red}:K\to \mathsf G_S`$ reduces the matrix entries at the chosen places. For $`(u,u')\in U(E)\times U(E)`$ put $`g=u\gamma(u')^{-1}`$. Define $`P(u,u')`$ to hold exactly when both conditions hold.

- The matrix $`h_c^{-1}u_fh_c`$ and its inverse have integral entries at every finite place outside $`T`$.
- The matrix $`h_c^{-1}g_fh_{c'}`$ belongs to $`K`$ and its reduction is $`s`$.

Let $`B=\prod_{v\mid\infty}I_v`$, where $`I_v`$ is the index set of the local Bessel system $`S_v`$, so an element of $`B`$ chooses one Bessel coordinate index at each infinite place. We write $`A^{\mathrm{cos}}_{S,T,\sigma}(c,s,c',\gamma)`$ for the coset amplitude, the vector in $`\ell^2(B\times B;\mathbb C)`$ defined by

```math
A^{\mathrm{cos}}_{S,T,\sigma}(c,s,c',\gamma)
=\sum_{(u,u')\in U(E)\times U(E)}^{\!\prime}
\begin{cases}
A_{S,\sigma}\bigl(c,c',u\gamma(u')^{-1}\bigr),& P(u,u')\text{ holds},\\
0,&\text{otherwise}.
\end{cases}
```

The primed sum is the unordered sum, the limit of finite partial sums directed by inclusion when the family is summable, with value zero otherwise. Each qualifying ordered pair contributes its own summand, even when several pairs yield the same $`g`$.

The amplitude $`A_{S,\sigma}(c,c',g)`$ is the [Bessel amplitude](grh_amplitude.md), the vector-valued Bochner integral

```math
A_{S,\sigma}(c,c',g)=\int_{G_\infty}
\tau\!\left(\beta_c(y)\,\beta_{c'}(g_\infty^{-1}y)\right)
\,\Bigl((W_{S,\sigma})_i(y)\,\overline{(W_{S,\sigma})_j(g_\infty^{-1}y)}\Bigr)_{(i,j)\in B\times B}
\,d\mu(y).
```

Here $`G_\infty=\prod_{v\mid\infty}G_1`$, with $`G_1`$ the complex unitary group obtained by using $`-1`$ in place of $`-N`$ in the middle Gram matrix. The measure $`\mu`$ is the product measure used in the Bessel amplitude, $`g_\infty`$ is the tuple of [rescaled archimedean images](grh_rat_to_inf.md) of $`g`$, $`\beta_a`$ is the extended nonnegative real [cutoff](grh_class_cutoff.md) for the class $`a`$, and $`(W_{S,\sigma})_i`$ is coordinate $`i`$ of the [Bessel function](grh_bessel_fn.md) $`W_{S,\sigma}`$ on side $`\sigma`$. The map $`\tau:[0,\infty]\to\mathbb R`$ takes finite values to their corresponding real values and sends $`+\infty`$ to zero. If the vector integrand fails to be Bochner integrable, the entire integral is the zero vector.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L32-L34)

```lean
/-- The sum of the amplitudes of uγu'⁻¹ over rational u, u' in 𝖴 with uγu'⁻¹ a term over (c, s,
c') and h_c⁻¹uh_c integral off T. -/
noncomputable def cosetAmplitude [Side] c s c' γ := ∑' x : besselU .. × besselU ..,
  ite (S.IsIntegralOff T (S.termPosition c c x.1.1) ∧
  x.1.1 * γ * x.2.1⁻¹ ∈ S.termsOver c s c') (S.amplitude c c' (x.1.1 * γ * x.2.1⁻¹)) 0
```
