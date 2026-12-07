---
type: lemma
title: "Tame inertia and Frobenius detect Selmer cocycle vanishing at a place or its conjugate"
status: draft
source:
  kind: note
depends_on: [grh_tame_affine_action, grh_mem_selmer_module_iff]
uses_definitions: [grh_tame_generator, grh_id_or_conj_inv, grh_conj_gal_2, grh_selmer_module, grh_is_frob_2, grh_is_place_over_2, grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_conj_side_detects"
  module: "Lib.ClassField.GaloisCohomology.TameCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/TameCocycles.lean"
  lines: "69-84"
  statement_hash: "ec1d3886e8eb"
  proof_hash: "b9b66d294d33"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$, and put $`G=\mathrm{Gal}(\Omega/E)`$ with its Krull topology. Let $`O`$ be a commutative ring, $`n`$ a finite index set, $`\rho:G\to\mathrm{Mat}_{n\times n}(O)`$ a unital monoid homomorphism, and $`B`$ an $`O`$-module. Let $`\ell,M\in\mathbb N`$ and assume that $`\ell^M b_0=0`$ for every $`b_0\in B`$, where multiplication by a natural number means repeated addition.

Let $`P`$ be a finite place of $`E`$, viewed as a nonzero prime ideal of its ring of integers, and let $`A`$ be a valuation subring of $`\Omega`$ lying over $`P`$. Let $`\tau_A\in G`$ be the [chosen tame inertia generator](../definitions/grh_tame_generator.md) at $`A`$. Assume that $`P`$ does not contain the image of $`\ell`$. Let $`v`$ be a finite place with $`v=P`$ or $`v=\bar P`$, where the bar denotes CM conjugation. For a set $`T`$ of finite places, write $`I(T)=\bigcup_{A''\mid T}I_{A''}`$ for the union of the inertia groups in $`G`$ of all valuation subrings $`A''`$ of $`\Omega`$ lying over places in $`T`$. Assume that $`\rho(g)=1`$ for every $`g\in I(\{v\})`$.

Let $`\mathsf c`$ be the fixed complex conjugation of $`\Omega`$, write $`g\mapsto g^{\mathsf c}=\mathsf c g\mathsf c^{-1}`$ for [conjugation](../definitions/grh_conj_gal_2.md) by $`\mathsf c`$ on $`G`$, and for a Boolean $`b`$ let $`g^{[b]}`$ be the [element](../definitions/grh_id_or_conj_inv.md) with $`g^{[\mathrm{true}]}=g`$ and $`g^{[\mathrm{false}]}=(g^{\mathsf c})^{-1}`$. There exist a Boolean $`b`$ and a valuation subring $`A'`$ of $`\Omega`$ lying over $`v`$ with the following property. For every set $`S`$ of finite places of $`E`$, every set $`L`$ of finitely supported functions $`G\to\mathrm{Mat}_{n\times n}(O)`$, and every function $`c:G\to B^n`$ in the [Selmer module](../definitions/grh_selmer_module.md) $`\mathrm{Sel}(\rho,S,L;B)`$, if $`c(\tau_A^{[b]})=0`$, then $`c(g)=0`$ for every $`g\in I(\{v\})`$. Under the same hypothesis on $`\tau_A`$, for every arithmetic Frobenius $`\phi\in G`$ at the original place $`A`$ with exponent $`q_P=|\mathcal O_E/P|`$, the norm of $`P`$, if $`c(\phi^{[b]})=0`$, then $`c(g)=0`$ for every $`g`$ in the decomposition group $`D_{A'}`$ of $`A'`$ in $`G`$.

Here $`B^n`$ is the module of functions $`n\to B`$ with the usual matrix action. Membership in $`\mathrm{Sel}(\rho,S,L;B)`$ means that $`c`$ is locally constant, satisfies $`c(gh)=c(g)+\rho(g)c(h)`$ for all $`g,h\in G`$, vanishes on $`I(S^{\complement})`$, and satisfies $`\sum_{g\in\mathrm{supp}(f)} f(g)c(g)=0`$ for every $`f\in L`$. An arithmetic Frobenius at $`A`$ of exponent $`q_P`$, that is, a $`q_P`$-Frobenius at $`A`$, stabilizes $`A`$ and acts on its residue field by $`x\mapsto x^{q_P}`$.

## Proof

Write $`I_{A''}`$ and $`D_{A''}`$ for the inertia and decomposition groups of a valuation subring $`A''`$ in $`G`$. If $`v=P`$, take $`b=\mathrm{true}`$ and $`A'=A`$. In the other case, $`v=\bar P`$, take $`b=\mathrm{false}`$ and $`A'=\bar A=\mathsf c^{-1}(A)`$, the conjugate valuation subring. The latter lies over $`\bar P`$ by the description of the place under a conjugate valuation subring. These choices precede the choice of $`S,L,c`$.

Fix $`S,L,c`$ as in the statement and suppose $`c(\tau_A^{[b]})=0`$. By [the membership criterion for the Selmer module](grh_mem_selmer_module_iff.md), $`c`$ is a locally constant cocycle for $`\rho`$. Its zero set $`K=\{g\in G:c(g)=0\}`$ is the subgroup $`\ker c`$, the kernel of the cocycle. In detail, the cocycle identity gives $`c(1)=0`$ and $`c(g^{-1})=-\rho(g^{-1})c(g)`$, and it shows that a product of two elements of $`K`$ again belongs to $`K`$. Thus vanishing at an element and at its inverse are equivalent. Every fiber of a locally constant function is open, so $`K`$ is an open subgroup of $`G`$.

We use the inertia conclusion of [the tame inertia lemma for the affine action of a cocycle](grh_tame_affine_action.md) at $`A`$ with $`m=1`$. For a locally constant cocycle with values in $`B^n`$ whose matrix action is trivial on $`I_A`$, that conclusion gives vanishing on $`I_A`$ from vanishing at $`\tau_A`$. Indeed, triviality on $`I_A`$ gives both the hypothesis about $`m`$-th powers in inertia and the hypothesis about elements of inertia near the identity. The valuation hypothesis follows from the characterization of natural numbers of valuation one at $`A`$: since $`\ell\notin P`$, the valuation of $`\ell`$ at $`A`$ is $`1`$, and multiplicativity gives valuation $`1`$ for $`1\cdot\ell^M`$. The coefficient annihilation hypothesis holds by the assumption on $`B`$.

For $`b=\mathrm{true}`$, the action of $`\rho`$ on $`I_A`$ is trivial by the hypothesis on $`I(\{v\})`$, and $`c(\tau_A)=0`$. The inertia conclusion just described gives $`I_{A'}\subseteq K`$.

For $`b=\mathrm{false}`$, conjugation by $`\mathsf c`$ carries $`I_A`$ onto $`I_{A'}`$. Indeed, $`\mathsf c`$ is an involution and identifies the two valuation subrings and their maximal ideals. Conjugating an automorphism that stabilizes $`A`$ and induces the identity on its residue field therefore yields one with the corresponding properties at $`A'`$. Applying the involution again gives the reverse inclusion. Put $`c'(g)=c(g^{\mathsf c})`$ and $`\rho'(g)=\rho(g^{\mathsf c})`$. Since $`g\mapsto g^{\mathsf c}`$ is a continuous group automorphism, being continuous and an involution, $`c'`$ is a locally constant cocycle for $`\rho'`$. This action is trivial on $`I_A`$ since $`(I_A)^{\mathsf c}=I_{A'}\subseteq I(\{v\})`$. The hypothesis $`c((\tau_A^{\mathsf c})^{-1})=0`$ implies $`c'(\tau_A)=0`$ by the subgroup property of $`K`$. Applying the inertia conclusion to $`c'`$ at $`A`$ gives $`c(i^{\mathsf c})=0`$ for every $`i\in I_A`$, hence $`I_{A'}\subseteq K`$ in this case as well.

Now let $`g\in I(\{v\})`$, so $`g\in I_{A''}`$ for some $`A''`$ over $`v`$. By Galois transitivity on valuation subrings above a finite place, there is an $`s\in G`$ with $`sA''=A'`$. Transport of the valuation subring and its residue field by $`s`$ gives $`sgs^{-1}\in I_{A'}`$. Using $`\rho(g)=1`$ and $`c(ss^{-1})=0`$ in the cocycle identity gives

```math
c(sgs^{-1})=c(s)+\rho(s)c(g)+\rho(s)c(s^{-1})=\rho(s)c(g).
```

The left side is zero, and $`\rho(s)`$ acts invertibly with inverse $`\rho(s^{-1})`$. Thus $`c(g)=0`$ on all of $`I(\{v\})`$.

Finally, let $`\phi`$ be an arithmetic Frobenius at $`A`$ of exponent $`q_P`$ and assume $`c(\phi^{[b]})=0`$. If $`b=\mathrm{true}`$, then $`\phi`$ itself is a Frobenius at $`A'`$ of exponent $`q_v`$ and belongs to $`K`$. If $`b=\mathrm{false}`$, then, since conjugation by $`\mathsf c`$ carries a $`q_P`$-Frobenius at $`A`$ to a $`q_P`$-Frobenius at $`\bar A`$, the element $`\phi^{\mathsf c}`$ is a Frobenius at $`A'`$ of exponent $`q_P=q_v`$, where the equality holds because complex conjugation preserves the norm of a finite place. The hypothesis puts $`(\phi^{\mathsf c})^{-1}`$ in $`K`$, so $`\phi^{\mathsf c}`$ belongs to $`K`$. In either case $`K`$ is open and contains $`I_{A'}`$ and a Frobenius at $`A'`$ of exponent $`q_v`$. Since an open subgroup containing inertia and a Frobenius contains the decomposition group, $`D_{A'}\subseteq K`$, which proves the required vanishing.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/TameCocycles.lean#L69-L84)

```lean
/-- Let γ be the tame generator at A over P ∤ ℓ, ρ unramified at v = P or P̄, ℓ^M B = 0. For σ'
= σ or σ^{−c}, Selmer cocycles killing γ' are unramified at v, and vanish on a decomposition
group if they also kill φ', φ a Frobenius at A. -/
lemma exists_conj_side_detects [NumberField.IsCMField E] {γ} (t : ↑hA.tameGenerator = γ) {v} (l :
  P ∉ placesDividing E ℓ) (u : ∀ g ∈ inertiaAbove {v}, ρ g = 1) (hv : v = P ∨ v = star P) : ∃ b A',
  IsPlaceOver (Ω := Ω) A' v ∧ ∀ {S L}, ∀ c ∈
  selmerModule ρ S L B, c (idOrConjInv b γ) = 0 → (∀ g ∈ inertiaAbove {v}, c g = 0) ∧ ∀ φ,
  IsFrob A P.q φ → c (idOrConjInv b φ) = 0 → ∀ g : decompGroup _ A', c g.1 = 0 := by
  have T θ {c} C u j g := (tame_affineAction hB hA (ρ := ρ.comp θ) (c := c) C (m := 1) (by simpa)
    (.of_forall u) g (by simp [hA.valuation_natCast_eq_one_iff.2 l]) j).1
  simp_rw [mem_selmerModule_iff, ← t]
  obtain rfl | ⟨hA, rfl⟩ := hv.imp_right (And.intro hA.conjPlace_star) <;> refine ⟨?_, _, hA,
    fun c ⟨C, _, _, j⟩ z ↦ (fun H ↦ ⟨fun g ⟨_, rfl, _, b, i⟩ ↦ (b.exists_smul _ hA).rec fun s k ↦ by
    simpa [*, mul_assoc] using (H (k ▸ i.conj s) ▸ C s⁻¹ _ :), fun φ f k ↦
    (hA.decompGroup_le ?_ (j {0}) H (?_ : ?_ ∈ cocycleKer _ C) ·.2)⟩) ?_⟩
  exacts [true, (T (.id _) C (u · ⟨_, rfl, _, hA, ·⟩) j ⟨·, ·⟩ z), f, k, false, (conjGal_conjGal · ▸
    T conjGal (by simp [C]) (fun _ ↦ (u _ ⟨_, rfl, _, hA, ·.conjPlace_conjGal⟩))
    (j.comp_continuous (by fun_prop)) ⟨_, @conjPlace_conjPlace A ▸ ·.conjPlace_conjGal⟩
    ((cocycleKer _ C).inv_mem z)), by simpa using f.conjPlace_conjGal, inv_mem_iff.1 k]
```
