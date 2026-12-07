---
type: definition
title: "Row oscillator action on complex polynomials"
status: draft
depends_on: [grh_gl_op, grh_fock_dual_pair_eta, grh_raise_op, grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FockDualPair.oscRows"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "64-71"
  statement_hash: "046fe7d6eed0"
  proof_hash: "a3bf423eb5e2"
uses_definitions: []
---

## Statement

Let $`R`$ and $`C`$ be finite index sets, let $`\iota`$ be an index set, and fix sign maps $`\varepsilon:R\to\mathbb Z^\times`$ and $`\varepsilon':C\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{1,-1\}`$. Let $`T`$ be a [Fock dual pair](grh_fock_dual_pair.md), consisting of a sign $`\sigma\in\mathbb Z^\times`$, integers $`\gamma,\gamma'`$, and a bijection $`v:R\times C\to\iota`$. Write $`P=\mathbb C[X_i]_{i\in\iota}`$ and assign the variable $`X_{v(r,c)}`$ the sign $`\eta_{v(r,c)}=\sigma\varepsilon(r)\varepsilon'(c)`$.

For each $`i\in\iota`$, let $`M_i`$ be multiplication by $`X_i`$ on $`P`$ and let $`\partial_i=\partial/\partial X_i`$. Define the raising and lowering operators by

```math
(A_i,B_i)=\begin{cases}
(M_i,\partial_i),&\eta_i=1,\\
(-\partial_i,M_i),&\eta_i=-1.
\end{cases}
```

We write $`\rho_T`$ for the row oscillator action of $`T`$. It is a $`\mathfrak{gl}_R(\mathbb C)`$-module structure on $`P`$, given by a linear map $`\rho_T:\mathrm{Mat}_{R\times R}(\mathbb C)\to\mathrm{End}_{\mathbb C}(P)`$. On the matrix unit $`E_{ab}`$ it is given by

```math
\rho_T(E_{ab})=s_{ab}\sum_{c\in C} A_{v(a,c)}\circ B_{v(b,c)}+\gamma\,\delta_{ab}\mathrm{id}_P,
\qquad
s_{ab}=\begin{cases}
1,&\varepsilon(a)=\varepsilon(b),\\
\sigma,&\varepsilon(a)\ne\varepsilon(b).
\end{cases}
```

Here $`\delta_{ab}`$ is the Kronecker delta, $`\sigma`$ and $`\gamma`$ act through their images in $`\mathbb C`$, and the lowering operator acts first in each composition; $`A_{v(a,c)}\circ B_{v(b,c)}`$ is the [composite of the raising and lowering operators](grh_gl_op.md) for the signs $`\eta`$. For any matrix $`X=(x_{ab})`$, the linear extension is $`\rho_T(X)=\sum_{a\in R}\sum_{b\in R}x_{ab}\rho_T(E_{ab})`$. Empty sums are zero. It is required that for all $`X,Y\in\mathrm{Mat}_{R\times R}(\mathbb C)`$,

```math
\rho_T(XY-YX)=\rho_T(X)\circ\rho_T(Y)-\rho_T(Y)\circ\rho_T(X).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L64-L71)

```lean
/-- The row action of gl(R) on polynomials: E_ab acts by s·Σ_c A_(a,c)B_(b,c) + γδ_ab, A =
`raiseOp`, B = `lowerOp`, s = 1 if ε_a = ε_b, else σ. -/
def oscRows : GlModule R (MvPolynomial ι ℂ) := let U a b := ((if ε a = ε b then 1 else T.σ : ℂ) •
          ∑ c, glOp T.η (T.varEquiv (a, c)) (T.varEquiv (b, c)) + if a = b then ↑T.γ else 0)
  .mk (liftLinear ℂ (.smulRight .id <| U · ·)) (by
        repeat intro; induction ‹_› using Matrix.induction_on' <;> simp_all [add_sub_add_comm]
        simp [liftLinear_apply, mul_apply, mul_comm]
        simp [U, canonical_commutation, apply_ite (raiseOp ..), -ite_smul,
          DFunLike.ext_iff, -zsmul_eq_mul, ← ite_zero_smul, ite_add_zero, ← smul_sum]
        intro; rw [sum_comm]; match_scalars <;> norm_cast <;> aesop)
```
