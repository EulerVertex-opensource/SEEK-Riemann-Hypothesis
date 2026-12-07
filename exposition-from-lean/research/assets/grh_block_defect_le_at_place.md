---
type: lemma
title: "Local defect bound for a block at one place above ℓ"
status: draft
source:
  kind: note
depends_on: [grh_exists_kummer_chart, grh_nat_le_of_has_log_bound, grh_t_odd, grh_k_pos, grh_norm_length_defect_le, grh_tame_types_exponent, grh_complex_emb_of_eq_iff, grh_nat_lt_of_has_log_bound, grh_le_of_has_log_bound, grh_crystalline_defect_le, grh_lt_of_has_log_bound, grh_index_eq_card_range, grh_cm_sign_eq_of_thick, grh_not_thick_of_short_arc, grh_n1_mul_d_dvd_m_omega, grh_in_class_dual, grh_finrank_eq_two_mul_card_infinite_place, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_in_class_is_pot_crys, grh_not_dvd_n1_mul_d_of_mod_eq_one, grh_jump_eq_of_pairing, grh_is_primitive_root_zeta]
uses_definitions: [grh_data_2, grh_the_prime, grh_padic_iso, grh_over_gp, grh_is_row_type, grh_is_completion_group, grh_coeff_ring, grh_is_tame_type, grh_data_t, grh_jump, grh_has_jumps, grh_coeff_emb, grh_complex_emb_of, grh_in_class, grh_crys_cocycles, grh_cup_orthogonal, grh_loss_2, grh_data_k, grh_data_h2, grh_data_b1, grh_data_b2, grh_data_h, grh_cm_sign, grh_g_prod, grh_cyclo_conductor, grh_parameters_2, grh_is_killed_by, grh_lift_pairing, grh_norm_length, grh_is_in_jump_window, grh_parameters_c, grh_has_log_upper, grh_has_log_lower, grh_formalization_conventions, grh_to_cyclo_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "block_defect_le_at_place"
  module: "New.Selmer.OnePlaceDefect"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/OnePlaceDefect.lean"
  lines: "15-84"
  statement_hash: "c27c640336e3"
  proof_hash: "2df8579eb0e5"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) $`(N_0,d)`$, let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$, and let $`E`$ be the CM field of $`D`$. Write $`r_D`$, $`t_D`$, $`m`$, $`k`$, $`h_2`$, $`b_1`$ and $`w(i,\cdot)`$ for the row rank, the auxiliary rank parameter, the number of theta lifts, the column rank, the half-gap, the thick-place base weight and the stage weights of $`D`$, and $`g_0,g_1`$ for its two level primes. <!-- lean-cleanup: notation clash --> Let $`\ell`$ be prime, choose a ring isomorphism $`\iota_\ell:\mathbb C\simeq\overline{\mathbb Q}_\ell`$, and let $`e:E\hookrightarrow\overline{\mathbb Q}_\ell`$ be a field embedding. Put $`G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$. Let $`\Gamma`$ be a group equipped with a topology and a homomorphism $`j:\Gamma\to G_\ell`$. Assume that $`j`$ is an open embedding whose image is the subgroup fixing $`e(E)`$ pointwise. For $`g\in G_\ell`$ write $`\sigma_g=\iota_\ell^{-1}\circ g^{-1}\circ e`$.

Let $`r,t\in\mathbb N`$ and let $`J`$ assign a finite multiset of integers to every embedding $`\sigma:E\hookrightarrow\mathbb C`$. Assume that $`J`$ has [row type](../definitions/grh_is_row_type.md) $`(r,t)`$ for $`D`$. Explicitly, $`1\le r\le r_D`$ and $`t\le t_D`$. There is one $`i\in\mathbb N`$ with $`i\le m`$ such that for every $`\sigma`$ and every $`u\in J(\sigma)`$, either $`h_2\le 2|u|`$ and $`|u|\le h_2^2`$, or $`|\mathrm{sgn}_\Phi(\sigma)u+w(i,[\sigma])|\le t_D`$. Here $`[\sigma]`$ is the infinite place of $`\sigma`$, and $`\mathrm{sgn}_\Phi(\sigma)`$ is the [CM sign](../definitions/grh_cm_sign.md), $`+1`$ on the embedding chosen by the CM type and $`-1`$ on its conjugate. At each $`\sigma`$, the number of entries of $`J(\sigma)`$ with $`|u|\le 2h_2^2`$, counted with multiplicity, times $`k`$ is at most $`rm`$. The total number of negative entries in $`J(\sigma)`$ and $`J(\bar\sigma)`$, counted with multiplicity, is at most $`r`$.

For all sufficiently large coefficient rings $`O`$, ordered by inclusion among the integer rings of finite Galois extensions of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$, the following holds. Put $`I=\{\mathrm{none}\}\sqcup\{0,\ldots,t-1\}`$ and $`\mathcal H_O=\mathrm{Hom}_{\mathbb Z_\ell\text{-alg}}(O,\mathbb C_\ell)`$. Take a family $`(L_i)_{i\in I}`$ of finite free $`O`$-lattices with $`O`$-linear $`\Gamma`$-actions, a filter $`F`$ on $`\Gamma`$, a polynomial predicate $`K(s,-)`$ on $`O[X]`$ for each $`s\in\Gamma`$, and a function $`U`$ assigning a finite subset of $`\mathbb Z`$ to each $`\gamma\in\mathcal H_O`$. Suppose that either there is an $`n\in\{0,1\}`$ with $`\ell=g_n`$ such that $`K(s,-)`$ is of [tame type](../definitions/grh_is_tame_type.md) $`(r_D,(r_D+t_D)r_D)`$ at $`\ell`$ for every $`s`$ with $`j(s)`$ in inertia, or $`F=\top`$ and $`K=\bot`$. The tame-type condition means that $`K(s,-)`$ holds for $`X^M-1`$, where $`M=\mathrm{lcm}_{1\le a\le r_D}(\ell^a-1)`$, and also for the image in $`O[X]`$ of some monic polynomial in $`\mathbb Z_\ell[X]`$ of degree at most $`(r_D+t_D)r_D`$.

Assume that for every $`\gamma\in\mathcal H_O`$ and $`a\in U(\gamma)`$, some $`L_i`$ has nonzero jump multiplicity at $`a`$ and $`\gamma`$. For every $`g\in G_\ell`$, assume that the jump multiplicities at the [Galois-twisted coefficient embedding](../definitions/grh_coeff_emb.md) $`\gamma_g:x\mapsto g(x)`$ are exactly those of $`J(\sigma_g)`$ for $`L_{\mathrm{none}}`$ and of the singleton multiset $`\{i\}`$ for $`L_i`$ with $`i\in\{0,\ldots,t-1\}`$, with $`i`$ viewed as an integer. Assume $`\mathrm{rank}_O L_{\mathrm{none}}=r`$.

For every $`c\in I`$, put $`x=1`$ when $`c=\mathrm{none}`$ and $`x=t_D`$ otherwise. Suppose $`L_c`$ belongs to the class $`\mathcal Q`$ of lattices that [lie in the class](../definitions/grh_in_class.md) $`(F,K,U)`$. For a lattice $`Y`$, membership in this class requires that its periods fixed for $`(\mathcal N_\Gamma\vee F)`$-almost every group element span $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}Y`$ over $`B_{\mathrm{cris}}`$, that all its nonzero jumps at $`\gamma`$ lie in $`U(\gamma)`$, and that every $`Q\in O[X]`$ with $`K(s,Q)`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ whenever $`j(s)`$ lies in inertia. Here $`\mathcal N_\Gamma`$ is the pullback of the neighborhood filter of $`1`$ along $`j`$.

Write $`V=L_c^\vee(1)=\mathrm{Hom}_O(L_c,O(1))`$, with the cyclotomic action on $`O(1)`$. Let $`Z_f(V)`$ be the module of maps $`a:\Gamma\to V`$ for which some $`y\in B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}V`$ satisfies $`1\otimes a(s)=s y-y`$ for every $`s\in\Gamma`$. Let $`S=V^{\perp_{\mathcal Q}}`$, the [cup-orthogonal submodule](../definitions/grh_cup_orthogonal.md) of maps $`\Gamma\to V`$ whose cup product with every crystalline cocycle of every $`Y\in\mathcal Q`$, under every [pairing](../definitions/grh_lift_pairing.md) of $`Y`$ and $`V`$, is a continuous coboundary with values in $`\overline{\mathbb Q}_\ell^{\times}`$. Then, in $`[0,\infty]`$,

```math
\lambda_O\!\left(\mathrm{length}_O\!\left(Z_f(V)/(Z_f(V)\cap S)\right)\right)
\le [G_\ell:j(\Gamma)]\,\mathrm{rank}_O(L_c)\,\frac{\mathrm{loss}(D,\ell)}{x}.
```

The [normalized length](../definitions/grh_norm_length.md) $`\lambda_O`$ gives $`O/\ell O`$ length $`1`$. The division on the right is in the nonnegative reals. Writing $`v_\ell`$ for the valuation normalized by $`v_\ell(\ell)=1`$, the loss is

```math
\mathrm{loss}(D,\ell)=10^6\frac{m}{k}\left(b_1v_\ell(g_0g_1)+\nu(h_2,b_1,\ell)\right),
\qquad
\nu(h,b,\ell)=v_\ell\!\left((2b)!\left(\prod_{\max(b-30h^3,0)< a\le b+30h^3}a\right)^{h^3}\right),
```

where the product is over natural numbers.

## Proof

Write $`R=r_D`$, $`T_0=t_D`$, $`k_0=k`$, $`H=h_2`$, $`b=b_1`$, $`G=b_2`$ (the rounded weight parameter at nonthick places of $`D`$), and set $`Q=k_0T_0`$, $`W=4T_0`$, and $`\eta=H^2+1`$. The [positivity of the column rank](grh_k_pos.md) and [oddness of the block size](grh_t_odd.md) for the given datum give $`k_0,T_0\ge1`$. Thus $`Q>0`$, and $`1\le x\le T_0`$ by the two choices of $`x`$. Write $`s_D`$ for the tower exponent, $`L,B,L_1`$ for the three stored logarithmic scales of $`D`$ (called $`\log x,\log b,\log x_1`$ in the [definition of admissible data](../definitions/grh_data_2.md)), and $`c_P`$ for the [parameter constant](../definitions/grh_parameters_c.md). The bounds $`22\le s_D\le32L`$ give $`L\ge11/16`$. Since $`L_1\ge10^6L>\exp(6)`$ and $`6\log L_1\le\log B\le L/100`$, we have $`L>3600`$. The scale inequalities also give $`B\ge10^{12}L`$, $`L_1\le B/10^6`$, and $`c_P\le10^{-12}\log B\le L/10^{14}`$.

The factors $`N_0,d`$ are nonzero by the parameter assumptions. By the [natural-number and product rules, parts 1, 5 and 12](grh_has_log_bound_rules.md), $`N_0d`$ has upper exponent $`N_0+d`$. The chosen generator bound is a natural number and the absolute-value terms in $`c_P`$ are nonnegative, so $`N_0+d\le c_P`$. The [bounds for the column rank and block size, parts 7–8](grh_has_log_bound_scales.md), give lower exponents $`5L-2`$ for $`k_0`$ and $`5L`$ for $`T_0`$. The product and natural-number cast rules give lower exponent $`10L-2`$ for $`Q`$. Thus

```math
N_0+d\le c_P\le10^{-12}\log B\le10^{-14}L<5L\le10L-2,
```

and the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`N_0d\le Q`$. Write $`N_1`$ for the cyclotomic order of $`D`$ and $`M_c=N_1d`$ for its [cyclotomic conductor](../definitions/grh_cyclo_conductor.md). If $`\ell\mid M_c`$, then $`\ell\mid (N_0d)^{s_D+6}`$ by [the divisibility](grh_n1_mul_d_dvd_m_omega.md) $`N_1d\mid M_\omega`$. Primality gives $`\ell\mid N_0d`$, hence $`\ell\le Q`$.

For the size comparisons, the [bounds for the datum, parts 4–5, 7–8, 16–17 and 19–20](grh_has_log_bound_scales.md), give the following exponents. All bounds on natural numbers use their real values.

| Quantity | Upper exponent | Lower exponent |
| --- | ---: | ---: |
| $`m`$ | $`L/2+2`$ | $`L/2`$ |
| $`R`$ | $`5L+3`$ | $`5L`$ |
| $`k_0`$ | $`5L+3`$ | $`5L-2`$ |
| $`T_0`$ | $`5L+8`$ | $`5L`$ |
| $`H`$ | $`40L+25`$ | $`40L`$ |
| $`h_D=2H`$ | $`40L+27`$ | $`40L`$ |
| $`b`$ | $`B+2`$ | $`B-2`$ |
| $`G`$ | $`B-L_1+L+2`$ | $`B-L_1+L`$ |

By the [numeral, sum, product, power and cast rules, parts 2–3, 5–6, 10 and 12–14](grh_has_log_bound_rules.md), $`Q,W,\eta,H^3`$ have upper exponents $`10L+11`$, $`5L+12`$, $`80L+51`$, $`120L+75`$, respectively. The lower exponents for $`\eta`$ and $`H^3`$ are $`80L`$ and $`120L`$. In particular $`3T_0`$ has upper exponent $`5L+11<40L`$, and $`2m+1`$ has upper exponent $`L/2+5<40L`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`3T_0\le H`$ and $`2m+1\le H`$.

For the two expressions involving $`Q`$, $`Q^2`$ and $`(W+1)Q`$ have upper exponents $`20L+22`$ and $`15L+24`$, while $`(\eta+W)Q`$ has upper exponent $`90L+63`$. For the comparisons involving $`G`$, multiplication by $`H^3`$ adds $`120L+75`$ to the upper exponent of $`G`$. The same sum and product rules give the following comparisons, with the exponents ordered as shown.

| Left-hand side | Upper exponent | Lower exponent of the right-hand side |
| --- | ---: | ---: |
| $`99(Q^2+(W+1)Q+Q+W+m)`$ | $`20L+125`$ | $`40L`$ for $`H`$ |
| $`99H^3`$ | $`120L+174`$ | $`B-L_1+L`$ for $`G`$ |
| $`99(GH^3+G)`$ | $`B-L_1+121L+177`$ | $`B-2`$ for $`b`$ |
| $`99((\eta+W)Q+\eta+H)`$ | $`90L+164`$ | $`120L`$ for $`H^3`$ |

The first and fourth orderings follow from $`L>3600`$. The second uses $`B-L_1+L\ge B/2\ge10^{12}L/2`$, and the third uses $`L_1\ge10^6L>121L+179`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives the four inequalities required in the crystalline bound.

The product rule gives upper and lower exponents $`B+6`$ and $`B-2`$ for $`4b`$. The [logarithm rule, part 18](grh_has_log_bound_rules.md), gives upper exponent $`100+\log B`$ for $`\log(4b)`$, because $`\max(B+6,2-B)-99B=6-98B<99+\log B`$. Multiplying by $`2`$ gives upper exponent $`102+\log B\le102+L/100< L/2`$. The [strict real comparison](grh_lt_of_has_log_bound.md) gives $`2\log(4b)< m`$.

Finally $`m^{22}`$ has lower exponent $`11L`$ by the power rule. This is also the lower exponent for $`2^{s_D}`$ by the [power identity, part 9](grh_has_log_bound_scales.md), so $`(2^{s_D})^{12}`$ has lower exponent $`132L`$. Since $`120L+75<132L`$, the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`H^3\le(2^{s_D})^{12}`$.

Choose a Kummer chart by [the existence of a Kummer chart for a group with open Galois image](grh_exists_kummer_chart.md). Write $`f>0`$ and $`e_k`$ for its residue degree and ramification index, and $`z_k`$ for its coordinate. This chart satisfies $`e_kf=[G_\ell:j(\Gamma)]`$, is unramified if inertia is contained in $`j(\Gamma)`$, and gives a Frobenius $`\phi\in j(\Gamma)`$ with residue action $`a\mapsto a^{\ell^f}`$. By [the index formula for a completion group](grh_index_eq_card_range.md), the index is at most the number of complex embeddings of $`E`$, which is $`2f_D`$ by the [degree of a totally complex number field](./grh_finrank_eq_two_mul_card_infinite_place.md), where $`f_D`$ is the number of infinite places of $`E`$. The [bound for the number of infinite places, part 11](grh_has_log_bound_scales.md), and the [numeral and product rules, parts 2, 5 and 12](grh_has_log_bound_rules.md), give $`2f_D`$ upper exponent $`2+11L+(\log B)/5+c_P`$. This is strictly below the lower exponent $`40L`$ for $`H`$, since $`\log B\le L/100`$, $`c_P\le L/10^{14}`$, and $`L>3600`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`e_k\le [G_\ell:j(\Gamma)]\le2f_D\le H`$.

Put $`q=\ell^f-1>0`$. A primitive $`q`$-th root of unity in $`\overline{\mathbb Q}_\ell`$ is a unit in the integer ring of the finite Galois extension it generates. Thus every coefficient ring containing that integer ring contains such a root $`\zeta`$. It is a chart letter root since the chart residue field has $`\ell^f`$ elements and its group of letters has $`q`$ elements. Fix such an $`O`$ before choosing any of the lattice data.

Each $`\gamma\in\mathcal H_O`$ extends to the fraction field of $`O`$. Its image is algebraic over $`\mathbb Q_\ell`$ and lies in $`\overline{\mathbb Q}_\ell`$, so the field embedding extends to a local Galois automorphism. Choose one such $`g_\gamma`$, with $`\gamma_{g_\gamma}=\gamma`$, for each $`\gamma`$. Write $`\sigma=\sigma_{g_\gamma}`$ and $`\epsilon_\gamma=\mathrm{sgn}_\Phi(\sigma)`$. Use the common row index $`i\le m`$ from the row-type condition and put $`\delta=ih_D+H-2T_0`$, where $`h_D`$ is the weight gap of $`D`$. Since $`H\ge3T_0`$, this is ordinary subtraction by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Dropping the subtracted term and using $`i\le m`$ gives $`\delta\le mh_D+H`$. The [product and sum rules, parts 5–6 and 12–13](grh_has_log_bound_rules.md), give $`mh_D+H`$ upper exponent $`40.5L+30<80L`$, the lower exponent of $`\eta`$. By the [strict natural-number comparison](grh_nat_lt_of_has_log_bound.md), $`\delta<\eta`$. Write $`b_\sigma=b`$ at thick places and $`b_\sigma=G`$ elsewhere, and put $`w=w(i,[\sigma])=b_\sigma+\delta+2T_0`$.

Every $`a\in U(\gamma)`$ comes from one of the specified jump multisets. A low row jump or a singleton jump has $`|a|\le H^2`$, and its transform $`-a-1`$ has absolute value at most $`\eta`$. For a far row jump, $`-\epsilon_\gamma a\in[w-T_0,w+T_0]`$. The signed transform $`\epsilon_\gamma(-a-1)=-\epsilon_\gamma a-\epsilon_\gamma`$ lies in $`[w-T_0-1,w+T_0+1]`$. Both intervals lie in $`[b_\sigma+\delta,b_\sigma+\delta+W]`$ since $`T_0\ge1`$. Thus $`U(\gamma)`$ lies in the [jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,-\epsilon_\gamma,b_\sigma+\delta,W)`$, with low radius $`\eta`$, sign $`-\epsilon_\gamma`$, far base $`b_\sigma+\delta`$, and width $`W`$. The image under $`a\mapsto-a-1`$ satisfies the window condition with sign $`\epsilon_\gamma`$. By [class membership under Tate duality](grh_in_class_dual.md), applied to $`L_c`$ in the prescribed class over the finite $`\mathbb Z_\ell`$-algebra $`O`$ with $`j(\Gamma)`$ open, $`V`$ belongs to the class with the same filter, polynomial predicate $`K(s^{-1},-)`$ and this image of $`U`$ as the jump allowance. Both $`L_c`$ and $`V`$ are [potentially crystalline by class membership](grh_in_class_is_pot_crys.md). Its rank is $`d_c=\mathrm{rank}_O L_c`$, since the dual of a finite free module has the same rank and $`O(1)`$ has rank one.

For a primitive $`M_c`$-th root $`\xi`$, put $`C=\mathbb Q(\xi)`$. Since $`8\mid18480\mid N_0`$ and $`N_0\mid 2(d+1)`$, the prime $`d`$ is $`3`$ modulo $`4`$. The quadratic Gauss sum for the Legendre character modulo $`d`$ formed with the primitive $`d`$-th root $`\xi^{N_1}`$ lies in $`C`$ and has square $`(-1)^{(d-1)/2}d=-d`$. Sending $`\sqrt{-d}`$ to this sum embeds $`\mathbb Q(\sqrt{-d})`$ in $`C`$. Since $`\xi^d`$ is a primitive $`N_1`$-th root, $`\Phi_{N_1}`$ splits in $`C`$. Its splitting field $`E`$ over $`\mathbb Q(\sqrt{-d})`$ therefore has the [chosen rational embedding into the cyclotomic field](../definitions/grh_to_cyclo_field.md) for $`P`$ and $`s_D`$. Along this embedding, $`e`$ extends to $`\tilde e:C\hookrightarrow\overline{\mathbb Q}_\ell`$ because $`C/E`$ is algebraic. Any $`g\in G_\ell`$ fixing all $`M_c`$-th roots fixes $`\tilde e(\xi)`$ and hence fixes $`e(E)\subseteq\tilde e(C)`$ pointwise.

Suppose first that the tame alternative holds with $`\ell=g_n`$. Admissibility gives $`\ell=g_n\equiv1\pmod{M_c}`$, so the [conductor-prime exclusion](grh_not_dvd_n1_mul_d_of_mod_eq_one.md) gives $`\ell\nmid M_c`$. Since $`\ell\nmid M_c`$, for every $`M_c`$-th root of unity $`z`$ and every $`g\in G_\ell`$ there exists $`j_0\ge0`$ such that $`g(z)=z^{\ell^{j_0}}`$ (so $`j_0`$ counts the Frobenius iterations and $`\ell^{j_0}`$ is the exponent on $`z`$). As $`\ell\equiv1\pmod{M_c}`$, we have $`\ell^{j_0}\equiv1\pmod{M_c}`$, so $`g(z)=z`$. Thus every $`g\in G_\ell`$ fixes $`e(E)`$ pointwise. The completion-group hypothesis makes $`j`$ surjective. Then [the criterion for equality of complex embeddings from local Galois automorphisms](grh_complex_emb_of_eq_iff.md) shows that all $`\sigma_g`$ coincide, so the window base and sign are independent of $`\gamma`$.

Put $`N=(R+T_0)R`$, $`\kappa=R^2(N+1)^2`$, and $`a_0=3\kappa+150(\eta+W+1)`$. The [arithmetic rules, parts 2–3, 5–6, 10 and 12–14](grh_has_log_bound_rules.md), give upper exponents $`10L+12`$ for $`N`$, $`10L+13`$ for $`N+1`$, and $`30L+32`$ for $`\kappa`$. With $`b_\sigma`$ equal to $`b`$ or $`G`$, the tame size expression is bounded above by

```math
b_\sigma+(mh_D+H)+6(W+\eta)+\kappa+2.
```

Here $`mh_D+H`$ has upper exponent $`40.5L+30`$, $`6(W+\eta)`$ has upper exponent $`80L+58`$, and $`b_\sigma`$ has upper exponent at most $`B+2`$ in either case since $`L_1\ge L`$. The sum rule gives upper exponent $`B+6`$ for the displayed expression. By the [lower bound for a level prime, part 14](grh_has_log_bound_scales.md), $`\ell=g_n`$ has lower exponent $`10B`$. Since $`B+6<10B`$, the [strict natural-number comparison](grh_nat_lt_of_has_log_bound.md) proves the required strict size inequality. The [tame exponent bound for opposite jump windows](grh_tame_types_exponent.md) now applies with the surjective open embedding $`j`$, the given tame predicate, and the dual class and common opposite windows already verified. It gives $`\ell^{a_0}Z_f(V)\subseteq S`$.

The same sum and product rules give upper exponent $`80L+53`$ for $`\eta+W+1`$, $`80L+204`$ for $`a_0`$, and $`80L+206`$ for $`2a_0`$. The positive denominator $`Q`$ has upper exponent $`10L+11`$ and lower exponent $`10L-2`$, so the [reciprocal and division rules, parts 8–9](grh_has_log_bound_rules.md), with the lower bounds for $`m,b`$, give $`mb/Q`$ lower exponent $`B-\tfrac{19}{2}L-13`$. Since $`B\ge10^{12}L`$ and $`L>3600`$, this exceeds $`80L+206`$. The [weak real comparison](grh_le_of_has_log_bound.md) gives $`2a_0\le mb/Q`$. Now $`k_0x\le Q`$, and $`v_\ell(g_0g_1)\ge1`$ since $`\ell=g_n`$. The loss formula therefore gives

```math
2a_0\le\frac{mb}{Q}\le\frac{mb}{k_0x}\le\frac{\mathrm{loss}(D,\ell)}{x}.
```

The [normalized length bound](grh_norm_length_defect_le.md) applies to the potentially crystalline $`V`$. Multiplying the size inequality by $`d_c`$ verifies its bound on $`2a_0d_c`$, and the tame exponent supplies its annihilation hypothesis. This gives the desired inequality in the tame case.

Now suppose $`F=\top`$ and $`K=\bot`$. Let $`U'(\gamma)`$ be the subset of the image of $`U(\gamma)`$ under $`a\mapsto-a-1`$ on which $`V`$ has nonzero jump multiplicity. The dual class condition still holds for $`V`$ with this smaller allowance, and the window condition is inherited. Put $`\mu=\lfloor d_c m/(k_0x)\rfloor`$. For each $`\gamma`$, the jump at $`u`$ of $`V`$ has the multiplicity of the jump at $`-u-1`$ of $`L_c`$ by the [jump formula for perfect duality with a twist](grh_jump_eq_of_pairing.md). Here $`O`$ is finite over $`\mathbb Z_\ell`$, $`j(\Gamma)`$ is open, and $`L_c`$ is finite free and potentially crystalline. Evaluation on $`L_c`$ gives the perfect pairing with $`V`$, and the action on its $`O(1)`$ values gives twist exponent one. We verify the two alternatives for low jumps in [the local length bound for the crystalline cup-product defect](grh_crystalline_defect_le.md) according to the selected index $`c`$.

If $`c=\mathrm{none}`$, every negative $`u`$ in $`U(\gamma)`$ is a row jump, since the singleton jumps are nonnegative. A negative low row jump has $`2u\le-H`$. A negative far jump has $`|u|\ge b_\sigma+\delta\ge H`$, since $`G\ge99H^3`$, $`b\ge99(GH^3+G)`$, and $`H\ge1`$. For a negative $`u\in U'(\gamma)`$, the Hodge–Tate jump multiplicities of the Tate dual show that $`a=-u-1`$ is a row jump of $`L_{\mathrm{none}}`$. Here $`a\ge0`$. If $`a`$ is low then $`2a\ge H`$, so $`2u\le-H`$. If $`a`$ is far then $`a\ge b_\sigma+\delta\ge H`$, with the same conclusion. Also $`|u|\le\eta`$ implies $`|-u-1|\le\eta+1\le2H^2`$. Since $`a\mapsto-a-1`$ is an involution and preserves the corresponding multiplicities by the same duality formula, the total multiplicity of $`V`$ on $`[-\eta,\eta]`$ is at most the number of row entries with absolute value at most $`2H^2`$. By the counting clause of the row-type condition, this number times $`k_0`$ is at most $`rm`$. As $`x=1`$ and $`d_c=r`$, the total is at most $`\mu`$. If $`c\in\{0,\ldots,t-1\}`$, every nonzero jump of $`V`$ is at $`-c-1\in[-\eta,0]`$ by the same duality formula, so $`U'(\gamma)\subseteq[-\eta,0]`$.

It remains to supply the thick-place and sign data to the crystalline defect bound. For $`g\in G_\ell`$ put $`Z(g)=g(\zeta)`$, and let $`\mathcal T(z)`$ mean that $`Z(g)=z`$ for some $`g`$ such that $`[\sigma_g]`$ is thick. The root-of-unity transfer used here is as follows. If $`Z(g')=Z(g)^a`$ for a natural number $`a`$, then $`g'g^{-1}`$ acts by the $`a`$-th power on every $`q`$-th root of unity. Indeed, $`g(\zeta)`$ is primitive of order $`q`$, so the relation $`(g'g^{-1})(g(\zeta))=g(\zeta)^a`$ determines the cyclotomic character modulo $`q`$ at $`g'g^{-1}`$ (equivalently, every $`q`$-th root of unity is a power of $`g(\zeta)`$), and hence $`g'g^{-1}`$ acts by the $`a`$-th power on every $`q`$-th root of unity.

If $`\ell\nmid M_c`$, inertia fixes the $`M_c`$-th roots because inertia fixes roots of unity of order prime to $`\ell`$, hence fixes $`e(E)`$. The chart is therefore unramified, and $`\ell\ge7`$ because $`2,3,5`$ divide $`N_0`$ and hence $`M_c`$. If $`Z(g)=Z(g')`$, the root-of-unity transfer and the equivalence between fixing the roots of unity of order dividing $`\ell^f-1`$ and fixing the chart's Witt subring show that $`g'g^{-1}`$ fixes the chart's Witt subring. It also fixes $`\theta(z_k)=-\ell`$, which follows from the unramified chart equation and the value of $`\theta`$ on the chart coordinate. By the characterization of the Kummer chart as a chart of $`j(\Gamma)`$, $`g'g^{-1}\in j(\Gamma)`$, hence $`\sigma_g=\sigma_{g'}`$. On each attained value $`z`$ define the sign to be $`\mathrm{sgn}_\Phi(\sigma_g)`$ for a representative with $`Z(g)=z`$, and extend by any sign elsewhere. On every fiber, both this sign and $`\mathcal T`$ agree with the sign and thickness of its representatives.

If $`\ell\mid M_c`$, then $`\ell\le Q`$ by the initial comparison. By [the equality of CM signs at two thick places above a conductor prime](grh_cm_sign_eq_of_thick.md), all thick representatives have the same sign. Use that sign as a constant function, or use $`+1`$ if no representative is thick. The required agreement with $`\mathcal T`$ and the sign is tested only at thick representatives in this case. There $`\mathcal T`$ holds by its definition and the sign agrees by construction. This gives the chart and sign alternatives required by the crystalline estimate in both cases.

For the spacing hypothesis, suppose $`\ell\le Q`$ and let $`a,b'\in[1,\lfloor\log_\ell(H^3)\rfloor]\cap\mathbb N`$. Suppose $`\mathcal T`$ holds at $`z,z^{\ell^a},z^{\ell^{a+b'}}`$, with thick representatives $`g_0',g_1',g_2'`$, respectively. Let $`\zeta_{N_1}\in E`$ be the [chosen primitive](grh_is_primitive_root_zeta.md) $`N_1`$-th root of unity for $`P`$ and $`s_D`$. Then $`\xi=e(\zeta_{N_1})^{\ell^{v_\ell(N_1)}}`$ has order $`N_1/\ell^{v_\ell(N_1)}`$, which is prime to $`\ell`$. The chart Frobenius $`\phi`$ fixes $`\xi`$ because it lies in $`j(\Gamma)`$, while $`\phi`$ acts on prime-to-$`\ell`$ roots of unity by the $`\ell^f`$-th power, so $`\xi^{\ell^f}=\phi(\xi)=\xi`$. Since $`\xi\ne0`$ and $`q=\ell^f-1`$, it follows that $`\xi^q=1`$. The relations among the three $`Z`$-values and the root-of-unity transfer give

```math
(g_2'g_0'^{-1})(\xi)=\xi^{\ell^{a+b'}},\qquad (g_2'g_1'^{-1})(\xi)=\xi^{\ell^{b'}}.
```

For the natural-number logarithm in the spacing hypothesis, use item 10 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Since $`H^3\le(2^{s_D})^{12}\le\ell^{12s_D}`$ and $`\ell\ge2`$, each of $`a,b'`$ is at most $`12s_D`$. Thus $`0< b'< a+b'\le24s_D\le27s_D`$. Apply [the spacing of thick infinite places on a short arc](grh_not_thick_of_short_arc.md) to $`g_0',g_2',g_1'`$ with the two exponents $`a+b'`$ and $`b'`$. It rules out thickness of $`[\sigma_{g_1'}]`$, giving the required contradiction.

Finally write $`\nu_0=\nu(H,b,\ell)`$. The quotients in $`\lfloor2\nu_0/Q\rfloor`$ and $`\mu`$ use item 8 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Both denominators are positive, and $`k_0x\le Q`$. Bounding each floor by its real quotient gives

```math
10^5\left(d_c m\left\lfloor\frac{2\nu_0}{Q}\right\rfloor+\mu\nu_0\right)
\le 3\cdot10^5\frac{d_c m\nu_0}{k_0x}
\le d_c\frac{\mathrm{loss}(D,\ell)}{x}.
```

Apply [the local length bound for the crystalline cup-product defect](grh_crystalline_defect_le.md) with the chart, letter root, windows, signs, thick predicate, low-jump alternative, and size bound just verified. It gives the desired normalized length bound in the crystalline case. In both cases the relative length $`\mathrm{length}_O(Z_f(V)/Z_f(V)\cap S)`$ is the length of the quotient by the intersection displayed in the statement. The only eventual choice was the availability of the primitive root in $`O`$, so the conclusion holds uniformly for all the subsequently quantified data.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/OnePlaceDefect.lean#L15-L84)

```lean
/-- Local loss at one place above ℓ. For O large take lattices: one of rank r with row jumps J,
others with single jump c ∈ [0, t); and a class `Lift.InClass` with jumps among theirs, crystalline,
or tame for ℓ ∣ g. For L among them and in the class, Z_f(L^∨(1)) modulo `Lift.cupOrthogonal` has
normalised length ≤ [G_ℓ : j(Γ)]·rk L·loss/x, x = 1 for the row, else D.t.

Crystalline losses above ℓ are affordable. -/
lemma block_defect_le_at_place {P ℓ Γ} {D : Data P} [hp : ThePrime ℓ] [PadicIso ℓ] [Group Γ] [𝒥 :
  OverGp Γ ℓ] [TopologicalSpace Γ] {e r t J} (hJ : IsRowType D r t J) (hj :
  IsCompletionGroup e 𝒥.toGp) : ∀ᶠ O : CoeffRing ℓ in .atTop, ∀ {L : _ → GalLattice O Γ} {F K U},
  (∃ n, ℓ = D.g n ∧ ∀ s, IsWeilPair (toGp s) 0 → Lift.IsTameType ℓ D.r ((D.r + D.t) * D.r) (K s)) ∨
  F = ⊤ ∧ K = ⊥ → (∀ g, ∀ a ∈ U g, ∃ i, jump (L i).ρ g a ≠ 0) →
  (∀ i g, HasJumps (L i).ρ (coeffEmb O g) (i.elim (J (complexEmbOf e g)) fun c : Fin t ↦ {↑c})) →
  finrank O (L none) = r → ∀ c, let x := ite (c = none) 1 D.t; InClass F K U (L c) →
    O.normLength (relLength (crysCocycles (L c).tateDual.ρ) (cupOrthogonal (InClass F K U) _)) ≤
    𝒥.toGp.range.index * ↑(finrank O (L c) * (loss D ℓ / x)) := by
  obtain ⟨⟨k, -, he, un, y, A, hy⟩, N, ⟨i, a, m⟩⟩ := exists_kummer_chart Γ,
    D.nat_le_of_hasLogBound (B := D.k * D.t).trans' ∘
    le_of_dvd one_le ∘ hp.out.dvd_of_dvd_pow ∘ (dvd_trans · P.N₁_mul_d_dvd_M_omega), hJ.low_or_high,
    D.t_odd.pos, D.k_pos, hJ.t_le, (D.nat_le_of_hasLogBound : 3 * D.t ≤ D.h₂), D.h₂.le_mul_self
  filter_upwards [eventually_primitiveRoot (ℓ ^ k.f.val - 1)] with O ⟨ζ, z⟩ L F K U Y B T rfl c x H
  choose r R using @coeffEmb_surjective _ _ O; replace T i g a := R g ▸ T i _ a
  simp [T, Option.exists, Fin.exists_iff] at B
  have W g : let σ := complexEmbOf e (r g)
    let v := (IsInJumpWindow (D.h₂ ^ 2 + 1) · (ite (id (.mk σ ∈ D.thick)) D.b₁ D.b₂ + (i * D.h +
      D.h₂ - 2 * D.t)) (4 * D.t)); v (-cmSign σ) (U g) ∧ v (cmSign σ) ((U g).image (-· - 1)) := by
    intro σ; simpa [IsInJumpWindow, ← forall_and] using
      fun u h ↦ by obtain ⟨h, ⟨⟩⟩ := (B g u h).imp_left (m σ u),
      Int.units_eq_one_or (cmSign σ) <;> simp [*, w, abs_le] at h ⊢ <;> lia
  obtain ⟨hD, ⟨X⟩, ⟨n, ⟨⟩, Y⟩ | ⟨⟨⟩, ⟨⟩⟩⟩ := H.dual, (by lia : x ≤ D.t ∧ 0 < x), Y
  · have G g := (hj.2 g).2 (fixes_emb_of_fixes_rootsOfUnity fun z hz ↦
      (exists_apply_eq_pow (P.not_dvd_N₁_mul_d_of_modEq_one (D.g_modEq_one _)) hz
      g).elim (by simp [pow_eq_pow_of_modEq ((D.g_modEq_one _).pow _) hz]))
    refine normLength_defect_le hD.isPotCrys ?_ (tame_types_exponent (Γ :=
      ⟨Γ⟩) hj.1 G hD Y (hj.complexEmbOf_eq_iff.2
      (G (_ / 1)) ▸ W ·) (by grw [sub_le, a]; split <;> use D.nat_lt_of_hasLogBound))
    grw [finrank_linearMap_self, loss, ← one_le_padicValNat_of_dvd out, ← le_self_add, X]
    gcongr; rify; use D.le_of_hasLogBound
    clear * -; revert n; simp [gProd]
  let F := (coeffEmb O · ζ)
  have C {g g' k} (this : F g' = F g ^ k) :=
    cycCharMod_eq_iff.1 (cycCharMod_eq_of_isPrimitiveRoot (g := g' * g⁻¹) (.map_of_injective
    (.coe_submonoidClass_iff.2 z) g.injective) (by simpa [coeffEmb, F, ← map_pow]))
  let w z g := ite (ℓ ∣ D.cycloConductor) (.mk (complexEmbOf e g) ∈ D.thick) (F g = z)
  have u h := un fun _ ↦
    (hj.2 _).2 ∘ fixes_emb_of_fixes_rootsOfUnity ∘ apply_eq_self_of_mem_inertiaGroup h
  have σ h g g' (H : F g = F g' ^ 1) :=
    hj.complexEmbOf_eq_iff.2 (k.chart_isChartOf _ ⟨(fixes_roots_iff_fixesLambda (g * g'⁻¹)).1
    (by simpa using C H), sub_eq_iff_eq_add.2 (u h).1 ▸ by simp [k.theta_E]⟩)
  refine crystalline_defect_le (Γ := ⟨Γ⟩) _ D.m D.h₂ (finrank O (L c) * D.m / (D.k * x))
    D.nat_le_of_hasLogBound D.nat_le_of_hasLogBound D.nat_le_of_hasLogBound
    D.nat_le_of_hasLogBound D.lt_of_hasLogBound (by grw [sub_le, a]; use D.nat_lt_of_hasLogBound)
    D.nat_le_of_hasLogBound (W · |>.1) (fun g _ h ↦ (W g).2 _
    (filter_subset (jump (L c).tateDual.ρ g · ≠ 0) _ h)) (hD.imp_right (by simp +contextual)) ?_ (by
    simp [loss, finrank_linearMap]; grw [cast_div_le, cast_div_le, ← X]; field
    norm_cast; clear * -
    lia) k ⟨ζ, by erw [card_units, card_flatFq, z.1]⟩ (∃ g, .mk (complexEmbOf e g) ∈ D.thick ∧
    F g = ·) (cmSign ∘ complexEmbOf e ∘ epsilon ∘ w) hj.1 he (by
    grw [Nat.le_mul_of_pos_right k.e k.f.pos, he, hj.index_eq_card_range, Finite.card_subtype_le]
    simpa [Embeddings.card, finrank_eq_two_mul_card_infinitePlace] using D.nat_le_of_hasLogBound)
    (fun g H ↦ by clear * - R σ H N C; grind [cmSign_eq_of_thick, @epsilon_spec _ (w (g ζ)) (by
    grind)]) (if h : _ then .inr ⟨N h, by simp [w, h]⟩ else .inl ⟨u h, le_of_not_ge (h ∘ (dvd_trans
    · (.trans (by cbv) ((P.3.mul_right _).mul_right _))) ∘ hp.out.dvd_primorial_iff.2)⟩) (by
    rintro h _ a p b q ⟨_, c, ⟨⟩⟩ ⟨_, _, E⟩ ⟨_, v, B⟩
    rcases (pow_sub_one_mul out _).trans (apply_eq_pow_of_isFrob hy (not_dvd_ordCompl hp.out out)
      ((P.isPrimitiveRoot_zeta.pow_of_dvd out (ordProj_dvd ..)).map_of_injective
      e.injective).1).symm,
      log_mono .refl hp.out.one_lt (D.nat_le_of_hasLogBound : D.h₂ ^ 3 ≤ (2 ^ D.s) ^ 12) with X
    simp [(hj.2 _).1 A, P.isPrimitiveRoot_zeta.ne_zero out, ← pow_mul 2] at *
    apply not_thick_of_short_arc c v (C B _ X) (C (by rwa [E, ← pow_mul, ← pow_add]) _ X)
      h <;> omega)
  cases c <;> [left; right] <;> simp [jump_tateDual H.isPotCrys, x,
    le_div_iff_mul_le, *] <;> clear W T H hD C
  exact fun g ↦ ⟨by grind [Int.units_natAbs], (hJ.card_low_le _).trans' (by
    gcongr; induction J _ using Multiset.induction <;> simp [Multiset.count_cons,
    Multiset.countP_cons, sub_eq_iff_eq_add, neg_eq_iff_eq_neg]; lia)⟩
  grind
```
