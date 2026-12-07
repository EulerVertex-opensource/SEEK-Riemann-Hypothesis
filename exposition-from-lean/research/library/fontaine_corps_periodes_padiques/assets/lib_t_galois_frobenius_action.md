---
type: theorem
title: "Galois and Frobenius action on Fontaine's element t"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "n° 2.3.4, pp. 78-79 (PDF pp. 21-22) (t ∈ A_cris, φt = pt); n° 5.1.2, p. 90 (PDF p. 33); n° 1.5.4, p. 72 (PDF p. 15) and n° 1.4.1, p. 66 (PDF p. 9) (ℤ_p(1) and its identification); n° 2.3.1, p. 78 (PDF p. 21) (G-action by functoriality)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\varepsilon=(1,\zeta_p,\zeta_{p^2},\dots)`$ be a compatible system of $`p`$-power roots of unity with $`\zeta_p\ne1`$, viewed in $`\mathcal O_C^\flat`$, the [tilt of the ring of integers](../definitions/lib_tilt_oc.md) of $`C=\mathbb C_p`$. With $`[x]`$ denoting the [Teichmüller lift](../definitions/lib_ainf.md) of $`x\in\mathcal O_C^\flat`$, let $`t=\log[\varepsilon]=\sum_{n\ge1}(-1)^{n+1}([\varepsilon]-1)^n/n`$. Let $`A_{\mathrm{cris}}`$ and $`B_{\mathrm{cris}}`$ be [Fontaine's crystalline period rings](../../colmez_theorie_iwasawa_representations/definitions/lib_colmez_bcris_bmax_rings.md), and set $`B_{\mathrm{cris}}^+=A_{\mathrm{cris}}[1/p]`$ inside the [positive de Rham period ring](../definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$. Then $`t`$ is a nonzero element of $`B_{\mathrm{cris}}^+\subset B_{\mathrm{dR}}^+`$, and for every $`g\in G_{\mathbb Q_p}=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$,
```math
g(t)=\chi(g)\,t,\qquad \varphi(t)=p\,t,
```
where $`\chi\colon G_{\mathbb Q_p}\to\mathbb Z_p^\times`$ is the $`p`$-adic cyclotomic character and $`\varphi`$ is the Frobenius of $`B_{\mathrm{cris}}`$.
