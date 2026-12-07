---
type: definition
title: "The de Rham period field $B_{\\mathrm{dR}}$, its element $t$ and its filtration"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "n° 1.5.4-1.5.5, pp. 72-73 (PDF pp. 15-16); Galois action n° 1.5.7, p. 74 (PDF p. 17)"
depends_on: [lib_bdr_plus]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime and let $`B_{\mathrm{dR}}^+`$ be the positive de Rham period ring, a complete discrete valuation ring. The de Rham period field is its fraction field

```math
B_{\mathrm{dR}}=\mathrm{Frac}B_{\mathrm{dR}}^+,
```

with the action of $`G_{\mathbb Q_p}`$ extended from $`B_{\mathrm{dR}}^+`$. Let $`\varepsilon=(1,\zeta_p,\zeta_{p^2},\dots)\in\mathcal O_C^\flat`$ be given by a compatible system of $`p`$-power roots of unity with $`\zeta_p\ne1`$, and let

```math
t=\log[\varepsilon]=\sum_{n\ge1}(-1)^{n+1}\frac{([\varepsilon]-1)^n}{n}\in B_{\mathrm{dR}}^+,
```

the series converging in $`B_{\mathrm{dR}}^+`$. Then $`t`$ is a uniformizer of $`B_{\mathrm{dR}}^+`$; in particular $`t\ne0`$, so $`t`$ is a unit of $`B_{\mathrm{dR}}`$, and $`B_{\mathrm{dR}}=B_{\mathrm{dR}}^+[1/t]`$. The de Rham filtration of $`B_{\mathrm{dR}}`$ is the decreasing, exhaustive and separated filtration by $`B_{\mathrm{dR}}^+`$-submodules

```math
\mathrm{Fil}^iB_{\mathrm{dR}}=t^iB_{\mathrm{dR}}^+\qquad(i\in\mathbb Z),
```

where $`t^i`$ is the integer power in $`B_{\mathrm{dR}}^\times`$. It does not depend on the choice of $`\varepsilon`$, and $`\mathrm{Fil}^0B_{\mathrm{dR}}=B_{\mathrm{dR}}^+`$.
