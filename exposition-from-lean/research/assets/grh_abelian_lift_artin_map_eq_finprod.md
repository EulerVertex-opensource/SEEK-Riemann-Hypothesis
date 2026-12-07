---
type: lemma
title: "Character evaluation of the global Artin map as a product of local evaluations"
status: draft
source:
  kind: note
depends_on: [lib_global_artin_reciprocity, grh_artin_at_units_trivial_iff_unramified, lib_infinite_galois_theory, lib_ramified_primes_divide_discriminant, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [grh_artin_map_2, grh_artin_at, grh_is_pro_galois, grh_place_over, grh_inertia_group]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "abelianLift_artinMap_eq_finprod"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "147-154"
  statement_hash: "141a91ea2e75"
  proof_hash: "2dd437d83d20"
---

## Statement

Let $`K`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by ring automorphisms. Assume that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$: $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, the extension $`\Omega/K`$ is Galois, $`\Gamma`$ is a compact, totally disconnected topological group, and the stabilizer of each element of $`\Omega`$ is open.

Write $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$. For a continuous character $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$, with discrete target, let $`\chi^{\mathrm{ab}}`$ be its induced homomorphism on $`\Gamma^{\mathrm{ab}}`$, with the target written multiplicatively. Let $`\mathrm{Art}\colon\mathbb A_{K,f}^\times\to\Gamma^{\mathrm{ab}}`$ be the [global Artin map](../definitions/grh_artin_map_2.md). For each finite place $`v`$, let $`\mathrm{Art}_v\colon K_v^\times\to\Gamma^{\mathrm{ab}}`$ be the [local Artin homomorphism](../definitions/grh_artin_at.md), which applies the local Artin map for the chosen place above $`v`$ and then the map induced by inclusion of its decomposition group. Write $`a_v\in K_v^\times`$ for the component of a finite idele $`a`$ at $`v`$.

For every continuous character $`\chi`$ as above and every $`a\in\mathbb A_{K,f}^\times`$,

```math
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}(a)\bigr)
=\prod_{v\text{ finite}}\chi^{\mathrm{ab}}\bigl(\mathrm{Art}_v(a_v)\bigr).
```

The product is the finite-support product: the product of the factors different from the multiplicative identity, with value $`1`$ if there were infinitely many such factors. For each pair $`(\chi,a)`$, only finitely many factors differ from the multiplicative identity.

## Proof

The cited [global reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_global_artin_reciprocity.md) defines the idelic Artin map as the product of the local symbols. In this project the [global Artin map](../definitions/grh_artin_map_2.md) on finite ideles is chosen among homomorphisms with this product property, so we must show that the product has finite support and that some homomorphism has the property. Write $`X`$ for the group of continuous characters $`\Gamma\to\mathbb Q/\mathbb Z`$, written additively in this proof.

Finite support. Fix $`\chi\in X`$ and a finite idele $`a`$. Because $`a\in\mathbb A_{K,f}^\times`$ is a finite idele, $`|a_v|_v=1`$ for all but finitely many finite places $`v`$. Since $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ is continuous with discrete target, $`N=\ker\chi=\chi^{-1}(\{0\})`$ is an open normal subgroup of $`\Gamma`$. Because $`\Gamma`$ acts faithfully on $`\Omega`$ by ring automorphisms with fixed field $`K`$, the action gives an injective homomorphism $`\rho\colon\Gamma\to G_K=\mathrm{Gal}(\Omega/K)`$ whose image has fixed field $`K`$. For every finite subextension $`M=K(x_1,\dots,x_r)`$ of $`\Omega/K`$, the preimage $`\rho^{-1}(\mathrm{Gal}(\Omega/M))=\bigcap_{i=1}^r\mathrm{Stab}_\Gamma(x_i)`$ is a finite intersection of open subgroups of $`\Gamma`$ and is therefore open; since the cosets of these subgroups form a basis for the Krull topology on $`G_K`$ and $`\rho`$ is a homomorphism between topological groups, $`\rho`$ is continuous. By the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`G_K`$ is Hausdorff; because $`\Gamma`$ is compact, $`\rho(\Gamma)`$ is a closed subgroup of $`G_K`$ and $`\rho`$ is a homeomorphism onto $`\rho(\Gamma)`$. Since $`\Omega^{\rho(\Gamma)}=K`$, the same theorem gives $`\rho(\Gamma)=G_K`$, so $`\rho`$ identifies $`\Gamma`$ topologically with $`G_K`$ compatibly with the action on $`\Omega`$. In particular, $`\rho(N)`$ is an open (hence closed) subgroup of $`G_K`$, so by the same theorem the fixed field $`L=\Omega^N`$ is a finite extension of $`K`$ with $`\mathrm{Gal}(\Omega/L)=\rho(N)`$. By [ramified primes divide the discriminant](../library/neukirch_algebraic_number_theory/assets/lib_ramified_primes_divide_discriminant.md), only finitely many nonzero prime ideals $`v`$ of $`\mathcal O_K`$ ramify in $`L/K`$. For each finite place $`v`$, [decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ guarantees that a valuation subring of $`\Omega`$ lying over $`v`$ exists (as $`\mathcal O_K`$ is integral over $`\mathbb Z`$, its elements lie in every valuation subring $`A`$ of $`\Omega`$, so $`|\cdot|_A<1`$ on $`\mathcal O_K`$ agrees with membership in the maximal ideal $`\mathfrak m_A`$); hence the [chosen valuation subring](../definitions/grh_place_over.md) $`A_v`$ lies over $`v`$. For any $`v`$ unramified in $`L/K`$, the prime ideal $`\mathfrak P=\mathfrak m_{A_v}\cap\mathcal O_L`$ lies over $`v`$ and has ramification index $`e(\mathfrak P\mid v)=1`$. Under the identification $`\Gamma\cong G_K`$, the [inertia group](../definitions/grh_inertia_group.md) $`I_{A_v}`$ corresponds to the inertia group of $`A_v`$ in $`G_K`$, so item 4 of [decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ gives $`[I_{A_v}:I_{A_v}\cap N]=e(\mathfrak P\mid v)=1`$, and therefore $`I_{A_v}\subseteq N=\ker\chi`$. For every $`v`$ unramified in $`L/K`$ with $`|a_v|_v=1`$, [the units criterion for the local Artin homomorphism](grh_artin_at_units_trivial_iff_unramified.md) then gives $`\chi^{\mathrm{ab}}(\mathrm{Art}_v(a_v))=0`$. Since both exceptional sets of places are finite, only finitely many factors are nontrivial.

Existence. For a finite idele $`a`$ put $`s_a(\chi)=\sum_v\chi^{\mathrm{ab}}(\mathrm{Art}_v(a_v))`$, a finite sum by the previous paragraph. Since $`\chi\mapsto\chi^{\mathrm{ab}}`$ is additive, $`s_a\colon X\to\mathbb Q/\mathbb Z`$ is a homomorphism, and since each $`\mathrm{Art}_v`$ and each component map $`a\mapsto a_v`$ is a homomorphism, so is $`a\mapsto s_a`$. The group $`\Gamma^{\mathrm{ab}}`$ is profinite and abelian; its continuous characters have finite image, so they are exactly the $`\chi^{\mathrm{ab}}`$ with $`\chi\in X`$, and $`X`$ is a torsion group. By Pontryagin duality, evaluation $`\gamma\mapsto(\chi\mapsto\chi^{\mathrm{ab}}(\gamma))`$ is an isomorphism $`\Gamma^{\mathrm{ab}}\to\mathrm{Hom}(X,\mathbb Q/\mathbb Z)`$. Composing $`a\mapsto s_a`$ with its inverse gives a homomorphism $`f`$ with $`\chi^{\mathrm{ab}}(f(a))=s_a(\chi)`$ for all $`\chi`$ and $`a`$. Hence the choice defining $`\mathrm{Art}`$ returns a homomorphism with this property, which is the statement in multiplicative notation.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L147-L154)

```lean
/-- For every character χ of Γ and finite idele a, χ(Art a) is the finitely supported product
over the finite places v of χ(Art_v a_v). -/
@[local simp] lemma abelianLift_artinMap_eq_finprod : ∀ χ a, abelianLift χ (artinMap Γ a) = ∏ᶠ v,
  abelianLift χ (artinAt Γ v (ideleAt
  v a)) := have s χ a := (finite_ramified (isOpen_ker χ)).mp (.mono (finite_idele_val_ne_one a)
    fun v e n ↦ ((FinPlace.isPlaceOver_placeOver v).artinAt_units_trivial_iff_unramified χ).2
    (n _ (FinPlace.isPlaceOver_placeOver v)) (ideleAt v a) e)
  Classical.epsilon_spec (exists_hom_abelianLift_eq (.mk' (fun a ↦ .mk' _ fun χ ξ ↦
    .symm ((finprod_mul_distrib _ (s ξ a.toMul)).symm.trans (finprod_congr
    (by rcases artinAt _ · _; rfl)))) (by aesop (add simp (finprod_mul_distrib (s ..) (s ..))))))
```
