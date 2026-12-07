---
type: lemma
title: "Triviality of rational unitary stabilizers at a chosen congruence level"
status: draft
source:
  kind: note
depends_on: [grh_class_aut_eq_bot, grh_finrank_eq_two_mul_card_infinite_place, lib_cyclotomic_galois_group]
uses_definitions: [grh_stably_unram, grh_shape_k, grh_std_space_2, grh_level_of_2, grh_reduce_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.eq_one_of_reduceAt_eq_one"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "170-176"
  statement_hash: "d30b51890a24"
  proof_hash: "c15ca72dbf46"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a complex embedding inducing that place. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$. Let $`n`$ be a finite index set with $`|n|\le |\kappa|`$.

Write $`U_n(E)`$ for the unitary group of the identity Hermitian form on $`E^n`$, $`G_f`$ for the unitary group of the identity form over the finite adeles $`\mathbb A_{E,f}`$ with the involution induced by CM conjugation, and $`\iota_f:U_n(E)\to G_f`$ for the standard finite adelic embedding. Put $`K_f=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles.

For any $`i\in\{0,1\}`$, $`\gamma\in U_n(E)`$, and $`y\in G_f`$, suppose that $`a=y^{-1}\iota_f(\gamma)y`$ lies in $`K_f`$. Suppose further that for every $`w\in \mathcal P_i`$, the set of chosen places of $`S`$ over the level prime $`g_i`$, the reduction of $`a`$ in $`\mathrm{GL}_n(k_w)`$ is the identity, where $`k_w`$ is the residue field at $`w`$. Then $`\gamma=I_n`$.

## Proof

Fix $`i`$, $`\gamma`$, and $`y`$ as in the statement. Let $`m=|n|`$, let $`f_E`$ be the number of infinite places of $`E`$, and let $`b`$ be the real scale of $`S`$. The family of places indexed by $`\mathcal P_i`$ is injective because its indexing map is the inclusion of a subset. Choose a primitive $`5040`$th root of unity $`\zeta\in E`$. The roots $`1`$ and $`\zeta`$ have coprime orders $`1`$ and $`5040`$, so the cyclotomic degree bound gives $`\varphi(5040)\varphi(1)\le [E:\mathbb Q]`$. In this case the bound follows from the [degree of the cyclotomic subfield](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_galois_group.md), since $`\mathbb Q(\zeta)\subseteq E`$ and $`[\mathbb Q(\zeta):\mathbb Q]=\varphi(5040)`$. As $`\varphi(5040)\varphi(1)=1152\ge 3`$, we have $`[E:\mathbb Q]\ge 3`$. Since $`E`$ is CM, it is totally complex, and the [degree of a totally complex number field](./grh_finrank_eq_two_mul_card_infinite_place.md) gives $`[E:\mathbb Q]=2f_E`$. Thus $`2f_E\ge 3`$, so the integer $`f_E`$ is at least $`2`$. The filling data give $`|\mathcal P_i|=f_E`$ and $`|k_w|=g_i`$ for every $`w\in \mathcal P_i`$.

The rank hypothesis and the bound $`|\kappa|\le b`$ give $`m\le |\kappa|\le b`$ in $`\mathbb R`$. Since $`b\ge 1000`$ by the filling data, we have $`b^8\ge 2^8>4`$ and $`b^2>0`$. Thus the lower bound $`b^{10}\le g_i`$ for the level prime yields

```math
(2m)^2\le 4b^2< b^{10}\le g_i.
```

Raising the strict inequality between the nonnegative endpoints to the positive integer power $`f_E`$ gives

```math
(2m)^{[E:\mathbb Q]}=\bigl((2m)^2\bigr)^{f_E}< g_i^{f_E}=\prod_{w\in \mathcal P_i}|k_w|.
```

The endpoints are integers, so this is also the strict inequality in $`\mathbb N`$ required by [the triviality of stabilizers at large congruence level](grh_class_aut_eq_bot.md). The argument allows $`m=0`$.

Let $`K\le G_f`$ be the subgroup of elements of $`K_f`$ whose reductions at all places in $`\mathcal P_i`$ are the identity. By the definitions of the simultaneous reduction $`\mathrm{red}_{\mathbf w}`$ and of the [congruence level attached to a family of places](../definitions/grh_level_of_2.md), this is the level obtained by taking the inverse image of the trivial subgroup under simultaneous reduction and mapping it into $`G_f`$. Put $`\Gamma_f=\iota_f(U_n(E))`$. Apply [the triviality of stabilizers at large congruence level](grh_class_aut_eq_bot.md) to the inclusion of $`\mathcal P_i`$ into the finite places and to this level $`K`$, using $`K\le K`$ for the level inclusion. The lemma gives

```math
\Gamma_f\cap yKy^{-1}=\{I_n\}.
```

The integrality and reduction hypotheses say exactly that $`a\in K`$. Hence $`\iota_f(\gamma)=yay^{-1}`$ belongs to $`yKy^{-1}`$, and it belongs to $`\Gamma_f`$ by definition. The triviality of the intersection gives $`\iota_f(\gamma)=I_n`$. Since $`\iota_f`$ preserves the identity and is injective, we conclude that $`\gamma=I_n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L170-L176)

```lean
/-- Freeness: for rank n ≤ |κ|, a rational element γ of the
standard unitary group U(n) is 1 if, for some finite adelic g, g⁻¹γg is integral and
congruent to 1 modulo every chosen place above the prime q_i. -/
lemma Filling.eq_one_of_reduceAt_eq_one [StablyUnram E] {n} [Fintype.{0} n] (hn : Fintype.card n ≤
  𝔰.k) i {γ g} hk (h : ∀ w : S.chosenPlaces i,
  Kf.reduceAt w ⟨g⁻¹ * (stdSpace E n).embFin γ * g, hk⟩ = 1) : γ = 1 := by
  apply (map_eq_one_iff _ Fact.out).1 ((classAut_eq_bot _ _ le_rfl g).le ⟨⟨_, rfl⟩, _, funext h,
    rfl⟩) <;> simp [S.chosenPlaces_q i, S.card_chosenPlaces, finrank_eq_two_mul_card_infinitePlace,
    pow_mul]; rify; gcongr
  grw [hn, ← le_levelPrime, ← k_le_b, ← S.ϱ_le_k.dest.choose_spec]; norm_cast; lia
```
