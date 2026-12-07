---
type: lemma
title: "Non-vanishing of Dirichlet L-functions to the right of 1/2 implies all zeros in the critical strip lie on Re s = 1/2"
status: draft
source:
  kind: note
  location: "Appendix A, item A.730 of the paper"
depends_on: [grh_l_function_one_sub_eq_zero]
uses_definitions: [grh_dirichlet_l_zeros_on_line]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "New.zeros_on_line"
  module: "New.Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Main.lean"
  lines: "194-196"
---

## Statement

Let $`\mathrm{NV}`$ denote the proposition (the nonvanishing of Dirichlet $`L`$-functions to the right of the critical line)

```math
\forall N\in\mathbb N\ [0\ne\ N],\ \forall \chi\in \mathrm{Char}_{\mathrm{Dir}}(\mathbb C,N),\ \forall s\in\mathbb C:\quad \tfrac12<\mathrm{Re}s\ \wedge\ (\chi\ne 1\ \vee\ s\ne 1)\ \Longrightarrow\ L(\chi,s)\ne 0,
```

and let $`\mathrm{ZL}`$ denote the proposition (the generalized Riemann hypothesis for Dirichlet $`L`$-functions)

```math
\forall N\in\mathbb N\ [0\ne\ N],\ \forall \chi\in \mathrm{Char}_{\mathrm{Dir}}(\mathbb C,N),\ \forall s\in\mathbb C:\quad 0<\mathrm{Re}s<1\ \wedge\ L(\chi,s)=0\ \Longrightarrow\ \mathrm{Re}s=\tfrac12 .
```

Here $`L(\chi,s)`$ is the analytic continuation of the Dirichlet $`L`$-series (entire for $`\chi\neq 1`$, and meromorphic with a simple pole at $`s=1`$ for trivial $`\chi`$, where it takes a totalized value). The theorem states the implication $`\mathrm{NV}\Rightarrow\mathrm{ZL}`$.

## Proof

Assume $`\mathrm{NV}`$. Fix $`N\ge 1`$, a Dirichlet character $`\chi`$ modulo $`N`$, and $`s\in\mathbb C`$ with $`0<\mathrm{Re}s<1`$ and $`L(\chi,s)=0`$. We must show $`\mathrm{Re}s=\tfrac12`$. Argue by contradiction and suppose $`\mathrm{Re}s\neq\tfrac12`$. Then either $`\mathrm{Re}s>\tfrac12`$ or $`\mathrm{Re}s<\tfrac12`$.

**Case 1: $`\mathrm{Re}s>\tfrac12`$.** Since $`\mathrm{Re}s<1=\mathrm{Re}1`$, we have $`s\neq 1`$. Hence $`\chi\ne 1\vee s\ne 1`$ holds, and $`\mathrm{NV}`$ gives $`L(\chi,s)\neq0`$. This contradicts $`L(\chi,s)=0`$.

**Case 2: $`\mathrm{Re}s<\tfrac12`$.** Put $`s'=1-s`$. Taking the real part of the difference and using that the real part of one is one gives

```math
\mathrm{Re}s' = 1-\mathrm{Re}s,
```

so $`\tfrac12<\mathrm{Re}s'<1`$. The last inequality comes from $`\mathrm{Re}s>0`$.

Apply the lemma on [reflection of Dirichlet L-function zeros](grh_l_function_one_sub_eq_zero.md). Its hypotheses hold:

- $`\mathrm{Re}s\ne0`$, because $`\mathrm{Re}s>0`$.
- $`s\neq1`$, because $`\mathrm{Re}s<1`$.
- $`L(\chi,s)=0`$, by assumption.

It yields

```math
\gamma_\chi(s)=0\quad\text{or}\quad L(\chi^{-1},1-s)=0,
```

where $`\gamma_\chi(s)`$ is the gamma factor, defined as $`\Gamma_{\mathbb R}(s)`$ if $`\chi`$ is even and $`\Gamma_{\mathbb R}(s+1)`$ otherwise.

The first alternative is impossible. The argument of $`\Gamma_{\mathbb R}`$ is $`s`$ or $`s+1`$, with real part $`\mathrm{Re}s>0`$ or $`\mathrm{Re}s+1>0`$ respectively. In both cases the nonvanishing of the real gamma function at arguments with positive real part gives $`\Gamma_{\mathbb R}\ne0`$. So $`\gamma_\chi(s)\ne0`$.

Therefore $`L(\chi^{-1},1-s)=0`$. Now $`\chi^{-1}`$ is a Dirichlet character modulo the same $`N`$, with $`\mathrm{Re}(1-s)>\tfrac12`$. Also $`1-s\ne1`$, since $`\mathrm{Re}(1-s)<1`$. So $`\chi^{-1}\ne1\vee 1-s\ne1`$ holds, and $`\mathrm{NV}`$ applied to $`(N,\chi^{-1},1-s)`$ gives $`L(\chi^{-1},1-s)\neq0`$. This is a contradiction.

Both cases are contradictory, so $`\mathrm{Re}s=\tfrac12`$. This proves $`\mathrm{ZL}`$. The proof uses the nonvanishing hypothesis specialized to modulus $`N`$, the characterization of complex equality by real and imaginary parts (for $`s\ne1`$ from the real part), the [reflection of Dirichlet L-function zeros](grh_l_function_one_sub_eq_zero.md), and the nonvanishing of the real gamma function at arguments with positive real part. The definition of the gamma factor supplies the even/odd split.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L194-L196)

```lean
lemma New.zeros_on_line (h : DirichletLNonvanishingRightOfHalf) : DirichletLZerosOnLine :=
  fun N _ ↦ by grind [h N, Complex.one_re, Complex.sub_re, → LFunction_one_sub_eq_zero,
  Complex.ext_iff, DirichletCharacter.gammaFactor, Complex.Gammaℝ_ne_zero_of_re_pos]
```
