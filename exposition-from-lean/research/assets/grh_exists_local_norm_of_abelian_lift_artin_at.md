---
type: lemma
title: "Triviality under the Artin character implies local norm membership"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_law, grh_local_artin_adele_norm, grh_artin_at_eq_of_local_artin_eq, lib_conjugacy_of_extended_valuations, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [grh_artin_at, grh_is_pro_galois, grh_place_over, grh_local_artin, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_localNorm_of_abelianLift_artinAt"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "210-213"
  statement_hash: "8c0815bf69b7"
  proof_hash: "162fe0f34fe4"
---

## Statement

Fix $`\Omega=\overline{\mathbb Q}`$. Let $`K`$ and $`L`$ be number fields with compatible embeddings $`K\hookrightarrow L\hookrightarrow\Omega`$ and $`K\hookrightarrow\Omega`$. Let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms, which is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Let $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous character, with $`\mathbb Q/\mathbb Z`$ discrete, and assume that its kernel $`H=\ker\chi`$, with its induced topology and action, is a profinite Galois group of $`\Omega/L`$. These conditions give faithful actions with the respective fixed fields on the respective Galois extensions, with compact, totally disconnected group topologies and open point stabilizers.

For every finite place $`w`$ of $`L`$, write $`v=w|_K`$ for the finite place below it. Let $`\mathrm{Art}_v\colon K_v^\times\to\Gamma/\overline{[\Gamma,\Gamma]}`$ denote the [local Artin homomorphism](../definitions/grh_artin_at.md), the local Artin map for the chosen valuation subring above $`v`$ followed by the map induced by inclusion of its decomposition group. Write $`\chi^{\mathrm{ab}}`$ for the character induced on this quotient. For every $`x\in K_v^\times`$, if $`\chi^{\mathrm{ab}}(\mathrm{Art}_v(x))=0`$ in $`\mathbb Q/\mathbb Z`$, then there exists $`y\in L_w^\times`$ such that

```math
\mathrm{N}_{L_w/K_v}(y)=x.
```

Here $`\mathrm{N}_{L_w/K_v}(y)`$ is the local norm, the $`v`$-component of the finite adelic norm of the finite idele of $`L`$ with component $`y`$ at $`w`$ and component $`1`$ everywhere else. With the character values written multiplicatively, as in the definition of $`\chi^{\mathrm{ab}}`$, the hypothesis is equality to $`1`$.

## Proof

By [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), applied to an abelian extension of $`K_v`$, the kernel of the norm residue symbol is the norm group. We apply this at the place of $`L`$ below the chosen valuation subring and then move to $`w`$.

Let $`A_v`$ be the [chosen valuation subring](../definitions/grh_place_over.md) over $`v`$ used in $`\mathrm{Art}_v`$; it lies over $`v`$, because such valuation subrings exist by [Existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md). Choose $`s\in D_{A_v}`$ with $`\mathrm{Art}_{K_v,A_v}(x)=[s]`$. Then $`\chi(s)=\chi^{\mathrm{ab}}(\mathrm{Art}_v(x))=0`$, so $`s\in H`$, and $`s`$ fixes $`L`$ because $`H`$ is a profinite Galois group of $`\Omega/L`$. Let $`w'`$ be the place of $`L`$ below $`A_v`$. The subgroup $`H`$ is normal with $`\Gamma/H`$ embedded in $`\mathbb Q/\mathbb Z`$, so $`L/K`$ is Galois with abelian group, and $`L_{w'}/K_v`$ is abelian. Item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ identifies $`D_{A_v}`$ with $`\mathrm{Gal}(\overline{K_v}/K_v)`$. By the relation recorded in [The Local Artin Map at a Finite Place](../definitions/grh_local_artin.md), the restriction of $`s`$ to $`L_{w'}`$ is the inverse of the norm residue symbol of $`x`$ for $`L_{w'}/K_v`$. This restriction is trivial, so the cited result gives $`y'\in L_{w'}^\times`$ with $`\mathrm{N}_{L_{w'}/K_v}(y')=x`$ for the field norm.

Both $`w`$ and $`w'`$ lie over $`v`$, so by [Existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md) (item 2) there is $`\tau\in\mathrm{Gal}(L/K)`$ with $`\tau w'=w`$. It extends to a $`K_v`$-isomorphism $`L_{w'}\to L_w`$, which preserves field norms, so $`y=\tau(y')`$ satisfies $`\mathrm{N}_{L_w/K_v}(y)=x`$ for the field norm.

Let $`a`$ be the finite idele with component $`y`$ at $`w`$ and $`1`$ elsewhere. As in the [compatibility of local Artin symbols with the adelic norm](grh_local_artin_adele_norm.md), base change along evaluation $`\mathbb A_f(K)\to K_v`$ takes the determinant defining the adelic norm of $`a`$ to the determinant of multiplication by $`a`$ on $`K_v\otimes_{\mathbb A_f(K)}\mathbb A_f(L)\cong\prod_{u\mid v}L_u`$. Projection onto $`L_w`$ is surjective. Multiplication by $`a`$ fixes its kernel pointwise, since $`a_u=1`$ for $`u\ne w`$, and induces multiplication by $`y`$ on the quotient $`L_w`$. The determinant on the kernel is $`1`$, and the determinant on the quotient is the field norm $`\mathrm{N}_{L_w/K_v}(y)`$. Their product is therefore $`x`$, as required for the $`v`$-component of the adelic norm.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L210-L213)

```lean
/-- Let L be the field cut out by the character χ, w a finite place of L above v. Every x in
K_v^× with χ(Art_v x) trivial is the local norm of an element of L_w^×. -/
lemma exists_localNorm_of_abelianLift_artinAt {w : FinPlace L} {x} (hx : abelianLift χ (artinAt Γ _
  x) = 1) : ∃ y, localNorm K w y = x := w.isPlaceOver_placeOver.localArtin_adeleNorm (ker χ).subtype
  (hj := IsScalarTower.algebraMap_apply K L Ω).2 (by aesop)
  (w.isPlaceOver_placeOver.isPlaceOver_below.abelianLift_artinAt χ x ▸ hx)
```
