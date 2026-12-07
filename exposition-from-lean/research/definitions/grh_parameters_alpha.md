---
type: definition
title: "The finite idele given by the inverse different generator at the places dividing $c_0$"
status: draft
depends_on: [grh_c0_in_e, grh_tower_deg, grh_rel_different_gen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.α"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "200-202"
  statement_hash: "5905d8f4ba8d"
  proof_hash: "0e36730d3a46"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`P=(N_0,d)`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, put $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ ($`N_0`$ times the [tower degree](grh_tower_deg.md) at $`s`$, with $`\lfloor\log_3 0\rfloor`$ read as $`0`$ by item 10 of the [total-function conventions](grh_formalization_conventions.md)) and $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$. Let $`E`$ be the cyclotomic extension of $`K`$ obtained by adjoining a primitive $`N_1`$-th root of unity, and let $`\zeta`$ be its chosen primitive root, viewed in $`\mathcal O_E`$. Write $`c_0=(1+i\sqrt d)/2`$ for the [corresponding algebraic integer](grh_c0_in_e.md) mapped from $`\mathcal O_K`$ to $`\mathcal O_E`$, and put $`\delta=\Phi_{N_1}'(\zeta)\in\mathcal O_E`$, where $`\Phi_{N_1}`$ is the $`N_1`$-th cyclotomic polynomial. The element $`\delta`$ is the nonzero [relative different generator](grh_rel_different_gen.md) $`\delta_{E/K}`$.

For a finite place $`w`$ of $`E`$, let $`\mathfrak p_w`$ be its corresponding nonzero prime ideal of $`\mathcal O_E`$, and let $`a_w`$ denote the image of $`a\in E`$ in the completion $`E_w`$. We write $`\alpha=\alpha(P,s)\in\mathbb A_{E,f}^\times`$ for the finite idele with components

```math
\alpha(P,s)_w=\begin{cases}
\delta_w^{-1}, & c_0\in\mathfrak p_w,\\
1, & c_0\notin\mathfrak p_w.
\end{cases}
```

Its inverse has component $`\delta_w`$ when $`c_0\in\mathfrak p_w`$ and $`1`$ otherwise. In the defining construction, the idempotent $`e=e_S\in\mathbb A_{E,f}`$, for $`S`$ the set of finite places $`w`$ with $`c_0\in\mathfrak p_w`$, has component $`1`$ at the places with $`c_0\in\mathfrak p_w`$ and $`0`$ elsewhere. The multiplicative map $`a\mapsto e\,\iota(a)+(1-e)`$, with $`\iota`$ the diagonal embedding of $`E`$ into $`\mathbb A_{E,f}`$, sends the field unit $`\delta^{-1}`$ to the stated adelic unit. The identity $`e^2=e`$ ensures multiplicativity, and the same map sends $`\delta`$ to the inverse.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L200-L202)

```lean
/-- The finite idele α with component 1/P'(ζ) at the places dividing c₀ = (1 + √−d)/2 and 1
elsewhere, P'(ζ) = `Parameters.relDifferentGen`. -/
noncomputable def Parameters.α P s := let e := idem {w | c₀InE P s ∈ w.1}
  (Units.mk0 _ (P.relDifferentGen_ne_zero s))⁻¹.map
    ⟨⟨(e * algebraMap _ _ · + (1 - e)), by simp⟩, by grind [idem_mul_self]⟩
```
