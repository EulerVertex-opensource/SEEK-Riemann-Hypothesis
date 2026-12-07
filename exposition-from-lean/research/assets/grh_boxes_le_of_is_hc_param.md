---
type: lemma
title: "Bounds on the number of boxes and the absolute shifts from Harish–Chandra parameters"
status: draft
source:
  kind: note
depends_on: [grh_fits_ranks_refl, grh_exists_decr_position_eq, grh_sum_diagram_weight_eq_boxes]
uses_definitions: [grh_is_hc_param_2, grh_boxes]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "boxes_le_of_isHCParam"
  module: "New.Rows.MemberKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MemberKernels.lean"
  lines: "92-96"
  statement_hash: "3f0cb3c5541c"
  proof_hash: "03ae9d0676ac"
---

## Statement

Let $`L`$ and $`N`$ be finite sets with $`L`$ nonempty, and write $`r=|L|`$. Let $`e:N\to\mathbb Z`$, $`l:N\to L\to\mathbb Z`$, and $`\kappa:N\to\mathbb N\to\mathbb N`$. For $`w\in N`$ and $`p\in\mathbb N`$, put $`D_w(p)=\sum_{p< h< r}\kappa(w,h)`$, with the sum over natural numbers. Assume that for every $`w\in N`$, the map $`i\mapsto l(w,i)`$ is injective and that for each $`i\in L`$ there exists a natural number $`p< r`$ such that, in integer arithmetic,

```math
l(w,i)=2\bigl(e(w)+D_w(p)\bigr)+r-1-2p.
```

Then for every $`\beta\in\mathbb N`$ such that $`|l(w,i)|\le\beta`$ for every $`w\in N`$ and $`i\in L`$, one has, for the [number of boxes in columns of height below](../definitions/grh_boxes.md) $`r`$,

```math
|\kappa|_{< r}=\sum_{w\in N}\sum_{0\le h< r}h\,\kappa(w,h)\le |N|\,r\,\beta,
```

and the natural-number absolute value of $`e(w)`$ is at most $`\beta`$ for every $`w\in N`$. In the hypothesis on $`l`$, $`\beta`$ is viewed as an integer.

## Proof

Since $`L`$ is nonempty, $`r\ge 1`$. Fix $`w\in N`$. By [the realization of each decreasing position](grh_exists_decr_position_eq.md), for each natural number $`q< r`$ some entry of $`l(w,\cdot)`$ equals $`2(e(w)+D_w(q))+r-1-2q`$. Apply this at $`q=0`$ and $`q=r-1`$, and denote the two resulting entries by $`a`$ and $`b`$, respectively. The sum defining $`D_w(r-1)`$ is empty, so in integer arithmetic

```math
a=2e(w)+2D_w(0)+r-1,\qquad b=2e(w)-(r-1).
```

The absolute-value hypothesis gives $`a\le\beta`$ and $`b\ge-\beta`$. Since $`D_w(0)\ge 0`$ and $`r-1\ge 0`$, we have $`b\le 2e(w)\le a`$. Thus $`-\beta\le 2e(w)\le\beta`$, which gives $`|e(w)|\le\beta`$ because $`\beta\ge 0`$. This is the required bound on the natural-number absolute value.

Subtracting $`b`$ from $`a`$ also gives

```math
2D_w(0)\le 2D_w(0)+2(r-1)=a-b\le2\beta.
```

Hence $`D_w(0)\le\beta`$. For each $`p< r`$, the sum defining $`D_w(p)`$ uses a subset of the indices defining $`D_w(0)`$, and all summands are nonnegative. Consequently $`D_w(p)\le\beta`$ for every $`w\in N`$ and $`0\le p< r`$.

For each $`w`$, reorder the finite sum $`\sum_{0\le p< r}D_w(p)`$. Each $`\kappa(w,h)`$ with $`0\le h< r`$ occurs once for each $`p\in\{0,\ldots,h-1\}`$, so it occurs exactly $`h`$ times, including zero times when $`h=0`$. This gives [the identity expressing the number of boxes as the sum of the diagram weights](grh_sum_diagram_weight_eq_boxes.md), applied with [the reflexive rank fit](grh_fits_ranks_refl.md). Summing the termwise bound over the $`|N|r`$ pairs gives

```math
|\kappa|_{< r}=\sum_{w\in N}\sum_{0\le p< r}D_w(p)\le |N|\,r\,\beta.
```

Together with the absolute-value bound for every $`w`$, this proves both conclusions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MemberKernels.lean#L92-L96)

```lean
lemma boxes_le_of_isHCParam {e : N → ℤ} {l : N → L → ℤ} {κ} [Nonempty L] (h :
  IsHCParam κ e l) {β : ℕ} (hβ : ∀ w i, |l w i| ≤ β) : boxes κ (card L) ≤ card N * card L * β ∧ ∀ w,
  (e w).natAbs ≤ β := by grw [← FitsRanks.refl.sum_diagramWeight_eq_boxes,
  sum_le_card_nsmul _ _ β] <;> simp <;> intro w <;> grind [h.exists_decrPosition_eq w
  (Nat.sub_one_lt (by simp)), h.exists_decrPosition_eq w, card_pos_iff, Ioo_eq_empty]
```
