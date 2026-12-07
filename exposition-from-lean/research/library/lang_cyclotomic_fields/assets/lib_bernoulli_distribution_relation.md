---
type: theorem
title: "Distribution relation for the periodic Bernoulli functions"
status: draft
source:
  kind: textbook
  paper_id: lang_cyclotomic_fields
  location: "Ch. 2, §2 (Bernoulli Numbers), formulas B 3 and B 4, pp. 35-36 (PDF pp. 51-52)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`B_k(X)`$ be the Bernoulli polynomials, defined by

```math
\frac{t\,e^{Xt}}{e^t-1}=\sum_{k\ge0}B_k(X)\frac{t^k}{k!},
```

so that $`B_1(X)=X-\tfrac12`$, and for real $`x`$ let $`\overline B_k(x)=B_k(\{x\})`$, where $`\{x\}=x-\lfloor x\rfloor`$ is the fractional part. Then for every integer $`k\ge1`$, every integer $`N\ge1`$ and every real $`x`$,

```math
\sum_{j=0}^{N-1}\overline B_k\!\left(x+\frac jN\right)=N^{1-k}\,\overline B_k(Nx).
```

In particular the sawtooth function $`\overline B_1(x)=\{x\}-\tfrac12`$ satisfies $`\sum_{j=0}^{N-1}\overline B_1(x+j/N)=\overline B_1(Nx)`$.
