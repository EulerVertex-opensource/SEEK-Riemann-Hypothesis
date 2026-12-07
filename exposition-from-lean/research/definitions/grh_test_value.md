---
type: definition
title: "Test value of an auxiliary pair at a finite place"
status: draft
depends_on: [grh_aux_pair_a, grh_rank_diff, grh_aux_pair_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.testValue"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "182-182"
  statement_hash: "680d9e849eea"
  proof_hash: "815c72daaa56"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with Weil data whose splitting character is $`\upsilon`$. Let $`r,n`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Write $`R=|r|`$, $`N=|n|`$, and $`R_-=\#\{i\in r:\varepsilon_O(i)=-1\}`$, where $`\varepsilon_O`$ is the sign function of $`O`$. The signs take values in $`\mathbb Z^\times=\{1,-1\}`$, and the rank condition of $`O`$ gives $`R< N`$.

For every finite place $`w`$ of $`E`$, let $`q_w`$ be the cardinality of its residue field and let $`x_w`$ be the idele with the chosen uniformizer $`\varpi_w`$ at $`w`$ and component $`1`$ everywhere else. Let $`a=(\upsilon|_{U(1)(\mathbb A)})^{R_-}`$ be the [auxiliary character](grh_aux_pair_a.md) on the norm-one ideles and define the Hecke character $`\chi(x)=a(x/\bar x)\upsilon(x)^{-R}`$. The Frobenius value in the definition is $`F_w=\chi(x_w)(\sqrt{q_w})^R`$, with the nonnegative real square root viewed in $`\mathbb C`$. We write $`X_O(w)`$ for the test value of $`O`$ at $`w`$, the complex number

```math
X_O(w)=\bigl(F_w\,q_w^{N-R-1}\bigr)^{-1}.
```

The exponent $`N-R-1=\Delta_O-1`$, with $`\Delta_O`$ the [rank difference](grh_rank_diff.md), is computed by truncated subtraction of natural numbers, which is exact here because $`R< N`$, and the norm is viewed in $`\mathbb C`$. The inverse follows the convention $`0^{-1}=0`$ in $`\mathbb C`$. Here the inverted product is nonzero because $`q_w>0`$ and $`\chi(x_w)`$ is circle-valued. Since $`\upsilon(\bar x)=\upsilon(x)^{-1}`$, the same value can be written as

```math
X_O(w)=q_w^{1-N+R/2}\,\upsilon(x_w)^{R-2R_-},
```

where the first power is a real power of the positive norm, viewed in $`\mathbb C`$, and the second power has an integer exponent.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L182-L182)

```lean
/-- The complex number q^{1−n+r/2} υ(ϖ_w)^{r−2r₋}, with q the norm of w, ϖ_w the chosen
uniformiser, r₋ the number of minus signs of W. -/
def testValue w := (O.a.frobValue r w * w.q ^ (O.rankDiff - 1))⁻¹
```
