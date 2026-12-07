---
type: definition
title: "Theta kernel for consecutive spaces in the Y-chain"
status: draft
depends_on: [grh_pair_theta_ker, grh_space_y, grh_rank_twist, grh_chain_char, grh_data_y, grh_data_tame_char, grh_space_hom, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.thetaKernelY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "42-43"
  statement_hash: "030a673c1fe7"
  proof_hash: "6b9cb73d3d68"
uses_definitions: []
---

## Statement

Let $`P`$ be the fixed parameters, let $`D`$ be admissible data for $`P`$, let $`\vartheta`$ be a [tame character](grh_data_tame_char.md) of $`D`$, and let $`j\in\mathbb N`$. Let $`E`$ be the CM field of $`D`$, and put $`S=Y_j`$ and $`T=Y_{j+1}`$. These are the [chosen framed Hermitian spaces](grh_space_y.md). Their finite basis index sets are $`I_j`$ and $`I_{j+1}`$, respectively, the [index sets](grh_data_y.md) of the $`Y`$-chain. Write $`n=|I_j|`$ and $`n'=|I_{j+1}|`$. The definition applies to every natural number $`j`$, including $`j\ge m`$ with $`m`$ the number of theta lifts, when both chosen spaces are standard.

Let $`\upsilon_1`$ be the restriction of the splitting character from the fixed Weil data on $`E`$ to the norm-one ideles. With $`\vartheta`$ viewed through its underlying automorphic character and $`\mu^0_{j+1}\vartheta^{j+1}`$ the [chain character](grh_chain_char.md), set

```math
\nu=\mu^0_{j+1}\vartheta^{j+1},\qquad a=\nu\upsilon_1^{\lfloor n/2\rfloor},\qquad b=\nu\upsilon_1^{\lfloor n'/2\rfloor}.
```

These are continuous circle-valued characters of the norm-one ideles, trivial on rational points; $`a`$ and $`b`$ are [rank twists](grh_rank_twist.md) of $`\nu`$. Put $`H=\mathrm{Hom}(S,T)`$, the [Hermitian Hom space](grh_space_hom.md). With indices ordered by target first and source second, its Gram matrix is $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, its adelic frame is $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, and its sign at $`(i,k)`$ is the product of the sign of $`T`$ at $`i`$ and that of $`S`$ at $`k`$. Its model $`\mathcal S(H)`$ is the complex Banach space of integrable functions on the corresponding adelic matrix space satisfying

```math
f(x)=\int f(y)\,\beta_H(y,x)\,\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y),
```

with the $`L^1`$ norm. Here $`\beta_H`$ is the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ for the signs $`s`$ of $`H`$, and $`\varphi^\circ_{\mathbb A}`$ and $`\mu_{\mathbb A}`$ are the fixed [vacuum function](grh_vacuum_fn.md) and [vacuum Haar measure](grh_vacuum_measure.md).

We write $`\mathcal K^Y_{\vartheta,j}`$ for the [theta kernel](grh_pair_theta_ker.md) $`\mathcal K^{S,T}_{a,b}`$. Write $`G_S,G_T`$ for the framed adelic unitary groups, and $`\Gamma_S\subseteq G_S`$, $`\Gamma_T\subseteq G_T`$ for the images of the rational unitary groups in those frames. Its representation is the monoid homomorphism from $`G_S\times G_T`$ to the bounded complex-linear endomorphisms of $`\mathcal S(H)`$ under composition given by

```math
\Omega(g,h)=a(\det h)\,b(\det g)^{-1}\,\omega_H(L_{g,h}),\qquad L_{g,h}(x)=hxg^{-1},
```

where $`\omega_H`$ is the Weil representation of $`H`$. Its functional is the bounded complex-linear map $`\theta_H\colon\mathcal S(H)\to\mathbb C`$ defined by $`\theta_H=\theta^{\mathrm{raw}}_H\circ\varrho_H(0)`$, where $`\theta^{\mathrm{raw}}_H`$ is the [raw theta functional](grh_raw_theta.md) and $`\varrho_H(0)`$ is the identity Heisenberg operator. Thus the kernel value at $`(g,h,\phi)`$ is $`\theta_H(\Omega(g,h)\phi)`$.

It is required that $`((g,h),\phi)\mapsto\Omega(g,h)\phi`$ be jointly continuous. It is also required, as rational invariance, that for every $`\gamma\in\Gamma_S`$ and $`\gamma'\in\Gamma_T`$, every $`g\in G_S`$ and $`h\in G_T`$, and every $`\phi\in\mathcal S(H)`$,

```math
\theta_H\bigl(\Omega(\gamma g,\gamma'h)\phi\bigr)=\theta_H\bigl(\Omega(g,h)\phi\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L42-L43)

```lean
/-- The theta kernel of the pair (Y_j, Y_{j+1}), with the characters νυ^⌊n/2⌋, νυ^⌊n'/2⌋ for the
ranks n, n' of Y_j, Y_{j+1} and ν = μ⁰_{j+1}ϑ^{j+1}. -/
abbrev Data.thetaKernelY := pairThetaKer (D.spaceY j) (D.spaceY (j + 1))
  (rankTwist (D.chainChar ϑ (j + 1)) (D.Y j)) (rankTwist (D.chainChar ϑ (j + 1)) (D.Y (j + 1)))
```
