---
type: lemma
title: "The product of local joint harmonics gives an edge for the real Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_is_edge_of_is_joint_harmonic, grh_gap_exists_is_joint_harmonic]
uses_definitions: [grh_params_correspond, grh_is_edge_2, grh_real_pair_weil, grh_type_kernel, grh_joint_harmonic, grh_weil_data, grh_fock_dual_pair_std, grh_is_match_2, grh_is_joint_harmonic, grh_poly_vector, grh_ds_kernel, grh_is_half_edge, grh_hom_signs, grh_real_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ParamsCorrespond.isEdge_jointHarmonic"
  module: "Lib.Weil.Lift.Edge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Edge.lean"
  lines: "129-131"
  statement_hash: "619f0145b530"
  proof_hash: "122a5a346b95"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`W`$ for its set of infinite places. Let $`n`$ and $`n'`$ be finite nonempty index sets and let $`s:n\to\{\pm1\}`$ and $`t:n'\to\{\pm1\}`$ be sign functions. Fix weights $`\gamma,\gamma':W\to\mathbb Z`$ and integer parameter families $`l:W\to\mathbb Z^n`$ and $`l':W\to\mathbb Z^{n'}`$.

For $`w\in W`$, let $`D_w=T^{\mathrm{std}}_{\gamma_w,-\gamma'_w}`$ be the [standard Fock dual pair](../definitions/grh_fock_dual_pair_std.md) for the sign vectors $`(t,s)`$. It has row set $`n'`$, column set $`n`$, sign $`+1`$, integer fields $`\gamma_w`$ and $`-\gamma'_w+|n'|`$, and the identity indexing of its variables by $`n'\times n`$. Assume that, for every $`w\in W`$, the parameters $`(l'_w,-l_w)`$ are [matched](../definitions/grh_is_match_2.md) for $`D_w`$, with $`-l_w`$ taken pointwise; that is, $`l`$ and $`l'`$ [correspond](../definitions/grh_params_correspond.md).

Let $`P_w`$ be a chosen polynomial that is [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(D_w,l'_w,-l_w)`$. This choice is arbitrary if no such polynomial exists. Form the polynomial

```math
P=\prod_{w\in W}\mathrm{rename}_{(i,j)\mapsto(w,i,j)}P_w
```

in the variables indexed by $`I=W\times(n'\times n)`$; this is the [joint harmonic polynomial](../definitions/grh_joint_harmonic.md) $`P^{\mathrm{harm}}_{l,l'}`$. Put $`\varepsilon_{w,i,j}=t(i)s(j)`$. The [polynomial Fock vector](../definitions/grh_poly_vector.md) $`v_P`$ for the signs $`\varepsilon`$ is the function on $`\mathbb C^I`$ given by

```math
v_P(z)=P(\zeta(z))\exp\!\left(-\frac12\sum_{a\in I}|z_a|^2\right),\qquad
\zeta_a(z)=\begin{cases}\overline{z_a}&\text{if }\varepsilon_a=1,\\ z_a&\text{if }\varepsilon_a=-1.\end{cases}
```

Let $`G_s=\prod_{w\in W}U(\mathrm{diag}s)`$ and $`G_t=\prod_{w\in W}U(\mathrm{diag}t)`$. On these groups let $`e_{l,s}(x)=\prod_w e_{l_w/2}(x_w)`$ and $`e_{l',t}(y)=\prod_w e_{l'_w/2}(y_w)`$ be the [type kernels](../definitions/grh_type_kernel.md), products of the [discrete-series kernels](../definitions/grh_ds_kernel.md) $`e_\lambda`$ with signs $`s`$ and $`t`$, respectively. Let $`\Omega=\omega^\infty_{\gamma,\gamma'}`$ be the [archimedean pair Weil representation](../definitions/grh_real_pair_weil.md) on the Fock space of signs $`\varepsilon`$. At $`(x,y)\in G_s\times G_t`$, it is the Fock Weil operator associated with the block action $`z_w\mapsto y_wz_wx_w^{-1}`$ on $`n'\times n`$ matrices, multiplied by $`\prod_w(\det y_w)^{\gamma_w}(\det x_w)^{-\gamma'_w}`$.

Then $`v_P`$ is an [edge](../definitions/grh_is_edge_2.md) for $`\Omega`$ from $`e_{l,s}`$ to $`e_{l',t}`$. That is, $`v_P`$ is a [half edge](../definitions/grh_is_half_edge.md) for $`\Omega`$ from $`e_{l,s}`$ to $`e_{l',t}`$ and a half edge for $`\Omega^{\mathrm{sw}}`$ from $`\overline{e_{l',t}}`$ to $`\overline{e_{l,s}}`$, where $`\Omega^{\mathrm{sw}}(y,x)=\Omega(x,y)`$ and the kernels are conjugated pointwise.

## Proof

Fix an infinite place $`w`$. The correspondence hypothesis at $`w`$ says that the parameters $`(l'_w,-l_w)`$ are matched for $`D_w`$. [Matched parameters admit a jointly harmonic polynomial](grh_gap_exists_is_joint_harmonic.md), so there exists a complex polynomial in the $`n'\times n`$ variables that is jointly harmonic for $`(D_w,l'_w,-l_w)`$. By the choice of $`P_w`$, the selected polynomial $`P_w`$ itself has this property. Since $`w`$ was arbitrary, the family $`w\mapsto P_w`$ is jointly harmonic at every infinite place.

Apply [local joint harmonics give an edge for the archimedean Weil representation](grh_is_edge_of_is_joint_harmonic.md) to this family, using the nonemptiness of $`n`$ and $`n'`$. Its conclusion is the edge assertion for the vector obtained by renaming the variables of each $`P_w`$ via $`(i,j)\mapsto(w,i,j)`$, multiplying the resulting polynomials, and applying the polynomial vector map with the signs $`(t\otimes s)_\infty`$, built from the [product sign vector](../definitions/grh_hom_signs.md) $`t\otimes s`$ by [repeating it at each infinite place](../definitions/grh_real_signs.md). The renamed product is exactly $`P`$ by the definition of $`P^{\mathrm{harm}}_{l,l'}`$, and those signs are $`\varepsilon_{w,i,j}=t(i)s(j)`$. The resulting vector is therefore $`v_P`$. That result gives the representation $`\Omega`$ and the two kernels in the asserted order, so its conclusion is precisely the required edge assertion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Edge.lean#L129-L131)

```lean
/-- Let n, n' ≥ 1. If l, l' correspond for the weights γ, γ' and signs s, t, the Fock vector of
the product `jointHarmonic` of joint harmonics is an edge e_l → e_{l'} for the real Weil
representation of weights γ, γ'. -/
lemma ParamsCorrespond.isEdge_jointHarmonic (h : ParamsCorrespond γ γ' l l' s t) :
  IsEdge (realPairWeil γ γ') (typeKernel l s) (typeKernel l' t) (jointHarmonic γ γ' l l' s t) :=
  isEdge_of_isJointHarmonic (epsilon_spec <| h · |>.exists_isJointHarmonic)
```
