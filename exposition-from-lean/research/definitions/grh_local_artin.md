---
type: definition
title: "The Local Artin Map at a Finite Place"
status: draft
depends_on: [grh_is_local_artin_2, lib_local_reciprocity_map, grh_is_pro_galois, grh_class_of_inv, grh_is_class_of_inv, grh_cyclic_class]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "localArtin"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "92-93"
  statement_hash: "be83aa5b7a55"
  proof_hash: "bb2ba8e00075"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`K`$ be a number field and $`\Omega/K`$ a Galois extension. Let $`\Gamma`$ be a compact, totally disconnected topological group acting on $`\Omega`$ by ring automorphisms as its Galois group, with the stabilizer of every element of $`\Omega`$ open; that is, $`\Gamma`$ is a [profinite Galois group](grh_is_pro_galois.md) of $`\Omega/K`$. Let $`A`$ be a valuation subring of $`\Omega`$, and let $`v`$ be a height-one prime ideal of the ring of integers $`\mathcal O_K`$. Write $`K_v`$ for the $`v`$-adic completion of $`K`$ and $`\iota_v:K^\times\to K_v^\times`$ for the homomorphism induced by the completion embedding.

Let $`D_A=\{\gamma\in\Gamma:\gamma(A)=A\}`$ be the decomposition group of $`A`$, with the subgroup topology, let $`F=\Omega^{D_A}`$ be its fixed field, and write $`D_A^{\mathrm{ab}}=D_A/\overline{[D_A,D_A]}`$ for the topological abelianization. Let $`M`$ be $`\Omega^\times`$ written additively, with the discrete topology and the induced $`D_A`$-action. Write $`\mathrm{inv}_A^{-1}:\mathbb Q/\mathbb Z\to H^2_{\mathrm{cts}}(D_A,M)`$ for the [chosen additive map from rational invariants to second cohomology](grh_class_of_inv.md) for $`D_A`$, $`F`$ and $`A`$: if an [inverse invariant map](grh_is_class_of_inv.md) at $`A`$ exists, the choice selects one. Otherwise it gives an unspecified additive homomorphism with the displayed domain and codomain. Both this choice and the choice of the local Artin map below use item 21 of the [total-function conventions](grh_formalization_conventions.md).

We write $`\mathrm{Art}_{K_v,A}`$ for the local Artin map at $`v`$: a group homomorphism $`K_v^\times\to D_A^{\mathrm{ab}}`$ chosen among the homomorphisms $`f:K_v^\times\to D_A^{\mathrm{ab}}`$ that satisfy the following [defining identity for a local Artin homomorphism](grh_is_local_artin_2.md). For every continuous character $`\chi:D_A\to\mathbb Q/\mathbb Z`$, with discrete target, and every $`x\in K^\times`$, require

```math
\mathrm{inv}_A^{-1}\!\left(\bar\chi\bigl(f(\iota_v(x))\bigr)\right)
= -\,\delta\chi\cup w_x
\quad\text{in }H^2_{\mathrm{cts}}(D_A,M).
```

Here $`\bar\chi:D_A^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ is the character induced by $`\chi`$, and $`w_x\in M^{D_A}`$ is the image of $`x`$ under $`K^\times\to\Omega^\times`$, written additively. The term $`\delta\chi\cup w_x`$ is the [cyclic cohomology class](grh_cyclic_class.md) of $`\chi`$ and $`w_x`$, the class of the continuous cocycle $`(g,h)\mapsto\mathrm{carry}(\chi(g),\chi(h))\,w_x`$, where the carry acts by integer scalar multiplication on $`M`$. If some homomorphism satisfies the identity, $`\mathrm{Art}_{K_v,A}`$ is one that does. If none does, $`\mathrm{Art}_{K_v,A}`$ is an unspecified homomorphism $`K_v^\times\to D_A^{\mathrm{ab}}`$.

## Relation to the standard definition

Assume that $`\Omega`$ is an algebraic closure of $`K`$ and that $`A`$ lies over $`v`$, meaning $`\mathfrak m_A\cap\mathcal O_K=v`$. Choose an embedding $`\Omega\to\overline{K_v}`$ extending $`K\to K_v`$ and inducing $`A`$. It identifies $`D_A`$ with $`\mathrm{Gal}(\overline{K_v}/K_v)`$ by item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$. The [local structure of the decomposition field](../assets/grh_decomp_group_spec.md) gives a henselian field $`F`$ with the same residue field size as $`K_v`$ and a common uniformizer from $`K`$. Thus the arithmetic Frobenius normalization of the inverse invariants gives $`c(\mathrm{inv}_A^{-1}(s))=\mathrm{inv}_{K_v}^{-1}(s)`$ for every $`s\in\mathbb Q/\mathbb Z`$, where $`c\colon\mathrm{Br}(F)\to\mathrm{Br}(K_v)`$ is induced by completion.

For a continuous character $`\chi`$ and $`x\in K^\times`$, put $`C=-\delta\chi\cup w_x`$. Since $`\mathrm{inv}_A^{-1}`$ is surjective for the henselian decomposition field, write $`C=\mathrm{inv}_A^{-1}(s)`$. The embedding sends the cocycle representing $`C`$ to the signed cyclic cocycle for $`\chi`$ and $`\iota_v(x)`$. Hence $`s=\mathrm{inv}_{K_v}(c(C))=\bar\chi(\mathrm{Art}_{K_v}(\iota_v(x))^{-1})`$ by the [defining identity of standard local reciprocity](../library/serre_local_fields/definitions/lib_local_reciprocity_map.md). Substitution in $`C=\mathrm{inv}_A^{-1}(s)`$ proves the required identity in $`\mathrm{Br}(F)`$ for $`y\mapsto\mathrm{Art}_{K_v}(y)^{-1}`$.

Any homomorphism satisfying the identity agrees with this one on $`\iota_v(K^\times)`$ because $`\mathrm{inv}_A^{-1}`$ is injective and the continuous characters separate points of $`D_A^{\mathrm{ab}}`$. Every homomorphism $`K_v^\times\to D_A^{\mathrm{ab}}`$ is continuous, so agreement on this dense subgroup gives $`\mathrm{Art}_{K_v,A}(y)=\mathrm{Art}_{K_v}(y)^{-1}`$ for every $`y\in K_v^\times`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L92-L93)

```lean
/-- The local Artin map at v: a chosen homomorphism from K_v^× to the abelianised decomposition
group of A with χ(Art x) = −inv(χ, x) for all χ and x ∈ K^×. -/
def localArtin := epsilon fun f : (v.adicCompletion K)ˣ →* _ ↦ IsLocalArtin (decompGroup Γ A)
  (fixedFieldOf (decompGroup Γ A)) A (f.comp (map (algebraMap K _).1))
```
