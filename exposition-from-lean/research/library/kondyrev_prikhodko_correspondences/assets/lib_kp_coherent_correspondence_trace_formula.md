---
type: theorem
title: "Holomorphic Atiyah–Bott trace formula for correspondences"
status: draft
source:
  kind: paper
  paper_id: kondyrev_prikhodko_correspondences
  location: "Theorem 1.6, §1, p. 500 (PDF p. 4); local terms set up after Remark 1.5, p. 499 (PDF p. 3); transversality Definition 3.1, p. 508 (PDF p. 12) (checked 2026-12-01)"
depends_on: []
uses_definitions: ["lib_kp_lax_correspondence", "lib_kp_transverse_coincidences"]
tags: [published_premise, batch13_source_registration]
---

## Statement

Let $`k`$ be algebraically closed and let $`g,f:Y\to X`$ be a [correspondence](../definitions/lib_kp_lax_correspondence.md) of smooth proper $`k`$-schemes, [transverse to the diagonal](../definitions/lib_kp_transverse_coincidences.md), with $`g`$ [étale at each coincidence](../definitions/lib_kp_transverse_coincidences.md). For [perfect](../definitions/lib_kp_lax_correspondence.md) $`E`$ and $`b:Lf^*E\to g^!E`$, the Lefschetz number $`L(E,b)`$ is given by

```math
L(E,b)=\sum_{f(y)=g(y)}\frac{\mathrm{str}(b_y)}{\det(1-df_y\circ(dg_y)^{-1})}.
```

The local map $`b_y`$ uses the canonical étale trivialization of $`g^!`$ at the coincidence. Neither global étaleness of $`g`$ nor a closed-immersion condition on $`(g,f)`$ is assumed.

## Source scope

Own-word extraction from the cited location; source-faithfulness and approval remain pending.
