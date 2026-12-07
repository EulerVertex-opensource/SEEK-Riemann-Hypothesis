---
type: lemma
title: "Tame inertia images and Frobenius conjugation at a finite place"
status: draft
source:
  kind: note
depends_on: [lib_tame_inertia_structure, grh_decomp_group_spec]
uses_definitions: [grh_tame_generator, grh_is_frob_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.tame_inertia"
  module: "Lib.ClassField.Local.ArtinMapAtPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Local/ArtinMapAtPlace.lean"
  lines: "254-261"
  statement_hash: "c5809712e363"
  proof_hash: "334d6c3789ed"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. Let $`K`$ be a number field equipped with an embedding into $`\Omega`$ for which $`\Omega/K`$ is Galois. Let $`w`$ be a finite place of $`K`$, and let $`A`$ be a valuation subring of $`\Omega`$ lying over $`w`$. Thus, for every $`x\in\mathcal O_K`$, the image of $`x`$ in $`\Omega`$ has $`v_A(x)<1`$ exactly when $`x`$ belongs to the prime ideal corresponding to $`w`$. Write $`G=\mathrm{Gal}(\Omega/K)`$ with its Krull topology, let $`I=I_A`$ be the inertia subgroup at $`A`$, and let $`\gamma=\tau_A\in I`$ be the [chosen tame inertia generator](../definitions/grh_tame_generator.md).

Let $`P`$ be a monoid and $`f\colon G\to P`$ a monoid homomorphism. Suppose there is a neighborhood $`U`$ of $`1`$ in $`G`$ such that $`f(g)=1`$ for every $`g\in U\cap I`$. Let $`n\in\mathbb N`$ satisfy $`v_A(n)=1`$, where $`n`$ is viewed in $`\Omega`$, and suppose $`f(g)^n=1`$ for every $`g\in I`$. Then for each $`s\in I`$ there is an $`i\in\mathbb N`$ such that $`f(s)=f(\gamma)^i`$, and for every $`q\in\mathbb N`$ and every $`\phi\in G`$ that stabilizes $`A`$ and satisfies $`v_A(\phi(x)-x^q)<1`$ for every $`x\in A`$, one has

```math
f(\phi s\phi^{-1})=f(s)^q.
```

## Proof

By [Structure of tame inertia](../library/neukirch_cohomology_number_fields/assets/lib_tame_inertia_structure.md), applied to the completion $`K_w`$, after passing from $`G`$ to the local Galois group and showing that $`f`$ factors through the tame character $`\theta_n`$.

Let $`p`$ be the residue characteristic of $`w`$. The decomposition group $`D_A=\mathrm{Stab}_G(A)`$ is identified, as a topological group, with the absolute Galois group of $`K_w`$ by the standard identification of decomposition groups with local Galois groups, and under it $`I=I_A`$ is the inertia subgroup and the wild inertia subgroup $`P_A\le I`$ is its unique pro-$`p`$ Sylow subgroup. Here $`\Omega`$ is viewed inside an algebraic closure of $`K_w`$ through the place $`A`$. The condition $`v_A(n)=1`$ means $`n\ge1`$ and $`p\nmid n`$. Every $`\phi`$ as in the statement lies in $`D_A`$, so $`\phi s\phi^{-1}\in I`$ for $`s\in I`$.

Since $`f(g)^n=1`$ for $`g\in I`$, the restriction of $`f`$ to $`I`$ is a group homomorphism into the units of $`P`$, and its kernel $`N`$ contains $`U\cap I`$, hence an open subgroup of $`I`$; so $`N`$ is an open normal subgroup and $`I/N`$ is a finite group of exponent dividing $`n`$. The image of the pro-$`p`$ group $`P_A`$ in $`I/N`$ is a finite $`p`$-group whose elements have order dividing $`n`$, hence it is trivial, and $`N\supseteq P_A`$. By the cited theorem, $`I/P_A\cong\varprojlim_{p\nmid m}\mu_m`$ is procyclic, so every finite quotient of it of exponent dividing $`n`$ is a quotient of $`(I/P_A)/(I/P_A)^n\cong\mu_n`$, the isomorphism being induced by $`\theta_n`$. Hence $`f|_I=h\circ\theta_n`$ for a homomorphism $`h`$ from $`\mu_n`$ to the units of $`P`$.

By the choice of $`\gamma=\tau_A`$ there are a uniformiser $`\pi`$ of $`K_w`$ lying in $`K`$ and $`y\in\Omega`$ with $`y^n=\pi`$ and $`\gamma(y)/y`$ a primitive $`n`$-th root of unity. Since $`\theta_n`$ does not depend on the choice of the uniformiser or of the root, $`\theta_n(\gamma)`$ generates $`\mu_n`$. So for $`s\in I`$ there is $`i\in\{0,\dots,n-1\}`$ with $`\theta_n(s)=\theta_n(\gamma)^i`$, and $`f(s)=h(\theta_n(\gamma)^i)=f(\gamma)^i`$.

For the Frobenius relation, let $`\phi`$ be as in the statement and $`s\in I`$, and put $`\zeta=\theta_n(s)=s(y)/y`$. Write $`\phi^{-1}(y)=\eta y`$ with $`\eta\in\mu_n`$. Reduction modulo the maximal ideal of $`A`$ is injective on $`\mu_n`$ because $`p\nmid n`$. Since $`s`$ acts trivially on the residue field, $`s(\eta)=\eta`$, and since $`\phi(\zeta)\equiv\zeta^q`$, also $`\phi(\zeta)=\zeta^q`$. Hence
```math
\phi s\phi^{-1}(y)=\phi\bigl(s(\eta)\,s(y)\bigr)=\phi(\eta\,\zeta\,y)=\phi(\zeta)\,\phi(\eta y)=\zeta^q\,y,
```
so $`\theta_n(\phi s\phi^{-1})=\theta_n(s)^q`$. This is the cited Frobenius relation, in the form needed for any $`q`$. Applying $`h`$ gives $`f(\phi s\phi^{-1})=f(s)^q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Local/ArtinMapAtPlace.lean#L254-L261)

```lean
/-- Let n be prime to w and f a homomorphism on Gal(Ω/K), trivial near 1 in inertia, with fⁿ = 1 on
inertia. For s in inertia, f(s) is a power of f at the chosen tame generator, and f(φsφ⁻¹) = f(s)^q
for a q-Frobenius φ. -/
lemma tame_inertia {P} [Monoid P] (f : Gal(Ω/K) →* P) (hf : ∀ᶠ g in nhds 1, g ∈ inertiaGroup _ A →
  f g = 1) {n : ℕ} (hn : A.valuation n = 1) (hP : ∀ g ∈ inertiaGroup _ A, f g ^ n = 1) (s :
  inertiaGroup Gal(Ω/K) A) : (∃ i, f s = f h.tameGenerator ^ i) ∧ ∀ q φ, IsFrob A q φ →
  f (φ * s * φ⁻¹) = f s ^ q := (h.exists_tameGenerator.choose_spec n hn).rec fun π ⟨y, u, e,
  p⟩ ↦ have H (g : inertiaGroup ..) := ((h.decompGroup_spec _).1.tame_inertia ((h.decompGroup_spec
    _).2.2 u) hn e ((f.domRestrict _).domRestrict _) (isOpen_of_mem_nhds _ ((nhds _).3
  (continuous_subtype_val.subtype_val.tendsto 1 hf) (by aesop_cat))) (by bound)).2 ⟨⟨_, g.2.1⟩, g.2⟩
  ⟨(H _).1 p ⟨⟨_, s.2.1⟩, s.2⟩, fun q φ a ↦ ((H s).2 q ⟨φ, a.1⟩ a).2⟩
```
