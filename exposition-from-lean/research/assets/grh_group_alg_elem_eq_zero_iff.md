---
type: lemma
title: "Vanishing of a character-weighted group algebra operator"
status: draft
source:
  kind: note
depends_on: [lib_central_idempotents_group_algebra]
uses_definitions: [grh_class_inner, grh_is_char_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsChar.groupAlgElem_eq_zero_iff"
  module: "Lib.General.Groups.IrreducibleCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/IrreducibleCharacters.lean"
  lines: "63-65"
  statement_hash: "dc53364022dd"
  proof_hash: "a4c7f55eb8e5"
---

## Statement

Let $`G`$ be a finite group, let $`V`$ be a finite-dimensional complex vector space, and let $`\rho\colon G\to\mathrm{GL}_{\mathbb C}(V)`$ be a representation with character $`\chi_\rho(g)=\mathrm{tr}_{\mathbb C}(\rho(g))`$. Write $`\rho_{\mathrm{alg}}\colon\mathbb C[G]\to\mathrm{End}_{\mathbb C}(V)`$ for its complex-linear extension to the group algebra. Let $`\chi\colon G\to\mathbb C`$ be a character of $`G`$, that is, the character of some finite-dimensional complex representation of $`G`$. Then

```math
\rho_{\mathrm{alg}}\!\left(\sum_{g\in G}\overline{\chi(g)}\,g\right)=0
\quad\Longleftrightarrow\quad
\frac{1}{|G|}\sum_{g\in G}\overline{\chi(g)}\,\chi_\rho(g)=0.
```

The right-hand side is the [averaged conjugate pairing](../definitions/grh_class_inner.md) $`\langle\chi,\chi_\rho\rangle_G`$.

## Proof

Taking traces gives the direct implication: $`\mathrm{tr}\rho_{\mathrm{alg}}\bigl(\sum_g\overline{\chi(g)}g\bigr)=\sum_g\overline{\chi(g)}\chi_\rho(g)=|G|\,\langle\chi,\chi_\rho\rangle_G`$, so this pairing vanishes if the operator does.

For the converse we use [the central idempotents](../library/serre_linear_representations/assets/lib_central_idempotents_group_algebra.md) $`e_i=\frac{n_i}{|G|}\sum_g\overline{\chi_i(g)}\,g`$ attached to the irreducible characters $`\chi_1,\dots,\chi_h`$. The cited result is about an irreducible character, while here $`\chi`$ is any character, so $`\chi=\sum_im_i\chi_i`$ with $`m_i\in\mathbb N`$, and

```math
\sum_{g\in G}\overline{\chi(g)}\,g=\sum_{i=1}^hm_i\frac{|G|}{n_i}\,e_i .
```

By orthogonality of irreducible characters, $`\langle\chi_i,\chi_\rho\rangle_G`$ is the multiplicity of $`\chi_i`$ in $`\rho`$, a nonnegative integer. So $`\langle\chi,\chi_\rho\rangle_G=\sum_im_i\langle\chi_i,\chi_\rho\rangle_G=0`$ forces $`\chi_i`$ to be absent from $`\rho`$ whenever $`m_i>0`$. For such $`i`$, the operator $`\rho(e_i)`$ is the projection onto the $`\chi_i`$-isotypic component of $`V`$, which is zero, so $`\rho(e_i)=0`$. Every term with $`m_i=0`$ vanishes anyway, so $`\rho_{\mathrm{alg}}\bigl(\sum_g\overline{\chi(g)}g\bigr)=\sum_im_i\frac{|G|}{n_i}\rho(e_i)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/IrreducibleCharacters.lean#L63-L65)

```lean
lemma IsChar.groupAlgElem_eq_zero_iff (h : IsChar χ) : ρ.asAlgebraHom (groupAlgElem (conj ∘ χ)) =
  0 ↔ classInner χ ρ.character = 0 := ⟨(by simpa [classInner] using congrArg (trace ℂ V) ·),
  (by simpa using h.star.groupAlgElem_eq_zero (.id _) 1 ·)⟩
```
