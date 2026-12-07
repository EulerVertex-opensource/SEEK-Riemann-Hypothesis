---
type: lemma
title: "Level norm membership and exclusion of the conjugate generator and level at tame places"
status: draft
source:
  kind: note
depends_on: [grh_pi_g_bar_mul_star]
uses_definitions: [grh_pi_g_bar, grh_data_n_2, grh_data_tame_char, grh_g_prod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.levelNorm_mem_and_notMem_of_mem_Q"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "34-36"
  statement_hash: "c3cedce33cc3"
  proof_hash: "53f984979180"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be an admissible datum for $`P`$, and let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) for $`D`$, with finite set of places $`Q`$. Write $`E`$ for the CM field of $`D`$ and $`R=\mathcal O_E`$. For a finite place $`v`$ of $`E`$, write $`\mathfrak p_v`$ for its nonzero prime ideal in $`R`$, $`\bar v`$ for its complex-conjugate place, and $`q(v)=|R/\mathfrak p_v|`$ for its absolute norm. Set $`L=\mathrm{N}(\vartheta)=\prod_{v\in Q}q(v)`$, the product of the norms of the tame level places, with the empty product equal to $`1`$. Let $`\pi=\overline{\pi_G}`$ be the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ in $`R`$, and let $`N`$ be the [chosen prime level](../definitions/grh_data_n_2.md) of $`D`$. For every finite place $`w`$ of $`E`$, if $`w\in Q`$ or $`\bar w\in Q`$, then

```math
L\in\mathfrak p_w,\qquad \pi\notin\mathfrak p_w,\qquad N\notin\mathfrak p_w.
```

Here $`L`$ and $`N`$ are viewed in $`R`$.

## Proof

Fix a finite place $`w`$ satisfying the disjunction. If $`w\in Q`$, then $`q(w)`$ divides $`L`$. If $`\bar w\in Q`$, the same fact gives $`q(\bar w)\mid L`$, and since complex conjugation preserves the norm of a finite place, $`q(\bar w)=q(w)`$. Thus $`q(w)\mid L`$ in either case. The image of $`q(w)`$ in $`R/\mathfrak p_w`$ is zero, since the order of the finite additive group $`R/\mathfrak p_w`$ annihilates its elements, in particular the class of $`1`$. Passing the divisibility to $`R`$, we obtain $`L\in\mathfrak p_w`$ because the ideal contains every multiple of $`q(w)`$.

Put $`g=g_0g_1`$, the [product of the two primes](../definitions/grh_g_prod.md) of $`D`$. The coprimality condition in the definition of tame characters gives $`\gcd(gN,L)=1`$. By Bézout's identity there exist $`a,b\in\mathbb Z`$ with $`a(gN)+bL=1`$. If the image of $`gN`$ lay in $`\mathfrak p_w`$, then mapping this identity to $`R`$ and using $`L\in\mathfrak p_w`$ would put $`1`$ in $`\mathfrak p_w`$, contradicting that the prime ideal is proper. Hence $`gN\notin\mathfrak p_w`$.

By [the conjugate-product identity for the image](grh_pi_g_bar_mul_star.md) of $`\pi_G`$, the image of $`g`$ in $`R`$ equals $`\pi\bar\pi`$, where $`\bar\pi`$ is the complex conjugate of $`\pi`$. If $`\pi\in\mathfrak p_w`$, multiplication by $`\bar\pi N`$ would put $`gN`$ in $`\mathfrak p_w`$. If $`N\in\mathfrak p_w`$, multiplication by $`g`$ would do the same. Both possibilities contradict $`gN\notin\mathfrak p_w`$, proving the two exclusions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L34-L36)

```lean
lemma levelNorm_mem_and_notMem_of_mem_Q {w} : w ∈ ϑ.Q ∨ star w ∈ ϑ.Q → ↑ϑ.levelNorm ∈ w.1 ∧ D.piGBar
  ∉ w.1 ∧ ↑D.N ∉ w.1 := by grind [mem_of_dvd, Dvd.dvd.natCast, absNorm_mem, Finset.dvd_prod_of_mem,
  q_star, piGBar_mul_star, w.2.notMem_of_isCoprime_of_mem ϑ.7.cast, mul_mem_left, mul_mem_right]
```
