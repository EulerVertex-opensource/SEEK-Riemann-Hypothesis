---
type: lemma
title: "Convolution commutes under almost-everywhere commutation with Dirac measures"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mconv_comm_of_ae"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "407-410"
  statement_hash: "b727906adaba"
  proof_hash: "22c0a5530cc6"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`I_{\mathrm{mid}}=\kappa\sqcup\{\ast\}`$. On the index set $`I_{\mathrm{Bessel}}=[\varrho]\sqcup I_{\mathrm{mid}}\sqcup[\varrho]`$, where $`[\varrho]=\{0,\ldots,\varrho-1\}`$, let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) and $`G=U(J_T)`$ its unitary group:
```math
J_T=\begin{pmatrix}0&0&I_{\varrho}\\0&T&0\\I_{\varrho}&0&0\end{pmatrix},\qquad G=U(J_T)=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^*J_Tg=J_T\},
```
where $`g^*`$ is the conjugate transpose. Give $`G`$ its Borel measurable structure. Let $`\mu`$ and $`\nu`$ be s-finite measures on $`G`$. Write $`*_m`$ for multiplicative convolution and $`\delta_s`$ for the Dirac measure at $`s\in G`$. If $`\delta_s *_m\nu=\nu *_m\delta_s`$ for $`\mu`$-almost every $`s\in G`$, then $`\mu *_m\nu=\nu *_m\mu`$.

## Proof

For measurable $`f\ge 0`$, the integration formula for convolution and its reversed-order form express $`\int f\,d(\mu*_m\nu)`$ and $`\int f\,d(\nu*_m\mu)`$ as the $`\mu`$-integrals of $`s\mapsto\int f(sx)\,d\nu(x)`$ and $`s\mapsto\int f(xs)\,d\nu(x)`$. These inner integrals are the integrals of $`f`$ against $`\delta_s*_m\nu`$ and $`\nu*_m\delta_s`$, so they agree for $`\mu`$-almost every $`s`$. Hence the two convolutions give the same integral to every measurable $`f\ge 0`$, and they coincide.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L407-L410)

```lean
lemma mconv_comm_of_ae (h : ∀ᵐ s ∂μ, dirac s ∗ₘ ν = ν ∗ₘ dirac s) : μ ∗ₘ ν = ν ∗ₘ μ :=
  ext_of_lintegral _
  fun f a ↦ by rw [lintegral_mconv a, lintegral_mconv_symm a, lintegral_congr_of_ae_imp h]
               simp +contextual [← lintegral_dirac_mconv, ← lintegral_mconv_dirac]
```
