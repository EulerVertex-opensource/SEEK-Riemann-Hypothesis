---
type: theorem
title: "Galois invariants of $B_{\\mathrm{dR}}$ and of its graded pieces"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "n° 1.5.7, p. 74 (PDF p. 17)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$ inside $`\overline{\mathbb Q}_p`$, let $`G_K=\mathrm{Gal}(\overline{\mathbb Q}_p/K)`$, which acts on the [positive de Rham period ring](../definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$ and its [fraction field](../definitions/lib_bdr.md) $`B_{\mathrm{dR}}`$ compatibly with the inclusion $`\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}^+`$, and let $`t\in B_{\mathrm{dR}}^+`$ be Fontaine's uniformizer. Then
```math
B_{\mathrm{dR}}^{G_K}=(B_{\mathrm{dR}}^+)^{G_K}=K,
```
and for all integers $`i< j`$,
```math
\bigl(t^iB_{\mathrm{dR}}^+/t^jB_{\mathrm{dR}}^+\bigr)^{G_K}=\begin{cases}K&\text{if }i\le0< j,\\0&\text{otherwise,}\end{cases}
```
where in the first case $`K`$ is the image of $`K\subset B_{\mathrm{dR}}^+`$. Passing to the limit, $`(t^iB_{\mathrm{dR}}^+)^{G_K}`$ is $`K`$ for $`i\le0`$ and $`0`$ for $`i\ge1`$, and $`(B_{\mathrm{dR}}/t^jB_{\mathrm{dR}}^+)^{G_K}`$ is the image of $`K`$ for $`j\ge1`$ and $`0`$ for $`j\le0`$. The computation rests on Tate's theorem: $`H^0(G_K,\mathbb C_p(k))=0`$ and $`H^1_{\mathrm{cont}}(G_K,\mathbb C_p(k))=0`$ for $`k\ne0`$, while $`H^0(G_K,\mathbb C_p)=K`$.
