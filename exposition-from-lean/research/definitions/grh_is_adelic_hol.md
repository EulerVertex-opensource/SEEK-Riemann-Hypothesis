---
type: definition
title: "Adelic holomorphy of prescribed order and weight"
status: draft
depends_on: [grh_is_hol_of_weight, grh_u_sign]
uses_definitions: [grh_is_hol_of_weight]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "IsAdelicHol"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "47-47"
  statement_hash: "479dd0f935a9"
  proof_hash: "196497ec1d84"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`s\colon n\to\{\pm1\}`$ be a sign function. Write $`\Phi`$ for the set of infinite places of $`E`$, $`M=M_n(\mathbb C)`$ for the complex matrices indexed by $`n`$, and $`J=\mathrm{diag}(s)`$. Set $`G=G_\infty\times G_f`$, where $`G_\infty=\prod_{\tau\in\Phi}U(J)`$ with $`U(J)=\{A\in\mathrm{GL}_n(\mathbb C):A^*JA=J\}`$, and $`G_f=\{A\in\mathrm{GL}_n(\mathbb A_{E,f}):A^*A=I\}`$. Here $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$, and $`A^*`$ is transpose followed by complex conjugation or, over the finite adeles, by the involution induced by CM conjugation.

Given $`o'\colon n\to\mathbb Z`$, $`u'\colon\Phi\to(n\to\mathbb Z)`$, and $`F'\colon G\to\mathbb C`$, we say that $`F'`$ is adelically holomorphic of weight $`u'`$ for the order $`o'`$ if and only if for every $`g\in G`$ there exists a function $`H_g\colon M^\Phi\to\mathbb C`$ with the following property. For every $`h\in G_\infty`$ and every $`b\in M^\Phi`$ such that, for each $`\tau\in\Phi`$, $`\det b_\tau\ne0`$ and $`(b_\tau)_{ij}=0`$ whenever $`o'(j)< o'(i)`$, define $`z\in M^\Phi`$ by $`z_\tau=h_\tau b_\tau`$. Then $`H_g`$ is complex analytic at $`z`$ and satisfies

```math
H_g(z)=\left(\prod_{\tau\in\Phi}\prod_{i\in n}(b_\tau)_{ii}^{\,u'(\tau)(i)}\right) F'\bigl(g\,(h,1_{G_f})\bigr).
```

The triangularity condition allows entries between indices with equal $`o'`$-values. The auxiliary sign function in the [definition of holomorphy of weight](grh_is_hol_of_weight.md) $`u'`$ for the order $`o'`$ is the all-$`+1`$ function here, so its commutation conditions on $`h_\tau`$ and $`b_\tau`$ are automatic. The products use integer powers on $`\mathbb C`$, with $`0^0=1`$ and $`0^k=0`$ for negative integers $`k`$. Empty products equal $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L47-L47)

```lean
/-- For every adelic g, the function h ↦ F(g·(h,1)) on the archimedean group is holomorphic of
weight u for the order o (`IsHolOfWeight`). -/
def IsAdelicHol := ∀ g, IsHolOfWeight s o' u' (F' <| g * ⟨·, 1⟩)
```
