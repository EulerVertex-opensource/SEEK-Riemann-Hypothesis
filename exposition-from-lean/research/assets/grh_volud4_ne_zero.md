---
type: lemma
title: "Nonvanishing of the normalised volume $`2^{r_2}/\\sqrt{|d_E|}`$ of the integral finite adeles"
status: draft
source:
  kind: note
  location: "Appendix A, item A.94 of the paper"
depends_on: []
uses_definitions: [grh_volud4]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "volÔ_ne_zero"
  module: "Lib.Adelic.Adeles.AdditiveCharDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdditiveCharDefs.lean"
  lines: "48-48"
---

## Statement

Let $`E`$ be a number field. In Lemma A.94, the number field $`E`$ is arbitrary. Let $`r_2(E)`$ be the number of complex places of $`E`$, a natural number. Let $`d_E\in\mathbb Z`$ be the discriminant. Define, as an element of $`\mathbb R_{\ge 0}`$,

```math
\mathrm{vol}\hat O(E)\;=\;\frac{2^{r_2(E)}}{\sqrt{\lVert d_E\rVert_+}},\qquad \lVert d_E\rVert_+=|d_E|\in\mathbb R_{\ge 0}.
```

Here $`\sqrt{\cdot}`$ is the nonnegative square root, and division is that of $`\mathbb R_{\ge0}`$, where $`a/b=a\cdot b^{-1}`$ and $`0^{-1}=0`$. The theorem states that for every number field $`E`$,

```math
\mathrm{vol}\hat O(E)\neq 0\quad\text{in }\mathbb R_{\ge 0}.
```

## Proof

Fix a number field $`E`$ and write $`r=r_2(E)`$ and $`d=d_E`$. In $`\mathbb R_{\ge 0}`$ we have $`a/b=a\cdot b^{-1}`$. Also $`b^{-1}=0`$ iff $`b=0`$, since $`0^{-1}=0`$ and every nonzero element is invertible. $`\mathbb R_{\ge0}`$ has no zero divisors, so

```math
\frac{a}{b}\neq 0\iff a\neq 0\ \text{and}\ b\neq 0 .
```

We check both conditions for $`a=2^r`$ and $`b=\sqrt{\lVert d\rVert_+}`$.

1. **Numerator.** $`2\neq 0`$ in $`\mathbb R_{\ge0}`$, and a power of a nonzero element of a domain is nonzero. So $`2^r\neq 0`$.
2. **Denominator.** For $`x\in\mathbb R_{\ge0}`$, $`\sqrt{x}=0`$ iff $`x=0`$. Indeed $`\sqrt{x}^{\,2}=x`$ and $`\sqrt0=0`$. Next, $`\lVert d\rVert_+=|d|=0`$ iff $`d=0`$, because the norm on $`\mathbb Z`$ is the absolute value, which is definite. Since the discriminant of a number field is nonzero, $`d\neq 0`$. Hence $`\lVert d\rVert_+\neq0`$, and so $`\sqrt{\lVert d\rVert_+}\neq 0`$.

Both conditions hold, so

```math
\frac{2^{r}}{\sqrt{\lVert d\rVert_+}}\neq 0 .
```

The proof expands the volume using the [definition of the normalized volume constant (Definition A.93)](../definitions/grh_volud4.md) and applies the criteria for vanishing of a quotient, a power, a square root and a norm. The last step uses the nonvanishing of the discriminant. No non-routine step is needed beyond the nonvanishing of the discriminant.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdditiveCharDefs.lean#L48-L48)

```lean
@[simp] lemma volÔ_ne_zero : volÔ E ≠ 0 := by simp [volÔ, discr_ne_zero]
```
