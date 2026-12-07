---
type: lemma
title: "The inverse cyclotomic character at geometric Frobenius"
status: draft
source:
  kind: note
depends_on: [grh_is_place_over_valuation_nat_cast_eq_one_iff, grh_cyc_char_mod_eq_of_is_primitive_root, grh_cyc_char_mod_prime_pow_eq]
uses_definitions: [grh_data_2, grh_the_prime, grh_frobenius_datum, grh_data_e, grh_is_frob_2, grh_cyc_char_in, grh_cyc_inv]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycInv_eq_of_isFrob"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "51-53"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md), $`\ell`$ a [prime](../definitions/grh_the_prime.md), and $`(w,A,s)`$ a [Frobenius datum](../definitions/grh_frobenius_datum.md) over [the field](../definitions/grh_data_e.md) $`E`$ attached to $`D`$, with finite place $`w`$, valuation subring $`A`$ above $`w`$, and geometric Frobenius $`s`$. Assume that $`w`$ does not lie above $`\ell`$. Then the inverse $`\ell`$-adic cyclotomic character into $`\overline{\mathbb Q}_\ell`$ satisfies
```math
\chi_{\mathrm{cyc},\ell}^{-1}(s) = q_w,
```
where $`q_w`$ is the cardinality of the residue field at $`w`$.

## Proof

Since $`A`$ lies over $`w`$ and $`w`$ does not lie above $`\ell`$, the [valuation criterion for natural numbers](../assets/grh_is_place_over_valuation_nat_cast_eq_one_iff.md) gives $`v_A(\ell)=1`$. Put $`\sigma=s^{-1}`$. For each $`n\ge 1`$, set $`N=\ell^n`$, so $`v_A(N)=1`$. Every $`N`$-th root of unity $`\zeta`$ in the fixed algebraic closure $`\Omega`$ is a unit of $`A`$, since $`v_A(\zeta)^N=1`$. The [Frobenius condition](../definitions/grh_is_frob_2.md) for $`\sigma`$ gives $`\sigma(\zeta)\equiv\zeta^{q_w}\pmod{\mathfrak m_A}`$, where $`\mathfrak m_A`$ is the maximal ideal of $`A`$.

Write $`b=\zeta^{q_w}`$ and $`d=\sigma(\zeta)-b\in\mathfrak m_A`$. Both $`b`$ and $`b+d`$ have $`N`$-th power $`1`$, so the binomial expansion gives $`0=(b+d)^N-b^N=d(Nb^{N-1}+dc)`$ for some $`c\in A`$. The factor $`Nb^{N-1}+dc`$ reduces to the nonzero residue of the unit $`Nb^{N-1}`$. It is therefore a unit of $`A`$, forcing $`d=0`$. Thus $`\sigma(\zeta)=\zeta^{q_w}`$.

Since $`\Omega`$ is algebraically closed of characteristic zero, we can take $`\zeta`$ to be primitive of order $`N`$. Its image under $`\sigma`$ [determines the modular cyclotomic character](grh_cyc_char_mod_eq_of_is_primitive_root.md), giving the value $`q_w\bmod N`$. By [compatibility with prime-power reduction](grh_cyc_char_mod_prime_pow_eq.md), $`\chi_{\mathrm{cyc},\ell}(\sigma)\equiv q_w\pmod{\ell^n}`$ for every $`n\ge 1`$. These residues determine an element of $`\mathbb Z_\ell`$, so $`\chi_{\mathrm{cyc},\ell}(\sigma)=q_w`$ there. Passing to the [character with coefficients](../definitions/grh_cyc_char_in.md) in $`\overline{\mathbb Q}_\ell`$ preserves this equality. Multiplicativity gives $`\chi_{\mathrm{cyc},\ell}^{-1}(s)=\chi_{\mathrm{cyc},\ell}(s^{-1})=q_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L51-L53)

```lean
lemma cycInv_eq_of_isFrob (x : FrobeniusDatum D.E) (h : ↑ℓ ∉ x.w.1) :
  cycInv ℓ _ (PadicAlgCl ℓ) x.frob = x.w.q := by
  simp_all [cycInv, ← map_inv, x.isFrob.cycChar_eq ℓ, x.isPlaceOver.valuation_natCast_eq_one_iff]
```
