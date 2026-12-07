---
type: theorem
title: "Transitivity of quotient integrals (integration in stages)"
status: draft
source:
  kind: textbook
  paper_id: bourbaki_integration
  location: "Ch. VII, §2, No. 8 (A transitivity property), setting p. INT VII.45 (PDF p. 51), Proposition 12 and Corollary 1 a), p. VII.47 (PDF p. 53); Corollary 1 b), c), p. VII.48 (PDF p. 54); quotient measure μ/β: No. 2, Prop. 4 and Def. 1, p. VII.31 (PDF p. 37)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a locally compact group and let $`K\subseteq H\subseteq G`$ be closed subgroups whose modular functions satisfy $`\Delta_G|_H=\Delta_H`$ and $`\Delta_H|_K=\Delta_K`$. Fix left Haar measures on $`G`$, $`H`$ and $`K`$, and let $`\mu_{G/H}`$, $`\mu_{G/K}`$ and $`\mu_{H/K}`$ be the invariant measures on the coset spaces normalized by Weil's formula, so that for all compactly supported continuous $`f`$

```math
\int_G f(x)\,dx=\int_{G/H}\int_H f(xh)\,dh\,d\mu_{G/H}(xH),
```

and similarly for $`K\subseteq G`$ and $`K\subseteq H`$. Then for every compactly supported continuous function $`\varphi`$ on $`G/K`$, and more generally for every $`\mu_{G/K}`$-integrable $`\varphi`$,

```math
\int_{G/K}\varphi\,d\mu_{G/K}=\int_{G/H}\int_{H/K}\varphi(xhK)\,d\mu_{H/K}(hK)\,d\mu_{G/H}(xH),
```

where for $`\mu_{G/H}`$-almost every $`xH`$ the inner integral exists and does not depend on the representative $`x`$. In particular, if $`K\subseteq H`$ are discrete subgroups of $`G`$ with counting measures, then for every $`\mu_{G/K}`$-integrable $`\varphi`$

```math
\int_{G/K}\varphi\,d\mu_{G/K}=\int_{G/H}\sum_{h\in H/K}\varphi(xhK)\,d\mu_{G/H}(xH).
```
