---
type: theorem
title: "Unramified characters evaluated on the local reciprocity map"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. IV, Prop. (6.5), §6, p. 303 (PDF p. 317), applied to local fields via Ch. V §1, p. 320 (PDF p. 333); infinite extensions: Ch. IV §6, p. 303 (PDF p. 317)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K_v`$ be a nonarchimedean local field with normalized valuation $`\mathrm{ord}_v\colon K_v^\times\to\mathbb Z`$, let $`G_{K_v}`$ be its absolute Galois group with inertia subgroup $`I_v`$, and let

```math
\mathrm{Art}_v\colon K_v^\times\to G_{K_v}^{\mathrm{ab}}=\mathrm{Gal}(K_v^{\mathrm{ab}}/K_v)
```

be the local reciprocity map, normalized so that it sends every uniformizer to an element acting on the maximal unramified extension $`K_v^{\mathrm{ur}}`$ as the arithmetic Frobenius $`y\mapsto y^{q}`$ on residue fields, $`q`$ the order of the residue field, and sends $`\mathcal O_{K_v}^\times`$ into the inertia subgroup. Let $`A`$ be an abelian group, written additively, let $`\chi\colon G_{K_v}\to A`$ be a homomorphism that is trivial on $`I_v`$ (so $`\chi`$ factors through $`G_{K_v}^{\mathrm{ab}}`$), and let $`\varphi\in G_{K_v}`$ be any element inducing the arithmetic Frobenius on $`K_v^{\mathrm{ur}}`$. Then $`\chi(\varphi)`$ does not depend on the choice of $`\varphi`$, and for every $`x\in K_v^\times`$,

```math
\chi(\mathrm{Art}_v(x))=\mathrm{ord}_v(x)\,\chi(\varphi).
```
