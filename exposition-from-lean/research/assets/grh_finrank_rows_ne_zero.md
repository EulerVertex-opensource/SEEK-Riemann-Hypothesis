---
type: lemma
title: "The row space has positive finite dimension"
status: draft
source:
  kind: note
depends_on: [grh_ramified_columns_fill_rows, grh_lt_of_has_log_bound, lib_finite_class_number, grh_exists_bessel_system, grh_level_of_le_kf, grh_principal_level_le_column_level, grh_pi_g_bar_ne_zero, grh_pi_mul_star, grh_has_log_bound_rules, grh_is_compact_kf, grh_is_open_principal_level, grh_abs_main_height_add_remainder_le, grh_entire_l_ne_zero_of_prime_error_le, grh_exists_window_sub_mul_le, grh_is_polar_prime_error, grh_remainder_eq]
uses_definitions: [grh_data_rows, grh_column_coords, grh_parameters_2, grh_data_2, grh_space_y, grh_principal_rep, grh_column, grh_filling, grh_filling_classes, grh_bessel_coord, grh_pi_places, grh_poincare, grh_good_proj_translate, grh_is_spread, grh_column_level, lib_unitary_group_hermitian_adelic, grh_formalization_conventions, grh_data_n_2, grh_data_pi]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.finrank_rows_ne_zero"
  module: "New.Filling.FillingTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FillingTheorem.lean"
  lines: "45-47"
  statement_hash: "40f74e8d2b58"
  proof_hash: "cd3d48719ff0"
---

## Statement

For every parameter record $`P`$ and every admissible datum $`D`$ for $`P`$, let $`R_D`$ be the space of good forms on $`Y_0=Y^{(D)}(0)`$. This is the image of the idempotent $`{e^{\mathrm{good}}}_0`$ under the complex group-algebra action induced by the residue-group representation $`\rho_{D,Y_0}`$ on the principal-level forms on $`Y_0`$. Then

```math
\dim_{\mathbb C} R_D \ne 0.
```

Here $`\dim_{\mathbb C}`$ is the natural-valued dimension, set to zero in infinite dimension. Thus $`R_D`$ is finite-dimensional and nonzero.

## Proof

Fix $`P`$ and $`D`$ as in the statement. Let $`C=\mathcal C_D`$ and $`S=\mathrm{filling}(D)`$. The linear equivalence $`\mathrm{coord}_D`$ identifies $`C`$ with the complex Euclidean space indexed by $`\mathcal C_S\times I_{S,\mathrm{coord}}`$ ([Bessel coordinates of a centrally translated column](../definitions/grh_column_coords.md)). The double-coset set $`\mathcal C_S`$ contains the class of the identity ([Double coset space of the standard unitary lattice class set](../definitions/grh_filling_classes.md)).

By [Definition A.388](../definitions/grh_column_level.md), the stage-zero column level $`K_D^{\mathrm{col}}(0)`$ lies in the chosen congruence subgroup, which lies in $`K_f(E_D,X_0)`$ by [Lemma A.147](grh_level_of_le_kf.md) with the trivial subgroup of residue reductions. The column level contains the principal congruence subgroup of modulus $`\overline{\pi_G}\pi`$ by [The principal congruence subgroup is contained in the column level](grh_principal_level_le_column_level.md). This modulus is nonzero because $`\overline{\pi_G}\ne0`$ (Nonvanishing of the conjugate of $`\pi_G`$ [↗](grh_pi_g_bar_ne_zero.md)) and $`\pi\overline\pi=N_{\mathrm{lev}}`$ (see [`Data.π`](../definitions/grh_data_pi.md)), where $`N_{\mathrm{lev}}`$ is prime by [Definition A.305](../definitions/grh_data_n_2.md). The principal congruence subgroup is therefore open by [Openness of the principal congruence subgroup of the finite adelic unitary group](grh_is_open_principal_level.md), and its cosets show that the column level is open. The complement of the column level is a union of open cosets, so the column level is closed. The integral unitary subgroup $`K_f(E_D,X_0)`$ is compact (Compactness of the integral subgroup $`K_0`$ of the finite adelic unitary group. [↗](grh_is_compact_kf.md)). Thus its closed subgroup $`K_D^{\mathrm{col}}(0)`$ is compact. The class-number theorem [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19] applied to $`U(X_0)`$ over $`E_D^+`$ at this open compact level gives finiteness of $`\mathcal C_S`$.

The coordinate set $`I_{S,\mathrm{coord}}`$ is the product over the finitely many infinite places of $`E_D`$ of the finite nonempty coordinate sets of the chosen Bessel systems ([Bessel coordinate tuples at the infinite places](../definitions/grh_bessel_coord.md)). Hence it is finite and nonempty. A coordinate vector at any index of $`\mathcal C_S\times I_{S,\mathrm{coord}}`$ is nonzero. Thus $`C`$ is finite-dimensional and $`d=\dim_{\mathbb C}C>0`$.

Put $`b=b_D=\exp(\log b_D)`$. The construction of $`S`$ ([Filling data attached to admissible data](../definitions/grh_filling.md)) uses the prescribed Bessel systems of Theorem 8.29 of the paper at the infinite places with scale $`b`$, so $`b_S=b`$. The size conditions of the filling give $`b\ge1000`$. Put $`\beta=\log b`$, so $`\beta\ge\log 1000>1`$. By the [arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md), the exponential and power rules give lower exponents $`\beta`$ for $`b=e^\beta`$ and $`2\beta`$ for $`b^2`$. The reciprocal rule gives upper exponent $`-2\beta`$ for $`b^{-2}`$. The numeral rule gives upper exponent $`2`$ and lower exponent $`0`$ for $`2`$, since $`e^0\le2\le e^2`$. Applying the lower reciprocal rule to these two bounds gives lower exponent $`-2`$ for $`1/2`$. Since $`-2\beta<-2`$, [strict comparison from logarithmic bounds](grh_lt_of_has_log_bound.md) gives $`b^{-2}<\tfrac12`$.

For each $`x\in\mathsf G`$, let $`T_x\colon C\to R_D`$ be the composition of the ramifying operator over all of $`\mathcal P_\pi`$, the Poincaré map $`\mathcal P_D`$, and translation by $`x`$ followed by the good projection and multiplication by $`|\mathsf G|`$. [Lemma A.691](grh_ramified_columns_fill_rows.md) with complex unit $`1`$ gives the spread condition of [Definition A.482](../definitions/grh_is_spread.md) with error $`b^{-2}`$. Apply it to the whole target, regarded as the top subspace of $`R_D`$. Its dimension equals that of $`R_D`$, and its inverse image under every $`T_x`$ is $`C`$.

Suppose $`\dim_{\mathbb C}R_D=0`$. The real dimension ratio for the top subspace is then $`0/0=0`$ by the convention that real division by zero gives zero. For the index supplied by the spread condition, the inequality becomes

```math
d\le \left(\frac12+b^{-2}\right)d.
```

Here $`d`$ is viewed as a real number. Since $`d>0`$ and $`\frac12+b^{-2}<1`$, the right-hand side is strictly less than $`d`$, a contradiction.

*Results from the literature on which this result depends:* Finiteness of class numbers of linear algebraic groups [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19]; Unitary group of a Hermitian form over a CM field, its real and adelic points, and its integral subgroup [V. Platonov and A. Rapinchuk, *Algebraic Groups and Number Theory*, §2.3.3, (2.21), pp. 84–85; §5.1, pp. 248–250].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingTheorem.lean#L45-L47)

```lean
/-- For admissible data D, the space of rows has nonzero finite dimension over ℂ.

Translates of the columns fill the rows. -/
lemma Data.finrank_rows_ne_zero : finrank ℂ D.rows ≠ 0 := fun e ↦ (D.ramifiedColumns_fill_rows 1
  ⊤).rec fun _ ↦ by erw [finrank_top, e]; norm_num [finrank_pos_iff.2 D.columnCoords.nontrivial,
  ← lt_tsub_iff_left]; use D.lt_of_hasLogBound
```
