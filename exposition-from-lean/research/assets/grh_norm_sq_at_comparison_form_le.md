---
type: lemma
title: "Untwisted comparison forms are short under every automorphism"
status: draft
source:
  kind: note
depends_on: [grh_highest_vector_cyclic, grh_weyl_norm_sq_delta_form_le, grh_card_std_classes_le_exp_mul_log, grh_hook_number_le, grh_card_class_aut_dvd_chosen_group_order, grh_card_infinite_place_e, grh_ideal_untwisted_modulus_eq_span, lib_finite_class_number_definite_groups, grh_rank_bounds_card_big_index, grh_class_sum_le_card_mul_sq, grh_le_of_has_log_bound, grh_norm_mul_g_prod_pow_mem_modulus, grh_pi_g_bar_mul_star, grh_principal_level_le_level_of, grh_principal_level_le_level_of_subgroup, grh_sqrt_weyl_norm_sq_sum_le, grh_twist_one_spec]
uses_definitions: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_tables, grh_comparison_form, grh_aux_pair, grh_hook_number, grh_norm_sq_at, grh_weyl_norm_sq, grh_data_b0, grh_product_form, grh_mixed_cartan, grh_divided_splitting, grh_splitting_v, grh_member_index, grh_small_classes, grh_line_scale, grh_loss, grh_row_parameter, grh_data_h, grh_data_h2, grh_data_b1, grh_data_b2, grh_data_a, grh_data_k, grh_data_t, grh_round_up, grh_g_prod, grh_data_f, grh_data_n, grh_chosen_group_order, grh_parameters_c, grh_parameters_n1, grh_data_w, grh_aux_level_char, grh_principal_level, grh_class_sum, grh_data_b, grh_pi_g_bar, grh_reduced_half_gap]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "normSqAt_comparisonForm_le"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "131-163"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with row rank $`r`$ and [congruence budget](../definitions/grh_data_b0.md) $`B_0`$, and $`j`$ in the [lift index set](../definitions/grh_lift_index.md). Let $`T_j`$ be the [space of tables](../definitions/grh_tables.md), indexed by $`\mathcal M_j\times\mathcal C`$, let $`S`$ be the small index set, $`\kappa^-`$ the minus column counts of the untwisted [auxiliary pair](../definitions/grh_aux_pair.md) $`O_{1,j}`$, and $`h`$ the [hook number](../definitions/grh_hook_number.md) of $`\kappa^-`$ in the rank $`|S|`$ at every infinite place. Let $`g_1`$ be the [comparison map](../definitions/grh_comparison_form.md) at the trivial [twist](../definitions/grh_data_twist.md) $`1`$.

Then for every table $`\zeta\in T_j`$ and every field automorphism $`\sigma`$ of $`\mathbb C`$,
```math
h\,\|g_1\zeta\|^2_\sigma\le\exp(2rB_0)\sum_{a\in\mathcal M_j\times\mathcal C}\|\sigma\circ\zeta_a\|^2_{G},
```
where $`\|\cdot\|^2_\sigma`$ is the [squared norm](../definitions/grh_norm_sq_at.md) at $`\sigma`$ and $`\|\sigma\circ\zeta_a\|^2_G`$ is the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) of $`\zeta_a`$ with $`\sigma`$ applied coordinatewise.

## Proof

We use $`r`$ for the row rank, $`m`$ for the number of lifts, $`a`$ for the
rounded weight scale, $`g=p_0p_1`$ for the product of the chosen primes $`p_0,p_1`$,
and $`f`$ for the number of infinite places. Write $`V=V_{1,j}`$ for the
untwisted divided splitting, $`B`$ for its big block, $`S`$ for its small
block, and $`b=\ell(V)`$ for its loss exponent. Put
```math
T=rB_0=\frac{rfa(\log b_{\mathrm{sc}})^3}{mk},\qquad
U=\#\mathcal G_{rt},\qquad
I=\mathcal M_j\times\mathcal C.
```
The notation $`b_{\mathrm{sc}}`$ in this proof denotes the scale whose
stored logarithm is $`\log b`$ in the data; it is distinct from the
loss exponent $`b`$. Let $`H`$ be the hook number in the statement and
put $`Q(v)=\|v\|_G^2`$ for any of the relevant squared Weyl norms.

First record the exact Cartan norm identity
```math
Q\bigl(\sigma\circ\Pi(y,\eta)\bigr)
=Q(\sigma\circ y)Q(\sigma\circ\eta),                    \qquad\text{(1)}
```
where $`\Pi`$ is the Cartan product in the
[product-form definition](../definitions/grh_product_form.md).
Here is a proof that also deals with the chosen, potentially
noncanonical integral left inverse. Let $`M`$ be the
[mixed Cartan embedding](../definitions/grh_mixed_cartan.md),
$`\Lambda`$ its integral left inverse, and
$`Z=(S_+y)\otimes(S_-\eta)`$ the tensor of the two inclusion Schur
images, so $`\Pi=\Lambda Z`$. One has $`M\Lambda Z=Z`$.
Indeed the top-vector identity for $`M`$ puts the tensor of the
initial plus and reversed final minus highest vectors in its
image. A permutation matrix transports the fixed enumeration to
the block enumeration. Intertwining with block matrices
$`(u,v^{-\mathsf T})`$ puts the independent translates of those
vectors in the image. The
[highest-vector cyclicity theorem](grh_highest_vector_cyclic.md)
shows that these translates span both input spaces; hence their
tensors span all $`Z`$. This proves the asserted image identity.
It is an integer bilinear identity, so commutes with $`\sigma`$.
Now use
```math
M^{\mathsf T}(G_+\otimes G_-)M=G_{\mathrm{mix}}.
```
The two inclusion Schur maps preserve the input Gram forms: in
the minor-product Weyl kernel, setting all coordinates outside
the included block to zero gives exactly the smaller-block Weyl
kernel. Comparing its basis coefficients gives
$`S_\pm^{\mathsf T}G_{\mathrm{full},\pm}S_\pm=G_{\mathrm{block},\pm}`$.
The columns-below conditions remove every inclusion determinant
factor. Taking the Gram self-pairing of $`M\Pi=Z`$ now proves (1).

Let
```math
C=\exp\bigl(x^{29}(1+2\log g)\bigr).
```
Every class set used below has at most $`C`$ elements. To check this,
the chosen modulus ideal is $`(\overline{\pi_G})`$ by
[the untwisted modulus formula](grh_ideal_untwisted_modulus_eq_span.md),
and $`g=\pi_G\overline{\pi_G}`$ belongs to that ideal. Therefore
the principal level at $`g^2`$ is contained in the principal level
at $`\overline{\pi_G}^{\,2}`$, and also in each row-fixing or auxiliary
level occurring in the comparison map. For a row-fixing level,
reducing the identity modulo the square modulus satisfies all
its row conditions. For the untwisted auxiliary level it also
satisfies the required chosen-vector condition. The small and
flat class levels are themselves the indicated principal levels.
All ranks here are at most $`6r\le2n_m`$: the big rank is
$`r+9m+1\le5r`$, the target rank is $`6r`$, the small and flat ranks
are no larger than the target rank, and $`m\ge2`$ gives
$`2n_m\ge2m(5r+1)\ge6r`$.
The [principal-level class bound](grh_card_std_classes_le_exp_mul_log.md)
with integer $`g^2`$ gives the claim. These are genuinely finite
class sets and have finite stabilizers by
[definite class-number finiteness](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md).

For any target point, the [delta-form squared-norm bound](grh_weyl_norm_sq_delta_form_le.md)
and [stabilizer-order divisibility](grh_card_class_aut_dvd_chosen_group_order.md)
bound the squared norm of a product-form summand by
```math
U^2Q(\sigma\circ y)Q(\sigma\circ\zeta_i).
```
Its level is contained in the standard integral level, its rank
is at most $`2n_m`$, and its character factors through finite
residue groups. Thus its character has finite order and an open
kernel, as required. The [line-scale specification](../definitions/grh_line_scale.md)
at the trivial twist gives $`Q(\sigma\circ y)\le e^T`$, uniformly
in the member and the big-block point.

Expand the comparison map and take square roots of the positive
Gram norms. The rational class-sum weights are at most one,
since every stabilizer is a nonempty finite group. The triangle
inequality followed by Cauchy--Schwarz gives, pointwise,
```math
\sqrt{Q\bigl(\sigma\circ(g_1\zeta)(z)\bigr)}
\le g^b C U e^{T/2}\sum_{i\in I}\sqrt{Q(\sigma\circ\zeta_i)}
\le g^b C U e^{T/2}\sqrt{|I|}
       \sqrt{\sum_{i\in I}Q(\sigma\circ\zeta_i)}.
```
The [class-sum definition of the squared form norm](../definitions/grh_norm_sq_at.md),
and the target class bound, therefore imply
```math
H\|g_1\zeta\|_\sigma^2
\le H g^{2b}C^3U^2|I|\,e^T
       \sum_{i\in I}Q(\sigma\circ\zeta_i).               \qquad\text{(2)}
```
Empty index sets satisfy this inequality as well, since then the
comparison map and its sum are zero. It remains to prove that
the scalar preceding $`e^T`$ in (2) is at most $`e^T`$.

We display all counts and size estimates for that assertion.
Put
```math
X=\log x,\qquad L=\log b_{\mathrm{sc}},\qquad Y=\log x_1,
\qquad h_2=r^8,\quad h_0=2r^8.
```
From the natural generator witness in the parameter constant,
$`c(P)\ge N_0\ge18480`$. The admissible scales give
```math
X\ge10^{14}c(P)\ge100,\quad
L\ge10^{12}X,\quad \log L\le X/100,\quad
20L\le\log g\le22L.
```
The power and interval conditions on $`m,r`$ imply
$`m\ge2`$, $`m^2\le4x`$, $`m\le e^X`$, and
$`e^{5X}\le r\le3e^{5X}\le e^{6X}`$.
In particular $`m\le r/2`$, so
$`r/2\le k=r+1-m\le r`$. These assertions follow directly by
comparing $`2e^{X/2}`$ with $`e^{5X}/2`$, valid for $`X\ge100`$.
Since $`a`$ is the round-up of $`xb_{\mathrm{sc}}`$,
```math
a\ge e^{X+L},\qquad
T\ge faL^3/m\ge e^L.                                  \qquad\text{(3)}
```

The following bounds will suffice:
```math
N_1\le e^{65X},\quad f\le N_1,\quad
\log g\le e^X,\quad \log C\le e^{31X}.                 \qquad\text{(4)}
```
Indeed $`s\le32X`$, and
$`N_1=N_0 3^{\lfloor\log_3s\rfloor+5}2^s`$
gives
$`\log N_1\le c(P)+7+2s\le65X`$; here
$`3^{\lfloor\log_3s\rfloor+5}\le729(s+1)`$,
$`\log(s+1)\le s`$, and $`c(P)\le X/10^{14}`$.
The [infinite-place count](grh_card_infinite_place_e.md)
gives $`f=t_s\varphi(N_0)\le t_sN_0=N_1`$.
Finally $`22L\le22e^{X/100}\le e^X`$, and
$`x^{29}(1+2\log g)\le3e^{30X}\le e^{31X}`$.

We need one careful bound on the large plus-column contribution
to the loss. The [row-parameter formula](../definitions/grh_row_parameter.md)
is decreasing. Adjacent drops are $`1`$ or $`h_0`$, except for the
single junction between its two branches. For a real cutoff $`v`$,
```math
[A_{d-1}-\max(A_d,v)-1]_+
\le[A_{d-1}-v]_+-[A_d-v]_+.
```
For the plus columns use $`v=\lfloor t/2\rfloor-w_j`$ and
telescope, noting that the height-zero term is zero. Because
$`1\le j\le m`$, $`b_2\le b_1`$ and $`A_0\le r`$, this yields
```math
\sum_{d<|B|}k^+_\tau(d)\le b_1+mh_0+h_2+r.
```
For the minus columns the ordinary drops bound each multiplicity
by $`h_0`$. At the exceptional junction $`u=k-1`$, the lower row
parameter is $`-b_\tau-h_0`$, where $`b_\tau`$ is $`b_1`$ at thick places and $`b_2`$ otherwise. The cutoff
$`-w_j-\lfloor t/2\rfloor`$ is smaller, since $`j\ge1`$;
there the positive part is zero. Truncated indices beyond $`r`$
give no additional drop. Thus $`k^-_\tau(d)\le h_0`$ for all
heights. Since $`b_1\le a/x+N_1`$, the
[loss definition](../definitions/grh_loss.md) gives
```math
b\le\frac{3mfa}{x}+b_*,\qquad
b_*=3mf(N_1+mh_0+h_2+r)+36fr^2h_0.                    \qquad\text{(5)}
```
Here the divided set has size $`3m`$, and the small rank is at
most $`6r`$.

Let $`\mathfrak a`$ be the chosen modulus ideal. Since $`g`$ belongs
to it, the quotients of the free abelian group $`\mathcal O_E`$
give $`|\mathcal O_E/\mathfrak a|\le g^{2f}`$ and
$`|\mathcal O_E/\mathfrak a^2|\le g^{4f}`$. The residue fields at
the distinct chosen primes multiply to the first quotient.
The number of $`d`$ by $`d`$ invertible matrices over a $`q`$-element
field is at most $`q^{d^2}`$. Consequently
```math
\log U\le 2f(rt)^2\log g=50fr^4\log g.                 \qquad\text{(6)}
```
The [member-choice definition](../definitions/grh_member_index.md)
consists of a matrix with $`3m|B|`$ entries modulo $`\mathfrak a^2`$,
one flat class, and a function with at most $`2mfr^8`$ inputs and
at most $`6r`$ choices per input. Multiplying by the small-class
count therefore gives
```math
\log|I|\le72fmr\log g+2\log C+2mfr^8\log(6r).          \qquad\text{(7)}
```
If $`I`$ is empty we have already finished; otherwise this
logarithm is defined.

The minus weight has at most
$`L_0=72fr^{10}`$ boxes: there are $`f`$ places, at most $`6r`$
heights and at most $`6r`$ rows, with every multiplicity at most
$`2r^8`$. The [hook-number bound](grh_hook_number_le.md)
gives $`H\le (L_0^{L_0})^3`$.
We have $`L_0\ge1`$. The hook is positive, since its defining
highest polynomial is a nonzero product of minors with integral
coefficients and its factorial self-pairing is positive.

For transparency, all the smaller costs can now be bounded by
fixed exponentials in $`X`$. Using (4), $`m\le e^X`$,
$`r\le e^{6X}`$ and $`h_0\le e^{49X}`$ gives
```math
\begin{gathered}
b_*\le e^{134X},\qquad
2b_*\log g\le e^{136X},\qquad
\log U\le e^{91X},\\
\log|I|\le e^{118X},\qquad
L_0\le e^{126X},\qquad
\log H\le3L_0\log L_0\le e^{130X}.
\end{gathered}
```
For example the bracket $`N_1+mh_0+h_2+r`$ is at most
$`4e^{65X}\le e^{66X}`$, giving the first estimate; the other
term of $`b_*`$ is at most $`36e^{126X}\le e^{127X}`$.
In (7), its three summands are respectively at most
$`e^{74X},e^{32X},e^{116X}`$, whose sum is at most
$`e^{118X}`$. Every displayed absorption uses only $`X\ge100`$.
It follows that
```math
\log H+2b_*\log g+3\log C+2\log U+\log|I|
\le5e^{136X}\le e^{150X}\le T/2,                      \qquad\text{(8)}
```
the last inequality following from (3) and $`L\ge10^{12}X`$.
The remaining term in (5) satisfies
```math
\frac{6mfa\log g/x}{T}
\le\frac{6m^2\log g}{xL^3}
\le\frac{528}{L^2}\le\frac14.                         \qquad\text{(9)}
```
Here $`m^2\le4x`$, $`\log g\le22L`$, and $`L\ge10^{12}X`$.
Combining (5), (8), (9) proves
$`H g^{2b}C^3U^2|I|\le e^T`$.
Substitution into (2) gives exactly the asserted bound with
$`e^{2T}=\exp(2rB_0)`$.

## Formalization

```lean
lemma normSqAt_comparisonForm_le ζ σ : smallHookNumber j * (comparisonForm j 1 ζ).normSqAt σ ≤
  exp (2 * (D.r * D.B₀)) * ∑ a, weylNormSq (σ ∘ ζ a)
```
