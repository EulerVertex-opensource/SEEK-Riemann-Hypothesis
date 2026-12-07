---
type: lemma
title: "Images of inertia elements are natural multiples of the image of a tame generator"
status: draft
source:
  kind: note
depends_on: [lib_tame_inertia_structure, lib_decomposition_inertia_algebraic_closure, grh_decomp_group_spec, lib_infinite_galois_theory]
uses_definitions: [grh_is_tame_generator_for, grh_is_pro_galois, grh_root_pow_hom, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsTameGeneratorFor.exists_apply_eq_nsmul"
  module: "Lib.ClassField.GreenbergWiles.SplitPrimeReciprocity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean"
  lines: "23-30"
  statement_hash: "da93ea0dd5d2"
  proof_hash: "d0b825e0f6f4"
---

## Statement

Let $`K`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`G`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms such that $`G`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`G`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, the extension $`\Omega/K`$ is Galois, $`G`$ is a compact, totally disconnected topological group, and every element of $`\Omega`$ has an open stabilizer in $`G`$.

Let $`m\in\mathbb N`$ be nonzero, let $`A`$ be a valuation subring of $`\Omega`$, and let $`v`$ be a nonzero prime ideal of $`\mathcal O_K`$. Assume $`A`$ lies over $`v`$, meaning that $`|x|_A<1`$ if and only if $`x\in v`$ for every $`x\in\mathcal O_K`$, where $`|\cdot|_A`$ is the multiplicative valuation attached to $`A`$ and elements of $`K`$ are viewed in $`\Omega`$. Assume also that $`m\cdot 1_{\mathcal O_K}\notin v`$.

Write $`I`$ for the inertia subgroup at $`A`$, consisting of the elements of $`G`$ that stabilize $`A`$ and act trivially on its residue field. Let $`\gamma,\tau\in G`$ with $`\tau\in I`$, and assume that $`\gamma`$ is a [tame generator](../definitions/grh_is_tame_generator_for.md) at $`A`$ for the exponent $`m`$. Explicitly, $`\gamma\in I`$ and there are $`\pi\in K^\times`$ and $`y\in\Omega^\times`$ such that $`|x|_A<1`$ if and only if $`|x|_A\le |\pi|_A`$ for every $`x\in K`$, $`y^m=\pi`$ in $`\Omega`$, and $`(\gamma\cdot y)/y=\zeta_m`$, where $`\zeta_m`$ is the image of $`1\in\mathbb Z/m\mathbb Z`$ under the [chosen homomorphism](../definitions/grh_root_pow_hom.md) $`k\mapsto\zeta_m^{k}`$ into $`\Omega^\times`$, so $`\zeta_m=\zeta_m^{1}`$.

Let $`V`$ be an abelian group equipped with a $`\mathbb Z/m\mathbb Z`$-module structure. Suppose $`f\colon G\to V`$ is locally constant and satisfies $`f(gk)=f(g)+f(k)`$ for all $`g,k\in I`$. Then there exists $`c\in\mathbb N`$ such that $`f(\tau)=c\cdot f(\gamma)`$, where the right-hand side denotes repeated addition.

## Proof

By [Structure of tame inertia](../library/neukirch_cohomology_number_fields/assets/lib_tame_inertia_structure.md), applied to the completion $`K_v`$: we show that $`f|_I`$ factors through the tame character $`\theta_m`$, and that $`\theta_m(\gamma)`$ generates $`\mu_m`$.

**Setting up.** The action gives a group homomorphism $`G\to\mathrm{Gal}(\Omega/K)`$, which is injective because $`G`$ acts faithfully on $`\Omega`$. Since $`\Omega/K`$ is Galois, the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) implies that $`\mathrm{Gal}(\Omega/K)`$ with the Krull topology is Hausdorff, with a basis of open sets given by cosets of $`\mathrm{Gal}(\Omega/M)`$ for finite subextensions $`M/K`$ in $`\Omega`$. Writing $`M=K(z_1,\dots,z_r)`$, the preimage of $`\mathrm{Gal}(\Omega/M)`$ in $`G`$ is the finite intersection of the stabilizers of $`z_1,\dots,z_r`$, which is open because point stabilizers in $`G`$ are open; thus the homomorphism $`G\to\mathrm{Gal}(\Omega/K)`$ is continuous. Since $`G`$ is compact, its image $`H\le\mathrm{Gal}(\Omega/K)`$ is compact and therefore closed in the Hausdorff Krull topology. Because $`G`$ has fixed field $`K`$ in $`\Omega`$, we have $`\Omega^H=K`$, so the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) gives $`H=\mathrm{Gal}(\Omega/\Omega^H)=\mathrm{Gal}(\Omega/K)`$. Thus $`G\to\mathrm{Gal}(\Omega/K)`$ is a continuous bijective homomorphism from a compact group onto a Hausdorff group, hence a homeomorphism identifying $`G`$ with $`\mathrm{Gal}(\Omega/K)`$ as topological groups. Let $`p`$ be the residue characteristic of $`v`$. Since $`m\cdot1\notin v`$, $`p\nmid m`$. By item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline K`$, an embedding of $`\Omega`$ into an algebraic closure of $`K_v`$ through the place $`A`$ identifies the decomposition group $`D_A=\{g\in G:g(A)=A\}`$ with the absolute Galois group of $`K_v`$, and $`I`$ with its inertia subgroup. Let $`P\le I`$ be the wild inertia subgroup, the unique pro-$`p`$ Sylow subgroup of $`I`$.

The condition on $`\pi`$ says that $`\pi\in K^\times`$ has the largest value less than $`1`$ for $`|\cdot|_A`$ on $`K`$. As $`A`$ lies over $`v`$, the restriction of $`|\cdot|_A`$ to $`K`$ is equivalent to the $`v`$-adic valuation, so $`\pi`$ is a uniformizer of $`K_v`$. The element $`y`$ is a root of $`X^m-\pi`$, and $`m`$ is prime to $`p`$, so the cited theorem gives the continuous surjective homomorphism

```math
\theta_m\colon I\to\mu_m,\qquad \sigma\mapsto\frac{\sigma(y)}{y},
```

which does not depend on the choice of uniformizer or root, and whose kernel contains $`P`$.

**Factoring $`f`$.** Taking $`g=k=1`$ in the additivity gives $`f(1)=0`$, so $`f|_I\colon I\to V`$ is a group homomorphism. Since $`f`$ is locally constant, its kernel $`N\le I`$ contains a neighbourhood of $`1`$ in $`I`$, hence is an open subgroup, normal since $`I/N`$ embeds in the abelian group $`V`$. So $`I/N`$ is a finite abelian group, and its exponent divides $`m`$, because $`V`$ is a $`\mathbb Z/m\mathbb Z`$-module. The image of the pro-$`p`$ group $`P`$ in $`I/N`$ is a finite $`p`$-group whose exponent divides $`m`$, so it is trivial, and $`P\le N`$. By the cited theorem $`I/P`$ is procyclic, so every finite quotient of $`I/P`$ of exponent dividing $`m`$ is a quotient of $`(I/P)/(I/P)^m`$, which $`\theta_m`$ identifies with $`\mu_m`$. Hence

```math
f|_I=h\circ\theta_m
```

for an additive homomorphism $`h\colon\mu_m\to V`$, with $`\mu_m`$ written multiplicatively.

**The generator.** By the definition of a tame generator, $`\theta_m(\gamma)=\gamma(y)/y=\zeta_m`$. The [chosen homomorphism](../definitions/grh_root_pow_hom.md) $`k\mapsto\zeta_m^{k}`$ is injective on $`\mathbb Z/m\mathbb Z`$, so $`\zeta_m`$ has order $`m`$ and generates $`\mu_m`$. Hence $`\theta_m(\tau)=\zeta_m^{c}`$ for some $`c\in\{0,\dots,m-1\}`$, and

```math
f(\tau)=h(\zeta_m^{c})=c\cdot h(\zeta_m)=c\cdot f(\gamma).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean#L23-L30)

```lean
/-- Let A lie over v ∤ m, γ satisfy `IsTameGeneratorFor`, V be killed by m, and f : G → V be locally
constant and additive on inertia. For τ in inertia, f(τ) is a multiple of f(γ). -/
lemma IsTameGeneratorFor.exists_apply_eq_nsmul (h : IsPlaceOver A v) (hm : ↑m ∉ v.1) {γ τ} (hγ :
  IsTameGeneratorFor m A γ) (hτ : τ ∈ inertiaGroup G A) {V} [AddCommGroup V] [Module (ZMod m) V]
  (f : G → V) (l : IsLocallyConstant f) (a : ∀ g ∈ inertiaGroup G A, ∀ k ∈ inertiaGroup G A, f (g *
  k) = f g + f k) : ∃ c : ℕ, f τ = c • f γ := hγ.rec fun i ⟨π, y, u, hy, e⟩ ↦ (((h.decompGroup_spec
  G).1.tame_inertia ((h.decompGroup_spec G).2.2 u) (h.valuation_natCast_eq_one_iff.2 hm)
  congr($hy.1) (.mk' _ (a _ ·.2 _ ·.2)) (l _).preimage_val.preimage_val (char_nsmul_eq_zero m <|
  f ·) (P := Multiplicative V)).2 ⟨⟨_, i.1⟩, i⟩).1 (by simpa [← e,
  ← IsPrimitiveRoot.coe_units_iff] using! isPrimitiveRoot_rootPowHom_one Ω m) ⟨⟨τ, hτ.1⟩, hτ⟩
```
