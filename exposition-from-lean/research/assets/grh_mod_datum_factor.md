---
type: lemma
title: "Compatibility of the Weil datum with reduction between moduli"
status: draft
source:
  kind: note
depends_on: [grh_proj_on_vac_elem, grh_name_box_indicator, grh_name_union, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_mod_datum, grh_vec_to_mat, grh_weil_data, grh_space_2, grh_real_heis, grh_modulus_lift_fn, grh_name, grh_proj_on, grh_vac_elem, grh_integrated, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modDatum_factor"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "121-127"
  statement_hash: "2e40c5fb1aca"
  proof_hash: "364e451d109e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, respectively. Each space is equipped with an invertible adelic frame in which its Gram matrix is the corresponding sign diagonal at every infinite place and the identity at the finite places.

Let $`\mathfrak m,\mathfrak m'`$ be moduli of $`E`$, meaning nonzero ideals of $`\mathcal O_E`$ relatively prime to their respective complex conjugates. Suppose $`\mathfrak m'\subseteq\mathfrak m`$, and write $`q:\mathcal O_E/\mathfrak m'\to\mathcal O_E/\mathfrak m`$ for the canonical quotient map and $`q_*`$ for its entrywise action on $`n'\times n`$ matrices. For every function $`\Psi:\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ and every $`v`$ in the real Heisenberg vacuum model for the signs $`\varepsilon(w,i,j)=s'(i)s(j)`$ on the index set $`I=V_E^\infty\times(n'\times n)`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, one has, in the adelic Weil model $`\mathcal S(\mathrm{Hom}(S,T))`$,

```math
\bigl(v\otimes(\Psi\circ q_*)\otimes\varphi^\circ\bigr)_{\mathfrak m'}
=
\bigl(v\otimes\Psi\otimes\varphi^\circ\bigr)_{\mathfrak m}.
```

Here $`(v\otimes\Psi\otimes\varphi^\circ)_{\mathfrak m}`$ is the [modulus datum](../definitions/grh_mod_datum.md) for $`S`$, $`T`$ and the modulus $`\mathfrak m`$. The real vacuum model consists of the complex-valued integrable functions on $`\mathbb C^I`$ satisfying the pointwise reproducing identity for the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ with Gaussian vacuum $`x\mapsto\exp(-\|x\|^2/2)`$, with Lebesgue measure scaled by $`\pi^{-|I|}`$.

## Proof

Put $`V=\mathrm{Hom}(S,T)`$ and $`J=n'\times n`$. Write $`A=\mathrm{places}(\mathfrak m)`$ and $`B=\mathrm{places}(\mathfrak m')`$ for the sets of finite places dividing the two moduli, and put $`D=B\setminus A`$. By definition, a place belongs to $`A`$ when its prime ideal contains $`\mathfrak m`$. It then also contains $`\mathfrak m'`$, so $`A\subseteq B`$. Thus $`A\cap D=\varnothing`$ and $`A\cup D=B`$. Since $`\mathfrak m'`$ is a modulus, membership of a place in $`B`$ excludes membership of its conjugate in $`B`$. Consequently both $`B`$ and its subset $`D`$ are disjoint from their conjugates.

For a set $`C`$ of finite places let $`e_C`$ be the finite adele with components $`1`$ on $`C`$ and $`0`$ elsewhere. Let $`\mathbf 1_{\Lambda_D}`$ be the indicator of the integral box for $`D`$, so it is the indicator that every coordinate of a finite adelic vector is integral at every place of $`D`$. Write $`F=\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$ and $`F'=\mathrm{infl}_{\mathfrak m'}(\Psi\circ q_*\circ\mathrm{vec}^{-1})`$, both functions on $`\mathbb A_{E,f}^{J}`$, where $`\mathrm{infl}`$ is the [inflation of residue functions](../definitions/grh_modulus_lift_fn.md) and $`\mathrm{vec}^{-1}`$ is the [matrix of a function on index pairs](../definitions/grh_vec_to_mat.md). We claim that

```math
F'=F\,\mathbf 1_{\Lambda_D}.
```

Indeed, for $`x=(x_k)_{k\in J}`$ the condition that $`e_Cx_k`$ belong to the ring $`\widehat{\mathcal O}_E`$ of everywhere integral finite adeles for every $`k`$ is exactly coordinatewise integrality of $`x`$ at the places of $`C`$, by membership in the integral box and integrality of the product with the idempotent of a set of places. If $`x`$ fails this condition on $`B`$, then $`F'(x)=0`$ by the pointwise formula for $`\mathrm{infl}_{\mathfrak m'}`$. Since $`B=A\cup D`$, the condition fails on $`A`$ or on $`D`$, so $`F(x)=0`$ or $`\mathbf 1_{\Lambda_D}(x)=0`$.

Now suppose $`x`$ is integral at every place of $`B`$. For every $`k\in J`$, both $`e_Bx_k`$ and $`e_Ax_k`$ lie in $`\widehat{\mathcal O}_E`$. Denote the reduction maps on that ring by $`\mathrm{red}_{\mathfrak m'}`$ and $`\mathrm{red}_{\mathfrak m}`$. Then

```math
q\bigl(\mathrm{red}_{\mathfrak m'}(e_Bx_k)\bigr)
=\mathrm{red}_{\mathfrak m}(e_Bx_k)
=\mathrm{red}_{\mathfrak m}(e_Ax_k).
```

The first equality is the compatibility of reduction with the quotient map $`q`$. The second holds because reduction modulo a modulus depends only on the components at its dividing places, and both idempotents have component $`1`$ at every place of $`A`$ by the coordinates of a finite adele idempotent. As $`\mathrm{vec}^{-1}`$ puts the coordinate $`(i,j)`$ in the matrix entry $`(i,j)`$, the two residue matrices passed to $`\Psi`$ in the lift formulas agree entrywise. Hence $`F'(x)=F(x)`$, and $`\mathbf 1_{\Lambda_D}(x)=1`$. This proves the claimed function identity.

Write $`\mathcal N_C(G)`$ for the [naming map](../definitions/grh_name.md) on $`V`$ with place set $`C`$ and function $`G`$, $`P^D_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md) on $`V`$ at $`D`$, and $`\varphi^\circ_V`$ for the [vacuum vector](../definitions/grh_vac_elem.md) of $`V`$. Because $`J=n'\times n`$ is finite, $`\mathfrak m`$ is a modulus with dividing places $`A`$, and $`F=\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$ is the lift of a function $`(\mathcal O_E/\mathfrak m)^J\to\mathbb C`$, part 6 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md) shows that $`F`$ is Schwartz–Bruhat above $`A`$. Likewise, part 2 of [the same result](grh_weil_model_complete_schwartz_bruhat.md) shows that the box indicator $`\mathbf 1_{\Lambda_D}`$ on $`\mathbb A_{E,f}^J`$ is Schwartz–Bruhat above $`D`$. Since $`A`$ and $`D`$ are disjoint and their union $`B`$ is disjoint from its conjugate, the [composition of naming operators for disjoint sets of places](grh_name_union.md) gives

```math
\mathcal N_B(F')\varphi^\circ_V=\mathcal N_B(F\,\mathbf 1_{\Lambda_D})\varphi^\circ_V=\mathcal N_A(F)\bigl(\mathcal N_D(\mathbf 1_{\Lambda_D})\varphi^\circ_V\bigr).
```

Since $`D`$ is disjoint from its conjugate, [the integral-box indicator names the adelic projection](grh_name_box_indicator.md): $`\mathcal N_D(\mathbf 1_{\Lambda_D})=P^D_V`$. Since [the projection fixes the vacuum vector](grh_proj_on_vac_elem.md), $`P^D_V\varphi^\circ_V=\varphi^\circ_V`$. Thus $`\mathcal N_B(F')\varphi^\circ_V=\mathcal N_A(F)\varphi^\circ_V`$. Applying the same [integrated Heisenberg operator](../definitions/grh_integrated.md) $`I_V(v)`$ to both sides yields the claimed equality by the definition of the modulus datum.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L121-L127)

```lean
/-- If the ideal 𝔪′ is contained in 𝔪, the datum modulo 𝔪′ given by the pullback of Ψ under
reduction to O_E/𝔪 and by v equals the datum modulo 𝔪 given by Ψ and v. -/
lemma modDatum_factor {𝔪'} h Ψ v : modDatum S T 𝔪' (Ψ <| ·.map (factor h)) v =
  modDatum S T 𝔪 Ψ v := by
  rw [eq_comm, modDatum, ← projOn_vacElem, ← name_boxIndicator, ← name_union,
    Set.union_sdiff_cancel]
  congr with; simp [mem_integralBox, idem_mul_mem_Ô]; split_ifs
  rcongr; simp [vecToMat]; apply reduction_congr; simp [idem_apply]
  repeat grind [not_le_star, places]
```
