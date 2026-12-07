---
type: lemma
title: "Hecke transfer through the chain of theta lifts at a marked prime"
status: draft
source:
  kind: note
depends_on: [grh_hecke_transfer_of_pairing, grh_proj_on_translate_datum, grh_mem_integral_after, grh_gap_norm_padic_eq_prod, grh_mu0_has_weight, grh_data_space_char_rank_twist, grh_gap_m_dvd_order_of, grh_q_eq_pow, grh_frob_iff_eq_frob_elem_pow, grh_card_x, grh_char_unramified_at, grh_pair_weil_eq_smul_of_proj_on_eq, grh_chi_k_eq_one_of_dvd, grh_log_level_target_mem_icc]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_twist, grh_is_good_datum, grh_is_marked, grh_data_lift_kernel, grh_translate_datum, grh_data_translations, grh_chain_2, grh_kernel_lift, grh_data_x, grh_last_entry, grh_alg_form, grh_hecke_split, grh_ceil_log_m, grh_data_f, grh_data_n, grh_supported_on, lib_unitary_group_hermitian_adelic, grh_chain_char, grh_data_w, grh_data_n_2, grh_rank_twist, grh_hecke_poly_op, grh_is_served, grh_parameters_place_class, grh_data_phi, grh_data_t, grh_data_k, grh_weil_data, grh_tops, grh_data_o0, grh_data_place_of_int]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.exists_hecke_transfer"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "50-101"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts, CM field $`E`$ and [basis index sets](../definitions/grh_data_x.md) $`X_i`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$; write $`\mathcal O_{\iota_p}=\{z\in\mathbb C:\lVert\iota_p(z)\rVert_p\le1\}`$. Let $`\vartheta`$ be a [twist](../definitions/grh_data_twist.md) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a [good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$, and let $`\Lambda`$ be a finite set of finite places of $`E`$ that is [marked](../definitions/grh_is_marked.md) for $`D`$ at $`p`$.

For $`i\in\mathbb N`$ write $`G_i=G_f(E,X_i)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) on $`X_i`$, $`K_f(E,X_i)\le G_i`$ for the stabilizer of the standard integral lattice, and, for a finite place $`\mathfrak l`$, $`G_{i,\{\mathfrak l\}}\le G_i`$ for the [subgroup supported](../definitions/grh_supported_on.md) on $`\{\mathfrak l\}`$ and its conjugate. Let $`A_i`$ be the space of [algebraic forms](../definitions/grh_alg_form.md) on $`X_i`$ of weight $`(\kappa,e_i)`$, where $`\kappa`$ are the column multiplicities of $`D`$ and $`e_i`$ the [determinant exponent](../definitions/grh_last_entry.md) at stage $`i`$, with $`G_i`$ acting by right translation $`(R(b)\varphi)(g)=\varphi(gb)`$. Let $`k_i=\mathcal K^X_{\vartheta,i}`$ be the [lift kernel](../definitions/grh_data_lift_kernel.md) from stage $`i`$ to stage $`i+1`$, with datum space $`S_i`$ and representation $`\omega_i`$ of $`G_i\times G_{i+1}`$ on $`S_i`$. For a [translation family](../definitions/grh_data_translations.md) $`x`$ let $`v_{x,i}=x\cdot\Upsilon_i\in S_i`$ be the [finite Heisenberg translate of the normalized vacuum](../definitions/grh_translate_datum.md), and let $`C_{x,i}\colon A_0\to A_i`$ be the [chain](../definitions/grh_chain_2.md) of the first $`i`$ [theta lifts](../definitions/grh_kernel_lift.md) with the kernels $`k_0,k_1,\ldots`$ and the data $`v_{x,0},v_{x,1},\ldots`$. For a split finite place $`\mathfrak l`$ and $`i'\in\mathbb N`$ write $`T_{\mathfrak l,i'}`$ for the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`\mathfrak l`$ of index $`i'`$ for the right translation representation, on $`A_0`$ or on $`A_{j+1}`$ as the argument requires. Let $`r_p`$ be the [ceiling logarithm](../definitions/grh_ceil_log_m.md) of $`m`$ to base $`p`$ and $`\delta_p=r_p\,f\,(n_m+r_p)`$, where $`f`$ is the [number of infinite places](../definitions/grh_data_f.md) of $`E`$ and $`n_i`$ the [rank at stage](../definitions/grh_data_n.md) $`i`$.

Let $`\mathfrak l\in\Lambda`$ with $`\overline{\mathfrak l}\ne\mathfrak l`$, and let $`j\in\mathbb N`$. Then there is a sequence $`c\colon\mathbb N\to\mathbb C`$ such that

1. if $`j< m`$, then $`c_i\in\mathcal O_{\iota_p}`$ for every $`i\in\mathbb N`$;
2. for every $`x\in\mathrm{supp}\Psi`$, with $`C=C_{x,j+1}`$:
   - for every $`b\in K_f(E,X_{j+1})\cap G_{j+1,\{\mathfrak l\}}`$ one has $`\omega_j(1,b)\,v_{x,j}=v_{x,j}`$;
   - for every $`\varphi\in A_0`$ with $`R(b)\varphi=\varphi`$ for all $`b\in K_f(E,X_0)\cap G_{0,\{\mathfrak l\}}`$,

```math
\sum_{i=0}^{r_p}c_i\,T_{\mathfrak l,i}\bigl(C\varphi\bigr)=p^{\delta_p}\,C\bigl(T_{\mathfrak l,r_p}\varphi\bigr).
```

## Proof

The proof uses the exact statements of [bilinear Hecke-polynomial transfer](grh_hecke_transfer_of_pairing.md), [projection of an integral translate](grh_proj_on_translate_datum.md), [local integrality after scaling](grh_mem_integral_after.md), [the weighted character norm formula](grh_gap_norm_padic_eq_prod.md), [the weight of the indexed character](grh_mu0_has_weight.md), [the rank-twisted space-character identity](grh_data_space_char_rank_twist.md), [served-prime order divisibility](grh_gap_m_dvd_order_of.md), [the residue-cardinality formula](grh_q_eq_pow.md), [the Frobenius criterion](grh_frob_iff_eq_frob_elem_pow.md), [the cardinality of the basis indices](grh_card_x.md), [unramifiedness from trivial tame characters](grh_char_unramified_at.md), and [the scalar action on projection-fixed vectors](grh_pair_weil_eq_smul_of_proj_on_eq.md). All choices made below depend on the fixed parameters, twist, marked place and index, and never on the translation $`x`$.

Put $`r=r_p`$, $`d_1=t+1`$, and $`n_a=k+ad_1`$. Here $`t=5\varrho_0`$, $`k=\varrho_0+1-m`$, and $`\varrho_0`$ denotes the natural-number entry called $`r`$ in the admissible-data record; it is unrelated to $`r_p`$. The subtractions in these formulas are initially natural-number subtractions. They agree with ordinary differences in what follows. Indeed, writing $`L`$ for the datum’s stored logarithm of the main scale, the power conditions give $`s\ge22`$ and hence $`L\ge11/16`$. Thus $`9L/2>3`$, and $`\exp(9L/2)\ge1+9L/2>4`$. The size intervals imply

```math
2m\le4\exp(L/2)<\exp(5L)\le\varrho_0.
```

Consequently $`k\ge m+1\ge1`$. Also $`p\ge2`$ and $`p^m\ge2^m\ge m`$, so the minimality defining the ceiling logarithm gives $`r\le m\le k`$. The basis-cardinality prerequisite therefore gives $`|X_a|=n_a`$ at every stage, and $`n_{a+1}=n_a+d_1`$. Both $`k`$ and $`d_1`$ are even: $`m`$ is even, $`\varrho_0`$ is odd, and $`k=\varrho_0+1-m`$, $`d_1=5\varrho_0+1`$.

We first record the arithmetic of the marked place. Since $`\mathfrak l\in\Lambda`$, the set is nonempty and $`p`$ is served. In particular $`\chi_K(p)=-1`$. Every marked place is induced by an infinite place at the fixed embedding into $`\mathbb C_p`$, so $`\mathfrak l`$ and its conjugate lie above $`p`$. Write $`c=\sigma_{-p}`$ for [the place attached](../definitions/grh_data_place_of_int.md) to $`-p`$ in the [group](../definitions/grh_data_phi.md) $`\Phi`$ of infinite places, and $`o=\mathrm{ord}(c)`$. The served-prime order prerequisite gives $`m\mid o`$; since $`m`$ is even, write $`o=2h`$ with $`h\ge1`$. The group $`\Phi`$ has order $`f`$, so $`2h\le f`$.

The hypothesis $`\chi_K(p)=-1`$ implies $`p\nmid N_1d`$: a prime dividing $`N_1`$ has $`\chi_K(p)=1`$ by [splitting of the primes dividing the cyclotomic order](grh_chi_k_eq_one_of_dvd.md), and $`p=d`$ has symbol zero. In particular $`p`$ is odd. Applying the residue-cardinality prerequisite at $`\mathfrak l`$, its Frobenius pair is $`(c,-1)`$, of order $`\mathrm{lcm}(o,2)=o`$. Therefore, setting $`z=p^h`$ and $`q=q_{\mathfrak l}`$,

```math
q=p^{2h}=z^2,\qquad 1\le h\le f/2.
```

The prime $`p`$ is unramified in $`E`$. For completeness, the quadratic generator has polynomial $`X^2+d`$, whose discriminant $`-4d`$ is a $`p`$-adic unit, and $`X^{N_1}-1`$ has discriminant a sign times $`N_1^{N_1}`$, also a $`p`$-adic unit. Their roots therefore belong to unramified extensions of $`\mathbb Q_p`$: reduction is separable and each root in a finite residue-field extension lifts uniquely by Hensel's lemma. Their compositum contains the local images of $`K`$ and of every $`N_1`$th root of unity, hence of $`E`$. Thus every local uniformizer at a place above $`p`$, under every extension of the corresponding embedding to $`\mathbb C_p`$, has absolute value $`p^{-1}`$.

We need a weight balance at $`\mathfrak l`$. Let $`\mathfrak P_\tau`$ denote the place induced by $`\iota_p\Phi_\tau`$. The Frobenius criterion, with exponent one and the conjugation branch, gives

```math
\mathfrak P_{c\tau}=\overline{\mathfrak P_\tau}.
```

One can see this directly by reducing integers: the reduction of $`\Phi_{c\tau}(a)`$ equals the $`p`$th power of the reduction of $`\Phi_\tau(\bar a)`$, and taking kernels gives the assertion. We also use the following consequence of the same criterion. If $`\mathfrak P_\tau`$ equals $`\mathfrak P_\upsilon`$ or its conjugate, then $`\tau=c^a\upsilon`$ for some nonnegative integer $`a`$. To check this, reduce the two embeddings of $`\mathcal O_E`$ into the residue field $`\overline{\mathbb F}_p`$ of $`\mathbb C_p`$. Equal kernels give two embeddings of the same finite field, differing by a power of Frobenius. In the conjugate-kernel case first compose one embedding with conjugation. The Frobenius criterion then identifies the pair $`(\tau/\upsilon,1)`$, respectively $`(\tau/\upsilon,-1)`$, with $`(c,-1)^a`$. This gives the asserted equality in either case.

Choose the [top](../definitions/grh_tops.md) $`\upsilon`$ inducing $`\mathfrak l`$ supplied by markedness. If $`\mathfrak P_\tau\in\{\mathfrak l,\overline{\mathfrak l}\}`$, write $`\tau=c^a\upsilon`$ as just proved. Its class modulo $`N_0`$ lies in the subgroup generated by the class of $`c`$, because the class of a top is $`1`$. That subgroup has odd [order](../definitions/grh_data_o0.md) $`o_0(p)`$ by servedness. A thick place, in contrast, has class $`-1`$ modulo $`N_0`$, by the thick-place condition with divisor $`N_0`$. Since $`N_0\ge18480`$, this is an element of order two and cannot belong to a group of odd order. Hence every such $`\tau`$ is outside the thick set. For each stage $`a`$, its weight $`w_a(\tau)=b_2+aH+h_2`$ is therefore constant on these two fibers, where $`H`$ denotes the weight-gap parameter of the data. Multiplication by $`c`$ bijects the fibers, so

```math
\sum_{\mathfrak P_\tau=\mathfrak l}w_a(\tau)
=\sum_{\mathfrak P_\tau=\overline{\mathfrak l}}w_a(\tau)
\qquad(a\in\mathbb N).
```

Write $`\nu_a=\mu_a^0\vartheta^a`$ for the [chain character](../definitions/grh_chain_char.md) and $`\alpha_a=\mathrm{BC}(\nu_a)([\varpi]_{\mathfrak l})`$, with $`[\varpi]_{\mathfrak l}`$ the local uniformizer idele. The weight prerequisite and the weight-zero twist show that $`\nu_a`$ has weight $`-w_a`$. Apply the weighted character norm formula to the norm-one idele $`[\varpi]_{\mathfrak l}/\overline{[\varpi]_{\mathfrak l}}`$, with archimedean component one. Its embedded norms are $`p^{-1}`$ on the fiber over $`\mathfrak l`$, $`p`$ on the fiber over $`\overline{\mathfrak l}`$, and $`1`$ elsewhere. The balance gives

```math
|\iota_p(\alpha_a)|_p
=p^{-\sum_{\mathfrak P_\tau=\mathfrak l}w_a(\tau)+\sum_{\mathfrak P_\tau=\overline{\mathfrak l}}w_a(\tau)}=1.
```

In particular every $`\alpha_a`$ is a nonzero element of $`\mathcal O_{\iota_p}`$.

The marked bound $`p< x_1`$ also implies that neither place over the pair $`\mathfrak l,\overline{\mathfrak l}`$ divides $`g_0g_1N`$. Indeed $`g_i\ge\exp(10\log b)>x_1`$ by the admissible scale inequalities. The [level-target bounds](grh_log_level_target_mem_icc.md), together with the definition of the chosen level prime, give $`\log N\ge\lambda_N\ge m\log b>\log x_1`$. Thus these primes all exceed $`p`$. Since $`\pi_G\overline{\pi_G}=g_0g_1`$, neither $`\pi_G`$ nor its conjugate belongs to either place. Also neither place belongs to $`Q`$, since its norm is a positive power of $`p`$ and $`p`$ is coprime to the product of the norms in $`Q`$. The tame characters $`\omega_w^a\psi_w^a`$ of $`\nu_a`$ are consequently trivial at both places. Rank twisting multiplies by a power of the splitting character, whose finite part is trivial on integral finite ideles with archimedean component one, by the Weil-datum axiom. The rank twists used in every kernel thus have trivial tame characters at both places. The unramifiedness prerequisite applies to their base changes.

Fix now any $`x\in\mathrm{supp}\Psi`$. Admissibility from goodness says that $`x`$ is admissible away from $`N\prod_{w\in Q}q_w`$. This integer belongs to neither of our two prime ideals. Applying local integrality after scaling with multiplier $`1`$ at this pair, using that the conjugate places are not chosen, shows that every entry of every $`x_a`$ is integral there. The projection prerequisite gives $`P^{\{\mathfrak l\}}v_{x,a}=v_{x,a}`$. The scalar-action prerequisite applied to $`(1,b)`$, for $`b\in K_f(E,X_{a+1})\cap G_{a+1,\{\mathfrak l\}}`$, makes its action on $`v_{x,a}`$ multiplication by the source rank-twisted character of $`\det b`$. This value is $`1`$: at a split place the norm-one determinant of such a $`b`$ is the quotient of a local unit idele by its conjugate, and the corresponding base-change character is unramified. This proves the required local fixedness, at every stage and independently of the input form.

Let $`L_{x,a}(s)\phi=\Theta_{k_a}(s)\phi`$. The bilinear map $`(s,\phi)\mapsto L_{x,a}(s)\phi`$ meets the equivariance hypothesis of bilinear Hecke-polynomial transfer. Explicitly, evaluating at $`u\in G_{a+1}`$, its value on $`(\omega_a(g,b)s,R(g)\phi)`$ is

```math
\int_{\Gamma_a\backslash G_a}
J_a(\omega_a(vg,ub)s)\phi(vg)\,dv
=\int_{\Gamma_a\backslash G_a}
J_a(\omega_a(v,ub)s)\phi(v)\,dv.
```

The equality is the substitution $`v\mapsto vg`$ for the right-invariant quotient measure, with the same normalization by the kernel level. Equivalently the defining class sums compute this invariant measure: refinement to a common open right stabilizer multiplies the sum by its subgroup index, which cancels its reciprocal normalization. The unitary adelic group is unimodular, so right translation preserves this quotient measure; locally this follows from the nondegenerate adjoint-invariant trace pairing on its Lie algebra, which gives $`|\det\mathrm{Ad}(g)|=1`$. Thus the displayed value equals $`R(b)L_{x,a}(s)\phi`$. The representation on the finite part is the restriction of the ambient pair Weil representation, so its image $`\omega_a(g,b)s`$ supplies the required witness in that subspace.

Denote the [Hecke polynomial](../definitions/grh_hecke_poly_op.md) on $`A_a`$ by

```math
\mathcal H_a(X)=\sum_{i=0}^{n_a}(-X)^i q^{\binom i2}T_{\mathfrak l,i}.
```

The source and target characters of $`k_a`$ are the rank twists of the same $`\nu_{a+1}`$, in ranks $`n_a`$ and $`n_{a+1}`$. The rank-twisted space-character prerequisite identifies their space characters with $`\mathrm{BC}(\nu_{a+1})`$. Since $`q=z^2`$, their Frobenius values are $`z^{n_a}\alpha_{a+1}`$ and $`z^{n_{a+1}}\alpha_{a+1}`$. All the hypotheses of bilinear transfer have now been checked: rank difference $`d_1`$, splitness, both unramified characters, projection fixedness, equivariance, and a spherical input. Its parameter ratio is

```math
\frac{q^{d_1}z^{n_a}\alpha_{a+1}}{z^{n_{a+1}}\alpha_{a+1}}=z^{d_1}.
```

Put $`N=n_{j+1}`$ and $`F_a=C_{x,a}`$. Induction on $`a`$ gives both sphericality of $`F_a\phi`$ for spherical $`\phi`$ and the identity

```math
\mathcal H_a(-U z^{N-n_a})F_a\phi
=P_a(U)F_a\bigl(\mathcal H_0(-U z^{N-n_0})\phi\bigr),
\qquad
P_a(U)=\prod_{b=0}^{a-1}\prod_{v=0}^{d_1-1}
(1+Uq^v z^{n_j}\alpha_{b+1}).
```

Here negative exponents of $`z\ne0`$ have their ordinary meaning. At $`a=0`$ the assertion is the identity and $`P_0=1`$. For the step from $`a`$ to $`a+1`$, apply transfer to the spherical vector $`F_a\phi`$ with parameter $`-Uz^{N-n_{a+1}}`$. The source parameter becomes $`-Uz^{N-n_a}`$, since $`n_{a+1}-n_a=d_1`$. Each new scalar factor is $`1+Uq^v z^{n_a+N-n_{a+1}}\alpha_{a+1}=1+Uq^v z^{n_j}\alpha_{a+1}`$. Substituting the induction identity and using linearity of the last lift gives precisely $`P_{a+1}`$. The spherical conclusion of transfer gives the next induction assertion. This also verifies every factor of the displayed product.

Take $`a=j+1`$ and write $`P=P_{j+1}`$. It is a polynomial over $`\mathcal O_{\iota_p}`$, since $`q,z`$ are positive integers and all $`\alpha_a`$ belong to this ring; its constant term is $`1`$. Define $`d_0=1`$ and, writing $`P(U)=\sum_{b\ge0}P_bU^b`$ with coefficients zero beyond its degree, define

```math
d_v=-\sum_{b=1}^{v}P_b d_{v-b}\quad(v\ge1).
```

Every $`d_v`$ belongs to $`\mathcal O_{\iota_p}`$ by induction, and the series $`D(U)=\sum_{v\ge0}d_vU^v`$ satisfies $`D(U)P(U)=1`$ by comparing each coefficient, including the constant term. This is a formal-series identity and requires no analytic convergence. The chain identity holds for every complex $`U`$, hence is an identity of vector-valued polynomials: a polynomial vanishing at all complex numbers has zero coefficients, as follows by applying the invertible Vandermonde matrix at one more distinct points than its degree. Multiplying it formally by $`D`$ and taking degree $`r`$ is therefore valid, and gives

```math
\sum_{i=0}^{r}d_{r-i}q^{\binom i2}T_{\mathfrak l,i}(F_{j+1}\phi)
=z^{r(N-n_0)}q^{\binom r2}F_{j+1}(T_{\mathfrak l,r}\phi).
```

Here $`r\le n_0\le N`$ was proved above, so both Hecke-polynomial coefficient ranges contain every index displayed. Define the sequence, on all natural numbers, by

```math
c_i=\begin{cases}
\displaystyle\frac{p^{\delta_p}}{z^{r(N-n_0)}q^{\binom r2}}\,d_{r-i}q^{\binom i2},&0\le i\le r,\\
0,&i>r.
\end{cases}
```

All denominators are nonzero. Multiplying the preceding coefficient identity by its prefactor proves exactly the required identity with $`F_{j+1}=C`$. The polynomial $`P`$, the recursively determined $`d_v`$, and this prefactor contain no $`x`$, so this single sequence works simultaneously for every supported translation.

It remains to check integrality in the required range of $`j`$. The denominator in the prefactor is exactly $`p^B`$, where

```math
B=hr(N-n_0)+2h\binom r2
=hr\bigl((j+1)d_1+r-1\bigr).
```

If $`j< m`$, then $`(j+1)d_1\le md_1\le n_m`$ and $`h\le f`$, whence

```math
B\le fr(n_m+r)=\delta_p.
```

For $`r=0`$ this is simply $`B=\delta_p=0`$; for $`r\ge1`$ the factor $`(j+1)d_1+r-1`$ is nonnegative, so the inequalities used are between nonnegative integers. The prefactor is consequently the integer $`p^{\delta_p-B}`$, and $`c_i\in\mathcal O_{\iota_p}`$ for every $`i\le r`$; the remaining coefficients are zero. No such assertion is needed when $`j\ge m`$, while the same nonzero-denominator construction still proves the transfer identity for those $`j`$.

All finite products with an empty index set have value $`1`$, and the coefficient recursion has its explicitly assigned constant term. In degree zero it reduces to $`d_0=1`$, and the argument uses the zeroth Hecke coefficient on spherical forms, so it also covers that index without a separate division by $`r`$. If $`\Psi`$ has empty support, the same sequence remains defined and the assertions quantified over its support are vacuous. The case $`\Lambda=\varnothing`$ has no $`\mathfrak l\in\Lambda`$ and hence no instance to prove. Finally $`m\ge2`$ follows from the admissible power condition, so no zero-lift exception occurs under the hypotheses.

## Formalization

```lean
lemma Data.IsGoodDatum.exists_hecke_transfer (hΛ : D.IsMarked Λ) l (hl : l ∈ Λ) (hw : _ ≠ l) j :
  ∃ c : ℕ → ℂ, (j < D.m → ∀ i, c i ∈ embValRing) ∧ ∀ x ∈
  Ψ.support, let C := chain (D.liftKernel ϑ) (translateDatum x) (j + 1); (∀ b ∈ maxCompactAt _ l,
    (D.liftKernel ϑ j).ω (1, b) (translateDatum x j) = D.translateDatum x j) ∧ ∀ φ ∈ levelSpace
    (smoothFormRep ..) (maxCompactAt _ l), ∑ i ≤ D.ceilLogM p, c i • heckeSplit (smoothFormRep ..)
    hw i (C φ) = (p : ℂ) ^ D.deltaP p • C (heckeSplit (smoothFormRep ..) hw (D.ceilLogM p) φ)
```

The section hypotheses are `H : Data.IsGoodDatum ϑ Ψ` and `hQ : p.Coprime ϑ.levelNorm`; `maxCompactAt n l` is `Kf .. ⊓ supportedOn n {l}`, and `embValRing` is $`\mathcal O_{\iota_p}`$.
