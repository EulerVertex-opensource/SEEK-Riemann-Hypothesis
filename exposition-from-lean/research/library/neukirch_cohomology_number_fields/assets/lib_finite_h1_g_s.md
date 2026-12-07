---
type: theorem
title: "Finiteness of first cohomology with restricted ramification"
status: draft
source:
  kind: textbook
  paper_id: neukirch_cohomology_number_fields
  location: "Theorem (10.2.4) (case i = 1, c = all finite groups), X §2, p. 622 (PDF p. 636); notation G_S(c), omission of c: p. 618 (PDF p. 632); weaker version with #A ∈ IN(S): Theorem (8.3.20)(ii), VIII §3, p. 464 (PDF p. 478) [2nd edition, electronic version 2.3 (2020)]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field, $`S`$ a finite set of places of $`K`$ containing the archimedean places, $`K_S`$ the maximal extension of $`K`$ (in a fixed algebraic closure) unramified outside $`S`$, and $`G_S=\mathrm{Gal}(K_S/K)`$ with its profinite topology. For every finite discrete $`G_S`$-module $`M`$ (on which $`G_S`$ acts continuously), the continuous cohomology group $`H^1(G_S,M)`$ is finite.
