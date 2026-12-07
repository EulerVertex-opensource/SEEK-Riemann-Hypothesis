---
type: lemma
title: "Vanishing of a cocycle on inertia from vanishing at a tame generator"
status: draft
source:
  kind: note
depends_on: [grh_exists_apply_eq_nsmul]
uses_definitions: [grh_is_tame_generator_for, grh_z1, grh_is_pro_galois, grh_split_places, grh_root_pow_hom, grh_inertia_group, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitPlaces.apply_inertia_eq_zero"
  module: "Lib.ClassField.GreenbergWiles.SplitPrimeReciprocity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean"
  lines: "33-41"
  statement_hash: "f8e8ad291c45"
  proof_hash: "c36215edaa63"
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$ and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`G`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms such that $`G`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`G`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, the extension $`\Omega/K`$ is Galois, $`G`$ is a compact totally disconnected topological group, and every $`x\in\Omega`$ has open stabilizer. Let $`R`$ be a commutative ring and let $`m,N\in\mathbb N`$ with $`m\ne 0`$. Let $`\iota`$ be an index type, $`U`$ an open normal subgroup of $`G`$, $`A`$ a valuation subring of $`\Omega`$, and $`v`$ a finite place of $`K`$. Let $`V`$ be a discrete $`R`$-module with a continuous $`R`$-linear $`G`$-action $`\rho`$ and a $`\mathbb Z/m\mathbb Z`$-module structure on its underlying additive group. Fix $`I\subseteq G`$ and a [splitting datum](../definitions/grh_split_places.md) $`s\in\mathrm{Split}_\iota(m,N,I,U)`$.

The data $`s`$ require the mod-$`m`$ cyclotomic character to be trivial on $`U`$ and $`m\mid N`$. They give an injective family of finite places $`v_i`$ with $`N\notin\mathfrak p_{v_i}`$, valuation subrings $`A_i`$ above $`v_i`$, and elements $`\phi_i\in U`$ that stabilize $`A_i`$ and act on its residue field by the $`q_i`$-power map, where $`q_i=|\mathcal O_K/\mathfrak p_{v_i}|`$. Here $`\mathfrak p_w`$ denotes the prime ideal of the ring of integers corresponding to a finite place $`w`$. The set $`I`$ consists exactly of the elements lying in inertia at some valuation subring above a finite place $`w`$ with $`N\notin\mathfrak p_w`$ and $`w\notin\{v_i:i\in\iota\}`$. At every valuation subring above any finite place $`w`$ with $`N\notin\mathfrak p_w`$, the inertia subgroup is contained in $`U`$. For every intermediate field $`F`$ of $`\Omega/K`$ that is a number field and is contained in $`\Omega^U`$, the principal finite ideles and the finite ideles of $`F`$ with unit components at every finite place $`w`$ satisfying $`N\notin\mathfrak p_w`$ together generate the full finite idele group of $`F`$.

Suppose $`A`$ lies above $`v`$, meaning that the elements of $`\mathcal O_K`$ whose images have $`A`$-valuation below $`1`$ are exactly the elements of $`\mathfrak p_v`$. For $`i\in\iota`$ and $`\gamma,\tau\in G`$, suppose $`v_i=v`$ and $`\gamma`$ is a [tame generator](../definitions/grh_is_tame_generator_for.md) at $`A_i`$ for the exponent $`m`$. The latter means that $`\gamma`$ belongs to the inertia subgroup $`I_{A_i}`$ and there exist $`\pi\in K^\times`$ and $`y\in\Omega^\times`$ such that $`\pi`$ is a uniformizer for the valuation of $`A_i`$ restricted to $`K`$, $`y^m=\pi`$ under the chosen embedding, and $`\gamma(y)/y=\zeta_m`$, where $`\zeta_m=\zeta_m^{1}`$ is the image of $`1`$ under the [chosen embedding](../definitions/grh_root_pow_hom.md) $`k\mapsto\zeta_m^{k}`$ of $`\mathbb Z/m\mathbb Z`$ into $`\Omega^\times`$. In the uniformizer condition, an element of $`K`$ has valuation below $`1`$ exactly when its valuation is at most that of $`\pi`$. Inertia at a valuation subring consists of elements stabilizing the subring and acting trivially on its residue field.

Let $`z\colon G\to V`$ be a continuous $`1`$-cocycle for $`\rho`$, so $`z(ab)=z(a)+\rho(a)z(b)`$ for all $`a,b\in G`$. If $`U`$ acts trivially on $`V`$, $`z(\gamma)=0`$, and $`\tau\in I_A`$, then $`z(\tau)=0`$.

## Proof

Set $`B=A_i`$. The field $`\Omega`$ is algebraic over $`K`$, and $`A`$ and $`B`$ lie over the same finite place because $`v_i=v`$. By Galois transitivity on valuation subrings above a finite place, choose $`g\in G`$ with $`g\cdot A=B`$. Inertia consists of the $`1`$-Frobenius elements, so conjugation of Frobenius elements gives $`\sigma=g\tau g^{-1}\in I_B`$.

Since $`N\notin\mathfrak p_{v_i}`$ and $`B`$ lies over $`v_i`$, the inertia condition required of the splitting datum gives $`I_B\subseteq U`$. For $`a,b\in I_B`$, triviality of the $`U`$-action gives $`\rho(a)z(b)=z(b)`$. The cocycle identity therefore gives $`z(ab)=z(a)+z(b)`$. Also, $`z`$ is locally constant on $`G`$ because it is continuous and each singleton in $`V`$ is open.

The image of $`m`$ in $`\mathcal O_K`$ lies outside $`\mathfrak p_{v_i}`$. Indeed, $`m\mid N`$ gives $`N=md`$ for some $`d\in\mathbb N`$, so membership of the image of $`m`$ in this ideal would imply membership of the image of $`N`$. We can thus apply [the fact that images of inertia elements are natural multiples of the image of a tame generator](grh_exists_apply_eq_nsmul.md) at $`B`$ over $`v_i`$, with locally constant function $`z`$, tame generator $`\gamma`$, and inertia element $`\sigma`$. The lemma applies because $`V`$ is a $`\mathbb Z/m\mathbb Z`$-module and $`z`$ is additive on products of inertia elements. It gives $`c\in\mathbb N`$ with $`z(\sigma)=c\cdot z(\gamma)=0`$, where $`c\cdot z(\gamma)`$ is repeated addition.

Finally, $`\tau=g^{-1}\sigma g`$ and $`\sigma\in U`$, so $`\rho(\sigma)`$ fixes $`z(g)`$. Applying the cocycle identity twice gives
```math
z(\tau)=z(g^{-1})+\rho(g^{-1})z(\sigma)+\rho(g^{-1})\rho(\sigma)z(g)
=\rho(g^{-1})z(\sigma).
```
Indeed, $`z(1)=0`$ by the cocycle identity at $`(1,1)`$, and the identity at $`(g^{-1},g)`$ gives $`z(g^{-1})+\rho(g^{-1})z(g)=0`$. This is the conjugation formula for a cocycle under a fixed-point condition with conjugating element $`g^{-1}`$. Since $`z(\sigma)=0`$, it follows that $`z(\tau)=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean#L33-L41)

```lean
lemma SplitPlaces.apply_inertia_eq_zero (h : IsPlaceOver A v) {i γ τ} (k : s.v i = v) (hγ :
  IsTameGeneratorFor m (s.valRing i) γ) (z : Z1
  V.ρ) (t : V.TrivialOn U.1.1) (e : z.1 γ = 0) (hτ : τ ∈ inertiaGroup G A) : z.1 τ = 0 := by
  obtain ⟨⟨g, k⟩, d⟩ := h.exists_smul G (k ▸ s.isPlaceOver i),
    (t · <| s.inertiaGroup_le (s.level_notMem i) (s.isPlaceOver i) ·)
  have j := k ▸ hτ.conj g
  cases hγ.exists_apply_eq_nsmul (s.isPlaceOver i) (s.level_notMem i ∘ Ideal.mem_of_dvd _
    s.dvd_level.natCast) j _ (z.2.1.1 · (by simp)) (by grind [z.2.2])
  simpa [← mul_assoc, *] using cocycle_conj_eq_smul (a := V.ρ) z.2.2 (d _ j (z.1 g⁻¹⁻¹))
```
