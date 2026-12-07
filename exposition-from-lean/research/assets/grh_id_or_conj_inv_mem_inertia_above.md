---
type: lemma
title: "Inertia above a set containing a place and its conjugate"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_id_or_conj_inv, grh_closure_place, grh_inertia_above, grh_inertia_group, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "idOrConjInv_mem_inertiaAbove"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "258-260"
  statement_hash: "4fc2a02a89f2"
  proof_hash: "1cc8d0ab12c7"
---

## Statement

Fix an algebraic closure $`\Omega`$ of $`\mathbb Q`$ and the chosen complex conjugation $`c\in\mathrm{Gal}(\Omega/\mathbb Q)`$. Let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$, and assume that $`E`$ contains a primitive $`5040`$th root of unity. Write $`\Sigma_f`$ for the set of finite places of $`E`$, the nonzero prime ideals of $`\mathcal O_E`$, and $`P^\ast`$ for the inverse image of $`P`$ under complex conjugation on $`\mathcal O_E`$.

For a valuation subring $`B`$ of $`\Omega`$, let $`I_B`$ be the inertia group, the subgroup of $`\mathrm{Gal}(\Omega/E)`$ consisting of the elements that stabilize $`B`$ and act trivially on its residue field. Say that $`B`$ lies over $`v\in\Sigma_f`$ if the inverse image of its maximal ideal under the chosen embedding of $`\mathcal O_E`$ into $`\Omega`$ is $`v`$. For $`S\subseteq\Sigma_f`$, write $`\bigcup_{A\mid S}I_A`$ for the union of the groups $`I_B`$ over all valuation subrings $`B`$ lying over some $`v\in S`$.

Let $`A`$ be a valuation subring of $`\Omega`$, $`P\in\Sigma_f`$, $`S\subseteq\Sigma_f`$, and $`\tau\in\mathrm{Gal}(\Omega/E)`$. Suppose that $`A`$ lies over $`P`$, that $`\tau\in I_A`$, and that both $`P`$ and $`P^\ast`$ belong to $`S`$. Then for every Boolean $`b`$, the element $`\tau^{[b]}`$ belongs to $`\bigcup_{A\mid S}I_A`$, where the [identity-or-conjugate-inverse](../definitions/grh_id_or_conj_inv.md) $`\tau^{[b]}`$ equals $`\tau`$ when $`b`$ is true and $`(c\tau c)^{-1}`$ when $`b`$ is false.

## Proof

If $`b`$ is true, use $`P\in S`$ and the valuation subring $`A`$ as witnesses in the definition of $`\bigcup_{A\mid S}I_A`$. The hypotheses give that $`A`$ lies over $`P`$ and that $`\tau\in I_A`$.

If $`b`$ is false, set $`A^c=c^{-1}(A)`$, the inverse image of $`A`$ under $`c`$. Since the conjugate of a valuation subring lies over the conjugate finite place, $`A^c`$ lies over $`P^\ast`$. Membership of $`\tau`$ in $`I_A`$ says precisely that $`\tau`$ is a $`1`$-Frobenius at $`A`$. Conjugating by $`c`$ therefore shows that $`c\tau c`$ is a $`1`$-Frobenius at $`A^c`$. Thus $`c\tau c\in I_{A^c}`$. Since $`I_{A^c}`$ is a subgroup, $`(c\tau c)^{-1}\in I_{A^c}`$. As $`P^\ast\in S`$, the pair $`P^\ast,A^c`$ witnesses that $`(c\tau c)^{-1}\in\bigcup_{A\mid S}I_A`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L258-L260)

```lean
lemma idOrConjInv_mem_inertiaAbove {A : ClosurePlace} {P S τ} (hA : IsPlaceOver A P) (hτ :
  τ ∈ inertiaGroup Gal(Ω/E) A) (h : P ∈ S ∧ star P ∈ S) b : idOrConjInv b τ ∈ inertiaAbove S :=
  b.rec ⟨_, h.2, _, hA.conjPlace_star, inv_mem hτ.conjPlace_conjGal⟩ ⟨P, by tauto⟩
```
