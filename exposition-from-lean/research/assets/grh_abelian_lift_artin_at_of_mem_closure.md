---
type: lemma
title: "The Artin character vanishes on limits of global norms"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_law, lib_conjugacy_of_extended_valuations, lib_decomposition_inertia_algebraic_closure, lib_infinite_galois_theory]
uses_definitions: [grh_artin_at, grh_is_pro_galois, grh_cyclic_class, grh_place_over, grh_local_artin, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "abelianLift_artinAt_of_mem_closure"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "196-202"
  statement_hash: "93906a915d6d"
  proof_hash: "e2c14367d84e"
---

## Statement

Fix the algebraic closure $`\Omega=\overline{\mathbb Q}`$ used in the construction. Let $`K`$ and $`L`$ be number fields with compatible field maps $`K\to L\to\Omega`$ and $`K\to\Omega`$. Let $`\Gamma`$ be a group with a topology and an action by field automorphisms on $`\Omega`$, and assume that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. In this condition $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, and $`\Gamma`$ is a compact, totally disconnected topological group with open stabilizers of elements of $`\Omega`$.

Let $`\chi:\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous character, with the target given the discrete topology. Assume that its kernel $`\ker\chi`$, with the subgroup topology and the restricted action, is a profinite Galois group of $`\Omega/L`$. Write $`\chi^{\mathrm{ab}}`$ for the induced homomorphism from the topological abelianization $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$ to $`\mathbb Q/\mathbb Z`$ written multiplicatively.

For any finite place $`v`$ of $`K`$, let $`K_v`$ be its completion and $`\iota_v:K\to K_v`$ the canonical embedding. Write $`\mathrm{Art}_v:K_v^\times\to\Gamma^{\mathrm{ab}}`$ for the [local Artin homomorphism](../definitions/grh_artin_at.md), obtained from the local Artin map for the chosen place of $`\Omega`$ above $`v`$ by inclusion of its decomposition group. If $`u\in K_v^\times`$ has underlying value in the closure in $`K_v`$ of $`\{\iota_v(N_{L/K}(z)):z\in L\}`$, then

```math
\chi^{\mathrm{ab}}\bigl(\mathrm{Art}_v(u)\bigr)=1.
```

Here $`1`$ is the multiplicative notation for the zero class of $`\mathbb Q/\mathbb Z`$.

## Proof

Write $`L_w`$ for the completion of $`L`$ at the place $`w`$ obtained by restricting to $`L`$ the chosen place of $`\Omega`$ above $`v`$ used in $`\mathrm{Art}_v`$. By [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), applied to an abelian extension $`L_w/K_v`$, the norm residue symbol of $`u`$ is trivial on $`L_w`$ exactly when $`u\in\mathrm{N}_{L_w/K_v}L_w^\times`$. We check that $`u`$ lies in this norm group and translate back to $`\chi`$.

Identify $`K`$ and $`L`$ with their images in $`\Omega`$ via the compatible embeddings $`K\to L\to\Omega`$ and $`K\to\Omega`$. Since $`\Gamma`$ acts on $`\Omega`$ by field automorphisms fixing $`K`$ pointwise, its action defines a group homomorphism $`\alpha\colon\Gamma\to\mathrm{Gal}(\Omega/K)`$, where $`\mathrm{Gal}(\Omega/K)`$ carries the Krull topology. By [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`\mathrm{Gal}(\Omega/K)`$ is compact and Hausdorff, and the subgroups $`\mathrm{Gal}(\Omega/M)`$ for finite subextensions $`M/K`$ form a neighborhood basis of the identity. Each such $`M`$ is generated over $`K`$ by finitely many elements $`x_1,\dots,x_r\in\Omega`$, so $`\alpha^{-1}(\mathrm{Gal}(\Omega/M))`$ is the finite intersection of the point stabilizers of $`x_1,\dots,x_r`$ in $`\Gamma`$, which is open by hypothesis; as $`\alpha`$ is a homomorphism of topological groups, it is continuous. It is injective by faithfulness of the action. Since $`\Gamma`$ is compact and $`\mathrm{Gal}(\Omega/K)`$ is Hausdorff, $`\alpha(\Gamma)`$ is compact and therefore closed in $`\mathrm{Gal}(\Omega/K)`$. Its fixed field in $`\Omega`$ is $`\Omega^\Gamma=K`$, so the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) gives $`\alpha(\Gamma)=\mathrm{Gal}(\Omega/K)`$. Being a continuous bijection from a compact space onto a Hausdorff space, $`\alpha\colon\Gamma\xrightarrow{\sim}\mathrm{Gal}(\Omega/K)`$ is a topological group isomorphism. Since $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ is continuous with discrete target, $`\ker\chi`$ is open and hence closed in $`\Gamma`$, so $`\alpha(\ker\chi)`$ is a closed subgroup of $`\mathrm{Gal}(\Omega/K)`$ with fixed field $`L`$ (as $`\ker\chi`$ is a profinite Galois group of $`\Omega/L`$). By the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`\alpha(\ker\chi)=\mathrm{Gal}(\Omega/L)`$. Because $`\ker\chi`$ is normal in $`\Gamma`$, $`\mathrm{Gal}(\Omega/L)`$ is normal in $`\mathrm{Gal}(\Omega/K)`$, so every automorphism of $`\Omega/K`$ preserves $`L=\Omega^{\mathrm{Gal}(\Omega/L)}`$. Thus $`L/K`$ is a finite Galois extension, and restriction from $`\Omega`$ to $`L`$ yields $`\mathrm{Gal}(L/K)\cong\mathrm{Gal}(\Omega/K)/\mathrm{Gal}(\Omega/L)\cong\Gamma/\ker\chi`$, which embeds into $`\mathbb Q/\mathbb Z`$ via $`\chi`$ and is therefore abelian.

Let $`A_v`$ be the [chosen valuation subring](../definitions/grh_place_over.md) over $`v`$ used in $`\mathrm{Art}_v`$; it lies over $`v`$, because such valuation subrings exist by [Existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md) (item 1). Put $`D=D_{A_v}`$, and let $`w`$ be the place of $`L`$ below $`A_v`$, given by the prime ideal $`\mathfrak m_{A_v}\cap\mathcal O_L`$. The topological group isomorphism $`\alpha`$ carries $`D`$ to the Krull decomposition group of $`A_v`$ in $`\mathrm{Gal}(\Omega/K)`$, which item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$ identifies with $`\mathrm{Gal}(\overline{K_v}/K_v)`$ via an embedding $`\Omega\hookrightarrow\overline{K_v}`$ extending $`\iota_v`$ and inducing $`A_v`$. In $`\overline{K_v}`$, the completion $`L_w`$ of $`L`$ at $`w`$ is generated over $`K_v`$ by the image of $`L`$, so $`L_w/K_v`$ is finite abelian (its Galois group embeds into $`\mathrm{Gal}(L/K)`$ by restriction). Choose $`s\in D`$ with $`\mathrm{Art}_{K_v,A_v}(u)=[s]`$. Then $`\chi^{\mathrm{ab}}(\mathrm{Art}_v(u))`$ equals $`\chi(s)`$ written multiplicatively, so it suffices to show that $`s\in\ker\chi`$, that is, since $`\alpha(\ker\chi)=\mathrm{Gal}(\Omega/L)`$, that $`s`$ fixes $`L`$. By the relation recorded in [The Local Artin Map at a Finite Place](../definitions/grh_local_artin.md) and compatibility of local norm residue symbols under restriction, the restriction of $`s`$ to $`L_w`$ is the inverse of the norm residue symbol of $`u`$ for $`L_w/K_v`$.

The group $`\mathrm{N}_{L_w/K_v}L_w^\times`$ contains $`(K_v^\times)^m`$ for $`m=[L_w:K_v]`$, since $`\mathrm{N}_{L_w/K_v}(c)=c^m`$ for $`c\in K_v^\times`$, and $`(K_v^\times)^m`$ is open in $`K_v^\times`$ by Hensel's lemma; so the norm group is open, hence closed. For $`z\in L^\times`$, the decomposition $`L\otimes_KK_v=\prod_{w'\mid v}L_{w'}`$ gives $`\iota_v(\mathrm{N}_{L/K}(z))=\prod_{w'\mid v}\mathrm{N}_{L_{w'}/K_v}(z)`$. By [Existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md) (item 2), the places $`w'\mid v`$ are conjugate under $`\mathrm{Gal}(L/K)`$, so every $`L_{w'}`$ is $`K_v`$-isomorphic to $`L_w`$ and has the same norm group. Hence $`\iota_v(\mathrm{N}_{L/K}(z))\in\mathrm{N}_{L_w/K_v}L_w^\times`$. Since $`u\ne0`$, it lies in the closure of these nonzero values, and therefore in the closed norm group. So the restriction of $`s`$ to $`L_w`$ is trivial, $`s`$ fixes $`L\subseteq L_w`$, and $`\chi^{\mathrm{ab}}(\mathrm{Art}_v(u))=\chi(s)=0`$, which is the identity $`1`$ in multiplicative notation.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L196-L202)

```lean
/-- Let the continuous character χ : Γ → ℚ/ℤ cut out the finite extension L of K. If u ∈ K_v^×
is a limit in K_v of norms from L to K, then χ vanishes on the local Artin symbol Art_v(u). -/
lemma abelianLift_artinAt_of_mem_closure {v : FinPlace K} {u} (h : u.1 ∈ _root_.closure
    (.range (algebraMap K _ <| Algebra.norm K (S := L) ·)) := by exact adeleNorm_mem_closure) :
  abelianLift χ (artinAt Γ v u) = 1 := Units.isOpenMap_val.preimage_closure_subset_closure_preimage
  h _ ⟨⟨((continuous_abelianLift χ).comp (continuous_hom_locField_units _)).1 {1}ᶜ ⟨⟩⟩, fun w ⟨z,
  e⟩ ↦ (Units.ext e : ideleAt v (principalIdele (.map (Algebra.norm K) (.mk0 z (by simpa [·] using
  e.symm)))) = w) ▸ v.isPlaceOver_placeOver.abelianLift_artinAt_eq_one_iff.2
  (congrArg _ ((cyclicClass_eq_zero_iff_norm _).2 ⟨_, rfl⟩))⟩
```
