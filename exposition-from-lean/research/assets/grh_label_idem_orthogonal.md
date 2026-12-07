---
type: lemma
title: "Orthogonality of the label idempotents of $\\mathrm{GL}_n(k)$ over a finite field $k$"
status: draft
source:
  kind: note
depends_on: [grh_rank_inner_label_char, lib_teichmuller_multiplicative, grh_green_tau_eq, grh_exists_lift_brauer_lift, grh_gap_rank_part_mul_mu_mul_const_one, grh_lift_mul_2, grh_label_char_degree_bounds, grh_irreducible_criteria_of_is_class_function]
uses_definitions: [grh_label_idem, grh_label_char, grh_faithful_char, grh_is_label, grh_formalization_conventions, grh_theta_char_2, grh_is_irr_char_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "labelIdem_orthogonal"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "66-73"
---

## Statement

Let $`k`$ be a finite field and let $`n`$ be a finite index set. Then the family of [label idempotents](../definitions/grh_label_idem.md) $`(e_c)_{c \in k[X]}`$ in the complex group algebra $`\mathbb{C}[\mathrm{GL}_n(k)]`$ forms a family of orthogonal idempotents: for all $`c, d \in k[X]`$, $`e_c e_d = e_c`$ if $`c = d`$ and $`e_c e_d = 0`$ if $`c \ne d`$.

## Proof

We check $`e_c e_d = \delta_{c,d} e_c`$ at each group element $`x \in \mathrm{GL}_n(k)`$. If either $`c`$ or $`d`$ is not a [label of degree](../definitions/grh_is_label.md) $`|n|`$, then the corresponding $`e_c`$ or $`e_d`$ vanishes and both sides are $`0`$. Now suppose both are labels of degree $`r=|n|`$. Put $`G=\mathrm{GL}_n(k)`$ and $`K=\overline{k}`$. To see that the [chosen character](../definitions/grh_faithful_char.md) on $`K`$ is injective, let $`p=\mathrm{char} k`$ and take the [Teichmüller representatives](../library/serre_local_fields/assets/lib_teichmuller_multiplicative.md) in the $`p`$-typical Witt ring $`W(K)`$. The map $`u\mapsto[u]`$ is multiplicative and its zeroth coordinate is $`u`$. Each $`u`$ belongs to a finite subfield, so $`[u]`$ is zero or a root of unity and hence is integral over $`\mathbb Z`$. The integral closure of $`\mathbb Z`$ in the characteristic-zero domain $`W(K)`$ embeds in $`\mathbb C`$, since its fraction field is algebraic over $`\mathbb Q`$. Composing gives an injective multiplicative character on $`K`$, so the chosen character $`T`$ is injective by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

For $`a=c,d`$, write $`f_a`$ for the restriction of the [label character](../definitions/grh_label_char.md) $`\Xi_a`$ formed with $`T`$ to $`G`$. We first show that $`f_a`$ is an integral virtual character. Use the identity extension $`k/k`$. For each monic irreducible factor $`P`$ of $`a`$, put $`m=\deg P`$ and choose a root $`z\in K`$. Since $`P(0)\ne0`$, the [Green factor formula](grh_green_tau_eq.md) gives $`\tau_P=(-1)^m R_m((\beta_{\theta_z}\cdot\mu)*\mathbf 1)`$, where $`\theta_z`$ is the [multiplicative character attached](../definitions/grh_theta_char_2.md) to $`z`$ for $`Q=|k|^m`$. Here $`\beta_{\theta_z}`$ is its Brauer lift, $`\cdot\mu`$ denotes pointwise multiplication by the Hall Möbius function, $`*`$ is the Hall product, $`\mathbf 1`$ is the constant-one function and $`R_m`$ takes the rank-$`m`$ part. Since $`K`$ is algebraically closed, the [integral lift of the Brauer lift](grh_exists_lift_brauer_lift.md) exists for this character over $`k/k`$. Applying [compatibility with the signed rank part and Möbius twist](grh_gap_rank_part_mul_mu_mul_const_one.md) to that lift gives an integral lift for $`\tau_P`$. The empty product is the Hall unit, whose lift is witnessed by the trivial character in rank zero and the zero character in positive ranks. The [product rule for lifts](grh_lift_mul_2.md) now gives an integral lift for $`\Xi_a`$. Since $`\mathrm{Gal}(k/k)`$ is trivial, the rank-$`r`$ witness restricts on $`G`$ to $`f_a`$, proving the assertion.

Evaluation on similarity classes makes $`f_a`$ a class function. Its pairing with every character of $`G`$ is integral, since it is an integer combination of characters and the pairing of two characters is the dimension of the corresponding space of intertwining maps. Both labels have degree $`r`$ and $`T`$ is injective on $`K`$, so [orthogonality of label characters](../assets/grh_rank_inner_label_char.md) gives $`\langle f_a,f_a\rangle=1`$ and $`\langle f_d,f_c\rangle=\delta_{c,d}`$. The [degree bound at the identity](grh_label_char_degree_bounds.md) gives $`\mathrm{Re} f_a(1)\ge0`$ for the same label. Part 1 of the [irreducibility criterion](grh_irreducible_criteria_of_is_class_function.md) with $`I=f_a`$ therefore shows that $`f_a`$ is an irreducible character.

Apply the [irreducible-character convolution identity](../definitions/grh_is_irr_char_2.md) with $`f=f_d`$, $`h=f_c`$ and $`y=x^{-1}`$. In the group-algebra product, write $`x=(xt^{-1})t`$. Using $`\overline{f_c(xt^{-1})}=f_c(tx^{-1})`$, the coefficient of $`x`$ is
```math
\frac{f_c(1)}{|G|}
\left(\frac{f_d(1)}{|G|}\sum_{t\in G}\overline{f_d(t)}\,f_c(tx^{-1})\right)
=\frac{f_c(1)}{|G|}\langle f_d,f_c\rangle\,f_d(x^{-1}).
```
Since $`f_d(x^{-1})=\overline{f_d(x)}`$, this is the coefficient of $`x`$ in $`e_c`$ when $`c=d`$ and is zero otherwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L66-L73)

```lean
lemma labelIdem_orthogonal : OrthogonalIdempotents (labelIdem (k := k) n) :=
  .iff_mul_eq.2 fun c d ↦ by
  ext x
  have (h : IsLabel _ d) := (h.isIrrChar_labelChar (faithfulChar k)).2.2
    (labelChar (faithfulChar k) c).evalGL evalGL_conj x⁻¹
  simp only [labelIdem]; split_ifs <;> simp_all [Finsupp.sum_fintype, _root_.finMean,
    classInner_evalGL, rankInner_labelChar, eq_comm, mul_mul_mul_comm _ _ (_ / _), ← mul_sum,
    ← (IsLabel.isIrrChar_labelChar _ _).1.apply_inv] <;> grind
```
