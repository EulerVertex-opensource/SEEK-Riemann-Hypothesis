---
type: lemma
title: "Action of the infinite place indexed by an integer on the chosen root of unity"
status: draft
source:
  kind: note
depends_on: [grh_gal_of_place_zeta, grh_place_class_place_of_int, grh_is_primitive_root_zeta]
uses_definitions: [grh_gal_of_place, grh_place_of_int, grh_parameters_zeta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.galOfPlace_placeOfInt_zeta"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "206-209"
  statement_hash: "dd57243e5c90"
  proof_hash: "7fa802e857b8"
---

## Statement

Let $`P=(N_0,d)`$ be a pair of natural numbers satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$ and $`\nu\in\mathbb Z`$. Put $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, let $`E`$ be the cyclotomic extension of $`K`$ obtained by adjoining a primitive $`N_1`$-th root of unity, and write $`\zeta=\zeta(P,s)\in E`$ [↗](../definitions/grh_parameters_zeta.md) for the chosen primitive root. Let $`v=\mathrm{cyc}^{-1}(\nu)`$ [↗](../definitions/grh_place_of_int.md) be the inverse image of the residue class of $`\nu`$ under the project’s cyclotomic identification of the infinite places of $`E`$ with $`(\mathbb Z/N_1\mathbb Z)^\times`$ when that class is a unit. Otherwise $`v`$ is the identity place in the group of infinite places. If $`\nu`$ and $`N_0`$ are coprime in $`\mathbb Z`$, then the [automorphism](../definitions/grh_gal_of_place.md) $`\sigma_v\in\mathrm{Gal}(E/K)`$ attached to $`v`$ satisfies
```math
\sigma_v(\zeta)=\zeta^\nu,
```
where the exponent on the right is an integer.

## Proof

The parameter $`N_0`$ is nonzero, so $`N_1>0`$. Let $`r\in\{0,\ldots,N_1-1\}`$ be the least nonnegative residue of $`\nu`$ modulo $`N_1`$. Apply [the reduction of the place attached to a coprime integer](grh_place_class_place_of_int.md) with the given coprimality hypothesis and the divisor $`N_1\mid N_1`$. Viewed in $`\mathbb Z/N_1\mathbb Z`$, it identifies the class of $`v`$ with the class of $`\nu`$. The natural-number representative used in [the action](grh_gal_of_place_zeta.md) of $`\sigma_v`$ on $`\zeta`$ is therefore $`r`$, and that result gives $`\sigma_v(\zeta)=\zeta^r`$.

By integer Euclidean division, $`r=\nu-N_1q`$ in $`\mathbb Z`$, where $`q`$ is the integer quotient of $`\nu`$ by $`N_1`$. The element $`\zeta`$ is [a primitive](grh_is_primitive_root_zeta.md) $`N_1`$-th root of unity and is nonzero. Since $`N_1`$ divides $`N_1q`$ in $`\mathbb Z`$, $`\zeta^{N_1q}=1`$, including when $`q`$ is negative. The subtraction law for integer powers of a nonzero field element yields
```math
\sigma_v(\zeta)=\zeta^r=\zeta^{\nu-N_1q}=\frac{\zeta^\nu}{\zeta^{N_1q}}=\zeta^\nu.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L206-L209)

```lean
/-- For an integer ν prime to N₀, the element of Gal(E/K) attached to the infinite place named
by ν (`Parameters.placeOfInt`) sends the chosen primitive N₁-th root of unity ζ to ζ^ν. -/
lemma Parameters.galOfPlace_placeOfInt_zeta (h : IsCoprime ν P.N₀) :
  P.galOfPlace s (P.placeOfInt s ν) (P.ζ s) = P.ζ s ^ ν := by simp [galOfPlace_zeta,
  placeClass_placeOfInt h, ← zpow_natCast, coe_intCast, Int.emod_def, zpow_sub₀,
  isPrimitiveRoot_zeta.ne_zero out, (isPrimitiveRoot_zeta.zpow_eq_one_iff_dvd _).2]
```
