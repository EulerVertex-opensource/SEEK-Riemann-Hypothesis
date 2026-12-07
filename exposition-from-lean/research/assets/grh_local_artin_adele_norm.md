---
type: lemma
title: "Compatibility of local Artin symbols with the adelic norm and a character criterion for local norms"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_functoriality, lib_local_reciprocity_law, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [grh_embedded_number_field, grh_is_pro_galois, grh_local_artin, grh_pair_map_h2, grh_is_padic_at, grh_is_local_galois, grh_class_of_inv, grh_cyclic_class, grh_af]
tags: [lean, lean-source-deps, grh-lean, native, bridge]
formal:
  system: lean4
  decl: "IsPlaceOver.localArtin_adeleNorm"
  module: "Lib.ClassField.Local.ArtinMapAtPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Local/ArtinMapAtPlace.lean"
  lines: "76-120"
  statement_hash: "9304e298ca44"
  proof_hash: "e7bcc6862445"
---

## Statement

Fix the algebraic closure $`\Omega=\overline{\mathbb Q}`$. Let $`\Gamma`$ be a group with a topology, let $`K`$ be a number field, and let $`w`$ be a finite place of $`K`$. Give $`K`$ an embedding $`\iota_K:K\hookrightarrow\Omega`$ and give $`\Gamma`$ an action on $`\Omega`$ by ring automorphisms such that $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus the action realizes $`\Gamma`$ as the Galois group of $`\Omega/K`$, the group topology is compact and totally disconnected, and every element of $`\Omega`$ has an open stabilizer. Let $`A`$ be a valuation subring of $`\Omega`$ lying over $`w`$. In the multiplicative valuation convention, this means that $`v_A(\iota_K(t))<1`$ if and only if $`t\in w`$ for every $`t\in\mathcal O_K`$.

Let $`\Gamma'`$ be a group with a topology, and let $`k`$ be a number field with a chosen embedding $`\iota_k:k\hookrightarrow\Omega`$. Give $`\Gamma'`$ an action on $`\Omega`$ such that $`\Gamma'`$ is a profinite Galois group of $`\Omega/k`$, and give $`K`$ a $`k`$-algebra structure with structure map $`\lambda:k\to K`$. Let $`\psi:\Gamma\to\Gamma'`$ be a group homomorphism and $`j:\Omega\to\Omega`$ a unital ring homomorphism. Assume that for every $`g\in\Gamma`$ and $`z\in\Omega`$, and for every $`t\in k`$, respectively,
```math
j(\psi(g)\cdot z)=g\cdot j(z),\qquad j(\iota_k(t))=\iota_K(\lambda(t)).
```

Put $`u=w|_k`$, the finite place of $`k`$ below $`w`$ under $`\lambda`$, $`A'=j^{-1}(A)`$, $`D=\mathrm{Stab}_\Gamma(A)`$, and $`D'=\mathrm{Stab}_{\Gamma'}(A')`$; these are the decomposition groups $`D_A`$ and $`D_{A'}`$. Write $`[g]_D`$ and $`[g']_{D'}`$ for the classes in the respective topological abelianizations $`D^{\mathrm{ab}}`$ and $`(D')^{\mathrm{ab}}`$, formed by quotienting by the closure of the commutator subgroup. Equivariance gives $`\psi(g)\in D'`$ for $`g\in D`$. Write $`\mathrm{Art}_{K_w,A}:K_w^\times\to D^{\mathrm{ab}}`$ and $`\mathrm{Art}_{k_u,A'}:k_u^\times\to (D')^{\mathrm{ab}}`$ for the chosen [local Artin homomorphisms](../definitions/grh_local_artin.md) for $`(\Gamma,A,w)`$ and $`(\Gamma',A',u)`$. Let $`\mathrm{N}_{K_w/k_u}:K_w^\times\to k_u^\times`$ be the local norm, the $`u`$-component of the finite adelic norm of the idele with component $`y`$ at $`w`$ and component $`1`$ elsewhere.

For every $`y\in K_w^\times`$ and $`g\in D`$,
```math
\mathrm{Art}_{K_w,A}(y)=[g]_D\quad\Longrightarrow\quad \mathrm{Art}_{k_u,A'}(\mathrm{N}_{K_w/k_u}(y))=[\psi(g)]_{D'}.
```
Moreover, for every continuous character $`\chi:D'\to\mathbb Q/\mathbb Z`$ with discrete target and every $`x\in k_u^\times`$, assume that for every $`g'\in D'`$,
```math
\chi(g')=0\quad\Longleftrightarrow\quad \exists g\in D\;\;\psi(g)=g'.
```
If $`\chi^{\mathrm{ab}}(\mathrm{Art}_{k_u,A'}(x))=0`$, where $`\chi^{\mathrm{ab}}`$ is the character induced on $`(D')^{\mathrm{ab}}`$, then there exists $`y\in K_w^\times`$ with $`\mathrm{N}_{K_w/k_u}(y)=x`$. The additive zero in the condition on $`\chi^{\mathrm{ab}}`$ is the identity of $`\mathbb Q/\mathbb Z`$ written multiplicatively.

## Proof

By [Functoriality of the local reciprocity map](../library/serre_local_fields/assets/lib_local_reciprocity_functoriality.md), items 1 and 2, and the [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), once the data are put in standard form.

The ring homomorphism $`j`$ is an injective endomorphism of the algebraic extension $`\Omega/\mathbb Q`$, hence an automorphism, and the first hypothesis says $`\psi(g)=j^{-1}gj`$ as automorphisms of $`\Omega`$. The action maps identify $`\Gamma`$ with $`\mathrm{Gal}(\Omega/\iota_K(K))`$ and $`\Gamma'`$ with $`\mathrm{Gal}(\Omega/\iota_k(k))`$ as topological groups: each is a continuous injective homomorphism from a compact group to a Hausdorff group, and is onto because its image is closed with fixed field $`\iota_K(K)`$ (respectively $`\iota_k(k)`$). Conjugation by $`j`$ therefore identifies $`\Gamma'`$ with $`\Gamma''=\mathrm{Gal}(\Omega/\iota_K\lambda(k))`$, carries $`\psi(g)`$ to $`g`$, $`A'`$ to $`A`$, and $`D'`$ to $`D''=\mathrm{Stab}_{\Gamma''}(A)`$.

Moreover, $`A'=j^{-1}(A)`$ lies over $`u=w|_k`$ for $`\iota_k`$, and $`A`$ lies over $`u`$ for $`\iota_K\lambda`$: for $`t\in\mathcal O_k`$, we have $`v_{A'}(\iota_k(t))<1\iff v_A(j(\iota_k(t)))<1\iff v_A(\iota_K\lambda(t))<1\iff \lambda(t)\in w\iff t\in u`$. Put $`C=\overline{\mathbb Q}_\ell`$, where $`\ell`$ is the residue characteristic of $`w`$. By item 1 of [Decomposition and inertia groups of a place of an algebraic closure](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md), choose $`\tau:\Omega\hookrightarrow C`$ inducing $`A`$ over $`w`$. The closure of $`\tau\iota_K(K)`$ in $`C`$ realizes $`K_w`$. The embedding $`\tau' = \tau\circ j`$ induces $`A'`$ and satisfies $`\tau'\iota_k=\tau\iota_K\lambda`$, so the closure of this image of $`k`$ realizes $`k_u`$ inside $`K_w`$. The same item identifies $`D`$ with $`G_{K_w}=\mathrm{Gal}(C/K_w)`$ via $`\tau`$, and both $`D'`$ and $`D''`$ with $`G_{k_u}=\mathrm{Gal}(C/k_u)`$ via $`\tau'`$ and $`\tau`$, respectively.

If $`\rho\in G_{k_u}`$ corresponds to $`g'\in D'`$ via $`\tau'`$, then for every $`z\in\Omega`$,
```math
\rho\bigl(\tau(j(z))\bigr)=\tau\bigl(j(g'\cdot z)\bigr).
```
Since $`j`$ is onto, the equivariance characterization in item 1 identifies the same $`\rho`$ with $`jg'j^{-1}\in D''`$ via $`\tau`$. By the comparison in the definition of the [local Artin maps](../definitions/grh_local_artin.md), the two chosen symbols over $`u`$ correspond to inverse standard reciprocity for the same embedded $`k_u`$. Equivalently, item 2 of [Functoriality of the local reciprocity map](../library/serre_local_fields/assets/lib_local_reciprocity_functoriality.md) applies with the identity on the common separable closure $`C`$ and with the same normalization on both sides. Inversion then gives the transport of the chosen symbols by conjugation by $`j`$.

For $`g\in D`$, the corresponding element of $`G_{K_w}\subseteq G_{k_u}`$ acts on $`\tau'(\Omega)`$ by $`\tau'(z)\mapsto\tau'(\psi(g)\cdot z)`$, by the equivariance hypothesis. Thus $`\psi`$ on decomposition groups is the inclusion of the local Galois groups under these identifications. The same comparison with standard reciprocity identifies $`\mathrm{Art}_{K_w,A}`$ and $`\mathrm{Art}_{k_u,A'}`$ with $`\mathrm{Art}_{K_w}^{-1}`$ and $`\mathrm{Art}_{k_u}^{-1}`$, respectively, where the superscript denotes pointwise inversion.

Let $`\mathbb A_f(E)`$ denote the ring of finite adeles of a number field $`E`$. Evaluating the adelic norm at $`u`$ computes the determinant of multiplication by the idele on $`B=\mathbb A_f(K)\otimes_{\mathbb A_f(k)} k_u`$. Indeed, evaluation is the scalar extension of the determinant along the projection $`\mathbb A_f(k)\to k_u`$. The idempotent supported at $`u`$ realizes this scalar extension as the direct factor of $`\mathbb A_f(K)`$ supported on the places above $`u`$. Evaluation at $`w`$ gives a surjection $`B\to K_w`$, since a tuple supported at $`w`$ can have any $`w`$-component. Multiplication by the idele is the identity on its kernel, since the idele has component $`1`$ away from $`w`$, and multiplies by $`y`$ on the quotient $`K_w`$. The determinant is therefore $`\mathrm{N}_{K_w/k_u}(y)`$, the field norm.

First assertion. If $`\mathrm{Art}_{K_w,A}(y)=[g]_D`$, then $`\mathrm{Art}_{K_w}(y)`$ is the class of $`g^{-1}`$ in $`G_{K_w}^{\mathrm{ab}}`$. Item 1 of the functoriality, with $`L=K_w`$ over $`k_u`$, gives $`\mathrm{Art}_{k_u}(\mathrm{N}_{K_w/k_u}(y))=\mathrm{Art}_{K_w}(y)|_{k_u^{\mathrm{ab}}}`$. Restriction from $`K_w^{\mathrm{ab}}`$ to $`k_u^{\mathrm{ab}}`$ is the map $`G_{K_w}^{\mathrm{ab}}\to G_{k_u}^{\mathrm{ab}}`$ induced by the inclusion, that is, by $`\psi`$. Hence $`\mathrm{Art}_{k_u}(\mathrm{N}_{K_w/k_u}(y))=[\psi(g)^{-1}]_{D'}`$, and inverting gives $`\mathrm{Art}_{k_u,A'}(\mathrm{N}_{K_w/k_u}(y))=[\psi(g)]_{D'}`$.

Second assertion. The hypothesis says $`\ker\chi=\psi(D)=G_{K_w}`$. As $`\chi`$ is continuous with discrete target, this kernel is an open normal subgroup with $`D'/\ker\chi`$ embedded in $`\mathbb Q/\mathbb Z`$. So $`K_w/k_u`$ is a finite abelian extension, contained in $`k_u^{\mathrm{ab}}`$. Write $`\mathrm{Art}_{k_u}(x)^{-1}=\mathrm{Art}_{k_u,A'}(x)=[h]_{D'}`$. Then $`\chi^{\mathrm{ab}}(\mathrm{Art}_{k_u,A'}(x))=\chi(h)=0`$ gives $`h\in G_{K_w}`$, so $`\mathrm{Art}_{k_u}(x)`$ acts trivially on $`K_w`$. Its restriction to $`K_w`$ is the norm residue symbol $`(x,K_w/k_u)`$; the choice of normalization does not affect the kernel. By the [local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md) that kernel is $`\mathrm{N}_{K_w/k_u}(K_w^\times)`$, so $`x=\mathrm{N}_{K_w/k_u}(y)`$ for some $`y\in K_w^\times`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Local/ArtinMapAtPlace.lean#L76-L120)

```lean
/-- Let A lie over w in K, j: Ω → Ω extend k → K. If jg = g'j and Art_w y = g', the local norm of y
has symbol g. If ker χ consists of the g admitting such g', χ(Art x) = 0 makes x a local norm from
K_w.

Known result: Local class field theory: invariant of the Brauer group, Artin map, norms, tame
symbol. -/
lemma localArtin_adeleNorm {Γ' k : Type} [Group Γ'] [TopologicalSpace Γ'] [Field k]
  [EmbeddedNumberField k] [MulSemiringAction Γ' Ω] [IsProGalois Γ' k Ω] [Algebra k K] (ψ : Γ →* Γ')
  (j : Ω →+* Ω := 1) (hψ : ∀ g x, j (ψ g • x) = g • j x := by tauto) (hj : ∀ x, j (algebraMap k Ω
  x) = algebraMap K Ω (algebraMap k K x) := by simp) : (∀ {y} {g : decompGroup Γ A}, localArtin Γ A
  w y = g → localArtin Γ' (A.comap j) _ (localNorm k w y) = (⟨_, decompGroup.map hψ g.2⟩ :
  decompGroup ..)) ∧ ∀ {χ x}, (∀ g' : decompGroup Γ' (A.comap j), χ.1 g' = 0 ↔ ∃ g : decompGroup Γ
  A, ψ g = g') → abelianLift χ (localArtin Γ' _ _ x) = 1 → ∃ y, localNorm k w y = x := by
  set u := w.below k
  algebraize [locMap _ (refl u), evalAt u, (locMap _ rfl).comp (evalAt u)]
  let π := (⟨evalAt w, by aesop⟩ : _ →ₐ[𝔸f k] _).toLinearMap.liftBaseChange (LocField u)
  let ε := π.quotKerEquivOfSurjective (⟨1 ⊗ₜ singleAdele w ·, by aesop⟩)
  have N {y} : localNorm k w y = y.map (Algebra.norm (LocField u)) :=
    let M := (mulLeft (𝔸f k) (locIdele w y).1).baseChange (LocField u)
    have : ∀ x ∈ π.ker, M x = x := (TensorProduct.mk_surjective _ _ _
      (⟨singleAdele u ·, dite_eq_left
      rfl⟩)).forall.2 fun z h ↦ congr(1 ⊗ₜ $(ext_iff.2 ((and_forall_ne w).1 (by aesop))))
    ext ((det_baseChange _).symm.trans ((det_conj _ ε.symm).subst (by
    erw [M.det_eq_det_mul_det π.ker (by aesop_cat), (by bound : M.restrict _ = 1)]
    simp; congr with
    exact ε.eq_symm_apply.2 (by aesop : π (1 ⊗ₜ _) = _ * π (1 ⊗ₜ _)))))
  obtain ⟨_, _, _, a, i, ⟨F⟩⟩ := Finite.equiv ε, h.exists_isCompletionEmb Γ
  algebraize [a.2.comp (locMap _ (refl u))]
  obtain ⟨_, ⟨f⟩⟩ := F.2.1, nonempty_isCompletionEmb_of_isPadicAt Γ' (v :=
    u) (i.comp j) ⟨F.continuous.comp (by fun_prop), congr(($F.valRingBelow_eq).comap _).trans
    (by ext; apply v_locMap_le_one), congr(($F.comap_eq).comap j),
    by simp_all [F.map_algebraMap, ← locMap_algebraMap]; tauto⟩
  obtain ⟨_, ⟨φ, hφ⟩, E, -⟩ := f.2.1, exists_galois_restrict _ (G :=
    f.2.1) (decompGroup Γ A) (.id _) fun g _ ↦ smul_algebraMap g (_ : LocField w),
    isLocalArtin_localArtin (by simp [hj ·, ← h _, u, val_comap_lt_one]) f
  have o := Fact.mk (φ.coe_range ▸ (isOpenEmbedding_galois_restrict _ hφ).2)
  have := of_fixingSubgroup_eq (isClosedEmbedding_galois_restrict _ hφ).2.1.symm
  simp_rw [fun g : decompGroup Γ A ↦ show ψ g = φ g from (IsGaloisGroup.faithful k).1 fun _ ↦
    j.injective (i.injective (by erw [hψ, F.equivariant, f.equivariant, ← hφ]; rfl))]
  use fun hy ↦ abelianization_ext fun χ ↦ f.isClassOfInv_classOfInv.1 ?_, fun h hx ↦
    ((cyclicClass_eq_zero_iff_norm (J := (ext (by simpa using! h) : QZChar.ker _ =
    φ.range) ▸ this) _).1 (neg_eq_zero.1 (E .. ▸ hx ▸ map_zero _))).imp fun _ ↦ N.trans
  obtain ⟨⟨_, ⟨⟨_, _, ⟨⟨b, q, _⟩⟩⟩⟩⟩, P⟩ := f.of_finite ⟨_, o.1⟩ _,
    (f.isUniformiser_iff.2 (v_uniformizer _)).ordRat_eq_one f.2
  choose r s using f.exists_resH2_classOfInv_eq ⟨_, o.1⟩
  erw [N, E, DiscreteModule.cyclicClass_corestrictH0 _ χ _ (corestrictH0_ofBase_eq_norm ..) _ (s _),
    ← map_nsmul, ← map_neg, f.isClassOfInv_classOfInv.1.eq_iff,
    ← F.isClassOfInv_classOfInv.1.eq_iff, map_neg, ← (b ▸ f.pairMapH2_classOfInv φ (.id _) rfl hφ
    ⟨P, by simp [*]⟩ q :), (Quot.ind (by bound) : ∀ x y, (unitsModule _).resH2 _ x = y →
    pairMapH2 φ _ _ x = pairMapH2 ⟨φ.rangeRestrict, φ.2.subtype_mk _⟩ .id _ y) _ _ (s _),
    ← (h.isLocalArtin_localArtin F).1 (comap φ _), hy]; bound
```
