---
type: lemma
title: "Comparison forms are integral away from the twist conductor"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gauge_delta_form_le, grh_norm_schur_mul_vec_le, grh_highest_vector_cyclic, grh_ideal_untwisted_modulus_eq_span, grh_class_aut_eq_bot_of_le_chosen_level, grh_exists_reduction_k0_eq, lib_finite_class_number_definite_groups, grh_kf_le_local_level, grh_pi_g_bar_mul_star, grh_weyl_gauge_mul, grh_weyl_gauge_smul, grh_schur_mul_vec_weyl_eval_of_det_exp_zero, grh_ext_weyl_eval, grh_schur_square_part_mul_vec]
uses_definitions: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_tables, grh_small_classes, grh_comparison_form, grh_aux_pair, grh_weyl_gauge, grh_integral_forms, grh_product_form, grh_divided_splitting, grh_divided_lattice, grh_glue_lattice, grh_mixed_cartan, grh_loss, grh_line_scale, grh_row_fixing_level, grh_stack_over_gen_scalar, grh_splitting_v, grh_member_index, grh_data_n, grh_g_prod, grh_aux_level_char, grh_class_sum, grh_mixed_cartan_embedding, grh_padic_place]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "comparisonForm_mem_integralForms"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "116-126"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, $`j`$ in the [lift index set](../definitions/grh_lift_index.md) and $`\vartheta`$ a [twist](../definitions/grh_data_twist.md) with set of places $`Q_\vartheta`$ and level norm $`\mathrm N(Q_\vartheta)=\prod_{w\in Q_\vartheta}q_w`$. Let $`T_j`$ be the [space of tables](../definitions/grh_tables.md), indexed by $`\mathcal M_j\times\mathcal C`$ with $`\mathcal C`$ the [small classes](../definitions/grh_small_classes.md) (representatives $`g_c`$), let $`S`$ be the small index set and $`\kappa^-`$ the minus column counts of the untwisted [auxiliary pair](../definitions/grh_aux_pair.md) $`O_{1,j}`$, and let $`g_\vartheta`$ be the [comparison map](../definitions/grh_comparison_form.md).

Let $`\zeta\in T_j`$, let $`\ell`$ be a prime and $`\varphi:\mathbb C\to\mathbb C_\ell`$ an $`\ell`$-adic place (a ring homomorphism). Assume that $`\ell`$ is coprime to $`\mathrm N(Q_\vartheta)`$ and that for every $`a=(i,c)\in\mathcal M_j\times\mathcal C`$ the [Weyl gauge](../definitions/grh_weyl_gauge.md) of $`\overline{\zeta_a}`$ (complex conjugation coordinatewise) at the $`\ell`$-adic place $`\varphi\circ\overline{\quad}`$, with weight $`\kappa^-`$ on $`S`$, determinant exponent $`0`$ and group element $`g_c`$, is at most $`1`$. Then $`g_\vartheta\zeta`$ lies in the [integral forms](../definitions/grh_integral_forms.md) at $`\varphi`$.

## Proof

Write $`V=V_{\vartheta,j}`$ for the [divided splitting](../definitions/grh_splitting_v.md),
with big block $`B`$, small block $`S`$ and divided indices $`A\subset B`$.
Put $`g=g_0g_1`$ and $`b=\ell(V)`$, the [loss exponent](../definitions/grh_loss.md).
Let $`\mathfrak a`$ be the product of the chosen prime ideals and let
$`\varpi`$ be its integral idelic generator. Since
$`\mathfrak a=(\overline{\pi_G})`$ by
[the untwisted modulus formula](grh_ideal_untwisted_modulus_eq_span.md),
and $`\pi_G\overline{\pi_G}=g`$, the nonzero integer $`g`$ belongs to
$`\mathfrak a`$.

We first prove the precise denominator bound used below. If $`L`$ is
glued for a member matrix and $`h=(h_1,h_2)`$, then, for arbitrary
vectors $`y,\eta`$ of the plus and minus weights on the two blocks,
```math
\left\|\Pi(y,\eta)\right\|_{\varphi,\,
 \mathrm{diag}_{\varepsilon}(h_1,h_2)\gamma_L}
\le |\varphi(g)|_\ell^{-b}
\|y\|_{\varphi,h_1}\,
\|\bar\eta\|_{\varphi\circ\mathrm{conj},h_2}.             \qquad\text{(1)}
```
Here $`\Pi`$ is the Cartan product in the
[product-form definition](../definitions/grh_product_form.md). Its
output has the mixed weight and determinant exponent of the auxiliary
pair; both input determinant exponents are zero.

For completeness, the Cartan covariance needed for (1) follows from
the properties of the [integral mixed Cartan embedding](../definitions/grh_mixed_cartan.md).
Denote its matrix by $`M`$ and its integral left inverse by $`\Lambda`$.
For the two inclusion Schur matrices $`S_+,S_-`$ put
$`T(y,\eta)=(S_+y)\otimes(S_-\eta)`$, so $`\Pi=\Lambda T`$.
One has
```math
M\Pi(y,\eta)=T(y,\eta).                                 \qquad\text{(2)}
```
Work over a field $`K`$ of characteristic zero. Let $`n`$ be the full row set
and let $`\delta:B\sqcup S\to n`$ place $`B`$ in the initial positions of
the fixed enumeration of $`n`$, in its own order, and $`S`$ in the final
positions, in reverse order. Let $`Q`$ be the permutation matrix given by
$`Qe_{\delta(x)}=e_{\varepsilon(x)}`$ for each $`x\in B\sqcup S`$.
The [mixed Cartan top-vector identity](../definitions/grh_mixed_cartan_embedding.md)
puts the tensor of the forward and reversed full evaluations in the image
of $`M`$. Apply the intertwining identity to the same top vector with the
constant family $`Q`$. Since $`Q^{-\mathsf T}=Q`$, both evaluation arrays
undergo the same row permutation, and the determinant twist is a unit
since $`\det Q=\pm1`$.

Write $`v_B,v_S`$ for the evaluations at the identity arrays in the two
block enumerations. The first $`h`$ columns of the permuted forward array
are the first $`h`$ big-block coordinate vectors for $`h<|B|`$. The first
$`h`$ columns of the permuted reversed array are the first $`h`$ small-block
coordinate vectors for $`h<|S|`$, because $`\delta`$ placed $`S`$ in reverse
order. These are all the column heights used in the respective minors.
The block ranks fit in $`n`$ and the block inclusion determinant exponents
vanish by the column conditions of $`V`$. Thus the
[Schur action on Weyl evaluations](grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md)
identifies the transported tensor with $`T(v_B,v_S)`$.

Now act in the $`\varepsilon`$ coordinates by the block diagonal family
$`\mathrm{diag}(u,w^{-\mathsf T})`$, with $`u,w`$ arbitrary invertible
families on $`B,S`$. Its action on the plus block is $`u`$ and its inverse
transpose acts on the minus block by $`w`$. Intertwining therefore puts
$`T(S_{k^+}(u)v_B,S_{k^-}(w)v_S)`$ in the image of $`M`$.
For the [cyclicity of highest vectors](grh_highest_vector_cyclic.md)
needed here, apply the [Weyl evaluation criterion](grh_ext_weyl_eval.md)
in each variable. The field $`K`$ is infinite, and every evaluation with
invertible square parts is a Schur translate of the corresponding
identity evaluation by the [square-part identity](grh_schur_square_part_mul_vec.md).
Since $`M\Lambda`$ is the identity on the image of $`M`$, the bilinear maps
$`M\Lambda T`$ and $`T`$ agree on all such pairs and hence everywhere.
This proves (2). Intertwining and $`\Lambda M=1`$
now show that applying the mixed Weyl representation at a family
$`H`$ to $`\Pi(y,\eta)`$ equals $`\Lambda`$ applied to the tensor of the
Schur images under the $`B`$-columns of $`H`$ and the $`S`$-columns of
$`H^{-\mathsf T}`$. All entries of $`\Lambda`$ are integral, so its
operator norm in every nonarchimedean supremum norm is at most one.

Here is the column estimate, including why the smaller divided set
$`A`$ suffices in the plus block. Put
$`C=(\gamma_L^{-1})[\mathrm{id},\varepsilon\circ\mathrm{inl}]`$.
The [divided-lattice condition](../definitions/grh_divided_lattice.md)
says that $`\varpi C`$ is integral. The second
[gluing condition](../definitions/grh_glue_lattice.md) supplies
$`K\in\mathrm{GL}_B(\mathcal O_E/\mathfrak a^2)`$ such that
$`\varpi\widetilde G_L[\mathrm{id},\varepsilon\circ\mathrm{inl}]K`$
vanishes in the columns outside $`A`$. Lift $`K`$ to an integral finite
unitary matrix $`k`$ by [reduction lifting](grh_exists_reduction_k0_eq.md).
The lift can be chosen supported on the chosen places and their
conjugates. At a chosen place, the displayed vanishing says that
the corresponding columns of $`\varpi^2 Ck`$ belong to
$`\mathfrak a^2`$. Since $`\varpi^2`$ locally generates this ideal,
those columns of $`Ck`$ are integral. All other columns become
integral after multiplication by $`g`$, because $`\varpi Ck`$ is
integral and $`g/\varpi`$ is integral.

These assertions hold also away from the chosen places. Away from
the chosen places and their conjugates, $`\gamma_L`$ and $`k`$ are
the identity. At a conjugate chosen place $`\varpi`$ is a unit, so
the divided-lattice condition itself makes $`C`$ integral; $`k`$ and
its inverse are integral there. Consequently
```math
Ck\,\mathrm{diag}(g\text{ on }A,\,1\text{ off }A)
\quad\text{is entrywise integral at every finite place}. \qquad\text{(3)}
```
For the small block the same argument needs no gluing matrix:
```math
g\,(\gamma_L^{-1})[\mathrm{id},\varepsilon\circ\mathrm{inr}]
\quad\text{is entrywise integral}.                       \qquad\text{(4)}
```

Apply the finite-adele extensions defining the Weyl gauges to
(3). Their integral entries have norm at most one. The
[nonexpansion theorem for Schur matrices](grh_norm_schur_mul_vec_le.md)
therefore applies. The only cost comes from undoing the column
scaling. For a standard tableau at $`\tau`$, each scaled coordinate
can occur at most once in each tableau column, since every column
is alternating. Thus the exponent of $`g^{-1}`$ is at most
```math
|A|\sum_{0\le d<|B|}k^+_\tau(d).
```
The Schur matrix of a diagonal family is diagonal with these
tableau weights; this follows by substituting a diagonal matrix
in the basis products of minors. Summing over $`\tau`$ bounds the
plus factor by
```math
|\varphi(g)|_\ell^{-\sum_\tau |A|\sum_{d<|B|}k^+_\tau(d)}
\|y\|_{\varphi,h_1}.                                    \qquad\text{(5)}
```
The inserted integral matrix $`k`$ makes no further cost. Algebraically
$`C h_1^{-1}=Ck\,(h_1k)^{-1}`$; the gauge at $`h_1k`$ equals the gauge
at $`h_1`$, because both $`k`$ and $`k^{-1}`$ induce integral invertible
Schur matrices with zero determinant exponent. Apply the same
argument to (4), now scaling every small-block column. Its cost is
```math
|\varphi(g)|_\ell^{-\sum_\tau |S|\sum_{d<|S|}k^-_\tau(d)}
\|\bar\eta\|_{\varphi\circ\mathrm{conj},h_2}.             \qquad\text{(6)}
```
The conjugate embedding in (6) is essential: for a unitary finite
matrix $`x`$, $`x^{\mathsf T}=\overline{x^{-1}}`$.
Hence the contragredient matrix in the minus factor of the mixed
Cartan intertwining is exactly the inverse matrix used by the
gauge for $`\varphi\circ\mathrm{conj}`$, and
$`\varphi(\eta)=(\varphi\circ\mathrm{conj})(\bar\eta)`$.
Combining (2), (5), (6) and the norm bound for $`\Lambda`$ gives
(1), since the two exponents sum to $`b`$.

For a product form, its delta point is
$`x=\mathrm{diag}_\varepsilon(h_1,h_2)\gamma_L k_0`$
for an integral $`k_0\in K_0`$. Right multiplication by $`k_0`$ does
not change a Weyl gauge: the representation of $`k_0^{-1}`$ and
its inverse have integral Schur matrices and unit determinant
factors. The auxiliary level is compact open and lies in $`K_0`$.
Its [level character](../definitions/grh_aux_level_char.md) factors
through general linear groups over finite residue fields, so its
values are roots of unity and its kernel is open. The hypotheses
of the [delta-form gauge bound](grh_weyl_gauge_delta_form_le.md)
hold, using [finite definite class numbers and stabilizers](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md).
For every target point $`z`$ it follows from (1) that
```math
\left\|\Pi^{V,L}_{(h_1,h_2),y}(\eta)(z)\right\|_{\varphi,z}
\le |\varphi(g)|_\ell^{-b}
\|y\|_{\varphi,h_1}\,
\|\bar\eta\|_{\varphi\circ\mathrm{conj},h_2}.             \qquad\text{(7)}
```

Finally expand the [comparison map](../definitions/grh_comparison_form.md).
All its rational class-sum stabilizers are trivial. In fact, the
stacked row condition on the residue matrix $`U`$ of a row-fixing level element includes $`\varpi(U-1)=0\pmod{\mathfrak a^2}`$, so
$`U=1\pmod{\mathfrak a}`$ at each chosen place. The
row-fixing level is therefore below the chosen congruence level.
Its rank satisfies $`|B|=r_D+9m+1\le t=5r_D`$, where $`r_D`$ is the row rank of $`D`$, as in the
[splitting definition](../definitions/grh_splitting_v.md).
Also $`m\ge1`$ and $`n_m=k_D+m(t+1)\ge t+1`$, where $`k_D`$ is the [rank of the datum](../definitions/grh_data_k.md) $`D`$, so $`|B|\le2n_m`$.
[Triviality below chosen level](grh_class_aut_eq_bot_of_le_chosen_level.md)
now gives all stabilizer orders equal to one.

Each term of the comparison map thus has coefficient $`g^b`$ and
inputs
```math
y=\overline{\beta_1y_{\vartheta,j,i}(h_d)},\qquad
\eta=\zeta_{(i,c)},\qquad (h_1,h_2)=(h_d,g_c).
```
By the [line-scale specification](../definitions/grh_line_scale.md),
the first gauge in (7) is at most one, since $`\ell`$ is coprime to
the twist norm. The second is at most one by the table hypothesis.
Multiplication by $`g^b`$ cancels the cost
$`|\varphi(g)|_\ell^{-b}`$ exactly; this number is defined because
$`g\ne0`$ and the unital field homomorphism $`\varphi`$ is injective.
Hence every such term has gauge at most one at every $`z`$.
The class sets and member index sets are finite. The ultrametric
triangle inequality gives the same bound for their sum. This is
exactly membership in the [integral forms](../definitions/grh_integral_forms.md)
at $`\varphi`$, as claimed.

## Formalization

```lean
lemma comparisonForm_mem_integralForms ζ p [Fact p.Prime] (φ : PadicPlace p) (q : p.Coprime
  ϑ.levelNorm) (hζ : ∀ a, weylGauge (ι := ⟨φ.ιₚ.comp conj⟩) _ 0 a.2.out (star (ζ a)) ≤ 1) :
  comparisonForm j ϑ ζ ∈ LevelForm.integralForms φ
```
