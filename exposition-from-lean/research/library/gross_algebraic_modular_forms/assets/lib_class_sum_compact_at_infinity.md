---
type: theorem
title: "Class set and class-sum formula for a group compact at infinity"
status: draft
source:
  kind: paper
  paper_id: gross_algebraic_modular_forms
  location: "Prop. 1.4 (3),(4), p. 63 (PDF p. 3) with proof p. 64; Prop. 4.3 and (4.4), p. 69 (PDF p. 9); (6.2), p. 71 (PDF p. 11); (11.2)–(11.3), p. 80 (PDF p. 20). The integral formula with vol(U) is not in the source."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a connected reductive group over $`\mathbb Q`$ such that $`G(\mathbb R)`$ is compact, let $`\mathbb A_f`$ be the finite adeles of $`\mathbb Q`$, and let $`U\subseteq G(\mathbb A_f)`$ be an open compact subgroup. Then $`G(\mathbb Q)`$ is a discrete subgroup of $`G(\mathbb A_f)`$, the double coset set $`G(\mathbb Q)\backslash G(\mathbb A_f)/U`$ is finite, and for representatives $`g_1,\dots,g_h`$ of it the groups $`\Gamma_i=G(\mathbb Q)\cap g_iUg_i^{-1}`$ are finite. Fix a Haar measure $`dg`$ on $`G(\mathbb A_f)`$ and give $`G(\mathbb Q)\backslash G(\mathbb A_f)`$ the quotient of $`dg`$ by counting measure on $`G(\mathbb Q)`$. Then for every function $`f`$ on $`G(\mathbb Q)\backslash G(\mathbb A_f)`$ that is right invariant under $`U`$,
```math
\int_{G(\mathbb Q)\backslash G(\mathbb A_f)}f(g)\,dg=\mathrm{vol}(U)\sum_{i=1}^{h}\frac{f(g_i)}{\#\Gamma_i}.
```
In particular $`\mathrm{vol}(G(\mathbb Q)\backslash G(\mathbb A_f))=\mathrm{vol}(U)\sum_i1/\#\Gamma_i`$, and the natural inner product on such functions is $`\langle f,f'\rangle=\sum_if(g_i)\overline{f'(g_i)}/\#\Gamma_i`$.
