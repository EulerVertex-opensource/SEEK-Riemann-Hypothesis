---
type: lemma
title: "Divisibility by a power of two from a power congruence"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "two_pow_dvd_or_of_pow_eq_one"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "77-82"
---

## Statement

Let $`q \in \mathbb{Z}`$ and $`o, s \in \mathbb{N}`$ with $`o > 0`$. If $`q^o \equiv 1 \pmod{2^{s+1}}`$, then either $`2^s \mid (q - 1) o`$ or $`2^s \mid (q + 1) o`$.

## Proof

Squaring the congruence gives $`2^{s+1} \mid q^{2o} - 1`$. In particular $`q`$ is odd, so either $`4 \mid q - 1`$ or $`4 \mid q + 1`$. If $`q=1`$, then $`(q-1)o=0`$, and if $`q=-1`$, then $`(q+1)o=0`$. In either case $`2^s`$ divides the indicated product. For the remaining odd integers $`q`$, we have $`|q|>1`$, so $`q^{2o}-1\ne 0`$ because $`o>0`$. By the lifting-the-exponent lemma for the prime $`2`$, when $`4 \mid q - 1`$ we have $`v_2(q^{2o} - 1) = v_2(q - 1) + v_2(2o) = v_2(q - 1) + v_2(o) + 1`$, and when $`4 \mid q + 1`$ we have $`v_2(q^{2o} - 1) = v_2(q + 1) + v_2(2o) = v_2(q + 1) + v_2(o) + 1`$. Since $`v_2(q^{2o} - 1) \ge s + 1`$, it follows that $`v_2((q - 1)o) \ge s`$ in the first case and $`v_2((q + 1)o) \ge s`$ in the second, giving $`2^s \mid (q - 1)o`$ or $`2^s \mid (q + 1)o`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L77-L82)

```lean
lemma two_pow_dvd_or_of_pow_eq_one (ho : 0 < o) (h : (q : ZMod (2 ^ (s + 1))) ^ o = 1) :
    2 ^ s ∣ (q - 1) * o ∨ 2 ^ s ∣ (q + 1) * o := by
  have := (intCast_eq_intCast_iff_dvd_sub 1 (q ^ (o * 2)) (2 ^ s.succ)).1 (by simp [h, pow_mul])
  cases (by grind [even_pow, → Even.trans_dvd] : 4 ∣ q - 1 ∨ 4 ∣ q - -1) <;>
    have := two_pow_sub_pow' (o * 2) ‹_› (by lia) <;> simp_all [pow_dvd_iff_le_emultiplicity,
    emultiplicity_mul prime_two, ← add_assoc, finiteMultiplicity_iff]
```
