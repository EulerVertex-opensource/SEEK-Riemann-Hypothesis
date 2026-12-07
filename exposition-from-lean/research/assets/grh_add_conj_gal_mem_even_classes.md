---
type: lemma
title: "The sum of a Tate-twisted Selmer cocycle and its conjugate is even"
status: draft
source:
  kind: note
depends_on: [grh_mem_selmer_module_iff]
uses_definitions: [grh_selmer_module, grh_sha_local_set, grh_conj_gal_2, grh_even_classes, grh_obeying, grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "add_conjGal_mem_evenClasses"
  module: "New.Selmer.TateTwistSteps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/TateTwistSteps.lean"
  lines: "17-23"
  statement_hash: "6e67e8c89c47"
  proof_hash: "61511389d347"
---

## Statement

Let $`\ell`$ be a prime and let $`E`$ be a CM number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed algebraic closure of $`\mathbb Q_\ell`$. Take $`e\in\mathbb N`$, a subset $`S`$ of the finite places of $`E`$, $`\nu\in\mathbb N`$, and a function $`c:G\to M`$, where $`G=\mathrm{Gal}(\Omega/E)`$ and $`M=O/\ell^\nu O`$. Write $`\mathsf c`$ for the chosen complex conjugation and $`g^{\mathsf c}=\mathsf c g\mathsf c`$ for [conjugation](../definitions/grh_conj_gal_2.md) by $`\mathsf c`$. Write $`\chi:G\to\mathbb Z_\ell^\times`$ for the $`\ell`$-adic cyclotomic character. Give $`M`$ the action in which $`g`$ acts by the image of $`\chi(g)^{-e}`$ under $`\mathbb Z_\ell\to O\to M`$.

Put $`T=\{v:v\mid\ell\}\cup S\cup\bar S`$, where $`\bar S`$ is the set of complex conjugates of the places in $`S`$. Let $`L`$ be the union of $`D_A\cap\ker\chi`$ over all valuation subrings $`A`$ of $`\Omega`$ with $`v_A(\ell)<1`$, where $`v_A`$ is the multiplicative valuation of $`A`$ and $`D_A`$ is its decomposition subgroup in $`G`$.

Suppose $`e\ne 0`$ and $`c`$ is a locally constant cocycle for the given action, vanishing on every inertia group above each finite place outside $`T`$ and on every element of $`L`$. Then $`d(g)=c(g)+c(g^{\mathsf c})`$ belongs to the set $`\mathrm{Sel}^+_S((O/\ell^\nu)(-e))`$ of [even Selmer cocycles](../definitions/grh_even_classes.md). This means that $`d`$ is a locally constant cocycle for the same action, vanishes on every inertia group above each finite place outside $`T`$, satisfies $`d(g^{\mathsf c})=d(g)`$ for every $`g\in G`$, and vanishes on $`L`$. The hypothesis uses the [local subset](../definitions/grh_sha_local_set.md) $`\mathsf L_{\ell,e}`$ and the conclusion uses $`\mathsf L_{\ell,1}`$. Both are $`L`$ because $`e\ne 0`$. The case $`\nu=0`$ is included, with $`M`$ the zero ring.

## Proof

By [membership in the Selmer module](grh_mem_selmer_module_iff.md), the Selmer condition consists of the cocycle identity, vanishing on the specified inertia groups, and local constancy, since the set of additional relations is empty. The single coordinate of the rank-one representation is identified with its value in $`M`$.

Write $`\alpha(g)`$ for the image of $`\chi(g)^{-e}`$ in $`M`$. Since $`\chi(g^{\mathsf c})=\chi(g)`$, we have $`\alpha(g^{\mathsf c})=\alpha(g)`$ for all $`g\in G`$. Since $`g\mapsto g^{\mathsf c}`$ is a group homomorphism, for every $`g,h\in G`$ the cocycle identity gives

```math
c((gh)^{\mathsf c})=c(g^{\mathsf c} h^{\mathsf c})=c(g^{\mathsf c})+\alpha(g)c(h^{\mathsf c}).
```

Adding this to $`c(gh)=c(g)+\alpha(g)c(h)`$ and using distributivity gives $`d(gh)=d(g)+\alpha(g)d(h)`$. Since $`g\mapsto g^{\mathsf c}`$ is continuous, the inverse image under it of a neighborhood on which $`c`$ is constant is a neighborhood on which $`g\mapsto c(g^{\mathsf c})`$ is constant. Intersecting it with a neighborhood on which $`c`$ is constant proves that $`d`$ is locally constant.

For a finite place $`v\notin T`$, take a valuation subring $`A`$ of $`\Omega`$ over $`v`$ and an element $`g`$ of its inertia group. The conjugate place $`\bar v`$ also lies outside $`T`$. Indeed, conjugation preserves the set $`\{w\mid\ell\}`$ of places dividing $`\ell`$, and the involution on finite places swaps $`S`$ and $`\bar S`$. Put $`A^{\mathsf c}=\mathsf c^{-1}(A)`$. By the conjugate of a valuation subring lying over the conjugate finite place, $`A^{\mathsf c}`$ lies over $`\bar v`$. Membership in the inertia group at $`A`$ means that $`g`$ is a $`1`$-Frobenius at $`A`$, and conjugating by $`\mathsf c`$ shows that $`g^{\mathsf c}`$ is in the inertia group at $`A^{\mathsf c}`$. The vanishing hypothesis on $`c`$ therefore gives both $`c(g)=0`$ and $`c(g^{\mathsf c})=0`$, so $`d(g)=0`$.

For any $`g\in G`$, conjugation by $`\mathsf c`$ being an involution and commutativity of addition give

```math
d(g^{\mathsf c})=c(g^{\mathsf c})+c(g)=d(g).
```

Finally, let $`g\in L`$ and choose $`A`$ with $`v_A(\ell)<1`$, $`g\in D_A`$, and $`\chi(g)=1`$. The criterion for strict comparison with one under pullback of a valuation subring gives $`v_{A^{\mathsf c}}(\ell)<1`$ because $`\mathsf c`$ fixes $`\ell`$. The identity $`\mathsf c(g^{\mathsf c}(x))=g(\mathsf c(x))`$ from complex conjugation intertwining the conjugated and original Galois actions gives $`g^{\mathsf c}\in D_{A^{\mathsf c}}`$ by equivariant pullback of decomposition groups. Also $`\chi(g^{\mathsf c})=\chi(g)=1`$. Hence $`g^{\mathsf c}\in L`$, so both terms in $`d(g)`$ vanish. These are all the conditions defining $`\mathrm{Sel}^+_S((O/\ell^\nu)(-e))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/TateTwistSteps.lean#L17-L23)

```lean
/-- Let e ≠ 0 and c be a continuous cocycle in O(−e)/ℓ^ν, unramified off ℓ, S, S̄ and zero on
`shaLocalSet`. Then g ↦ c(g) + c(g^c) lies in `evenClasses`. -/
lemma add_conjGal_mem_evenClasses {e S ν c} (he : e ≠ 0) (h :
  c ∈ selmerModule (tateTwist ℓ E O e) (placesDividing E ℓ ∪ .conjClosure S) ∅ _ ⊓ .pi
  (shaLocalSet ℓ E e) ⊥) : c + c ∘ conjGal ∈ evenClasses O S ν e := by
  simp_all [evenClasses, mem_selmerModule_iff, add_add_add_comm _ (_ • _), shaLocalSet, obeying]
  exact h.elim fun ⟨_, u, l⟩ h ↦ ⟨⟨fun _ ⟨_, _, _, b, c⟩ ↦ u _ ⟨_, by aesop, _, b.conjPlace_star,
    c.conjPlace_conjGal⟩, l.add (l.comp_continuous (by fun_prop))⟩, by simp [add_comm], by
    intros; simp [*, h _ ‹_›, h _ _ _ (decompGroup.map cmConj_conjGal_smul ‹_›), ↓val_comap_lt_one]⟩
```
