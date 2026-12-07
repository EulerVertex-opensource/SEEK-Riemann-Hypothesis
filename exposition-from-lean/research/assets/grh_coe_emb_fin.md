---
type: lemma
title: "Matrix formula for the finite adelic embedding"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_emb_fin, grh_to_adele_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.coe_embFin"
  module: "Lib.Adelic.Adeles.RationalPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/RationalPoints.lean"
  lines: "187-188"
  statement_hash: "45fc5060b911"
  proof_hash: "8cd6b1a6541d"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Let $`\iota_f\colon E\to\mathbb A_{E,f}`$ be the canonical algebra map and let $`\iota`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md) into $`\mathbb A_E`$ with components $`(\Phi_w)_w`$ and $`\iota_f`$. For a ring map $`a`$, write $`a_*`$ for its entrywise action on matrices.

Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for the data $`(E,n,s)`$, and write $`x_V=x`$. Thus $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfy $`x^H\iota_*(J)x=J_{s,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ has component $`\mathrm{diag}(s)`$ at each infinite place and identity matrix at the finite adeles. Let $`x_{V,f}=(\pi_f)_*(x)`$ be the finite component of the point, where $`\pi_f`$ is the projection to the finite adele ring. For every $`\gamma\in U(J)(E)`$, the subgroup of $`\mathrm{GL}_n(E)`$ defined by $`g^H Jg=J`$, write $`\gamma_{\mathrm{GL}}`$ for its underlying invertible matrix. Then the [finite adelic component of the rational embedding](../definitions/grh_emb_fin.md) satisfies, in $`\mathrm{GL}_n(\mathbb A_{E,f})`$,

```math
\bigl((x_V^{-1}\gamma x_V)_f\bigr)_{\mathrm{GL}} = x_{V,f}^{-1}\, (\iota_f)_*(\gamma_{\mathrm{GL}})\,x_{V,f}.
```

## Proof

By definition, $`(x_V^{-1}\gamma x_V)_f`$ is the image of $`x_V^{-1}\iota_*(\gamma_{\mathrm{GL}})x_V`$ under the entrywise projection $`(\pi_f)_*`$. This projection is induced by a ring homomorphism, so it preserves products and inverses, and $`\pi_f\circ\iota=\iota_f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L187-L188)

```lean
lemma Space.coe_embFin γ :
    V.embFin γ = V.xFin⁻¹ * .map (algebraMap ..) γ.1 * V.xFin := by erw [Subtype.coe_mk]; aesop
```
