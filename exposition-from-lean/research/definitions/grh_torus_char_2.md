---
type: definition
title: "Character parametrization of the diagonal torus by a normalized absolute-value twist"
status: draft
depends_on: [grh_norm_abs_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "torusChar"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "259-260"
  statement_hash: "47496362360a"
  proof_hash: "1344f657d9c9"
---

## Statement

Let $`F`$ be a field with a valuation $`v`$ taking values in the multiplicative copy of $`\mathbb Z`$ with zero adjoined, and assume that its valuation ring $`\mathcal O_F`$ is compact. For each $`N\in\mathbb N`$, set $`I=\{0,\ldots,N-1\}`$ and $`T=(F^\times)^I`$, with coordinatewise multiplication. Here a character means a multiplicative homomorphism into $`\mathbb C^\times`$.

Let $`\lvert\cdot\rvert_F`$ be the [normalized absolute value](grh_norm_abs_char.md), so that $`\lvert x\rvert_F=q^{\log v(x)}`$ for $`x\in F^\times`$. Here $`q`$ is the cardinality of the residue field, viewed as a nonzero complex number, and $`\log v(x)`$ is the integer corresponding to the nonzero value $`v(x)`$ in the multiplicative copy of $`\mathbb Z`$. The power is an integer power in $`\mathbb C^\times`$.

We write $`\theta\mapsto\chi_\theta`$ for the equivalence that sends a family $`\theta=(\theta_i)_{i\in I}`$ of characters of $`F^\times`$ to the character of $`T`$ given by
```math
\chi_\theta(t)=\prod_{i\in I}\theta_i(t_i)\,\lvert t_i\rvert_F^{N-1-i}.
```
The exponent $`N-1-i`$ is the reverse index of $`i`$ in $`I`$, a natural number. For a character $`\chi`$ of $`T`$, the inverse equivalence returns the family given by
```math
\theta_i(x)=\chi(\iota_i(x))\,\bigl(\lvert x\rvert_F^{N-1-i}\bigr)^{-1},
```
where $`\iota_i(x)`$ has entry $`x`$ in coordinate $`i`$ and entry $`1`$ in every other coordinate. The inverse identities follow from cancellation of the twist in each coordinate and the factorization $`t=\prod_{i\in I}\iota_i(t_i)`$. For $`N=0`$, the family is empty, $`T`$ is trivial, and the empty product is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L259-L260)

```lean
/-- The bijection sending a family (θ_i), 0 ≤ i < N, of characters of F^× to the character t ↦ ∏
θ_i(t_i)|t_i|^{N−1−i} of the diagonal torus. -/
def torusChar {N} := (Equiv.mulRight fun i : Fin N ↦ normAbsChar (F := F) ^ i.rev.1).trans
    (Pi.monoidHomMulEquiv ..).symm.1
```
