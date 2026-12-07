---
type: lemma
title: "Weil representation intertwining under the adjoint coordinate change"
status: draft
source:
  kind: note
depends_on: [grh_std_omega_map, grh_on_hom_mul_vec, grh_flip_coords_apply, grh_g_mat_inv, grh_weil_multiplier_neg, grh_is_valuation_pair_ohat, grh_smith_normal_form, grh_v_det_saturating_elem, grh_upsilon_eq_prod_mul_of_v_eq]
uses_definitions: [grh_flip_coords, grh_space_hom, grh_pair_char, grh_upsilon_u1, grh_weil_multiplier, grh_fin_multiplier, grh_saturating_elem, grh_real_multiplier, grh_weil_data, grh_space_2, grh_std_form_2, grh_flip_idele, grh_std_map, grh_space_omega, grh_g_neg, grh_g_mat, grh_adelic_action, grh_chi_fin, grh_gl_multiplier, grh_sat, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "flipCoords_map_omega"
  module: "Lib.Weil.DualPair.Flip"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Flip.lean"
  lines: "45-56"
  statement_hash: "f7a1d8ae04f8"
  proof_hash: "bdeb2741017e"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for its adeles and finite adeles, and $`\widehat{\mathcal O}_E`$ for the subring of everywhere integral finite adeles. Let $`n`$ and $`a`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$ and $`t:a\to\{\pm1\}`$. Fix $`c\in\widehat{\mathcal O}_E^\times`$ with $`\bar c c=-1`$ in $`\mathbb A_{E,f}`$. Let $`V`$, $`W`$, and $`V'`$ be [framed Hermitian spaces](../definitions/grh_space_2.md) on $`a`$, $`n`$, and $`a`$ with signs $`t`$, $`s`$, and $`-t`$, respectively. Here a frame is an invertible adelic matrix that carries the rational Gram matrix to the standard form, diagonal with the indicated signs at every infinite place and equal to the identity at the finite part.

Write $`J_{s,\mathbb A}`$ and $`J_{t,\mathbb A}`$ for the [standard forms](../definitions/grh_std_form_2.md) of signs $`s`$ and $`t`$. Let $`\alpha`$ be the finite idele in the Weil datum and let $`\lambda=\mathfrak f_{c,1}`$ be the [flip idele](../definitions/grh_flip_idele.md), with infinite components $`1`$ and finite component $`c\alpha/\bar\alpha`$. In standard coordinates the map underlying the [adelic coordinate flip](../definitions/grh_flip_coords.md) $`\mathfrak F_{c,s,t}`$ is $`\phi(X)=\lambda J_{s,\mathbb A}X^*J_{t,\mathbb A}`$ from adelic $`a\times n`$ matrices to adelic $`n\times a`$ matrices, with $`X^*`$ the conjugate transpose. Its [transport](../definitions/grh_std_map.md) on the Weil models is $`\phi^* f=f\circ\phi`$, from $`\mathcal S(\mathrm{Hom}(V,W))`$ to $`\mathcal S(\mathrm{Hom}(W,V'))`$, where $`\mathcal S`$ denotes the adelic Heisenberg reproducing model of the [adelic Weil representation](../definitions/grh_space_omega.md) and $`\mathrm{Hom}`$ is the [Hom space](../definitions/grh_space_hom.md).

For every $`g\in G(E,t)`$, $`h\in G(E,s)`$, and $`f\in\mathcal S(\mathrm{Hom}(V,W))`$, let $`g^-`$ be the image of $`g`$ under the [sign-reversal isomorphism](../definitions/grh_g_neg.md) $`G(E,t)\to G(E,-t)`$. Here $`G(E,r)`$ is the adelic unitary group of the standard form of signs $`r`$, and $`g^-`$ has the same adelic matrix as $`g`$. Write $`\rho_{\mathrm{Hom}}(u,v)`$ for the action $`X\mapsto vXu^{-1}`$ in adelic matrix coordinates, and let $`\upsilon_{U(1)}`$ be the [restriction of the splitting character](../definitions/grh_upsilon_u1.md) to the norm-one ideles. Then

```math
\phi^*\!\left(\omega_{\mathrm{Hom}(V,W)}(\rho_{\mathrm{Hom}}(g,h))f\right)
=\upsilon_{U(1)}(\det g)^{|n|}\upsilon_{U(1)}(\det h)^{-|a|}\,
\omega_{\mathrm{Hom}(W,V')}(\rho_{\mathrm{Hom}}(h,g^-))\,\phi^* f.
```

## Proof

Put $`A=\rho_{\mathrm{Hom}}(g,h)`$ and $`B=\rho_{\mathrm{Hom}}(h,g^-)`$. Identify $`g`$ and $`h`$ with their [adelic matrices](../definitions/grh_g_mat.md). The [intertwining criterion for a twisted change of coordinates](grh_std_omega_map.md) for the transport $`\phi^*`$ requires $`\phi(BX)=A\phi(X)`$ for all adelic $`a\times n`$ matrices $`X`$, together with the multiplier identity $`\Delta_{\mathbb A}(A)=\kappa\Delta_{\mathbb A}(B)`$, where $`\Delta_{\mathbb A}`$ is the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md) in the respective sign groups and $`\kappa=\upsilon_{U(1)}(\det g)^{|n|}\upsilon_{U(1)}(\det h)^{-|a|}`$.

By the [matrix form of the Hom action](grh_on_hom_mul_vec.md) and since reversing all signs preserves the adelic matrix, $`B`$ acts by $`X\mapsto gXh^{-1}`$ and $`A`$ acts by $`Y\mapsto hYg^{-1}`$. The [inverse identities in the adelic unitary group](grh_g_mat_inv.md) give $`J_{s,\mathbb A}(h^{-1})^*=hJ_{s,\mathbb A}`$ and $`g^*J_{t,\mathbb A}=J_{t,\mathbb A}g^{-1}`$, since $`J_{s,\mathbb A}`$ and $`J_{t,\mathbb A}`$ are self-adjoint involutions. Thus the [matrix formula for the coordinate flip](grh_flip_coords_apply.md) gives

```math
\phi(gXh^{-1})=\lambda J_{s,\mathbb A}(h^{-1})^*X^*g^*J_{t,\mathbb A}
=h(\lambda J_{s,\mathbb A}X^*J_{t,\mathbb A})g^{-1}=A\phi(X).
```

Let $`C=(A^{-1})^-`$, the image of $`A^{-1}`$ under the sign-reversal isomorphism for the sign function on $`n\times a`$. Its signs are $`-s_i t_j`$ and its matrix is that of $`A^{-1}`$. By [conjugation of the Weil multiplier under reversal of signs](grh_weil_multiplier_neg.md) applied to $`C`$ and $`A^{-1}`$, and the inversion property $`\Delta(g^{-1})=\overline{\Delta(g)}`$ of the multiplier of the [adelic multiplier action](../definitions/grh_adelic_action.md),

```math
\Delta_{\mathbb A}(A)=\overline{\Delta_{\mathbb A}(A^{-1})}=\upsilon_{U(1)}(\det A^{-1})\Delta_{\mathbb A}(C).
```

By the determinant formula for the Hom action, $`\det A^{-1}=(\det g)^{|n|}(\det h)^{-|a|}`$. Multiplicativity gives $`\upsilon_{U(1)}(\det A^{-1})=\kappa`$. By the definition of the [determinant character](../definitions/grh_pair_char.md), this is precisely the scalar $`\chi_{\upsilon_{U(1)}^{|n|},\,\upsilon_{U(1)}^{|a|}}(h,g)`$.

It remains to compare $`\Delta_{\mathbb A}(C)`$ and $`\Delta_{\mathbb A}(B)`$. On the index sets $`n\times a`$ and $`a\times n`$, their matrices are $`h^{-1}\otimes g^{\mathsf T}`$ and $`g\otimes(h^{-1})^{\mathsf T}`$, respectively, by the Kronecker product homomorphism and the definition of $`\rho_{\mathrm{Hom}}`$. Let $`e:a\times n\to n\times a`$ be the swap bijection. For row $`(j,i)`$ and column $`(k,\ell)`$, the $`B`$ entry is $`g_{jk}(h^{-1})_{\ell i}`$, which is the $`C`$ entry with row $`(\ell,k)`$ and column $`(i,j)`$. Thus at every place the $`B`$ matrix is the transpose of the $`C`$ matrix reindexed along $`e`$. Their sign functions agree under the same reindexing, since the sign of $`B`$ at $`(j,i)`$ is $`(-t_j)s_i`$. At each infinite place, the [real multiplier](../definitions/grh_real_multiplier.md) $`\Delta_\infty`$ is the conjugate of the principal minor on the negative indices. The swap identifies these index sets, so invariance of principal minors under simultaneous reindexing and under transposition give equality of the real multipliers at each infinite place.

For the finite part, let $`b`$ be the finite matrix of $`C`$ and take $`u=u_b`$, the [chosen saturating matrix](../definitions/grh_saturating_elem.md) of $`b`$. Write $`b_e`$ and $`u_e`$ for their simultaneous row and column reindexings along $`e`$. This reindexing is a ring isomorphism that preserves matrices with entries in $`\widehat{\mathcal O}_E`$. Therefore preservation of the [saturation condition](../definitions/grh_sat.md) under ring homomorphisms transports saturation for $`(b,u)`$ to $`(b_e,u_e)`$. Explicitly, $`u_e`$ and $`b_eu_e`$ have entries in $`\widehat{\mathcal O}_E`$, and an identity $`u^{-1}=L+Mb`$ with $`L,M`$ having entries in $`\widehat{\mathcal O}_E`$ reindexes to $`u_e^{-1}=L_e+M_eb_e`$ with $`L_e,M_e`$ having entries in $`\widehat{\mathcal O}_E`$.

The finite matrix of $`B`$ is $`b_e^{\mathsf T}`$. By [the valuation-pair property of the everywhere-integral finite adeles](grh_is_valuation_pair_ohat.md), $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ is a valuation pair, so [Smith normal form over a valuation pair](grh_smith_normal_form.md) yields $`k,k'`$ in the [integral general linear group](../definitions/grh_int_gl_2.md) $`\mathrm{GL}_{a\times n}(\widehat{\mathcal O}_E)\le\mathrm{GL}_{a\times n}(\mathbb A_{E,f})`$ and a diagonal matrix $`D`$ over $`\mathbb A_{E,f}`$ with $`b_e=kDk'`$. Since $`D^{\mathsf T}=D`$, taking transposes gives

```math
b_e^{\mathsf T}=(k')^{\mathsf T}Dk^{\mathsf T}=Pb_eQ,
\qquad P=(k')^{\mathsf T}k^{-1},\quad Q=(k')^{-1}k^{\mathsf T}.
```

Because $`k`$ and $`k'`$ lie in $`\mathrm{GL}_{a\times n}(\widehat{\mathcal O}_E)`$, the matrices $`k,k^{-1},k',(k')^{-1}`$ all have entries in $`\widehat{\mathcal O}_E`$. Transposition preserves entries in $`\widehat{\mathcal O}_E`$ and commutes with inversion, so $`k^{\mathsf T},(k')^{\mathsf T}\in\mathrm{GL}_{a\times n}(\widehat{\mathcal O}_E)`$, and hence $`P,Q\in\mathrm{GL}_{a\times n}(\widehat{\mathcal O}_E)`$; in particular $`P,P^{-1},Q,Q^{-1}`$ all have entries in $`\widehat{\mathcal O}_E`$. Put $`u'=Q^{-1}u_e\in\mathrm{GL}_{a\times n}(\mathbb A_{E,f})`$. Then $`u'`$ and $`b_e^{\mathsf T}u'=P(b_eu_e)`$ have entries in $`\widehat{\mathcal O}_E`$, and

```math
(u')^{-1}=u_e^{-1}Q=(L_e+M_eb_e)Q=L_eQ+(M_eP^{-1})(Pb_eQ)=L_eQ+(M_eP^{-1})b_e^{\mathsf T},
```

with $`L_eQ`$ and $`M_eP^{-1}`$ having entries in $`\widehat{\mathcal O}_E`$. Thus $`u'`$ saturates $`b_e^{\mathsf T}`$ relative to $`\mathrm M_{a\times n}(\widehat{\mathcal O}_E)`$.

Let $`u_*`$ be the chosen saturating matrix of $`b_e^{\mathsf T}`$. For every finite place $`w`$ of $`E`$, entrywise evaluation at $`w`$ is a ring homomorphism $`\mathrm M_{a\times n}(\mathbb A_{E,f})\to\mathrm M_{a\times n}(E_w)`$ carrying $`\mathrm M_{a\times n}(\widehat{\mathcal O}_E)`$ into $`\mathrm M_{a\times n}(\mathcal O_w)`$, so the $`w`$-component $`u'_w`$ saturates $`(b_e^{\mathsf T})_w`$ relative to $`\mathrm M_{a\times n}(\mathcal O_w)`$. Applying [the determinant valuation of a saturating matrix at a finite place](grh_v_det_saturating_elem.md) to $`b_e^{\mathsf T}`$ and $`u'_w`$, and using that evaluation at $`w`$ commutes with the determinant, gives

```math
v_w\bigl((\det u_*)_w\bigr)=v_w(\det u'_w)=v_w\bigl((\det u')_w\bigr)=v_w\bigl((\det Q^{-1})_w\bigr)\,v_w\bigl((\det u_e)_w\bigr).
```

Since $`Q`$ and $`Q^{-1}`$ have entries in $`\widehat{\mathcal O}_E`$, their determinants lie in $`\widehat{\mathcal O}_E`$ and multiply to $`1`$, so $`(\det Q^{-1})_w\in\mathcal O_w^\times`$ and $`v_w((\det Q^{-1})_w)=1`$. Hence $`v_w((\det u_*)_w)=v_w((\det u_e)_w)`$ for every finite place $`w`$. Let $`\widetilde x=(1,\det u_*)`$ and $`\widetilde y=(1,\det u_e)`$ be the extensions to full ideles. By [splitting character values for ideles with matching finite valuations](grh_upsilon_eq_prod_mul_of_v_eq.md) applied to $`\widetilde x`$ and $`\det u_e`$, since every infinite component of $`\widetilde x`$ is $`1`$, we have $`\upsilon(\widetilde x)=\upsilon(\widetilde y)`$. At each finite place $`w`$, the local norm is determined by the local valuation $`v_w`$, so $`|(\det u_*)_w|_w=|(\det u_e)_w|_w`$ and therefore $`|\widetilde x|_{\mathbb A}=|\widetilde y|_{\mathbb A}`$. By the definitions of the [finite multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ and the [normalized finite idele character](../definitions/grh_chi_fin.md) $`\chi_f`$, it follows that $`\Delta_{\mathrm{GL}}(b_e^{\mathsf T})=\chi_f(\det u_*)=\chi_f(\det u_e)`$. Simultaneous reindexing preserves the determinant, so $`\chi_f(\det u_e)=\chi_f(\det u)=\Delta_{\mathrm{GL}}(b)`$, and hence the [finite multipliers](../definitions/grh_fin_multiplier.md) of $`B`$ and $`C`$ agree. Multiplying these factors by the respective products of the real factors gives $`\Delta_{\mathbb A}(B)=\Delta_{\mathbb A}(C)`$.

We now have $`\Delta_{\mathbb A}(A)=\kappa\Delta_{\mathbb A}(B)`$. Together with the coordinate equivariance, the intertwining criterion for the identity scalar twist yields the asserted equality for every $`f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Flip.lean#L45-L56)

```lean
/-- Let c ∈ Ô^× have c̄c = −1, V′ have signs opposite to V, and φ be the adjoint `flipCoords`.
Then (ω(g,h)f)^φ = υ(det g)^{rk W} υ(det h)^{−rk V} ω(h,g)f^φ, for the Weil representations
of Hom(V,W) and Hom(W,V′). -/
lemma flipCoords_map_omega {V'} g h f : (flipCoords hc rfl).map ((V.hom W).ω (onHom (g, h)) f) =
  pairChar (upsilonU1 ^ card n)
  (upsilonU1 ^ card a) (h, g) • (W.hom V').ω (onHom (h, .neg g)) ((flipCoords hc rfl).map f) := by
  apply ω_map <;> simp [↓onHom_mulVec, flipCoords_apply, mat_inv]
  convert weilMultiplier_neg _ (onHom (g, h))⁻¹.mat_neg; iterate 2 simp [← adelicAction_Δ,
    det_onHom]
  rw [weilMultiplier, finMultiplier, ((saturatingElem _).2.map_of_le_comap
    (reindexRingEquiv _ (.prodComm ..)).toRingHom (by tauto)).glMultiplier_transpose]
  congr 2 with
  rw [realMultiplier, ← principalMinor_submatrix (.prodComm ..), ← principalMinor_transpose]; congr
  any_goals (try ext); apply_rules [mul_comm, det_reindex_self]
  simp [mul_comm]
```
