---
type: definition
title: "Number of columns that retain height under branching"
status: draft
depends_on: [grh_data_k, grh_data_t, grh_reduced_half_gap]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.keptColumns"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "89-89"
  statement_hash: "0d5b080b9211"
  proof_hash: "5c35a04e6faf"
---

## Statement

Let $`P`$ be a parameter record, let $`D\in\mathrm{Data}(P)`$ be an admissible data record, and let $`h\in\mathbb N`$. Write $`m`$ and $`r`$ for the natural numbers of $`D`$ used in the definition, and set $`k=\max\{r+1-m,0\}`$, $`t=5r`$, and $`h_2=r^8`$. We write $`\kappa'(h)`$ for the number of columns of height $`h`$ that retain their height under branching to the [basis index set](grh_data_y.md) $`Y_m`$, defined by

```math
\kappa'(h)=
\begin{cases}
\max\!\left\{h_2-\left\lfloor\dfrac{t+1}{2}\right\rfloor,\,0\right\}, & h\ge k\ \text{and}\ (t+1)\mid(h-k),\\
0, & \text{otherwise}.
\end{cases}
```

The first value is the [reduced half-gap](grh_reduced_half_gap.md). The maxima express truncated subtraction on $`\mathbb N`$. In the divisibility test, the guard $`h\ge k`$ ensures that the natural-number difference agrees with the ordinary difference, so the test is equivalent to $`h\equiv k\pmod{t+1}`$. The modulus $`t+1`$ is positive, and the test includes $`h=k`$ because $`t+1`$ divides zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L89-L89)

```lean
/-- The number h₂ − ⌊(t+1)/2⌋ if h ≥ k and h ≡ k mod t+1, else 0: the columns of height h that
keep their height under branching to Y_m. -/
def keptColumns := ite (D.k ≤ h ∧ D.t + 1 ∣ h - D.k) D.reducedHalfGap 0
```
