---
type: definition
title: "Module of an automorphism and of a unit of a locally compact ring"
status: draft
source:
  kind: textbook
  paper_id: weil_basic_number_theory
  location: "Chap. I, §2, formula (2), p. 3 (PDF p. 20); module of x ↦ ax and mod_K(0) = 0, p. 4 (PDF p. 21)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a locally compact abelian group with a Haar measure $`\mu`$, and let $`\alpha`$ be a topological automorphism of $`G`$. Then $`X\mapsto\mu(\alpha X)`$ is again a Haar measure on $`G`$, so there is a unique real number $`\mathrm{mod}_G(\alpha)>0`$, the module of $`\alpha`$, such that

```math
\mu(\alpha X)=\mathrm{mod}_G(\alpha)\,\mu(X)
```

for every Borel set $`X\subseteq G`$. It does not depend on the choice of $`\mu`$, and for every topological automorphism $`\beta`$ of $`G`$ one has $`\mathrm{mod}_G(\alpha\beta)=\mathrm{mod}_G(\alpha)\mathrm{mod}_G(\beta)`$.

Let $`R`$ be a locally compact (Hausdorff) topological ring. For a unit $`a\in R^\times`$, multiplication $`x\mapsto ax`$ is a topological automorphism of the additive group of $`R`$, and the module of $`a`$ is

```math
\mathrm{mod}_R(a)=\mathrm{mod}_{(R,+)}(x\mapsto ax),\qquad\text{so}\qquad \mu(aX)=\mathrm{mod}_R(a)\,\mu(X).
```

Thus $`\mathrm{mod}_R\colon R^\times\to\mathbb R_{>0}`$ is a homomorphism. When $`R`$ is a non-discrete locally compact field one puts $`\mathrm{mod}_R(0)=0`$. In terms of image measures, $`(m_a)_*\mu=\mathrm{mod}_R(a)^{-1}\mu`$, where $`m_a(x)=ax`$.
