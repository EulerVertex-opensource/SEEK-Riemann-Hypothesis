---
type: lemma
title: "Standard terminal spaces and finite-dimensional principal forms"
status: draft
source:
  kind: note
depends_on: [grh_has_gap_signs_y_param_w, grh_has_gap_param_w, grh_exists_space_y, grh_is_std_signed_space, grh_is_cusp_kernel_param_w, grh_is_open_level_of, grh_finite_level_space, grh_is_primitive_root_zeta, grh_card_chosen_place]
uses_definitions: [grh_parameters_2, grh_data_2, grh_row_index, grh_data_h, grh_space_y, grh_space_is_std, grh_space_w, grh_space_2, grh_param_w, grh_hc_param_has_gap, grh_principal_forms, grh_type_kernel, grh_data_chosen, grh_signs_w, grh_basis_number, grh_data_k, grh_data_e, grh_stably_unram, grh_parameters_n1]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "Data.isStd_spaceY"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "97-158"
---

## Statement

**Setting.** Fix [parameters](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. Write $`E`$ for its CM field, $`m`$ for its number of lifts, $`I`$ for its [row index set](../definitions/grh_row_index.md), $`r=|I|`$, and $`h=2r^8`$ for its [gap parameter](../definitions/grh_data_h.md).

1. The [chosen framed space](../definitions/grh_space_y.md) $`Y_m`$ is [standard](../definitions/grh_space_is_std.md). Its signs are all $`+1`$ and its distinguished adelic point is the identity.

2. The [signed diagonal space](../definitions/grh_space_w.md) $`W_m`$ is standard. Its signs are all $`+1`$ and its distinguished adelic point is the identity.

3. Let $`s:I\to\{+1,-1\}`$ and let $`V`$ be any [Hermitian space with adelic point](../definitions/grh_space_2.md) over $`E`$ with these indices and signs. At each infinite place $`v`$, let $`l_v`$ be the [doubled row parameter](../definitions/grh_param_w.md), twice the row weight in the prescribed basis numbering. Assume that $`l_v`$ has [gap](../definitions/grh_hc_param_has_gap.md) $`h`$ for $`s`$ at every $`v`$. Thus $`l_v`$ is injective, $`l_v(i)+r-1`$ is even for every $`i`$, and $`2h\le |l_v(i)-l_v(j)|`$ in $`\mathbb R`$ whenever $`s(i)\ne s(j)`$. Then the complex vector space of [principal forms](../definitions/grh_principal_forms.md) on $`V`$ is finite-dimensional. It consists of the forms of [product kernel type](../definitions/grh_type_kernel.md) $`e(x)=\prod_{v\mid\infty}e_{l_v/2}(x_v)`$ fixed by finite right translation by every integral unitary element whose reduction is the identity at each [chosen place](../definitions/grh_data_chosen.md) above $`g_0,g_1`$.

For part 3 the required gap is available for the [initial row signs](grh_has_gap_signs_y_param_w.md) and for the [signs of each lift space](grh_has_gap_param_w.md).

## Proof

1. $`Y_m`$ is the witness selected by the [existence theorem for the framed space](grh_exists_space_y.md) at $`j=m`$. Its terminal clause gives standardness since $`m\le m`$.

2. By the [sign rule](../definitions/grh_signs_w.md) for $`W_j`$, the sign at $`i\in I`$ is $`-1`$ when $`\max(k+j-1,0)\le\beta(i)`$ and $`+1`$ otherwise, where $`\beta\colon I\xrightarrow{\sim}\{0,\dots,r-1\}`$ is the [basis numbering](../definitions/grh_basis_number.md) and $`k=\max(r+1-m,0)`$ is the [rank parameter](../definitions/grh_data_k.md) of $`D`$. Write $`L=\log x`$ for the first logarithmic scale of $`D`$ and $`a`$ for its scale exponent (avoiding clash with the sign function $`s`$ of part 3). By the power condition in the definition of [admissible data](../definitions/grh_data_2.md), there is $`\nu\in\mathbb N`$ with $`m=2^{\nu+1}`$ and $`a=22(\nu+1)`$, so $`22\le a`$. Together with the admissibility bound $`a\le 32L`$, this gives $`L\ge 11/16`$ and hence $`(9/2)L\ge 99/32>1`$. Using $`\exp(u)\ge 1+u`$ at $`u=(9/2)L`$ yields $`\exp((9/2)L)\ge 1+99/32>2`$ (so $`(9/2)L>\log 2`$). By the size windows for $`m`$ and $`r`$ in the definition of admissible data,

   $`\displaystyle m\le 2\exp(L/2)<\exp((9/2)L)\exp(L/2)=\exp(5L)\le r.`$

   Hence $`m< r`$ (in particular $`m\le r+1`$ in $`\mathbb N`$), so the subtraction in $`k=\max(r+1-m,0)`$ is untruncated. Thus $`k+m=r+1\ge 1`$, and at $`j=m`$ the threshold is $`\max(k+m-1,0)=k+m-1=r`$. Every basis number satisfies $`\beta(i)< r`$, so all signs of $`W_m`$ are $`+1`$.

   To verify the field hypothesis of [standardness of the all-positive signed space](grh_is_std_signed_space.md), we show that the [CM field](../definitions/grh_data_e.md) $`E`$ of $`D`$ is [stably unramified](../definitions/grh_stably_unram.md). Write $`P=(N_0,d)`$ for the [admissible parameters](../definitions/grh_parameters_2.md), and let $`N_1(a)=N_0\,3^{\ell_3(a)+5}2^a`$ be the [cyclotomic order](../definitions/grh_parameters_n1.md) attached to $`a`$. Then $`18480\mid N_0`$, and $`N_0\mid 2(d+1)`$ with $`2(d+1)>0`$, so $`N_0>0`$ and $`N_1(a)>0`$. Since $`\ell_3(a)+5\ge 5\ge 1`$, $`3`$ divides $`3^{\ell_3(a)+5}`$, whence $`3\cdot 18480\mid N_1(a)`$. As $`3\cdot 18480=55440=11\cdot 5040`$, it follows that $`5040\mid N_1(a)`$, so $`q=N_1(a)/5040`$ is a positive natural number with $`5040q=N_1(a)`$. By [primitivity of the chosen cyclotomic element](grh_is_primitive_root_zeta.md), $`E`$ contains a primitive $`N_1(a)`$-th root of unity $`\zeta`$. Set $`\eta=\zeta^q\in E`$. Then $`\eta^{5040}=\zeta^{5040q}=\zeta^{N_1(a)}=1`$, and if $`\eta^n=1`$ for $`n\in\mathbb N`$, then $`\zeta^{qn}=1`$, so $`5040q=N_1(a)\mid qn`$ and cancelling $`q>0`$ yields $`5040\mid n`$. Thus $`\eta`$ is a primitive $`5040`$-th root of unity in $`E`$, so $`E`$ is stably unramified. Since $`I`$ is finite and all signs of $`W_m`$ are $`+1`$, standardness of the all-positive signed space applies and shows that $`W_m`$ is standard.

3. The gap hypothesis gives a [cusp kernel of order](grh_is_cusp_kernel_param_w.md) $`r^8`$. By [the count of chosen places above each prime](grh_card_chosen_place.md), each of the two primes $`g_0,g_1`$ has finitely many chosen places, so the indexed family of chosen places is finite. The principal subgroup $`K`$, defined by identity reduction at these places inside the integral unitary subgroup, is therefore [open](grh_is_open_level_of.md) in the finite adelic unitary group. Its character is trivial because it is the constant-one character composed with reduction to the trivial subgroup, so the space of principal forms coincides with the space of forms of type $`e`$ fixed by $`K`$. Since $`I`$ is finite, the [fixed-level finite-dimensionality theorem](grh_finite_level_space.md) for this kernel and open subgroup applies to $`V`$ and shows that the space of principal forms on $`V`$ is finite-dimensional over $`\mathbb C`$.

## Formalization

[Pinned Lean source, line 97](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L97-L97)

```lean
instance isStd_spaceY : (D.spaceY D.m).IsStd := by grind [spaceY]
```

[Pinned Lean source, line 134](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L134-L134)

```lean
instance : (D.spaceW D.m).IsStd := isStd_signedSpace (funext (by simp [signsW, ← r_add]))
```

[Pinned Lean source, lines 157–158](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L157-L158)

```lean
instance {V} : Module.Finite ℂ (@D.principalForms _ s V) :=
  V.finite_levelSpace D.isCuspKernel_paramW ⟨_, isOpen_levelOf⟩
```
