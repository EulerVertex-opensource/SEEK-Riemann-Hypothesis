---
type: theorem
title: "Lebesgue measure on R^n: products, translations and linear changes of variables"
status: draft
source:
  kind: textbook
  paper_id: folland_real_analysis
  location: "Theorems 2.42, 2.44 and Corollary 2.46, §2.6 (PDF pp. 104, 108-109); definition of m^n, §2.6 (PDF p. 102); Cor. 1.6 (PDF p. 43); Exercise 2.45 (PDF p. 101)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`m_n`$ denote Lebesgue measure on $`\mathbb R^n`$, $`n\ge0`$ (for $`n=0`$ it is the unit point mass).

1. (Products.) For $`n,k\ge0`$, the Borel $`\sigma`$-algebra of $`\mathbb R^{n+k}=\mathbb R^n\times\mathbb R^k`$ is the product of the Borel $`\sigma`$-algebras of $`\mathbb R^n`$ and $`\mathbb R^k`$, and on it $`m_{n+k}`$ coincides with the product measure $`m_n\otimes m_k`$.

2. (Translations and linear maps.) Let $`T\colon\mathbb R^n\to\mathbb R^n`$ be an invertible real-linear map and let $`c\in\mathbb R^n`$. If $`f\colon\mathbb R^n\to\mathbb C`$ is Borel (respectively Lebesgue) measurable, so is $`x\mapsto f(Tx+c)`$. If moreover $`f\ge0`$ or $`f\in L^1(m_n)`$, then

```math
\int_{\mathbb R^n}f(x)\,dm_n(x)=|\det T|\int_{\mathbb R^n}f(Tx+c)\,dm_n(x),
```

and in the integrable case $`x\mapsto f(Tx+c)`$ is integrable. In particular Lebesgue measure is invariant under translations and under every linear map with $`|\det T|=1`$, for example every orthogonal map.
