---
type: theorem
title: "Dimension of the local Bloch–Kato group $H^1_f$"
status: draft
source:
  kind: paper
  paper_id: bloch_lfunctions_tamagawa_numbers
  location: "§3, Corollary 3.8.4, p. 355 (PDF p. 23); filtration (3.6), p. 353 (PDF p. 21); B⁺_DR, B_DR, (B_DR)^i (1.14)-(1.15.1), p. 339 (PDF p. 7)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`K`$ be a finite extension of $`\mathbb Q_p`$ with absolute Galois group $`G_K`$, and let $`V`$ be a finite-dimensional $`\mathbb Q_p`$-vector space with a continuous linear action of $`G_K`$ that is de Rham. Let $`B_{\mathrm{cris}}`$ be Fontaine's crystalline period ring. Let $`H^i(K,-)`$ denote continuous cochain cohomology of $`G_K`$, and put
```math
H^1_f(K,V)=\ker\bigl(H^1(K,V)\to H^1(K,B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V)\bigr).
```
Let $`B_{\mathrm{dR}}`$ be [Fontaine's de Rham period field](../../fontaine_corps_periodes_padiques/definitions/lib_bdr.md), let $`B_{\mathrm{dR}}^+`$ be its valuation ring, and let $`t`$ be a uniformizer of that ring. Let $`D_{\mathrm{dR}}(V)=(B_{\mathrm{dR}}\otimes_{\mathbb Q_p}V)^{G_K}`$ with its Hodge filtration $`\mathrm{Fil}^iD_{\mathrm{dR}}(V)=(t^iB_{\mathrm{dR}}^+\otimes_{\mathbb Q_p}V)^{G_K}`$. Then
```math
\dim_{\mathbb Q_p}H^1_f(K,V)=\dim_{\mathbb Q_p}\bigl(D_{\mathrm{dR}}(V)/\mathrm{Fil}^0D_{\mathrm{dR}}(V)\bigr)+\dim_{\mathbb Q_p}H^0(K,V).
```
