---
type: lemma
title: "Right-translation equivariance of the theta integral under the pair Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_lift_equivariant]
uses_definitions: [grh_theta_integral, grh_pair_weil, grh_pair_theta_ker, grh_weil_data, grh_space_2, grh_aut_char, grh_space_theta, grh_space_quot_measure, grh_theta_kernel_swap, grh_space_lift, grh_pair_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaIntegral_pairWeil"
  module: "Lib.Weil.DualPair.ThetaIntegralLaws"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ThetaIntegralLaws.lean"
  lines: "71-73"
  statement_hash: "63af3c6ce193"
  proof_hash: "ba8fbb7f8b4a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$ be sign vectors. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, respectively. For such a space the frame carries its Gram matrix to the diagonal matrix of its signs at every infinite place and to the identity at the finite places. Write $`G_s=G(E,s)`$ and $`G_{s'}=G(E,s')`$ for the full adelic unitary groups in these frames. Thus $`G_s`$ has a factor $`U(\mathrm{diag}s)(\mathbb C)`$ at each infinite place and finite factor $`U(I_n)(\mathbb A_{E,f})`$, with the analogous description for $`G_{s'}`$.

Let $`\alpha,\beta\in\widehat{[U(1)]}`$ be [continuous circle-valued characters](../definitions/grh_aut_char.md) of the norm-one adeles that are trivial on rational points. Set $`X=\mathcal S(\mathrm{Hom}(S,T))`$ and let $`\omega_{\alpha,\beta}`$ be the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) on $`X`$. For $`u\in X`$ write $`I_u=\int_{[U(T)]}\theta^{S,T}_{\alpha,\beta}(u)`$ for the [theta integral](../definitions/grh_theta_integral.md). For $`g\in G_s`$ it is given by

```math
I_u(g)=\int_{G_{s'}}\theta_{\mathrm{Hom}(S,T)}\bigl(\omega_{\alpha,\beta}(g,h)u\bigr)\,d\mu_T(h),
```

where $`\theta_{\mathrm{Hom}(S,T)}`$ is the [theta functional](../definitions/grh_space_theta.md) and $`\mu_T`$ is the [cutoff-weighted Haar measure](../definitions/grh_space_quot_measure.md) on $`G_{s'}`$ used to compute integrals over $`\Gamma_T\backslash G_{s'}`$. The Bochner integral takes value zero for a nonintegrable integrand.

For every $`f\in X`$, every $`p=(p_1,p_2)\in G_s\times G_{s'}`$, and every $`g\in G_s`$, one has

```math
I_{\omega_{\alpha,\beta}(p_1,p_2)f}(g)=I_f(gp_1).
```

## Proof

Let $`K=\mathcal K^{S,T}_{\alpha,\beta}`$ be the [theta kernel of the pair](../definitions/grh_pair_theta_ker.md) and let $`K'=K^{\mathrm{swap}}`$ be the [swapped kernel](../definitions/grh_theta_kernel_swap.md) for $`(T,S)`$. By construction, $`K'`$ has the same theta functional as $`K`$ and its representation satisfies $`\omega_{K'}(h,x)=\omega_{\alpha,\beta}(x,h)`$ for $`h\in G_{s'}`$ and $`x\in G_s`$. Let $`\mathbf 1:G_{s'}\to\mathbb C`$ be the constant function with value $`1`$. For every $`u\in X`$ and $`x\in G_s`$, unfolding the definition of the [theta lift](../definitions/grh_space_lift.md) $`\Theta_{K'}`$ gives

```math
\Theta_{K'}(u,\mathbf 1)(x)
=\int_{G_{s'}}\theta_{\mathrm{Hom}(S,T)}\bigl(\omega_{\alpha,\beta}(x,h)u\bigr)\cdot 1\,d\mu_T(h)
=I_u(x).
```

The last equality follows from multiplication by $`1`$ and the definitions of the [pair theta kernel](../definitions/grh_pair_theta.md) $`\theta^{S,T}_{\alpha,\beta}`$ and of the theta integral. Both integrals therefore have the same integrand and measure, with the same convention for nonintegrable integrands.

Constant functions are automorphic, so $`\mathbf 1`$ is automorphic for $`T`$. Apply the [right-translation equivariance of the theta lift](grh_lift_equivariant.md) to $`K'`$ and this automorphic function, with datum $`f`$, translating element $`p_2`$ in the integrated group $`G_{s'}`$, translating element $`p_1`$ in the output group $`G_s`$, and evaluation point $`g`$. It gives

```math
\Theta_{K'}(f,\mathbf 1)(gp_1)
=\Theta_{K'}\bigl(\omega_{K'}(p_2,p_1)f,\ h\mapsto\mathbf 1(hp_2)\bigr)(g).
```

The translated function is again $`\mathbf 1`$, and $`\omega_{K'}(p_2,p_1)=\omega_{\alpha,\beta}(p_1,p_2)`$. Substituting these identities and the lift formula gives $`I_f(gp_1)=I_{\omega_{\alpha,\beta}(p_1,p_2)f}(g)`$. Reversing the equality proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ThetaIntegralLaws.lean#L71-L73)

```lean
lemma thetaIntegral_pairWeil p g : thetaIntegral S T α β (pairWeil S T α β p f) g =
  thetaIntegral S T α β f (g * p.1) :=
  by simpa [lift] using! ((pairThetaKer ..).swap.lift_equivariant (isAutomorphic_const _ 1) ..).symm
```
