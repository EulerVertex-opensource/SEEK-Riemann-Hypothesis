---
type: lemma
title: "Triviality of the Frobenius element in the identity congruence class"
status: draft
source:
  kind: note
depends_on: [grh_chi_k_eq_one_of_mod_eq_one]
uses_definitions: [grh_frob_elem, grh_place_of_int, grh_parameters_2, grh_place_mul_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.frobElem_eq_one"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "144-145"
  statement_hash: "5f351c913826"
  proof_hash: "89b5d8d500c2"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s,p\in\mathbb N`$, put $`N_1(s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the integer part of the base-$`3`$ logarithm for $`s>0`$ and is $`0`$ for $`s=0`$. Let $`\mathrm{Frob}_p`$ be the [Frobenius pair](../definitions/grh_frob_elem.md) at $`p`$ for $`P`$ at level $`s`$. If $`p\equiv 1\pmod{N_1(s)d}`$, then

```math
\mathrm{Frob}_p=(1,1)\qquad\text{in }\Phi\times\mathbb Z.
```

Here $`\Phi`$ is the group of infinite places of $`\mathbb Q(\sqrt{-d})(\zeta_{N_1(s)})`$ with the group law transported from the Galois group over $`\mathbb Q(\sqrt{-d})`$. The first $`1`$ denotes the identity of that group.

## Proof

Write $`N=N_1(s)`$ and assume the congruence $`p\equiv 1\pmod{Nd}`$. By [triviality of the quadratic character on the residue class of one](grh_chi_k_eq_one_of_mod_eq_one.md), the integer-valued character $`\chi_K`$ satisfies $`\chi_K(p)=1`$. The definition of the Frobenius pair therefore gives

```math
\mathrm{Frob}_p
=\bigl(\mathrm{cyc}^{-1}(\chi_K(p)p),\chi_K(p)\bigr)
=\bigl(\mathrm{cyc}^{-1}(p),1\bigr),
```

where $`p`$ is viewed as an integer in the argument of the [infinite place attached to an integer](../definitions/grh_place_of_int.md) $`\mathrm{cyc}^{-1}(\cdot)`$. Since $`N\mid Nd`$, the congruence gives $`p\equiv 1\pmod N`$. Thus the image of $`p`$ in $`\mathbb Z/N\mathbb Z`$ equals $`1`$.

The image of $`p`$ is consequently a unit, and its corresponding element of $`(\mathbb Z/N\mathbb Z)^\times`$ is the identity, since a unit is determined by its underlying ring element. By the definition of $`\mathrm{cyc}^{-1}(p)`$, the place assigned to $`p`$ is the inverse image of this unit under the [cyclotomic isomorphism](../definitions/grh_place_mul_equiv.md) $`\mathrm{cyc}`$. The inverse isomorphism preserves the identity, so $`\mathrm{cyc}^{-1}(p)=1`$. Substitution gives the claimed pair.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L144-L145)

```lean
/-- For p ≡ 1 mod N₁d, the Frobenius element `Parameters.frobElem` at p is trivial. -/
lemma frobElem_eq_one : P.frobElem s p = 1 := by simp [placeOfInt, chiK_eq_one_of_modEq_one g,
  natCast_eq_natCast' _ _ g.of_mul_right]
```
