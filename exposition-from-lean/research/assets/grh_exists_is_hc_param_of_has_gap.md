---
type: lemma
title: "Realization of integer vectors with a gap as doubled Harish–Chandra parameters"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_hc_param_of_le]
uses_definitions: [grh_to_hc_param, grh_is_hc_param_2, grh_hc_param_has_gap, grh_hc_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isHCParam_of_hasGap"
  module: "New.Rows.MemberKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MemberKernels.lean"
  lines: "111-113"
  statement_hash: "d36660e51981"
  proof_hash: "ff8e6d212151"
---

## Statement

Let $`L`$ and $`N`$ be finite sets, let $`d=|L|`$, and fix $`s\colon L\to\mathbb Z^\times`$, $`c\in\mathbb R`$, and $`l\colon N\to(L\to\mathbb Z)`$. Suppose that for every $`w\in N`$, the function $`l_w`$ is injective, $`l_w(i)+d-1`$ is even for every $`i\in L`$, and for every $`i,j\in L`$ with $`s(i)\ne s(j)`$ one has $`2c\le |l_w(i)-l_w(j)|`$, with the right-hand side viewed as a real number.

Then there exist $`\kappa\colon N\to(\mathbb N\to\mathbb N)`$ and $`e\colon N\to\mathbb Z`$ such that for every $`w\in N`$, the function $`l_w`$ is injective and, for every $`i\in L`$, there is a $`p\in\mathbb N`$ with $`p< d`$ satisfying

```math
l_w(i)=2\left(e(w)+\sum_{\substack{h\in\mathbb N\\p< h< d}}\kappa(w,h)\right)+d-1-2p.
```

The sum is zero when its index set is empty, and the displayed equality is in $`\mathbb Z`$.

## Proof

The hypotheses say exactly that, at every $`w`$, the vector $`l_w`$, [regarded as a Harish–Chandra parameter for the signs](../definitions/grh_to_hc_param.md) $`s`$, [has gap](../definitions/grh_hc_param_has_gap.md) $`c`$; this regards the same integer vector as a parameter indexed by the signs $`s`$.

For each $`w\in N`$, define an integer $`a(w)`$ by

```math
a(w)=
\begin{cases}
\displaystyle\min_{i\in L}\left(\left\lfloor\frac{l_w(i)}2\right\rfloor+\left\lfloor\frac d2\right\rfloor\right),&L\ne\varnothing,\\
0,&L=\varnothing.
\end{cases}
```

If $`L`$ is nonempty, the minimum exists because the set of values is finite and nonempty. It is at most each value in that set. Thus for every $`w\in N`$ and $`i\in L`$,

```math
a(w)\le\left\lfloor\frac{l_w(i)}2\right\rfloor+\left\lfloor\frac d2\right\rfloor.
```

This bound is vacuous when $`L`$ is empty. Both divisions in the lower-bound hypothesis of [the existence of Harish–Chandra parameters under an upper bound on the shift](grh_exists_is_hc_param_of_le.md) are integer divisions by $`2`$, so this is exactly the required inequality.

Apply [that existence result](grh_exists_is_hc_param_of_le.md) with the identically zero function $`N\to(\mathbb N\to\mathbb N)`$ as its initial weight and with $`a`$ as its integer offset. The gap hypotheses and the bound just proved give a function $`f\colon N\to(\mathbb N\to\mathbb N)`$ such that $`l`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(f,\,w\mapsto a(w)+f(w,d))`$, where $`f(w,d)`$ is viewed as an integer. Take $`\kappa=f`$ and $`e(w)=a(w)+f(w,d)`$. Unfolding this condition gives the injectivity and the index $`p< d`$ for each entry. The formula for the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) $`l_{\kappa,e}`$ gives the displayed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MemberKernels.lean#L111-L113)

```lean
/-- If every l_w satisfies `HasGap` (in particular has distinct entries ≡ n − 1 mod 2), then l
is twice the Harish-Chandra parameter of some weight (κ,e). -/
lemma exists_isHCParam_of_hasGap {s : L → ℤˣ} {c : ℝ} {l : N → L → ℤ} (hc : ∀ w,
  (toHCParam s (l w)).HasGap c) :
  ∃ κ e, IsHCParam κ e l := by grind [exists_isHCParam_of_le 0 hc fun _ ↦ Finite.ciInf_le _]
```
