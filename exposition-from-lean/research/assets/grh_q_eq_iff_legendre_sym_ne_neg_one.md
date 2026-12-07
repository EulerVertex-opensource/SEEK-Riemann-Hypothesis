---
type: lemma
title: "Prime residue-field norm characterized by the quadratic character"
status: draft
source:
  kind: note
depends_on: [lib_decomposition_primes_quadratic_field, lib_quadratic_reciprocity, grh_different_eq_span_and_adjoin_c0, grh_eq_map_c0_pow_iff]
uses_definitions: [grh_chi_k_2, grh_prime_seven_mod_eight]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "QuadField.q_eq_iff_legendreSym_ne_neg_one"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "92-104"
  statement_hash: "5c0a647e90c5"
  proof_hash: "5e21a79e7005"
---

## Statement

Let $`d,p\in\mathbb N`$ satisfy $`d\equiv3\pmod4`$ and let $`p`$ be prime. Put $`K=\mathbb Q(i\sqrt d)\subset\mathbb C`$. Let $`w`$ be a finite place of $`K`$, with associated nonzero prime ideal $`\mathfrak p_w\subset\mathcal O_K`$, and suppose $`p\cdot1\in\mathfrak p_w`$. Assume further that $`d`$ is a prime congruent to $`7`$ modulo $`8`$. Then
```math
q_w=p\quad\Longleftrightarrow\quad\chi_K(p)\ne-1.
```
Here $`q_w=N\mathfrak p_w=|\mathcal O_K/\mathfrak p_w|`$ is the residue field cardinality at $`w`$, and $`\chi_K(p)\in\mathbb Z`$ is the quadratic character of the residue class of $`p`$ in $`\mathbb Z/d\mathbb Z`$: it is $`0`$ for the zero class, $`1`$ for a nonzero square, and $`-1`$ otherwise. In particular, the statement includes both $`p=2`$ and $`p=d`$.

## Proof

We apply [the decomposition of primes in a quadratic field](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_primes_quadratic_field.md) with $`D=-d`$. Here $`K=\mathbb Q(\sqrt{-d})`$, $`D`$ is squarefree because $`d`$ is prime, and $`D\equiv1\pmod4`$, so $`d_K=-d`$. Since $`p\cdot1\in\mathfrak p_w`$, the prime $`\mathfrak p_w`$ lies over $`p`$, so $`q_w=N\mathfrak p_w`$ equals $`p`$ if $`p`$ splits or ramifies, and $`p^2`$ if $`p`$ is inert. Thus $`q_w=p`$ if and only if $`p`$ is not inert. The cited criterion is stated with $`\bigl(\tfrac{-d}{p}\bigr)`$, while ours uses $`\chi_K(p)`$, and we compare them case by case.

If $`p=d`$, then $`p\mid d_K`$, so $`p`$ ramifies and $`q_w=p`$; also $`\chi_K(d)=0\ne-1`$. If $`p=2`$, then $`D=-d\equiv1\pmod8`$ because $`d\equiv7\pmod8`$, so $`2`$ splits and $`q_w=2`$; also $`\chi_K(2)=\bigl(\tfrac2d\bigr)=1`$ by the description of $`\chi_K`$ by the Legendre symbol and the second supplementary law, since $`d\equiv\pm1\pmod8`$. If $`p`$ is odd and $`p\ne d`$, then $`p\nmid d_K`$, and $`p`$ is inert exactly when $`\bigl(\tfrac{-d}{p}\bigr)=-1`$. As $`p`$ and $`d`$ are distinct odd primes, the first supplementary law and [quadratic reciprocity](../library/ireland_classical_introduction/assets/lib_quadratic_reciprocity.md) give $`\bigl(\tfrac{-d}{p}\bigr)=(-1)^{\frac{p-1}2}(-1)^{\frac{p-1}2\cdot\frac{d-1}2}\bigl(\tfrac pd\bigr)=\bigl(\tfrac pd\bigr)=\chi_K(p)`$, because $`\frac{d-1}2`$ is odd. So $`q_w=p`$ if and only if $`\chi_K(p)\ne-1`$ in this case too.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L92-L104)

```lean
lemma QuadField.q_eq_iff_legendreSym_ne_neg_one (hw : ↑p ∈ w.1) [PrimeSevenModEight d] : w.q = p ↔
  chiK d p ≠ -1 := by
  obtain ⟨c, ⟨⟩⟩ := w.charP_quotient hw, w.exists_q_eq_pow hw, chiK_cases d p
  simp [*, hp.1.pow_eq_iff, ← Nat.dvd_one]
  apply Iff.trans ⟨(· (c₀ d)), fun _ ↦
    (by induction (different_eq_span_and_adjoin_c₀ d).2.ge (x := ·) ⟨⟩ using
    Algebra.adjoin_induction <;> simp_all [← frobenius_def])⟩
  obtain rfl | h := eq_or_ne p 2
  grind [chiK_two rfl, PrimeSevenModEight, c.1, congr(Ideal.Quotient.mk w $(c₀_mul_one_sub d)),
    map_natCast]
  erw [← pow_one p, eq_comm, eq_map_c₀_pow_iff h, eq_comm, mul_left_eq_self₀, ← sq_eq_zero_iff,
    map_sqrtNegDInt_sq]
  aesop (add simp [_root_.neg_one_eq_one_iff, ringChar.eq, (c.1), Nat.dvd_prime, Fact.out])
```
