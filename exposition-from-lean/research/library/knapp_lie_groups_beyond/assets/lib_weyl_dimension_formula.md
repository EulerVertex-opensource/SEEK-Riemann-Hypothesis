---
type: theorem
title: "Weyl dimension formula"
status: draft
source:
  kind: textbook
  paper_id: knapp_lie_groups_beyond
  location: "Theorem 5.84 (Weyl Dimension Formula), §V.6, p. 323 (PDF p. 341), for complex semisimple Lie algebras; inner-product convention §V.2, p. 279 (PDF p. 297); compact-group setting: Theorem 5.110 (Theorem of the Highest Weight) p. 335 (PDF p. 353), its proof and the reduction to [g, g] on pp. 336-337 (PDF pp. 354-355) [2nd edition]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a compact connected Lie group with maximal torus $`T`$, let $`\mathfrak t`$ be the Lie algebra of $`T`$, let $`\mathfrak g`$ be the Lie algebra of $`G`$, let $`\Delta\subseteq i\mathfrak t^*`$ be the set of roots of $`(\mathfrak g_{\mathbb C},\mathfrak t_{\mathbb C})`$ with a chosen positive system $`\Delta^+`$, let $`\delta=\frac12\sum_{\alpha\in\Delta^+}\alpha`$, and let $`\langle\cdot,\cdot\rangle`$ be the inner product induced by a $`G`$-invariant inner product on $`\mathfrak g`$. If $`\lambda`$ is a dominant analytically integral weight, the irreducible finite-dimensional representation of $`G`$ with highest weight $`\lambda`$ has dimension

```math
\dim V_\lambda=\prod_{\alpha\in\Delta^+}\frac{\langle\lambda+\delta,\alpha\rangle}{\langle\delta,\alpha\rangle}.
```

For $`G=\mathrm U(N)`$ with $`T`$ the diagonal torus, the highest weights are the integer sequences $`m_1\ge m_2\ge\dots\ge m_N`$ (the character $`\mathrm{diag}(z_1,\dots,z_N)\mapsto\prod_jz_j^{m_j}`$), and the formula reads

```math
\dim V_m=\prod_{1\le i< j\le N}\frac{m_i-m_j+j-i}{j-i}.
```
