---
type: lemma
title: "Factorization of finite idele homomorphisms through the global Artin map"
status: draft
source:
  kind: note
depends_on: [lib_global_reciprocity_kernel_topology, grh_artin_map_adele_norm, grh_artin_map_principal_idele, grh_artin_map_surjective_2, grh_char_artin_map_eq_one_iff, grh_continuous_artin_map_2, grh_exists_kummer_chars, grh_exists_sup_ideles_unit_off_eq_top, lib_infinite_galois_theory]
uses_definitions: [grh_artin_map_2, grh_to_hom, grh_is_pro_galois, lib_local_global_artin_maps]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_comp_artinMap"
  module: "Lib.ClassField.Global.Avatars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/Avatars.lean"
  lines: "161-204"
  statement_hash: "c47725e2f5a8"
  proof_hash: "c8113e1cf493"
---

## Statement

Let $`K`$ be a totally complex number field with a chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms, such that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, and $`\Gamma`$ is a compact, totally disconnected topological group in which the stabilizer of every element of $`\Omega`$ is open. Write $`\mathbb A_{K,f}^\times`$ for the group of finite ideles, $`t\mapsto t_f`$ for the diagonal principal idele homomorphism $`K^\times\to\mathbb A_{K,f}^\times`$, $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$, $`q_\Gamma:\Gamma\to\Gamma^{\mathrm{ab}}`$ for the quotient map, and $`\mathrm{Art}_K:\mathbb A_{K,f}^\times\to\Gamma^{\mathrm{ab}}`$ for the [global Artin map](../definitions/grh_artin_map_2.md) for $`\Gamma`$.

Let $`C`$ be a group equipped with a $`T_1`$ topology. Suppose $`\theta:\mathbb A_{K,f}^\times\to C`$ is a continuous group homomorphism and $`\theta(t_f)=1`$ for every $`t\in K^\times`$. Then there exists a continuous group homomorphism $`\mu:\Gamma\to C`$ such that, for every $`a\in \mathbb A_{K,f}^\times`$ and every $`g\in\Gamma`$, if $`\mathrm{Art}_K(a)=q_\Gamma(g)`$ then $`\mu(g)=\theta(a)`$.

## Proof

We extend $`\theta`$ to all ideles, trivially at the archimedean places, and factor it through the topological isomorphism $`C_K/D_K\cong\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ of [Kernel of the global reciprocity map and the topological isomorphism](../library/neukirch_algebraic_number_theory/assets/lib_global_reciprocity_kernel_topology.md). In this proof $`\mathrm{Art}_K`$ denotes the global Artin map of the statement.

**Setting up.** Since $`\Gamma`$ acts on $`\Omega`$ by field automorphisms with fixed field $`K`$, the action induces a group homomorphism $`\varphi\colon\Gamma\to G_K=\mathrm{Gal}(\Omega/K)`$, which is injective because the action is faithful. By the [Fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`G_K`$ with the Krull topology is a compact, Hausdorff, totally disconnected topological group with open neighborhood basis at the identity given by $`\mathrm{Gal}(\Omega/M)`$ for finite subextensions $`M/K`$. Each such $`M`$ is generated over $`K`$ by finitely many elements $`z_1,\dots,z_r\in\Omega`$, so $`\varphi^{-1}(\mathrm{Gal}(\Omega/M))`$ is the intersection of the stabilizers of $`z_1,\dots,z_r`$ in $`\Gamma`$, hence open; as $`\varphi`$ is a homomorphism between topological groups, it is continuous. Let $`H=\varphi(\Gamma)\subseteq G_K`$ be its image. Continuity of $`\varphi`$ and compactness of $`\Gamma`$ make $`H`$ compact, hence closed in the Hausdorff Krull topology on $`G_K`$. Since the fixed field $`\Omega^H`$ is $`K`$ by hypothesis, the infinite Galois correspondence of the same theorem gives $`H=\mathrm{Gal}(\Omega/\Omega^H)=G_K`$, so $`\varphi`$ is surjective. Being a continuous bijective homomorphism from a compact group onto a Hausdorff group, $`\varphi`$ is an isomorphism of topological groups, identifying $`\Gamma`$ with $`G_K`$ and $`\Gamma^{\mathrm{ab}}`$ with $`\mathrm{Gal}(K^{\mathrm{ab}}/K)`$. Let $`r_K\colon I_K\to\mathrm{Gal}(K^{\mathrm{ab}}/K)`$ be the global norm residue symbol, the product of the local symbols, as in [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md). For a finite idele $`a`$ write $`\iota(a)\in I_K`$ for the idele with the same finite components and component $`1`$ at the archimedean places. By the relation recorded in the definition of the [global Artin homomorphism](../definitions/grh_artin_map_2.md),

```math
\mathrm{Art}_K(a)=r_K(\iota(a))^{-1}\qquad(a\in\mathbb A_{K,f}^\times).
```

**Factoring the extension of $`\theta`$.** Write $`I_K=\mathbb A_{K,f}^\times\times\prod_{v\mid\infty}K_v^\times`$ and let $`\Theta\colon I_K\to C`$ be $`\Theta(\alpha)=\theta(\alpha_f)`$, where $`\alpha_f`$ is the finite part of $`\alpha`$. It is a continuous homomorphism. It is trivial on the subgroup $`I_{K,\infty}^0`$ of the cited theorem, whose elements have finite part $`1`$. For $`t\in K^\times`$, the finite part of the principal idele $`t`$ is $`t_f`$, so $`\Theta(t)=\theta(t_f)=1`$. Since $`C`$ is $`T_1`$, the set $`\{1\}`$ is closed, so $`\ker\Theta`$ is a closed subgroup containing $`K^\times I_{K,\infty}^0`$. By item 2 of the cited theorem, $`\ker\Theta`$ therefore contains $`\ker r_K`$, the closure of $`K^\times I_{K,\infty}^0`$.

By items 1 to 3 of the cited theorem, $`r_K`$ is the composite of the quotient maps $`I_K\to C_K\to C_K/D_K`$ with the topological isomorphism $`C_K/D_K\cong\mathrm{Gal}(K^{\mathrm{ab}}/K)`$. Quotient maps of topological groups are open, so $`r_K`$ is a continuous, open surjection. Hence $`\Theta`$, which is trivial on $`\ker r_K`$, factors as $`\Theta=\bar\mu\circ r_K`$ for a unique homomorphism $`\bar\mu\colon\mathrm{Gal}(K^{\mathrm{ab}}/K)\to C`$, and $`\bar\mu`$ is continuous: for $`W\subseteq C`$ open, $`\bar\mu^{-1}(W)=r_K(\Theta^{-1}(W))`$ is open.

**The homomorphism $`\mu`$.** Define $`\mu\colon\Gamma\to C`$ by $`\mu(g)=\bar\mu\bigl(q_\Gamma(g)^{-1}\bigr)`$. Since $`\Gamma^{\mathrm{ab}}`$ is abelian, $`g\mapsto q_\Gamma(g)^{-1}`$ is a continuous homomorphism, so $`\mu`$ is a continuous homomorphism. Let $`a\in\mathbb A_{K,f}^\times`$ and $`g\in\Gamma`$ with $`\mathrm{Art}_K(a)=q_\Gamma(g)`$. Then $`r_K(\iota(a))=q_\Gamma(g)^{-1}`$, and since $`\iota(a)_f=a`$,

```math
\theta(a)=\Theta(\iota(a))=\bar\mu\bigl(r_K(\iota(a))\bigr)=\bar\mu\bigl(q_\Gamma(g)^{-1}\bigr)=\mu(g).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/Avatars.lean#L161-L204)

```lean
/-- Existence theorem: for K totally complex, a continuous homomorphism θ from the finite ideles
to a group C with a T₁ topology, trivial on K^×, is μ∘Art for a continuous homomorphism μ: Γ
→ C. -/
lemma exists_comp_artinMap [IsTotallyComplex K] [T1Space C] (θ : _ →* C) (h : Continuous θ) (h' :
  ∀ x, θ (principalIdele x) = 1) : ∃ μ : Γ →* C, Continuous μ ∧ ∀ x (g : Γ), artinMap Γ x = g →
  μ g = θ x := by
  have s := artinMap_surjective Γ
  refine (((artinMap Γ).liftOfSurjective s).symm.surjective ⟨θ, fun a ha ↦ by_contra ((ker_mk' θ.ker
    ▸ exists_apply_ne_zero_of_notMem_ker _ a) ⟨h.1 {1}ᶜ (by simp)⟩ · |>.elim fun ψ H ↦
    H.2 ?_)⟩).rec ?_
  rintro μ ⟨⟩
  use μ.comp (mk' _), ((((artinMap Γ).isOpenMap_of_sigmaCompact s continuous_artinMap).isQuotientMap
    continuous_artinMap s).continuous_iff.2 h).comp continuous_mk, by aesop
  obtain ⟨h, _, hr⟩ := (H.1 _ <| h' ·), NeZero.mk (finiteIndex_idele_subgroup_of_isOpen (ker ψ) out
    (by tauto)).1, by simpa using (ker ψ).pow_index_mem
  generalize (ker ψ).index = n at *
  clear! θ s
  induction' e : @index Γ _ (cycCharMod Ω n).ker using Nat.strongRec with _ ih generalizing Γ K
  obtain ⟨E | ⟨g, χ, f⟩, _, t⟩ := (@forall_or_exists_not Γ _).imp_right
    (·.imp (exists_apply_ne_zero_of_notMem_ker (cycCharMod Ω n) · inferInstance)),
    exists_sup_idelesUnitOff_eq_top ((finite_natCast_mem n).union
    (eventually_unramified (toHom ψ) out))
  exact sup_le (c := ker ψ) (by aesop_cat) (fun _ d ↦ mem_of_locIdele_mem (H :=
    ker ψ) ⟨ψ.2.1.1 {0}ᶜ ⟨⟩⟩ fun v ↦ by_cases (mem_iInf.1 d.1 ⟨_, ·⟩ |>.choose_spec ▸ by simp [hr])
    (by_contra (t.2.1.mt ‹_› ∘ .inr) _ <| mem_idelesUnitOff.1 d.2 v ·))
    ((exists_kummer_chars E).choose_spec.2 t.1 (by tauto) (by tauto) a (by aesop))
  let U := ker χ
  obtain ⟨_, _, x, y, p, ⟨⟩⟩ := isTotallyComplex_of_algebra K (fixedFieldOf U),
    U.quotient_finite_of_isOpen out, (char_artinMap_eq_one_iff χ a).1 (by aesop)
  let ρ := comap ⟨_, (continuous_adeleNorm K (fixedFieldOf U)).units_map _⟩ ψ
  simpa [ψ.2.2, h] using! ((ker ρ).comap_map_eq_self (ih _ (e ▸ relIndex_mul_index (K := U) f.1 ▸
    lt_mul_of_one_lt_right card_pos (one_lt_index_of_ne_top (f.2 <| ·.ge ⟨⟩))) U · · ρ (by simp [ρ,
    QZChar.comap, map_adeleNorm_principalIdele, h]) (by tauto) rfl)).le (mem_comap.2
    ((artinMap U y).out_eq ▸ ((((ker ρ).map _).comap (mk' _)).mem_map_iff_mem U.subtype_injective).1
    (closure_minimal ((Normal.quotient_commutative_iff_commutator_le.1
    (((expUnit.comp (kerLift _)).rangeRestrict.comp
    (map _ _ (.id _) (commutator_le_left U ⊤))).isMulCommutative_of_isCyclic_of_ker_le_center
    (Quot.ind fun _ h ↦ (Subgroup.upperCentralSeriesStep_eq_comap_center _).le fun _ ↦
    commutator_mem_commutator (expUnit_eq_one_iff.1 congr($h)) ⟨⟩))).trans (commutator_le.2 fun k h
    g _ ↦ let := ((MulSemiringAction.toAlgHom K Ω g⁻¹).restrictNormal (fixedFieldOf U)).toAlgebra
    (artinMap_surjective U ⟦⟨k, h⟩⟧).elim fun y hy ↦ by exact ⟨_ / MulAut.conjNormal g ⟨k, h⟩,
      ⟨_, (toHom ρ).div_mem_ker_iff.2 congr(ψ.1 $(by bound)),
      (map_div ..).trans (congrArg₂ _ hy (artinMap_adeleNorm hy _ (AlgHom.restrictNormal_commutes _
      _ · |>.symm) (by simp [U.smul_def, mul_smul])))⟩, by simp [div_eq_mul_inv]; group⟩))
    (isClosed_of_isOpen _ (.trans ((artinMap U).isOpenMap_of_sigmaCompact
    (artinMap_surjective U) continuous_artinMap _ out) out)) ((eq_one_iff _).1 ((artinMap_adeleNorm
    (artinMap U y).out_eq.symm).symm.trans (by simp_all [artinMap_principalIdele]))))))
```
