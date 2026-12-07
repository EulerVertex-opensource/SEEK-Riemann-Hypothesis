---
type: theorem
title: "Irreducible characters of a product of finite groups"
status: draft
source:
  kind: textbook
  paper_id: serre_linear_representations
  location: "§3.2, Theorem 10 and the character formula just before it, p. 27 (PDF p. 35); proof continues p. 28 (PDF p. 36)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G_1`$ and $`G_2`$ be finite groups. For complex characters $`\chi_1`$ of $`G_1`$ and $`\chi_2`$ of $`G_2`$, let $`\chi_1\times\chi_2`$ be the function $`(g_1,g_2)\mapsto\chi_1(g_1)\chi_2(g_2)`$ on $`G_1\times G_2`$, which is the character of the tensor product of the corresponding representations. If $`\chi_1`$ and $`\chi_2`$ are irreducible, then $`\chi_1\times\chi_2`$ is an irreducible character of $`G_1\times G_2`$, and every irreducible character of $`G_1\times G_2`$ equals $`\chi_1\times\chi_2`$ for a unique pair of irreducible characters $`\chi_1`$ of $`G_1`$ and $`\chi_2`$ of $`G_2`$.
