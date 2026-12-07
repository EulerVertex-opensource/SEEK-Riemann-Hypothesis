---
type: definition
title: "Comparison map from tables to algebraic forms at auxiliary level"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_tables, grh_aux_pair, grh_form_v, grh_splitting_v, grh_row_fixing_level, grh_stack_over_gen_scalar, grh_std_class_sum, grh_product_form, grh_glue_lattice, grh_line_scale, grh_line_multiplier, grh_g_prod, grh_loss, grh_small_classes]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "comparisonForm"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "70-75"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), $`D`$ an [admissible datum](grh_data_2.md) over $`P`$, $`j`$ in the [lift index set](grh_lift_index.md) and $`\vartheta`$ a [twist](grh_data_twist.md) of $`D`$. Let $`T_j`$ be the [space of tables](grh_tables.md), indexed by $`\mathcal M_j\times\mathcal C`$ (member choices and [small classes](grh_small_classes.md), with representatives $`g_c\in G_f(S)`$), and $`\mathcal F_V(O_{\vartheta,j})`$ the space of [algebraic forms at auxiliary level](grh_form_v.md) of the [auxiliary pair](grh_aux_pair.md) $`O_{\vartheta,j}`$. Let $`V_\vartheta=V_{\vartheta,j}`$ be the [divided splitting](grh_splitting_v.md) of $`D`$ at $`(\vartheta,j)`$, with blocks $`B_j`$ and $`S`$ and fixed embedding $`f`$, and write:

- for $`i=(i_1,i_2)\in\mathcal M_j`$, $`\widehat{i_1}`$ for the [stack](grh_stack_over_gen_scalar.md) of $`i_1`$ over the generator scalar in $`V_\vartheta`$, and $`K_{\vartheta,i}=K(O_{\vartheta,j},\widehat{i_1},f)\le G_f(B_j)`$ for the [row-fixing level](grh_row_fixing_level.md) (for the level places of $`O_{\vartheta,j}`$, so with respect to the ideal $`M^2\mathfrak q_\vartheta`$);
- $`L_{\vartheta,i}`$ for the [chosen glued lattice](grh_glue_lattice.md) of $`i`$;
- $`\beta_1`$ for the [line scale](grh_line_scale.md) of $`j`$ and $`y_{\vartheta,i}(h)=y_{\vartheta,j,i}(h)`$ for the [line multipliers](grh_line_multiplier.md) of the tame character of $`\vartheta`$;
- $`g=g_0g_1`$ for the [product of the two primes](grh_g_prod.md) of $`D`$ and $`\ell(V_\vartheta)`$ for the [loss exponent](grh_loss.md) of $`V_\vartheta`$;
- $`\Pi^{V_\vartheta,L}_{(h_1,h_2),y}`$ for the [product form](grh_product_form.md).

The comparison map at $`\vartheta`$ is the complex-linear map $`g_\vartheta:T_j\to\mathcal F_V(O_{\vartheta,j})`$,
```math
g_\vartheta\zeta=g^{\,\ell(V_\vartheta)}\sum_{(i,c)\in\mathcal M_j\times\mathcal C}\ \sum_{d\in\Gamma_{I_{B_j},f}\backslash G_f(B_j)/K_{\vartheta,i}}\frac{1}{\#\Gamma_d}\,
\Pi^{V_\vartheta,L_{\vartheta,i}}_{(h_d,\,g_c),\ \overline{\beta_1y_{\vartheta,i}(h_d)}}\bigl(\zeta_{(i,c)}\bigr),
```
where the inner sum is the [standard class sum](grh_std_class_sum.md) at level $`K_{\vartheta,i}`$ ($`h_d`$ the representative of $`d`$, $`\Gamma_d=\Gamma_{I_{B_j},f}\cap h_dK_{\vartheta,i}h_d^{-1}`$) and the bar is coordinatewise complex conjugation. At this row-fixing level $`K_{\vartheta,i}`$, every stabilizer $`\Gamma_d`$ is trivial, so all weights equal $`1`$. Additivity and homogeneity of $`g_\vartheta`$ follow from the linearity of each product form in its last argument.

## Formalization

```lean
@[simps -isSimp] def comparisonForm : Tables j →ₗ[ℂ] (D.auxPair ϑ j).FormV where
  toFun ζ := (D.gProd ^ (splittingV j ϑ).loss : ℂ) • ∑ b, stdClassSum (rowFixingLevel _ ((splittingV
    j ϑ).stackOverGenScalar b.1.1) (splittingV j ϑ).fixedEmb) fun h ↦ (splittingV j ϑ).productForm
    (glueLattice j ϑ b.1) (h, b.2.out) (star ((lineScale j).1 • lineMultiplier ϑ j b.1 h)) (ζ b)
  map_add' := by simp [↓classAut_rowFixingLevel_eq_bot]
  map_smul' a := by simp [↓classAut_rowFixingLevel_eq_bot, smul_comm a, ← smul_sum]
```
