---
type: definition
title: "Swapping the two factors of a theta kernel"
status: draft
depends_on: [grh_theta_kernel, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ThetaKernel.swap"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "41-42"
  statement_hash: "0b0aa9fca381"
  proof_hash: "ffb93cd186bd"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$ be sign vectors, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, respectively. Let $`X`$ be a complex normed vector space. Write $`G_s=G(E,s)`$ and $`G_t=G(E,t)`$ for the corresponding adelic unitary groups, and write $`\Gamma_S\le G_s`$ and $`\Gamma_T\le G_t`$ for the images of the respective rational unitary groups under the embeddings defined by the chosen adelic points.

For any [theta kernel](grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(X)`$ with representation $`\omega_K`$ and functional $`\theta`$, we write $`K^{\mathrm{swap}}\in\mathcal K^{T,S}(X)`$ for the kernel with the following data and properties.

- The representation is the monoid homomorphism $`\omega_{K^{\mathrm{swap}}}:G_t\times G_s\to\mathcal L_{\mathbb C}(X,X)`$ given by $`\omega_{K^{\mathrm{swap}}}(h,g)=\omega_K(g,h)`$. The endomorphisms are multiplied by composition, and the homomorphism is obtained by precomposing $`\omega_K`$ with the factor swap $`G_t\times G_s\cong G_s\times G_t`$.
- The functional is the original continuous complex-linear functional $`\theta^{\mathrm{swap}}=\theta:X\to\mathbb C`$.
- Joint continuity holds for the evaluation map $`((h,g),\phi)\mapsto\omega_{K^{\mathrm{swap}}}(h,g)\phi`$ on $`(G_t\times G_s)\times X`$. This map is the original jointly continuous evaluation map precomposed with the continuous map $`((h,g),\phi)\mapsto((g,h),\phi)`$.
- Rational invariance holds: for every $`\eta\in\Gamma_T`$ and $`\gamma\in\Gamma_S`$, and then for every $`h\in G_t`$, $`g\in G_s`$, and $`\phi\in X`$,

  $`\displaystyle \theta^{\mathrm{swap}}\bigl(\omega_{K^{\mathrm{swap}}}(\eta h,\gamma g)\phi\bigr) =\theta^{\mathrm{swap}}\bigl(\omega_{K^{\mathrm{swap}}}(h,g)\phi\bigr).`$

  By the defining formulas, this is exactly the rational invariance requirement of $`K`$ applied to $`\gamma`$, $`\eta`$, $`g`$, $`h`$, and $`\phi`$ in that order.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L41-L42)

```lean
/-- The theta kernel for (T, S) obtained from K by exchanging the two groups: the representation
(h, g) ↦ ω(g, h) with the same functional θ. -/
@[simps] abbrev swap : ThetaKernel X T S :=
  ⟨K.ω.comp MulEquiv.prodComm.toMonoidHom, K.θ, by simp; fun_prop, by simp_all [K.4]⟩
```
