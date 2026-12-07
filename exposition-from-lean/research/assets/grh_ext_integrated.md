---
type: lemma
title: "Vanishing on projection-fixed vectors from polynomial vacuum tests"
status: draft
source:
  kind: note
depends_on: [grh_ext_of_vac_elem, grh_proj_on_fin_heis_op, grh_proj_real_vac_elem, grh_exists_rho_integrated_eq, grh_fin_heis_op_fin_heis_op, grh_dense_range_poly_vector, grh_proj_on_integrated, grh_proj_on_vac_elem, grh_fin_heis_op_vac_elem]
uses_definitions: [grh_integrated, grh_poly_vector, grh_fin_heis_op, grh_vac_elem, grh_weil_data, grh_space_2, grh_proj_on, grh_real_signs, grh_fin_coord, grh_vac_vector, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ext_integrated"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "182-188"
  statement_hash: "79cd60c48b24"
  proof_hash: "93fad7df8a37"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Let $`S`$ be any set of finite places of $`E`$, put $`C=S\cup\overline S`$ with $`\overline S`$ the set of conjugate places, and let $`Y`$ be a complex Banach space.

Write $`\mathcal S(V)`$ for the adelic vacuum model with its $`L^1`$ norm, $`\varphi^\circ_V`$ for its [vacuum vector](../definitions/grh_vac_elem.md), $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), and $`\varrho_f(y)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) at $`y`$. Write $`(v,g)\mapsto I_V(v)g`$ for the bounded bilinear map given by the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), from the archimedean Fock model and $`\mathcal S(V)`$ to $`\mathcal S(V)`$. Set $`Q=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. For a complex polynomial $`P\in\mathbb C[X_a\mid a\in Q]`$, let $`v_P`$ be the [polynomial vector](../definitions/grh_poly_vector.md) attached to $`P`$ for the [sign function](../definitions/grh_real_signs.md) $`s_\infty`$. In Fock coordinates $`x\in\mathbb C^Q`$, this vector is $`v_P(x)=P(\zeta(x))\exp(-\sum_{a\in Q}|x_a|^2/2)`$, where $`\zeta(x)_{(\tau,i)}=\overline{x_{(\tau,i)}}`$ if $`s_i=1`$ and $`\zeta(x)_{(\tau,i)}=x_{(\tau,i)}`$ if $`s_i=-1`$.

Let $`f\in\mathcal S(V)`$ satisfy $`P^S_V f=f`$. For every bounded complex-linear map $`L\colon\mathcal S(V)\to Y`$, assume that for every $`P\in\mathbb C[X_a\mid a\in Q]`$ and every $`y\in\mathbb A_{E,f}^n`$, if $`y_i(w)=0`$ for every $`i\in n`$ and every $`w\in C`$, then

```math
L\bigl(I_V(v_P)(\varrho_f(y)\varphi^\circ_V)\bigr)=0.
```

Then $`L(f)=0`$.

## Proof

Let $`\mathcal F`$ be the archimedean Fock model with signs $`s_\infty\colon(\tau,i)\mapsto s_i`$. Fix a finite adelic vector $`z\in\mathbb A_{E,f}^n`$ whose coordinates vanish at every place in $`C`$. The map $`v\mapsto L(I_V(v)(\varrho_f(z)\varphi^\circ_V))`$ from $`\mathcal F`$ to $`Y`$ is continuous and complex-linear by bounded bilinearity of $`(v,g)\mapsto I_V(v)g`$. Its kernel is closed and contains every $`v_P`$ by hypothesis. The range of $`P\mapsto v_P`$ is dense in $`\mathcal F`$ by the [density of polynomial–Gaussian vectors in the mixed Fock space](grh_dense_range_poly_vector.md). Consequently,

```math
L\bigl(I_V(v)(\varrho_f(z)\varphi^\circ_V)\bigr)=0\qquad\text{for every }v\in\mathcal F.
```

Set $`T=L\circ P^S_V`$. By [extensionality on Weil transforms of Heisenberg translates of the vacuum](grh_ext_of_vac_elem.md) at the identity of the adelic unitary group, it suffices to show that $`T(\varrho_V(a)\varphi^\circ_V)=0`$ for every $`a\in\mathbb A_E^n`$, where $`\varrho_V(a)`$ is the adelic Heisenberg operator. Indeed, $`\omega_V(1)`$ is the identity because $`\omega_V`$ is a monoid homomorphism, so these equalities make $`T`$ and the zero map agree on the test vectors in that lemma.

Fix $`a\in\mathbb A_E^n`$ and put $`q=c_f(a)\in\mathbb A_{E,f}^n`$, the [finite coordinates](../definitions/grh_fin_coord.md) of $`a`$, so $`q_i`$ is the finite part of $`a_i`$ multiplied by $`\alpha^{-1}`$ for the finite idele $`\alpha`$ in the Weil data. Let $`\varphi^\circ_{s_\infty}\in\mathcal F`$ be the archimedean [Gaussian vacuum vector](../definitions/grh_vac_vector.md). Since [the real vacuum projection fixes the adelic vacuum](grh_proj_real_vac_elem.md), $`I_V(\varphi^\circ_{s_\infty})\varphi^\circ_V=\varphi^\circ_V`$. Applying the [factorization of adelic Heisenberg translation on integrated vectors](grh_exists_rho_integrated_eq.md) to $`a`$ and $`\varphi^\circ_{s_\infty}`$ gives a vector $`u\in\mathcal F`$ such that $`\varrho_V(a)\varphi^\circ_V=I_V(u)(\varrho_f(q)\varphi^\circ_V)`$. Since the [finite-place projection commutes with the integrated archimedean Heisenberg action](grh_proj_on_integrated.md), $`P^S_V`$ commutes with $`I_V(u)`$. Also $`P^S_V\varphi^\circ_V=\varphi^\circ_V`$ because [the projection](grh_proj_on_vac_elem.md) $`P^S_V`$ fixes the vacuum vector. Thus the [projection of a finite Heisenberg translate of a fixed vector](grh_proj_on_fin_heis_op.md), applied to $`\varphi^\circ_V`$, yields

```math
T(\varrho_V(a)\varphi^\circ_V)=\mathbf 1_{\Lambda_C}(q)\,L\bigl(I_V(u)(\varrho_f(q)\varphi^\circ_V)\bigr).
```

Here $`\Lambda_C`$ is the integral box at $`C`$ and the indicator is complex-valued. If $`q`$ is outside the integral box, the right-hand side is zero. If $`q`$ is in the box, set $`k=e_C\,q`$ by multiplying each coordinate by the idempotent $`e_C`$, the finite adele that is $`1`$ on $`C`$ and $`0`$ elsewhere. By the definition of $`\Lambda_C`$, $`k`$ lies in the standard lattice $`\widehat{\mathcal O}_E^n`$, so $`-k`$ lies there as well. The vector $`z=q-k`$ has every coordinate zero at each place of $`C`$. Since [the standard finite adelic lattice fixes the vacuum under the finite Heisenberg operators](grh_fin_heis_op_vac_elem.md), $`\varrho_f(-k)\varphi^\circ_V=\varphi^\circ_V`$. The [composition law for finite adelic Heisenberg operators](grh_fin_heis_op_fin_heis_op.md) therefore gives

```math
\varrho_f(q)\varphi^\circ_V=\varrho_f(q)\varrho_f(-k)\varphi^\circ_V=\lambda\,\varrho_f(z)\varphi^\circ_V,
```

where $`\lambda=\psi_0\bigl(\overline{c_0}\sum_{i\in n}\overline{(-k_i)}\,q_i\bigr)`$ is the scalar from that law, with $`\psi_0`$ the [additive character attached to the Weil data](../definitions/grh_std_lattice_psi0.md), $`c_0`$ viewed as a finite adele and the bars on finite adeles denoting the CM involution. Complex linearity and the vanishing already proved for $`z`$ give $`L(I_V(u)(\varrho_f(q)\varphi^\circ_V))=\lambda L(I_V(u)(\varrho_f(z)\varphi^\circ_V))=0`$. Hence $`T(\varrho_V(a)\varphi^\circ_V)=0`$ in both cases. The extensionality lemma now gives $`T=0`$, and $`P^S_V f=f`$ gives $`L(f)=T(f)=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L182-L188)

```lean
/-- Let P^S f = f (`Space.projOn`), and let L be a bounded linear map from 𝒮(V) to a complex Banach
space Y killing v_P ⊗ ϱ_f(y)vac (`Space.finHeisOp`) for all polynomials P and all finite y zero
above S ∪ S̄. Then L(f) = 0. -/
lemma ext_integrated {L : _ →L[ℂ] Y} (H : ∀ P y, (∀ i, ∀ w ∈ S.conjClosure, y i w = 0) →
  L (V.integrated (polyVector _ P)
  (V.finHeisOp y V.vacElem)) = 0) : L f = 0 := h ▸ congr($((V.ext_of_vacElem 1 fun y ↦ by
  simp [-mem_integralBox, projOn_finHeisOp, apply_ite,
    V.projReal_vacElem ▸ (exists_rho_integrated_eq ..).choose_spec _]; intro k
  erw [← finHeisOp_vacElem (neg_mem k), finHeisOp_finHeisOp, map_smul, map_smul, isClosed_property
    denseRange_polyVector (L ∘L .flip _ _).isClosed_ker (H · _ _)] <;> aesop : L ∘L _ = 0)) f)
```
