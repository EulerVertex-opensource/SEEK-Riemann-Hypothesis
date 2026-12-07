---
type: lemma
title: "The adelic point of a Hermitian space has determinant of idelic absolute value one"
status: draft
source:
  kind: note
depends_on: [grh_is_unit_j]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ideleAbs_det_x"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "63-65"
  statement_hash: "9f1c17e11677"
  proof_hash: "33864f53002e"
---

## Statement

Let $`K`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md), meaning a chosen complex embedding inducing each infinite place. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(K,I,s)`$. Thus $`J\in\mathrm{Mat}_I(K)`$ and $`x\in\mathrm{GL}_I(\mathbb A_K)`$ satisfy $`x^*\iota(J)x=J_{s,\mathbb A}`$, where $`\iota\colon K\to\mathbb A_K`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md) formed using the chosen embeddings at the infinite places, applied entrywise to $`J`$. Here $`*`$ denotes conjugate transpose for the CM involution, and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is the adelic matrix with component $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Then the determinant of $`x`$, viewed as an idele, satisfies
```math
\lvert\det x\rvert_{\mathbb A}=1,
```
where $`\lvert\cdot\rvert_{\mathbb A}`$ is the idèle module.

## Proof

Since $`J_{s,\mathbb A}`$ is invertible, so is $`J`$. Take determinants in $`x^*\iota(J)x=J_{s,\mathbb A}`$ and apply the idèle module, which is multiplicative, invariant under the CM involution, and equal to $`1`$ on $`\iota(\det J)`$ by the product formula. Since $`\det J_{s,\mathbb A}`$ is $`\pm1`$ at the infinite places and $`1`$ at the finite places, this gives $`\lvert\det x\rvert_{\mathbb A}^2=1`$, and positivity of the idèle module gives $`\lvert\det x\rvert_{\mathbb A}=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L63-L65)

```lean
lemma ideleAbs_det_x [Field n'] [CMType n'] [Fintype E'] {s} (V : Space n' E' s) : ideleAbs
  V.x.det = 1 := by simpa [field, pow_eq_one_iff_of_nonneg] using congr(ideleAbs $(show (star V.x *
  .map toAdele V.isUnit_J.unit * V.x) ^ 2 = 1 by ext1; simp [sq, star, V.3]).det)
```
