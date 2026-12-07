---
type: lemma
title: "Averaging a K-highest vector against the conjugate weight minors"
status: draft
source:
  kind: note
depends_on: [grh_gap_is_hol_of_weight_coeff_map, grh_gap_integral_mul_conj_weight_minors]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_is_unitary_rep_2, grh_weight_minors, grh_haar_k, grh_k_type_norm_sq, grh_is_hol_of_weight, grh_exp_u_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.IsKHighest.integral_conj_weightMinors_smul"
  module: "Lib.DiscreteSeries.Rigidity.KernelFixes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/KernelFixes.lean"
  lines: "44-48"
---

## Statement

Let $`n`$ be a finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`A\in\mathbb N`$, $`h\in\mathbb R`$, and let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$. Let $`X`$ be a complex normed space, let $`\pi`$ be a representation of the indefinite unitary group $`U(J_\varepsilon)`$ on $`X`$ by bounded operators that is a [unitary representation for a form](../definitions/grh_is_unitary_rep_2.md) $`B`$ with growth exponent $`A`$, let $`M`$ be a complex vector space with a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\rho`$, and let $`\iota\colon M\to X`$ be a linear map such that $`\rho`$ is the derived action of $`\pi`$ along $`\iota`$. Let $`\nu\colon n\to\mathbb Z`$ be $`K`$-dominant for the order $`-l`$, and let $`v\in M`$ be a $`K`$-highest weight vector of weight $`\nu`$ for $`l`$. Then for every continuous linear functional $`\varphi\colon X\to\mathbb C`$,

```math
\int_{K_\varepsilon}\overline{m_\nu(k)}\,\varphi\bigl(\pi(k)\,\iota v\bigr)\,dk_\varepsilon=\lVert m_\nu\rVert^2_{L^2(K_\varepsilon)}\,\varphi(\iota v),
```

where $`m_\nu`$ is the [weight-minor function](../definitions/grh_weight_minors.md), $`K_\varepsilon=U(J_\varepsilon)\cap U(n)`$ carries its [normalized Haar measure](../definitions/grh_haar_k.md) $`dk_\varepsilon`$, and $`\lVert m_\nu\rVert^2_{L^2(K_\varepsilon)}`$ is the [squared](../definitions/grh_k_type_norm_sq.md) $`L^2`$-norm of the weight minors.

## Proof

Here $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`U(J_\varepsilon)=\{g\in\mathrm{GL}_n(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$, and $`\mathfrak u(J_\varepsilon)=\{Y:Y^*J_\varepsilon+J_\varepsilon Y=0\}`$, with its [exponential map](../definitions/grh_exp_u_2.md) into $`U(J_\varepsilon)`$. The hypothesis that $`\rho`$ is the derived action of $`\pi`$ along $`\iota`$ means: for all $`Y\in\mathfrak u(J_\varepsilon)`$ and $`y\in M`$, the map $`s\mapsto\pi(\exp(sY))\,\iota y`$ from $`\mathbb R`$ to $`X`$ is differentiable at $`s=0`$ with derivative $`\iota(\rho(Y)y)`$. The hypothesis that $`v`$ is $`K`$-highest of weight $`\nu`$ for $`l`$ means: $`\rho(e_{aa})v=\nu(a)v`$ for all $`a`$, and $`\rho(e_{ab})v=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l(b)< l(a)`$.

**Step 1 (the coefficient).** Put $`o=-l`$, and for $`g\in U(J_\varepsilon)`$ let $`c(g)=\varphi\circ\pi(g)\circ\iota\colon M\to\mathbb C`$, a complex-linear map. Let $`F(q)=\varphi(\pi(q)\,\iota v)=c(q)\,v`$ for $`q\in U(J_\varepsilon)`$, viewed as a function of maps from the one-point set $`\{*\}`$ to $`U(J_\varepsilon)`$.

**Step 2 (hypotheses of the holomorphy lemma).** We apply [the holomorphy of coefficients](grh_gap_is_hol_of_weight_coeff_map.md) of $`K`$-highest vectors with $`\Phi=\{*\}`$, $`\varepsilon'=\varepsilon`$, the order $`o=-l`$, $`\rho_*=\rho`$, $`x_*=v`$, $`u_*=\nu`$, the Banach space $`\mathbb C`$ in place of $`X`$, $`c_*=c`$, and the continuous multilinear form $`\ell(z)=z_*`$ on $`\mathbb C^{\{*\}}`$. With these choices, the function of that lemma is $`q\mapsto c(q_*)v=F(q)`$. We check its hypotheses.

(a) *$`o`$ is injective.* Since $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$, it is injective. Hence $`-l(a)=-l(b)`$ implies $`l(a)=l(b)`$, and then $`a=b`$.

(b) *$`v`$ is $`K`$-highest of weight $`\nu`$ for the parameter $`-o`$ and the signs $`\varepsilon`$.* We have $`-o=l`$, and the condition $`o(a)< o(b)`$ is equivalent to $`l(b)< l(a)`$. So this is exactly the hypothesis on $`v`$.

(c) *Claim: $`c`$ is a coefficient map for $`\rho`$.* Let $`g\in U(J_\varepsilon)`$, $`Y\in\mathfrak u(J_\varepsilon)`$, $`y\in M`$ and $`t\in\mathbb R`$. The matrices $`tY`$ and $`(s-t)Y`$ commute, so $`\exp(sY)=\exp(tY)\exp((s-t)Y)`$. Since $`\pi`$ is a homomorphism,

```math
c(g\exp(sY))\,y=L\bigl(\pi(\exp((s-t)Y))\,\iota y\bigr),\qquad L=\varphi\circ\pi(g\exp(tY)).
```

By the derived-action hypothesis, $`r\mapsto\pi(\exp(rY))\iota y`$ has derivative $`\iota(\rho(Y)y)`$ at $`r=0`$. Composing with the translation $`s\mapsto s-t`$, whose derivative is $`1`$, shows that $`s\mapsto\pi(\exp((s-t)Y))\iota y`$ has derivative $`\iota(\rho(Y)y)`$ at $`s=t`$. Now $`L`$ is a bounded linear map $`X\to\mathbb C`$, because $`\pi(g\exp(tY))`$ is a bounded operator and $`\varphi`$ is continuous. Composing with $`L`$ therefore preserves differentiability. So $`s\mapsto c(g\exp(sY))y`$ is differentiable at $`t`$ with derivative $`L(\iota(\rho(Y)y))=c(g\exp(tY))(\rho(Y)y)`$, which proves the claim.

(d) *Continuity.* For each $`y\in M`$, the map $`g\mapsto\pi(g)\iota y`$ is continuous, by the strong-continuity condition of a [unitary representation](../definitions/grh_is_unitary_rep_2.md). Composing with the continuous $`\varphi`$ shows that $`g\mapsto c(g)y`$ is continuous.

(e) The form $`\ell(z)=z_*`$ is continuous and complex multilinear, since it is linear in its single variable.

By the lemma, $`F`$ is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`\nu`$ for $`\varepsilon`$, the order $`-l`$ and $`\varepsilon'=\varepsilon`$.

**Step 3 (reproducing formula).** By (d) with $`y=v`$, $`F`$ is continuous. The order $`-l`$ is injective by (a), and $`\nu`$ is $`K`$-dominant for $`-l`$ by hypothesis. By [the reproducing formula for holomorphic functions](grh_gap_integral_mul_conj_weight_minors.md) of a $`K`$-dominant weight, with $`o=-l`$ and $`w=\nu`$,

```math
\int_{K_\varepsilon}F(k)\,\overline{m_\nu(k)}\,dk_\varepsilon=\lVert m_\nu\rVert^2_{L^2(K_\varepsilon)}\,F(1).
```

**Step 4 (conclusion).** Since $`\pi`$ is a monoid homomorphism, $`\pi(1)`$ is the identity, so $`F(1)=\varphi(\iota v)`$. Multiplication in $`\mathbb C`$ is commutative, so $`F(k)\overline{m_\nu(k)}=\overline{m_\nu(k)}\,\varphi(\pi(k)\iota v)`$ for all $`k`$. Substituting both facts into Step 3 gives

```math
\int_{K_\varepsilon}\overline{m_\nu(k)}\,\varphi\bigl(\pi(k)\,\iota v\bigr)\,dk_\varepsilon=\lVert m_\nu\rVert^2_{L^2(K_\varepsilon)}\,\varphi(\iota v).
```

## Formalization

```lean
lemma HCParam.IsKHighest.integral_conj_weightMinors_smul {h} {ν : HCParam ε} (hx :
  l.IsKHighest ρ ν v) [hg : l.HasGap h] (hν : IsKDominant ε (-l) ν) (φ :
  _ →L[ℂ] ℂ) : ∫ k, conj (weightMinors ν k) * φ (π k (ι v)) ∂haarK ε = ν.kTypeNormSq * φ (ι v) :=
```
