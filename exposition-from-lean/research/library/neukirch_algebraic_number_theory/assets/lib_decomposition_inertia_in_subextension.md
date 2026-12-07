---
type: theorem
title: "Decomposition and inertia groups in a subextension"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. I, Prop. (9.3) and its proof, p. 55-56 (PDF p. 71-72) (#G_𝔓 = ef); Ch. I, Def. (9.5) and Prop. (9.6), p. 57 (PDF p. 73) (#I_𝔓 = e); intersections: Ch. II, Prop. (9.5), p. 170 (PDF p. 185), valuation form"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`N/K`$ be a finite Galois extension of number fields with group $`G`$, let $`L`$ be an intermediate field and $`H=\mathrm{Gal}(N/L)`$. Let $`\mathfrak P`$ be a nonzero prime of $`\mathcal O_N`$, $`\mathfrak P_L=\mathfrak P\cap\mathcal O_L`$ and $`\mathfrak p=\mathfrak P\cap\mathcal O_K`$. Let $`G_{\mathfrak P}=\{\sigma\in G:\sigma\mathfrak P=\mathfrak P\}`$ and $`I_{\mathfrak P}=\{\sigma\in G_{\mathfrak P}:\sigma x\equiv x\pmod{\mathfrak P}\text{ for all }x\in\mathcal O_N\}`$ be the decomposition and inertia groups. Then $`\#G_{\mathfrak P}=e(\mathfrak P|\mathfrak p)f(\mathfrak P|\mathfrak p)`$ and $`\#I_{\mathfrak P}=e(\mathfrak P|\mathfrak p)`$, and the decomposition and inertia groups of $`\mathfrak P`$ for $`N/L`$ are $`G_{\mathfrak P}\cap H`$ and $`I_{\mathfrak P}\cap H`$. Consequently, by multiplicativity of $`e`$ and $`f`$ in towers,

```math
[G_{\mathfrak P}:G_{\mathfrak P}\cap H]=e(\mathfrak P_L|\mathfrak p)f(\mathfrak P_L|\mathfrak p),\qquad[I_{\mathfrak P}:I_{\mathfrak P}\cap H]=e(\mathfrak P_L|\mathfrak p).
```

In particular, $`I_{\mathfrak P}\subseteq H`$ implies $`e(\mathfrak P_L|\mathfrak p)=1`$, and $`G_{\mathfrak P}\subseteq H`$ implies $`e(\mathfrak P_L|\mathfrak p)=f(\mathfrak P_L|\mathfrak p)=1`$.
