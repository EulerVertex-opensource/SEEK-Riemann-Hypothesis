---
type: lemma
title: "Distinct iterates of the $q$-power map on a power of a primitive root"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "frobenius_conj_pow_injOn"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "26-35"
---

## Statement

Let $`k`$ be a finite field of cardinality $`q = |k|`$ satisfying $`9 \mid (q - 1)`$, let $`K`$ be a field, let $`e, a \in \mathbb{N}`$, let $`l`$ be a prime, and let $`\xi \in K`$ be a primitive $`(q^{3^{e+1}} - 1)`$-th root of unity. Then the map $`i \mapsto (\xi^{l^a})^{q^i}`$ is injective on $`\{0, 1, \dots, 3^{e+1} - 1\}`$.

## Proof

Let $`f(x) = x^q`$ on $`K`$, so that $`f^{[i]}(\xi^{l^a}) = (\xi^{l^a})^{q^i}`$. It suffices to show that the minimal period of $`\xi^{l^a}`$ under $`f`$ equals $`3^{e+1}`$. Since $`\xi^{q^{3^{e+1}} - 1} = 1`$, $`\xi^{l^a}`$ is periodic of period dividing $`3^{e+1}`$. It remains to check that $`3^e`$ is not a period, i.e., $`(\xi^{l^a})^{q^{3^e} - 1} \ne 1`$. Write $`q^{3^e} - 1 = 9s`$ (possible since $`9 \mid q - 1 \mid q^{3^e} - 1`$); then $`(q^{3^{e+1}} - 1) / (q^{3^e} - 1) = (q^{3^e})^2 + q^{3^e} + 1 = 3 + 27s + 81s^2 = 3(1 + 9s + 27s^2)`$, which is divisible by $`3`$ and not by $`9`$, and is strictly greater than $`3`$ (as $`s \ge 1`$). Since $`\xi`$ has order $`q^{3^{e+1}} - 1`$, $`(\xi^{l^a})^{q^{3^e} - 1} = 1`$ would force $`3(1 + 9s + 27s^2) \mid l^a`$, impossible because $`l`$ is prime and $`1 + 9s + 27s^2 > 1`$ is coprime to $`3`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L26-L35)

```lean
lemma frobenius_conj_pow_injOn {ξ : K} {e l} a (h3 : 9 ∣ .card k - 1) (h :
  IsPrimitiveRoot ξ (.card k ^ 3 ^ (e +
  1) - 1)) (hl : Nat.Prime l) : (Set.Iio (3 ^ (e + 1))).InjOn ((ξ ^ l ^ a) ^ .card k ^ ·) := by
  obtain ⟨o, u, s, hy⟩ := @one_lt_card k _ _, h.1, h3.trans (sub_one_dvd_pow_sub_one _ (3 ^ e))
  convert @minimalPeriod_eq_prime_pow _ (· ^ Nat.card k) (ξ ^ l ^ a) 3 e _ ?_ ?_ ▸
    iterate_injOn_Iio_minimalPeriod <;> simp_all [IsPeriodicPt, IsFixedPt, succ_le_iff,
    pow_right_comm ξ (l ^ a), pow_succ, mul_pow, tsub_eq_iff_eq_add_of_le]
  exact ((dvd_prime_pow hl).1 ∘ (h.pow (b := s * (81 * s + 27) + 3) (by simpa)
    (by rw [pow_mul, hy]; lia)).2 _).mt (by rintro ⟨_ | _ | _, _, D⟩ <;>
    grind [one_lt_pow, dvd_prime, prime_three.dvd_of_dvd_pow (.trans (by lia) D.dvd)])
```
