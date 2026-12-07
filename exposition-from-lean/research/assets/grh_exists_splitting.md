---
type: lemma
title: "Existence of a hyperbolic splitting with a prescribed isotropic frame"
status: draft
source:
  kind: note
depends_on: [lib_hermitian_isotropic_hyperbolic_splitting, grh_space_landherr, grh_space_witt, grh_gram_at_point_eq_map]
uses_definitions: [grh_space_2, grh_splitting, grh_to_adele_2, grh_std_form_2, grh_splitting_of_gram, grh_hyp_sum, grh_signed_space, grh_weil_data, grh_hyp_signs]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Space.exists_splitting"
  module: "Lib.Weil.MixedModel.AdaptedSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdaptedSplitting.lean"
  lines: "65-84"
  statement_hash: "b184cc88a88b"
  proof_hash: "6b6fdabdbb17"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place inducing that place, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`q`$ and $`p`$ be finite index sets and let $`s:q\to\mathbb Z^\times=\{+1,-1\}`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,q,s)`$. For any finite index set $`a`$ and sign function $`t`$, such a space $`W`$ for $`(E,a,t)`$ consists of a matrix $`J_W`$ over $`E`$ and a point $`x_W\in\mathrm{GL}_a(\mathbb A_E)`$ such that $`x_W^*J_{W,\mathbb A}x_W`$ is $`\mathrm{diag}(t)`$ at each infinite place and the identity at the finite places. Here $`J_{W,\mathbb A}`$ is the entrywise adelic image of $`J_W`$, and $`*`$ denotes conjugate transpose.

Suppose $`k\in\mathrm{Mat}_{q\times p}(E)`$ has a left inverse over $`E`$ and satisfies $`k^*J_Vk=0`$. Then there exist $`m\in\mathbb N`$, a sign function $`s_0:[m]\to\mathbb Z^\times`$, a space $`V_0`$ for $`(E,[m],s_0)`$, and a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_p(V,V_0)`$ with $`k_D=k`$. Explicitly, $`[m]=\{0,\ldots,m-1\}`$, and the splitting consists of matrices $`k_D,l_D\in\mathrm{Mat}_{q\times p}(E)`$ and $`i_D\in\mathrm{Mat}_{q\times[m]}(E)`$ satisfying

```math
k_D=k,\qquad k_D^*J_Vk_D=0,\qquad l_D^*J_Vl_D=0,\qquad l_D^*J_Vk_D=I_p,
```

```math
i_D^*J_Vi_D=J_{V_0},\qquad i_D^*J_Vk_D=0,\qquad i_D^*J_Vl_D=0,\qquad |q|=m+2|p|.
```

## Proof

Write $`J=J_V`$, $`n_\pm=|\{i\in q:s(i)=\pm1\}|`$, and $`h(u,v)=v^*Ju`$ on $`E^q`$. Since $`x_V^*J_{\mathbb A}x_V`$ is Hermitian and invertible, $`J`$ is Hermitian and invertible, so $`h`$ is a nondegenerate Hermitian form.

**Step 1: the signature allows $`p`$ hyperbolic planes.** The columns of $`k`$ are linearly independent, because $`k`$ has a left inverse, and they span a totally isotropic subspace, because $`k^*Jk=0`$. By [the hyperbolic splitting of a totally isotropic subspace](../library/scharlau_quadratic_hermitian_forms/assets/lib_hermitian_isotropic_hyperbolic_splitting.md), this subspace lies in a hyperbolic subspace $`H`$ of dimension $`2|p|`$ with $`E^q=H\perp H^\perp`$ and $`H^\perp`$ nondegenerate. Fix an infinite place $`w`$. Through $`\Phi_w`$, the form $`h`$ becomes a Hermitian form on $`\mathbb C^q`$ equivalent to $`\mathrm{diag}(s)`$, because $`x_{V,w}^*\Phi_w(J)x_{V,w}=\mathrm{diag}(s)`$. So it has signature $`(n_+,n_-)`$. The hyperbolic subspace $`H\otimes_{E,\Phi_w}\mathbb C`$ has signature $`(|p|,|p|)`$, so by Sylvester's law of inertia $`|p|\le n_+`$ and $`|p|\le n_-`$.

**Step 2: a model space with the right signs.** Put $`m=|q|-2|p|\ge0`$. Choose injections $`p\hookrightarrow s^{-1}(1)`$ and $`p\hookrightarrow s^{-1}(-1)`$ and a bijection of $`[m]`$ with the complement of their images. Together these give a bijection $`e\colon(p\sqcup p)\sqcup[m]\to q`$, and we put $`s_0=s\circ e|_{[m]}`$. Then $`s\circ e=s_p^\pm\sqcup s_0`$, with $`s_p^\pm`$ the [hyperbolic signs](../definitions/grh_hyp_signs.md). Let $`V_0=I_{s_0}`$ be the [signed diagonal space](../definitions/grh_signed_space.md), a space for $`(E,[m],s_0)`$, and let $`\mathbb H_p\oplus V_0`$ be the [orthogonal sum with the hyperbolic space](../definitions/grh_hyp_sum.md). Its signs are $`s_p^\pm\sqcup s_0`$. Transporting its Gram matrix and frame along $`e`$ (permuting rows and columns) gives a space $`W`$ for $`(E,q,s)`$ with Gram matrix $`J_W=P_eJ_{\mathbb H_p\oplus V_0}P_e^{\mathsf T}`$, where $`P_e`$ is the permutation matrix of $`e`$.

**Step 3: a splitting over $`V_0`$.** By [the Hasse principle for spaces with standard adelic frames](grh_space_landherr.md) (the Weil datum supplies the primitive $`5040`$th root of unity it needs), there is $`a\in\mathrm{GL}_q(E)`$ with $`a^*Ja=J_W`$. Put $`M=aP_e`$, an $`q\times((p\sqcup p)\sqcup[m])`$ matrix with
```math
M^*JM=J_{\mathbb H_p\oplus V_0}=\begin{pmatrix}0&I_p&0\\I_p&0&0\\0&0&J_{V_0}\end{pmatrix},\qquad |q|=m+2|p| .
```
The [splitting attached to this Gram matrix](../definitions/grh_splitting_of_gram.md) is a splitting $`D_M\in\mathrm{Spl}_p(V,V_0)`$ with frames $`k_M,l_M,i_M`$.

**Step 4: moving the isotropic frame to $`k`$.** The matrix $`k_M`$ has the left inverse $`l_M^*J`$, since $`l_M^*Jk_M=I_p`$, and $`k`$ has a left inverse by hypothesis. Moreover $`k_M^*Jk_M=0=k^*Jk`$. By [Witt's theorem for spaces with an adelic point](grh_space_witt.md) there is $`u\in\mathrm{GL}_q(E)`$ with $`u^*Ju=J`$ and $`uk_M=k`$. Since $`u`$ preserves $`J`$, the triple $`(k_D,l_D,i_D)=(uk_M,ul_M,ui_M)`$ satisfies the same six Gram identities as $`(k_M,l_M,i_M)`$, together with $`|q|=m+2|p|`$. So it is a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_p(V,V_0)`$, and $`k_D=k`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdaptedSplitting.lean#L65-L84)

```lean
/-- Every q×p matrix k over E with a left inverse and k*Jk = 0, J the Gram matrix of V, is the
isotropic frame k of a splitting of V over some space V₀. -/
lemma Space.exists_splitting {s p} [Fintype.{0} p] (V : Space E q s) {k} (hk : HasLeftInv k)
    (h : kᴴ * V.J * k = 0) : ∃ m s₀ V₀ D, (D : V.Splitting (V₀ : Space E (Fin m) s₀) p).k = k := by
  let X := (V.x⁻¹.1 * k.map toAdele).map (evalInf ofNonempty)
  have hc ε : p ↪ s ⁻¹' {ε} := (Function.Embedding.truncOfCardLE (by
    trans X.rank; simpa [X, ← Matrix.map_mul, hk.choose_spec] using
      ((hk.choose.map toAdele * V.x.1).map (evalInf ofNonempty)).rank_mul_le_right X
    grw [← rank_conjTranspose_mul_self, show Xᴴ * X = ε • Xᴴ * (signMatrix s + ↑ε) * X by
      fin_cases ε <;> simpa [-conjTranspose_map_toAdele, X, h, stdForm] using!
        congr($(V.gram_at_point_eq_map k k).map (evalInf _)), rank_mul_le_left, rank_mul_le_right]
    erw [diagonal_add, rank_diagonal]
    simp_all [↓card_subtype_mono, LE.le, not_imp_comm])).out
  let e := ((((hc 1).sumMap (hc (-1))).trans (.sumSet (.preimage s (by simp)))
    ).toEquivRange.sumCongr (equivFin _).symm).trans (.sumCompl _)
  have D := splittingOfGram _ ((Equiv.symm_apply_eq _).2 (V.landherr
    ((hypSum p (signedSpace E (s ∘ e ∘ .inr))).reindex e (by
    simp [↓e.comp_symm_eq, funext_iff, e]
    exact ⟨fun a ↦ (hc 1 a).2.symm, fun b ↦ (hc (-1) b).2.symm⟩))).choose_spec)
    (by simp +arith [← card_congr e])
  exact ⟨_, _, _, splittingOfGram _ ((U.gram_invariant ..).trans D.gram_eq_hypSum) D.card_eq,
    (V.witt ⟨_, D.gram_lk⟩ hk (h ▸ D.gram_kk)).choose_spec⟩
```
