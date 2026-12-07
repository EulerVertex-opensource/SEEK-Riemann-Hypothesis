---
type: lemma
title: "Action of the automorphism attached to an infinite place on the chosen root of unity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gal_of_place, grh_parameters_zeta, grh_parameters_place_class, grh_place_mul_equiv, grh_parameters_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.galOfPlace_zeta"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "189-190"
  statement_hash: "4384b83bd497"
  proof_hash: "6060df84811a"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter datum, with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, put $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$. Let $`K=\mathbb Q(i\sqrt d)`$, let $`E`$ be the $`N_1`$-th [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K`$, and let $`\zeta\in E`$ be the [chosen primitive](../definitions/grh_parameters_zeta.md) $`N_1`$-th root of unity.

For every infinite place $`v`$ of $`E`$, let $`\sigma_v\in\mathrm{Gal}(E/K)`$ be the [automorphism attached](../definitions/grh_gal_of_place.md) to $`v`$. Let $`a_v\in\{0,\ldots,N_1-1\}`$ be the least nonnegative representative of the underlying residue of the unit $`\mathrm{cyc}_{N_1}(v)\in(\mathbb Z/N_1\mathbb Z)^\times`$, the [reduced cyclotomic class](../definitions/grh_parameters_place_class.md) of $`v`$ taken for the divisor $`N_1\mid N_1`$. Then, in $`E`$,
```math
\sigma_v(\zeta)=\zeta^{a_v}.
```

## Proof

The divisibility $`N_0\mid 2(d+1)`$ implies $`N_0>0`$, since $`2(d+1)>0`$. Hence $`N_1>0`$ and each residue modulo $`N_1`$ has a unique representative in $`\{0,\ldots,N_1-1\}`$.

By the definition of the [cyclotomic identification](../definitions/grh_place_mul_equiv.md) $`\mathrm{cyc}`$, the unit attached to $`v`$ is $`\mathrm{cyc}(v)=\chi(\sigma_v)`$, where $`\chi`$ is the cyclotomic isomorphism $`\sigma_a\mapsto a`$ (with $`\sigma_a(\zeta)=\zeta^a`$), which uses the irreducibility of the $`N_1`$-th cyclotomic polynomial over $`K`$. By the definition of $`\mathrm{cyc}_{N_1}`$, the class for the divisor $`N_1`$ is obtained by applying to that unit the map on unit groups induced by reduction $`\mathbb Z/N_1\mathbb Z\to\mathbb Z/N_1\mathbb Z`$. Here the reduction is from modulus $`N_1`$ to the same modulus. It sends each residue represented by an integer $`r`$ to the residue represented by $`r`$ again, so it fixes the underlying residue and therefore the unit. Thus $`a_v`$ represents the underlying residue of $`\chi(\sigma_v)`$.

The defining property of the cyclotomic character is that $`\chi(\sigma_v)`$ gives the exponent of the image of the chosen root $`\zeta`$ under $`\sigma_v`$. The exponent is a class modulo $`N_1`$ because $`\zeta`$ has order $`N_1`$. Taking its natural-number representative $`a_v`$ gives $`\sigma_v(\zeta)=\zeta^{a_v}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L189-L190)

```lean
lemma Parameters.galOfPlace_zeta v : P.galOfPlace s v (P.ζ s) =
  P.ζ s ^ (P.placeClass dvd_rfl v).1.val := by simp [placeClass, placeMulEquiv, ζ]
```
