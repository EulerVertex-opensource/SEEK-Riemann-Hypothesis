---
type: theorem
title: "Existence and uniqueness of Haar measure"
status: draft
source:
  kind: textbook
  paper_id: deitmar_harmonic_analysis
  location: "§1.3, Theorem 1.3.5, p. 8 (PDF p. 19); definitions of Radon measure and left invariance, pp. 7-8 (PDF pp. 18-19); locally compact group, §1.2, p. 5 (PDF p. 16)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a locally compact Hausdorff group. There exists a nonzero Radon measure $`\mu`$ on $`G`$ that is invariant under left translations, $`\mu(xA)=\mu(A)`$ for all $`x\in G`$ and Borel sets $`A`$, and every other such measure is a positive scalar multiple of $`\mu`$. Consequently, if $`\phi:G\to G'`$ is an isomorphism of locally compact groups (a group isomorphism that is a homeomorphism), then the image measure $`\phi_*\mu`$ is a left Haar measure on $`G'`$, hence a positive multiple of any given left Haar measure on $`G'`$.
