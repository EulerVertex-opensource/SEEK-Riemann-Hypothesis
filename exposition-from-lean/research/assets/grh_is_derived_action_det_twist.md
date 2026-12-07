---
type: lemma
title: "Derived action of the determinant-twisted Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_has_deriv_at_real_weil]
uses_definitions: [grh_weil_deriv, grh_exp_u_2, grh_det_twist, grh_poly_vector, grh_real_weil, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "isDerivedAction_detTwist"
  module: "Lib.Weil.Fock.OscillatorPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/OscillatorPair.lean"
  lines: "99-104"
  statement_hash: "015317554494"
  proof_hash: "5a84255694c2"
---

## Statement

Let $`R`$ and $`C`$ be finite index sets, and write $`M_I=\mathrm{Mat}_{I\times I}(\mathbb C)`$. Let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign functions, with diagonal matrices $`J`$ and $`J'`$, respectively. Write $`U(J)=\{g\in\mathrm{GL}_R(\mathbb C)\mid g^*Jg=J\}`$ and $`\mathfrak u(J)=\{Y\in M_R\mid Y^*J+JY=0\}`$, and use the analogous notation for $`J'`$. For $`Y\in\mathfrak u(J)`$, let $`\exp Y\in U(J)`$ denote the [matrix exponential viewed as an element](../definitions/grh_exp_u_2.md) of $`U(J)`$.

Let $`P_C=\mathbb C[X_i\mid i\in C]`$ and let $`\rho\colon M_R\to\mathrm{End}_{\mathbb C}(P_C)`$ be a complex-linear Lie algebra action, so that it preserves commutators. Fix a monoid homomorphism $`f\colon U(J)\to U(J')`$, an integer $`\gamma`$, a complex-linear map $`F\colon M_R\to M_C`$, and a unit $`c\in\mathbb Z^\times=\{1,-1\}`$. Assume that, as a complex-linear map,

```math
\rho=(d\omega_{\varepsilon'}\circ F)+\gamma\,\bigl(A\mapsto\mathrm{tr}(A)\mathrm{id}_{P_C}\bigr),
```

and that for every $`Y\in\mathfrak u(J)`$ the underlying matrix of $`f(\exp Y)`$ is $`cF(\exp(cY))`$. Here $`d\omega_{\varepsilon'}`$ is the [Weil derivative](../definitions/grh_weil_deriv.md), $`d\omega_{\varepsilon'}(B)=\sum_{a,b\in C}B_{ab}\,R_a\circ L_b`$, where the raising operator $`R_a`$ is multiplication by $`X_a`$ for a positive sign and $`-\partial_{X_a}`$ for a negative sign, and the lowering operator $`L_b`$ is $`\partial_{X_b}`$ for a positive sign and multiplication by $`X_b`$ for a negative sign. The coefficients $`c`$ and $`\gamma`$ in complex scalar operations are taken via their integer values.

Write $`\omega^\infty_{\varepsilon'}`$ for the [Weil representation](../definitions/grh_real_weil.md) on the Fock space $`\mathcal F_{\varepsilon'}`$, equipped with its $`L^1`$ norm for the measure $`\pi^{-|C|}`$ times Lebesgue measure on $`\mathbb C^C`$. Let $`v\colon P_C\to\mathcal F_{\varepsilon'}`$, $`p\mapsto v_p`$, be the [polynomial vector map](../definitions/grh_poly_vector.md), given by $`v_p(x)=p(\zeta(x))\exp(-\sum_{i\in C}|x_i|^2/2)`$, where $`\zeta_i(x)=\overline{x_i}`$ at positive coordinates and $`\zeta_i(x)=x_i`$ at negative coordinates. Let $`\pi_f=(\det)^\gamma\,\omega^\infty\circ f`$ be the [determinant twist](../definitions/grh_det_twist.md), $`\pi_f(g)=\det(g)^\gamma\,\omega^\infty_{\varepsilon'}(f(g))`$. Then for every $`Y\in\mathfrak u(J)`$ and every $`p\in P_C`$, the curve $`t\mapsto\pi_f(\exp(tY))v_p`$, for real $`t`$, is differentiable at $`0`$ in the Fock-space norm and has derivative $`v_{\rho(Y)p}`$.

## Proof

Fix $`Y\in\mathfrak u(J)`$ and $`p\in P_C`$. Since $`\mathfrak u(J)`$ is a real vector subspace, $`tY\in\mathfrak u(J)`$ for every real $`t`$. By the definition of the [determinant twist](../definitions/grh_det_twist.md),

```math
\pi_f(\exp(tY))\,v_p=a(t)\,b(t),\qquad a(t)=\det(\exp tY)^\gamma,\qquad b(t)=\omega^\infty_{\varepsilon'}\bigl(f(\exp(tY))\bigr)\,v_p,
```

where $`\det(\exp tY)`$ is the determinant of the matrix $`\exp(tY)`$, which is invertible, so the integer power is defined. Norms on matrix spaces are operator norms; all norms on a finite-dimensional space are equivalent, so differentiability of matrix curves does not depend on this choice.

**Step 1 (exponential curves).** *Claim: for every square complex matrix $`A`$, the curve $`t\mapsto\exp(tA)`$ takes the value $`1`$ at $`t=0`$ and is differentiable at $`0`$ with derivative $`A`$.* The value at $`0`$ is the constant term of the series. For real $`t`$,

```math
\Bigl\|\exp(tA)-1-tA\Bigr\|=\Bigl\|\sum_{k\ge2}\frac{t^kA^k}{k!}\Bigr\|\le\sum_{k\ge2}\frac{|t|^k\|A\|^k}{k!}\le|t|^2\|A\|^2e^{|t|\|A\|},
```

and the right side is $`o(|t|)`$ as $`t\to0`$.

**Step 2 (the determinant factor).** *Claim (Jacobi's formula at the identity): if a curve $`g`$ of $`n\times n`$ complex matrices satisfies $`g(0)=1`$ and is differentiable at $`0`$ with derivative $`Z`$, then $`t\mapsto\det g(t)`$ is differentiable at $`0`$ with derivative $`\mathrm{tr}Z`$.* Expand $`\det(1+H)`$ by the Leibniz formula as a sum over permutations $`\sigma`$ of $`\mathrm{sgn}(\sigma)\prod_i(\delta_{i\sigma(i)}+H_{i\sigma(i)})`$. For $`\sigma=\mathrm{id}`$ the product is $`\prod_i(1+H_{ii})=1+\sum_iH_{ii}+(\text{monomials of degree}\ge2\text{ in the entries of }H)`$. For $`\sigma\ne\mathrm{id}`$ at least two indices satisfy $`\sigma(i)\ne i`$, and each contributes a factor $`H_{i\sigma(i)}`$, so the product is a sum of monomials of degree at least $`2`$. Hence $`\det(1+H)=1+\mathrm{tr}H+q(H)`$, where $`q`$ is a polynomial whose monomials all have degree at least $`2`$, so there is $`K`$ with $`|q(H)|\le K\|H\|^2`$ for $`\|H\|\le1`$. Write $`g(t)=1+tZ+r(t)`$ with $`\|r(t)\|=o(|t|)`$. Then

```math
\det g(t)=1+t\mathrm{tr}Z+\mathrm{tr}r(t)+q\bigl(tZ+r(t)\bigr)=1+t\mathrm{tr}Z+o(|t|),
```

because $`|\mathrm{tr}r(t)|\le n\|r(t)\|`$ and $`\|tZ+r(t)\|^2=O(t^2)`$.

By Step 1 with $`A=Y`$ and the claim, $`t\mapsto\det(\exp tY)`$ has value $`1`$ and derivative $`\mathrm{tr}Y`$ at $`0`$. The map $`z\mapsto z^\gamma`$ is holomorphic on $`\mathbb C\setminus\{0\}`$ with derivative $`\gamma z^{\gamma-1}`$, which equals $`\gamma`$ at $`z=1`$. The chain rule (a complex-differentiable function composed with a real-differentiable curve) gives

```math
a(0)=1,\qquad a'(0)=\gamma\mathrm{tr}Y.
```

**Step 3 (the curve in $`U(J')`$).** Put $`h(t)=f(\exp(tY))\in U(J')`$. Since $`\exp(0)=1`$ and $`f`$ is a monoid homomorphism, $`h(0)=f(1)=1`$. Apply the hypothesis on $`f`$ to $`tY\in\mathfrak u(J)`$. Since $`c(tY)=t(cY)`$, the underlying matrix of $`h(t)`$ is

```math
h(t)=c\,F\bigl(\exp(t\,cY)\bigr).
```

The map $`cF\colon M_R\to M_C`$ is complex-linear, hence real-linear, between finite-dimensional spaces, so it is continuous. A continuous linear map carries a curve differentiable at $`0`$ with derivative $`D`$ to a curve differentiable at $`0`$ with derivative equal to the image of $`D`$. By Step 1 with $`A=cY`$, the matrix curve $`t\mapsto h(t)`$ is differentiable at $`0`$ with derivative

```math
cF(cY)=c^2F(Y)=F(Y),
```

since $`c\in\{1,-1\}`$.

**Step 4 (the Weil factor).** By Step 3, the curve $`h\colon\mathbb R\to U(J')`$ satisfies $`h(0)=1`$, and its matrix curve has derivative $`F(Y)`$ at $`0`$. So [the derivative of the Fock-model Weil representation on polynomial vectors](grh_has_deriv_at_real_weil.md), applied with $`\iota=C`$, signs $`\varepsilon'`$, the curve $`h`$ and the matrix $`F(Y)`$, shows that $`b(t)=\omega^\infty_{\varepsilon'}(h(t))v_p`$ is differentiable at $`0`$ in the norm of $`\mathcal F_{\varepsilon'}`$, with

```math
b'(0)=v_{d\omega_{\varepsilon'}(F(Y))p}.
```

Also $`b(0)=\omega^\infty_{\varepsilon'}(1)v_p=v_p`$, because the [Weil representation](../definitions/grh_real_weil.md) is a monoid homomorphism.

**Step 5 (product rule and conclusion).** The product of a complex-valued function and a function with values in a complex normed space, both differentiable at $`0`$, is differentiable at $`0`$. Its derivative is $`a'(0)b(0)+a(0)b'(0)`$, from

```math
a(t)b(t)-a(0)b(0)=(a(t)-a(0))\,b(t)+a(0)\,(b(t)-b(0))
```

and the continuity of $`b`$ at $`0`$. By Steps 2 and 4, the curve $`t\mapsto\pi_f(\exp(tY))v_p`$ is differentiable at $`0`$ with derivative

```math
\gamma\mathrm{tr}(Y)\,v_p+v_{d\omega_{\varepsilon'}(F(Y))p}.
```

By the hypothesis on $`\rho`$, $`\rho(Y)p=d\omega_{\varepsilon'}(F(Y))p+\gamma\mathrm{tr}(Y)\,p`$. The [polynomial vector map](../definitions/grh_poly_vector.md) is complex-linear, so

```math
v_{\rho(Y)p}=v_{d\omega_{\varepsilon'}(F(Y))p}+\gamma\mathrm{tr}(Y)\,v_p,
```

which is the derivative found above. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/OscillatorPair.lean#L99-L104)

```lean
lemma isDerivedAction_detTwist {ρ} F (c : ℤˣ) (hρ : ρ.ρ =
  weilDeriv ε' ∘ₗ F + (γ : ℂ) • (traceLinearMap ..).smulRight 1) (h : ∀ Y, f (expU Y) =
  c • F (NormedSpace.exp (c • Y.1))) : IsDerivedAction (detTwist f γ) (polyVector ε') ρ :=
  fun _ _ ↦ by apply (((hasDerivAt_zpow ..).comp 0 (hasDerivAt_det _ (hasDerivAt_exp_smul_const
  ..))).smul (hasDerivAt_realWeil _ (by simpa [h, smul_comm c] using!
  (hasDerivAt_exp_smul_const ..).map_clm (.mk (c • F))) _)).congr_deriv <;> aesop
```
