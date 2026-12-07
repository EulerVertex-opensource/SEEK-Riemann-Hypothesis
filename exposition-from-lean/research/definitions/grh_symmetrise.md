---
type: definition
title: "Symmetrisation of a Galois character by complex conjugation"
status: draft
depends_on: [grh_cm_conj, grh_conj_gal_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "QZChar.symmetrise"
  module: "Lib.ClassField.Grunwald.Grunwald"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Grunwald/Grunwald.lean"
  lines: "56-56"
  statement_hash: "985abbfc8513"
  proof_hash: "f879d3bb9230"
uses_definitions: []
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb{Q}`$, and let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$. Write $`G=\mathrm{Gal}(\Omega/E)`$ with its Krull topology, and let $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb{Q})`$ be the [fixed complex conjugation](grh_cm_conj.md). For a continuous homomorphism $`\chi\colon G\to\mathbb{Q}/\mathbb{Z}`$, where $`\mathbb{Q}/\mathbb{Z}`$ is additive and has the discrete topology, we write $`\chi^{\mathrm{sym}}`$ for its symmetrisation, the continuous character given by

```math
\chi^{\mathrm{sym}}(g)=\chi(g)+\chi(g^{\mathsf c})\qquad(g\in G),\qquad g^{\mathsf c}=\mathsf c g\mathsf c.
```

Here $`\mathsf c g\mathsf c`$ is formed in $`\mathrm{Gal}(\Omega/\mathbb{Q})`$ and regarded as an element of $`G`$. The map $`g\mapsto g^{\mathsf c}`$ is the continuous group endomorphism of [conjugation](grh_conj_gal_2.md) by $`\mathsf c`$. The second summand is the pullback of $`\chi`$ along this endomorphism, and the sum is taken pointwise in $`\mathbb{Q}/\mathbb{Z}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Grunwald/Grunwald.lean#L56-L56)

```lean
/-- For a character χ of the absolute Galois group of a CM field, the character g ↦ χ(g) +
χ(g^c), g^c the conjugate of g by complex conjugation (`conjGal`). -/
noncomputable abbrev QZChar.symmetrise := χ + comap ⟨_, continuous_conjGal⟩ χ
```
