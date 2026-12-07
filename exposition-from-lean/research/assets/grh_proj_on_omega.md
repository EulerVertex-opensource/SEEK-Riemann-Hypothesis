---
type: lemma
title: "Projected Weil action of a supported finite adelic element"
status: draft
source:
  kind: note
depends_on: [grh_ext_integrated, grh_data_inner_vac_elem_smul_vac_elem, grh_proj_on_union, grh_omega_proj_on, grh_omega_integrated, grh_integrated_fin_heis_op, grh_gap_data_inner_omega_of_vac_elem, grh_fin_multiplier_inv, grh_proj_on_vac_elem, grh_proj_on_u3f1, grh_proj_on_integrated, grh_integrated_integrated]
uses_definitions: [grh_proj_on, grh_space_omega, grh_fin_multiplier, grh_integrated, grh_fin_heis_op, grh_vac_elem, grh_weil_data, grh_space_2, grh_proj_real, grh_weil_multiplier, grh_poly_vector, grh_real_weil, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn_ω"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "194-201"
  statement_hash: "1a57b05bee47"
  proof_hash: "727b60fdad25"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an adelic change of basis $`x\in\mathrm{GL}_n(\mathbb A_E)`$ for which $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places.

Let $`S`$ be any set of finite places of $`E`$, and write $`S\cup\overline S=S\cup\{\bar w:w\in S\}`$ for its conjugation closure. Let $`g\in G_f(E,n)=\{a\in\mathrm{GL}_n(\mathbb A_{E,f}):a^*a=1\}`$ and $`f\in\mathcal S(V)`$, the adelic vacuum model with its $`L^1`$ norm. Suppose that the component $`g_w`$ equals $`1`$ for every $`w\notin S\cup\overline S`$ and that $`P^S_V f=f`$, where $`P^S_V`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md), the normalized lattice average of the finite Heisenberg operators with their vector arguments cut down to $`S\cup\overline S`$. Then

```math
P^S_V\bigl(\omega_V(1,g)f\bigr)=\bigl(\Delta_f(g^{-1})\bigr)^{-1}f.
```

Here $`\omega_V(1,g)`$ is the [Weil operator](../definitions/grh_space_omega.md) with identity archimedean component, and $`\Delta_f`$ is the [finite multiplier](../definitions/grh_fin_multiplier.md). The scalar inverse uses the convention $`0^{-1}=0`$.

## Proof

Write $`C=S\cup\overline S`$, let $`T`$ be its complement in the set of finite places, and let $`U`$ be the full set of finite places. Put $`W=\omega_V(1,g)`$, let $`\varphi^\circ_V`$ be the adelic [vacuum](../definitions/grh_vac_elem.md), and write $`\varrho_f(y)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) and $`I_V(v)`$ for the [integrated Archimedean Heisenberg action](../definitions/grh_integrated.md). Denote the Gaussian Fock vacuum vector by $`\varphi^\circ_\varepsilon`$, with underlying function the Gaussian vacuum $`\varphi^\circ_\infty`$, so that the [real vacuum projection](../definitions/grh_proj_real.md) is $`P^\infty_V=I_V(\varphi^\circ_\varepsilon)`$ and $`\varphi^\circ_\varepsilon(0)=1`$. Set $`c=(\Delta_f(g^{-1}))^{-1}`$.

[The vacuum coefficient](grh_gap_data_inner_omega_of_vac_elem.md) $`\langle \varphi^\circ_V,W\varphi^\circ_V\rangle_V`$ is the inverse of the complex conjugate of the adelic multiplier at $`(1,g)`$. In the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md) $`\Delta_{\mathbb A}`$ each archimedean factor at the identity is $`1`$, since the negative-coordinate principal minor of the identity is $`1`$. The adelic multiplier at $`(1,g)`$ is therefore $`\Delta_f(g)`$. Since [inversion conjugates the finite multiplier](grh_fin_multiplier_inv.md), its complex conjugate is $`\Delta_f(g^{-1})`$, so $`\langle \varphi^\circ_V,W\varphi^\circ_V\rangle_V=c`$. The [factorization of the adelic vacuum projection](grh_data_inner_vac_elem_smul_vac_elem.md) now gives

```math
c \varphi^\circ_V=I_V(\varphi^\circ_\varepsilon)P^U_VW\varphi^\circ_V.
```

Since $`S\cup T`$ contains every place except possibly those in $`C\setminus S`$, and each such place is conjugate to a place in $`S`$, the conjugation closure of $`S\cup T`$ is $`U`$. The definition of the averaging operator depends only on this closure. Thus the [formula for the projection on a union](grh_proj_on_union.md) gives $`P^U_V=P^S_VP^T_V`$. At every $`w\in T`$ the matrix $`g_w`$ is the identity, so it belongs to $`\mathrm{GL}_n(\mathcal O_w)`$. By the [commutation of the Weil action with the projection at integral places](grh_omega_proj_on.md), $`W`$ commutes with $`P^T_V`$. Since the [projection fixes the vacuum](grh_proj_on_vac_elem.md), $`P^T_V\varphi^\circ_V=\varphi^\circ_V`$, and so $`P^T_VW\varphi^\circ_V=W\varphi^\circ_V`$. Consequently

```math
c \varphi^\circ_V=I_V(\varphi^\circ_\varepsilon)P^S_VW\varphi^\circ_V.
```

Take any complex polynomial $`Q`$ in the variables indexed by pairs $`(\tau,i)`$ of an infinite place and an index in $`n`$, and let $`v_Q`$ be its [Fock vector](../definitions/grh_poly_vector.md) for the signs $`s(i)`$. Take any finite adelic vector $`y`$ with $`y_w=0`$ for all $`w\in C`$. The equality $`gy=y`$ holds at every finite place. On $`C`$ both sides vanish, and on $`T`$ the component of $`g`$ is the identity. These componentwise equalities give equality of the adelic vectors because evaluation at each place preserves the finite sums and products in matrix-vector multiplication. Hence the covariance of finite Heisenberg operators under the Weil representation gives $`W\varrho_f(y)=\varrho_f(y)W`$. Also, $`W`$ commutes with $`I_V(v_Q)`$ by the [equivariance of the integrated Fock action under the Weil representation](grh_omega_integrated.md), since the block-diagonal map $`\bigoplus_\tau`$ sends the archimedean identity to the identity and the [Fock Weil representation](../definitions/grh_real_weil.md) $`\omega^\infty_\varepsilon`$ sends that identity to the identity operator.

The operator $`\varrho_f(y)`$ commutes with $`P^S_V`$ by the [commutation of the projection with Heisenberg operators vanishing](grh_proj_on_u3f1.md) on $`C`$. Indeed, $`\varrho_f(y)`$ is a scalar multiple of the Heisenberg operator with zero archimedean vector and finite vector $`\alpha y`$, which still vanishes on $`C`$. The operators $`I_V(v_Q)`$ and $`P^S_V`$ commute by the [commutation of the projection with the integrated archimedean action](grh_proj_on_integrated.md). Furthermore, the [commutation of the integrated action with finite Heisenberg operators](grh_integrated_fin_heis_op.md) gives $`\varrho_f(y) I_V(\varphi^\circ_\varepsilon)=I_V(\varphi^\circ_\varepsilon)\varrho_f(y)`$, and the [composition rule for integrated operators](grh_integrated_integrated.md) gives $`I_V(v_Q)I_V(\varphi^\circ_\varepsilon)=\varphi^\circ_\varepsilon(0)I_V(v_Q)=I_V(v_Q)`$. Applying $`I_V(v_Q)\varrho_f(y)`$ to the vacuum identity and using these relations in order yields

```math
\begin{aligned}
c\, I_V(v_Q)\varrho_f(y) \varphi^\circ_V
&=I_V(v_Q)\varrho_f(y) I_V(\varphi^\circ_\varepsilon)P^S_VW\varphi^\circ_V\\
&=I_V(v_Q)I_V(\varphi^\circ_\varepsilon)\varrho_f(y) P^S_VW\varphi^\circ_V\\
&=I_V(v_Q)\varrho_f(y) P^S_VW\varphi^\circ_V\\
&=P^S_V I_V(v_Q)\varrho_f(y) W\varphi^\circ_V\\
&=P^S_V W I_V(v_Q)\varrho_f(y) \varphi^\circ_V.
\end{aligned}
```

Thus the continuous complex-linear map $`L=P^S_VW-c\,\mathrm{id}`$ vanishes on every $`I_V(v_Q)\varrho_f(y) \varphi^\circ_V`$ with $`Q`$ and $`y`$ as above. Since $`P^S_Vf=f`$, the [vanishing criterion from polynomial vacuum tests](grh_ext_integrated.md) gives $`Lf=0`$. Expanding $`L`$ proves the asserted equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L194-L201)

```lean
/-- If g in G_f is supported on S ∪ S̄ and P^S f = f, where P^S = `Space.projOn` S, then P^S
ω(g)f = Δ_f(g⁻¹)⁻¹ f. -/
@[local simp] lemma projOn_ω : V.projOn S (V.ω g f) = (finMultiplier g⁻¹)⁻¹ • f :=
  sub_eq_zero.1 (V.ext_integrated (L := _ * V.ω _ - (_ : ℂ) • 1) h fun P y _ ↦ by
  have e := congr(V.integrated P
    (V.finHeisOp y $(V.dataInner_vacElem_smul_vacElem (V.ω g V.vacElem))))
  erw [projOn, (by grind : conjClosure _ = conjClosure (S ∪ S.conjClosureᶜ)), projOn_union] at e
  simp_all [← ω_projOn, omega_integrated, ← integrated_finHeisOp]
  simp_all [finHeisOp, realVac, show g *ᵥ y = y by ext _ w; by_cases w ∈ S.conjClosure <;> simp_all
              [Gf.atPlace, mulVec_eq_sum, ← evalAt_apply, GeneralLinearGroup.ext_iff]])
```
