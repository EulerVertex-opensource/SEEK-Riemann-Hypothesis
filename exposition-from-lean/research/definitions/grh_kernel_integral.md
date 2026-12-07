---
type: definition
title: "Semilinear kernel integral on the vacuum reproducing space"
status: draft
depends_on: [grh_is_vacuum_model, grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.kernelIntegral"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "110-116"
  statement_hash: "b983588acdcd"
  proof_hash: "d629274f9f95"
uses_definitions: []
---

## Statement

Let $`W`$ be a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra and a measure $`\mu`$. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous bicharacter $`\beta\colon W\times W\to\mathbb C`$ with $`|\beta(y,z)|=1`$ and $`\beta(y,y)=1`$ for all $`y,z\in W`$. Let $`e\colon W\to\mathbb C`$ be a [vacuum](grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Thus $`e`$ is continuous, $`\mu`$-integrable, even, and real-valued, with $`e(0)=1`$, and for every $`y,z\in W`$ it satisfies

```math
\int_W e(t)\beta(t,y)\beta(t+y,z)e\bigl(z-(t+y)\bigr)\,d\mu(t)=e(y)e(z).
```

Write $`M=\mathcal S(H)`$ for the [vacuum model](grh_is_vacuum_model.md), the complex normed space of pointwise-defined, $`\mu`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying

```math
v(z)=\int_W v(y)\beta(y,z)e(z-y)\,d\mu(y)\qquad(z\in W),
\qquad \|v\|_M=\int_W |v(y)|\,d\mu(y).
```

Let $`X`$ and $`Y`$ be complex normed spaces, let $`\sigma\colon\mathbb C\to\mathbb C`$ be an isometric unital ring endomorphism, and let $`K\colon W\to\mathcal L_{\mathbb C}(X,Y)`$, where $`\mathcal L_{\mathbb C}(X,Y)`$ is the space of continuous complex-linear operators with the operator norm. Assume that $`y\mapsto K(y)x`$ is continuous for every $`x\in X`$ and that $`\|K(y)x\|_Y\leq\|x\|_X`$ for every $`y\in W`$ and $`x\in X`$.

We write $`I^\sigma_K`$ for the kernel integral, the continuous $`\sigma`$-semilinear map $`I^\sigma_K\colon M\to\mathcal L_{\mathbb C}(X,Y)`$ defined by

```math
(I^\sigma_Kv)(x)=\int_W \sigma(v(y))\,K(y)x\,d\mu(y)\qquad(v\in M,\ x\in X),
```

where juxtaposition in the integrand denotes complex scalar multiplication. The integrand is $`\mu`$-integrable under the stated hypotheses. The integral is the Bochner integral, which by convention takes the value $`0`$ when $`Y`$ is incomplete. Each $`I^\sigma_Kv`$ is additive and complex-linear in $`x`$. The map $`I^\sigma_K`$ is additive in $`v`$ and satisfies $`I^\sigma_K(av)=\sigma(a)I^\sigma_K(v)`$ for every $`a\in\mathbb C`$ and $`v\in M`$. Its continuity bound is $`\|I^\sigma_Kv\|_{\mathrm{op}}\leq\|v\|_M`$ for every $`v\in M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L110-L116)

```lean
/-- For σ an isometric ring endomorphism of ℂ and strongly continuous linear contractions K(y):
X → Y, the bounded σ-semilinear map v ↦ (x ↦ ∫ σ(v(y)) K(y)x dμ(y)) on the reproducing
space. -/
def kernelIntegral (σ : ℂ →+* ℂ) [RingHomIsometric σ] (K : W → X →L[ℂ] Y) (hK : ∀ x,
  Continuous (K · x)) (hC : ∀ y x, ‖K y x‖ ≤ ‖x‖) : Model H →SL[σ] X →L[ℂ] Y :=
  have hi (v : Model H) x := (v.2.1.smul_const x).mono ((σ.isometry.continuous.comp'
    (continuous v)).fun_smul (hK x)).aestronglyMeasurable (by simp_all)
  mkContinuous₂ (by apply mk₂'ₛₗ _ _ fun v x ↦ ∫ y, σ (v y) • K y x ∂μ <;>
    simp_all [add_smul, ← integral_smul, mul_comm]) 1
    (id fun v ↦ by simp_all [norm_eq, ← integral_mul_const, v.2.1.norm.mul_const])
```
