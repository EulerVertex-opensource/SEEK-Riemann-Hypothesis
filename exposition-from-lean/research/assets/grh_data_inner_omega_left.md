---
type: lemma
title: "Moving a Weil operator across the sesquilinear pairing"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_omega]
uses_definitions: [grh_data_inner, grh_space_omega, grh_integrated, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_omega_left"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "142-145"
  statement_hash: "eb9bc6670074"
  proof_hash: "68ef9351d68c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbf Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$ and an adelic invertible matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^{\mathrm H}J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. Here $`J_{\mathbb A_E}`$ is obtained by applying the adelic embedding entrywise. Let $`g\in G(E,s)`$, the product of one copy of $`U(\mathrm{diag}(s))`$ over $`\mathbf C`$ for each infinite place and the finite adelic unitary group $`U(I_n)`$, and let $`f,f'\in\mathcal S(V)`$, the adelic Heisenberg model with its $`L^1`$ norm. Write $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) on this model and $`\langle\cdot,\cdot\rangle_V`$ for its [sesquilinear form](../definitions/grh_data_inner.md), the integral pairing conjugate-linear in its first argument. Then

```math
\langle\omega_V(g)f,f'\rangle_V
=\langle f,\omega_V(g^{-1})f'\rangle_V.
```

## Proof

Since $`\omega_V(g)`$ preserves $`\langle\cdot,\cdot\rangle_V`$ and $`\omega_V(g)\omega_V(g^{-1})f'=f'`$, we get $`\langle\omega_V(g)f,f'\rangle_V=\langle\omega_V(g)f,\omega_V(g)\omega_V(g^{-1})f'\rangle_V=\langle f,\omega_V(g^{-1})f'\rangle_V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L142-L145)

```lean
lemma dataInner_omega_left : V.dataInner (V.ω g f) f' =
  V.dataInner f (V.ω g⁻¹ f') := by simp [← V.dataInner_omega g f]
```
