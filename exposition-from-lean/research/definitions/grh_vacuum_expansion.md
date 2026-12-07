---
type: definition
title: "Vacuum expansion data"
status: draft
depends_on: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_space_u3f1, grh_fin_vec_2, grh_vac_elem]
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.VacuumExpansion"
  module: "Lib.Weil.Construction.ConjugateJetDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ConjugateJetDefs.lean"
  lines: "30-36"
  statement_hash: "62115dd1048d"
  proof_hash: "d4de295f6c8d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`\alpha\in\mathbb A_{E,f}^\times`$ for the finite idele in those data and $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ for the subring of finite adeles integral at every finite place. Let $`n`$ be a finite set, let $`s:n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [space](grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$, both indexed by $`n`$, such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$, and $`x^*`$ is the conjugate transpose.

Fix $`\delta\in E`$, $`N\in\mathbb N`$, and $`F\in\mathcal S(V)`$, where $`\mathcal S(V)`$ is the complex Banach space of the adelic Heisenberg model. Write $`\varphi^\circ_V`$ for its distinguished [vacuum vector](grh_vac_elem.md) and $`\varrho_V(y)`$ for the [Heisenberg operator](grh_space_u3f1.md) associated to an adelic vector $`y`$. For a finite adelic vector $`a\in\mathbb A_{E,f}^n`$, let $`\lambda_f(a)`$ be its [scaled embedding](grh_fin_vec_2.md) into the adelic vectors, $`\lambda_f(a)_i=(0,\alpha a_i)`$, with zero archimedean component.

A vacuum expansion of $`F`$ at $`(\delta,N)`$ consists of a finite nonempty index set $`K`$, a family of shifts $`(a_k)_{k\in K}`$ in $`\mathbb A_{E,f}^n`$, and a multiplier $`m\in\mathbb N`$. It is required that the following conditions hold.

- For every $`k\in K`$ and every $`i\in n`$, one has $`\delta(a_k)_i\in\widehat{\mathcal O}_E`$, using the diagonal embedding of $`E`$ into the finite adeles.
- The cardinality is $`|K|=N^{2|V_E^\infty\times n|}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. The power is taken in $`\mathbb N`$, with $`N^0=1`$ also at $`N=0`$.
- For every algebraic complex-linear functional $`\ell:\mathcal S(V)\to\mathbb C`$, the following identity holds in $`\mathcal S(V)`$:

```math
\sum_{k\in K}\bigl(m\,\ell(\varrho_V(\lambda_f(a_k))\varphi^\circ_V)\bigr)\,\varrho_V(\lambda_f(-a_k))F
=\bigl(|K|\,\ell(F)\bigr)\varphi^\circ_V.
```

Here $`-a_k`$ is the coordinatewise negative and both $`m`$ and $`|K|`$ are viewed as complex scalars in the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ConjugateJetDefs.lean#L30-L36)

```lean
/-- Orthogonality data for F: N^{2fn} > 0 finite vectors x_j with δx_j integral (f infinite
places, rank n), and m ∈ ℕ with ∑_j m·ℓ(ϱ(αx_j)vac)·ϱ(−αx_j)F = N^{2fn}·ℓ(F)·vac for all
linear forms ℓ. -/
structure Space.VacuumExpansion {E n : Type} [Field E] [CMType E] [WeilData E] [Fintype n] {s} (V :
  Space E n s) (δ : E) (N F) where
  (Index) [fintypeIndex : Fintype Index] [nonempty : Nonempty Index] (shift : Index → n →
    𝔸f E) (multiplier : ℕ) mul_shift_mem j i : δ * shift j i ∈ Ô E
  card_dvd : Fintype.card Index = N ^ (2 * Fintype.card (NumberField.InfinitePlace E × n))
  sum_eq (ℓ : _ →ₗ[ℂ] ℂ) : ∑ j, (multiplier * ℓ (V.ϱ (finVec (shift j)) V.vacElem)) • V.ϱ (finVec
    (-shift j)) F = (Fintype.card Index * ℓ F) • V.vacElem
```
