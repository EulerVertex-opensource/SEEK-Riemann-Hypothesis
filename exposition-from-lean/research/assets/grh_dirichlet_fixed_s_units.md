---
type: lemma
title: "Equivariant Dirichlet theorem for fixed S-units"
status: draft
source:
  kind: note
depends_on: [lib_s_unit_theorem, grh_dirichlet_unit_theorem, lib_infinite_galois_theory]
uses_definitions: [grh_ord_rat, grh_is_pro_galois]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "dirichlet_fixedSUnits"
  module: "Lib.ClassField.GreenbergWiles.EquivariantUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/EquivariantUnits.lean"
  lines: "57-81"
  statement_hash: "f657378b49c1"
  proof_hash: "d1bad7b1ff2f"
---

## Statement

Let $`G`$ be a group with a topology, let $`K`$ be a number field, and let $`N`$ be a nonzero natural number. Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, equipped with a $`K`$-algebra structure and an action of $`G`$ by field automorphisms. Assume that $`G`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`G`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, the extension $`\Omega/K`$ is Galois, $`G`$ is a compact, totally disconnected topological group, and the stabilizer of each element of $`\Omega`$ is open.

Let $`Q`$ be an open normal subgroup of $`G`$. For a valuation subring $`B`$ of $`\Omega`$, write $`v_B`$ for its multiplicative valuation. Let $`P=\Sigma_\Omega(N\infty)`$ be the set of places of $`\Omega`$ above $`N`$ and $`\infty`$, the disjoint union of the valuation subrings $`B`$ with $`v_B(N)<1`$ and the infinite places of $`\Omega`$, with $`G`$ acting by transport of places. Let $`X=Q\backslash P`$ be the set of $`Q`$-orbits. Let $`E=(\overline{\mathbb Z}[1/N]^\times)^Q`$ be the group of $`N`$-units fixed by $`Q`$, that is, the group of $`u\in\Omega^\times`$ fixed by $`Q`$ such that $`u\in B^\times`$ for every valuation subring $`B`$ with $`v_B(N)=1`$. Write $`E`$ additively as a $`\mathbb Z`$-module. The induced action of $`G/Q`$ on $`E\times\mathbb Z`$ acts trivially on the second factor.

Then $`E`$ is finitely generated over $`\mathbb Z`$. There is a family of $`\mathbb Z`$-linear maps $`\Lambda_z:E\times\mathbb Z\to\mathbb R`$, indexed by $`z\in X`$, such that for every $`g\in G/Q`$, every $`z\in X`$, and every $`y\in E\times\mathbb Z`$,

```math
\Lambda_z(g^{-1}\cdot y)=\Lambda_{g\cdot z}(y).
```

The family is linearly independent over $`\mathbb R`$ in $`\mathrm{Hom}_{\mathbb Z}(E\times\mathbb Z,\mathbb R)`$ with pointwise scalar multiplication, and

```math
\mathrm{rank}_{\mathbb Z}(E\times\mathbb Z)\le \#X.
```

## Proof

By [Dirichlet's S-unit theorem](../library/neukirch_algebraic_number_theory/assets/lib_s_unit_theorem.md), applied to the fixed field $`L=\Omega^Q`$, after identifying the data of the statement with the $`S`$-units of $`L`$.

First we identify $`G`$ with $`\mathrm{Gal}(\Omega/K)`$ equipped with the Krull topology. Since $`\Omega/K`$ is Galois, the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) shows that $`\mathrm{Gal}(\Omega/K)`$ is a compact, Hausdorff topological group whose open sets have a basis of cosets $`\sigma\mathrm{Gal}(\Omega/M)`$ for finite subextensions $`M/K`$ of $`\Omega`$. The action of $`G`$ on $`\Omega`$ fixes $`K`$ pointwise and hence defines a group homomorphism $`\Phi\colon G\to\mathrm{Gal}(\Omega/K)`$. For any finite subextension $`M/K`$ of $`\Omega`$, choosing a finite $`K`$-basis $`x_1,\dots,x_r`$ of $`M`$ gives $`\Phi^{-1}(\mathrm{Gal}(\Omega/M))=\bigcap_{i=1}^r\mathrm{Stab}_G(x_i)`$, which is open in $`G`$ because each point stabilizer is open by the [profinite Galois group](../definitions/grh_is_pro_galois.md) hypothesis; since $`G`$ is a topological group, the preimage of every basic open coset $`\sigma\mathrm{Gal}(\Omega/M)`$ is either empty or a coset of this open subgroup, so $`\Phi`$ is continuous. As $`G`$ is compact, $`\Phi(G)`$ is compact and hence closed in the Hausdorff group $`\mathrm{Gal}(\Omega/K)`$, and its fixed field is $`\Omega^{\Phi(G)}=\Omega^G=K`$; by the Galois correspondence, $`\Phi(G)=\mathrm{Gal}(\Omega/K)`$, so $`\Phi`$ is surjective. Because $`G`$ acts faithfully on $`\Omega`$, $`\Phi`$ is also injective, hence a continuous bijection from a compact space to a Hausdorff space and therefore a homeomorphism.

Since $`Q`$ is an open normal subgroup of $`G`$, its image $`\Phi(Q)`$ is an open (hence also closed, as its complement is a union of open cosets) normal subgroup of $`\mathrm{Gal}(\Omega/K)`$ with fixed field $`\Omega^{\Phi(Q)}=\Omega^Q=L`$. By the Galois correspondence, $`L/K`$ is a finite extension—so $`L`$ is a number field—and $`\Phi(Q)=\mathrm{Gal}(\Omega/L)`$, identifying $`Q`$ with $`\mathrm{Gal}(\Omega/L)`$. Moreover, $`L/K`$ is algebraic and separable because $`\Omega/K`$ is Galois; since $`Q`$ is normal in $`G`$, every $`g\in G`$ satisfies $`q\cdot(g\cdot x)=g\cdot((g^{-1}qg)\cdot x)=g\cdot x`$ for all $`x\in L`$ and $`q\in Q`$, so $`g(L)\subseteq L`$. By surjectivity of $`\Phi`$, every $`K`$-automorphism of $`\Omega`$ preserves $`L`$, hence $`L/K`$ is normal (as $`\Omega/K`$ is normal) and therefore Galois, and the action of $`G`$ on $`L`$ descends to an action of $`G/Q`$ on $`L`$ by field automorphisms. Let $`S`$ be the set of places of $`L`$ above $`N`$ and above $`\infty`$; it is finite because $`N\ne0`$, and it contains the archimedean places. Every place of $`\Omega`$ above $`N`$ or $`\infty`$ restricts to a place of $`L`$ in $`S`$, every place in $`S`$ extends to $`\Omega`$, and $`Q=\mathrm{Gal}(\Omega/L)`$ acts transitively on the extensions of a given place of $`L`$. Hence restriction gives a $`G/Q`$-equivariant bijection $`X=Q\backslash P\to S`$, and we identify $`X`$ with $`S`$. An element $`u\in\Omega^\times`$ fixed by $`Q`$ lies in $`L^\times`$, and the condition $`u\in B^\times`$ for all valuation subrings $`B`$ with $`\lvert N\rvert_B=1`$ says that $`\lvert u\rvert_v=1`$ for every place $`v\notin S`$ of $`L`$. Thus $`E=\mathcal O_{L,S}^\times`$.

For $`z\in X=S`$ let $`\lvert\cdot\rvert_z`$ be the normalized absolute value of $`L`$ at $`z`$, and put
```math
\Lambda_z(u,n)=\log\lvert u\rvert_z+n\qquad(u\in E,\ n\in\mathbb Z).
```
This is $`\mathbb Z`$-linear in the additive notation of $`E`$. For $`g\in G/Q`$ the automorphism $`g`$ of $`L`$ carries the place $`z`$ to $`g\cdot z`$ and the normalized absolute values correspond, so $`\lvert g^{-1}u\rvert_z=\lvert u\rvert_{g\cdot z}`$. Since $`G/Q`$ acts trivially on the factor $`\mathbb Z`$, this gives $`\Lambda_z(g^{-1}\cdot(u,n))=\Lambda_{g\cdot z}(u,n)`$.

The theorem gives $`E\cong\mu(L)\times\mathbb Z^{\#S-1}`$, so $`E`$ is finitely generated and $`\mathrm{rank}_{\mathbb Z}(E\times\mathbb Z)=\#S=\#X`$. For linear independence, let $`\Lambda=(\Lambda_z)_{z\in X}\colon E\times\mathbb Z\to\mathbb R^X`$. Then $`\Lambda(u,n)=\lambda(u)+n\,\mathbf 1`$, where $`\lambda`$ is the logarithmic map of the theorem and $`\mathbf 1=(1,\dots,1)`$. The image of $`\lambda`$ is a complete lattice in the hyperplane $`\{x:\sum_zx_z=0\}`$, so it spans that hyperplane over $`\mathbb R`$, and $`\mathbf 1`$ lies outside it because $`\sum_z1=\#X\ne0`$. Hence the image of $`\Lambda`$ spans $`\mathbb R^X`$. If $`\sum_zc_z\Lambda_z=0`$ with $`c_z\in\mathbb R`$, then the linear form $`x\mapsto\sum_zc_zx_z`$ vanishes on a spanning set of $`\mathbb R^X`$, so every $`c_z=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/EquivariantUnits.lean#L57-L81)

```lean
/-- Equivariant Dirichlet theorem: with X the places above N∞ of the field of Q, its N-units E
are finitely generated, rank(E × ℤ) ≤ #X, and there are ℝ-linearly independent additive maps
Λ_z : E × ℤ → ℝ (z ∈ X) with Λ_z(g⁻¹y) = Λ_{gz}(y). -/
lemma dirichlet_fixedSUnits (Q :
  OpenNormalSubgroup G) : let X := orbitRel.Quotient Q.1.1 (PlaceAboveS N)
  Module.Finite ℤ (fixedSUnits N Q) ∧ ∃ Λ : X → _ →ₗ[ℤ] ℝ, (∀ g z y,
    Λ z ((fixedSUnitsRep N Q).prod (.trivial _ _ ℤ)
    g⁻¹ y) = Λ (g • z) y) ∧ LinearIndependent ℝ Λ ∧ finrank ℤ (fixedSUnits N Q × ℤ) ≤ .card X := by
  have := (@finite_natCast_mem (fixedFieldOf Q.1.1) _ _ N _).fintype
  let ⟨_, rk⟩ := SUnit.dirichlet_unit_theorem this.finite
  let e := Equiv.ofBijective _ (PlaceAboveS.bijective_orbits Q.1.1 N FinPlace.isPlaceOver_placeOver)
  let ε : Additive (unit ..) →+ fixedSUnits N Q :=
    .mk' (⟨_, ofBase_mem_sUnits.2 ·.2, Subtype.prop _⟩) (by tauto)
  have hε : Surjective ε.toIntLinearMap := fun ⟨y, h, k⟩ ↦ by
    obtain ⟨x, ⟨⟩⟩ := (DiscreteUnits.ofBase_bijective _).2 ⟨y, k⟩; exists ⟨x,
      ofBase_mem_sUnits (G := Q.1.1).1 h⟩
  let lg y n : PlaceAboveS N → ℝ := Sum.rec (ordRat K ·.1 y) fun w ↦ (w y.toMul.1).log + n
  have hl (g : G) y n : ∀ z, lg (unitsRep g⁻¹ y) n z = lg y n (g • z) := by rintro ⟨B⟩; simp [lg,
    ← (exists_isPlaceOver_of_val_ne_one K out B.2.ne).choose_spec.ordRat_smul g]; repeat rfl
  use .of_surjective _ hε, fun x ↦ AddMonoidHom.toIntLinearMap (.mk' (fun (y, n) ↦ x.lift (lg y n)
    (by rintro _ _ ⟨g, rfl⟩; erw [← hl, y.2.2 g⁻¹])) (by obtain ⟨⟨⟩⟩ := x <;> simp [Real.log_mul,
    lg, add_add_add_comm])), Quotient.ind₂ (by tauto), (linearIndependent_equiv e).1 (.of_comp (pi
    (applyₗ' ℝ <| ·.map ε id)) (linearIndependent_sUnit_log (fun v _ ↦ Rat.cast_eq_zero.trans
    (v.1.isPlaceOver_placeOver.isPlaceOver_below.ordRat_eq_zero_iff.trans
    v.1.isPlaceOver_placeOver.valuationVia_eq_one_iff)) fun w _ ↦ congr(($(
    surjInv_eq comap_surjective w) _).log + _))), Nat.card_congr e ▸ finrank_le_of_rank_le ?_
  grw [rank_eq_of_surjective fst_surjective, ker_fst, rank_range_le, rank_le_of_surjective _ hε]
  simp [← rk]
```
