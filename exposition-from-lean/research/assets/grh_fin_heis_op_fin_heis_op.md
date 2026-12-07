---
type: lemma
title: "Composition law for finite adelic Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_psi0_congr]
uses_definitions: [grh_fin_heis_op, grh_std_lattice_psi0, grh_trace_one_adele, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finHeisOp_finHeisOp"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "32-33"
  statement_hash: "7a63ff2f1842"
  proof_hash: "5534951b7197"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`I`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`A`$ such that $`A^*J_{\mathbb A_E}A`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places, where $`J_{\mathbb A_E}`$ is the adelic image of $`J`$.

Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and use a bar for the involution induced by CM conjugation. Let $`c_0`$ be the finite adelic image of $`(1-j^{-1})/2`$, and let $`\psi_0(u)=\psi_{f,E}(j\alpha\overline\alpha u)`$, where $`j`$ and $`\alpha`$ are from the Weil data, $`j`$ is viewed as a finite adele in this formula, and $`\psi_{f,E}`$ is the standard finite adelic additive character viewed as complex-valued. For a finite adelic vector $`z`$, let $`T_z=\varrho_f(z)`$ denote the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) on the complex Banach model $`\mathcal S(V)`$. Then for every $`x,y\colon I\to\mathbb A_{E,f}`$ and every $`f\in\mathcal S(V)`$,
```math
T_x(T_y f)=\psi_0\!\left(\overline{c_0}\sum_{i\in I}\overline{y_i}x_i\right)\cdot T_{x+y}f.
```

## Proof

Write $`T_z=\mathrm{sc}(z)\,\varrho_V(\lambda_f(z))`$ with the semicharacter $`\mathrm{sc}`$. The composition law of the Heisenberg operators at finite-place vectors gives $`\varrho_V(\lambda_f(x))\varrho_V(\lambda_f(y))=\beta_f(x,y)\,\varrho_V(\lambda_f(x+y))`$ with $`\beta_f(x,y)=\psi_0(\tfrac12\sum_{i\in I}\overline{y_i}x_i)`$. To relate the scalar factors, set $`A=\sum_{i\in I}\overline{y_i}x_i`$ and $`Q(z)=\sum_{i\in I}\overline{z_i}z_i`$ in $`\mathbb A_{E,f}`$. By definition of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), $`\mathrm{sc}(z)=\psi_0(\tfrac12 c_0 Q(z))`$, where $`\tfrac12`$ denotes the finite adelic image of $`1/2\in E`$ (so $`2\cdot\tfrac12=1`$ and $`\overline{\tfrac12}=\tfrac12`$). Because $`\mathbb A_{E,f}`$ is commutative and CM conjugation is a ring involution, we have $`\overline{A}=\sum_{i\in I}\overline{x_i}y_i`$ and

```math
Q(x+y)=\sum_{i\in I}(\overline{x_i}+\overline{y_i})(x_i+y_i)=Q(x)+Q(y)+\overline{A}+A.
```

From the [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ we have $`\bar j=-j`$ (with $`j\neq 0`$), so $`\overline{c_0}`$ is the finite adelic image of $`(1+j^{-1})/2`$ and hence $`c_0+\overline{c_0}=1`$. Putting $`t=\tfrac12 c_0\overline{A}\in\mathbb A_{E,f}`$ gives $`\overline{t}=\tfrac12\overline{c_0}A`$, and substituting $`\tfrac12 A=\tfrac12(c_0+\overline{c_0})A`$ yields

```math
\overline{c_0}A+\tfrac12 c_0 Q(x+y)=\bigl(\tfrac12 c_0 Q(x)+\tfrac12 c_0 Q(y)+\tfrac12 A\bigr)+(t+\overline{t})+0.
```

Since $`0`$ lies in the subring $`\widehat{\mathcal O}_E`$ of finite adeles integral at every finite place, and $`E`$, its CM type, and $`\mathcal W_E`$ satisfy the hypotheses of [invariance of the finite adelic character under integral adeles and conjugate sums](grh_psi0_congr.md), applying that lemma with $`o=0`$ and $`t=\tfrac12 c_0\overline{A}`$ gives

```math
\psi_0\!\left(\overline{c_0}A+\tfrac12 c_0 Q(x+y)\right)=\psi_0\!\left(\tfrac12 c_0 Q(x)+\tfrac12 c_0 Q(y)+\tfrac12 A\right).
```

By additivity of $`\psi_0`$, this is the semicharacter addition law $`\mathrm{sc}(x)\mathrm{sc}(y)\beta_f(x,y)=\psi_0(\overline{c_0}A)\mathrm{sc}(x+y)`$. Combining this with the composition law for $`\varrho_V`$ and $`\mathbb C`$-linearity of $`\varrho_V(\lambda_f(x))`$ gives

```math
T_x(T_y f)=\mathrm{sc}(x)\mathrm{sc}(y)\beta_f(x,y)\,\varrho_V(\lambda_f(x+y))f=\psi_0(\overline{c_0}A)\,T_{x+y}f.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L32-L33)

```lean
lemma finHeisOp_finHeisOp : V.finHeisOp x (V.finHeisOp y f) = psi₀ E (star traceOneAdele * star y ⬝ᵥ
  x) • V.finHeisOp (x + y) f := by simp [↓rho_finVec, ← semichar_add]; ac_rfl
```
