---
type: lemma
title: "A coprime cofactor for each of the two primes"
status: draft
source:
  kind: note
depends_on: [grh_pi_g_bar_mul_star]
uses_definitions: [grh_pi_g_bar, grh_g_prod, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_cofactor"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "54-55"
  statement_hash: "8acaad122ad6"
  proof_hash: "7190e6d11b9e"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`K`$ be the quadratic field of $`P`$, let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, let $`g_0,g_1`$ be the two primes of $`D`$, and let $`\overline{\pi_G}`$ be the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ under the natural map $`\mathcal O_K\to\mathcal O_E`$. For every $`i\in\{0,1\}`$ there exists $`c\in\mathbb N`$ such that
```math
\overline{\pi_G}\,\overline{\overline{\pi_G}}=g_ic\quad\text{in }\mathcal O_E,\qquad \gcd(g_i,c)=1.
```
The factors on the right of the first equality are natural numbers viewed in $`\mathcal O_E`$, and the outer bar denotes complex conjugation on $`\mathcal O_E`$.

## Proof

Fix $`i\in\{0,1\}`$ and take $`c=g_{1-i}`$, where $`1-i`$ is the other index. By the [conjugate-product identity for the image](grh_pi_g_bar_mul_star.md) of $`\pi_G`$ and the definition of the [product](../definitions/grh_g_prod.md) $`g=g_0g_1`$, the product $`\overline{\pi_G}\,\overline{\overline{\pi_G}}`$ is the image of the natural number $`g_0g_1`$ in $`\mathcal O_E`$. The map $`\mathbb N\to\mathcal O_E`$ preserves multiplication. If $`i=0`$, the resulting factors are $`g_i`$ and $`c`$ in that order. If $`i=1`$, commutativity in $`\mathcal O_E`$ puts them in that order. Thus $`\overline{\pi_G}\,\overline{\overline{\pi_G}}=g_ic`$.

By the requirements on $`D`$, both $`g_i`$ and $`c`$ are prime. They are distinct because $`i\mapsto g_i`$ is injective, so $`g_0\ne g_1`$, and $`i`$ and $`1-i`$ are distinct. Their greatest common divisor is a positive divisor of both primes. If it were greater than $`1`$, primality would force it to equal each of the two primes, contradicting their distinctness. Hence $`\gcd(g_i,c)=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L54-L55)

```lean
lemma exists_cofactor {i} : ∃ c : ℕ, D.piGBar * star D.piGBar = D.g i * c ∧ (D.g i).Coprime c :=
    ⟨D.g i.rev, by rw [piGBar_mul_star, gProd]; grind [coprime_primes, g_prime, g_injective]⟩
```
