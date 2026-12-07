---
type: theorem
title: "Landherr's theorem: Hasse principle for Hermitian forms"
status: draft
source:
  kind: paper
  paper_id: landherr_aquivalenz_hermitescher
  location: "p. 247 (PDF p. 3), unnumbered (the note has no numbered theorems); invariants defined on p. 246 (PDF p. 2)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a number field and $`E/F`$ a quadratic extension with nontrivial automorphism $`x\mapsto\bar x`$. Let $`h`$ and $`h'`$ be nondegenerate Hermitian forms, with respect to $`x\mapsto\bar x`$, on $`n`$-dimensional $`E`$-vector spaces $`V`$ and $`V'`$. For a place $`v`$ of $`F`$ put $`E_v=E\otimes_FF_v`$, and let $`h_v`$ and $`h'_v`$ be the extended Hermitian forms on the free $`E_v`$-modules $`V\otimes_FF_v`$ and $`V'\otimes_FF_v`$. Then $`h`$ and $`h'`$ are isometric over $`E`$ if and only if $`h_v`$ and $`h'_v`$ are isometric over $`E_v`$ for every place $`v`$ of $`F`$.

Equivalently, the isometry class of $`h`$ is determined by $`n`$, by the class of its determinant in $`F^\times/N_{E/F}(E^\times)`$, and by its signatures at the real places of $`F`$ that become complex in $`E`$.
