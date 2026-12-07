---
type: definition
title: "Recursive unfolding of the Bessel Poincaré series"
status: draft
depends_on: [grh_data_u3f1, grh_grading_2, grh_space_y, grh_data_n_2, grh_data_e, grh_grading_y, grh_g, grh_signs_y, grh_column_coords, grh_rank_twist, grh_chain_char, grh_datum_y, grh_data_tame_char, grh_column, grh_g_prod, grh_column_level, grh_filling, grh_lattice_scale, grh_filling_classes, grh_bessel_coord, grh_incl_h_fin, grh_index_equiv_y, grh_integrated, grh_upsilon_y, grh_const_term_at_t, grh_grade_of, grh_string_map, grh_bessel_measure, grh_parameters_2, grh_data_2, grh_bessel_group, grh_rat_bessel, grh_poincare, grh_basis_scale_gl, grh_lat_basis, grh_filling_h, grh_class_cutoff, grh_bessel_fn, grh_formalization_conventions, grh_frame_2, grh_shape_j1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.unfoldStage"
  module: "New.Seesaw.UnfoldingStages"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/UnfoldingStages.lean"
  lines: "21-24"
  statement_hash: "66491ee51183"
  proof_hash: "9de3e4ea29c6"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) and let $`D`$ be an [admissible datum](grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field attached](grh_data_e.md) to $`D`$, let $`Y_j`$ be the [chosen framed Hermitian space](grh_space_y.md), let $`I_j`$ be its basis index set, and let $`\epsilon_{Y_j}`$ be its [signs](grh_signs_y.md). Put $`G_j=G_\infty(E,\epsilon_{Y_j})\times G_f(E,I_j)`$. The archimedean factor is the product, over the infinite places of $`E`$, of the complex unitary groups for $`\mathrm{diag}(\epsilon_{Y_j})`$. The finite factor consists of the invertible $`I_j\times I_j`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$.

Fix a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$ and a column $`\phi\in\mathcal C_D`$ in the [space of level-invariant columns](grh_column.md). The tame-character data consist of a continuous circle-valued automorphic character of the norm-one ideles, a finite set $`Q`$ of finite places, and residue characters $`\psi_w`$. The character is trivial on rational norm-one points and has weight zero with tame part $`\psi`$, so on ideles with integral finite part its value is the product of the residue-character values. The residue characters are trivial outside $`Q`$, the set $`Q`$ is disjoint from its conjugate, and $`gN`$ is coprime to the product of the residue-field sizes at the places in $`Q`$, where $`g`$ is the [product of the two primes](grh_g_prod.md) of $`D`$ and $`N`$ its [chosen prime level](grh_data_n_2.md). The column $`\phi`$ is an algebraic form on the standard definite space $`X_0`$ of weight $`(\kappa,0)`$, with $`\kappa`$ the weight column multiplicities of $`D`$, fixed by the [column congruence subgroup](grh_column_level.md) $`K^{\mathrm{col}}_0`$. Also fix families $`\xi_j\in G_\infty(E,\epsilon_{Y_j})`$ and $`y_j\in G_f(E,I_j)`$ for every $`j\in\mathbb N`$, and write $`x_j=(\xi_j,y_j)`$.

Put $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$, the [truncated half-count of lifts](grh_data_u3f1.md), where $`m`$ is the number of theta lifts of $`D`$ and the quotient and truncation follow items 7 and 8 of the [total-function conventions](grh_formalization_conventions.md). Let $`N`$ also denote the image of the chosen level in $`E`$. For each $`k\in\mathbb N`$ with $`k\le 2\varrho+2`$, each finite set $`X`$, each $`s\in\mathbb N`$, and each [grading](grh_grading_2.md) $`A`$ of $`Y_k`$ with parameters $`N,X,s`$, we write $`F^{\mathrm{unf}}_{k,A}\colon G_k\to\mathbb C`$ for the function defined below. Such a grading consists of a bijection $`X\sqcup\{0,\ldots,s-1\}\simeq I_k`$ under which the Gram matrix is the identity on $`X`$, has zero mixed blocks, and has string entry $`1`$ at $`(a,b)`$ when $`a+b=s-1`$ and $`a\ne b`$, entry $`-N`$ when $`a+b=s-1`$ and $`a=b`$, and zero elsewhere on the string. It is also required that $`N\ne 0`$ and $`\overline N=N`$, and the grading supplies a constant $`c\in E`$ with $`c\ne 0`$ and $`\overline c=c`$. For $`s=0`$ the string is empty.

Write $`B(A)`$ for the [Bessel subgroup](grh_bessel_group.md) of the grading. For a supplied grading $`A`$ of $`Y_0`$, write $`\Delta_A=\Gamma_0\cap B(A)`$ for its [rational Bessel subgroup](grh_rat_bessel.md), where $`\Gamma_0`$ is the image of the rational unitary group in the adelic frame of $`Y_0`$. Let $`S`$ be the [filling data attached](grh_filling.md) to $`D`$, let $`H`$ be the [stage-zero filling fit](../assets/grh_filling_fits.md) for $`D`$, and let $`v=\mathrm{coord}_D(\phi)`$ be the [Bessel coordinates of the centrally translated column](grh_column_coords.md): the coordinate vector obtained using this fit by right-translating $`\phi`$ by the central scalar $`u_0`$, the [unitary lattice scale](grh_lattice_scale.md) at index $`0`$, evaluating at the class representatives, and changing to the Bessel coordinates. The fit uses the doubled row parameter of $`D`$, its column multiplicities, its chosen grading $`\mathcal Y_0`$, and the twist $`\eta=(u_0 I_{X_0})^{-1}`$. Stage zero uses the same column coordinates and cut seed as the [principal-level Poincaré series](grh_poincare.md), with its inner summation restricted to $`\Delta_A`$.

```math
F^{\mathrm{unf}}_{0,A}(g)=\sum_{a\in \mathcal C_S\times I_S} v_a\sum_{\gamma\in\Delta_A}^{\!\prime} W^{\mathrm{cut}}_a(\gamma g),\qquad g\in G_0,
```

where $`\mathcal C_S`$ is the [double coset space of classes](grh_filling_classes.md) and $`I_S`$ the set of [Bessel coordinate tuples](grh_bessel_coord.md) of $`S`$. Here the primed sum uses item 17 of the [total-function conventions](grh_formalization_conventions.md).

The frame changes in this seed are those of $`H`$. Write $`x^{(0)}`$ for the adelic point of $`Y_0`$, with components $`x^{(0)}_w`$ at the infinite places and $`x^{(0)}_f`$ at the finite adeles. At an infinite place $`w`$, let $`d_w`$ be the [diagonal matrix of normalized basis scales](grh_basis_scale_gl.md) of $`S`$, and let $`p`$ be the fixed [unitary sign frame](grh_frame_2.md) used to construct the local Bessel systems in the stage-zero fit. It satisfies

```math
p^*J_1p=\mathrm{diag}(\epsilon_{Y_0}),
```

where $`J_1`$ is the [normalized split Gram matrix](grh_shape_j1.md) with $`\varrho`$ hyperbolic pairs, the identity on $`X_0`$, and entry $`-1`$ on the middle line. The archimedean frame change is
```math
\mathrm{fr}_\infty(g_\infty)_w=d_w^{-1}x^{(0)}_w g_w p^{-1}.
```

Let $`B^{\mathrm{lat}}`$ be the [lattice basis matrix](grh_lat_basis.md) of $`S`$, and let $`t`$ be the image of $`\eta`$ under the [finite adelic inclusion](grh_incl_h_fin.md). The finite frame change is
```math
\mathrm{fr}_f(g_f)=t^{-1}(B^{\mathrm{lat}})^{-1}x^{(0)}_f g_f (x^{(0)}_f)^{-1}B^{\mathrm{lat}}t.
```

For $`a=(d,i)`$ and $`g=(g_\infty,g_f)`$, put $`z=\mathrm{fr}_\infty(g_\infty)`$ and let $`h_d`$ be the [finite adelic image of the chosen representative](grh_filling_h.md) of $`d`$. The seed $`W^{\mathrm{cut}}_a(g)`$ is the real value of the [class cutoff](grh_class_cutoff.md) $`\beta_d(z)`$, converted by item 18 of the [total-function conventions](grh_formalization_conventions.md), times the [full-side Bessel coordinate](grh_bessel_fn.md) $`W_{S,\mathrm{full}}(z)_i`$ if $`\mathrm{fr}_f^{-1}(h_d^{-1}t)g_f\in K^{\mathrm{std}}_S`$, and is zero otherwise. The subgroup $`K^{\mathrm{std}}_S`$ consists of the integral finite adelic unitary matrices in the standard orthonormal coordinates whose reductions are the identity at the chosen places of $`S`$ above the two level primes.

For $`k+1\le 2\varrho+2`$, let $`\mathcal Y_k`$ be the [chosen grading](grh_grading_y.md) of $`Y_k`$, with [index bijection](grh_index_equiv_y.md) $`\sigma_k`$ and string length $`2\varrho+1-k`$. Let $`\varphi^Y_{\vartheta,k}\in\mathcal S(\mathrm{Hom}(Y_k,Y_{k+1}))`$ be the [adelic datum for the lift](grh_datum_y.md) from $`Y_k`$ to $`Y_{k+1}`$, obtained by applying the [integrated Heisenberg representation](grh_integrated.md) $`I_V`$ of $`V=\mathrm{Hom}(Y_k,Y_{k+1})`$ to the Fock vector of the chosen joint harmonic and the [vacuum datum](grh_upsilon_y.md) $`\Upsilon^Y_{\vartheta,k}`$. For each finite index set $`L`$, use the [rank twist](grh_rank_twist.md) of the chain character

```math
\alpha_k(L)=\mu^0_{k+1}\vartheta^{k+1}\,\upsilon_{U(1)}^{\lfloor |L|/2\rfloor},
```

where $`\mu^0_{k+1}\vartheta^{k+1}`$ is the [chain character](grh_chain_char.md), $`\upsilon_{U(1)}`$ is the restriction of the splitting character to the norm-one ideles, and the exponent uses item 8 of the [total-function conventions](grh_formalization_conventions.md). For the supplied grading $`A`$ of $`Y_{k+1}`$ and every $`h\in G_{k+1}`$, set

```math
F^{\mathrm{unf}}_{k+1,A}(h)=\int_{B(\mathcal Y_k)} F^{\mathrm{unf}}_{k,\mathcal Y_k}(r x_k)\,C^{\mathsf T}_{\mathcal Y_k,A}(r x_k,h)\,d\mu_{\mathcal Y_k}(r).
```

Here $`C^{\mathsf T}_{\mathcal Y_k,A}(g,h)`$ is the [constant term at the string map of the twisted Weil translate](grh_const_term_at_t.md) for the source grading $`\mathcal Y_k`$, the target grading $`A`$, the characters $`\alpha_k`$, and the datum $`\varphi^Y_{\vartheta,k}`$. It applies the source grading's constant-term operator with the target [grade function](grh_grade_of.md) $`\mathrm{gr}_A`$ to the twisted Weil translate of $`\varphi^Y_{\vartheta,k}`$ by $`(g,h)`$, at the [string map](grh_string_map.md) $`\mathsf T_{\mathcal Y_k,A}`$. The measure $`\mu_{\mathcal Y_k}`$ is the [cutoff-weighted Haar measure on the Bessel subgroup](grh_bessel_measure.md), the Haar measure on $`B(\mathcal Y_k)`$ multiplied by the chosen cutoff for the quotient by its rational points. The integral uses the Bochner convention in item 16 of the [total-function conventions](grh_formalization_conventions.md). The predecessor bound $`k\le 2\varrho+1`$ makes the chosen source grading available even at the last successor stage.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/UnfoldingStages.lean#L21-L24)

```lean
/-- The function P_k on U(Y_k)(𝔸): P₀ = 𝖶_φ is the Poincaré series of φ over the rational points
of the Bessel subgroup, and P_{k+1} comes from P_k by the unfolding step
`Grading.unfoldStep` at the point (ξ_k, y_k). -/
noncomputable def unfoldStage : ∀ k ≤ 2 * D.ϱ + 2, ∀ {X s} [Fintype X], Grading (D.spaceY k) D.N X s
  → _root_.G D.E (D.signsY k) → ℂ | 0, _ => (D.filling_fits.poincare
  (D.columnCoords φ) ·.ratBessel) | k + 1, l => ((D.gradingY k).unfoldStep · (rankTwist
  (D.chainChar ϑ (k + 1))) (datumY ϑ k) (unfoldStage k (by lia) (D.gradingY k)) (ξ k, y k))
```
