---
type: definition
title: "Fock space for the pair at all infinite places"
status: draft
depends_on: [grh_fock_space, grh_real_signs, grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PairFock"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "24-24"
  statement_hash: "3355213dba84"
  proof_hash: "ec50fef7d8c0"
---

## Statement

Let $`E`$ be a number field, let $`n`$ and $`n'`$ be finite index sets, and let $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign functions, with $`\mathbb Z^\times=\{-1,1\}`$. Let $`V_E^\infty`$ be the set of infinite places of $`E`$. Set $`I=V_E^\infty\times(n'\times n)`$ and $`\varepsilon_{(v,(i,j))}=s'(i)s(j)`$. Thus the sign on each coordinate pair is repeated at every infinite place of $`E`$.

On $`W=\mathbb C^I`$, let $`\mu=\pi^{-|I|}\mathrm{vol}`$, where $`\mathrm{vol}`$ is Lebesgue measure. Define the Gaussian $`e`$ and the Heisenberg bicharacter $`\beta_\varepsilon`$ by

```math
e(z)=\exp\!\left(-\tfrac12\sum_{k\in I}|z_k|^2\right),\qquad
\beta_\varepsilon(x,y)=\exp\!\left(\tfrac12\sum_{k\in I}\varepsilon_k(\overline{y_k}x_k-\overline{x_k}y_k)\right).
```

We write $`\mathcal F_{s,s'}`$ for the Fock space of the pair: the space of functions $`c\colon W\to\mathbb C`$ that are $`\mu`$-integrable and satisfy the pointwise identity

```math
c(x)=\int_W c(y)\,\beta_\varepsilon(y,x)\,e(x-y)\,d\mu(y)\qquad\text{for every }x\in W.
```

The model carries the $`L^1(\mu)`$ norm $`\|c\|_1=\int_W|c(y)|\,d\mu(y)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L24-L24)

```lean
/-- The Fock space for the signs s′_i s_j of Hom(S,T), repeated at every infinite place. -/
abbrev PairFock := fockSpace (realSigns E (homSigns s s'))
```
