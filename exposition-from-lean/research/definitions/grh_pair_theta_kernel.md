---
type: definition
title: "Theta kernel of the auxiliary pair with the standard definite space"
status: draft
depends_on: [grh_pair_theta_ker, grh_std_space_2, grh_aux_pair_a, grh_aux_pair_b, grh_weil_data, grh_aux_pair_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_pair_weil, grh_space_theta, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.pairThetaKernel"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "142-142"
  statement_hash: "3e0d2f611b61"
  proof_hash: "c3b7a844fb43"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$. Write $`W`$ for its space, $`s=\varepsilon_O:r\to\{\pm1\}`$ for its signs, and $`\mu_O`$ for its character. Let $`I_n`$ be the [standard definite Hermitian space](grh_std_space_2.md) with Gram matrix and adelic frame both equal to the identity. If $`\upsilon_1`$ is the restriction of the Weil splitting character to the norm-one ideles $`U(1)(\mathbb A)`$, use the [auxiliary character](grh_aux_pair_a.md) $`a`$ and the [rank twist](grh_aux_pair_b.md) $`b`$:

```math
a=\upsilon_1^{\#\{j\in r:s(j)=-1\}},\qquad b=\mu_O\,\upsilon_1^{\lfloor |n|/2\rfloor}.
```

Both are continuous circle-valued characters of $`U(1)(\mathbb A)`$ that are trivial on rational points.

Put $`H=\mathrm{Hom}(W,I_n)`$, with coordinate index set $`n\times r`$ and sign $`s(j)`$ at $`(i,j)`$. Its rational Gram matrix is $`1\otimes (J_W^{-1})^{\mathsf T}`$ and its adelic frame is $`1\otimes (x_W^{-1})^{\mathsf T}`$, where $`J_W`$ and $`x_W`$ are the Gram matrix and frame of $`W`$. Put $`X=\mathcal S(H)`$, the complex Banach space in the adelic Heisenberg model for these signs. In this model, the integrable functions $`f`$ on $`\mathbb A_E^{n\times r}`$ satisfy

```math
f(x)=\int f(y)\,\beta_H(y,x)\,\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y)
```

and carry the $`L^1(\mu_{\mathbb A})`$ norm. Here $`\beta_H`$ is the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s_H}`$ for the signs $`s_H`$ of $`H`$, and $`\varphi^\circ_{\mathbb A}`$ and $`\mu_{\mathbb A}`$ are the [vacuum function](grh_vacuum_fn.md) and the [vacuum Haar measure](grh_vacuum_measure.md) on this adelic vector space.

Write $`G_W=G(E,s)`$ and $`G_I=G(E,1_n)`$ for the adelic unitary groups in the chosen frames, with the indicated diagonal signs at the infinite places and the identity form at the finite places. We write $`\mathcal K_O`$ for the theta kernel of the auxiliary pair with the standard definite space, the [theta kernel for the pair](grh_pair_theta_ker.md) $`\mathcal K_O=\mathcal K^{W,I_n}_{a,b}`$. Its four components are as follows.

- The representation $`\omega:G_W\times G_I\to\mathcal L_{\mathbb C}(X,X)`$ is a monoid homomorphism into the continuous complex-linear endomorphisms under composition. For $`g\in G_W`$ and $`k\in G_I`$, let $`A_{g,k}`$ be the action on adelic matrices given by $`M\mapsto kMg^{-1}`$ in the chosen frames. The operator is

  $`\displaystyle \omega(g,k)=a(\det k)\,b(\det g)^{-1}\,\omega_H(A_{g,k}),`$

  where $`\omega_H`$ is the Weil operator of $`H`$ used in the [determinant-twisted Weil representation](grh_pair_weil.md) $`\omega_{a,b}`$.
- The functional $`\theta:X\to\mathbb C`$ is the continuous complex-linear [theta functional](grh_space_theta.md) of $`H`$, defined as $`\theta^{\mathrm{raw}}_H\circ\varrho_H(0)`$, where $`\theta^{\mathrm{raw}}_H`$ is the [raw theta functional](grh_raw_theta.md). The Heisenberg operator $`\varrho_H(0)`$ is the identity.
- It is required that evaluation be jointly continuous as a map $`(G_W\times G_I)\times X\to X`$, $`((g,k),\phi)\mapsto\omega(g,k)\phi`$.
- It is required that for every $`\gamma\in\Gamma_W`$ and $`\gamma'\in\Gamma_{I_n}`$, and then for every $`g\in G_W`$, $`k\in G_I`$, and $`\phi\in X`$,

  $`\displaystyle \theta\bigl(\omega(\gamma g,\gamma' k)\phi\bigr)=\theta\bigl(\omega(g,k)\phi\bigr).`$

  For a space $`V`$ with Gram matrix $`J_V`$ and frame $`x_V`$, $`\Gamma_V`$ is the image of its rational unitary group in the adelic group, namely $`x_V^{-1}U(J_V)(E)x_V`$.

Thus the scalar kernel evaluates at $`(g,k,\phi)`$ as $`\theta(\omega(g,k)\phi)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L142-L142)

```lean
/-- The theta kernel `pairThetaKer` of the pair (W, I_n) of the auxiliary pair O, with the
characters `AuxPair.a` and `AuxPair.b`. -/
abbrev pairThetaKernel := pairThetaKer O.W (stdSpace E n) O.a O.b
```
