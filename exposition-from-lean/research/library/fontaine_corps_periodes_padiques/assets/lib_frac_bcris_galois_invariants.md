---
type: theorem
title: "Galois invariants of $B_{\\mathrm{cris}}$ and of its fraction field"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "Not stated in Exposé II. Ingredients: n° 4.1.3, pp. 83-84 (PDF pp. 26-27) (B_cris → K ⊗_{K_0} B_cris → B_dR injective); n° 4.3.1, p. 87 (PDF p. 30) (Fr(B_cris) ⊂ B_dR); n° 1.5.7, p. 74 (PDF p. 17) (B_dR^{G} = K)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a finite extension of $`\mathbb Q_p`$ with residue field $`k`$, and let $`K_0=W(k)[1/p]`$ be its maximal unramified subextension, embedded in [Fontaine's crystalline period ring](../../colmez_theorie_iwasawa_representations/definitions/lib_colmez_bcris_bmax_rings.md) $`B_{\mathrm{cris}}`$ through $`W(k)\subset W(\mathcal O_C^\flat)=A_{\inf}`$, where $`\mathcal O_C^\flat`$ is the [tilt of the ring of integers](../definitions/lib_tilt_oc.md) of $`C=\mathbb C_p`$. Then $`B_{\mathrm{cris}}`$ is a domain and
```math
B_{\mathrm{cris}}^{G_K}=(\mathrm{Frac}B_{\mathrm{cris}})^{G_K}=K_0 .
```
