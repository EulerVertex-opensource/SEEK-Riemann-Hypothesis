---
type: lemma
title: "A sign-dependent shift gives dominance for the constant positive sign"
status: draft
source:
  kind: note
depends_on: [grh_neg_sum_abs_le_and_le_sum_abs]
uses_definitions: [grh_is_k_dominant, grh_is_pos_first_order]
tags: [lean, lean-source-deps, grh-lean, native, kb-fill-promoted]
formal:
  system: lean4
  decl: "IsPosFirstOrder.isKDominant_shift"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicMinor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicMinor.lean"
  lines: "27-29"
  statement_hash: "5be150cf3c31"
  proof_hash: "d0ae3aaba200"
---

## Statement

Let $`n`$ be a finite type, let $`\varepsilon\colon n\to\mathbb Z^\times`$ and $`o\colon n\to\mathbb Z`$, and let $`\Phi`$ be a type with a family of weights $`u\colon\Phi\to(n\to\mathbb Z)`$. Assume that $`o`$ is injective and that $`o(i)< o(j)`$ whenever $`\varepsilon(i)=1`$ and $`\varepsilon(j)=-1`$. Assume also that for every $`\tau\in\Phi`$ and all $`i,j\in n`$, if $`\varepsilon(i)=\varepsilon(j)`$ and $`o(i)< o(j)`$, then $`u(\tau)(j)\le u(\tau)(i)`$. For every Boolean $`a`$ and every $`\tau\in\Phi`$, put $`c_a=1`$ if $`a`$ is true and $`c_a=0`$ if $`a`$ is false, and define
```math
v_{a,\tau}(i)=c_a u(\tau)(i)+
\begin{cases}
2\displaystyle\sum_{k\in n}|u(\tau)(k)|,&\varepsilon(i)=1,\\
0,&\varepsilon(i)=-1.
\end{cases}
```
Then $`v_{a,\tau}`$ is $`K`$-dominant for the constant sign function $`1`$ and the order $`o`$. Equivalently, $`v_{a,\tau}(j)\le v_{a,\tau}(i)`$ for all $`i,j\in n`$ with $`o(i)< o(j)`$.

## Proof

Fix $`a`$ and $`\tau`$. Write $`w=u(\tau)`$, $`c=c_a`$, and $`S=\sum_{k\in n}|w(k)|`$. Each summand is nonnegative, so $`S\ge0`$. The [coordinate bounds by the total absolute weight](grh_neg_sum_abs_le_and_le_sum_abs.md) give $`-S\le w(k)\le S`$ for every $`k\in n`$. Since $`c`$ is either $`0`$ or $`1`$, it follows that $`-S\le cw(k)\le S`$ as well.

Take $`i,j\in n`$ with $`o(i)< o(j)`$. If $`\varepsilon(i)=\varepsilon(j)`$, the assumed $`K`$-dominance of $`w`$ gives $`w(j)\le w(i)`$. Multiplication by the nonnegative integer $`c`$ preserves this inequality, and the same shift is added at both indices. Hence $`v_{a,\tau}(j)\le v_{a,\tau}(i)`$.

If the signs differ, the only possible signs are $`1`$ and $`-1`$. If $`\varepsilon(i)=-1`$ and $`\varepsilon(j)=1`$, the positive-first hypothesis gives $`o(j)< o(i)`$, contradicting $`o(i)< o(j)`$. Thus $`\varepsilon(i)=1`$ and $`\varepsilon(j)=-1`$. The bounds above yield
```math
v_{a,\tau}(j)=cw(j)\le S=-S+2S\le cw(i)+2S=v_{a,\tau}(i).
```
This proves the required inequality for every ordered pair. For the constant sign function $`1`$, every pair has equal signs, so this is exactly the defining [dominance condition](../definitions/grh_is_k_dominant.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicMinor.lean#L27-L29)

```lean
lemma IsPosFirstOrder.isKDominant_shift a τ : IsKDominant 1 o fun i ↦ cond a 1 0 * u τ i + ite (ε
  i = 1) (2 * ∑ j, |u τ j|) 0 := by have := neg_sum_abs_le_and_le_sum_abs (u τ); grind [IsKDominant,
  IsPosFirstOrder, units_eq_one_or (ε _)]
```
