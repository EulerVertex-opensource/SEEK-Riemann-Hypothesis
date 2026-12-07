---
type: lemma
title: "Directional derivative from local Borel equivariance"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "fderiv_eq_of_borel_equivariant"
  module: "Lib.DiscreteSeries.FlenstedJensen.FlenstedJensenInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/FlenstedJensenInvariance.lean"
  lines: "21-29"
  statement_hash: "4270793a9d03"
  proof_hash: "5d45f1ead4d9"
---

## Statement

Let $`I`$ be a finite index type, let $`M=\mathrm{Mat}_{I\times I}(\mathbb C)`$, and fix $`\varepsilon\colon I\to\mathbb Z^\times`$ and $`s,v\in M`$. Let $`f\colon M\to\mathbb C`$, let $`o,w\colon I\to\mathbb Z`$, let $`D\colon M\to\mathbb C`$ be continuous and complex-linear, and let $`i,j\in I`$. Assume that $`f`$ has Fréchet derivative $`D`$ at $`s`$, that $`o(j)\le o(i)`$, and that $`\varepsilon(i)=\varepsilon(j)`$.

For any map $`c\colon M\to M`$, suppose that for all $`x`$ in some neighborhood of $`s`$ and every $`b\in M`$, if $`b`$ commutes with $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, that is, $`b\in\mathfrak k_{\varepsilon,\mathbb C}`$ is block diagonal, and $`b`$ is invertible and $`(-o)`$-upper triangular, $`b\in\mathsf B_{-o}`$ (so $`\det b\ne0`$ and $`b_{pq}=0`$ whenever $`o(q)>o(p)`$), and $`x=c(b)`$, then
```math
f(x)=\mathrm{diag}(b)^{w}f(s),\qquad \mathrm{diag}(b)^{w}=\prod_{k\in I} b_{kk}^{w(k)}.
```
Here $`\mathrm{diag}(b)^{w}`$ is the diagonal character; integer powers in this formula use the complex-field convention $`0^{-1}=0`$. Suppose also that for every $`t\in\mathbb C`$,
```math
s+tv=c(1+tE_{ij}),
```
where $`1`$ is the identity matrix and $`E_{ij}`$ has entry $`1`$ at $`(i,j)`$ and zero elsewhere. Then
```math
D(v)=\begin{cases}
w(i)f(s),&i=j,\\
0,&i\ne j,
\end{cases}
```
where $`w(i)`$ is viewed as a complex number.

## Proof

For $`t`$ near $`0`$ the matrix $`1+tE_{ij}`$ commutes with $`J_\varepsilon`$ because $`\varepsilon(i)=\varepsilon(j)`$, is $`(-o)`$-upper triangular because $`o(j)\le o(i)`$, and is invertible, while $`c(1+tE_{ij})=s+tv`$ is near $`s`$. Hence $`f(s+tv)=\prod_{k\in I}(1+t(E_{ij})_{kk})^{w(k)}f(s)`$ for small $`t`$, and differentiating at $`t=0`$ by the chain rule gives $`D(v)=\sum_{k}w(k)(E_{ij})_{kk}f(s)`$, which is $`w(i)f(s)`$ if $`i=j`$ and $`0`$ otherwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/FlenstedJensenInvariance.lean#L21-L29)

```lean
lemma fderiv_eq_of_borel_equivariant {f o w D i j} (hf : HasFDerivAt (𝕜 := ℂ) f D s) (hY : o j ≤
  o i) (m : ε i = ε j) (c : _ → _) (h : ∀ᶠ x in nhds s, ∀ b ∈ blockDiagAlg ε, IsBorelMatrix (-o) b →
  x = c b → f x = diagChar w b * f s)
  (e : ∀ t : ℂ, s + t • v = c (1 + t • single i j 1) := by simp [mul_add, add_mul, -smul_single])
  : D v = ite (i = j) (w i : ℂ) 0 * f s := by simpa [single, ite_and, comm] using
  ((hf.hasLineDerivAt v).unique (((HasDerivAt.fun_finsetProd fun _ _ ↦ (hasDerivAt_zpow _ _ (by
  simp)).comp 0 ((hasDerivAt_mul_const _).const_add _)).mul_const _).congr_of_eventuallyEq (.mp
  (ContinuousAt.eventually_ne (by fun_prop) (by simp)) (.mono (Continuous.tendsto' (by fun_prop) _ s
  (by simp) h) fun t ↦ (· _ (by simp; grind) ⟨by simp; grind, ·⟩ (e t))))))
```
