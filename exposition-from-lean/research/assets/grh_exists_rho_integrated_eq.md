---
type: lemma
title: "Factorization of adelic Heisenberg translation on integrated vectors"
status: draft
source:
  kind: note
depends_on: [grh_rho_integrated_real_coord]
uses_definitions: [grh_space_u3f1, grh_integrated, grh_fin_heis_op, grh_fin_coord, grh_semichar, grh_real_heis_op, grh_real_coord, grh_fin_vec_2, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_rho_integrated_eq"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "53-55"
  statement_hash: "84a3b7e08be3"
  proof_hash: "f9b47d73a2bf"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau`$ and with fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_{E,f}`$ for its finite adele ring and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`b`$ such that $`b^*J_{\mathbb A}b`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite part. Here $`J_{\mathbb A}`$ is obtained by applying the adelic embedding to each entry of $`J`$.

Let $`\mathcal F`$ be the Fock vacuum model on $`\mathbb C^{V_E^\infty\times n}`$, with sign $`\varepsilon(\tau,i)=s(i)`$ at $`(\tau,i)`$, Gaussian $`\varphi^\circ_\infty(z)=\exp(-\lVert z\rVert^2/2)`$, and measure $`\pi^{-|V_E^\infty\times n|}`$ times Lebesgue measure. Let $`\mathcal S(V)`$ be the adelic vacuum model for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$, and the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$. In each model the vectors are integrable complex-valued functions satisfying the vacuum reproducing identity at every point, with the $`L^1`$ norm. Write $`\varrho_V(y)`$ for the adelic Heisenberg operator and $`I_V(v)f`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), the integral of the archimedean Heisenberg action on $`f`$ against $`v`$ in Fock coordinates. For $`a\in\mathbb A_{E,f}^{n}`$, put $`T_V(a)=\mathrm{sc}(a)\,\varrho_V(((0,\alpha a_i))_{i\in n})`$, where $`\alpha`$ is the finite idele of the Weil data and $`\mathrm{sc}`$ is the [semicharacter](../definitions/grh_semichar.md).

For every $`y\in\mathbb A_E^{n}`$ and every $`v\in\mathcal F`$, there exists $`w\in\mathcal F`$ such that for every $`f\in\mathcal S(V)`$,

```math
\varrho_V(y)\,I_V(v)f=I_V(w)\bigl(T_V(c_f(y))f\bigr),
```

where $`c_f(y)_i=\alpha^{-1}y_{i,f}`$ are the [finite coordinates](../definitions/grh_fin_coord.md) of $`y`$ and $`y_{i,f}`$ is the finite part of $`y_i`$.

## Proof

Fix $`y`$ and $`v`$. Put $`a=c_f(y)`$, $`y_f^0=((0,y_{i,f}))_{i\in n}`$, and $`\sigma=\mathrm{sc}(a)`$. By the nonvanishing of the standard lattice semicharacter, $`\sigma\ne0`$. Let $`r=c_\infty(y)`$ be the [archimedean Fock coordinates](../definitions/grh_real_coord.md) of $`y`$, the vector with entries $`r_{\tau,i}=\sqrt{2\pi\mathrm{Im}\Phi_\tau(j)}\,y_{i,\tau}`$, where $`j`$ is from the Weil data and $`y_{i,\tau}`$ is the infinite component of $`y_i`$ at $`\tau`$. Set $`u=\varrho_\varepsilon(r)v`$ and $`w=\sigma^{-1}u`$, where $`\varrho_\varepsilon`$ is the [Heisenberg translation operator on Fock space](../definitions/grh_real_heis_op.md). The operator $`\varrho_\varepsilon(r)`$ maps $`\mathcal F`$ into itself, and $`\mathcal F`$ is a complex vector space, so $`w\in\mathcal F`$.

Now take any $`f\in\mathcal S(V)`$. For each $`i`$, multiplication by $`\alpha`$ gives $`\alpha a_i=\alpha(\alpha^{-1}y_{i,f})=y_{i,f}`$. Thus the adelic vector used in the definition of $`T_V(a)`$ is exactly $`y_f^0`$, and $`T_V(a)f=\sigma\,\varrho_V(y_f^0)f`$. The map $`(v,f)\mapsto I_V(v)f`$ is complex-linear in each argument, since $`I_V`$ is a continuous linear map into bounded linear operators. Consequently,

```math
\begin{aligned}
I_V(w)(T_V(a)f)
&=I_V(\sigma^{-1}u)(\sigma\,\varrho_V(y_f^0)f)\\
&=(\sigma^{-1}\sigma)I_V(u)(\varrho_V(y_f^0)f)\\
&=I_V(u)(\varrho_V(y_f^0)f).
\end{aligned}
```

The last expression is $`\varrho_V(y)I_V(v)f`$ by the [archimedean and finite actions on the integrated Heisenberg representation](grh_rho_integrated_real_coord.md), applied to $`V,y,v,f`$. The chosen $`w`$ depends only on $`y`$ and $`v`$, so the equality holds for every $`f`$ with the same witness.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L53-L55)

```lean
lemma exists_rho_integrated_eq : ∃ w, ∀ f, V.ϱ y (V.integrated v f) =
  V.integrated w (V.finHeisOp (finCoord y) f) := ⟨(semichar (finCoord y))⁻¹ • realHeisOp
  (realCoord y) v, by simp [rho_integrated_realCoord, finVec.eq_unfold]⟩
```
