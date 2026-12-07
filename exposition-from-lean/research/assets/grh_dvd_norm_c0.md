---
type: lemma
title: "Every prime divisor of $N_1(s)$ divides $(d+1)/4$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_n1, grh_tower_deg, grh_prime_seven_mod_eight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.dvd_norm_c₀"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "47-50"
  statement_hash: "78c3f0ed66db"
  proof_hash: "46a8374c10f5"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, set $`N_1(s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$. For all $`p,s\in\mathbb N`$, if $`p`$ is prime and $`p\mid N_1(s)`$, then $`p\mid\lfloor(d+1)/4\rfloor`$.

## Proof

Fix $`p,s`$ satisfying the hypotheses and put $`c=\lfloor\log_3 s\rfloor+5`$. By Euclid’s lemma, applied to $`p\mid N_0(3^c2^s)`$, either $`p\mid N_0`$ or $`p`$ divides one of $`3^c`$ and $`2^s`$. A prime dividing a power divides its base. Thus in the latter case $`p\mid 3`$ or $`p\mid 2`$. Since $`2`$ and $`3`$ both divide $`18480`$ and $`18480\mid N_0`$, in every case $`p\mid N_0`$. Consequently $`p\mid 2(d+1)`$.

Also, $`18480\mid N_0`$ and $`N_0\mid 2(d+1)`$ give $`18480\mid 2(d+1)`$. Since $`18480=2\cdot9240`$, cancellation gives $`d+1=9240k`$ for some $`k\in\mathbb N`$. Write $`q=\lfloor(d+1)/4\rfloor`$. As $`9240=4\cdot2310`$, we have $`q=2310k`$ and $`2(d+1)=8q`$. Euclid’s lemma now gives $`p\mid q`$ or $`p\mid 8`$. In the second case $`p\mid 2`$ because $`8=2^3`$, so primality gives $`p=2`$. Then $`p\mid q`$ because $`2310`$ is even. Thus $`p\mid q`$ in both cases.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L47-L50)

```lean
/-- Every prime p dividing N₁ divides (d + 1)/4, the norm of (1 + √−d)/2. -/
lemma dvd_norm_c₀ {s} (hp : p.Prime) (h : p ∣ P.N₁ s) : p ∣ (P.d + 1) / 4 := (hp.dvd_or_dvd
  (m := 2 ^ 3) (.trans (by grind [hp.dvd_mul, hp.dvd_of_dvd_pow, dvd_trans, towerDeg]) (P.5.1.trans
  ⟨1, by grind [PrimeSevenModEight]⟩))).elim (by grind [hp.dvd_of_dvd_pow ·, dvd_trans,
  PrimeSevenModEight]) id
```
