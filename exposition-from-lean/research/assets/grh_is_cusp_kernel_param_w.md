---
type: lemma
title: "Cusp kernel from the doubled parameter on the row space"
status: draft
source:
  kind: note
depends_on: [grh_card_row_index, grh_le_of_has_log_bound, grh_is_cusp_kernel_type_kernel, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [grh_is_cusp_kernel, grh_data_h2, grh_type_kernel, grh_param_w, grh_row_index, grh_ds_kernel, grh_hc_param_has_gap, grh_has_large_gap, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isCuspKernel_paramW"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "154-155"
  statement_hash: "aa8e3c70bd1f"
  proof_hash: "c70d0644ebec"
---

## Statement

Let $`P`$ be a parameter object and $`D`$ admissible data over $`P`$. Write $`E`$ for the CM field of $`D`$ with its prescribed CM type, $`\Phi`$ for its set of infinite places, $`I=I_Y`$ for the [row index set](../definitions/grh_row_index.md), and $`r=|I|`$ for the row rank. Set $`h_2=r^8`$ (the [quantity](../definitions/grh_data_h2.md) $`h_2`$) and $`h=2h_2`$. Fix a sign function $`s:I\to\mathbb Z^\times=\{1,-1\}`$ and put $`l_v=l_W(v):I\to\mathbb Z`$, the [doubled row parameter](../definitions/grh_param_w.md), for each $`v\in\Phi`$. Assume that for every $`v\in\Phi`$, the vector $`l_v`$ is injective, $`l_v(i)+r-1`$ is even for every $`i\in I`$, and $`|l_v(i)-l_v(j)|\ge 2h`$ whenever $`s(i)\ne s(j)`$. The gap inequality is read in $`\mathbb R`$.

Then the function

```math
e(x)=\prod_{v\in\Phi}e_{\lambda_v}(x_v),\qquad x\in G_\infty(E,s)=\prod_{v\in\Phi}U(\mathrm{diag}s),
```

where $`l_v=2\lambda_v`$ and $`e_{\lambda_v}`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md), so that $`e=e_{l_W,s}`$ is the [type kernel](../definitions/grh_type_kernel.md), is a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of order $`h_2`$. In detail, with $`d\mu`$ the measure on $`G_\infty(E,s)`$ used in the definition of cusp kernels, the function $`e`$ is continuous and integrable, $`e(g^{-1})=\overline{e(g)}`$ for every $`g`$, and $`e(1)\ne0`$. For all $`x,y\in G_\infty(E,s)`$,

```math
\int e(z)e((zx)^{-1}y)\,d\mu(z)=\frac{e(x^{-1})}{e(1)}e(y).
```

Writing $`M(x)=\prod_{v\in\Phi}\|x_v\|_{\mathrm{op}}`$ for the product of the operator norms of the underlying matrices, the function $`x\mapsto |e(x)|M(x)^{h_2+1}`$ is integrable, and there is a real constant $`C`$ such that $`|e(x)|M(x)^{h_2}\le C`$ for all $`x`$. There is also a continuous compactly supported function $`\alpha:G_\infty(E,s)\to\mathbb C`$ such that for every $`y\in G_\infty(E,s)`$,

```math
\int \alpha(x)e(x^{-1}y)\,d\mu(x)=e(y).
```

## Proof

[The cardinality of the row index set](grh_card_row_index.md) gives $`|I|=r`$, and the power condition on $`r`$ in the definition of admissible data gives $`r=3^{a+1}`$ for some $`a\in\mathbb N`$. Thus $`I`$ is nonempty. The result that [the product kernel is a cusp kernel](grh_is_cusp_kernel_type_kernel.md), applied with index set $`I`$ and order $`h_2`$, requires that $`l_v`$ have gap $`500r^3+h_2`$ for every $`v\in\Phi`$. We show that $`500r^3+h_2\le h`$.

Write $`L=\log x`$, $`L_1=\log x_1`$, and $`B=\log b`$ for the logarithmic scales of $`D`$. By the power condition on $`m`$, the exponent $`s`$ of $`D`$ equals $`22(b'+1)`$ for some $`b'\in\mathbb N`$. Since $`s\le 32L`$, we have $`L\ge 11/16`$. The scale inequalities give $`L_1\ge10^6 L`$ and $`B\ge10^6 L_1`$, so $`B\ge 10^{12}L>\exp(1)`$. Hence $`\log B>1`$, and the scale inequality $`100\log B\le L`$ gives $`L>100`$.

The [rank window of the admissible datum](../definitions/grh_data_2.md) gives $`\exp(5L)\le r\le 3\exp(5L)`$. Since $`3\le\exp(3)`$ by $`1+t\le\exp(t)`$ at $`t=3`$, we get $`|r|=r\le\exp(5L+3)`$, the upper bound in the [rank bounds, part 5](grh_has_log_bound_scales.md). The positive lower bound for $`r`$ gives $`\exp(40L)=(\exp(5L))^8\le r^8=h_2`$ by the [power rule, part 10](grh_has_log_bound_rules.md), yielding the lower bound in the [half-gap bounds, part 16](grh_has_log_bound_scales.md). The [numeral rule, part 2](grh_has_log_bound_rules.md) gives $`|500|=500\le\exp(500)`$ since $`500`$ is a natural numeral at least two. Applying the [power rule, part 10](grh_has_log_bound_rules.md) to the upper bound for $`r`$ and the [product rule, part 5](grh_has_log_bound_rules.md) to the upper bounds for $`500`$ and $`r^3`$ gives

```math
500r^3\le \exp\bigl(500+3(5L+3)\bigr)=\exp(509+15L).
```

Since $`L>100`$, we have $`509+15L<40L`$. By monotonicity of the exponential and the lower bound for $`h_2`$, it follows that

```math
500r^3\le \exp(509+15L)<\exp(40L)\le h_2.
```

This is the [comparison from logarithmic size bounds](grh_le_of_has_log_bound.md). Adding $`h_2`$ gives $`500r^3+h_2\le 2h_2=h`$ in $`\mathbb R`$.

At each infinite place, lowering the gap bound from $`h`$ to $`500r^3+h_2`$ preserves injectivity and parity. For entries of opposite signs the original inequality implies $`|l_v(i)-l_v(j)|\ge 2h\ge2(500r^3+h_2)`$. This is the monotonicity of the [gap condition](../definitions/grh_hc_param_has_gap.md) in the bound, and the resulting condition is that $`l_v`$ has a [large gap](../definitions/grh_has_large_gap.md) at order $`h_2`$. The result that the product kernel is a cusp kernel therefore shows that the product defining $`e`$ is a cusp kernel of order $`h_2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L154-L155)

```lean
/-- If the doubled parameter `Data.paramW` v has gap h for the signs s at every infinite place
v, then the product function `typeKernel` on G_∞ for this parameter and s is a cusp kernel
(`IsCuspKernel`) of order h₂. -/
lemma isCuspKernel_paramW : IsCuspKernel D.h₂ (typeKernel D.paramW s) := isCuspKernel_typeKernel
  (hs · |>.mono (by simpa [↓card_rowIndex, h, two_mul] using D.le_of_hasLogBound))
```
