---
type: definition
title: "Fontaine's ring $A_{\\inf}=W(\\mathcal O_C^\\flat)$"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "n° 1.2.2, p. 63 (PDF p. 6) (W(R_V), Teichmüller lifts, p-adic completeness); n° 1.2.4 e) p. 65 (PDF p. 8) and n° 1.3.3 p. 66 (PDF p. 9) (A_inf = W_{O_K}(R)); n° 2.3.3 p. 78 (PDF p. 21) (W(R) integral); n° 5.1.2 p. 90 (PDF p. 33) (Frobenius bijective); n° 2.3.1 p. 78 (PDF p. 21) (G-action commuting with φ, on B_cris^+)"
depends_on: [lib_tilt_oc]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime and let $`\mathcal O_C^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$ be the tilt of the ring of integers of $`C=\mathbb C_p`$. Fontaine's ring is

```math
A_{\inf}=W(\mathcal O_C^\flat),
```

the ring of $`p`$-typical Witt vectors of $`\mathcal O_C^\flat`$. Since $`\mathcal O_C^\flat`$ is perfect of characteristic $`p`$, every element of $`A_{\inf}`$ can be written uniquely as $`\sum_{n\ge0}p^n[x_n]`$ with $`x_n\in\mathcal O_C^\flat`$, where $`[x]`$ denotes the Teichmüller lift of $`x`$; $`A_{\inf}`$ is $`p`$-torsion free and $`p`$-adically complete with $`A_{\inf}/pA_{\inf}=\mathcal O_C^\flat`$. The Witt vector Frobenius $`\varphi\bigl(\sum p^n[x_n]\bigr)=\sum p^n[x_n^p]`$ is a ring automorphism of $`A_{\inf}`$, and $`G_{\mathbb Q_p}=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ acts on $`A_{\inf}`$ by ring automorphisms through its action on $`\mathcal O_C`$, commuting with $`\varphi`$.
