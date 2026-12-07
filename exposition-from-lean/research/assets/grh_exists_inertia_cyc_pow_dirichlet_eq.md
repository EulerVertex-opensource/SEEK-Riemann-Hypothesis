---
type: lemma
title: "Prescribed values of a cyclotomic–Dirichlet character on inertia"
status: draft
source:
  kind: note
depends_on: [lib_cyclotomic_character_inertia_surjective]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_inertia_cycPowDirichlet_eq"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "220-225"
  statement_hash: "a19b16f7d886"
  proof_hash: "61cfb2c5c141"
---

## Statement

Let $`N`$ and $`\ell`$ be natural numbers with $`N\ne 0`$ and $`\ell`$ prime. Let $`O`$ be a commutative ring equipped with a $`\mathbb Z_\ell`$-algebra structure. Assume that $`O`$ is a discrete valuation ring of characteristic zero, is finite and free as a $`\mathbb Z_\ell`$-module, and has finite quotients by nonzero ideals. Let $`\psi`$ be a Dirichlet character modulo $`N`$ with values in $`O`$. Fix the algebraic closure $`\Omega=\overline{\mathbb Q}`$ used to define $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$, and let $`B`$ be a valuation subring of $`\Omega`$ with multiplicative valuation $`\lvert\cdot\rvert_B`$. Write $`I_B\subseteq G`$ for the subgroup that stabilizes $`B`$ and acts trivially on its residue field.

Let $`a\in\mathbb N`$ satisfy $`\gcd(\ell,a)=1`$ and $`a\equiv 1\pmod N`$, and assume $`\lvert\ell\rvert_B<1`$. For every $`e\in\mathbb N`$ there exists $`i\in I_B`$ such that

```math
\bigl((\psi\chi_\ell^e)(i)\bigr)_{O}=(a\cdot 1_O)^e.
```

Here the subscript $`O`$ denotes the underlying element of a unit of $`O`$. The character $`\psi\chi_\ell^e\colon G\to O^\times`$ is the pointwise product of the $`e`$-th power of the $`\ell`$-adic cyclotomic character transported along $`\mathbb Z_\ell^\times\to O^\times`$ and the unit-valued homomorphism induced by $`\psi`$ on $`(\mathbb Z/N\mathbb Z)^\times`$, composed with the cyclotomic character modulo $`N`$.

## Proof

By The $`\ell`$-adic [cyclotomic character maps inertia](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_character_inertia_surjective.md) at $`\ell`$ onto $`\mathbb Z_\ell^\times`$, applied to the valuation subring $`B`$, whose maximal ideal contains $`\ell`$ because $`\lvert\ell\rvert_B<1`$, there is $`i\in I_B`$ with $`\chi_\ell(i)=a`$. Here $`a\in\mathbb Z_\ell^\times`$ because $`\gcd(\ell,a)=1`$. Write $`N=\ell^rd`$ with $`\ell\nmid d`$. Then $`i`$ acts on the $`\ell^r`$th roots of unity by $`\zeta\mapsto\zeta^{a}`$, which is the identity because $`\ell^r\mid N`$ and $`a\equiv1\pmod N`$, and $`i`$ fixes the $`d`$th roots of unity because $`\ell\nmid d`$. Hence $`i`$ fixes every $`N`$th root of unity, which is the last assertion of the cited result, and $`\bar\chi_N(i)=1`$. Write $`\psi^\times\colon(\mathbb Z/N\mathbb Z)^\times\to O^\times`$ for the unit-valued homomorphism induced by $`\psi`$ on the units modulo $`N`$. Write $`\iota^\times\colon\mathbb Z_\ell^\times\to O^\times`$ for the map on units induced by the algebra structure map $`\mathbb Z_\ell\to O`$. Therefore

```math
(\psi\chi_\ell^e)(i)=\iota^\times(\chi_\ell(i))^e\,\psi^\times(1)=(a\cdot1_O)^e,
```

since $`\iota^\times`$ sends the image of the natural number $`a`$ in $`\mathbb Z_\ell`$ to $`a\cdot1_O`$ and $`\psi^\times(1)=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L220-L225)

```lean
/-- For B above l and a ≡ 1 mod N prime to l, some element of the inertia group of B has value
a^e under the character cyc^e·ψ. -/
lemma exists_inertia_cycPowDirichlet_eq (ha : l.Coprime a) (h1 : a ≡ 1 [MOD N]) (h : B l < 1) e :
  ∃ i ∈ inertiaGroup _ B, (cycPowDirichlet l
  e ψ i).1 = a ^ e := (exists_inertia_cycChar_eq h ha).imp fun _ i ↦ by simp [cycPowDirichlet, i,
  mem_ker.1 (mem_cycloGalGroup_of_inertia i.1 ((N.coprime_ordCompl Fact.out out).valuation_eq_one h)
  (N.ordProj_mul_ordCompl_eq_self l) (Units.ext (by simp [cycCharMod_prime_pow_eq, i,
  (natCast_eq_natCast_iff ..).2 (h1.of_dvd _), N.ordProj_dvd])))]
```
