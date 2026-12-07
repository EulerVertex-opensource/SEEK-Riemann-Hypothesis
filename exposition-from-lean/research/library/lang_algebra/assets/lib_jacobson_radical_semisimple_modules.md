---
type: theorem
title: "Semisimple modules and the Jacobson radical of a finite-dimensional algebra"
status: draft
source:
  kind: textbook
  paper_id: lang_algebra
  location: "Ch. XVII: §2 (SS 1-SS 3, Lemma 2.1, Prop. 2.2), pp. 645-646 (PDF pp. 654-655); Prop. 4.1, p. 651 (PDF p. 660); Theorem 6.1, p. 658 (PDF p. 667)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`R`$ be a ring with identity. A left $`R`$-module is *semisimple* if it is a direct sum of simple submodules.

1. A left $`R`$-module that is a sum (not necessarily direct) of simple submodules is semisimple. Every submodule of a semisimple module is semisimple.
2. Let $`k`$ be a field and let $`S`$ be a finite-dimensional $`k`$-algebra. Its Jacobson radical $`J(S)`$, the intersection of all maximal left ideals of $`S`$, is a two-sided ideal of $`S`$ and is nilpotent: $`J(S)^m=0`$ for some $`m\ge1`$.
3. If, in the situation of 2, $`J(S)=0`$, then every left $`S`$-module is semisimple, and, if $`S\ne0`$, $`S`$ is a semisimple ring (that is, $`S`$ is semisimple as a left module over itself).
