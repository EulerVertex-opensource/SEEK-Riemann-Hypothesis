---
type: lemma
title: "Multiplication law for Weil operators"
status: draft
source:
  kind: note
depends_on: [grh_gap_integrated_eq_smul, grh_weil_model_complete_schwartz_bruhat, grh_is_vacuum_continuous, grh_map_integrated_eq_integral, grh_norm_apply_le]
uses_definitions: [grh_heisenberg_2, grh_heisenberg_is_vacuum, grh_is_vacuum_model, grh_is_vacuum_heis_op, grh_is_vacuum_vac_elem, grh_model_eval, grh_is_vacuum_heis_rep, grh_heisenberg_rep, grh_rep_integrated, grh_kernel_integral]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.weilOp_mul"
  module: "Lib.Weil.Construction.WeilOperators"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/WeilOperators.lean"
  lines: "49-50"
---

## Statement

Let $`W`$ be a second-countable topological abelian group, written additively, with its Borel $`\sigma`$-algebra and an additive Haar measure $`\mu`$. Let $`H`$ be a [Heisenberg structure](../definitions/grh_heisenberg_2.md) on $`W`$ with bicharacter $`\beta=\beta_H`$, and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Let $`G`$ be a group equipped with a topology, acting jointly continuously on $`W`$ by additive automorphisms, let $`c\colon G\times G\to\mathbb C`$, and let $`B`$ be a multiplier action of $`G`$ for $`(H,\mu,e)`$ with cocycle $`c`$: each $`g\in G`$ preserves $`\beta`$ and $`\mu`$, and $`B`$ provides a continuous multiplier $`\Delta\colon G\to\mathbb C`$ with $`\Delta(1)=1`$, $`\Delta(g^{-1})=\overline{\Delta(g)}`$ and, for all $`g,h\in G`$,

```math
\Delta(g)\Delta(h)\Delta((gh)^{-1})\int_W\left(\int_W e(h\cdot x)\,e((gh)\cdot y)\,\beta(x,y)\,e(x+y)\,d\mu(y)\right)d\mu(x)=c(g,h),
```

with the convention that the integral of a nonintegrable function is $`0`$. Let $`\mathcal S(H)`$ be the [vacuum model](../definitions/grh_is_vacuum_model.md), $`\varphi^\circ_H\in\mathcal S(H)`$ the [vacuum element](../definitions/grh_is_vacuum_vac_elem.md) and $`\varrho(x)`$ the [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md). For $`g\in G`$ let $`\omega_B(g)`$ be the Weil operator of $`B`$ at $`g`$, the continuous complex-linear endomorphism of $`\mathcal S(H)`$ given by

```math
\omega_B(g)v=\Delta(g)\int_W v(y)\,\varrho(g\cdot y)\varphi^\circ_H\,d\mu(y).
```

Fix $`g\in G`$ and assume that $`c(g',1)=1`$ for every $`g'\in G`$. Then for every $`h\in G`$,

```math
\omega_B(g)\circ\omega_B(h)=c(g,h)\,\omega_B(gh).
```

## Proof

Write $`M=\mathcal S(H)`$, $`\varphi^\circ=\varphi^\circ_H`$ and $`\omega=\omega_B`$, and for $`s\in G`$ put

```math
F_s(v)=\int_W v(y)\,\varrho(s\cdot y)\varphi^\circ\,d\mu(y)\qquad(v\in M),
```

so that $`\omega(s)=\Delta(s)F_s`$. By [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), $`M`$ is a complex Banach space. Letting $`\varrho`$ be the [Heisenberg representation on the vacuum model](../definitions/grh_is_vacuum_heis_rep.md), for each $`s\in G`$ the transported family $`\varrho_s(y)=\varrho(s\cdot y)`$ ($`y\in W`$) is again a [Heisenberg representation](../definitions/grh_heisenberg_rep.md) of $`H`$ on $`M`$: each $`\varrho_s(y)`$ is a continuous complex-linear isometry of $`M`$, the representation law $`\varrho_s(y)(\varrho_s(z)u)=\beta(y,z)\,\varrho_s(y+z)u`$ holds because $`s`$ acts additively and preserves $`\beta`$, and $`(y,u)\mapsto\varrho(s\cdot y)u`$ is jointly continuous on $`W\times M`$ by joint continuity of the $`G`$-action on $`W`$ and of $`\varrho`$. Hence $`\varrho_s`$ has an [integrated form](../definitions/grh_rep_integrated.md) $`I_{\varrho_s}\colon M\to\mathcal L_{\mathbb C}(M,M)`$, defined as the [kernel integral](../definitions/grh_kernel_integral.md) $`I^{\mathrm{id}}_{\varrho_s}`$ (using continuity of the orbit maps $`y\mapsto\varrho_s(y)u`$ and $`\|\varrho_s(y)u\|=\|u\|`$). Explicitly, for all $`v,u\in M`$, $`v`$ is continuous (by [continuity of functions in the vacuum model](grh_is_vacuum_continuous.md)) and $`\mu`$-integrable, and $`y\mapsto\varrho(s\cdot y)u`$ is continuous on the second-countable space $`W`$ (so its image is separable), whence the integrand $`y\mapsto v(y)\,\varrho(s\cdot y)u`$ is strongly measurable with integrable norm $`|v(y)|\,\|u\|`$, and therefore Bochner integrable. In particular, $`F_s(v)=I_{\varrho_s}(v)(\varphi^\circ)`$, and the operator-norm bound for the [kernel integral](../definitions/grh_kernel_integral.md) gives $`\|I_{\varrho_s}(v)\|_{\mathrm{op}}\le\|v\|`$, so

```math
\|F_s(v)\|\le\|v\|\,\|\varphi^\circ\|\qquad(v\in M),
```

making $`F_s\colon M\to M`$ a bounded complex-linear operator of norm at most $`\|\varphi^\circ\|`$. By [commutation with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) (applicable since $`M`$ is complete), every bounded complex-linear map $`T\colon M\to Y`$ into a complex Banach space $`Y`$ satisfies $`T\bigl(I_{\varrho_s}(v)u\bigr)=\int_W v(y)\,T\bigl(\varrho(s\cdot y)u\bigr)\,d\mu(y)`$, in particular for $`T=F_{s'}`$, $`T=\varrho(x)`$, and every evaluation $`T=\mathrm{ev}_x`$ (the [evaluation maps](../definitions/grh_model_eval.md)). We use that $`\beta(x,0)=1`$ and $`\beta(x,y)\beta(y,x)=\beta(x+y,x+y)=1`$, so that $`\beta(y,-x)=\beta(y,x)^{-1}=\beta(x,y)`$. By [the integrated action on the vacuum model](grh_gap_integrated_eq_smul.md), for all $`v,w\in M`$,

```math
\int_W v(y)\,\varrho(y)w\,d\mu(y)=w(0)\,v.\qquad(1)
```

**Claim 1.** For $`s\in G`$, $`z\in W`$ and $`u\in M`$, $`F_s(\varrho(z)u)=\varrho(s\cdot z)F_s(u)`$.

Indeed, $`(\varrho(z)u)(y)=\beta(z,y)u(y-z)`$. Substituting $`y=t+z`$ (Haar measure is translation invariant) and using $`\beta(z,t+z)=\beta(z,t)`$,

```math
F_s(\varrho(z)u)=\int_W \beta(z,t)\,u(t)\,\varrho(s\cdot t+s\cdot z)\varphi^\circ\,d\mu(t).
```

Since $`s`$ preserves $`\beta`$, $`\varrho(s\cdot z)\varrho(s\cdot t)=\beta(s\cdot z,s\cdot t)\varrho(s\cdot z+s\cdot t)=\beta(z,t)\varrho(s\cdot(z+t))`$, so the integrand is $`u(t)\varrho(s\cdot z)\varrho(s\cdot t)\varphi^\circ`$, and taking the bounded operator $`\varrho(s\cdot z)`$ out of the integral proves the claim.

**Claim 2.** $`\omega(1)=\mathrm{id}_M`$. By (1) with $`w=\varphi^\circ`$, $`F_1(v)=\varphi^\circ(0)v=v`$, and $`\Delta(1)=1`$.

**Claim 3.** For $`g,h\in G`$ and $`a=(gh)^{-1}`$, $`\omega(a)\omega(g)\omega(h)=c(g,h)\,\mathrm{id}_M`$.

For $`s,s'\in G`$ and $`w\in M`$, $`F_{s'}w=I_{\varrho_{s'}}(w)\varphi^\circ`$; since $`F_s\colon M\to M`$ is bounded complex-linear (with $`\|F_s\|_{\mathrm{op}}\le\|\varphi^\circ\|`$) and $`M`$ is complete, [commutation with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) and Claim 1 give

```math
F_sF_{s'}w=\int_W w(y)\,F_s\bigl(\varrho(s'\cdot y)\varphi^\circ\bigr)\,d\mu(y)=\int_W w(y)\,\varrho(ss'\cdot y)\,F_s\varphi^\circ\,d\mu(y).\qquad(2)
```

Since the right-hand side of (2) is $`I_{\varrho_{ss'}}(w)(F_s\varphi^\circ)`$, applying the bounded operator $`F_a`$ to (2) with $`(s,s')=(g,h)`$, commuting $`F_a`$ with the integral by [commutation with the integrated Heisenberg action](grh_map_integrated_eq_integral.md), and using Claim 1 once more, then (1), we get, since $`agh=1`$,

```math
F_aF_gF_hw=\int_W w(y)\,\varrho(y)\,q\,d\mu(y)=q(0)\,w,\qquad q=F_aF_g\varphi^\circ .
```

By (2) with $`(s,s')=(a,g)`$ and $`w=\varphi^\circ`$, and the substitution $`x\mapsto h\cdot x`$ (which preserves $`\mu`$, with $`ag=h^{-1}`$),

```math
q=\int_W e(x)\,\varrho(h^{-1}\cdot x)F_a\varphi^\circ\,d\mu(x)=\int_W e(h\cdot x)\,\varrho(x)F_a\varphi^\circ\,d\mu(x),
```

so, evaluating at $`0`$ and using $`\beta(x,0)=1`$, $`q(0)=\int_W e(h\cdot x)\,(F_a\varphi^\circ)(-x)\,d\mu(x)`$. Evaluating $`F_a\varphi^\circ`$ at $`-x`$ and substituting $`y\mapsto(gh)\cdot y`$ (recall $`a(gh)=1`$), then using $`\beta(y,-x)=\beta(x,y)`$ and the evenness of $`e`$,

```math
(F_a\varphi^\circ)(-x)=\int_W e(y)\,\beta(a\cdot y,-x)\,e(-x-a\cdot y)\,d\mu(y)=\int_W e((gh)\cdot y)\,\beta(x,y)\,e(x+y)\,d\mu(y).
```

All integrands here are integrable: $`e`$ and its transports by the continuous measure-preserving maps are continuous and integrable, $`u\in M`$ is continuous by [continuity of functions in the vacuum model](grh_is_vacuum_continuous.md) with $`|u(x)|\le\|u\|`$ by [the pointwise bound](grh_norm_apply_le.md), and $`\beta`$ is continuous of modulus one. Hence $`q(0)`$ is exactly the iterated integral in the cocycle identity, and

```math
\omega(a)\omega(g)\omega(h)w=\Delta(a)\Delta(g)\Delta(h)\,q(0)\,w=c(g,h)\,w .
```

**Conclusion.** Fix $`h\in G`$ and put $`k=gh`$. Claim 3 for the pair $`(k^{-1},1)`$, for which $`(k^{-1}\cdot1)^{-1}=k`$, gives with Claim 2 and the hypothesis $`c(k^{-1},1)=1`$ that $`\omega(k)\omega(k^{-1})=\mathrm{id}_M`$. Claim 3 for the pair $`(g,h)`$ gives $`\omega(k^{-1})\omega(g)\omega(h)=c(g,h)\,\mathrm{id}_M`$. Composing on the left with $`\omega(k)`$ and using linearity,

```math
\omega(g)\circ\omega(h)=c(g,h)\,\omega(k)=c(g,h)\,\omega(gh).
```

## Formalization

```lean
/-- Cocycle relation for the Weil operators ω attached to a vacuum e and an action with cocycle
c: if c(g,1) = 1 for all g, then ω(g)ω(h) = c(g,h)·ω(gh). -/
lemma weilOp_mul (h1 : ∀ g, c g 1 = 1) h : weilOp B g * weilOp B h = c g h • weilOp B (g * h)
```
