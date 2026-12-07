---
type: lemma
title: "The product kernel $e_{l,s}$ is a cusp kernel of order B"
status: draft
source:
  kind: note
depends_on: [grh_norm_ds_coeff_le_pow, grh_gap_integrable_norm_pow_smul_ds_kernel, grh_ds_coeff_inv, grh_ds_coeff_one, grh_formal_degree_pos, grh_ds_coeff_schur_orthogonality, grh_exists_smear_ds_coeff_smooth_eq, grh_compact_dual_haar_measure]
uses_definitions: [grh_to_hc_param, grh_is_cusp_kernel, grh_type_kernel, grh_bump_product, grh_haar_u, grh_hc_param_has_gap, grh_ds_coeff, grh_ds_kernel, grh_has_large_gap, grh_ds_coeff_smooth, grh_ds_generator, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isCuspKernel_typeKernel"
  module: "Lib.Adelic.CuspForms.RealConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/RealConvolution.lean"
  lines: "84-92"
  statement_hash: "d5b8e0d88470"
  proof_hash: "92bbf40e7618"
---

## Statement

Let $`E`$ be a CM number field with a CM type, $`n`$ a nonempty finite index set, $`s\colon n\to\{\pm1\}`$, and $`B\in\mathbb N`$. Let $`W=V_E^\infty`$ be the finite set of infinite places of $`E`$. Let $`K=U(J)`$ with $`J=\mathrm{diag}(s)`$ carry the fixed measure $`\mu=\mu_J`$, the [Cayley-chart measure](../definitions/grh_haar_u.md) (the compact-dual Haar measure, a Haar measure), and let $`G_\infty=\prod_{w\in W}K`$ carry the product measure with coordinatewise group law. Let $`l\colon W\to(n\to\mathbb Z)`$ and $`h=500|n|^3+B`$. Assume that for each $`w`$, $`l_w`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$: $`l_w`$ is injective, $`l_w(i)+|n|-1`$ is even for all $`i`$, and $`|l_w(i)-l_w(j)|\ge 2h`$ whenever $`s_i\ne s_j`$ (vacuous if all signs agree). Put $`\lambda_w=l_w/2`$. Let $`\psi_w=\psi_{\lambda_w}`$ be the [normalised Flensted–Jensen function](../definitions/grh_ds_coeff.md) on $`K`$, let $`\deg_w=\bigl(\int_K\|\psi_w\|^2\,d\mu\bigr)^{-1}`$, and let $`e_w=e_{\lambda_w}=\deg_w\cdot\overline{\psi_w}`$ be the [discrete-series kernel](../definitions/grh_ds_kernel.md); $`\deg_w`$ is computed with the same $`\mu`$ used below. Let
```math
e_{l,s}(x)=\prod_{w\in W}e_w(x_w)
```
be the [type kernel](../definitions/grh_type_kernel.md). Then $`e_{l,s}`$ is a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$ on $`G_\infty`$:

- (a) $`e_{l,s}`$ is continuous and integrable, $`e_{l,s}(x^{-1})=\overline{e_{l,s}(x)}`$ for all $`x`$, $`e_{l,s}(1)\ne0`$, and $`\int e_{l,s}(z)\,e_{l,s}((zx)^{-1}y)\,dz=e_{l,s}(x^{-1})\,e_{l,s}(y)/e_{l,s}(1)`$ for all $`x,y`$;
- (b) $`x\mapsto\|e_{l,s}(x)\|\bigl(\prod_w\|x_w\|\bigr)^{B+1}`$ is integrable;
- (c) there is a continuous compactly supported $`\alpha\colon G_\infty\to\mathbb C`$ with $`\int\alpha(x)\,e_{l,s}(x^{-1}y)\,dx=e_{l,s}(y)`$ for all $`y`$;
- (d) there is $`C`$ with $`\|e_{l,s}(x)\|\bigl(\prod_w\|x_w\|\bigr)^B\le C`$ for all $`x`$.

Here $`\|x_w\|`$ is the operator norm.

## Proof

Single-place facts, each applied to $`l_w`$ with $`A=B`$ (having a [large gap relative](../definitions/grh_has_large_gap.md) to $`B`$ means having gap $`h`$), all with respect to $`\mu`$:

- (I) $`e_w`$ is an idempotent kernel on $`K`$: it is continuous and integrable, $`e_w(g^{-1})=\overline{e_w(g)}`$, $`e_w(1)\ne0`$, and $`\int e_w(z)\,e_w((zx)^{-1}y)\,d\mu(z)=e_w(x^{-1})\,e_w(y)/e_w(1)`$.
- (II) $`g\mapsto e_w(g)\|g\|^C`$ is integrable for every natural $`C\le B+1`$.
- (III) There is a smooth compactly supported $`\alpha_w`$ on $`K`$ with $`\int\alpha_w(x^{-1})\,e_w(x^{-1}g)\,d\mu(x)=e_w(g)`$ for all $`g`$.
- (IV) For every $`c\in\mathbb N`$ with $`c\le h`$ and every $`g\in K`$, $`\|\psi_w(g)\|\le(2/\|g\|)^c`$.

Here (II) is [the integrability of the discrete-series kernel against powers of the operator norm](grh_gap_integrable_norm_pow_smul_ds_kernel.md) (since $`n`$ is nonempty and $`l_w`$ has a [large gap relative](../definitions/grh_has_large_gap.md) to $`B`$), and (IV) is [the operator-norm decay of the normalized Flensted–Jensen coefficient](grh_norm_ds_coeff_le_pow.md) (since $`n`$ is nonempty and $`l_w`$ has gap $`h`$).

For (I), each of the five properties of $`e_w=\deg_w\cdot\overline{\psi_w}`$ follows from existing results:

- *Continuity:* by definition of the [smooth restriction of the Flensted–Jensen coefficient](../definitions/grh_ds_coeff_smooth.md), $`\psi_w`$ is the restriction to $`K=U(J)`$ of a globally real-$`C^\infty`$ function on $`\mathrm{Mat}_{n\times n}(\mathbb C)`$, so $`\psi_w`$ is continuous on $`K`$ and hence so is $`e_w`$.
- *Integrability:* applying (II) with exponent $`C=0\le B+1`$ gives integrability of $`g\mapsto e_w(g)\,\|g\|^0=e_w(g)`$.
- *Inversion symmetry:* since $`l_w`$ has gap $`h`$, [inversion conjugates the Flensted–Jensen coefficient](grh_ds_coeff_inv.md), giving $`\psi_w(g^{-1})=\overline{\psi_w(g)}`$ for all $`g\in K`$. Since $`\deg_w\in\mathbb R`$, it follows that $`e_w(g^{-1})=\deg_w\overline{\psi_w(g^{-1})}=\deg_w\psi_w(g)=\overline{e_w(g)}`$.
- *Nonvanishing at the identity:* [the Flensted–Jensen coefficient takes the value one at the identity](grh_ds_coeff_one.md) gives $`\psi_w(1)=1`$, so $`e_w(1)=\deg_w`$. Since $`n`$ is nonempty and $`l_w`$ has a large gap relative to $`B`$, [positivity of the formal degree for a large-gap parameter](grh_formal_degree_pos.md) gives $`\deg_w>0`$, so $`e_w(1)\ne0`$.
- *Convolution identity:* since $`n`$ is nonempty and $`l_w`$ has a large gap relative to $`B`$, [Schur orthogonality for the discrete-series coefficient](grh_ds_coeff_schur_orthogonality.md) applied at $`(y^{-1},x)`$ gives

```math
\deg_w\int_K \psi_w(y^{-1}zx)\,\overline{\psi_w(z)}\,d\mu(z)=\psi_w(y^{-1})\,\psi_w(x).
```

Using $`((zx)^{-1}y)^{-1}=y^{-1}zx`$ and [inversion conjugates the Flensted–Jensen coefficient](grh_ds_coeff_inv.md), we have $`\psi_w(y^{-1}zx)=\overline{\psi_w((zx)^{-1}y)}`$, $`\psi_w(y^{-1})=\overline{\psi_w(y)}`$, and $`\psi_w(x)=\overline{\psi_w(x^{-1})}`$. Multiplying both sides by $`\deg_w`$ (which enters the Bochner integral by linearity) and substituting $`\deg_w\overline{\psi_w(x^{-1})}=e_w(x^{-1})`$ and $`\overline{\psi_w(y)}=e_w(y)/\deg_w=e_w(y)/e_w(1)`$ (valid since $`e_w(1)=\deg_w\ne0`$) yields

```math
\int_K e_w(z)\,e_w((zx)^{-1}y)\,d\mu(z)=\frac{e_w(x^{-1})\,e_w(y)}{e_w(1)}.
```

The normalisation of $`\mu`$ matters for this rank-one convolution identity in (I): $`\deg_w`$ and the convolution integral must use the same $`\mu`$. For any $`c>0`$, replacing $`\mu`$ by $`c\mu`$ in both rescales $`e_w`$ by $`1/c`$ and scales both sides of the convolution identity in (I) by $`1/c`$, preserving it, whereas mixing two normalisations would break it. Here they agree by definition.

For (III), since $`n`$ is nonempty and $`l_w`$ has a large gap relative to $`B`$, apply [every vector of the coefficient module is a smear of the coefficient](grh_exists_smear_ds_coeff_smooth_eq.md) to the [generating element](../definitions/grh_ds_generator.md) $`\psi_w\in\mathcal U(\mathfrak g)\psi_w`$ (given on $`K`$ by its [smooth restriction](../definitions/grh_ds_coeff_smooth.md)). This gives a smooth compactly supported function $`\alpha_w\colon K\to\mathbb C`$—meaning that $`\alpha_w`$ is the restriction to $`K`$ of a globally real-$`C^\infty`$ function on $`\mathrm{Mat}_{n\times n}(\mathbb C)`$ and that the restriction $`\alpha_w`$ itself has compact topological support in $`K`$—satisfying

```math
\int_K \alpha_w(x^{-1})\,\psi_w(ux)\,d\mu(x)=\psi_w(u)
```

for all $`u\in K`$. Evaluating at $`u=g^{-1}`$ gives $`\int_K \alpha_w(x^{-1})\,\psi_w(g^{-1}x)\,d\mu(x)=\psi_w(g^{-1})`$. By [inversion conjugates the Flensted–Jensen coefficient](grh_ds_coeff_inv.md) and $`(g^{-1}x)^{-1}=x^{-1}g`$, we have $`\psi_w(g^{-1}x)=\overline{\psi_w(x^{-1}g)}`$ and $`\psi_w(g^{-1})=\overline{\psi_w(g)}`$. Substituting these two identities into the integral (with the same unconjugated $`\alpha_w`$) and multiplying both sides by $`\deg_w`$ (which enters the Bochner integral by linearity) gives, since $`e_w=\deg_w\cdot\overline{\psi_w}`$,

```math
\int_K \alpha_w(x^{-1})\,e_w(x^{-1}g)\,d\mu(x)=e_w(g)
```

for all $`g\in K`$.

Product reduction: $`W`$ is finite, group operations are coordinatewise, and the volume is the product measure. So for functions $`f_w`$ on $`K`$,
```math
\int_{G_\infty}\prod_w f_w(x_w)\,dx=\prod_w\int_K f_w\,d\mu
```
(Fubini–Tonelli on a finite product of $`\sigma`$-finite spaces—since $`J=\mathrm{diag}(s)`$ satisfies $`J^*=J`$ and $`J^2=I`$, $`\mu`$ is $`\sigma`$-finite by part 6 of [Cayley-chart facts for the compact-dual Haar measure](grh_compact_dual_haar_measure.md)—with item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md) for non-integrable factors), and a finite product of integrable functions of distinct coordinates is integrable.

(a) Continuity: each $`e_w`$ is continuous and coordinate projections are continuous. Integrability: $`e_{l,s}`$ is a product of integrable functions of distinct coordinates, by (I). Symmetry: $`e_{l,s}(x^{-1})=\prod_w e_w(x_w^{-1})=\prod_w\overline{e_w(x_w)}=\overline{e_{l,s}(x)}`$. Nonvanishing: $`e_{l,s}(1)=\prod_w e_w(1)`$, and each factor is nonzero ($`W`$ is nonempty anyway). Convolution: the integrand $`z\mapsto e_{l,s}(z)\,e_{l,s}((zx)^{-1}y)`$ equals $`\prod_w e_w(z_w)\,e_w((z_wx_w)^{-1}y_w)`$, so its integral is
```math
\prod_w\int_K e_w(z)\,e_w((zx_w)^{-1}y_w)\,d\mu(z)=\prod_w\frac{e_w(x_w^{-1})\,e_w(y_w)}{e_w(1)}
```
by (I), which equals $`e_{l,s}(x^{-1})\,e_{l,s}(y)/e_{l,s}(1)`$ after regrouping the finite product.

(b) $`\|e_{l,s}(x)\|\bigl(\prod_w\|x_w\|\bigr)^{B+1}=\prod_w\|e_w(x_w)\|\,\|x_w\|^{B+1}`$ by multiplicativity of the norm and of powers. Each factor is the norm of the integrand in (II) with $`C=B+1\le A+1`$, hence integrable. The product over distinct coordinates is integrable.

(c) Put $`\alpha=\check\alpha`$, the [product of inverted bump functions](../definitions/grh_bump_product.md), $`\check\alpha(x)=\prod_w\alpha_w(x_w^{-1})`$. It is continuous since each $`\alpha_w`$ is smooth and inversion is continuous. It vanishes outside $`\prod_w(\mathrm{supp}\alpha_w)^{-1}`$, a compact set (a finite product of compact sets), so $`\check\alpha\in C_c(G_\infty,\mathbb C)`$. Then $`\check\alpha(x)\,e_{l,s}(x^{-1}y)=\prod_w\alpha_w(x_w^{-1})\,e_w(x_w^{-1}y_w)`$, so
```math
\int_{G_\infty}\check\alpha(x)\,e_{l,s}(x^{-1}y)\,dx=\prod_w\int_K\alpha_w(x^{-1})\,e_w(x^{-1}y_w)\,d\mu(x)=\prod_w e_w(y_w)=e_{l,s}(y)
```
by (III).

(d) Fix $`w`$ and $`g\in K`$; $`\|g\|>0`$ since $`g`$ is invertible. Since $`B\le h`$, (IV) with $`c=B`$ gives $`\|\psi_w(g)\|\le(2/\|g\|)^B`$. As $`e_w=\deg_w\cdot\overline{\psi_w}`$ with $`\deg_w\ge0`$ real, $`\|e_w(g)\|\,\|g\|^B\le\deg_w2^B`$. All factors are nonnegative, so
```math
\|e_{l,s}(x)\|\Bigl(\prod_w\|x_w\|\Bigr)^B=\prod_w\|e_w(x_w)\|\,\|x_w\|^B\le\prod_w\deg_w2^B=:C,
```
independent of $`x`$.

Combining (a)–(d) shows that $`e_{l,s}`$ is a cusp kernel of order $`B`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/RealConvolution.lean#L84-L92)

```lean
/-- For n nonempty, if every l_w = 2λ_w is a Harish-Chandra parameter whose entries λ_i, λ_j of
different signs s are at least 500|n|³ + B apart, then the product kernel `typeKernel` l s is a
cusp kernel of order B. -/
lemma isCuspKernel_typeKernel [Nonempty n] {l B} (h : ∀ w, (toHCParam s (l w)).HasLargeGap B) :
  IsCuspKernel B (typeKernel (E := E) l s) :=
  ⟨by use by fun_prop, .fintype_prod (h · |>.isIdempotentKernel_dsKernel.2) <;> simp [← (h
  _).isIdempotentKernel_dsKernel.3, (h _).isIdempotentKernel_dsKernel.4,
  prod_eq_zero_iff, ← prod_div_distrib, ← (h _).isIdempotentKernel_dsKernel.5],
  .congr (.norm (.fintype_prod (h · |>.integrable_norm_pow_smul_dsKernel
  B.succ))) (by simp), ⟨bumpProduct (h · |>.exists_bump_conv_dsKernel.choose),
  fun y ↦ by simp [← (h _).exists_bump_conv_dsKernel.choose_spec (y _), bumpProduct]⟩,
  _, by simp_intro g [dsKernel]; grw [norm_dsCoeff_le_pow (h _) (c := B)] <;> simp [field, div_pow]⟩
```
