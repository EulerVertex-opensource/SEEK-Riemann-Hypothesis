---
type: theorem
title: "Dedekind's theorem on the different"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. III, Thm. (2.6), p. 199 (PDF p. 213); standing hypotheses of III §2, p. 194 (PDF p. 208); tamely ramified: Ch. II, Def. (7.6), p. 154, and p. 155 (PDF p. 169-170)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a finite extension of number fields with rings of integers $`\mathcal O_L\supseteq\mathcal O_K`$, and let $`\mathfrak D_{L/K}`$ be the different of $`\mathcal O_L`$ over $`\mathcal O_K`$. Let $`\mathfrak P`$ be a nonzero prime ideal of $`\mathcal O_L`$, let $`\mathfrak p=\mathfrak P\cap\mathcal O_K`$, and let $`e=e(\mathfrak P|\mathfrak p)`$ be the ramification index. Then $`\mathfrak P^{e-1}`$ divides $`\mathfrak D_{L/K}`$, and $`\mathfrak P^{e}`$ divides $`\mathfrak D_{L/K}`$ if and only if the characteristic of the residue field $`\mathcal O_L/\mathfrak P`$ divides $`e`$. In particular $`\mathfrak P`$ divides $`\mathfrak D_{L/K}`$ if and only if $`\mathfrak P`$ is ramified over $`K`$.
