---
type: proposition
title: Relative duality and étale normalization for smooth proper correspondences
status: draft
source:
  kind: paper
  paper_id: kondyrev_prikhodko_correspondences
  location: "p. 498 (PDF p. 2), paragraph before Definition 1.2; Definition 1.3, Remark 1.5 and the local-term paragraph after it, p. 499 (PDF p. 3) (checked 2026-12-01)"
depends_on: []
uses_definitions: [lib_kp_lax_correspondence, lib_kp_transverse_coincidences]
tags: [published_premise, batch13_source_registration, coherent_duality]
---

## Statement

Let $`k`$ be algebraically closed and let $`g,f:Y\to X`$ be a [correspondence of smooth proper](../definitions/lib_kp_lax_correspondence.md) $`k`$-schemes. The derived pushforward $`Rg_*`$ has a right adjoint $`g^!`$, and with $`\omega_g=g^!\mathcal O_X`$ there is a natural equivalence

```math
g^!E\simeq Lg^*E\otimes^{\mathbf L}\omega_g.
```

A [lax coefficient map](../definitions/lib_kp_lax_correspondence.md) $`b:Lf^*E\to g^!E`$ induces an endomorphism of $`R\Gamma(X,E)`$ by pullback along $`f`$, application of $`b`$, and the counit $`Rg_*g^!E\to E`$. If $`g`$ is [étale at every coincidence](../definitions/lib_kp_transverse_coincidences.md) of $`(g,f)`$, then $`\omega_g`$ has its canonical trivialization on that coincidence scheme, giving the local map $`b_y:E_{f(y)}\to E_{g(y)}`$ used in the trace formula.

## Source scope

This is the source's explicit relative-duality formula and local normalization, in its smooth proper setting. It does not additionally assert a normalized identification of $`g^!\mathcal O_X`$ with a quotient of canonical bundles. The latter identification and its compatibility with a chosen differential-form trace need their own justification if an application uses them.
