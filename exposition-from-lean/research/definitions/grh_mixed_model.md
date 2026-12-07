---
type: definition
title: "Mixed Schrödinger–Fock Model"
status: draft
depends_on: [grh_fock_space, grh_real_heis_op, grh_real_heis, grh_vac_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "MixedModel"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "133-139"
  statement_hash: "250b446fc831"
  proof_hash: "b240938435b5"
---

## Statement

Let $`\iota,\iota',p`$ be finite index sets and let $`\varepsilon':\iota'\to\mathbb Z^\times`$ and $`\varepsilon:\iota\to\mathbb Z^\times`$ be sign functions, where $`\mathbb Z^\times=\{-1,1\}`$. For a finite index set $`N`$ and a sign function $`\eta`$ on $`N`$, write $`J_\eta=\mathrm{diag}(\eta)`$, $`d\mu_N=\pi^{-|N|}\,d\lambda_N`$, with $`\lambda_N`$ Lebesgue measure on $`\mathbb C^N`$, and set

```math
\beta_\eta(x,y)=\exp\!\left(\frac{y^*J_\eta x-x^*J_\eta y}{2}\right),\qquad \varphi^\circ_\infty(z)=\exp\!\left(-\frac{z^*z}{2}\right).
```

Here $`*`$ is conjugate transpose, $`\exp`$ is the complex exponential, $`\beta_\eta`$ is the bicharacter of the [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_\eta`$, and $`\varphi^\circ_\infty`$ is the Gaussian vacuum on $`\mathbb C^N`$. The [Fock space](grh_fock_space.md) $`\mathcal F_\eta`$ consists of $`\mu_N`$-integrable functions $`f:\mathbb C^N\to\mathbb C`$ satisfying the pointwise reproducing identity

```math
f(z)=\int_{\mathbb C^N} f(y)\beta_\eta(y,z)\varphi^\circ_\infty(z-y)\,d\mu_N(y)\qquad(z\in\mathbb C^N),
```

and carries the $`L^1(\mu_N)`$ norm. Write $`\varphi^\circ_\eta\in\mathcal F_\eta`$ for the [vacuum vector](grh_vac_vector.md), the function $`\varphi^\circ_\infty`$ regarded as an element of $`\mathcal F_\eta`$. For $`x\in\mathbb C^N`$, the [Heisenberg operator](grh_real_heis_op.md) $`\varrho_\eta(x)`$ acts by $`(\varrho_\eta(x)f)(z)=\beta_\eta(x,z)f(z-x)`$.

We write $`\mathrm{Mix}_p(\varepsilon',\varepsilon)`$ for the set of mixed models. A mixed model consists of complex matrices $`L,K`$ with rows indexed by $`\iota'`$ and columns by $`p`$, a complex matrix $`I`$ with rows indexed by $`\iota'`$ and columns by $`\iota`$, and a family of continuous complex-linear maps $`S_a:\mathcal F_{\varepsilon'}\to\mathcal F_\varepsilon`$ indexed by $`a\in\mathbb C^p`$. It is required that the following three conditions hold.

1. There exist complex matrices $`A,B`$ with rows indexed by $`p`$ and columns by $`\iota'`$, and a complex matrix $`W`$ with rows indexed by $`\iota`$ and columns by $`\iota'`$, such that for every $`y\in\mathbb C^{\iota'}`$,

   $`\displaystyle L(Ay)+I(Wy)+K(By)=y.`$

2. For every $`a,a'\in\mathbb C^p`$, $`w\in\mathbb C^\iota`$, $`b\in\mathbb C^p`$, and $`v\in\mathcal F_{\varepsilon'}`$, in that order,

   $`\displaystyle S_a\!\left(\varrho_{\varepsilon'}(La'+Iw+Kb)v\right)=\beta_{\mathbf 1}(a+(a+a'),b)\,\varrho_\varepsilon(w)\!\left(S_{a+a'}v\right),`$

   where $`\mathbf 1`$ is the constant positive sign function on $`p`$. In particular, the scalar is $`\beta_{\mathbf 1}(a+(a+a'),b)=\exp(i\,\mathrm{Im}(b^*(2a+a')))`$.

3. For every $`a\in\mathbb C^p`$,

```math
S_a(\varphi^\circ_{\varepsilon'})=\exp(-a^*a)\,\varphi^\circ_\varepsilon.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L133-L139)

```lean
/-- A mixed Schrödinger–Fock model along ℂ^ι′ = Lℂ^p + Iℂ^ι + Kℂ^p: maps v ↦ v[a] between Fock
spaces, with (ρ(La′+Iw+Kb)v)[a] = exp(i Im b*(2a+a′)) ρ(w)v[a+a′] and vac[a] = exp(−|a|²)
vac. -/
structure MixedModel (ε' : ι' → _) (ε : ι → _) (p) [Fintype p] where
  (L K : Matrix ι' p ℂ) I : Matrix _ ι ℂ
  slice : _ → fockSpace ε' →L[ℂ] fockSpace ε
  exists_decomp : ∃ A W B, ∀ y, L *ᵥ A *ᵥ y + I *ᵥ W *ᵥ y + K *ᵥ B *ᵥ y = y
  slice_realHeisOp a a' w b v : slice a (realHeisOp (L *ᵥ a' + I *ᵥ w + K *ᵥ b) v) =
    (realHeis 1).β (a + (a + a')) b • realHeisOp w (slice (a + a') v)
  slice_vac a : slice a vacVector = (-(Star.star a ⬝ᵥ a)).exp • vacVector
```
