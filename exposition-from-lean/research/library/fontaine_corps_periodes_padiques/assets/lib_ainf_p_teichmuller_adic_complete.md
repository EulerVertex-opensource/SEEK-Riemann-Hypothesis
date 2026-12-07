---
type: proposition
title: "A_inf is complete for the (p,[ϖ])-adic topology"
status: draft
source:
  kind: paper
  paper_id: fontaine_corps_periodes_padiques
  location: "n° 1.2.2, p. 63 (PDF p. 6) (A_inf(V/Λ) = (p, Ker θ)-adic completion) with n° 1.2.4 e), p. 65 (PDF p. 8) (A_inf(V/W) ≅ W(R_V)); n° 1.3.3, p. 66 (PDF p. 9); n° 4.3.1-4.3.2, p. 87 (PDF p. 30) (ξ = p − [u_0])"
depends_on: []
uses_definitions: [lib_ainf, lib_tilt_oc]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`C=\mathbb C_p`$ with ring of integers $`\mathcal O_C`$, let $`\mathcal O_C^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$ be its tilt, a complete valuation ring of characteristic $`p`$, and let $`A_{\inf}=W(\mathcal O_C^\flat)`$ be its ring of $`p`$-typical Witt vectors, with Teichmüller lifts $`[x]`$. Let $`\varpi\in\mathcal O_C^\flat`$ be a nonzero element that is not a unit, and let $`J=(p,[\varpi])\subseteq A_{\inf}`$. Then $`A_{\inf}`$ is $`J`$-adically separated and complete: the canonical map

```math
A_{\inf}\longrightarrow\varprojlim_{k\ge1}A_{\inf}/J^k
```

is an isomorphism of rings. In particular $`\bigcap_{k\ge1}J^k=0`$, and for every sequence $`(a_k)_{k\ge0}`$ in $`A_{\inf}`$ with $`a_{k+1}-a_k\in J^k`$ for all $`k`$ there is $`a\in A_{\inf}`$ with $`a-a_k\in J^k`$ for all $`k`$.
