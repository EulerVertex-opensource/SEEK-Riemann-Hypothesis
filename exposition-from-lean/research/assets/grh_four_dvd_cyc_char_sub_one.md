---
type: lemma
title: "The $\\ell$-adic cyclotomic character is congruent to $1$ modulo $4\\mathbb Z_\\ell$ on $G$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_the_prime, grh_unram_cm_field, grh_stably_unram, grh_cyc_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "four_dvd_cycChar_sub_one"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "169-173"
---

## Statement

Let $`\ell`$ be a [prime](../definitions/grh_the_prime.md) and let $`E_1`$ be a [stably unramified CM number field with a chosen embedding](../definitions/grh_unram_cm_field.md) into $`\Omega`$, the fixed algebraic closure of $`\mathbb Q`$. Write $`G=\mathrm{Gal}(\Omega / E_1)`$. Then for every $`a \in G`$, the $`\ell`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) $`\chi_{\mathrm{cyc},\ell}`$ satisfies
```math
2^2 \mid \bigl(\chi_{\mathrm{cyc},\ell}(a) - 1\bigr) \quad \text{in } \mathbb Z_\ell.
```

## Proof

Split into two cases according to whether $`\ell = 2`$ or $`\ell`$ is odd:

- If $`\ell = 2`$, the [stably unramified condition](../definitions/grh_stably_unram.md) gives a primitive $`5040`$-th root of unity in $`E_1`$. Since $`4 = 2^2 \mid 5040`$, the image of $`E_1`$ in $`\Omega`$ contains all fourth roots of unity. Thus $`a`$ fixes $`\mu_4`$, so $`\chi_{\mathrm{cyc},2}(a) \equiv 1 \pmod{2^2}`$ in $`\mathbb Z_2`$.
- If $`\ell`$ is odd: $`2`$ is a unit in $`\mathbb Z_\ell`$, so $`2^2`$ is a unit in $`\mathbb Z_\ell`$ and divides every element of $`\mathbb Z_\ell`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L169-L173)

```lean
lemma four_dvd_cycChar_sub_one (a : Gal(Ω/E₁)) : 2 ^ 2 ∣ (cycChar Ω ℓ a).1 - 1 := by
  obtain rfl | n := ‹ThePrime ℓ›.out.eq_two_or_odd'; exacts [(pow_dvd_cycChar_sub_iff 2).2
    (cycCharMod_eq_of_dvd (by lia) (cycCharMod_eq_of_isPrimitiveRoot
    (StablyUnram.exists_primitive_root.choose_spec.map_of_injective (algebraMap E₁ _).injective) (by
    simp))), ((PadicInt.isUnit_iff.2 (PadicInt.norm_natCast_eq_one_iff.2 (by simpa))).pow 2).dvd]
```
