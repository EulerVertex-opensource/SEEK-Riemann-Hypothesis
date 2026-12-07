---
type: lemma
title: "Right-half-plane nonvanishing of Dirichlet L-functions implies the Riemann hypothesis"
status: draft
source:
  kind: note
depends_on: [lib_grh_dirichlet_equivalent_forms, lib_dirichlet_l_functional_equation]
uses_definitions: [lib_riemann_hypothesis_grh_dirichlet, grh_riemann_zeta_zeros_on_line]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "New.zeta_zeros_on_line"
  module: "New.Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Main.lean"
  lines: "200-204"
  statement_hash: "17632fd1c895"
  proof_hash: "e0fbd085eeda"
---

## Statement

Assume that for every nonzero natural number $`N`$, every complex Dirichlet character $`\chi`$ modulo $`N`$, and every $`s\in\mathbb C`$, if $`\mathrm{Re}s>1/2`$ and either $`\chi`$ is different from the principal character modulo $`N`$ or $`s\ne 1`$, then $`L(\chi,s)\ne 0`$.

Then for every $`s\in\mathbb C`$, if $`\zeta(s)=0`$, there is no $`n\in\mathbb N`$ with $`s=-2(n+1)`$, and $`s\ne 1`$, then $`\mathrm{Re}s=1/2`$.

## Proof

For the principal character modulo $`1`$, the Dirichlet $`L`$-function agrees with $`\zeta`$ at every $`w\ne 1`$. The hypothesis with $`N=1`$ therefore gives $`\zeta(w)\ne 0`$ whenever $`\mathrm{Re}w>1/2`$ and $`w\ne 1`$.

Fix $`s`$ satisfying the three hypotheses of the conclusion. The special value $`\zeta(0)=-1/2`$ gives $`s\ne 0`$. The specialization to modulus $`1`$ also gives $`\mathrm{Re}s\le 1/2`$.

Write $`\Lambda`$ for the completed Riemann zeta function and $`\Gamma_{\mathbb R}`$ for its gamma factor. Use the everywhere-defined versions of these functions and the convention $`a/0=0`$. The zeros of $`\Gamma_{\mathbb R}`$ are exactly the points $`-2m`$ with $`m\in\mathbb N`$. The case $`m=0`$ is excluded by $`s\ne0`$, and the case $`m=n+1`$ is excluded by the hypothesis on $`s`$. Thus $`\Gamma_{\mathbb R}(s)\ne 0`$. The quotient formula gives, for every $`w\ne 0`$,
```math
\zeta(w)=\frac{\Lambda(w)}{\Gamma_{\mathbb R}(w)}.
```

At $`w=s`$, multiplying by the nonzero denominator gives $`\Lambda(s)=0`$. The functional equation for the completed zeta function, the modulus-$`1`$ case of [lib_dirichlet_l_functional_equation](../library/davenport_multiplicative_number_theory/assets/lib_dirichlet_l_functional_equation.md), gives $`\Lambda(1-s)=\Lambda(s)=0`$. Since $`s\ne 1`$, we have $`1-s\ne 0`$, so the same quotient identity gives $`\zeta(1-s)=0`$. Since $`s\ne 0`$, we also have $`1-s\ne 1`$. The specialization to modulus $`1`$ now gives $`\mathrm{Re}(1-s)\le 1/2`$. As $`\mathrm{Re}(1-s)=1-\mathrm{Re}s`$, this yields $`\mathrm{Re}s\ge 1/2`$. The two bounds give $`\mathrm{Re}s=1/2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L200-L204)

```lean
/-- Assume h: no Dirichlet L-function vanishes in Re s > 1/2 (the pole at s = 1 excepted). Then
the Riemann hypothesis holds: every zero s ≠ 1 of ζ other than −2, −4, … has Re s = 1/2. -/
lemma New.zeta_zeros_on_line (h : DirichletLNonvanishingRightOfHalf) :
    RiemannZetaZerosOnLine := fun s ↦ by
  obtain _ := h 1 1 s, h 1 1 (1 - s), @Nat.or_exists_add_one, riemannZeta_zero
  simp_all
  grind [riemannZeta_def_of_ne_zero, completedRiemannZeta_one_sub, Complex.Gammaℝ_eq_zero_iff]
```
