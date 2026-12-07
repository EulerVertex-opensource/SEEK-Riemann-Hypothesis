---
type: definition
title: "Volume-preserving linear equivalence for skew-column coordinates"
status: draft
depends_on: [grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "skewColumnEquiv"
  module: "Lib.DiscreteSeries.Haar.HaarColumnChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/HaarColumnChart.lean"
  lines: "18-22"
  statement_hash: "194a3446a96b"
  proof_hash: "5d73a20e3360"
---

## Statement

Let $`N`$ be a finite index set, let $`k_0\in N`$, and put $`S=\{a\in N:a\ne k_0\}`$. Write $`M_T(\mathbb R)`$ for the real matrices with rows and columns indexed by $`T`$. We write $`\sigma_{k_0}`$ for the real continuous linear equivalence

```math
\sigma_{k_0}:(\mathbb R\times\mathbb C^S)\times M_S(\mathbb R)\longrightarrow M_N(\mathbb R),
```

where $`\mathbb C^S`$ is viewed as a real vector space. It is the volume-preserving real linear equivalence, given by measure-preserving linear coordinates from a Gaussian normalization, whose inverse is the map below, regarded as a continuous linear equivalence. Volume is the coordinate product volume, with each complex coordinate carrying planar Lebesgue measure.

The inverse $`\sigma_{k_0}^{-1}`$ sends a matrix $`Y=(y_{ab})`$ to $`((y_{k_0k_0},z),B)`$, where

```math
z_a=\frac{(1+i)y_{ak_0}-(1-i)y_{k_0a}}{\sqrt 2}\quad(a\in S),\qquad B_{ab}=y_{ab}\quad(a,b\in S).
```

Thus $`z`$ is column $`k_0`$ of the [skew-Hermitian matrix](grh_skew_of_real.md) $`\mathrm{sk}(Y)`$, with its diagonal entry omitted. Explicitly, for an input $`((d,z),B)`$, the forward map $`\sigma_{k_0}`$ returns the matrix with entries

```math
\begin{aligned}
y_{k_0k_0}&=d,\\
y_{ak_0}&=\frac{\mathrm{Re}z_a+\mathrm{Im}z_a}{\sqrt 2} &&(a\in S),\\
y_{k_0a}&=\frac{\mathrm{Im}z_a-\mathrm{Re}z_a}{\sqrt 2} &&(a\in S),\\
y_{ab}&=B_{ab} &&(a,b\in S).
\end{aligned}
```

These formulas give mutually inverse real-linear continuous maps, including when $`S`$ is empty, in which case only the diagonal coordinate remains.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/HaarColumnChart.lean#L18-L22)

```lean
/-- A volume-preserving real linear homeomorphism onto real n×n matrices, inverse to y ↦
((y_{k₀k₀}, column k₀ of `skewOfReal` y without its diagonal entry), block of y off k₀). -/
noncomputable def skewColumnEquiv := (HasGaussianIntegral.exists_measurePreserving_equiv ⟨⟨fun y ↦
  ((y k₀ k₀, (skewOfReal y ·.1 k₀ : Subtype (· ≠ k₀) → ℂ)),
  y.toBlock (· ≠ k₀) (· ≠ k₀)), by aesop⟩, by aesop⟩ (by simp [add_assoc, skewOfReal,
  div_pow, sum_eq_add_sum_subtype_ne _ k₀, ← Finset.sum_add_distrib, RCLike.norm_sq_eq_def]; grind)
  (by simp [finrank_matrix]; zify [@card_pos _ _ ⟨k₀⟩]; lia)).choose.toContinuousLinearEquiv
```
