---
type: lemma
title: "Squared modulus of the automorphic image of the conjugate of π_G"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_prod, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.norm_map_star_piG_sq"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "50-51"
  statement_hash: "73f912d488f1"
  proof_hash: "c86b9480d23a"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) over $`P`$, and let $`\sigma\colon\mathbb C\to\mathbb C`$ be a field automorphism. Write $`K=\mathbb Q(i\sqrt{d})\subseteq\mathbb C`$ for the quadratic field of $`P`$, and let $`\alpha\in\mathbb C`$ be the image of the level element $`\pi_G\in\mathcal O_K`$ of $`D`$ under the inclusion. Then

```math
\left|\sigma(\overline{\alpha})\right|^2=g,
```

where $`g=g_0g_1`$ is the [product of the two level primes](../definitions/grh_g_prod.md) of $`D`$, a natural number viewed in $`\mathbb R`$.

## Proof

Write $`a`$ for the image of $`\pi_G`$ in $`K`$. The parameter conditions give $`d\equiv 7\pmod 8`$, hence $`d\equiv 3\pmod 4`$, so $`K`$ is a CM field. Write $`c`$ for its CM involution. Complex conjugation on $`\mathcal O_K`$ is the restriction of $`c`$. Thus the norm identity $`\pi_G\overline{\pi_G}=g`$, after inclusion into $`K`$, gives

```math
a\,c(a)=g_K,
```

where $`g_K`$ denotes the image of $`g`$ in $`K`$. Here we used that the inclusion preserves natural numbers and their products.

Let $`\iota\colon K\hookrightarrow\mathbb C`$ be the given inclusion and put $`\varphi=\sigma\circ\iota`$. Since complex embeddings preserve CM conjugation, every ring homomorphism from a CM number field to $`\mathbb C`$ carries the CM involution to complex conjugation. Applied to $`\iota`$, this gives $`\iota(c(a))=\overline{\alpha}`$. Applied to $`\varphi`$, it gives $`\varphi(c(a))=\overline{\varphi(a)}`$. Consequently, if $`z=\sigma(\overline{\alpha})`$, then $`z=\varphi(c(a))`$ and $`\varphi(a)=\overline z`$.

Applying $`\varphi`$ to $`a\,c(a)=g_K`$ now gives $`\overline z z=g`$ in $`\mathbb C`$, since ring homomorphisms preserve natural numbers. For $`z=x+iy`$ with $`x,y\in\mathbb R`$, the left side is the complex image of $`x^2+y^2=|z|^2`$. Taking real parts gives $`|z|^2=g`$ in $`\mathbb R`$, as claimed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L50-L51)

```lean
lemma norm_map_star_piG_sq : ‖σ (star (D.piG : P.K).1)‖ ^ 2 = D.gProd := by
  simpa [-RingHom.coe_comp, gProd, sq] using! congr(‖σ.toRingHom.comp (star P.K.val.1) $D.norm_piG‖)
```
