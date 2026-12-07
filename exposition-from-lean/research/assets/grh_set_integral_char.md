---
type: lemma
title: "Orthogonality of multiplicative functions on an open additive subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "setIntegral_char"
  module: "Lib.General.Measure.SubgroupIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/SubgroupIntegral.lean"
  lines: "60-63"
---

## Statement

Let $`V`$ be a topological abelian group with its Borel $`\sigma`$-algebra, let $`\nu`$ be a translation-invariant Borel measure on $`V`$, let $`M \le V`$ be an open additive subgroup, and let $`\chi : V \to \mathbb{C}`$ satisfy $`\chi(x + y) = \chi(x)\chi(y)`$ for all $`x, y \in V`$. Then

```math
\int_M \chi(x) \, d\nu(x) = \begin{cases} \nu_{\mathbb{R}}(M) & \text{if } \chi(x) = 1 \text{ for all } x \in M, \\ 0 & \text{otherwise,} \end{cases}
```

where the left-hand side is the Bochner integral with respect to $`\nu`$ restricted to $`M`$ (defined to be $`0`$ whenever $`\chi`$ is not integrable on $`M`$), and $`\nu_{\mathbb{R}}(M)`$ is the real-valued measure of $`M`$ (equal to $`0`$ if $`\nu(M) = \infty`$).

## Proof

If $`\chi`$ is not integrable on $`M`$ with respect to $`\nu`$, then the Bochner integral $`\int_M \chi(x) \, d\nu(x)`$ is $`0`$ by convention. If in addition $`\chi(x) = 1`$ for all $`x \in M`$, then since $`M`$ is open (hence measurable) the constant function $`1`$ is measurable on $`M`$, so nonintegrability forces $`\nu(M) = \infty`$ and thus $`\nu_{\mathbb{R}}(M) = 0`$ as well.

Now assume that $`\chi`$ is integrable on $`M`$. If $`\chi(x) = 1`$ for all $`x \in M`$, then since $`M`$ is measurable, $`\int_M \chi(x) \, d\nu(x) = \int_M 1 \, d\nu(x) = \nu_{\mathbb{R}}(M)`$. Otherwise, there exists $`m \in M`$ with $`\chi(m) \ne 1`$. Since $`M`$ is an additive subgroup and $`\nu`$ is translation-invariant, left translation by $`m`$ preserves the restriction of $`\nu`$ to $`M`$, so

```math
\int_M \chi(x) \, d\nu(x) = \int_M \chi(m + x) \, d\nu(x) = \chi(m) \int_M \chi(x) \, d\nu(x).
```

Since $`\chi(m) \ne 1`$, it follows that $`\int_M \chi(x) \, d\nu(x) = 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/SubgroupIntegral.lean#L60-L63)

```lean
lemma setIntegral_char (ho : @IsOpen V _ M) {χ : V → ℂ} (h : ∀ x y, χ (x + y) = χ x * χ y) :
    ∫ x in M, χ x ∂ν = ite (∀ x ∈ M, χ x = 1) ↑(ν.real M) 0 := by
  split; simp [setIntegral_congr_fun ho.measurableSet ‹_›]; by_contra
  simp_all [← mul_eq_right₀ this, ← integral_const_mul, ← h, setIntegral_add_mem]
```
