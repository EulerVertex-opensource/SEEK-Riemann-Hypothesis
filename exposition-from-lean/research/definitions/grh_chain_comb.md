---
type: definition
title: "Finite linear combination of theta-lift chains"
status: draft
depends_on: [grh_data_lift_kernel, grh_data_translations, grh_chain_2, grh_data_2, grh_data_tame_char, grh_last_entry, grh_kernel_lift, grh_column_level, grh_jet_scale, grh_data_kappa]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.chainComb"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "57-58"
  statement_hash: "9620b7a1f742"
  proof_hash: "ec48aa6bcd58"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ an [admissible data record](grh_data_2.md) for $`P`$, and $`\vartheta`$ a [weight-zero tame character](grh_data_tame_char.md) for $`D`$. Write $`E`$ for the CM field of $`D`$. For each $`i\in\mathbb N`$, let $`n_i`$ be the rank of $`D`$ at stage $`i`$ and put $`X_i=\{0,\ldots,\max(n_i-1,0)-1\}\sqcup\{*\}`$, where the first part is empty when $`n_i\le 1`$ and $`*`$ indexes the last basis vector. Let $`V_i`$ be the standard definite Hermitian space over $`E`$ on $`X_i`$, and put $`H_i=\mathrm{Hom}(V_i,V_{i+1})`$.

Let $`\kappa`$ be the column-multiplicity function of $`D`$, assigning to each infinite place $`\tau`$ of $`E`$ and each height $`q\in\mathbb N`$ the [number of columns of height](grh_data_kappa.md) $`q`$ at $`\tau`$, $`\kappa_\tau(q)\in\mathbb N`$: specifically, $`\kappa_\tau(1)`$ equals $`a`$ if $`\tau\in\mathrm{Tops}`$ and $`0`$ otherwise, while for $`q\ne 1`$, $`\kappa_\tau(q)`$ equals $`w_1(\tau)\mathbin{\dot{-}}\lfloor(k+t+1)/2\rfloor`$ if $`q=k`$, equals $`H\mathbin{\dot{-}}(t+1)`$ if $`k< q`$ and $`(t+1)\mid(q\mathbin{\dot{-}} k)`$, and equals $`0`$ otherwise (with $`k,t,H,a,w_1,\mathrm{Tops}`$ and truncated natural subtraction $`\mathbin{\dot{-}}`$ as defined for $`D`$ there). Let $`A_i`$ be the complex vector space of smooth algebraic forms on $`V_i`$ of weight $`(\kappa,e_i)`$, where $`e_i`$ is the [determinant exponent](grh_last_entry.md) at stage $`i`$. These are functions on the finite adelic unitary group of $`V_i`$ with values in the complex coordinate space indexed by the Weyl indices for $`(X_i,\kappa)`$. They have open right stabilizer and are left equivariant under the rational unitary group through the weight representation. The determinant exponent is zero at stage $`0`$ and is $`\lfloor n_{i-1}/2\rfloor-w(i,\tau)`$ at an infinite place $`\tau`$ for $`i>0`$, where $`w`$ is the stage weight of $`D`$, with subtraction in $`\mathbb Z`$.

The set of [translation families](grh_data_translations.md) is

```math
\mathrm{Translations}=\prod_{i\in\mathbb N}\mathrm{Mat}_{X_{i+1}\times X_i}(\mathbb A_{E,f}).
```

Take a finitely supported coefficient function $`\Psi:\mathrm{Translations}\to\mathbb C`$ and a family $`\Phi`$ assigning to every $`x\in\mathrm{Translations}`$ and every $`i\in\mathbb N`$ a datum $`\Phi(x)_i\in\mathcal W_f(H_i)`$. Here $`\mathcal W_f(H_i)`$ is the complex span in $`\mathcal S(H_i)`$ of the finite Heisenberg translates of the vacuum. Finally take $`j\in\mathbb N`$.

For each $`x`$ and $`i`$, let $`L_{x,i}=\Theta_{\mathcal K^X_{\vartheta,i}}(\Phi(x)_i)\colon A_i\to A_{i+1}`$ be the [theta lift](grh_kernel_lift.md) of the [theta kernel for the lift from stage](grh_data_lift_kernel.md) $`i`$ to stage $`i+1`$, with character parameter $`\vartheta`$, applied to the datum $`\Phi(x)_i`$. This kernel uses the same column-multiplicity function $`\kappa`$, the determinant exponents $`e_i`$ and $`e_{i+1}`$, the source level $`K^{\mathrm{col}}_i`$, the [column congruence subgroup](grh_column_level.md) at stage $`i`$, the two rank twists of the chain character $`\mu^0_{i+1}\vartheta^{i+1}`$ for $`X_i`$ and $`X_{i+1}`$, and the jet scale $`\overline{\pi_G}\,\mathrm{per}_P(s)`$, where $`\pi_G`$ is the level element of $`D`$, $`s`$ is its exponent, and $`\mathrm{per}_P`$ is the [Taylor expansion scale for theta functions](grh_jet_scale.md). Define $`C_{x,0}=\mathrm{id}_{A_0}`$ and $`C_{x,i+1}=L_{x,i}\circ C_{x,i}`$, the [chain of theta lifts](grh_chain_2.md). We write $`\Theta^{\Psi,\Phi}_{\vartheta,j}`$ for the complex-linear map $`A_0\to A_j`$ given by

```math
\Theta^{\Psi,\Phi}_{\vartheta,j}=\sum_{x\in\mathrm{supp}(\Psi)}\Psi(x)\,C_{x,j},
\qquad \mathrm{supp}(\Psi)=\{x\in\mathrm{Translations}:\Psi(x)\ne0\}.
```

Scalar multiplication and addition of the maps are pointwise. An empty support gives the zero map. At $`j=0`$ the map is the identity on $`A_0`$ multiplied by the sum of the coefficients.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L57-L58)

```lean
/-- The linear map ∑_x Ψ(x)·C_x from smooth forms of stage 0 to stage j, where C_x is the chain
(`chain`) of j theta lifts with data Φ x. -/
abbrev Data.chainComb (Ψ : D.Translations →₀ ℂ) (Φ : _ → ∀ _, _) j := Ψ.sum fun x ↦
  (· • chain (liftKernel ϑ) (Φ x) j)
```
