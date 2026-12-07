---
type: lemma
title: "Integrability of a measurable function with exponential growth bound against $e^{(1-s)v}$ on $(0,\\infty)$ for $\\mathrm{Re}s>2$"
status: draft
source:
  kind: note
  location: "Appendix A, item A.3 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "integrableOn_laplace_of_abs_le"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "40-43"
---

## Statement

Let $`E:\mathbb R\to\mathbb R`$, $`C\in\mathbb R`$ (the type of $`C`$ is fixed to $`\mathbb R`$ by the hypothesis, since $`C\cdot e^v`$ is compared with $`|E(v)|`$ in $`\mathbb R`$), and $`s\in\mathbb C`$. Assume:

1. $`E`$ is Lebesgue (Borel) measurable;
2. for every real $`v\ge 0`$, $`|E(v)|\le C\,e^{v}`$ (real exponential);
3. $`\mathrm{Re}s>2`$.

Then the complex-valued function

```math
v\longmapsto E(v)\,\exp\big((1-s)v\big)
```

(with $`E(v)`$ viewed as complex and $`\exp`$ the complex exponential) is Lebesgue integrable on $`(0,\infty)`$, i.e. $`\int_0^\infty |E(v)e^{(1-s)v}|\,dv<\infty`$. The unused section variables ($`N`$, $`\chi`$, $`d`$) and hypothesis ($`N\ne 0`$) do not enter the statement.

## Proof

Write $`\sigma=\mathrm{Re}s>2`$ and $`f(v)=E(v)\,e^{(1-s)v}`$ for $`v\in(0,\infty)`$, with $`\mu`$ Lebesgue measure restricted to $`(0,\infty)`$. Integrability on $`(0,\infty)`$ means $`f`$ is integrable for $`\mu`$, which requires (i) strong measurability and (ii) integrable domination.

**Step 1 (measurability).** $`v\mapsto E(v)`$ is measurable by hypothesis, and the inclusion $`\mathbb R\hookrightarrow\mathbb C`$ is continuous, so $`v\mapsto E(v)`$ is also measurable as a complex-valued map. The map $`v\mapsto e^{(1-s)v}`$ is continuous $`\mathbb R\to\mathbb C`$, hence measurable. A product of measurable maps into $`\mathbb C`$ is measurable. Since $`\mathbb C`$ is second countable, $`f`$ is strongly measurable, hence a.e.-strongly measurable for $`\mu`$.

**Step 2 (pointwise bound).** Let $`v>0`$. For $`z\in\mathbb C`$ we have $`|e^{z}|=e^{\mathrm{Re}z}`$, and for real $`v`$, $`\mathrm{Re}((1-s)v)=(1-\sigma)v`$. Hence

```math
|f(v)|=|E(v)|\,e^{(1-\sigma)v}.
```

Because $`v\ge0`$, hypothesis 2 gives $`|E(v)|\le Ce^{v}`$. Multiplying by $`e^{(1-\sigma)v}>0`$ and using $`e^{a}e^{b}=e^{a+b}`$,

```math
|f(v)|\le C e^{v}e^{(1-\sigma)v}=C\,e^{(2-\sigma)v}.
```

This holds for every $`v\in(0,\infty)`$. Since $`(0,\infty)`$ is a measurable set, it holds $`\mu`$-almost everywhere (it holds at every point of the support set of $`\mu`$).

**Step 3 (dominating function is integrable).** Put $`a=2-\sigma`$. Since $`\sigma>2`$, $`a<0`$. The function $`v\mapsto e^{av}`$ is integrable on $`(c,\infty)`$ for every $`c`$ when $`a<0`$, because $`\int_0^R e^{av}\,dv=(1-e^{aR})/(-a)\to 1/(-a)`$ (here with $`c=0`$). Multiplying by the constant $`C`$ preserves integrability, so $`g(v)=Ce^{av}`$ is integrable on $`(0,\infty)`$.

**Step 4 (conclusion).** We have $`f`$ a.e.-strongly measurable, $`\|f(v)\|\le g(v)`$ a.e. on $`(0,\infty)`$, and $`g`$ integrable. By the domination criterion for integrability, $`f`$ is integrable on $`(0,\infty)`$. Concretely, $`\int_0^\infty|f|\le \int_0^\infty g=C/(\sigma-2)`$ (so in particular the hypotheses force $`C\ge0`$ whenever they can be satisfied, but the argument does not need this separately). $`\qquad\blacksquare`$

No non-routine step is hidden: the only analytic input is $`\int_0^\infty e^{av}dv<\infty`$ for $`a<0`$, and the rest is the identity $`|e^z|=e^{\mathrm{Re}z}`$ and the triangle-type comparison test.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L40-L43)

```lean
lemma integrableOn_laplace_of_abs_le {C} (m : Measurable E) (h : ∀ v ≥ 0, |E v| ≤ C * v.exp) (hs :
  2 < s.re) : IntegrableOn (fun v ↦ E v * ((1 - s) * v).exp) (Ioi 0) := ((integrableOn_exp_mul_Ioi
  (sub_neg.2 hs) 0).const_mul C).mono' (by fun_prop) (ae_restrict_of_forall_mem (by simp) (by
  simp_intro ..; grw [h, mul_assoc, ← Real.exp_add] <;> grind))
```
