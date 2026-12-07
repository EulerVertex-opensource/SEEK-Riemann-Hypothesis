---
type: theorem
title: "Fundamental exact sequence of p-adic Hodge theory"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "Théorème 5.3.7 iii) (case r = 0), n° 5.3.7, p. 100 (PDF p. 43), proof p. 101 (PDF p. 44); announced in n° 0.2, p. 60 (PDF p. 3); Fil^r B_cris = B_cris ∩ Fil^r B_dR by n° 5.1.1, p. 89 (PDF p. 32)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`B_{\mathrm{dR}}`$ be the [de Rham period field](../definitions/lib_bdr.md) and $`B_{\mathrm{dR}}^+`$ its [positive period ring](../definitions/lib_bdr_plus.md). Let $`B_{\mathrm{cris}}`$ be Fontaine's crystalline period ring, with its Frobenius $`\varphi`$ and its $`G_{\mathbb Q_p}`$-equivariant injection $`B_{\mathrm{cris}}\hookrightarrow B_{\mathrm{dR}}`$, through which we regard $`B_{\mathrm{cris}}`$ as a subring of $`B_{\mathrm{dR}}`$. Then
```math
B_{\mathrm{cris}}^{\varphi=1}\cap B_{\mathrm{dR}}^+=\mathbb Q_p,
```
and more precisely the sequence
```math
0\longrightarrow\mathbb Q_p\longrightarrow B_{\mathrm{cris}}^{\varphi=1}\longrightarrow B_{\mathrm{dR}}/B_{\mathrm{dR}}^+\longrightarrow0
```
is exact, where $`B_{\mathrm{cris}}^{\varphi=1}=\{b\in B_{\mathrm{cris}}:\varphi(b)=b\}`$.
