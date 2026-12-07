---
type: lemma
title: "Vanishing order of the entire Dirichlet L-function equals the limit of (z − s) times its logarithmic derivative"
status: draft
source:
  kind: note
  location: "Appendix A, item A.7 of the paper"
depends_on: [grh_analytic_at_entire_l, grh_entire_l_ne_zero]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "tendsto_sub_mul_logDeriv_entireL"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "64-73"
---

## Statement

**Setting.** Let $`N`$ be a natural number with $`N \neq 0`$. Let $`\chi`$ be a Dirichlet character modulo $`N`$ with values in $`\mathbb{C}`$. Let $`s \in \mathbb{C}`$. Define $`f := L^{\mathrm{ent}}(\chi) : \mathbb{C} \to \mathbb{C}`$ by

```math
f = \begin{cases} L_1^{(N)} & \text{if } \chi = 1,\\ L(\chi,\cdot) \ (\text{the continued Dirichlet } L\text{-function}) & \text{if } \chi \neq 1. \end{cases}
```

Here $`L_1^{(N)}(w) = (w-1)L(\chi_0,w)`$ for $`w \neq 1`$, and its value at $`w=1`$ is $`\prod_{p \mid N}(1-p^{-1})`$. Write $`n := \mathrm{ord}^{\mathrm{an}}\,f\,s \in \mathbb{N}`$, which is the order of vanishing of $`f`$ at $`s`$ (taken to be $`0`$ if the analytic order were $`\infty`$). The logarithmic derivative of $`f`$ is the function $`z \mapsto f'(z)/f(z)`$.

**Claim.** Both of the following hold.

1. $`n = 0 \iff f(s) \neq 0`$.
2. As $`z \to s`$ with $`z \neq s`$ (filter $`\mathcal{N}_{\neq}(s)`$),

   $`\displaystyle (z-s)\,\frac{f'(z)}{f(z)} \longrightarrow n + 0 = n .`$

The $`+0`$ appears in the displayed limit. The unused variables $`E`$ and $`d`$ play no role.

## Proof

Put $`f=L^{\mathrm{ent}}(\chi,\cdot)`$. Since $`N`$ is a nonzero natural number, $`N>0`$. The regularized function in the analyticity lemma agrees with $`f`$. For $`\chi\ne1`$, both functions are $`L(\chi,\cdot)`$. For the principal character, both equal $`(w-1)L(\chi_0,w)`$ for $`w\ne1`$ and take the value $`\prod_{p\mid N}(1-p^{-1})`$ at $`w=1`$. Thus [Analyticity of the modified Dirichlet L-function](grh_analytic_at_entire_l.md) gives analyticity of $`f`$ at every point of $`\mathbb C`$.

Since $`\mathrm{Re}1=1`$, [nonvanishing of the entire Dirichlet L-function for real part at least one](grh_entire_l_ne_zero.md) gives $`f(1)\ne0`$.

If all Taylor coefficients of $`f`$ at $`s`$ vanished, then $`f`$ would vanish in a neighbourhood of $`s`$. The identity theorem on the connected plane would give $`f\equiv0`$, contradicting $`f(1)\ne0`$. Thus the least index of a nonzero Taylor coefficient is finite and equals the order $`n`$ in the statement. On a disk about $`s`$, write

```math
f(z)=\sum_{k\ge0}c_k(z-s)^k,\qquad
g(z)=\sum_{j\ge0}c_{n+j}(z-s)^j.
```

The series for $`g`$ converges on this disk and defines an analytic function with $`g(s)=c_n\ne0`$. On the disk we have

```math
f(z)=(z-s)^n g(z).
```

Evaluating the factorisation at $`s`$ gives $`f(s)=g(s)\ne0`$ if $`n=0`$ and $`f(s)=0`$ if $`n\ge1`$. Hence $`n=0`$ if and only if $`f(s)\ne0`$.

By continuity at $`s`$, we may shrink the disk so that $`g(z)\ne0`$ throughout it. The factorisation gives $`f(z)\ne0`$ on the punctured disk. Differentiate the factorisation by the product rule. The derivative of the power factor is $`n(z-s)^{n-1}`$ for $`n\ge1`$ and is zero for $`n=0`$. Dividing by $`f(z)`$ on the punctured disk and multiplying by $`z-s`$ gives, in both cases,

```math
(z-s)\frac{f'(z)}{f(z)}=n+(z-s)\frac{g'(z)}{g(z)}.
```

Here $`n`$ is viewed in $`\mathbb C`$. Analyticity of $`g`$ implies continuity of $`g'`$ at $`s`$, and $`g(s)\ne0`$ gives continuity of $`g'/g`$ there. The second term therefore tends to zero along $`\mathcal N_{\neq}(s)`$, giving the claimed limit $`n+0=n`$. $`\blacksquare`$

The proof in the formalization also uses the following results.

- [Analyticity of the modified Dirichlet L-function](grh_analytic_at_entire_l.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L64-L73)

```lean
lemma tendsto_sub_mul_logDeriv_entireL : (analyticOrderNatAt (entireL χ) s = 0 ↔ entireL χ s ≠ 0) ∧
  Tendsto (fun z ↦ (z - s) * logDeriv (entireL χ) z) (𝓝[≠] s) (𝓝 (analyticOrderNatAt (entireL χ)
  s + 0)) := have ⟨g, a, b, e⟩ := (analyticAt_entireL ..).analyticOrderAt_ne_top.1 (entireL_ne_zero
    χ le_rfl congr($((analyticOrderAt_eq_top_iff_eq_zero s (by fun_prop)).1 ·) 1))
  ⟨by simp [e.eq_of_nhds, b], .congr' (mem_inf_principal.2 (by
    filter_upwards [e.deriv, e, a.continuousAt.eventually_ne b, a.eventually_analyticAt]
    cases analyticOrderNatAt (entireL χ) s <;> simp +contextual (disch := fun_prop) [logDeriv,
      field]
    grind)) (.const_add _ (.trans_eq (tendsto_inf_left (.mul (.sub_const le_rfl s)
  (a.deriv.div a b).continuousAt)) (by simp)))⟩
```
