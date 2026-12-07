---
type: lemma
title: "A lower bound for the allowed loss"
status: draft
source:
  kind: note
depends_on: [grh_le_m]
uses_definitions: [grh_data_f, grh_data_a, grh_data_loss, grh_round_up, grh_is_short_prime]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.le_loss"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "30-30"
  statement_hash: "f1340e9c2ad8"
  proof_hash: "3360b89ce3ed"
---

## Statement

For every parameter record $`P`$, every admissible datum $`D'\in\mathrm{Data}(P)`$, and every $`p\in\mathbb N`$, let $`f`$ be the [number of infinite places](../definitions/grh_data_f.md) of the attached number field $`E`$, let $`L=\log b\in\mathbb R`$ be the stored logarithm of the scale $`b`$, and let $`a\in\mathbb N`$ be the [natural number](../definitions/grh_data_a.md) $`a`$ of $`D'`$ and $`m\in\mathbb N`$ its number of theta lifts. Here $`a`$ is obtained by [rounding up](../definitions/grh_round_up.md) $`\exp(\log x)\exp(L)`$ to a multiple of $`N_1`$, $`a=N_1\lceil \exp(\log x)\exp(L)/N_1\rceil`$, where $`N_1`$ is the modulus of $`D'`$. Define $`c_p=m`$ if $`m\mid\max(p-1,0)`$ or $`m\mid(p+1)`$, and $`c_p=1`$ otherwise. With the natural-number factors viewed as real numbers, the inequality for the [allowed loss](../definitions/grh_data_loss.md) $`\mathrm{loss}_{D'}(p)`$ is

```math
fL^2\frac{a}{p}\le \mathrm{loss}_{D'}(p),\qquad \mathrm{loss}_{D'}(p)=fL^2\left(\frac{a}{p}\,c_p\right).
```

Real division by zero is defined to be zero, so the statement includes $`p=0`$.

## Proof

The definition of $`\mathrm{loss}_{D'}(p)`$ gives the displayed formula, with the two divisibility conditions expressing that $`p`$ [is short](../definitions/grh_is_short_prime.md). If $`p=0`$, the quotient is zero by convention, and both sides vanish. If $`p>0`$, then $`a/p\ge 0`$ because $`a`$ is a natural number and the real image of $`p`$ is positive. Also $`f\ge 0`$ and $`L^2\ge 0`$, so $`A=fL^2(a/p)\ge 0`$. When both divisibility conditions fail, $`c_p=1`$. When either holds, the [lower bound](grh_le_m.md) $`m\ge10^4`$ gives $`10000\le m`$ in $`\mathbb N`$, so $`c_p=m\ge 1`$ in $`\mathbb R`$. In either case, multiplying $`1\le c_p`$ by $`A\ge 0`$ gives $`A\le Ac_p`$. By associativity of real multiplication, $`Ac_p=\mathrm{loss}_{D'}(p)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L30-L30)

```lean
lemma Data.le_loss p : D'.f * D'.logB ^ 2 * (D'.a / p) ≤ D'.loss p := by rw [loss]; bound [D'.le_m]
```
