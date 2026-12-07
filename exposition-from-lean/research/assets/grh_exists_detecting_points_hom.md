---
type: lemma
title: "Finite detecting points for locally constant Galois homomorphisms"
status: draft
source:
  kind: note
depends_on: [grh_exists_idele_class_group_hom, grh_artin_map_surjective_2, grh_sup_le_ker_abelian_lift_artin_map, lib_infinite_galois_theory]
uses_definitions: [grh_artin_map_2, grh_is_pro_galois, grh_place_over]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_detecting_points_hom"
  module: "Lib.ClassField.Global.Avatars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/Avatars.lean"
  lines: "213-235"
  statement_hash: "9fd8de26d624"
  proof_hash: "7e3842732546"
---

## Statement

Let $`K`$ be a totally complex number field with a specified embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`\Gamma`$ be a topological group acting on $`\Omega`$ such that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. This means that $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, and $`\Gamma`$ is compact and totally disconnected with open stabilizers of elements of $`\Omega`$.

Let $`S`$ be any set of finite places of $`K`$ and let $`m\in\mathbb N`$. Write $`J=\mathbb A_{K,f}^{\times}`$ for the group of finite ideles and let $`D=\mathbb A_{K,f}^{\times m,S}`$ be the subgroup of ideles that are $`m`$th powers at $`S`$:

```math
D=\{a\in J : a_v\in (K_v^{\times})^m\text{ for every }v\in S\}.
```

Assume that the index $`N=[J:D]`$ is nonzero, where an infinite index is taken to be $`0`$; so $`D`$ has finite index in $`J`$. For each finite place $`v`$, let $`I_{A_v}`$ denote the inertia subgroup of $`\Gamma`$ at the [chosen valuation subring](../definitions/grh_place_over.md) $`A_v`$ of $`\Omega`$ above $`v`$. There exist a finite index set $`T`$, points $`p_i\in\Gamma`$, and natural numbers $`n_i\ge 2`$ for $`i\in T`$, such that

```math
\prod_{i\in T} n_i\mid h_K N,
```

where $`h_K`$ is the class number of $`K`$, and the following holds. For every abelian group $`B`$ written additively and every locally constant map $`x\colon\Gamma\to B`$ with $`x(gh)=x(g)+x(h)`$ for all $`g,h\in\Gamma`$, assume $`m x(g)=0`$ for all $`g\in\Gamma`$ and $`x(g)=0`$ for every $`v\notin S`$ and every $`g\in I_{A_v}`$. Then $`n_i x(p_i)=0`$ for every $`i\in T`$, and if $`x(p_i)=0`$ for every $`i\in T`$, then $`x`$ is identically zero. Here $`m=0`$ is allowed, in which case the local zeroth powers are all $`1`$ and the condition $`m x=0`$ is automatic. The index set $`T`$ may be empty, with empty product $`1`$.

## Proof

Let $`P\subseteq J`$ be the subgroup of principal finite ideles, let $`U=(\mathbb A_{K,f}^{\mathrm{int},S})^\times`$ be the subgroup of ideles with unit components outside $`S`$, and let $`U_0=(\mathbb A_{K,f}^{\mathrm{int},\varnothing})^\times`$. All subgroups of $`J`$ are normal because $`J`$ is abelian. Put $`H_0=P(D\cap U)`$ and $`V=PU`$. The [homomorphism from the finite ideles to the ideal class group](grh_exists_idele_class_group_hom.md) has kernel $`PU_0`$. Thus $`[J:PU_0]`$ is the order of its image in the ideal class group and divides $`h_K`$. Since $`U_0\subseteq U`$, the quotient $`J/V`$ is an image of $`J/(PU_0)`$, and consequently $`[J:V]\mid h_K`$.

The map $`U/(U\cap D)\to J/D`$ induced by inclusion is injective, so $`[U:U\cap D]\mid N`$. The map $`U\to V/H_0`$ is surjective because every element of $`V`$ is a product of an element of $`P\subseteq H_0`$ and an element of $`U`$. Its kernel contains $`U\cap D`$, so $`[V:H_0]\mid [U:U\cap D]`$. Multiplying the two index bounds gives

```math
[J:H_0]=[J:V][V:H_0]\mid h_K N.
```

Let $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$ be the topological abelianization and let $`\mathrm{Art}\colon J\to\Gamma^{\mathrm{ab}}`$ be the [global Artin map](../definitions/grh_artin_map_2.md). Set $`H=\mathrm{Art}(H_0)`$ and $`F=\Gamma^{\mathrm{ab}}/H`$. We first identify $`\Gamma`$ with $`\mathrm{Gal}(\Omega/K)`$ via its action. Since the fixed field of $`\Gamma`$ is $`K`$, the action induces a group homomorphism $`\varphi\colon\Gamma\to\mathrm{Gal}(\Omega/K)`$, which is injective by faithfulness. Equip $`\mathrm{Gal}(\Omega/K)`$ with the Krull topology; by the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), $`\mathrm{Gal}(\Omega/K)`$ is compact and Hausdorff with a basis of open sets given by cosets of $`\mathrm{Gal}(\Omega/M)`$ for finite subextensions $`M/K`$ of $`\Omega`$. Each such $`M`$ is generated over $`K`$ by finitely many elements of $`\Omega`$, so $`\varphi^{-1}(\mathrm{Gal}(\Omega/M))`$ is a finite intersection of open stabilizers and hence open in $`\Gamma`$; since $`\varphi`$ is a homomorphism between topological groups, $`\varphi`$ is continuous. Because $`\Gamma`$ is compact and $`\mathrm{Gal}(\Omega/K)`$ is Hausdorff, the image $`\varphi(\Gamma)`$ is compact and therefore closed in $`\mathrm{Gal}(\Omega/K)`$. Its fixed field in $`\Omega`$ is $`K`$, so the [fundamental theorem of infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) gives $`\varphi(\Gamma)=\mathrm{Gal}(\Omega/K)`$. Being a continuous bijection from a compact space to a Hausdorff space, $`\varphi`$ is a topological group isomorphism, so $`\Gamma`$ acts on $`\Omega`$ as $`\mathrm{Gal}(\Omega/K)`$. By [surjectivity of the global Artin map](grh_artin_map_surjective_2.md), $`\mathrm{Art}`$ induces a surjection $`J/H_0\to F`$. Hence $`F`$ is a finite abelian group and $`|F|\mid h_K N`$. Let $`\pi\colon\Gamma\to F`$ be the composition of the two quotient maps. The structure theorem for finite abelian groups gives an isomorphism from $`F`$ to $`\prod_{i\in T}\mathbb Z/n_i\mathbb Z`$ for a finite set $`T`$ and integers $`n_i\ge 2`$. Comparing orders gives $`|F|=\prod_{i\in T}n_i`$. For each $`i`$, choose $`p_i\in\Gamma`$ mapping to the element of $`F`$ whose coordinates under this isomorphism are $`1`$ at $`i`$ and $`0`$ elsewhere. These choices depend only on the quotient and its decomposition.

Now take $`B`$ and $`x`$ as in the statement. For each homomorphism $`f\colon B\to\mathbb Q/\mathbb Z`$, the composite $`\chi=f\circ x`$ is a continuous character into the discrete group $`\mathbb Q/\mathbb Z`$ because it is locally constant. It induces a homomorphism $`\chi^{\mathrm{ab}}`$ on $`\Gamma^{\mathrm{ab}}`$. The hypotheses of [the bound on the kernel of an Artin character on principal ideles and prescribed local powers](grh_sup_le_ker_abelian_lift_artin_map.md) hold for $`\chi`$. The condition on complex conjugations is vacuous, since $`\Gamma`$ contains no complex conjugation when $`K`$ is totally complex. The identity $`m\chi(g)=f(m x(g))=0`$ holds on all of $`\Gamma`$, hence on every decomposition group above $`S`$. The character also vanishes on each $`I_{A_v}`$ for $`v\notin S`$ by the corresponding hypothesis on $`x`$. The kernel inclusion from that lemma says that $`\chi^{\mathrm{ab}}`$ vanishes on $`\mathrm{Art}(H_0)=H`$. It therefore factors through $`F`$.

For every $`g\in\ker\pi`$, it follows that $`f(x(g))=0`$ for every homomorphism $`f\colon B\to\mathbb Q/\mathbb Z`$. Since homomorphisms to $`\mathbb Q/\mathbb Z`$ separate points, $`x(g)=0`$. Thus $`x`$ factors as $`\bar x\circ\pi`$ for a homomorphism $`\bar x\colon F\to B`$. Since $`\pi(p_i)`$ has order $`n_i`$, we obtain $`n_i x(p_i)=0`$ for each $`i`$. The elements $`\pi(p_i)`$ generate $`F`$ because their coordinates generate the cyclic factors. If all $`x(p_i)`$ vanish, then $`\bar x`$ vanishes on these generators and hence on all of $`F`$, giving $`x=0`$. The same argument covers the empty product, when $`F`$ is trivial.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/Avatars.lean#L213-L235)

```lean
/-- Let K be totally complex and let the ideles that are m-th powers at all places of S have
finite index I. Then some finitely many p_i in Γ and n_i ≥ 2 with ∏n_i ∣ h_K·I detect each
locally constant homomorphism x killed by m and unramified outside S: n_i x(p_i) = 0, and x
= 0 if all x(p_i) = 0. -/
lemma exists_detecting_points_hom m (h : (idelesPowAt S m).index ≠ 0) : ∃ (ι : Type) (_ :
  Fintype ι) (p n : ι → _), (∀ i, 2 ≤ n i) ∧ ∏ i, n i ∣ classNumber K * (idelesPowAt S m).index ∧
  ∀ {B} [AddCommGroup B] {x : Γ → B}, IsLocallyConstant x → (∀ g h, x (g * h) = x g + x h) →
  m • x = 0 → (∀ v ∉ S, ∀ g ∈ inertiaGroup Γ (placeOver v), x g = 0) → (∀ i, n i • x (p i) = 0) ∧
  ((∀ i, x (p i) = 0) → x = 0) := by
  have d : ((principalIdele.range ⊔ idelesPowAt S m ⊓ idelesUnitOff S).map (artinMap Γ)).index ∣
    classNumber K * (idelesPowAt S m).index := by grw [index_map_dvd, ← relIndex_mul_index,
    relIndex_sup_left, mul_comm, index_dvd_of_le (exists_idele_classGroup_hom.choose_spec.trans_le
    (sup_le_sup _ (idelesUnitOff_mono _))), relIndex_dvd_of_le_left _ le_sup_right, index_ker,
    inf_relIndex_right, relIndex_dvd_index_of_normal,
    card_subgroup_dvd_card] <;> simp [artinMap_surjective, classNumber]
  let ⟨ι, F, n, hn, ⟨ε⟩⟩ := @CommGroup.equiv_prod_multiplicative_zmod_of_finite _ _
    (finite_of_card_ne_zero (ne_zero_of_dvd_ne_zero (by simpa [classNumber]) d))
  let p i := (ε.symm (mulSingle i (.ofAdd 1))).out.out
  use ι, F, p, n, hn, by simp_all [index, card_congr ε.1, card_pi, Multiplicative], fun q _ _ _ ↦
    have H (f : _ →+ _) := (ker_mk' _).trans_le (map_le_iff_le_comap.2
      (sup_le_ker_abelianLift_artinMap S m ⟨_, (q.comp f).continuous, by simp [*]⟩
      (·.false_of_isTotallyComplex.rec) (by simp_all [← map_nsmul, funext_iff]) (by grind)))
    ⟨fun g ↦ eq_zero_of_forall_hom_eq_zero ?_, fun h ↦ funext fun g ↦
      eq_zero_of_forall_hom_eq_zero ?_⟩
  simpa using! (@H · (p g ^ n g) (ε.injective (by simp [p, ← mulSingle_pow]; aesop)))
  simpa [h] using fun f ↦ (@H f (QuotientGroup.mk g / ∏ i, QuotientGroup.mk (p i) ^
    (ε g i).toAdd.valMinAbs) :) (ε.injective (by ext; simp [p, mulSingle, update]))
```
