---
type: lemma
title: "Removing new ramification from a Selmer cocycle by vanishing on tame generators"
status: draft
source:
  kind: note
depends_on: [grh_selmer_module_mono, grh_exists_conj_side_detects, grh_cyc_char_eq_one_of_mem_inertia_above]
uses_definitions: [grh_is_new_places, grh_selmer_module, grh_with_conj_inv, grh_tame_generator, grh_id_or_conj_inv, grh_cyc_char, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsNewPlaces.mem_selmerModule_of_tame_eq_zero"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "190-199"
  statement_hash: "27df45f21db7"
  proof_hash: "4578b20954de"
---

## Statement

Let $`\ell`$ be a prime, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$, containing a primitive $`5040`$th root of unity. Let $`\Lambda`$ be a commutative ring, let $`J`$ be an arbitrary index set, and let $`e,\nu\in\mathbb N`$. Write $`G=\mathrm{Gal}(\Omega/E)`$ and $`B=\Lambda/(\ell^e\Lambda)`$, where $`\ell`$ is viewed in $`\Lambda`$ in the quotient. Write $`\Sigma_f`$ for the set of finite places of $`E`$, the nonzero prime ideals of $`\mathcal O_E`$, $`\bar v`$ for the complex conjugate of a finite place $`v`$, and $`g^\iota`$ for conjugation of $`g\in G`$ by the fixed complex conjugation on $`\Omega`$. For $`U\subseteq\Sigma_f`$, write $`\bigcup_{A\mid U}I_A`$ for the union of the inertia groups in $`G`$ at all valuation subrings $`A`$ of $`\Omega`$ lying above places in $`U`$.

Let $`w\colon J\to\Sigma_f`$ and $`\tau,\varphi\colon J\to G`$. Assume that for each $`j\in J`$, the place $`w_j`$ does not divide $`\ell`$, the element $`\varphi_j`$ fixes every $`\ell^\nu`$th root of unity in $`\Omega`$, and there is a valuation subring $`A_j`$ of $`\Omega`$ lying above $`w_j`$ for which $`\tau_j`$ is the [chosen tame inertia generator](../definitions/grh_tame_generator.md) $`\tau_{A_j}`$, viewed in $`G`$.

Let $`n`$ be a finite index set, let $`\rho\colon G\to\mathrm{Mat}_{n\times n}(\Lambda)`$ be a monoid homomorphism for matrix multiplication, and let $`c\colon G\to B^n`$. Let $`S,T\subseteq\Sigma_f`$ and let $`L`$ be a set of finitely supported functions $`G\to\mathrm{Mat}_{n\times n}(\Lambda)`$. For a set of places $`U`$, write $`\mathrm{Sel}(\rho,U,L;B)`$ for the [Selmer module](../definitions/grh_selmer_module.md), the module of locally constant functions $`d\colon G\to B^n`$ satisfying $`d(gh)=d(g)+\rho(g)d(h)`$ for all $`g,h\in G`$, vanishing on $`\bigcup_{A\mid U^c}I_A`$, and satisfying $`\sum_{g\in\mathrm{supp}(f)} f(g)d(g)=0`$ for every $`f\in L`$.

Assume that $`c\in\mathrm{Sel}(\rho,T,L;B)`$ and that $`c(\tau_j)=c((\tau_j^\iota)^{-1})=0`$ for every $`j\in J`$. Assume also that

```math
T\subseteq S\cup\{w_j\mid j\in J\}\cup\{\bar w_j\mid j\in J\},
```

and that for every $`g\in \bigcup_{A\mid S^c}I_A`$ with $`\chi_\ell(g)=1`$, one has $`\rho(g)=1`$, where $`\chi_\ell\colon G\to\mathbb Z_\ell^\times`$ is the $`\ell`$-adic cyclotomic character and the identity on the right is the identity matrix. Then $`c\in\mathrm{Sel}(\rho,S,L;B)`$.

## Proof

By [the transfer of Selmer membership under additional inertia vanishing](grh_selmer_module_mono.md), with the relation set $`L`$ included in itself, it suffices to show that $`c`$ vanishes on $`\bigcup_{A\mid v}I_A`$ for every $`v\in T\setminus S`$. Fix such a $`v`$. The inclusion hypothesis supplies $`j\in J`$ with $`v=w_j`$ or $`v=\bar w_j`$. The conjugation closure $`W\cup\overline W`$ of a set $`W`$ of places is the union of $`W`$ with its inverse image under conjugation. Since conjugation on finite places is an involution, membership in that inverse image means $`v=\bar w_j`$ for some $`j`$.

Both $`w_j`$ and $`\bar w_j`$ are away from $`\ell`$. Indeed, $`w_j`$ is away from $`\ell`$ by hypothesis, and complex conjugation on $`\mathcal O_E`$ fixes $`\ell`$, so $`\ell`$ belongs to $`\bar w_j`$ exactly when it belongs to $`w_j`$. Each $`g\in \bigcup_{A\mid v}I_A`$ therefore belongs to inertia above the complement of the places dividing $`\ell`$. Since the $`\ell`$-adic cyclotomic character is trivial on inertia at places away from $`\ell`$, $`\chi_\ell(g)=1`$. The same inertia group witnessing $`g\in \bigcup_{A\mid v}I_A`$ witnesses $`g\in \bigcup_{A\mid S^c}I_A`$ because $`v\notin S`$. Thus the hypothesis on $`\rho`$ gives $`\rho(g)=1`$ for every $`g\in \bigcup_{A\mid v}I_A`$.

The additive group of $`B`$ is annihilated by the natural number $`\ell^e`$. For a representative $`x\in\Lambda`$, the $`\ell^e`$-fold sum of its class is the class of $`\ell^e x`$, which belongs to the zero class by the definition of the quotient. This is the annihilation of a principal ideal quotient by a natural power, with the divisor equal to the power itself.

Use the valuation subring $`A_j`$ above $`w_j`$ whose chosen tame generator is $`\tau_j`$. Apply [the detection of Selmer cocycle vanishing at a place or its conjugate by tame inertia](grh_exists_conj_side_detects.md) with base place $`w_j`$, valuation subring $`A_j`$, generator $`\tau_j`$, coefficient module $`B`$, exponent $`e`$, and target place $`v`$. Its hypotheses are the annihilation of $`B`$ by $`\ell^e`$, the chosen generator equality at $`A_j`$, the fact that $`w_j`$ is away from $`\ell`$, the triviality of $`\rho`$ on $`\bigcup_{A\mid v}I_A`$, and the disjunction $`v=w_j`$ or $`v=\bar w_j`$. The inertia clause of that lemma gives a Boolean $`b`$ such that a Selmer cocycle vanishing at the [identity-or-conjugate-inverse](../definitions/grh_id_or_conj_inv.md) $`\tau_j^{[b]}`$ vanishes throughout $`\bigcup_{A\mid v}I_A`$. The tested element is $`\tau_j`$ when $`b`$ is true and $`(\tau_j^\iota)^{-1}`$ when $`b`$ is false. Since $`c`$ belongs to the Selmer module for $`T`$ and vanishes at both elements, the clause applies and yields $`c(g)=0`$ for every $`g\in \bigcup_{A\mid v}I_A`$.

This holds for every $`v\in T\setminus S`$, so the transfer of Selmer membership gives the claimed membership with ramification set $`S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L190-L199)

```lean
/-- Let ρ be trivial on inertial elements off S with trivial cyclotomic character. A Selmer
cocycle modulo ℓ^e, allowed to ramify at S and the new places w_j, w̄_j, that vanishes at
the tame generators τ_j and at the τ_j^{−c} is unramified off S. -/
lemma IsNewPlaces.mem_selmerModule_of_tame_eq_zero {w : J → FinPlace E} {τ φ : J → Gal(Ω/E)} (hw :
  IsNewPlaces ν w τ φ) {n : Type} [Fintype n] {ρ : _ →* Matrix n n Λ} {c S T L} (k :
  c ∈ selmerModule ρ T L (QuotSpan (ℓ ^ e : Λ))) (h : ∀ k, c (withConjInv τ k) =
  0) (l : T ⊆ S ∪ .conjClosure (.range w) := by clear * -; intro; simp <;> grind) (hu :
  ∀ g ∈ inertiaAbove Sᶜ, cycChar Ω ℓ g = 1 → ρ g = 1 := by simp +contextual [tateTwist, cycInv]) :
  c ∈ selmerModule ρ S L _ := selmerModule_mono k .rfl fun v
  _ ↦ have ⟨j, o⟩ : ∃ j, v = w j ∨ v = star (w j) := by grind [star_star]
  ((exists_conj_side_detects nsmul_quot_eq_zero _ (hw j).2.2.choose_spec.2 (hw j).1
            (by grind [inertiaAbove, cycChar_eq_one_of_mem_inertiaAbove, IsNewPlaces])
    o).choose_spec.choose_spec.2 c k (h (j, _))).1
```
