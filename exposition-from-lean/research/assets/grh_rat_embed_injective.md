---
type: lemma
title: "Injectivity of the rational embedding into the adelic unitary group"
status: draft
source:
  kind: note
depends_on: [grh_coe_emb_fin]
uses_definitions: [grh_rat_embed, grh_emb_fin, lib_unitary_group_hermitian_adelic, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratEmbed_injective"
  module: "Lib.Adelic.Adeles.RationalPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/RationalPoints.lean"
  lines: "198-199"
  statement_hash: "db07155fbc5c"
  proof_hash: "2efc96210650"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place of $`E`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$ be a sign function. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for the adele ring and the finite adele ring of $`E`$, and $`V_E^\infty`$ for the set of infinite places of $`E`$. For a matrix $`M`$ over $`E`$, write $`M_{\mathbb A}`$ for its entrywise image under the diagonal map to $`\mathbb A_E`$, using the chosen embeddings at the infinite places. Let $`V=(J,x_V)`$ be any space over $`E`$ indexed by $`n`$ with signs $`s`$. Its data are $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying

```math
x_V^\dagger J_{\mathbb A}x_V=J_{s,\mathbb A},
```

where $`\dagger`$ denotes conjugate transpose and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ has component $`\mathrm{diag}(s)`$ at each infinite place and identity matrix at the finite component. For a matrix $`Q`$ over a ring $`R`$ with involution, write $`U(Q)(R)=\{g\in\mathrm{GL}_n(R):g^\dagger Qg=Q\}`$. Then the [rational unitary homomorphism](../definitions/grh_rat_embed.md)

```math
U(J)(E)\longrightarrow
\left(\prod_{w\in V_E^\infty}U(\mathrm{diag}(s))(\mathbb C)\right)\times U(I_n)(\mathbb A_{E,f}),\qquad
\gamma\longmapsto x_V^{-1}\gamma x_V=x_V^{-1}\gamma_{\mathbb A}x_V,
```

with the image written in its archimedean and finite components, is injective.

## Proof

Write $`x_{V,f}`$ for the entrywise projection of $`x_V`$ to the finite adeles and $`(\iota_f)_*`$ for the entrywise action on matrices of the canonical map $`\iota_f\colon E\to\mathbb A_{E,f}`$. By the [matrix formula for the finite adelic embedding](grh_coe_emb_fin.md), the finite component is $`\gamma\mapsto(x_V^{-1}\gamma x_V)_f=x_{V,f}^{-1}(\iota_f)_*(\gamma)\,x_{V,f}`$. This is injective because $`\iota_f`$ is an injective ring homomorphism and conjugation by $`x_{V,f}`$ is a bijection.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L198-L199)

```lean
lemma ratEmbed_injective : Function.Injective V.ratEmbed :=
  .of_comp (f := Prod.snd) V.fact_embFin_injective.1
```
