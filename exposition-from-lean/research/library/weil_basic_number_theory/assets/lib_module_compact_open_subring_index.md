---
type: theorem
title: "Module of a unit as an index in a compact open subring"
status: draft
source:
  kind: textbook
  paper_id: weil_basic_number_theory
  location: "Special cases only: Chap. I, §3, proof of Th. 5, p. 12 (PDF p. 29); Chap. I, §4, proof of Th. 6, p. 13 (PDF p. 30); Chap. II, §3, proof of Cor. of Prop. 9, p. 34 (PDF p. 51); definition (2), Chap. I, §2, p. 3 (PDF p. 20)"
depends_on: []
uses_definitions: [lib_module_locally_compact_ring]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`R`$ be a locally compact (Hausdorff) topological ring and let $`O\subseteq R`$ be a compact open subring. Let $`a\in O`$ be a unit of $`R`$. Then $`aO`$ is a compact open subgroup of $`O`$, the index $`[O:aO]`$ is finite, and the module of $`a`$ satisfies

```math
\mathrm{mod}_R(a)=[O:aO]^{-1}.
```

More generally, if $`\alpha`$ is a topological automorphism of a locally compact abelian group $`G`$ and $`U\subseteq G`$ is a compact open subgroup with $`\alpha(U)\subseteq U`$, then $`[U:\alpha(U)]`$ is finite and $`\mathrm{mod}_G(\alpha)=[U:\alpha(U)]^{-1}`$.
