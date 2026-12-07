---
type: lemma
title: "Artin reciprocity for a cyclic class vanishing on an open subgroup"
status: draft
source:
  kind: note
depends_on: [lib_brauer_reciprocity_cup_product, lib_local_reciprocity_cup_product_invariant, grh_abelian_lift_artin_map_eq_finprod, grh_decomp_group_spec, lib_decomposition_inertia_algebraic_closure, lib_unramified_character_local_reciprocity]
uses_definitions: [grh_is_complex_conj, grh_cyclic_class, grh_of_base, grh_artin_map_2, grh_artin_at, grh_is_pro_galois, grh_fin_place, grh_pair_map_h2, grh_frac_rep, grh_qz_carry]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "artin_reciprocity"
  module: "Lib.ClassField.Global.ArtinReciprocity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/ArtinReciprocity.lean"
  lines: "66-115"
  statement_hash: "4c61e52d7ed2"
  proof_hash: "b3a19a5cd3f1"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`\Gamma`$ be a compact, totally disconnected topological group acting on $`\Omega`$ by field automorphisms, with the action realizing $`\Gamma`$ as the Galois group of $`\Omega/K`$ and with open stabilizers of elements of $`\Omega`$; that is, $`\Gamma`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$.

Let $`\xi\colon\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous character, where $`\mathbb Q/\mathbb Z`$ is discrete, and let $`x\in K^\times`$. Write $`\delta\xi\cup x`$ for the [cyclic class](../definitions/grh_cyclic_class.md) in continuous $`H^2(\Gamma,\Omega^\times)`$, with $`\Omega^\times`$ discrete and carrying the given action. Its cocycle in multiplicative notation is $`(g,h)\mapsto x^{\lfloor\widetilde{\xi(g)}+\widetilde{\xi(h)}\rfloor}`$, where each tilde denotes the representative in $`[0,1)\cap\mathbb Q`$ and $`x`$ is viewed in $`\Omega^\times`$.

Let $`U\leq\Gamma`$ be open. Assume that $`U`$ contains every $`c\in\Gamma`$ for which there is an embedding $`j\colon\Omega\hookrightarrow\mathbb C`$ satisfying $`j(c\cdot z)=\overline{j(z)}`$ for every $`z\in\Omega`$. If $`\mathrm{res}^{\Gamma}_{U}(\delta\xi\cup x)=0`$, then

```math
\xi^{\mathrm{ab}}\bigl(\mathrm{Art}(x_f)\bigr)=0\quad\text{in }\mathbb Q/\mathbb Z.
```

Here $`x_f`$ is the diagonal finite idele of $`x`$, $`\mathrm{Art}`$ is the [global Artin map](../definitions/grh_artin_map_2.md) from the finite ideles to the topological abelianization of $`\Gamma`$, and $`\xi^{\mathrm{ab}}`$ is the induced character on that abelianization. The target of $`\xi^{\mathrm{ab}}`$ is $`\mathbb Q/\mathbb Z`$ written multiplicatively, so in that notation its identity is denoted by $`1`$.

## Proof

By [Reciprocity law for Brauer classes and the invariant of a cup product](../library/tate_global_class_field/assets/lib_brauer_reciprocity_cup_product.md), the local invariants of a global Brauer class sum to zero; we show that the archimedean invariants of $`c=\delta\xi\cup x`$ vanish and that its finite invariants are the local terms of $`\xi^{\mathrm{ab}}(\mathrm{Art}(x_f))`$, up to one sign common to all of them.

**Setting up.** Since $`\Gamma`$ is the Galois group of $`\Omega/K`$, we have $`H^2(\Gamma,\Omega^\times)=\mathrm{Br}(K)`$. For each place $`v`$ of $`K`$, choose a decomposition group $`D_v\le\Gamma`$ and a place-compatible embedding $`j_v\colon\Omega\hookrightarrow\overline{K_v}`$ as follows. For a finite place $`v`$, let $`A_v`$ be the chosen valuation subring of $`\Omega`$ over $`v`$ and $`D_v=D_{A_v}`$ its decomposition group; by item 1 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$, there is an embedding $`j_v\colon\Omega\hookrightarrow\overline{K_v}`$ extending $`K\hookrightarrow K_v`$ with $`j_v^{-1}(\mathcal O_{\overline{K_v}})=A_v`$, and $`j_v`$ identifies $`D_v`$ with $`G_{K_v}=\mathrm{Gal}(\overline{K_v}/K_v)`$ as topological groups via $`j_v(g\cdot z)=g\cdot j_v(z)`$ for all $`g\in D_v`$ and $`z\in\Omega`$. For an infinite place $`v`$, choose an embedding $`j_v\colon\Omega\hookrightarrow\mathbb C=\overline{K_v}`$ inducing $`v`$, and let $`D_v`$ be its stabilizer up to complex conjugation, identified with $`G_{K_v}=\mathrm{Gal}(\mathbb C/K_v)`$ so that $`j_v(g\cdot z)=g\cdot j_v(z)`$. Let $`\Phi_v\colon H^2(D_v,\Omega^\times)\to H^2(G_{K_v},\overline{K_v}^\times)=\mathrm{Br}(K_v)`$ be the [cohomology map induced by the compatible pair](../definitions/grh_pair_map_h2.md) consisting of the inverse of the identification $`D_v\xrightarrow{\sim} G_{K_v}`$ and the equivariant homomorphism $`\Omega^\times\to\overline{K_v}^\times`$ induced by $`j_v`$. The localization $`\mathrm{Br}(K)\to\mathrm{Br}(K_v)`$ is the composite $`\Phi_v\circ\mathrm{res}^\Gamma_{D_v}`$; write $`c_v=\Phi_v(\mathrm{res}^\Gamma_{D_v}(c))`$ for the image of $`c`$. Restricting the cocycle of $`c`$ to $`D_v\times D_v`$ gives $`\mathrm{res}^\Gamma_{D_v}(c)=\delta(\xi|_{D_v})\cup x`$ in $`H^2(D_v,\Omega^\times)`$, and pushing this cocycle forward along $`\Phi_v`$ applies $`j_v`$ to its values, giving the same carry formula with base $`j_v(x)\in K_v^\times`$, the image of $`x`$ in $`K_v`$; thus $`c_v=\delta(\xi|_{D_v})\cup j_v(x)`$ in $`\mathrm{Br}(K_v)`$, where $`\xi|_{D_v}`$ is viewed on $`G_{K_v}`$ via $`D_v\cong G_{K_v}`$. By part 1 of [Reciprocity law for Brauer classes and the invariant of a cup product](../library/tate_global_class_field/assets/lib_brauer_reciprocity_cup_product.md), $`c_v=0`$ for almost all $`v`$ and

```math
\sum_v\mathrm{inv}_v(c_v)=0.
```

**Infinite places.** At a complex place $`\mathrm{inv}_v=0`$. At a real place $`v`$, the chosen embedding $`j_v\colon\Omega\hookrightarrow\mathbb C`$ inducing $`v`$ has decomposition group $`D_v=\{1,c_{j_v}\}`$, where $`c_{j_v}`$ satisfies $`j_v(c_{j_v}\cdot z)=\overline{j_v(z)}`$ for every $`z\in\Omega`$, and $`c_{j_v}\in U`$ by hypothesis. So $`D_v\le U`$, whence $`\mathrm{res}^\Gamma_{D_v}(c)`$ is the restriction to $`D_v`$ of $`\mathrm{res}^\Gamma_U(c)=0`$, and therefore $`c_v=\Phi_v(\mathrm{res}^\Gamma_{D_v}(c))=0`$. Hence $`\mathrm{inv}_v(c_v)=0`$ for every infinite place.

**Finite places.** Let $`v`$ be finite and put $`F_v=\Omega^{D_v}`$. By [Decomposition group of a place](grh_decomp_group_spec.md) over $`v`$ and item 2 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$, $`D_v=\mathrm{Gal}(\Omega/F_v)`$ is a local Galois group at $`A_v`$, the ring $`A_v\cap F_v`$ is a discrete valuation ring with residue field of cardinality $`q_v`$, every uniformizer $`\pi\in K^\times`$ at $`v`$ remains a uniformizer of $`A_v\cap F_v`$, and $`A_v`$ is the unique valuation ring of $`\Omega`$ lying over $`A_v\cap F_v`$. Equivariance gives $`j_v(F_v)\subseteq\overline{K_v}^{G_{K_v}}=K_v`$. Fix a uniformizer $`\pi\in K^\times`$ at $`v`$. Let $`\mathrm{ord}_v\colon\overline{K_v}^\times\to\mathbb Q`$ be the unique $`\mathbb Q`$-valued extension of the normalized additive valuation on $`K_v^\times`$ (taking value $`1`$ on uniformizers of $`K_v`$), and define $`\nu(z)=\mathrm{ord}_v(j_v(z))\in\mathbb Q`$ for $`z\in\Omega^\times`$. Since $`A_v=j_v^{-1}(\mathcal O_{\overline{K_v}})`$, every element $`u\in(A_v\cap F_v)^\times`$ maps to a unit $`j_v(u)\in\mathcal O_{K_v}^\times`$. Because $`\pi`$ is a common uniformizer of $`K_v`$ and $`A_v\cap F_v`$, every uniformizer $`t`$ of $`A_v\cap F_v`$ has the form $`t=\pi u`$ with $`u\in(A_v\cap F_v)^\times`$, so $`\nu(t)=\mathrm{ord}_v(j_v(t))=1`$. Therefore, for every uniformizer $`t`$ of $`A_v\cap F_v`$, every $`z\in\Omega^\times`$, every $`a\in\mathbb Z`$, and every $`m\in\mathbb N`$, the equality $`|z|_{A_v}^m=|t|_{A_v}^a`$ holds if and only if $`z^m t^{-a}\in A_v^\times`$, i.e., $`j_v(z^m t^{-a})\in\mathcal O_{\overline{K_v}}^\times`$, which is equivalent to $`m\,\nu(z)=a`$ (including when $`m=0`$, where both sides hold precisely for $`a=0`$). Hence $`\nu`$ witnesses the defining predicate of the $`F_v`$-normalized rational order $`\mathrm{ord}_{A_v}`$ at $`A_v`$, and clearing denominators shows that this predicate determines the rational order uniquely; thus $`\mathrm{ord}_{A_v}(z)=\mathrm{ord}_v(j_v(z))`$ for every $`z\in\Omega^\times`$. In particular, for any $`w=\pi^n u\in F_v^\times`$ with $`u\in(A_v\cap F_v)^\times`$, we have $`\mathrm{ord}_{A_v}(w)=\mathrm{ord}_v(j_v(w))=n`$ (and $`\mathrm{ord}_{A_v}(\pi)=1`$). We show that $`\Phi_v\colon H^2(D_v,\Omega^\times)\to H^2(G_{K_v},\overline{K_v}^\times)=\mathrm{Br}(K_v)`$ is an isomorphism. Identifying $`D_v`$ with $`G_{K_v}`$ via $`j_v`$, consider the short exact sequence of discrete $`G_{K_v}`$-modules $`1\to\Omega^\times\xrightarrow{j_v}\overline{K_v}^\times\to Q\to 1`$, where $`Q=\overline{K_v}^\times/j_v(\Omega^\times)`$. The group $`Q`$ is divisible because $`\overline{K_v}`$ is algebraically closed, and it is torsion-free because $`\Omega`$ is algebraically closed (so $`j_v(\Omega)`$ is algebraically closed in $`\overline{K_v}`$: any $`z\in\overline{K_v}^\times`$ with $`z^n\in j_v(\Omega^\times)`$ for $`n\ge 1`$ is algebraic over $`j_v(\Omega)`$ and hence lies in $`j_v(\Omega^\times)`$). Thus $`Q`$ is uniquely divisible, and every element of $`Q`$ has an open stabilizer in $`G_{K_v}`$. Any continuous $`1`$- or $`2`$-cocycle of $`G_{K_v}`$ with values in the discrete module $`Q`$ is locally constant, hence factors through a finite quotient $`G_{K_v}/U`$ with values in the uniquely divisible subgroup $`Q^U`$, where averaging over $`G_{K_v}/U`$ and dividing by $`[G_{K_v}:U]`$ exhibits it as a coboundary; therefore $`H^1_{\mathrm{cts}}(G_{K_v},Q)=H^2_{\mathrm{cts}}(G_{K_v},Q)=0`$. Moreover, since $`G_{K_v}`$ is compact and $`Q`$ is discrete, every continuous cochain $`G_{K_v}^q\to Q`$ is locally constant with finite image and thus lifts to a continuous cochain $`G_{K_v}^q\to\overline{K_v}^\times`$, giving an exact sequence of continuous cochain complexes and hence a long exact sequence in continuous cohomology; the vanishing of $`H^1_{\mathrm{cts}}(G_{K_v},Q)`$ and $`H^2_{\mathrm{cts}}(G_{K_v},Q)`$ implies that $`\Phi_v`$ is an isomorphism. For every continuous character $`\chi`$ of $`D_v`$ and every $`w\in(\Omega^\times)^{D_v}=F_v^\times`$, applying $`\Phi_v`$ to the carry cocycle of $`\delta\chi\cup w`$ yields $`\Phi_v(\delta\chi\cup w)=\delta\chi\cup j_v(w)`$ in $`\mathrm{Br}(K_v)`$.

Put $`b_v=\Phi_v^{-1}\circ\mathrm{inv}_v^{-1}\colon\mathbb Q/\mathbb Z\xrightarrow{\sim} H^2(D_v,\Omega^\times)`$. Then $`b_v`$ is an inverse invariant map at $`A_v`$: it is injective, and for an unramified character $`\chi`$ of $`D_v`$, a $`q_v`$-Frobenius $`\phi\in D_v`$ at $`A_v`$, and an invariant $`w\in F_v^\times`$ of order $`n=\mathrm{ord}_{A_v}(w)\in\mathbb Z`$ at $`A_v`$, the image $`j_v(w)`$ has normalized order $`\mathrm{ord}_v(j_v(w))=\mathrm{ord}_{A_v}(w)=n`$. To compare residue actions, put $`B_v=\mathcal O_{\overline{K_v}}`$. Since $`A_v=j_v^{-1}(B_v)`$, an element of $`A_v`$ is a unit exactly when its image is a unit of $`B_v`$. Thus $`j_v`$ induces an injection $`\kappa(A_v)\hookrightarrow\kappa(B_v)`$ over the residue field $`\mathbb F_{q_v}`$ of $`v`$, equivariant for $`D_v\cong G_{K_v}`$. By item 3 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$, $`\kappa(A_v)`$ is an algebraic closure of $`\mathbb F_{q_v}`$. The target is algebraic over $`\mathbb F_{q_v}`$ since $`\overline{K_v}/K_v`$ is algebraic, so the algebraically closed image is the whole target. The residue isomorphism identifies the kernels of the two actions and intertwines $`a\mapsto a^{q_v}`$ on both fields. Hence $`\chi`$ is unramified on $`G_{K_v}`$ and $`\phi`$ acts on $`K_v^{\mathrm{ur}}`$ by arithmetic Frobenius. For the transported character $`\chi`$ on $`G_{K_v}`$, let $`s(g)`$ be the [representative](../definitions/grh_frac_rep.md) in $`[0,1)`$ of $`\chi(g)`$. Since $`\mathbb Q/\mathbb Z`$ is discrete and $`\chi`$ is continuous, $`s`$ is a continuous lift to discrete $`\mathbb Q`$. For the trivial action on the sequence $`0\to\mathbb Z\to\mathbb Q\to\mathbb Q/\mathbb Z\to0`$, the connecting class of $`\chi`$ is represented by the integer cocycle

```math
(ds)(g,h)=s(g)+s(h)-s(gh)=\lfloor s(g)+s(h)\rfloor,
```

because $`s(gh)`$ is the representative of $`\chi(g)+\chi(h)`$ in $`[0,1)`$. Cupping the fixed element $`a=j_v(w)\in K_v^\times`$ with this cocycle gives $`(g,h)\mapsto a^{(ds)(g,h)}`$. Its exponent is the [carry](../definitions/grh_qz_carry.md) of $`\chi(g)`$ and $`\chi(h)`$, so this cocycle represents $`\Phi_v(\delta\chi\cup w)`$ by the [definition of the cyclic class](../definitions/grh_cyclic_class.md). Interchanging the degree-zero and degree-two factors contributes the sign $`(-1)^{0\cdot2}=1`$. Thus by [Characters on the local reciprocity image via the cup product and the invariant](../library/serre_local_fields/assets/lib_local_reciprocity_cup_product_invariant.md), we have $`\mathrm{inv}_v(\Phi_v(\delta\chi\cup w))=\mathrm{inv}_v(\delta\chi\cup j_v(w))=\chi(\mathrm{Art}_{K_v}^{\mathrm{std}}(j_v(w)))`$. Under the arithmetic Frobenius normalization of $`\mathrm{Art}_{K_v}^{\mathrm{std}}`$, every uniformizer of $`K_v`$ maps to an element acting by the arithmetic Frobenius on $`K_v^{\mathrm{ur}}`$ and units in $`\mathcal O_{K_v}^\times`$ map into the inertia subgroup (so they act trivially on $`K_v^{\mathrm{ur}}`$), whence [Unramified characters evaluated on the local reciprocity map](../library/neukirch_algebraic_number_theory/assets/lib_unramified_character_local_reciprocity.md) gives $`\chi(\mathrm{Art}_{K_v}^{\mathrm{std}}(j_v(w)))=n\,\chi(\phi)`$. Applying $`b_v`$ yields $`\delta\chi\cup w=n\,b_v(\chi(\phi))`$ in $`H^2(D_v,\Omega^\times)`$. Hence the chosen map $`\mathrm{inv}_{A_v}^{-1}`$ is an inverse invariant map at $`A_v`$. Moreover, any inverse invariant map $`b`$ at $`A_v`$ is uniquely determined: for $`r\in\mathbb Q/\mathbb Z`$, choose an unramified character $`\chi`$ with $`\chi(\phi)=r`$ (using item 3 of [Decomposition and inertia groups of a place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) of $`\overline{K}`$) and a uniformizer $`\pi\in K^\times`$ at $`v`$; then $`b(r)=\delta\chi\cup\pi`$. Therefore $`\mathrm{inv}_{A_v}^{-1}=b_v=\Phi_v^{-1}\circ\mathrm{inv}_v^{-1}`$, i.e., $`\Phi_v\circ\mathrm{inv}_{A_v}^{-1}=\mathrm{inv}_v^{-1}`$.

Next, define $`f\colon K_v^\times\to D_v^{\mathrm{ab}}`$ by $`f(a)=\mathrm{Art}_{K_v}^{\mathrm{std}}(a)^{-1}`$ (pointwise inversion in $`G_{K_v}^{\mathrm{ab}}`$ followed by the isomorphism $`G_{K_v}^{\mathrm{ab}}\cong D_v^{\mathrm{ab}}`$ induced by $`G_{K_v}\cong D_v`$), where $`\mathrm{Art}_{K_v}^{\mathrm{std}}`$ is the local reciprocity map of [Characters on the local reciprocity image via the cup product and the invariant](../library/serre_local_fields/assets/lib_local_reciprocity_cup_product_invariant.md). For every continuous character $`\chi`$ of $`D_v`$ and every $`y\in K^\times`$, that result gives $`\bar\chi(f(j_v(y)))=-\chi(\mathrm{Art}_{K_v}^{\mathrm{std}}(j_v(y)))=-\mathrm{inv}_v(\delta\chi\cup j_v(y))=-\mathrm{inv}_v(\Phi_v(\delta\chi\cup y))`$, so applying $`\mathrm{inv}_{A_v}^{-1}=\Phi_v^{-1}\circ\mathrm{inv}_v^{-1}`$ yields $`\mathrm{inv}_{A_v}^{-1}(\bar\chi(f(j_v(y))))=-\,\delta\chi\cup y`$ in $`H^2(D_v,\Omega^\times)`$. Thus $`f`$ satisfies the defining identity of a local Artin homomorphism on $`K^\times`$, so the chosen map $`\mathrm{Art}_{K_v}`$ satisfies it as well:

```math
\mathrm{inv}_{A_v}^{-1}\bigl(\overline{\xi|_{D_v}}(\mathrm{Art}_{K_v}(j_v(x)))\bigr)=-\,\delta(\xi|_{D_v})\cup x=-\,\mathrm{res}^\Gamma_{D_v}(c) \quad\text{in }H^2(D_v,\Omega^\times).
```

Applying $`\mathrm{inv}_v\circ\Phi_v`$ and using $`\Phi_v\circ\mathrm{inv}_{A_v}^{-1}=\mathrm{inv}_v^{-1}`$ and $`\Phi_v(\mathrm{res}^\Gamma_{D_v}(c))=c_v`$, we obtain $`\overline{\xi|_{D_v}}(\mathrm{Art}_{K_v}(j_v(x)))=-\mathrm{inv}_v(c_v)`$. Since $`\xi^{\mathrm{ab}}`$ composed with $`D_v^{\mathrm{ab}}\to\Gamma^{\mathrm{ab}}`$ is the character induced by $`\xi|_{D_v}`$ and $`j_v(x)`$ is the image of $`x`$ in $`K_v^\times`$ (written simply as $`x`$ below), this says $`\xi^{\mathrm{ab}}(\mathrm{Art}_v(x))=-\mathrm{inv}_v(c_v)`$. In particular only finitely many of these terms are nonzero.

**Conclusion.** By [Character evaluation of the global Artin map as a product of local evaluations](grh_abelian_lift_artin_map_eq_finprod.md), applied to $`x_f`$, whose component at each finite $`v`$ is the image of $`x`$, we get

```math
\xi^{\mathrm{ab}}\bigl(\mathrm{Art}(x_f)\bigr)=\sum_{v\text{ finite}}\xi^{\mathrm{ab}}\bigl(\mathrm{Art}_v(x)\bigr)=-\sum_{v\text{ finite}}\mathrm{inv}_v(c_v)=\sum_{v\mid\infty}\mathrm{inv}_v(c_v)=0 .
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/ArtinReciprocity.lean#L66-L115)

```lean
/-- Artin's reciprocity law: if the symbol (ξ, x), x ∈ K^×, restricts to zero on some open
subgroup containing all complex conjugations, then ξ kills the Artin image of the principal
finite idele of x. -/
lemma artin_reciprocity {ξ x} (U : OpenSubgroup Γ) (c : ∀ c, IsComplexConj c → c ∈ U)
    (e : (unitsModule Γ).resH2 U (cyclicClass _ ξ (DiscreteUnits.ofBase Γ Ω (.ofMul x))) = 0) :
  abelianLift ξ (artinMap Γ (principalIdele x)) = 1 := by
  choose σ hσ using fun v : FinPlace K ↦ v.isPlaceOver_placeOver.exists_isFrob Γ
  let n v := orderOf (abelianLift ξ (artinAt Γ v (ideleAt v (principalIdele x))))
  let H (i : Σ _, ℕ) := (Submodule.torsion' ℤ _ (Submonoid.mk ⟨i.2.Coprime, .mul_right⟩
    i.2.gcd_one_right)).toAddSubgroup.comap (.mk' (n i.1 • ·.1.1 (σ i.1) : (AddSubgroup.pi (range
    (artinMap Γ ∘ principalIdele)) ⊥).comap
    (.mk' (abelianLift · · |>.toAdd) (by intros; ext ⟨⟩; rfl)) → _) (by simp))
  refine (abelianLift_artinMap_eq_finprod ..).trans ((em' _).elim finprod_of_infinite_mulSupport
    fun s ↦ (nonempty_compl.2 ((@AddSubgroup.exists_finiteIndex_of_leftCoset_cover _ _ _ H 0
    (s.toFinset.sigma (primeFactors ∘ n))).mt fun ⟨⟨v, l⟩, hl, ⟨i⟩⟩ ↦ ?_)).elim fun χ f ↦
    (((cyclicClass_spec χ.1).1 _).1 (albert_brauer_hasse_noether _ (fun {A w} o ↦ ?_) (U.comap _
    (subgroupIncl _).2) (c ·) (DiscreteModule.resH2_swap (congrArg _ e) :))).elim fun y E ↦
    .trans (finprod_congr (have h := FinPlace.isPlaceOver_placeOver ·
    (h.decompGroup_spec Γ).1.isClassOfInv_classOfInv.1 (by erw [h.abelianLift_artinAt_principal, E,
      h.abelianLift_artinAt_principal])))
    ((abelianLift_artinMap_eq_finprod ..).symm.trans (χ.2 _ ⟨y, rfl⟩)))
  simp at hl
  obtain ⟨g, N, hl⟩ := one_lt_mul l.add_one_pos hl.2.1.one_lt,
    one_lt_pow (mul_ne_zero (mul_ne_zero two_ne_zero i) hl.2.2.2) v.one_lt_q, hl.2.1
  obtain ⟨q, p, d⟩ := exists_prime_and_dvd ((sub_one_lt_natAbs_cyclotomic_eval g
    N.ne').trans_le' (by omega)).ne'
  obtain ⟨_, _, o⟩ := Fact.mk p, NeZero.of_not_dvd (ZMod q) (not_dvd_ordCompl p g.ne_bot),
    ordCompl_pos q g.ne_bot
  have y := isRoot_cyclotomic_prime_pow_mul_iff_of_charP.1 ((cyclotomic.eval_apply _ _
    (algebraMap ℤ (ZMod q))).trans (by rwa [eq_intCast, intCast_zmod_eq_zero_iff_dvd,
    Int.natCast_dvd, ordProj_mul_ordCompl_eq_self]))
  have z := y.eq_orderOf ▸ orderOf_lt p.one_lt _
  have u := dvd_ordCompl_of_dvd_not_dvd (dvd_mul_left l l.succ) fun e ↦ (le_of_dvd hl.pos
    e).not_gt ((le_of_dvd o (dvd_ordCompl_of_dvd_not_dvd (dvd_mul_right ..)
    (by simpa [p.ne_one] using dvd_sub · e))).trans z.le)
  exact (artin_reciprocity_cyclotomic (q := q) ⟨by grw [hl.two_le, le_of_dvd o u, z]⟩).elim
    fun χ ⟨E, A⟩ ↦ ((H ⟨v, l⟩).nsmul_index_mem ⟨χ + χ, fun _ ⟨x, k⟩ ↦ k ▸ by
    simpa [map_add] using! A (x * x)⟩).elim fun m _ ↦ hl.coprime_iff_not_dvd.1 m.2 (u.trans
    (y.2 _ (by simpa [Units.ext_iff, (hσ v).cycCharMod_eq (((isUnit_iff_coprime _ q).1 (by
    simpa [*] using y.isUnit o.ne')).valuation_eq_one v.isPlaceOver_placeOver.valuation_q_lt_one)]
    using (E.le (by simpa [pow_mul, sq] : (σ v ^ _) ^ m.1 ∈ _)))))
  refine (unitsModule ..).resH2_swap (V := decompGroup ..) <| (LinearMap.ker _).neg_mem_iff.1
    ((o.isPlaceOver_below.abelianLift_artinAt_principal ..).subst
    ((o.isPlaceOver_below.decompGroup_spec Γ).1.resH2_classOfInv_eq_zero
    ⟨_, (isOpen_ker _).preimage_val⟩ (addOrderOf_dvd_iff_nsmul_eq_zero.1 ?_)))
  have ⟨b, a, c, hb, d⟩ := (n (w.below K)).exists_coprime ((ker χ.1).relIndex (decompGroup Γ A))
  exact by_contra fun h ↦ f (mem_iUnion₂.2 ⟨⟨_, b.minFac⟩, by simpa [n] using ⟨(h <| by simp [·]),
    (h <| by simpa [·, gcd_eq_left_iff_dvd] using! hb.symm), b.minFac_dvd.trans ⟨_, hb⟩,
    isAddTorsion _⟩, _,
    ⟨⟨a, c.of_dvd_left b.minFac_dvd⟩, (smul_smul a ..).trans (orderOf_dvd_iff_pow_eq_one.1
    ((Subgroup.orderOf_dvd_natCard _ (((FinPlace.isPlaceOver_placeOver _).range_abelianLift_artinAt
    _).ge ⟨_, (hσ _).1, rfl⟩)).trans (by grw [o.isPlaceOver_below.range_abelianLift_artinAt,
    ← Subgroup.relIndex_ker, d, gcd_dvd_left])))⟩, by simp⟩)
```
