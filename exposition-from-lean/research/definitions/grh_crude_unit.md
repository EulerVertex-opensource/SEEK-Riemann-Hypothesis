---
type: definition
title: "Crude unit from the chosen group order"
status: draft
depends_on: [grh_data_2, grh_chosen_group_order]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "crudeUnit"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "27-27"
  statement_hash: "c855c3b966f2"
  proof_hash: "773dd2c6d7f8"
---

## Statement

For each $`\ell\in\mathbb N`$, each parameter record $`P`$, and each [admissible data record](grh_data_2.md) $`D`$ for $`P`$, we write $`\mathrm{cr}_{\ell}=\mathrm{cr}_\ell(D)`$ for the nonnegative real number

```math
\mathrm{cr}_{\ell}(D)=v_\ell(M_D)+\left(\frac12\right)^\ell,
```

where the natural-number valuation is viewed as a nonnegative real. The [chosen group order](grh_chosen_group_order.md) $`M_D=\#\mathcal G_{rt}`$ is the natural cardinality of the product of the groups $`\mathrm{GL}_{rt}(\mathbb F_w)`$ indexed by pairs $`(i,w)`$, where $`i\in\{0,1\}`$ and $`w`$ is a finite place of the CM field $`E`$ of $`D`$ whose prime ideal contains both $`g_i`$ and the complex conjugate of $`\pi_G`$, viewed in the ring of integers of $`E`$. Here $`g_i`$, $`\pi_G`$, and $`r`$ come from $`D`$, $`t=5r`$, and $`\mathbb F_w`$ is the residue field of the completion of $`E`$ at $`w`$.

For $`\ell\ge 2`$ and $`M>0`$, $`v_\ell(M)`$ is the largest $`k\in\mathbb N`$ such that $`\ell^k`$ divides $`M`$. Its value is $`0`$ whenever $`\ell=0`$, $`\ell=1`$, or $`M=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L27-L27)

```lean
/-- The real number cr_ℓ = v_ℓ(Mk) + 2^{−ℓ}, where Mk is the integer `Data.chosenGroupOrder`. -/
def crudeUnit (ℓ : ℕ) {P} (D : Data P) : NNReal := padicValNat ℓ D.chosenGroupOrder + (1 / 2) ^ ℓ
```
