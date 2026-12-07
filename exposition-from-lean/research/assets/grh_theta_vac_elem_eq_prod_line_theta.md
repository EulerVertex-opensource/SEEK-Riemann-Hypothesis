---
type: lemma
title: "Factorization of the translated vacuum theta value into line theta values"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_theta_functional_signed_space, grh_exists_maps_to_rat_vectors, grh_mem_gamma_iff_range, grh_mem_rat_vectors_iff, grh_theta_eq_raw_theta, grh_theta_omega_rat_embed]
uses_definitions: [grh_space_rat_vectors, grh_space_theta, grh_space_omega, grh_space_u3f1, grh_vac_elem, grh_line_theta, grh_to_adele_2, grh_raw_theta, grh_weil_data, grh_space_2, grh_signed_space, grh_norm_neg_one_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.theta_vacElem_eq_prod_lineTheta"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "136-142"
  statement_hash: "cb391936c518"
  proof_hash: "376f0b424013"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring and $`\iota\colon E\to\mathbb A_E`$ for the diagonal embedding. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I,s)`$. A space $`T`$ of this type has a Gram matrix $`J_T`$ over $`E`$ and an invertible adelic frame $`X_T`$ for which $`X_T^*\iota(J_T)X_T`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`\iota`$ is applied entrywise. Put $`R_T=X_T^{-1}\iota(E^I)`$, and let $`I_s`$ be the [signed diagonal space](../definitions/grh_signed_space.md), with Gram matrix $`\mathrm{diag}(s)`$ and diagonal frame whose $`i`$th entry is $`1`$ for $`s_i=1`$ and the [chosen idele](../definitions/grh_norm_neg_one_idele.md) $`\varepsilon_{\mathbb A}`$ for $`s_i=-1`$.

Let $`g\in G(E,s)`$, the adelic unitary group of the standard form just described, acting on $`\mathbb A_E^I`$ by its adelic matrix. Suppose that $`g\cdot y\in R_V`$ for every $`y\in R_{I_s}`$. Then for every $`x\in\mathbb A_E^I`$,

```math
\theta_V\bigl(\omega_V(g)\varrho_V(x)\varphi^\circ_V\bigr)
=\prod_{i\in I}\theta^{\mathrm{line}}_{s_i}(x_i).
```

Here $`\theta_V`$ is the [theta functional](../definitions/grh_space_theta.md), $`\omega_V`$ is the Weil representation, $`\varrho_V(x)`$ is the Heisenberg operator, and $`\varphi^\circ_V`$ is the vacuum vector. The [value](../definitions/grh_line_theta.md) $`\theta^{\mathrm{line}}_c(a)`$ is the evaluation of the chosen theta functional of the standard signed line of sign $`c`$ on its vacuum translated by the Heisenberg operator at $`a\in\mathbb A_E`$. The product is $`1`$ when $`I`$ is empty.

## Proof

Apply [adelic unitary transport of rational vectors](grh_exists_maps_to_rat_vectors.md) with source $`V`$ and target $`I_s`$. Both $`V`$ and $`I_s`$ are Hermitian spaces with chosen adelic points for $`(E,I,s)`$ over $`E`$ equipped with the Weil datum $`\mathcal W_E`$ (which supplies the stably unramified condition needed for $`I_s`$), so there exists an element of $`G(E,s)`$ carrying $`R_V`$ into $`R_{I_s}`$. Taking $`k\in G(E,s)`$ to be the witness chosen in the definition of the [raw theta functional](../definitions/grh_raw_theta.md), the transport branch of that definition and the [equality of the theta functional and the raw theta functional](grh_theta_eq_raw_theta.md) give $`\theta_V=\theta^{\mathrm{raw}}_V=\lambda_s\circ\omega_V(k)`$, where $`\lambda_s`$ is the chosen theta functional of $`I_s`$ from the [factorization of a theta functional on the signed space](grh_exists_is_theta_functional_signed_space.md). Because $`\mathcal S(V)`$ and $`\mathcal S(I_s)`$ are the same vacuum reproducing model with the same Heisenberg operators and vacuum vector, $`\lambda_s(\varrho_V(x)\varphi^\circ_V)=\prod_{i\in I}\theta^{\mathrm{line}}_{s_i}(x_i)`$.

Since $`k`$ maps $`R_V`$ into $`R_{I_s}`$ and $`g`$ maps $`R_{I_s}`$ into $`R_V`$, the product $`gk`$ preserves $`R_V`$. For each $`j\in I`$, let $`e_j\in E^I`$ be the $`j`$th standard coordinate vector (with $`1`$ at $`j`$ and $`0`$ elsewhere). Then $`X_V^{-1}\iota(e_j)\in R_V`$, so $`(gk)\cdot X_V^{-1}\iota(e_j)\in R_V`$. By [rational vectors in an adelic frame](grh_mem_rat_vectors_iff.md), it follows that $`X_V(gk)X_V^{-1}\iota(e_j)\in\iota(E^I)`$. Since $`\iota(e_j)`$ is the $`j`$th standard basis vector of $`\mathbb A_E^I`$, this product is the $`j`$th column of $`X_V(gk)X_V^{-1}`$, so every $`(i,j)`$-entry of $`X_V(gk)X_V^{-1}`$ belongs to $`\iota(E)`$. By the [entrywise rationality criterion](grh_mem_gamma_iff_range.md), we conclude that $`gk\in\Gamma_V`$.

Hence $`gk`$ is the image of some $`\gamma\in U(J_V)(E)`$ under $`u\mapsto X_V^{-1}\iota(u)X_V`$, and $`(gk)^{-1}`$ is the image of $`\gamma^{-1}`$. Applying [invariance of the theta functional under rational unitary points](grh_theta_omega_rat_embed.md) to $`\gamma^{-1}`$ and $`\omega_V(g)v`$ with $`v=\varrho_V(x)\varphi^\circ_V`$, and using multiplicativity of $`\omega_V`$, gives

```math
\theta_V(\omega_V(g)v)
=\theta_V\bigl(\omega_V((gk)^{-1})\omega_V(g)v\bigr)
=\theta_V\bigl(\omega_V((gk)^{-1}g)v\bigr)
=\theta_V(\omega_V(k^{-1})v).
```

Using $`\theta_V=\lambda_s\circ\omega_V(k)`$ and $`\omega_V(k)\omega_V(k^{-1})=\mathrm{id}`$ then yields $`\theta_V(\omega_V(k^{-1})v)=\lambda_s(v)=\prod_{i\in I}\theta^{\mathrm{line}}_{s_i}(x_i)`$, which is the stated product.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L136-L142)

```lean
/-- If g carries the rational points of the sum of lines with signs s into those of V, then
θ_V(ω(g)ϱ(x)vac) = ∏_i θ_i(ϱ(x_i)vac) for all adelic x, θ_i the chosen theta functional of
the line of sign s_i. -/
lemma Space.theta_vacElem_eq_prod_lineTheta {g} (h : ∀ γ ∈ (signedSpace E s).ratVectors, g • γ ∈
  V.ratVectors) x : V.θ (V.ω g (V.ϱ x V.vacElem)) = ∏ i, lineTheta (s i) (x i) := (V.mem_Γ_iff_range
  (g := g * _).2 (Function.swap (by simpa [-Pi.single_apply, Pi.apply_single fun _ ↦ @toAdele E ..]
  using! (V.mem_ratVectors_iff.1 <| h _ <| exists_mapsTo_ratVectors.choose_spec _ ⟨Pi.single · 1,
  rfl⟩)))).elim fun γ ↦ by erw [← theta_omega_ratEmbed γ⁻¹, theta_eq_rawTheta, rawTheta,
  dite_eq_left exists_mapsTo_ratVectors, ← exists_isThetaFunctional_signedSpace.choose_spec.2,
  ContinuousLinearMap.comp_apply, rep_apply_apply, rep_apply_apply]; aesop
```
