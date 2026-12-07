---
type: lemma
title: "Mixed term of the integrated archimedean Heisenberg action"
status: draft
source:
  kind: note
depends_on: [grh_rho_integrated, grh_zero_term_integrated, grh_real_vec_real_coord_add, grh_gap_mixed_model, grh_integrated_real_heis_op]
uses_definitions: [grh_integrated, grh_real_coord, grh_proj_real, grh_is_vacuum_vac_elem, grh_weil_data, grh_space_2, grh_std_form_2, grh_splitting, grh_mixed_model, grh_splitting_zero_term, grh_real_heis_op, grh_real_vec_2, grh_adelic_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mixedTerm_integrated"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "64-67"
  statement_hash: "d7b7ba1bf61e"
  proof_hash: "9cba3b02ed1b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau`$ at each infinite place $`\tau`$, and equip it with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring and $`\mathbb A_{E,f}`$ for its finite adele ring. Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`s_0:n_0\to\{\pm1\}`$, and take [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$ and $`V_0`$ for $`(E,n_0,s_0)`$. Thus each space has a matrix $`J`$ over $`E`$ and an invertible adelic frame $`X`$ satisfying $`X^*J_{\mathbb A}X=J_{s,\mathbb A}`$ (respectively $`J_{s_0,\mathbb A}`$), where $`J_{\mathbb A}`$ is the entrywise diagonal embedding of $`J`$ and the [standard form](../definitions/grh_std_form_2.md) has the indicated signs on the diagonal at each infinite place and is the identity on the finite part.

Let $`D`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$. Its matrices $`k,l\in E^{n\times p}`$ and $`i\in E^{n\times n_0}`$ satisfy

```math
k^*J_Vk=l^*J_Vl=0,\qquad l^*J_Vk=1,\qquad i^*J_Vi=J_{V_0},\qquad i^*J_Vk=i^*J_Vl=0,\qquad |n|=|n_0|+2|p|.
```

Write $`l_{\mathbb A},k_{\mathbb A},i_{\mathbb A}`$ for the matrices in standard adelic coordinates, namely $`X_V^{-1}l`$, $`X_V^{-1}k`$, and $`X_V^{-1}iX_{V_0}`$ with the matrices over $`E`$ embedded entrywise. Let $`t\in\mathrm{GL}_p(\mathbb A_E)`$ and assume, as the hypothesis $`h`$, that the identity is adapted to $`t`$ for $`D`$. Equivalently, the matrix with column blocks $`l_{\mathbb A}(t^{-1})^*`$, $`k_{\mathbb A}t`$, and $`i_{\mathbb A}`$ has orthonormal columns at every infinite place and all its finite entries are integral. Here $`*`$ denotes conjugate transpose.

Write $`I_V(v)f`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) on the adelic vacuum model $`\mathcal S(V)`$. Write $`P^\infty_Vf=I_V(e)f`$ for the [real vacuum projection](../definitions/grh_proj_real.md), where $`e(y)=\exp(-\lVert y\rVert^2/2)`$ is the Fock vacuum. Use the analogous notation for $`V_0`$. Write $`S_h(a)`$ for the slice map at $`a\in\mathbb C^{V_E^\infty\times p}`$ in the archimedean [mixed model](../definitions/grh_mixed_model.md) $`\mathcal M^{\mathrm{mix}}_h`$ [attached](grh_gap_mixed_model.md) to $`h`$. It maps the Fock model $`\mathcal F_\varepsilon`$ for $`V`$ to the Fock model $`\mathcal F_{\varepsilon_0}`$ for $`V_0`$, where $`\varepsilon`$ and $`\varepsilon_0`$ are the signs $`s`$ and $`s_0`$ repeated at each infinite place. Set $`M_D(z)f=Z_D(\varrho_V(l_{\mathbb A}z)f)`$ for $`z\in\mathbb A_E^p`$, where $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md) and $`\varrho_V`$ is the adelic Heisenberg action.

For every $`x\in\mathbb A_E^p`$, every $`v\in\mathcal F_\varepsilon`$, and every $`f\in\mathcal S(V)`$, let $`x_f^0`$ be the vector with the same finite part as $`x`$ and zero archimedean part. Let $`a=c_\infty(x)`$ be its [archimedean Fock coordinates](../definitions/grh_real_coord.md), with $`a_{\tau,j}=(2\pi\mathrm{Im}\Phi_\tau(\jmath))^{1/2}x_{j,\tau}`$ for the element $`\jmath`$ of the Weil datum. Then the following equality holds in $`\mathcal S(V_0)`$.

```math
M_D\bigl((t^{-1})^*x\bigr)\bigl(I_V(v)f\bigr)
=I_{V_0}\bigl(S_h(a)v\bigr)\,M_D\bigl((t^{-1})^*x_f^0\bigr)(P^\infty_Vf).
```

## Proof

Put $`B=(t^{-1})^*`$ and $`A=l_{\mathbb A}B`$. Let $`L=A_\infty`$ be the block diagonal matrix of its infinite components. In the definition of $`\mathcal M^{\mathrm{mix}}_h`$, this is the matrix used for the slice translation. Let $`\varrho_\varepsilon`$ denote the [Heisenberg action](../definitions/grh_real_heis_op.md) on $`\mathcal F_\varepsilon`$. In condition 2 of the definition of a [mixed model](../definitions/grh_mixed_model.md), setting the initial slice parameter to $`0`$, the translation parameter to $`a`$, and $`w=0`$, $`b=0`$ yields $`\beta_{\mathbf 1}(a,0)=1`$ and $`\varrho_{\varepsilon_0}(0)=\mathrm{id}`$, giving

```math
S_h(a)v=S_h(0)\bigl(\varrho_\varepsilon(La)v\bigr).
```

Set $`u_\infty=A\lambda_\infty(a)`$ and $`u_f=Ax_f^0`$, where $`\lambda_\infty`$ is the [archimedean scaling map](../definitions/grh_real_vec_2.md). The [reconstruction of an adelic vector from its Fock coordinates and finite part](grh_real_vec_real_coord_add.md) gives $`x=\lambda_\infty(a)+x_f^0`$, so $`Ax=u_\infty+u_f`$. Also, $`u_\infty=\lambda_\infty(La)`$, by the compatibility of $`\lambda_\infty`$ with the archimedean parts of matrices. The vector $`u_\infty`$ has zero finite part and $`u_f`$ has zero archimedean part. In particular, the pairing $`u_\infty^*J_{s,\mathbb A}u_f`$ is zero: at each component one of the two vectors vanishes. The adelic bicharacter on $`(u_f,u_\infty)`$ is therefore $`1`$, since the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ applies the standard additive character to a scalar multiple of this pairing. The Heisenberg multiplication law gives $`\varrho_V(Ax)=\varrho_V(u_f)\varrho_V(u_\infty)`$.

By [equivariance of the integrated Fock action under archimedean Heisenberg operators](grh_integrated_real_heis_op.md), $`\varrho_V(u_\infty)I_V(v)f=I_V(\varrho_\varepsilon(La)v)f`$. Since $`u_f`$ has zero archimedean part, [finite adelic Heisenberg operators commute with the integrated archimedean action](grh_rho_integrated.md), so $`\varrho_V(u_f)`$ commutes with this integrated action. Thus the defining formula for the mixed term gives

```math
M_D(Bx)\bigl(I_V(v)f\bigr)
=Z_D\!\left(I_V\bigl(\varrho_\varepsilon(La)v\bigr)\varrho_V(u_f)f\right).
```

Apply [the zero term of an integrated Heisenberg action](grh_zero_term_integrated.md) to the Fock vector $`\varrho_\varepsilon(La)v`$ and the adelic vector $`\varrho_V(u_f)f`$. Using the slice identity, the result is

```math
I_{V_0}\!\left(S_h(a)v\right)Z_D\bigl(P^\infty_V(\varrho_V(u_f)f)\bigr).
```

Apply the commutation of finite Heisenberg operators with the integrated action again, this time to the Gaussian vacuum $`e`$. Since $`P^\infty_V=I_V(e)`$, it gives $`P^\infty_V(\varrho_V(u_f)f)=\varrho_V(u_f)P^\infty_Vf`$. Finally, $`u_f=l_{\mathbb A}Bx_f^0`$, so $`Z_D(\varrho_V(u_f)P^\infty_Vf)=M_D(Bx_f^0)(P^\infty_Vf)`$ by the definition of the mixed term. This gives the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/FourierCoefficient.lean#L64-L67)

```lean
lemma mixedTerm_integrated x v f : D.mixedTerm (t⁻¹.1ᴴ *ᵥ x) (V.integrated v f) =
  V₀.integrated (h.mixedModel.slice (realCoord x) v) (D.mixedTerm (t⁻¹.1ᴴ *ᵥ (0, x · |>.2))
  (V.projReal f)) := by simp (disch := simp [mulVec_eq_sum]) [← rho_integrated _ v, rho_integrated _
  IsVacuum.vacElem, ← by simpa using zeroTerm_integrated h, ← mulVec_add, realVec_realCoord_add]
```
