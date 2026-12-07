---
type: lemma
title: "Invariance of an unfolding stage under updates at or after that stage"
status: draft
source:
  kind: note
depends_on: [grh_filling_fits]
uses_definitions: [grh_unfold_stage, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_column, grh_space_y, grh_signs_y, grh_column_coords, grh_rat_bessel, grh_grading_y, grh_unfold_step, grh_rank_twist, grh_chain_char, grh_datum_y]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.unfoldStage_update"
  module: "New.Seesaw.UnfoldingStages"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/UnfoldingStages.lean"
  lines: "26-27"
  statement_hash: "ecf513ac10d5"
  proof_hash: "9b02cf723ced"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$, and let $`\phi`$ be a column form in the [space of level-invariant columns](../definitions/grh_column.md) $`\mathcal C_D`$. Let $`E`$ be the CM field of $`D`$, let $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$ with $`m`$ the number of theta lifts, let $`I_j`$ be the basis index set of the [chosen space](../definitions/grh_space_y.md) $`Y_j`$ with its chosen adelic frame, and let $`\epsilon_{Y_j}`$ be its [sign vector](../definitions/grh_signs_y.md). Put $`G_{\infty,j}=G_\infty(E,\epsilon_{Y_j})`$ and $`G_{f,j}=G_f(E,I_j)`$. These are, respectively, the product over the infinite places of $`E`$ of the complex unitary groups of $`\mathrm{diag}(\epsilon_{Y_j})`$ and the group of invertible $`I_j`$-indexed matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$.

Let $`(\xi_j)_{j\in\mathbb N}`$ and $`(y_j)_{j\in\mathbb N}`$ be families with $`\xi_j\in G_{\infty,j}`$ and $`y_j\in G_{f,j}`$. Choose $`l\in\mathbb N`$, $`s\in G_{\infty,l}`$, and $`t\in G_{f,l}`$. Write $`\xi[l\mapsto s]`$ and $`y[l\mapsto t]`$ for the families obtained by replacing the entries at index $`l`$. For a grading $`B`$ at stage $`k`$, write $`F^{\mathrm{unf}}_{k,B}[\xi,y]`$ for the [unfolded function](../definitions/grh_unfold_stage.md) formed with $`\vartheta,\phi`$ and the families $`\xi,y`$. For every $`k\in\mathbb N`$ with $`k\le 2\varrho+2`$ and $`k\le l`$, the stage-$`k`$ unfolded functions satisfy

```math
F^{\mathrm{unf}}_{k,B}\bigl[\xi[l\mapsto s],y[l\mapsto t]\bigr]=F^{\mathrm{unf}}_{k,B}[\xi,y],
```

where $`D`$, $`\vartheta`$, and $`\phi`$ are fixed on both sides. This is equality of the full families: for every finite index set $`X`$, every string length $`q\in\mathbb N`$, and every grading $`B`$ of $`Y_k`$ with parameters $`(N,X,q)`$, with the chosen level prime $`N`$ viewed in $`E`$, the two sides give the same function $`G_{\infty,k}\times G_{f,k}\to\mathbb C`$.

## Proof

Write $`F_j`$ and $`F'_j`$ for the original and updated stage families. We prove their equality by induction on the stage, carrying both bounds at each stage. At stage $`0`$, the defining equation of the unfolded functions assigns to each grading $`B`$ the Poincaré series with coefficient vector $`\mathrm{coord}_D(\phi)`$ (the [Bessel coordinates](../definitions/grh_column_coords.md) of $`\phi`$) over the [rational Bessel subgroup](../definitions/grh_rat_bessel.md) $`B(E)`$, using the fixed [fitting data at stage zero](grh_filling_fits.md). Neither family of adelic points enters this formula, so $`F'_0(B)=F_0(B)`$ for every grading $`B`$.

Suppose the stage is $`j+1`$, so $`j+1\le 2\varrho+2`$ and $`j+1\le l`$. Then $`j\le 2\varrho+1`$, which supplies the bound for the [chosen grading](../definitions/grh_grading_y.md) $`\mathcal Y_j`$. Also $`j\le 2\varrho+2`$ and $`j\le l`$, so the induction hypothesis gives $`F'_j=F_j`$, in particular $`F'_j(\mathcal Y_j)=F_j(\mathcal Y_j)`$. Since $`j< l`$, the two updates leave the entries at $`j`$ unchanged.

Fix any target grading $`B`$ at stage $`j+1`$. By the successor equation in the definition of the unfolded functions, $`F_{j+1}(B)`$ is the [unfolded Bessel-period function](../definitions/grh_unfold_step.md) with source grading $`\mathcal Y_j`$, target grading $`B`$, character family obtained by applying the [rank twist](../definitions/grh_rank_twist.md) to the [chain character](../definitions/grh_chain_char.md) $`\mu_{j+1}^0\vartheta^{j+1}`$, and the [adelic datum](../definitions/grh_datum_y.md) $`\varphi^Y_{\vartheta,j}`$. Its remaining inputs are the function $`F_j(\mathcal Y_j)`$ and the point $`(\xi_j,y_j)`$. The updated stage uses the same gradings, character family, and datum, and its remaining inputs agree by the induction hypothesis and the update rule. Applying the same unfolding operation to equal inputs gives $`F'_{j+1}(B)=F_{j+1}(B)`$ as functions on the stage-$`j+1`$ adelic group. Since the finite index set, string length, and target grading were arbitrary, $`F'_{j+1}=F_{j+1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/UnfoldingStages.lean#L26-L27)

```lean
lemma unfoldStage_update {l} s t k hk (h : k ≤ l) : @unfoldStage _ D ϑ φ (update ξ l s) (update y l
  t) k hk = @unfoldStage _ D ϑ φ ξ y k hk := by induction k <;> simp (disch := lia) [unfoldStage, *]
```
