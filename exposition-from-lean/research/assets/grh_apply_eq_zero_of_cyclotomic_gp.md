---
type: lemma
title: "Vanishing of crystalline cocycles at elements acting trivially in a cyclotomic representation"
status: draft
source:
  kind: note
depends_on: [lib_bloch_kato_h1f_tate_twists, grh_crys_cocycles_eventually_eq_pow_smul, lib_colmez_bcris_into_bmax, grh_period_ring_actions, lib_continuity_galois_action_cp_cyclotomic]
uses_definitions: [lib_amax_bmax, grh_crys_cocycles, grh_is_pot_crys, grh_t_period, grh_over_gp, lib_bloch_kato_finite_local_condition]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "crysCocycles.apply_eq_zero_of_cyclotomicGp"
  module: "Lib.PadicHodge.BlochKato.BlochKato"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/BlochKato/BlochKato.lean"
  lines: "117-136"
  statement_hash: "f3261c43a33d"
  proof_hash: "9f44fdb04fa2"
---

## Statement

Let $`p`$ be prime, let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ with open image. Write $`\chi\colon\Gamma\to\mathbb Z_p^\times`$ for the $`p`$-adic cyclotomic character composed with $`j`$. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra and $`T`$ an $`R`$-module with a compatible $`\mathbb Z_p`$-module structure that is finite free over $`\mathbb Z_p`$. Let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$.

Let $`a\in\mathbb N`$ and suppose that $`\rho(g)x=\chi(g)^{-a}x`$ for every $`g\in\Gamma`$ and $`x\in T`$, where the power is taken in $`\mathbb Z_p^\times`$ and acts through $`\mathbb Z_p`$. Let $`c\in Z^1_f(T)`$ be a [crystalline cocycle](../definitions/grh_crys_cocycles.md), meaning that there is a $`Y\in B\otimes_{\mathbb Z_p}T`$ such that $`1\otimes c(g)=gY-Y`$ for every $`g\in\Gamma`$. Here $`B=B_{\mathrm{cris}}=B^+[1/\mu]`$ is the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) (Colmez's $`B_{\max}`$), with $`B^+=A_{\max}[1/p]`$, and $`g`$ acts on the tensor product through $`j(g)`$ on $`B`$ and $`\rho(g)`$ on $`T`$.

Let $`s\in\Gamma`$ satisfy $`\rho(s)=\mathrm{id}_T`$. Suppose that if $`a=0`$, then $`j(s)`$ lies in inertia, that is, $`(j(s),0)`$ is a Weil pair: $`j(s)^{-1}`$ stabilizes the valuation ring of $`\overline{\mathbb Q}_p`$ and induces the identity on its residue field. Then $`c(s)=0`$.

## Proof

By [Bloch–Kato groups](../library/bloch_lfunctions_tamagawa_numbers/assets/lib_bloch_kato_h1f_tate_twists.md) $`H^1_f`$ of nonpositive Tate twists, after $`c`$ is pushed down to a Galois group. We may assume $`T\neq0`$. The image $`j(\Gamma)`$ is open, hence closed, in $`G_p`$, so $`j(\Gamma)=G_K`$ for a finite extension $`K`$ of $`\mathbb Q_p`$. Let $`\chi_K`$ be the cyclotomic character of $`G_K`$, so that $`\chi=\chi_K\circ j`$. Fix a witness $`Y`$ for $`c`$ and a $`\mathbb Z_p`$-basis $`e_1,\dots,e_d`$ of $`T`$, and write $`c=\sum_ic_ie_i`$ and $`Y=\sum_iY_i\otimes e_i`$. Since $`\rho(g)`$ is the scalar $`\chi(g)^{-a}`$ and $`B\otimes_{\mathbb Z_p}T=\bigoplus_iB\otimes e_i`$, the defining identity reads $`c_i(g)=\chi(g)^{-a}\,j(g)Y_i-Y_i`$ in $`B`$, with $`\mathbb Z_p\subseteq B`$. Thus $`c_i=\bar c_i\circ j`$, where

```math
\bar c_i(h)=\chi_K(h)^{-a}\,hY_i-Y_i\qquad(h\in G_K)
```

is a cocycle of $`G_K`$ with values in $`\mathbb Z_p\subseteq\mathbb Q_p(-a)`$: indeed, since $`j(\Gamma)=G_K`$, every $`h\in G_K`$ equals $`j(g)`$ for some $`g\in\Gamma`$, giving $`\bar c_i(h)=c_i(g)\in\mathbb Z_p\subseteq B`$, and $`\bar c_i(h_1h_2)=\chi_K(h_1)^{-a}\bar c_i(h_2)+\bar c_i(h_1)`$ because $`h_1`$ acts $`\mathbb Z_p`$-linearly on $`B`$ and fixes $`\bar c_i(h_2)\in\mathbb Z_p`$.

To see that $`\bar c_i\colon G_K\to\mathbb Z_p\subseteq\mathbb Q_p(-a)`$ is continuous, we first check that $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md). By the [chosen de Rham period](../definitions/grh_t_period.md), there is $`t_A\in A_{\max}`$ which is a unit multiple of $`\mu_A p`$ in $`A_{\max}`$ and satisfies $`g\cdot t_A=\chi_{\mathrm{cyc}}(g)t_A`$ for all $`g\in G_p`$, where $`\chi_{\mathrm{cyc}}`$ is the cyclotomic character of $`G_p`$. Let $`t_B`$ be the image of $`t_A`$ in $`B=B^+[1/\mu_A]`$; since $`p`$ and $`\mu_A`$ are inverted in $`B`$, $`t_B\in B^\times`$, and by $`G_p`$-equivariance of $`A_{\max}\to B^+`$ ([Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), parts 4, 7, and 8) and of localization to $`B`$, we have $`j(g)\cdot t_B=\chi(g)t_B`$ for all $`g\in\Gamma`$. Hence $`t_B^a\in B^\times`$ satisfies $`j(g)\cdot t_B^a=\chi(g)^at_B^a`$. For every $`x\in T`$ and $`g\in\Gamma`$, the $`\mathbb Z_p`$-linearity of the actions gives $`(j(g)\otimes\rho(g))(t_B^a\otimes x)=(\chi(g)^at_B^a)\otimes(\chi(g)^{-a}x)=t_B^a\otimes x`$. Thus $`t_B^a\otimes x`$ is fixed by all of $`\Gamma`$, so $`1\otimes x=t_B^{-a}(t_B^a\otimes x)`$ lies in the $`B`$-span of the fixed periods, showing that $`\rho`$ is potentially crystalline.

Since $`\Gamma`$ is a [group](../definitions/grh_over_gp.md) over $`G_p`$ with $`T`$ finite free over $`\mathbb Z_p`$ and $`c\in Z^1_f(T)`$, [crystalline cocycles are divisible by any power](grh_crys_cocycles_eventually_eq_pow_smul.md) of $`p`$ near the identity supplies for every $`m\in\mathbb N`$ a neighbourhood $`U_m`$ of $`1`$ in $`G_p`$ such that $`c(g)\in p^mT`$ whenever $`g\in\Gamma`$ and $`j(g)\in U_m`$. Writing $`c(g)=\sum_i c_i(g)e_i`$ in the $`\mathbb Z_p`$-basis $`(e_i)`$, it follows that $`c_i(g)\in p^m\mathbb Z_p`$ for all such $`g`$. Because $`G_K=j(\Gamma)`$ is open in $`G_p`$, $`V_m=U_m\cap G_K`$ is a neighbourhood of $`1`$ in $`G_K`$ (with the subspace topology), and every $`u\in V_m`$ is of the form $`j(g)`$ with $`j(g)\in U_m`$, so $`\bar c_i(u)=c_i(g)\in p^m\mathbb Z_p`$. For any $`h_0\in G_K`$ and $`m\in\mathbb N`$, the set $`h_0V_m`$ is a neighbourhood of $`h_0`$ in the topological group $`G_K`$, and for $`h=h_0u\in h_0V_m`$ ($`u\in V_m`$) the cocycle law gives $`\bar c_i(h)-\bar c_i(h_0)=\chi_K(h_0)^{-a}\bar c_i(u)\in p^m\mathbb Z_p`$ since $`\chi_K(h_0)^{-a}\in\mathbb Z_p^\times`$. As $`\{p^m\mathbb Z_p\}_{m\in\mathbb N}`$ is a neighbourhood basis of $`0`$ in $`\mathbb Z_p`$ and $`\mathbb Z_p\hookrightarrow\mathbb Q_p`$ is continuous, $`\bar c_i\colon G_K\to\mathbb Z_p\subseteq\mathbb Q_p(-a)`$ is continuous.

Finally, write $`B_{\mathrm{cris}}^{\mathrm{Fon}}`$ for Fontaine's crystalline period ring. By [the crystalline period ring embeds equivariantly](../library/colmez_theorie_iwasawa_representations/assets/lib_colmez_bcris_into_bmax.md) into $`B_{\max}`$, Frobenius $`\varphi`$ maps $`B=B_{\max}`$ into $`B_{\mathrm{cris}}^{\mathrm{Fon}}\subset B_{\max}`$ and commutes with the $`G_p`$-action; moreover $`\varphi`$ is a ring endomorphism fixing $`\mathbb Z_p`$ (as Witt-vector Frobenius fixes $`\mathbb Z_p=W(\mathbb F_p)\subset A_{\inf}`$ and $`A_{\inf}\to B^+`$ intertwines $`\varphi`$ by [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), parts 2 and 5). Setting $`Z_i=\varphi(Y_i)\in B_{\mathrm{cris}}^{\mathrm{Fon}}`$ and applying $`\varphi`$ to $`\bar c_i(h)=\chi_K(h)^{-a}\,hY_i-Y_i`$ gives $`\bar c_i(h)=\chi_K(h)^{-a}\,hZ_i-Z_i`$ in $`B_{\mathrm{cris}}^{\mathrm{Fon}}`$ for all $`h\in G_K`$. Since $`G_K`$ acts continuously on $`\mathbb Q_p(-a)`$ by [continuity of the cyclotomic character](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_cp_cyclotomic.md) (part 2), the element $`Z_i\otimes 1\in B_{\mathrm{cris}}^{\mathrm{Fon}}\otimes_{\mathbb Q_p}\mathbb Q_p(-a)`$ witnesses that the continuous cocycle $`\bar c_i`$ represents a class in $`H^1_f(K,\mathbb Q_p(-a))`$ by [the Bloch–Kato finite local condition](../library/bloch_lfunctions_tamagawa_numbers/definitions/lib_bloch_kato_finite_local_condition.md) $`H^1_f`$ (equivalently, by the relation of [crystalline cocycles](../definitions/grh_crys_cocycles.md) to the standard definition, with witness $`Y_i\otimes 1\in B\otimes_{\mathbb Z_p}\mathbb Q_p(-a)`$).

If $`a>0`$, this group is zero by item 1 of the cited theorem. So $`\bar c_i(h)=(\chi_K(h)^{-a}-1)x_i`$ for some $`x_i\in\mathbb Q_p`$, and with $`x=\sum_ix_ie_i\in T\otimes\mathbb Q_p`$ we get $`c(g)=\rho(g)x-x`$ in $`T\otimes\mathbb Q_p`$. Since $`\rho(s)=\mathrm{id}_T`$ and $`T\to T\otimes\mathbb Q_p`$ is injective, $`c(s)=0`$.

If $`a=0`$, then $`G_K`$ acts trivially, $`\bar c_i`$ is a continuous homomorphism $`G_K\to\mathbb Q_p`$, and it equals its own class. By item 2 of the cited theorem it vanishes on $`I_K`$. The Weil pair hypothesis says that $`j(s)^{-1}`$ stabilizes the valuation ring of $`\overline{\mathbb Q}_p`$ and acts trivially on its residue field. So $`j(s)`$ lies in the inertia subgroup of $`G_p`$, and as $`j(s)\in G_K`$, it lies in $`I_K`$. Hence $`c_i(s)=\bar c_i(j(s))=0`$ for every $`i`$, and $`c(s)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/BlochKato/BlochKato.lean#L117-L136)

```lean
/-- Let Γ act on T, finite free over Z_p, through χ^(−a) with a ≥ 0. A crystalline cocycle c
vanishes at every s with ρ(s) = 1, provided j(s) lies in inertia when a = 0. -/
lemma crysCocycles.apply_eq_zero_of_cyclotomicGp {a : ℕ} (h : ∀ g x, ρ g x =
  (χ g ^ (-a : ℤ)).1 • x) {c}
  (hc : c ∈ crysCocycles ρ) {s} (e : ρ s = 1) (hs : a = 0 → IsWeilPair (toGp s) 0) : c s = 0 := by
  cases a
  -- a coordinate of `c` is `g y - y`; then `φ y - y` is invariant, so `y ∈ A_inf[1/p]`
  apply eval_apply_injective ℤ_[p]; ext l
  obtain ⟨y, e⟩ := by simpa [reindex_equiv (TensorProduct.rid ..).symm, tensorAction, crysCocycles,
    ← (TensorProduct.rid ..).apply_eq_iff_eq] using map hc (σ := .trivial ℤ_[p] ..) l (by simp [h])
  obtain ⟨⟨_, n, w, _⟩, ⟨a⟩, z, _⟩ := exists_witt_ratio (a :=
    frobEnd y - y) (ne 1) (nhds_one_le_map_nearOne Γ (by simp [← e]; simp [frobEnd])),
    BdR.exists_sub_mem_of_smul_sub_mem Γ 1 (x := y) fun g ↦ ⟨l (c g), by simp [← e]⟩
  have ⟨x, hx⟩ := Ainf.exists_frobEnd_sub_xi_pow_mul_eq 0 w
  have ⟨r, hr⟩ := @exists_padic_eq_of_frobEnd_fixed p _ (p ^ n * y - x) (by simp; grind) (p ^ n *
    (z + a) - x) (by aesop)
  simpa [-map_mul] using (congrArg _ ((algebraMap.coe_inj ..).1 (injective_BPlus_Bcris (by
    simpa [← e, mul_add, sub_sub_sub_comm] using! congr(toGp s • $hr - $hr).symm)) :
    ↑(p ^ n * l _) + x = _)).trans (toWittResidue_smul_of_isFrob (hs rfl) x)
  have ⟨t, n, x, E⟩ := IsPotCrys.exists_coboundary_eq_smul (isAdmissible_of_cyclotomicGp_zpow _ h)
    (by simp [mem_replicate, hasJumps_of_cyclotomicGp_zpow (ρ := overZp ρ) _ h _]) hc
  simpa [*] using congr(-$E s)
```
