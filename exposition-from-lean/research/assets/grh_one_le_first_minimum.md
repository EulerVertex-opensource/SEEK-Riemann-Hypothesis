---
type: lemma
title: "Lower bound for the first minimum when all signs agree"
status: draft
source:
  kind: note
depends_on: [grh_form_eq_zero_of_norm_mul_lt_one, grh_le_first_minimum_iff]
uses_definitions: [grh_first_minimum, grh_cm_type_2, grh_space_2, grh_to_adele_2, grh_arch_coords, grh_base_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.one_le_firstMinimum"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "79-81"
  statement_hash: "421810d12126"
  proof_hash: "5a4781f6b8a0"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type structure](../definitions/grh_cm_type_2.md), a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`I`$ be a finite index set and let $`s\colon I\to\mathbb Z^\times=\{-1,1\}`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md), where $`J\in\mathrm{Mat}_{I\times I}(E)`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$. Write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) given by the $`\Phi_w`$ at infinity and the canonical embedding into the finite adeles. Assume that $`x^*\iota(J)x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix at the finite places. Here $`*`$ denotes conjugate transpose and $`\iota`$ is applied entrywise.

For $`y\in E^I`$, let $`(x^{-1}y)_\infty`$ be the tuple of [archimedean coordinates](../definitions/grh_arch_coords.md) of $`x^{-1}\iota(y)`$, with its Euclidean norm. Let $`L_V\subseteq E^I`$ be the [base lattice](../definitions/grh_base_lattice.md), consisting of the vectors $`y`$ for which $`x^{-1}\iota(y)`$ is coordinatewise integral at every finite place. The [first minimum capped at one](../definitions/grh_first_minimum.md) is

```math
\lambda_V=\inf\bigl(\{1\}\cup\{\|(x^{-1}y)_\infty\|_2:y\in L_V,\ y\ne0\}\bigr).
```

If $`s(i)=s(j)`$ for every $`i,j\in I`$, then $`1\le\lambda_V`$. The definition gives $`\lambda_V=1`$ when $`L_V`$ has no nonzero vectors, including when $`I`$ is empty.

## Proof

If a nonzero $`y\in L_V`$ had $`\|(x^{-1}y)_\infty\|_2<1`$, the [vanishing of the Hermitian pairing for lattice vectors with length product below one](./grh_form_eq_zero_of_norm_mul_lt_one.md), applied with $`a=b=y`$, would give $`y^*Jy=0`$; but when all signs agree, $`\Phi_w(y^*Jy)=s\,\|(x^{-1}y)_w\|_2^2`$ with $`s`$ the common sign, which is nonzero for $`y\ne0`$ because $`x`$ is invertible. Hence $`1`$ is a lower bound for the set defining $`\lambda_V`$, and $`1\le\lambda_V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L79-L81)

```lean
/-- If all signs of V agree, then `Space.firstMinimum` V ≥ 1: every nonzero vector of the lattice of
V has length at least 1. -/
lemma one_le_firstMinimum (h : ∀ i j, s i = s j := by simp) : 1 ≤ V.firstMinimum := by
  simpa [le_firstMinimum_iff, ← sq] using fun _ a ↦
    (V.eq_zero_of_isotropic_of_definite h _ ∘ form_eq_zero_of_norm_mul_lt_one a a).mt
```
