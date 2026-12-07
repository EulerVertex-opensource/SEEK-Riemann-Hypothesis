---
type: lemma
title: "The finite adelic unitary group preserves the finite part of the Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_omega_vac_elem_sum, grh_space_omega_u3f1, grh_mul_vec_fin_vec, grh_fin_heis_op_mem_finite_part]
uses_definitions: [grh_space_finite_part, grh_space_omega, grh_weil_data, grh_space_2, grh_fin_heis_op, grh_semichar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.omega_mem_finitePart"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "52-53"
  statement_hash: "891a0c9ff381"
  proof_hash: "7ff7d03593a2"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times`$ be a sign vector, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,I,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`X`$ such that $`X^*JX`$, with $`J`$ embedded in the adeles, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Write $`\mathcal S(V)`$ for the associated complex Banach model of the adelic Heisenberg representation, $`\varphi^\circ_V`$ for its vacuum, and $`\varrho_f(a)`$ for its [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) at $`a\in\mathbb A_{E,f}^{I}`$. Define the finite part by

```math
\mathcal W_f(V)=\mathrm{span}_{\mathbb C}\{\varrho_f(a)\varphi^\circ_V\mid a\in\mathbb A_{E,f}^{I}\}.
```

Let $`\omega_V`$ be the adelic [Weil representation](../definitions/grh_space_omega.md) on $`\mathcal S(V)`$, and let $`G_f(E,I)`$ be the group of $`g\in\mathrm{GL}_I(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$. For every $`f\in\mathcal S(V)`$ and every $`g\in G_f(E,I)`$, if $`f\in\mathcal W_f(V)`$, then $`\omega_V(1,g)f\in\mathcal W_f(V)`$, where $`1`$ is the identity in the archimedean unitary factor.

## Proof

By the [finite coset expansion of the Weil action on the vacuum](./grh_omega_vac_elem_sum.md), $`\omega_V(1,g)\varphi^\circ_V`$ is a scalar multiple of a finite sum (zero by convention if the support is infinite) of vectors $`\varrho_f(g y_q)\varphi^\circ_V`$, with $`y_q`$ the chosen representative of the coset $`q`$ in the cited expansion. Thus it lies in $`\mathcal W_f(V)`$. Next we derive the twisted covariance $`\omega_V(1,g)\varrho_f(a)=\varrho_f(ga)\,\omega_V(1,g)`$ for every $`a\in\mathbb A_{E,f}^I`$. By definition of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), $`\varrho_f(a)=\mathrm{sc}(a)\,\varrho_V(\lambda_f(a))`$, where $`\lambda_f(a)\in\mathbb A_E^I`$ has entries $`(0,\alpha a_i)`$ and $`\mathrm{sc}(a)`$ is the [semicharacter](../definitions/grh_semichar.md) depending on $`a`$ through $`a^*a=\sum_{i\in I}\overline{a_i}a_i`$. Since $`\omega_V(1,g)`$ is $`\mathbb C`$-linear and [intertwines the adelic Heisenberg operators](grh_space_omega_u3f1.md), for every $`h\in\mathcal S(V)`$,

```math
\omega_V(1,g)\bigl(\varrho_f(a)h\bigr)
=\mathrm{sc}(a)\,\omega_V(1,g)\bigl(\varrho_V(\lambda_f(a))h\bigr)
=\mathrm{sc}(a)\,\varrho_V\bigl((1,g)\lambda_f(a)\bigr)\bigl(\omega_V(1,g)h\bigr).
```

Because the adelic matrix of $`(1,g)`$ has finite component $`g`$, [adelic matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md) gives $`(1,g)\lambda_f(a)=\lambda_f(ga)`$. Moreover, $`g\in G_f(E,I)`$ satisfies $`g^*g=1`$, so $`(ga)^*(ga)=a^*(g^*g)a=a^*a`$ and therefore $`\mathrm{sc}(ga)=\mathrm{sc}(a)`$. Hence

```math
\omega_V(1,g)\bigl(\varrho_f(a)h\bigr)
=\mathrm{sc}(ga)\,\varrho_V\bigl(\lambda_f(ga)\bigr)\bigl(\omega_V(1,g)h\bigr)
=\varrho_f(ga)\bigl(\omega_V(1,g)h\bigr).
```

Taking $`h=\varphi^\circ_V`$ gives $`\omega_V(1,g)(\varrho_f(a)\varphi^\circ_V)=\varrho_f(ga)(\omega_V(1,g)\varphi^\circ_V)`$. Since $`\omega_V(1,g)\varphi^\circ_V\in\mathcal W_f(V)`$ and [finite Heisenberg operators preserve the finite part](grh_fin_heis_op_mem_finite_part.md), $`\omega_V(1,g)`$ maps each generator $`\varrho_f(a)\varphi^\circ_V`$ into $`\mathcal W_f(V)`$, and $`\mathbb C`$-linearity of $`\omega_V(1,g)`$ gives the claim on their span $`\mathcal W_f(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L52-L53)

```lean
/-- The finite adelic unitary group preserves the finite part: if f lies in 𝒲_f, then so does
ω(1,g)f for every finite point g. -/
lemma omega_mem_finitePart g : f ∈ V.finitePart → V.ω (1, g) f ∈ V.finitePart := by
  apply span_induction <;> simp_all (maxDischargeDepth := 5) [omega_vacElem_sum, finsum_induction]
```
