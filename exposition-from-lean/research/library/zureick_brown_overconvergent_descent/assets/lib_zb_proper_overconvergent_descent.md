---
type: theorem
title: "Proper hyperdescent for locally finitely presented overconvergent modules"
status: draft
source:
  kind: paper
  paper_id: zureick_brown_overconvergent_descent
  location: "Theorem 1.1(ii), §1, p. 2 (PDF p. 2); proof §5.21, p. 24; goodness caveat §5 intro, p. 16; Definition 4.22, p. 15 (arXiv v4) (checked 2026-12-01)"
depends_on: []
uses_definitions: ["lib_zb_overconvergent_base", "lib_zb_overconvergent_site", "lib_zb_overconvergent_modules_descent"]
tags: [published_premise, batch13_source_registration]
---

## Statement

Under the [source base conventions](../definitions/lib_zb_overconvergent_base.md), [proper hypercovers](../definitions/lib_zb_overconvergent_modules_descent.md) of varieties have [cohomological descent](../definitions/lib_zb_overconvergent_modules_descent.md) for [locally finitely presented modules](../definitions/lib_zb_overconvergent_modules_descent.md) on the good overconvergent site $`\mathrm{AN}^\dagger_g(X)`$, the full subcategory of the [overconvergent site](../definitions/lib_zb_overconvergent_site.md) on the objects $`(U,V)`$ such that every point of the tube $`]U[_V`$ has an affinoid neighbourhood in $`V`$ (Definition 4.22, p. 15). Thus for [such a hypercover](../definitions/lib_zb_overconvergent_modules_descent.md) $`p:X_\bullet\to X`$ and module $`E`$, the canonical unit $`E\to Rp_*p^*E`$ is an isomorphism. This has no slope restriction.

## Source scope

Own-word extraction from the cited location; source-faithfulness and approval remain pending.

Corrected in place (citation check round 9, 2026-12-01; tools/citation-check/NODE_ISSUES.md): the statement now restricts to the good overconvergent site, because Theorem 1.1's display leaves goodness implicit, while §5, p. 16, says "The full proof fails without the goodness assumption" and the proof (§5.19–5.21) uses good realizations.
