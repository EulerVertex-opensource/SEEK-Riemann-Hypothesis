---
type: theorem
title: "Natural algebraic Hodge–Tate comparison for smooth proper schemes"
status: draft
source:
  kind: paper
  paper_id: faltings_padic_hodge_1988
  location: "Introduction §1(b), p. 255 (PDF p. 2); Chapter III, §4(c), Theorem 4.1, p. 298 (PDF p. 45), with D empty (checked 2026-12-01)"
depends_on: []
uses_definitions: ["lib_faltings_hodge_tate_base"]
tags: [published_premise, batch13_source_registration]
---

## Statement

For $`X/K`$ smooth proper in the [source base setting](../definitions/lib_faltings_hodge_tate_base.md), there is a natural $`G_K`$-equivariant isomorphism

```math
H^n_{\mathrm{et}}(X_{\bar K},\mathbb Q_p)\otimes_{\mathbb Q_p}C\simeq\bigoplus_{a+b=n} H^a(X,\Omega^b_{X/K})\otimes_K C(-b).
```

It is natural for pullbacks of smooth proper $`K`$-schemes. No good reduction hypothesis is required. The formula is the one in the Introduction, §1(b), p. 255. Theorem 4.1, p. 298, is the open-variety version and specializes to this statement with empty divisor; its display prints the twist as $`(-a)`$, a misprint for $`(-b)`$.

## Source scope

Own-word extraction from the cited location; source-faithfulness and approval remain pending.

Corrected in place (citation check round 9, 2026-12-01; tools/citation-check/NODE_ISSUES.md): wording only; the formula is now cited from the Introduction, §1(b), p. 255, and the misprint $`(-a)`$ for $`(-b)`$ in the display of Theorem 4.1 is recorded.
