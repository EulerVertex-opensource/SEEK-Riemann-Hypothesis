---
type: lemma
title: "The column counts give a lift weight at every successive rank"
status: draft
source:
  kind: note
depends_on: [grh_card_x]
uses_definitions: [grh_is_lift_weight, grh_data_x, grh_data_kappa, grh_data_w, grh_last_entry, grh_data_t, grh_data_k, grh_parameters_2, grh_data_2, grh_data_h, grh_data_n, grh_fits_ranks, grh_data_h2, grh_data_b1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isLiftWeight_kappa"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "28-31"
  statement_hash: "4c77f2ef55a5"
  proof_hash: "7409cb13ca95"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`j\in\mathbb N`$. Write $`N_i=|I_{X_i}|`$ for the size of the [basis index set](../definitions/grh_data_x.md) at stage $`i`$, $`w_i(\tau)`$ for the [weight](../definitions/grh_data_w.md), $`e_i(\tau)`$ for the [determinant exponent](../definitions/grh_last_entry.md), and $`\kappa_\tau(u)`$ for the [number of columns of height](../definitions/grh_data_kappa.md) $`u`$, for an infinite place $`\tau`$ of the CM field $`E`$ of $`D`$ and a natural-number height $`u`$. For every such $`\tau`$, one has $`N_j\le N_{j+1}`$ and $`\kappa_\tau(u)=0`$ for every $`u\in\mathbb N`$ with $`N_j< u< N_{j+1}`$. Moreover, $`N_j< N_{j+1}`$, and for every such $`\tau`$ the following identity holds in $`\mathbb Z`$, with the natural-number quantities cast to integers after taking the indicated floor.

```math
e_j(\tau)=\left\lfloor\frac{N_{j+1}}2\right\rfloor-w_{j+1}(\tau)+\kappa_\tau(N_j).
```

## Proof

Let $`r`$ be the row rank of $`D`$, $`m`$ its number of theta lifts, and $`k`$ its [rank](../definitions/grh_data_k.md); put $`q=t+1=5r+1`$ and let $`\Delta=h=2r^8`$ be the [gap](../definitions/grh_data_h.md). By the [cardinality of the basis index set](grh_card_x.md) and the definition of the [rank](../definitions/grh_data_n.md) $`n_i`$, $`N_i=n_i=k+iq`$ for all $`i\in\mathbb N`$. In particular, $`N_{j+1}=N_j+q>N_j`$, which also gives the weak rank inequality at every place.

We first verify the bounds needed to select the branches of $`\kappa_\tau`$ and evaluate its natural-number subtractions. The requirements on $`D`$ give $`r\ge3`$, and either $`m=2`$ or $`m\ge4`$. If $`m=2`$, then $`r>m`$. If $`m\ge4`$, put $`y=\exp((\log x)/2)`$. The upper bound on $`m`$ in the requirements on $`D`$ gives $`m\le2y`$, so $`y\ge2`$. The lower bound on $`r`$ gives $`r\ge y^{10}>2y\ge m`$. Thus the truncated subtraction defining $`k`$ yields $`k=r+1-m\ge2`$, and $`k\le r+1`$. Since $`r\ge3`$, we have $`\Delta=2r^8\ge2r^2\ge6r`$, so $`\Delta\ge q`$ and

```math
\left\lfloor\frac{k+q}{2}\right\rfloor\le 3r+1\le\Delta.
```

Fix an infinite place $`\tau`$. If $`N_j< u< N_{j+1}`$, then $`u>k\ge2`$ and $`jq< u-k<(j+1)q`$. No multiple of the positive integer $`q`$ lies strictly between these consecutive multiples. Therefore $`q`$ does not divide $`u-k`$, and the definition of $`\kappa_\tau`$ gives $`\kappa_\tau(u)=0`$. This proves the vanishing required for the [rank compatibility](../definitions/grh_fits_ranks.md).

By the definition of the weight, $`w_i(\tau)=B_\tau+i\Delta+h_2`$, where $`h_2=r^8`$ is the [half-gap](../definitions/grh_data_h2.md) and $`B_\tau=b_1`$ at a thick place and $`B_\tau=b_2`$ otherwise, the [thick-place base weight](../definitions/grh_data_b1.md) and the nonthick base weight. All terms are natural numbers, so $`w_1(\tau)\ge\Delta`$, and $`w_{i+1}(\tau)=w_i(\tau)+\Delta`$.

For $`j=0`$, we have $`N_0=k\ge2`$ and $`N_1=k+q`$. The height-$`k`$ branch of $`\kappa_\tau`$ gives $`\kappa_\tau(k)=w_1(\tau)-\lfloor N_1/2\rfloor`$. The bounds above give $`w_1(\tau)\ge\lfloor N_1/2\rfloor`$, so this natural-number subtraction agrees with integer subtraction. The right-hand side of the claimed identity is therefore zero, which equals $`e_0(\tau)`$ by the definition of the determinant exponent.

For $`j\ge1`$, the height $`N_j=k+jq`$ is strictly greater than $`k`$, and $`q\mid N_j-k`$. The corresponding branch of $`\kappa_\tau`$ gives $`\kappa_\tau(N_j)=\Delta-q`$, with ordinary subtraction since $`\Delta\ge q`$. Also $`N_{j+1}=N_{j-1}+2q`$, so $`\lfloor N_{j+1}/2\rfloor=\lfloor N_{j-1}/2\rfloor+q`$. Substituting these values and the weight recurrence yields

```math
\left\lfloor\frac{N_{j+1}}2\right\rfloor-w_{j+1}(\tau)+\kappa_\tau(N_j)
=\left\lfloor\frac{N_{j-1}}2\right\rfloor-w_j(\tau)
=e_j(\tau),
```

where the last equality is the positive-stage branch of the definition of the determinant exponent. Since $`\tau`$ was arbitrary, the identity holds pointwise, giving the function equality required by the [lift weight condition](../definitions/grh_is_lift_weight.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L28-L31)

```lean
/-- The weight goes up from X_j to X_{j+1} (`IsLiftWeight`): |X_j| < |X_{j+1}|, κ has no column of
height strictly between them, and `Data.lastEntry` j at τ is ⌊|X_{j+1}|/2⌋ − w_{j+1}(τ) + κ(τ,
|X_j|). -/
lemma Data.isLiftWeight_kappa (j : ℕ) : IsLiftWeight (D.X j) (D.X (j + 1)) D.κ ((Fintype.card
  (D.X (j + 1)) / 2 : ℕ) - D.w (j + 1) ·) (D.lastEntry j) := ⟨fun _ ↦ ⟨by grind, fun h ↦ by
    have := @Nat.not_dvd_of_lt_of_lt_mul_succ (D.t + 1) j (h - D.k)
    grind [κ]⟩, by grind, by cases j <;> simp [funext_iff, ↓card_X, n, κ, lastEntry] <;> grind⟩
```
