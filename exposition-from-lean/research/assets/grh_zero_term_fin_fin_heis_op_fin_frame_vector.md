---
type: lemma
title: "The finite zero term intertwines Heisenberg operators along the splitting"
status: draft
source:
  kind: note
depends_on: [grh_star_dot_fin_frame_vector, grh_rho_integrated, grh_mul_vec_fin_vec, grh_zero_term_rho_k_adelic, grh_zero_term_apply, grh_u3f1_apply, grh_data_ext]
uses_definitions: [grh_zero_term_fin, grh_fin_heis_op, grh_weil_data, grh_space_2, grh_splitting, grh_k_adelic, grh_i_adelic, grh_fin_vec_2, grh_splitting_zero_term, grh_integrated, grh_real_weil, grh_fin_frame_vector, grh_frame_at, grh_heis_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zeroTermFin_finHeisOp_finFrameVector"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "39-41"
  statement_hash: "47dbd81f7734"
  proof_hash: "863718c1cc14"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`s_0:n_0\to\{\pm1\}`$, and let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$. Fix a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_p(V,V_0)`$. Write $`\tilde\ell,\tilde k,\tilde\iota`$ for its adelic matrices in standard coordinates: the isotropic frame $`l`$, the [isotropic frame](../definitions/grh_k_adelic.md) $`k`$, and the [splitting embedding](../definitions/grh_i_adelic.md). Use a subscript $`f`$ for their finite components.

For $`U=V`$ or $`V_0`$, write $`\mathcal S(U)`$ for its adelic Heisenberg model and $`\varrho_U`$ for its adelic Heisenberg action. For a finite adelic vector $`x`$ indexed by the coordinates of $`U`$, set $`\lambda_f(x)=(0,\alpha x)`$ in the corresponding adelic vector space, the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), where $`\alpha`$ is the finite idele in the Weil data. The [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f(x)`$ of $`U`$ is $`H_U(x)=\mathrm{sc}(x)\varrho_U(\lambda_f(x))`$, where

```math
\mathrm{sc}(x)=\psi_f\!\left(\frac{c_0j\alpha\overline\alpha}{2}\,x^*x\right),\qquad c_0=\frac{1-j^{-1}}{2}.
```

Here $`x^*x`$ is the conjugate dot product over $`\mathbb A_{E,f}`$ and $`\psi_f`$ is the standard finite adelic additive character. Write $`Z_D`$ for the [zero term along the splitting](../definitions/grh_splitting_zero_term.md) and $`I_v=I_V(v)`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md). In the [finite zero-term map](../definitions/grh_zero_term_fin.md) $`Z^{\mathrm{fin}}_D`$, the Fock vector $`v`$ is obtained by applying the [Fock-model Weil representation](../definitions/grh_real_weil.md) to the Gaussian vacuum at the block diagonal matrix of the archimedean components of the adapted element for $`t=1`$ fixed in its definition. Thus $`Z^{\mathrm{fin}}_D=Z_D\circ I_v`$.

For every $`b\in\mathbb A_{E,f}^p`$, let $`z\in\mathbb A_{E,f}^n`$ and $`w\in\mathbb A_{E,f}^{n_0}`$. If

```math
z=\mathrm{fr}_{D,f}(1,1)(0,w,b)=\tilde k_f b+\tilde\iota_f w,
```

where $`\mathrm{fr}_{D,f}`$ is the [finite frame vector](../definitions/grh_fin_frame_vector.md) and its first two arguments are the identities of $`G(E,s)`$ and $`\mathrm{GL}_p(\mathbb A_E)`$, respectively, then for every $`f\in\mathcal S(V)`$,

```math
Z^{\mathrm{fin}}_D\bigl(H_V(z)f\bigr)=H_{V_0}(w)\bigl(Z^{\mathrm{fin}}_Df\bigr).
```

## Proof

Since the matrix of the adelic unitary identity is the identity matrix, the definition of the [adelic frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D`$ shows that the frame matrix at the two identities has column blocks $`[\tilde\ell\ \tilde k\ \tilde\iota]`$. Taking the finite component and multiplying by the block vector $`(0,b,w)`$ gives $`z=\tilde k_f b+\tilde\iota_f w`$. Applying the [Hermitian pairing of finite adelic frame vectors](grh_star_dot_fin_frame_vector.md) to this frame vector paired with itself gives

```math
z^*z=0^*b+b^*0+w^*w=w^*w.
```

The definition of the semicharacter therefore gives $`\mathrm{sc}(z)=\mathrm{sc}(w)`$.

Put $`y=\lambda_f(z)`$. The map $`\lambda_f`$ is additive by its coordinate formula. By [adelic matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md), multiplication of an embedded vector by an adelic matrix equals the embedding of the product with the finite component of that matrix. Consequently $`y=\tilde k\lambda_f(b)+\tilde\iota\lambda_f(w)`$. Write $`\tilde\ell^{\vee},\tilde k^{\vee},\tilde\iota^{\vee}`$ for the $`l`$-coordinate, the $`k`$-coordinate, and the complement coordinate of the adelic splitting. The coordinate identities of the splitting give $`\tilde\ell^{\vee}\tilde k=\tilde\ell^{\vee}\tilde\iota=0`$, $`\tilde k^{\vee}\tilde k=1`$, $`\tilde k^{\vee}\tilde\iota=0`$, $`\tilde\iota^{\vee}\tilde k=0`$, and $`\tilde\iota^{\vee}\tilde\iota=1`$. Hence $`\tilde\ell^{\vee} y=0`$, $`\tilde k^{\vee} y=\lambda_f(b)`$, and $`\tilde\iota^{\vee} y=\lambda_f(w)`$.

Put $`d=\lambda_f(b)`$ and $`u=\lambda_f(w)`$. We verify the mixed-model law at parameter zero, where the mixed term is $`Z_D`$ since $`\varrho_V(\tilde\ell 0)`$ is the identity. The splitting gives $`\tilde k d\perp\tilde\iota u`$, so their bicharacter is $`1`$. As $`y=\tilde k d+\tilde\iota u`$, the [Heisenberg multiplication law](../definitions/grh_heis_rep.md) gives $`\varrho_V(y)=\varrho_V(\tilde k d)\varrho_V(\tilde\iota u)`$. For any $`F\in\mathcal S(V)`$, apply [invariance of the zero term along the isotropic frame](grh_zero_term_rho_k_adelic.md) to $`d\in\mathbb A_E^p`$ and the vector $`\varrho_V(\tilde\iota u)F`$. This gives $`Z_D(\varrho_V(y)F)=Z_D(\varrho_V(\tilde\iota u)F)`$.

For the complement translation, take any $`t\in\mathbb A_E^{n_0}`$. The [zero-term evaluation formula](grh_zero_term_apply.md) averages the raw-theta evaluations of $`\varrho_V(\tilde\iota u)F`$ at $`a=\tilde\iota t+\tilde k r`$, with $`r`$ representing a class in $`\mathbb A_E^p/E^p`$. By the [pointwise Heisenberg action](grh_u3f1_apply.md), the integrand is $`\beta_V(a,\tilde\iota u)F(a+\tilde\iota u)`$. Since $`\tilde k`$ is orthogonal to $`\tilde\iota`$ and $`\tilde\iota`$ preserves the form, the phase is $`\beta_{V_0}(t,u)`$ for every $`r`$. The average is therefore $`\beta_{V_0}(t,u)(Z_DF)(t+u)`$, which is the evaluation of $`\varrho_{V_0}(u)(Z_DF)`$ at $`t`$ by the same pointwise formula for $`V_0`$. These evaluations agree for every $`t`$, so [extensionality by theta evaluation](grh_data_ext.md) gives the identity in $`\mathcal S(V_0)`$. Thus

```math
Z_D\bigl(\varrho_V(y)F\bigr)=\varrho_{V_0}(\lambda_f(w))\bigl(Z_D F\bigr).
```

The archimedean component of $`y`$ is zero in every coordinate, so since [finite adelic Heisenberg operators commute with the integrated archimedean action](grh_rho_integrated.md), $`I_v(\varrho_V(y)f)=\varrho_V(y)(I_v f)`$. By the complex linearity of $`I_v`$ and $`Z_D`$, the preceding identity with $`F=I_v f`$, and the equality of the semicharacters,

```math
\begin{aligned}
Z^{\mathrm{fin}}_D\bigl(H_V(z)f\bigr)
&=\mathrm{sc}(z) Z_D\bigl(I_v(\varrho_V(y)f)\bigr)\\
&=\mathrm{sc}(z) Z_D\bigl(\varrho_V(y)(I_v f)\bigr)\\
&=\mathrm{sc}(w)\varrho_{V_0}(\lambda_f(w))\bigl(Z_D(I_v f)\bigr)\\
&=H_{V_0}(w)\bigl(Z^{\mathrm{fin}}_Df\bigr).
\end{aligned}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L39-L41)

```lean
lemma zeroTermFin_finHeisOp_finFrameVector b {z w} (h : z = D.finFrameVector 1 1 0 w b) f :
    zeroTermFin D (V.finHeisOp z f) = V₀.finHeisOp w (zeroTermFin D f) :=
  h ▸ by simp [finHeisOp, ↓Splitting.star_dot_finFrameVector, ← rho_integrated]
```
