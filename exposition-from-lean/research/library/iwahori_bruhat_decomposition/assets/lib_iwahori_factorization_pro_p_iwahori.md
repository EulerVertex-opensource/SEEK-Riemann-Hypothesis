---
type: theorem
title: "Iwahori factorization of the pro-$`p`$ Iwahori subgroup of $`\\mathrm{GL}_n`$"
status: draft
source:
  kind: paper
  paper_id: iwahori_bruhat_decomposition
  location: "Theorem 2.5, §2.3, p. 31 (PDF p. 28), with Proposition 2.4 (ii) on 𝔘_𝔓, 𝔅_𝔒, p. 29 (PDF p. 26); SL(2) case Proposition 2.1 (i), p. 29 (PDF p. 26). The pro-p version, uniqueness and GL_n are not stated."
depends_on: []
uses_definitions: [lib_pro_p_iwahori_gln]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a field with a discrete valuation, valuation ring $`\mathcal O`$ and maximal ideal $`\mathfrak p`$, let $`n\ge1`$, and let $`I(1)\subseteq\mathrm{GL}_n(F)`$ be the [pro-unipotent radical of the standard Iwahori subgroup](../definitions/lib_pro_p_iwahori_gln.md). Let $`N`$ be the group of upper unitriangular matrices and $`B^-`$ the group of invertible lower triangular matrices in $`\mathrm{GL}_n(F)`$. Then multiplication gives a bijection

```math
\bigl(I(1)\cap N\bigr)\times\bigl(I(1)\cap B^-\bigr)\longrightarrow I(1),
```

so every $`g\in I(1)`$ can be written uniquely as $`g=u\ell`$ with $`u\in I(1)`$ upper unitriangular and $`\ell\in I(1)`$ lower triangular. The same holds with the factors in the opposite order.
