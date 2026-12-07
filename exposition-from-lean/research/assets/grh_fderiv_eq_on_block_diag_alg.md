---
type: lemma
title: "Agreement of the Fréchet derivative with a linear map on the sign-block diagonal algebra"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_exp_u_2, grh_max_compact_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "fderiv_eq_on_blockDiagAlg"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "157-162"
  statement_hash: "0d64a1731f79"
  proof_hash: "dc40d3620bf8"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`J_\varepsilon=\mathrm{diag}(\varepsilon)\in M_n(\mathbb C)`$ be the sign matrix. Write $`U(J_\varepsilon)=\{g\in GL_n(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$, where $`g^*`$ denotes conjugate transpose, and let $`K_\varepsilon=U(J_\varepsilon)\cap U(I)`$ be the maximal compact subgroup. Fix $`x\in M_n(\mathbb C)`$ and $`\Phi\colon M_n(\mathbb C)\to\mathbb C`$. Suppose $`\Phi`$ has complex Fréchet derivative $`D\colon M_n(\mathbb C)\to\mathbb C`$ at the identity matrix $`I`$, with $`D`$ continuous and complex-linear. Let $`\varphi\colon M_n(\mathbb C)\to\mathbb C`$ be complex-linear. Assume that for every $`Y\in M_n(\mathbb C)`$ satisfying $`Y^*J_\varepsilon+J_\varepsilon Y=0`$, if $`\exp(tY)\in K_\varepsilon`$ for every $`t\in\mathbb R`$, then
```math
\left.\frac{d}{dt}\Phi(\exp(tY))\right|_{t=0}=\varphi(Y).
```
Here the derivative is taken with respect to the real parameter, with the convention that it is zero when the derivative does not exist. If $`x`$ belongs to the sign-block diagonal algebra $`\mathfrak k_{\varepsilon,\mathbb C}=\{A\in M_n(\mathbb C):J_\varepsilon A=AJ_\varepsilon\}`$, then $`D(x)=\varphi(x)`$.

## Proof

If $`Y\in\mathfrak k_{\varepsilon,\mathbb C}`$ satisfies $`Y^*J_\varepsilon+J_\varepsilon Y=0`$, then for every real $`t`$ the matrix $`\exp(tY)`$ lies in $`U(J_\varepsilon)`$ and commutes with $`J_\varepsilon`$, hence lies in $`K_\varepsilon`$, and the chain rule gives $`D(Y)=\varphi(Y)`$. For $`x\in\mathfrak k_{\varepsilon,\mathbb C}`$, the matrices $`Y_1=\mathrm{pr}_{\mathfrak u}(x)`$ and $`Y_2=\mathrm{pr}_{\mathfrak u}(-ix)`$, with $`\mathrm{pr}_{\mathfrak u}(A)=\tfrac12(A-J_\varepsilon^{-1}A^*J_\varepsilon)`$ the unitary Lie algebra part, are of this kind and satisfy $`x=Y_1+iY_2`$. Complex-linearity of $`D`$ and $`\varphi`$ then gives $`D(x)=\varphi(x)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L157-L162)

```lean
lemma fderiv_eq_on_blockDiagAlg {Φ} {D : _ →L[ℂ] ℂ} (d : HasFDerivAt Φ D 1) (φ : _ →ₗ[ℂ] _) (h :
  ∀ Y, (∀ t : ℝ, expU (t • Y) ∈ maxCompactU ε) → deriv (Φ <| exp <| · • Y.1) (0 : ℝ) = φ Y.1) (m :
  x ∈ blockDiagAlg ε) : D x = φ x := eq_unitaryLiePart_add_I_smul ε x ▸ by simp (disch := simp_all
  [unitaryLiePart, signMatrix, inv_diagonal, comm]) [fun Y m ↦ h Y (mem_maxCompactU.2 <|
  mem_blockDiagAlg_iff_commute.2 <| (mem_blockDiagAlg_iff_commute.1 m).smul_right · |>.exp_right) ▸
  ((d.restrictScalars ℝ).comp_hasDerivAt_of_eq _ (hasDerivAt_exp_smul_const ..) (by simp)).deriv]
```
