---
type: lemma
title: "Injectivity and signs of the negative and positive padded row indices"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_scales, grh_has_log_bound_rules, grh_nat_le_of_has_log_bound]
uses_definitions: [grh_data_2, grh_lift_index, grh_pad_signs, grh_signs_w, grh_data_basis_vec, grh_basis_number, grh_row_index, grh_pad_index, grh_data_k, grh_formalization_conventions]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.negIndex_posRowIndex_spec"
  module: "New.Rows.NaturalFormNear"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/NaturalFormNear.lean"
  lines: "54-58"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) with lift count $`m`$, and let $`j`$ be a [lift index](../definitions/grh_lift_index.md) ($`1\le j\le m`$). Write $`I_n=\{a\in\mathbb N:a< n\}`$. Let $`k`$ be the [rank at stage zero](../definitions/grh_data_k.md) of $`D`$ and $`e_D`$ its [capped basis index map](../definitions/grh_data_basis_vec.md). Both maps take values in the disjoint union of the [row indices](../definitions/grh_row_index.md) and the [padding indices](../definitions/grh_pad_index.md), whose first and second blocks are $`I_j`$ and $`I_{2m+(m-j)}`$, respectively. For $`a\in I_m`$, the negative index map $`\iota^-_j`$ sends $`a`$ to label $`a`$ of the first padding block if $`a< j`$ and to the row $`e_D(k+a-1)`$ otherwise. For $`h\in\mathbb N`$ and $`a\in I_{2m}`$, the positive index map $`\iota^+_{j,h}`$ sends $`a`$ to the row $`e_D(h+a)`$ if $`h+a< k+j-1`$ and to label $`a`$ of the second padding block otherwise. Let $`\varepsilon_j`$ denote the [padded sign function](../definitions/grh_pad_signs.md) on this union.

1. The map $`\iota^-_j`$ is injective, and $`\iota^+_{j,h}`$ is injective for each $`h\in\mathbb N`$.
2. For every $`a\in I_m`$, $`\varepsilon_j(\iota^-_j(a))=-1`$.
3. For every $`h\in\mathbb N`$ and $`a\in I_{2m}`$, $`\varepsilon_j(\iota^+_{j,h}(a))=+1`$.

## Proof

Let $`r`$ be the row rank of $`D`$, let $`k=(r+1)-m`$ be its [rank at stage zero](../definitions/grh_data_k.md), and put $`\xi=\log x`$. Admissibility gives $`22\le s\le32\xi`$, since $`s=22(e+1)`$ for some $`e\in\mathbb N`$. By the [scale bounds, parts 4–5](grh_has_log_bound_scales.md), $`m`$ has upper exponent $`\xi/2+2`$ and $`r`$ has lower exponent $`5\xi`$. The [rules for one, addition and natural-number casts, parts 3, 6 and 13](grh_has_log_bound_rules.md), give $`r+1`$ lower exponent $`\max(5\xi,0)=5\xi`$. Since $`9\xi/2\ge 99/32>2`$, we have $`\xi/2+2<5\xi`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) therefore gives $`m\le r+1`$. By item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the subtraction defining $`k`$ has its ordinary value, so $`k+m=r+1`$. As $`j\le m`$, it follows that $`k+j-1\le r`$.

Write $`\beta`$ for the [basis numbering bijection](../definitions/grh_basis_number.md). The [capped basis index map](../definitions/grh_data_basis_vec.md) sends $`t\in\mathbb N`$ to $`\beta^{-1}(\min\{t,r-1\})`$. On the row summand, the [signs](../definitions/grh_signs_w.md) of the [signed diagonal space](../definitions/grh_space_w.md) $`W_j`$ are $`-1`$ at basis numbers at least $`k+j-1`$ and $`+1`$ at smaller basis numbers.

- If $`a< j`$, then $`\iota^-_j(a)`$ is label $`a`$ of the negative padding block $`I_j`$, whose sign is $`-1`$. If $`a\ge j`$, its image in the row summand is $`\beta^{-1}(\min\{k+a-1,r-1\})`$. Since $`a< m`$ and $`k+m=r+1`$, we have $`k+a-1< r`$, so the cap leaves the label $`k+a-1`$ unchanged. This label is at least $`k+j-1`$, so the sign is $`-1`$.
- For fixed $`h\in\mathbb N`$, if $`h+a< k+j-1`$, then $`\iota^+_{j,h}(a)`$ is $`\beta^{-1}(\min\{h+a,r-1\})`$ in the row summand. Since $`h+a< k+j-1\le r`$, the cap leaves the label $`h+a`$ unchanged and the sign is $`+1`$. If $`h+a\ge k+j-1`$, the image is label $`a`$ of the positive padding block $`I_{2m+(m-j)}`$, whose sign is $`+1`$.

In each padding branch, the label is $`a`$. The negative row label $`k+a-1`$ is strictly increasing in $`a`$ on $`a\ge j\ge1`$, and the positive row label $`h+a`$ is strictly increasing in $`a`$ for fixed $`h`$. Thus equal outputs within a branch force equal inputs, using $`\beta`$ to recover each row label. For each map, the row and padding branches lie in disjoint summands, so each map is injective.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/NaturalFormNear.lean#L54-L58)

```lean
lemma Data.negIndex_posRowIndex_spec {P} {D : Data P} (j : D.LiftIndex) :
  ((negIndex j).Injective ∧ ∀ h, (posRowIndex j h).Injective) ∧
  (∀ a, padSigns j (negIndex j a) = -1) ∧ ∀ h a, padSigns j (posRowIndex j h a) = 1 := by
  refine ⟨⟨?_, fun _ ↦ ?_⟩, ?_, ?_⟩ <;> intro <;> intros <;>
    simp_all [negIndex, posRowIndex, basisVec] <;> split_ifs at * <;> simp_all [signsW] <;> grind
```
