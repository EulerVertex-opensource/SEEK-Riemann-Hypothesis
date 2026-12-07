---
type: definition
title: "Local ask at a natural number"
status: draft
depends_on: [grh_nominal_weight, grh_data_place_of_int]
uses_definitions: [grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.localAsk"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "19-20"
  statement_hash: "fc7f40931573"
  proof_hash: "e3804997da19"
---

## Statement

Let $`P`$ be a parameter record with prime $`d`$, and let $`D`$ be admissible data for $`P`$. For every $`p\in\mathbb N`$, $`y\in\mathbb R`$, and $`\sigma\in\Phi_D`$, where $`\Phi_D`$ is the group of infinite places of the field $`E`$ attached to $`D`$, we write $`\mathrm{ask}_{D,p}(y,\sigma)`$ for the real-valued local ask:

```math
\mathrm{ask}_{D,p}(y,\sigma)=\frac{1-\chi_K(p)}{2}\sum_{e\in\mathbb N}
\begin{cases}
\max\!\left\{\dfrac{y}{p^e}-w^{\mathrm{nom}}\bigl(\sigma_{-p^e}\,\sigma\bigr),\,0\right\}, & e>0\text{ and }(e\text{ is odd or }p=d),\\
0, & \text{otherwise}.
\end{cases}
```

Here $`\chi_K(p)=\left(\frac{p}{d}\right)`$ is the Legendre symbol of the residue of $`p`$ modulo $`d`$, viewed as a real number. Set $`N=N_1(s)`$, where $`s`$ is the exponent of $`D`$. For an integer $`\nu`$, the [place](grh_data_place_of_int.md) $`\sigma_\nu`$ corresponds to the residue class of $`\nu`$ under the group identification $`\Phi_D\cong(\mathbb Z/N\mathbb Z)^\times`$ if that class is a unit, and is the identity place otherwise. In the formula, the index of $`\sigma_{-p^e}`$ is the integer negative of $`p^e`$, and multiplication by $`\sigma`$ takes place in $`\Phi_D`$.

The [nominal weight](grh_nominal_weight.md) $`w^{\mathrm{nom}}(\rho)`$ is $`a/x`$ for $`\rho`$ in the set $`\mathrm{Thick}`$ of thick places of $`D`$ and $`a/x_1`$ otherwise, with $`x=\exp(\log x)`$, $`x_1=\exp(\log x_1)`$, and $`a`$ the least multiple of $`N`$ at least $`xb`$, where $`b`$ is the scale of $`D`$. Division is in $`\mathbb R`$, with $`y/0=0`$. The sum is the infinite sum over $`e\in\mathbb N`$, with the convention that it has value zero when the displayed family is not summable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L19-L20)

```lean
/-- The ask at p: ((1 − (p/d))/2)·∑ (y/p^e − w(−p^e σ))⁺ over e ≥ 1 with e
odd or p = d, where w = `Data.nominalWeight`. -/
def localAsk (y : ℝ) σ := (1 - chiK P.d p) / 2 * ∑' e, ite (0 < e ∧ (Odd e ∨ p = P.d))
    (y / p ^ e - D.nominalWeight (D.placeOfInt (-p ^ e) * σ))⁺ 0
```
