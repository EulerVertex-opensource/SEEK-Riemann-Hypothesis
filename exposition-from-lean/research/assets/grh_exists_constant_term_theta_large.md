---
type: lemma
title: "The large-side theta constant term after removing a hyperbolic plane from each space"
status: draft
source:
  kind: note
depends_on: [grh_split_tame_char_reads_at, grh_exists_unfold_constant_term, grh_exists_line_term_local_datum, grh_local_char_apply_of_is_unit, grh_exists_idele_star_eq_unif, grh_inv_on_units_mul_div_star, grh_integral_theta_integral_line_radical, grh_std_row_datum_mem, grh_rank_twist_eq_mul_of_splitting, grh_const_term_at_zero, grh_blocks_spec, grh_is_primitive_matrix_of_std_col_datum_ne_zero, grh_pair_weil_std_row_datum_eq_self, grh_pair_weil_integrated_right, grh_line_term_pair_weil_levi, grh_space_char_rank_twist, grh_integrable_cone_integrand, grh_pair_theta_decay_of_onto, grh_tsum_line_term, grh_gap_is_target_bounded, grh_l_value_prod_int_pos, grh_source_term_local_datum, grh_reads_at_is_schwartz_bruhat, grh_gap_tate_integral, lib_hecke_l_nonvanishing_re_ge_one, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_split_tame_char, grh_l_value_prod_int, grh_is_rapid_datum, grh_theta_large, grh_std_row_datum, grh_split_tame_char_chi, grh_adapted_frame, grh_line_radical, grh_radical_measure, grh_cone_integrand, grh_a, grh_scale_idele, grh_local_char_2, grh_local_datum, grh_pair_weil, grh_rank_twist, grh_integrated, grh_named_vector, grh_to_adele_2, grh_space_quot_measure, grh_l_value_prod, grh_weil_data, grh_has_weight, grh_real_measure, grh_splitting_levi, grh_real_pair_weil, grh_line_term_real, grh_const_term_at, grh_line_levi, grh_eval_places, grh_residue_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_constant_term_thetaLarge"
  module: "Lib.SiegelWeil.Tower.LargeSideConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean"
  lines: "63-165"
  statement_hash: "453675f59810"
  proof_hash: "9110fb5bb202"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A=\mathbb A_E`$ and $`V_E^\infty`$ for the set of infinite places. Let $`n,n',r,r'`$ be finite index sets with sign functions $`s,s',t,t'`$ respectively, valued in $`\mathbb Z^\times=\{\pm1\}`$. Let $`W,W',V,V'`$ be the corresponding pointed Hermitian spaces. Thus each space has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ with $`x^*Jx`$ equal to the diagonal sign matrix at every infinite place and the identity at the finite places. Let $`A`$ be a splitting of $`W'`$ over $`W`$ with one hyperbolic plane, and $`X`$ such a splitting of $`V'`$ over $`V`$. Assume both splittings are base-adapted. This means that the adelic frame consisting of the two isotropic columns and the embedded smaller-space frame has orthonormal columns at every infinite place and integral entries at every finite place.

Let $`b`$ be a finite index set and fix bijections $`\sigma'\colon b\sqcup r'\to n'`$ and $`\sigma\colon b\sqcup r\to n`$. Assume $`|n|`$ is even. Put $`e=|r|-|n|/2\in\mathbb Z`$, with the subtraction taken in $`\mathbb Z`$. For every function $`\mu\colon V_E^\infty\to\mathbb Z`$, there exist $`\beta\in\{\mathrm{true},\mathrm{false}\}`$, $`z\in\mathbb R`$ with $`z\ge1`$, and $`C\in\mathbb R`$ with the following property.

For every [split tame character](../definitions/grh_split_tame_char.md) $`\mathfrak c`$ of weight $`\mu`$ there exists $`\gamma\in\mathbb C\setminus\{0\}`$ such that
```math
|\gamma|^2\Pi_{\mathfrak c}(e)=C\Pi_{\mathfrak c}(e+1).
```
Here $`\mathfrak c`$ consists of a continuous circle-valued automorphic character $`\nu`$ of the norm-one adeles, trivial on rational points, and residue characters $`\psi_w`$ such that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`\mu`$ with tame residue characters $`(\psi_w)_w`$. Their nontrivial places form exactly the specified nonempty finite set $`S`$, disjoint from its conjugate, and $`\mu(w)>0`$ at every infinite place. Set $`F_S=\prod_{w\in S}E_w`$, $`O_S=\prod_{w\in S}\mathcal O_{E_w}`$, and $`Q_S=\prod_{w\in S}|k_w|`$, where $`k_w`$ is the residue field. Write $`L_{\mathfrak c}(a)`$ for the partial Hecke $`L`$-function of $`x\mapsto\nu(x/\bar x)`$ with Euler factors at $`S\cup\bar S`$ omitted, using the right-hand extension at $`a=1`$. The product in the norm identity is
```math
P_{\mathfrak c}(m)=Q_S^{m^2}\prod_{j=1}^{m}|L_{\mathfrak c}(j)|^2\quad(m\in\mathbb N),\qquad
\Pi_{\mathfrak c}(i)=\frac{P_{\mathfrak c}(\max(i,0))}{P_{\mathfrak c}(\max(-i,0))}\quad(i\in\mathbb Z).
```
The empty product is $`1`$, and the quotient uses the real-field convention of assigning value $`0`$ when its denominator is zero. In the stated character domain the products are positive by [positivity of the normalized product of partial Hecke](grh_l_value_prod_int_pos.md) $`L`$-values.

For the same $`\gamma`$, the following identity holds for every Fock vector $`v'`$ for $`\mathrm{Hom}(W',V')`$ with all weighted $`L^1`$ moments finite, every matrix $`M\in\mathrm{Mat}_{b\times n}(O_S)`$, and every $`u\in\mathbb A^\times`$ and $`g\in G(E,s)`$ such that $`u=1`$ or $`|r|=|n|`$. The Fock signs are $`t'(i)s'(j)`$ at each infinite place, and the moments use the weight $`(1+\|y\|_\infty)^j`$ for each $`j\in\mathbb N`$ and the [normalized Lebesgue measure](../definitions/grh_real_measure.md). Let $`I'_A`$ be the middle row block of the inverse of the finite adapted frame for $`A`$ read at $`S`$. Set $`D'=\phi^{\mathrm{row}}_{\chi,MI'_A}`$, the [standard row datum](../definitions/grh_std_row_datum.md) for the bijection $`\sigma'`$, and $`D=\phi^{\mathrm{row}}_{\chi,M}`$, the one for $`\sigma`$, where $`\chi=\chi_{\mathfrak c}`$ is the [local character attached](../definitions/grh_split_tame_char_chi.md) to $`\mathfrak c`$, the restriction of $`x\mapsto\nu(x/\bar x)`$ to the ideles supported on $`S`$, extended by zero to noninvertible elements of $`F_S`$. The [standard row datum](../definitions/grh_std_row_datum.md) stacks the fixed rows over the variable rows, orders them by the indicated bijection, and evaluates the inverse character on the determinant if the resulting matrix lies in $`\mathrm{GL}(O_S)`$. Its value is zero otherwise. With $`K'=K_\infty K_0\subseteq G(E,t')`$ the maximal compact subgroup, $`T_\infty=(\prod_{w\mid\infty}\mathbb C)^\times`$, and $`B_{\beta,z}(k,y)=F^{\mathrm{cone}}_{\beta,z}(v';k,y)`$ the [cone integrand](../definitions/grh_cone_integrand.md) for $`A,X,\mu`$, one has
```math
\begin{aligned}
&\int_{\mathrm{Mat}_{n\times1}(\mathbb A)\times\mathrm{Mat}_{1\times1}(\mathbb A)}
 \theta^{\mathrm{lg}}_{\mathfrak c}(v',D')\bigl(\mathsf n_A(q)\,m_A(u,g)\bigr)\,d\nu^{\mathrm{rad}}_n(q)\\
&\qquad=\gamma\,\theta^{\mathrm{lg}}_{\mathfrak c}\left(\int_{K'\times T_\infty}B_{\beta,z}(k,y)\,d(\eta_{K'}\otimes\eta_{T_\infty})(k,y),\,D\right)(g).
\end{aligned}
```
Here $`\theta^{\mathrm{lg}}_{\mathfrak c}`$ is the [theta integral with the same source-rank twist in both characters](../definitions/grh_theta_large.md), for the spaces $`W',V'`$ on the left and $`W,V`$ on the right; $`\mathsf n_A`$ is the [radical element](../definitions/grh_line_radical.md); $`m_A`$ is the [Levi homomorphism](../definitions/grh_splitting_levi.md) of $`A`$; $`\eta_{K'}`$ and $`\eta_{T_\infty}`$ are the fixed Haar measures; and $`G(E,s)`$ is the adelic unitary group of the standard form for $`s`$. The Levi uses the $`1\times1`$ scalar matrix $`u`$, acting by $`u`$ on the distinguished isotropic line and by $`\bar u^{-1}`$ on its dual. The [radical measure](../definitions/grh_radical_measure.md) $`\nu^{\mathrm{rad}}_n`$ is the product of the quotient-integration measures for $`\mathbb A^n/E^n`$ and $`\mathbb A/E`$ in the displayed matrix coordinates. The function $`\theta^{\mathrm{lg}}_{\mathfrak c}`$ integrates the pair theta kernel against the target space's [quotient measure](../definitions/grh_space_quot_measure.md), using the given real and finite data and the character $`\nu^{-1}\upsilon_{U(1)}^{\lfloor\mathrm{rank}(\mathrm{source})/2\rfloor}`$ in both slots. In the cone integrand, first apply the [real pair Weil operator](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{|n'|/2-\mu,0}(1,k_\infty)`$ to $`v'`$, then apply the [archimedean line-term operator](../definitions/grh_line_term_real.md) $`L^\beta_{A,X,\infty}(y)`$, the mixed-model slice selected by $`\beta`$ at $`y`$. Multiply the result by $`\prod_{w\mid\infty}(y_w/|y_w|)^{2\mu(w)}(\prod_{w\mid\infty}|y_w|^2)^z`$. All integrals use the fixed measures and the Bochner integral convention, which assigns zero to a nonintegrable integrand.

## Proof

Put $`N=|n|=2d`$, $`R=|r|`$, and write $`|a|=|a|_{\mathbb A}`$ for the idèle module on the idele group. Choose $`\beta=\mathrm{true}`$ and $`k=e+1`$ if $`e\ge0`$, and $`\beta=\mathrm{false}`$ and $`k=-e`$ if $`e<0`$. In either case $`k\ge1`$. For either Boolean $`\delta`$ and real $`a`$ define
```math
\tau_{\mathrm{true}}(a)=d-R+a-1,\qquad \tau_{\mathrm{false}}(a)=d-R-a.
```
Then $`\tau_\beta(k)=0`$. We use $`z=k`$.

Let $`c_0\ne0`$ be the unfolding constant from [the unfolding of the constant term along an isotropic line](grh_exists_unfold_constant_term.md), and let $`\ell_\delta`$ be the nonzero scalar for each model supplied by [the local Gauss sum formula for the line term](grh_exists_line_term_local_datum.md). These choices precede the choice of character. Write $`\xi_{\mathcal W}`$ for the [scaling idele](../definitions/grh_scale_idele.md) of the Weil data. On the idele group define $`j_{\mathrm{true}}(a)=a`$ and $`j_{\mathrm{false}}(a)=\bar a^{-1}`$. Both are continuous group automorphisms preserving the principal ideles. For each $`\delta`$, transport the chosen idele Haar measure by $`j_\delta`$ and the decomposition into infinite and finite components. By uniqueness of Haar measure, the resulting measure is the product of the chosen Haar measure on $`T_\infty`$ and a Haar measure $`\rho_\delta`$ on the finite idele group. Indeed, the transported measure is a positive multiple of a product of Haar measures, and that multiple can be absorbed into the finite measure. Let $`\eta_\delta`$ be the $`\rho_\delta`$-volume of the subgroup of finite ideles that are units at every finite place, taken as a real number. These choices are also independent of $`\mathfrak c`$. Use
```math
C=|c_0\eta_\beta\ell_\beta|\xi_{\mathcal W}|^k|^2,
```
where the inner $`|\xi_{\mathcal W}|`$ is the idele modulus. Equivalently, $`C=|c_0\eta_\beta\ell_\beta|^2|\xi_{\mathcal W}|^{2k}`$.

Fix $`\mathfrak c`$. Write $`\Psi=\mathrm{BC}(\nu)`$ for the base change $`x\mapsto\nu(x/\bar x)`$ and $`\Psi_f`$ for its finite part. Equip $`F_S=\prod_{w\in S}E_w`$ with the finite product topology, its Borel $`\sigma`$-algebra, and the product of the local additive Haar measures on $`E_w`$ normalized by $`\mathrm{vol}(\mathcal O_{E_w})=1`$. Since $`S`$ is finite and each $`E_w`$ is a locally compact, second-countable, metrizable local field with compact open integer ring $`\mathcal O_{E_w}`$, the ring $`F_S`$ is locally compact Polish, $`O_S=\prod_{w\in S}\mathcal O_{E_w}`$ is compact open of additive Haar volume $`1`$, and the distinguished uniformizer tuple $`\varpi=(\varpi_w)_{w\in S}`$ is an integral unit of $`F_S`$ whose powers $`\varpi^n`$ tend to $`0`$ as $`n\to\infty`$. To verify the valuation-pair axiom for $`(O_S,F_S)`$, let $`a,b\in F_S`$; at each $`w\in S`$ the fractional principal $`\mathcal O_{E_w}`$-submodules $`\mathcal O_{E_w}a_w`$ and $`\mathcal O_{E_w}b_w`$ are comparable (trivially if either coordinate is $`0`$, and otherwise because $`v_w(b_w)\le v_w(a_w)`$ gives $`b_w/a_w\in\mathcal O_{E_w}`$ and $`\mathcal O_{E_w}b_w\subseteq\mathcal O_{E_w}a_w`$, while the reverse inequality gives the reverse containment). Setting $`e_w=0`$ if $`\mathcal O_{E_w}b_w\subseteq\mathcal O_{E_w}a_w`$ and $`e_w=1`$ otherwise defines an idempotent $`\mathbf{e}=(e_w)_{w\in S}\in O_S`$ ($`\mathbf{e}^2=\mathbf{e}`$) satisfying $`O_Sa+O_Sb=O_S(a-\mathbf{e}(a-b))`$ coordinatewise. We now verify the tame local character structure for $`\chi=\chi_{\mathfrak c}`$ on $`F_S`$ with integer subring $`O_S`$, uniformizer tuple $`\varpi`$, and finite residue ring $`\prod_{w\in S}k_w`$ of cardinality $`Q_S`$. Consider the componentwise [reduction](../definitions/grh_residue_at_2.md) homomorphism $`\mathrm{red}\colon O_S\to\prod_{w\in S}k_w`$, $`x\mapsto(x_w\bmod\mathfrak m_w)_{w\in S}`$. It is surjective because each local reduction $`\mathcal O_{E_w}\to k_w`$ is surjective. Its kernel is $`\varpi O_S`$, since for $`x\in O_S`$ we have $`\mathrm{red}(x)=0`$ if and only if $`x_w\in\mathfrak m_w=\varpi_w\mathcal O_{E_w}`$ (equivalently $`v_w(x_w)<1`$, so $`v_w(\varpi_w^{-1}x_w)\le1`$ for the discrete valuation $`v_w`$ at $`w`$) for every $`w\in S`$, i.e., $`\varpi^{-1}x\in O_S`$. Define $`\vartheta\colon\prod_{w\in S}k_w\to\mathbb C`$ by $`\vartheta(r)=\prod_{w\in S}\psi_w(r_w)^{-1}`$ on tuples $`r=(r_w)_{w\in S}`$ of units (every $`r_w\ne0`$) and $`0`$ on nonunits; this is a multiplicative character of $`\prod_{w\in S}k_w`$ because each $`\psi_w^{-1}`$ is a multiplicative character of $`k_w`$ and a tuple is a unit if and only if all its coordinates are nonzero. An element $`x\in O_S`$ is a unit of $`O_S`$ if and only if $`x_w\bmod\mathfrak m_w\ne0`$ for every $`w\in S`$, that is, $`\mathrm{red}(x)`$ is a unit of $`\prod_{w\in S}k_w`$. On $`O_S^\times`$, [evaluation of the local base-change character on integral units](grh_local_char_apply_of_is_unit.md) at exponent $`0`$ gives $`\chi(x)=\prod_{w\in S}\psi_w(x_w\bmod\mathfrak m_w)`$, so $`\chi(x)^{-1}=\vartheta(\mathrm{red}(x))`$; on $`O_S\setminus O_S^\times`$, both the cut-off inverse character $`\chi^{-1}\mathbf 1_{O_S^\times}`$ (equal to $`\chi^{-1}`$ on $`O_S^\times`$ and $`0`$ elsewhere) and $`\vartheta(\mathrm{red}(x))`$ vanish. Hence the pullback of $`\vartheta`$ along $`\mathrm{red}`$ is $`(\chi^{-1}\mathbf 1_{O_S^\times})|_{O_S}`$. To check primitivity of $`\vartheta`$, let $`a=(a_v)_{v\in S}\in\prod_{v\in S}k_v`$ be nonzero and pick $`w\in S`$ with $`a_w\ne0`$. Because $`w\in S`$, the defining property of $`\mathfrak c`$ gives $`\psi_w\ne1`$; since $`\psi_w(0)=0`$ and the trivial character takes value $`1`$ on $`k_w^\times`$ and $`0`$ at $`0`$, there exists $`u_w\in k_w^\times`$ with $`\psi_w(u_w)\ne1`$, and $`\psi_w(u_w)\ne0`$ because $`u_w`$ is a unit. Taking $`y\in\prod_{v\in S}k_v`$ with $`y_w=(u_w-1)/a_w`$ and $`y_v=0`$ for $`v\ne w`$, the element $`1+ya`$ has $`w`$-coordinate $`u_w\in k_w^\times`$ and $`v`$-coordinate $`1`$ for $`v\ne w`$, so it is a unit with $`\vartheta(1+ya)=\psi_w(u_w)^{-1}\notin\{0,1\}`$. Thus $`\vartheta`$ is primitive. Applying the local Gauss sum formula with [evaluation at the support](grh_split_tame_char_reads_at.md) of $`\mathfrak c`$ and this tame structure gives a scalar $`G_0`$ with $`|G_0|^2=Q_S^{-1}`$ and the line-term formula used below. By [the existence of a finite idele with prescribed conjugate uniformizers](grh_exists_idele_star_eq_unif.md), choose a finite idele $`c`$ with component $`1`$ off $`\bar S`$, with $`(\bar c)_S=\varpi`$ for the chosen semilocal uniformizer tuple, where $`a\mapsto a_S`$ is evaluation at the places of $`S`$, and with $`|c^{-1}|_f=Q_S`$. Put $`K=(1,c^{-1})\,\xi_{\mathcal W}`$, using the inclusion of the finite ideles. Thus $`|K|=Q_S|\xi_{\mathcal W}|`$. Define
```math
\gamma=c_0\ell_\beta G_0\Psi(K)|K|^kL_{\mathfrak c}(k)\eta_\beta.
```
Every quantity in this choice is fixed before $`v',M,u,g`$ are chosen.

For $`p\in F_S`$ and a finite adele $`x`$, define $`f_p(x)`$ to be zero unless $`x`$ is integral outside $`S\cup\bar S`$. On that locus put
```math
 f_p(x)=\frac{(\chi^{-1}\mathbf 1_{O_S^\times})(x_S)}{(\chi^{-1}\mathbf 1_{O_S^\times})((\bar x)_S\,p)}.
```
Here $`\chi^{-1}\mathbf 1_{O_S^\times}`$ is the inverse character on integral units, equal to the inverse character on $`O_S^\times`$ and zero elsewhere, and a zero denominator gives zero. The properties of $`c`$ give $`f_\varpi(x)=f_1(xc)`$. In fact, multiplying by $`c`$ leaves the components on $`S`$ and outside $`S\cup\bar S`$ unchanged, and multiplies the conjugate components read on $`S`$ by $`\varpi`$.

On the everywhere-unit subgroup $`\widehat{\mathcal O}_E^\times`$, we have $`f_1(x)\Psi_f(x)=1`$ by [cancellation of the finite base-change character on everywhere integral ideles](grh_inv_on_units_mul_div_star.md). To verify that $`\ker\Psi_f`$ is open, take the compact open subgroup $`U_1\le\mathbb A_{E,f}^\times`$ of everywhere-unit finite ideles $`x`$ whose components at every place in $`S\cup\bar S`$ are congruent to $`1`$ modulo the maximal ideal. For every $`x\in U_1`$, both $`x_S`$ and $`(\bar x)_S`$ reduce to $`1`$ in $`\prod_{w\in S}k_w`$, so the residue formula for $`\chi`$ gives $`\chi(x_S)=\chi((\bar x)_S)=1`$, whence $`f_1(x)=1`$ and therefore $`\Psi_f(x)=1`$. Thus $`U_1\subseteq\ker\Psi_f`$, so $`\ker\Psi_f`$ is open. Moreover, for every $`a\in E^\times`$, principal-idele triviality of $`\Psi=\mathrm{BC}(\nu)`$ gives $`1=\Psi(a)=\Psi_\infty(a_\infty)\Psi_f(a_f)`$, and the weight formula for $`\nu`$ yields $`\Psi_\infty(a_\infty)=\prod_{w\mid\infty}(\Phi_w(a)/|\Phi_w(a)|)^{2\mu(w)}`$, giving the type identity $`1=\Psi_f(a_f)\prod_{w\mid\infty}(\Phi_w(a)/|\Phi_w(a)|)^{2\mu(w)}`$. Apply [the Tate integral formula for Hecke characters of a given type](grh_gap_tate_integral.md) to $`\Psi_f`$, using the set $`S\cup\bar S`$, the function $`f_1`$ restricted to the finite idele group, and the open set of all finite ideles. The support conditions follow from integrality of the product with the idempotent of a set of places and the valuation criterion for integral units. A nonzero value requires integrality outside $`S\cup\bar S`$ and units at the places in that union. On integral finite ideles the support condition outside the union is automatic, and the quotient defining $`f_1`$ depends only on the components in the union, as required by the last hypothesis of the Tate integral theorem. Consequently $`\eta_\delta\ne0`$, and for every $`a>1`$ the finite integrand is integrable and satisfies
```math
\int f_1(x)\Psi_f(x)|x|_f^a\,d\rho_\delta(x)=L_{\mathfrak c}(a)\eta_\delta.
```

Fix admissible $`v',M,u,g`$. Write $`\lambda=\nu^{-1}\upsilon_{U(1)}^{\lfloor|n|/2\rfloor}`$ and $`\lambda'=\nu^{-1}\upsilon_{U(1)}^{\lfloor|n'|/2\rfloor}`$ for the [rank twists](../definitions/grh_rank_twist.md). Let $`f'`$ be the larger [local datum](../definitions/grh_local_datum.md) with real part $`v'`$ and finite function $`D'`$. By [Schwartz–Bruhat membership of the standard row datum](grh_std_row_datum_mem.md) and the [target bound for data that read the components](grh_gap_is_target_bounded.md) at $`S`$, it satisfies the target bound needed by [the constant term of the theta integral along an isotropic line](grh_integral_theta_integral_line_radical.md). That lemma gives the integral against $`\mu_{V'}`$ of the sum of the [contributions](../definitions/grh_const_term_at.md) $`\mathrm{CT}_A`$ indexed by rational vectors of $`V'`$.

The zero-vector contribution in that sum vanishes for every target group element. To see this, let $`(K_A,I_A,L_A)`$ be the column blocks of the adapted frame over $`F_S`$, with inverse row blocks $`(K'_A,I'_A,L'_A)`$. For a variable matrix $`Y`$ with $`YK_A=0`$, the stacked square matrix giving $`D'(Y)`$ has product zero with $`K_A`$, since $`I'_AK_A=0`$. If its datum were nonzero, the square matrix, including the row permutation, would have a left inverse by [primitivity from a nonzero standard column datum](grh_is_primitive_matrix_of_std_col_datum_ne_zero.md). This would imply $`K_A=0`$, contradicting $`K'_AK_A=1`$ in the nonzero ring $`F_S`$. The two block identities are among the [integrality and block identities for an integral frame](grh_blocks_spec.md), and $`F_S`$ is nonzero because $`S`$ is nonempty. Thus the [source term of a local datum](grh_source_term_local_datum.md), with its auxiliary finite function identically zero, gives $`f'[0]_{A,V'}=0`$. By [the rank twist under a hyperbolic splitting](grh_rank_twist_eq_mul_of_splitting.md), $`\lambda'=\lambda\,\upsilon_{U(1)}`$. The Levi equivariance of the source term now gives zero after applying the larger Weil operator at $`(m_A(u,g),h')`$ for any $`h'`$. Applying [the zero-vector contribution formula](grh_const_term_at_zero.md) proves the claimed vanishing.

Use coordinates $`p=(a,h,k_0)`$ in the unfolding, where $`a\in\mathbb A^\times`$, $`h\in G(E,t)`$, and $`k_0\in K'`$. Let $`m`$ be the product of the principal-idele quotient-integration measure on the idele group, $`\mu_V`$, and the chosen Haar measure on $`K'`$, with product order as in the unfolding lemma. Let $`T_\delta(\epsilon;p)`$ be the smaller theta functional applied to the $`\delta`$ line term at $`\epsilon`$ of the larger datum moved by the pair Weil operator at $`(m_A(u,g),\mathsf m_X(a,h)k_0)`$, where $`\mathsf m_X`$ is the [Levi homomorphism for the isotropic line](../definitions/grh_line_levi.md) of $`X`$. Here the larger operator uses $`\lambda'`$ in both slots. In this notation the unfolded integrand and its Mellin twist are
```math
\Theta_0(p)=|a|^{R+1}\sum_{\epsilon\in E^\times}T_{\mathrm{true}}(\epsilon;p),\qquad
\Theta_b(p)=\Theta_0(p)|au|^b.
```
Rational scalars in the arguments are diagonally embedded. The sums here and below use the convention that a nonsummable family has sum zero. Once $`\Theta_0`$ is integrable, the unfolding lemma identifies the original constant term with $`c_0\int\Theta_0\,dm`$.

For fixed $`h`$ let $`\mathcal L_h`$ be the continuous linear functional on the smaller Fock space obtained by inserting the finite datum $`D`$ via the [named vector](../definitions/grh_named_vector.md) $`\varphi_D`$ and the [integrated Heisenberg action](../definitions/grh_integrated.md) $`I_V`$, applying the smaller Weil operator at $`(g,h)`$ with $`\lambda`$ in both slots, and applying the smaller theta functional. For $`a\ge1`$ put
```math
 Z_\delta(a;h,k_0,y)=\mathcal L_h\bigl(F^{\mathrm{cone}}_{\delta,a}(v';k_0,y)\bigr).
```
This function is integrable for $`\mu_V\otimes\eta_{K'}\otimes\eta_{T_\infty}`$. Indeed, [Schwartz–Bruhat membership of the standard row datum](./grh_std_row_datum_mem.md) gives Schwartz–Bruhat support where the transpose has a left inverse, and the [Schwartz–Bruhat pullback along a map that reads the components](grh_reads_at_is_schwartz_bruhat.md) at $`S`$ gives the corresponding finite-adelic condition. Apply [rapid decay of the theta kernel under a right-invertibility condition](grh_pair_theta_decay_of_onto.md) with target height exponent zero. At fixed $`g`$ the bound for $`\mathcal L_h`$ is a fixed constant times one weighted norm of the input, uniformly in $`h`$. For that weighted norm, [integrability of the cone integrand](grh_integrable_cone_integrand.md) supplies an integrable majorant in $`(k_0,y)`$. The quotient measure $`\mu_V`$ in $`h`$ has finite total mass by [part 5 of cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md). The integrability assertion also requires measurability. The cone vector is Bochner integrable and hence almost everywhere strongly measurable by integrability of the cone integrand, and the evaluation $`(h,v)\mapsto\mathcal L_h(v)`$ is continuous by continuity of the pair Weil representation and continuity of integration against the fixed named vector and of the theta functional. These facts give the required almost everywhere strong measurability on the product.

For the pointwise calculation, put $`x=au`$. Factor the compact element $`k_0`$ into its finite and infinite parts. The finite part fixes $`f'`$ because [integral finite unitary elements fix the rank-twisted standard row datum](grh_pair_weil_std_row_datum_eq_self.md), since $`MI'_A`$ is integral by the block identities and closure of integral matrices under products. By [equivariance of Heisenberg integration for the right archimedean factor](grh_pair_weil_integrated_right.md), the infinite part moves the real vector to $`v_{k_0}=\omega^\infty_{|n'|/2-\mu,0}(1,(k_0)_\infty)v'`$. This weight follows from the inverse-character and rank-twist weight laws. Now [Levi equivariance of the two line terms](grh_line_term_pair_weil_levi.md) applies under the assumed disjunction on $`u`$. The rank-twist identity for the splitting gives the required larger characters, and [the identification of the space character of an even-rank twist with base change](grh_space_char_rank_twist.md) identifies the space character in the denominator of that formula with $`\Psi^{-1}`$ because $`N`$ is even. With $`b_\delta=0`$ in the true model and $`b_\delta=1`$ in the false model, its scalar is therefore $`|u|^{R+1}\Psi(x)|x|^{-d-b_\delta}`$. Its line argument is $`\epsilon j_\delta(x)`$. The Gauss-sum formula now gives, with $`w=\epsilon j_\delta(x)\xi_{\mathcal W}^{-1}`$,
```math
T_\delta(\epsilon;p)=|u|^{R+1}\Psi(x)|x|^{-d-b_\delta}\ell_\delta G_0 f_\varpi(w_f)\,\mathcal L_h\bigl(L^\delta_{A,X,\infty}(w_\infty)v_{k_0}\bigr).
```
This formula also holds at $`\epsilon=0`$, where $`f_\varpi(0)=0`$ because the character is read on a nonempty product of local fields. Thus the zero scalar can be inserted in, or removed from, either rational sum without changing its totalized value. [Poisson summation for the two line terms](grh_tsum_line_term.md) then permits the use of $`T_\delta`$ for either model in $`\Theta_0`$.

For $`\epsilon\in E^\times`$ change variables to the infinite and finite components $`(y_\infty,y_f)`$ of
```math
 y=\epsilon j_\delta(au)K^{-1}.
```
In these coordinates $`w_\infty=y_\infty`$ and $`w_f=y_fc^{-1}`$, so $`f_\varpi(w_f)=f_1(y_f)`$. For a real parameter $`a_0\ge1`$, the factors $`|a|^{R+1}|u|^{R+1}|x|^{-d-b_\delta}|x|^{\tau_\delta(a_0)}`$ in the twisted summand combine to $`|j_\delta(x)|^{a_0}`$. In the true model the exponent of $`|x|`$ is $`a_0`$, and in the false model it is $`-a_0`$. The base-change character satisfies $`\Psi(j_\delta(x))=\Psi(x)`$ since $`j_\delta`$ preserves the ratio $`x/\bar x`$. The product formula for principal ideles and triviality of $`\Psi`$ on principal ideles give
```math
 \Psi(x)|j_\delta(x)|^{a_0}=\Psi(yK)|yK|^{a_0}.
```
Splitting the right side into its constant, infinite, and finite factors gives the required factorization. Specifically, the archimedean component of the base change of a character of weight $`\mu`$ gives the phase $`\prod_{w\mid\infty}(y_w/|y_w|)^{2\mu(w)}`$. The infinite modulus factor is $`(\prod_{w\mid\infty}|y_w|^2)^{a_0}`$. They multiply the slice in exactly $`Z_\delta(a_0;h,k_0,y_\infty)`$ by linearity. The full twisted summand is thus
```math
\ell_\delta G_0\Psi(K)|K|^{a_0}\,Z_\delta(a_0;h,k_0,y_\infty)\,f_1(y_f)\Psi_f(y_f)|y_f|_f^{a_0}.
```

The change of variables is measure preserving from the product with counting measure on the rational scalar to the product with the two Haar factors. More explicitly, reindex the principal ideles by $`\epsilon\mapsto j_\delta^{-1}(\epsilon)`$. Then the change in the idele variable is multiplication of the quotient representative by this principal idele, translation by $`u\,j_\delta^{-1}(K^{-1})`$, and application of $`j_\delta`$ followed by the infinite–finite decomposition. The first map transports the quotient-integration measure times counting measure to idele Haar measure by the unfolding of the orbit measure. The translation preserves Haar measure since the idele group is abelian, and the last map gives the product by the choice of $`\rho_\delta`$. The $`h`$ and $`k_0`$ coordinates are unchanged. For $`a_0>1`$ both variable factors in the displayed factorization are integrable by the preceding bounds and the Tate formula. Fubini for the transported product therefore applies. Using the identification of a counting-measure integral with the unordered sum, it gives both integrability of $`\Theta_{\tau_\delta(a_0)}`$ and the identity
```math
\int\Theta_{\tau_\delta(a_0)}\,dm=
 \ell_\delta G_0\Psi(K)|K|^{a_0}L_{\mathfrak c}(a_0)\eta_\delta\int Z_\delta(a_0).
```
The last integral here and below is against $`\mu_V\otimes\eta_{K'}\otimes\eta_{T_\infty}`$.

To evaluate at $`a_0=k`$, use the integrability just proved at $`a_0=k+1`$ in both models. The two exponents $`\tau_{\mathrm{false}}(k+1)`$ and $`\tau_{\mathrm{true}}(k+1)`$ enclose zero and contain $`\tau_\beta([1,k+1])`$ in their closed interval. Apply integrability and continuity of a Mellin integral on a strip to $`\Theta_b`$ with positive measurable base $`|au|`$. This proves integrability at zero and continuity of the integral on that interval. The same theorem gives continuity of $`a_0\mapsto\int Z_\beta(a_0)`$ on $`[1,k+1]`$. Its base is the positive infinite idele modulus, and its endpoint integrability follows from the bound on $`Z_\beta`$ at $`1`$ and $`k+1`$. To obtain continuity of $`L_{\mathfrak c}`$ on $`[1,\infty)`$, apply [holomorphy and nonvanishing of partial Hecke](../library/lang_algebraic_number_theory/assets/lib_hecke_l_nonvanishing_re_ge_one.md) $`L`$-functions on $`\mathrm{Re}s\ge1`$ to the unitary Hecke character $`\Psi=\mathrm{BC}(\nu)`$ on $`\mathbb A^\times/E^\times`$ with the finite excluded set $`S'=V_E^\infty\cup S\cup\bar S`$. This set contains every archimedean place and every finite place at which $`\Psi`$ is ramified: if $`v\notin S\cup\bar S`$ is finite and $`u\in\mathcal O_{E_v}^\times`$ is viewed as an idele supported at $`v`$, then $`u/\bar u\in U(1)(\mathbb A)`$ has archimedean components $`1`$ and integral finite part supported at $`\{v,\bar v\}`$, where $`\psi_v=\psi_{\bar v}=1`$, so the weight formula gives $`\Psi(u)=\nu(u/\bar u)=1`$. Moreover, $`\Psi`$ is not of the form $`x\mapsto|x|_{\mathbb A}^{i\tau}`$ for any $`\tau\in\mathbb R`$: choosing an infinite place $`w\in V_E^\infty`$ (which exists as $`E`$ is a number field) and an idele $`x`$ with unit-circle component $`y_w\in\mathbb C`$ ($`|y_w|=1`$) at $`w`$ and $`1`$ elsewhere gives $`\Psi(x)=y_w^{2\mu(w)}`$, which is nontrivial on the unit circle because $`\mu(w)>0`$, whereas $`|x|_{\mathbb A}=1`$ so every character $`|\cdot|_{\mathbb A}^{i\tau}`$ is trivial there. Part 1 of the cited theorem therefore shows that the partial Hecke $`L`$-function $`L_{S'}(\cdot,\Psi)`$ is holomorphic, hence continuous, on $`\mathrm{Re}s\ge1`$. Since the finite places outside $`S'`$ are precisely those outside $`S\cup\bar S`$, $`L_{S'}(\cdot,\Psi)`$ has the same finite Euler product as $`L_{\mathfrak c}`$ on $`(1,\infty)`$; because $`L_{\mathfrak c}`$ uses the right-hand limit extension at $`1`$, it agrees with $`L_{S'}(\cdot,\Psi)`$ on $`[1,\infty)`$ and is therefore continuous on $`[1,\infty)`$. Both sides of the identity therefore extend continuously from $`(1,k+1]`$ to $`[1,k+1]`$. At $`k`$ the Mellin exponent is zero, so this also covers the boundary case $`k=1`$.

Apply the unfolding identity and multiply the last evaluation at $`k`$ by $`c_0`$. Fubini and commutation of the Bochner integral with each continuous linear functional $`\mathcal L_h`$ give
```math
\int Z_\beta(k)=\theta^{\mathrm{lg}}_{\mathfrak c}\left(\int_{K'\times T_\infty}F^{\mathrm{cone}}_{\beta,k}(v';\cdot\,),\,D\right)(g),
```
where the vector integral uses the stated product Haar measure and the theta integral is for the spaces $`W,V`$. Indeed, after commuting $`\mathcal L_h`$ with the cone integral, its defining evaluation is the smaller pair theta kernel, and the remaining integral in $`h`$ is precisely the smaller theta integral. This proves the constant-term identity with the chosen $`\gamma`$.

Finally, positivity of the normalized product of partial Hecke $`L`$-values and $`P_{\mathfrak c}(0)=1`$ give $`P_{\mathfrak c}(k)>0`$. In particular $`L_{\mathfrak c}(k)\ne0`$. This proves $`\gamma\ne0`$, using $`c_0\ne0`$, $`\ell_\beta\ne0`$, $`|G_0|^2=Q_S^{-1}`$, $`\eta_\beta\ne0`$, and positivity of the idele modulus. Since $`\Psi(K)`$ has modulus one and $`|K|=Q_S|\xi_{\mathcal W}|`$, the formula for $`\gamma`$ gives
```math
|\gamma|^2=CQ_S^{2k-1}|L_{\mathfrak c}(k)|^2.
```
The inclusive finite product gives $`P_{\mathfrak c}(k)/P_{\mathfrak c}(k-1)=Q_S^{2k-1}|L_{\mathfrak c}(k)|^2`$, since $`k^2-(k-1)^2=2k-1`$. When $`e\ge0`$, the ratio $`\Pi_{\mathfrak c}(e+1)/\Pi_{\mathfrak c}(e)`$ is this ratio with $`k=e+1`$. When $`e<0`$, the reciprocal convention gives the same ratio with $`k=-e`$, including $`e=-1`$ since $`P_{\mathfrak c}(0)=1`$. Multiplying by $`\Pi_{\mathfrak c}(e)`$ proves the norm identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean#L63-L165)

```lean
/-- Removing a plane, large side: for standard data, the constant term along A of the theta
integral for (W′, V′) is γ times that for (W, V) with a cone integral as real datum, where
|γ|²Π(e) = CΠ(e+1), e = rk V − rk W/2, C free of 𝔠.

Known result: Tower property: constant term of a theta lift along an isotropic line. -/
lemma exists_constant_term_thetaLarge {b} [Fintype b] σ' (σ : b ⊕ r ≃ n) (hn : 2 ∣ card n) μ : ∃ β,
  ∃ z ≥ 1, ∃ C, ∀ 𝔠 : SplitTameChar E μ, ∃ γ ≠ 0, ‖γ‖ ^ 2 * lValueProdInt 𝔠 (card r - card n / 2) =
  C * lValueProdInt 𝔠 (card r - card n / 2 + 1) ∧ ∀ v', IsRapidDatum v' → ∀ s, IsIntMatrix O s →
  ∀ u g, u = 1 ∨ card r = card n → ∫ q, thetaLarge W' V' 𝔠 v' (stdRowDatum σ' 𝔠.χ (s *
  (adaptedFrame 𝔠.readsAt A).I')) (lineRadical A q * A.levi (.scalar _ u, g)) ∂radicalMeasure = γ
  * thetaLarge W V 𝔠 (haar.prod haar)[coneIntegrand A X μ β z v'] (stdRowDatum σ 𝔠.χ s) g := by
  obtain ⟨a, ⟨d, hc⟩, β, z, hz⟩ := @measurePreserving_prodAssoc, id hn, (Int.rec (⟨true, ·, rfl⟩)
    (⟨false, ·, by lia⟩) : ∀ e, ∃ β, ∃ z : ℕ, e = _root_.cond β ↑z (-↑z - 1)) (card r - card n / 2)
  let τ (β : Bool) x : ℝ := d - card r + ite β (x - 1) (-x)
  obtain ⟨⟨c₁, _, H₁⟩, ⟨l, H₃⟩, e, k, k'⟩ := exists_unfold_constant_term A X,
    exists_lineTerm_localDatum A σ' σ X,
    show τ β z.succ = 0 ∧ (1 : ℝ) ≤ z.succ ∧ (1 : ℝ) < z.succ + 1 by norm_cast +zetaDelta +beta; lia
  let j β : (𝔸 E)ˣ ≃ₜ* _ := _root_.cond β (.refl _)
    ⟨.inv _ * starMulAut, continuous_star.inv, continuous_inv.star⟩
  let ε β := (j β).trans {MulEquiv.prodUnits, Homeomorph.prodUnits with}
  choose ρ _ hε using fun β ↦ (⟨_, .nnreal_smul haar (haarScalarFactor_pos_of_isHaarMeasure
    ..).ne', by fun_prop, (isMulLeftInvariant_eq_smul ..).trans (prod_smul_right _).symm⟩ :
    ∃ ρ, IsHaarMeasure ρ ∧ MeasurePreserving (ε β) haar (haar.prod ρ))
  let η β := (ρ β).real (@idelesUnitOff E _ _ ∅ ∩ univ)
  refine ⟨β, _, k, ‖c₁ * η β * (l β).1 * ideleAbs (scaleIdele E) ^ z.succ‖ ^ 2, fun 𝔠 ↦ ?_⟩
  obtain ⟨i, q, ⟨γ, hγ, H₃⟩, w, c, d₁, d₂, d₃ : ideleAbs (finIdeleIncl c)⁻¹ = _⟩ :=
    𝔠.hasWeight.isHeckeOfType, 𝔠.readsAt, H₃ 𝔠.readsAt
    𝔠.tameLocalChar, (lValueProdInt_pos 𝔠 z.succ).ne', exists_idele_star_eq_unif 𝔠
  set N := adaptedFrame q A
  let K := finIdeleIncl c⁻¹ * scaleIdele E
  let R β (s : ℝ) := l β * γ * 𝔠.ν.baseChange.1 K * (ideleAbs K ^ s :)
  let f p a := ite (idem (conjClosure 𝔠.S)ᶜ * a ∈ Ô E)
    (invOnUnits 𝔠.χ (evalPlaces _ a) / invOnUnits 𝔠.χ (evalPlaces _ (star a) * p)) 0
  -- Tate's integral at the finite places
  choose U M Y using fun β ↦ i.tate_integral (conjClosure 𝔠.S) (f 1 ·) _ (ρ β) isOpen_univ ⟨⟩ (by
    unfold f; simp +contextual [invOnUnits, ↓isIntegralUnit_iff_v_eq_one, or_imp, idem_mul_mem_Ô,
      star_involutive.surjective.forall (p := (star · ∈ _ → _))])
    (by unfold f; simp +contextual [div_mul_eq_mul_div, 𝔠.invOnUnits_mul_div_star, idem_mul_mem_Ô])
    (by unfold f; simp +contextual [mem_Ô, evalPlaces, RingHom.pi, ↓idem_mul_mem_Ô])
  constructor
  refine (fun h ↦ ⟨fun e ↦ U β (by simpa [(lValueProdInt_pos ..).ne', η, *] using h.1), h⟩)
    (.symm ⟨fun v hv s hs u g hu ↦ .trans (integral_thetaIntegral_lineRadical A _ _
    (q.isTargetBounded hv (stdRowDatum_mem ..)) _) (H₁ _ _ _ _ |> fun H ↦ And.elim
    (H (by simp [rankTwist_eq_mul_of_splitting A, constTermAt_zero, A.sourceTerm_levi,
    (by simpa [localDatum, ← Pi.zero_def] using (q.sourceTerm_localDatum A V' (G := 0)
    (stdRowDatum_mem σ' 𝔠.χ (s := s * N.I')) 0 v fun w k ↦ by_contra fun h ↦ by
    simpa [k, IntegralFrame.blocks_spec, N] using congr(N.K' *
      $((isPrimitiveMatrix_of_stdColDatum_ne_zero .one _ (.trans_eq h (ite_self
    0))).2.choose_spec.2) * N.K)) :)]) · |>.trans) ?_), ?_⟩)
  extract_lets F T Θ₀ m at H
  let L h := θ _ ∘L pairWeil W V (rankTwist 𝔠.ν⁻¹ n) (rankTwist 𝔠.ν⁻¹ n) (g,
    h) ∘L (integrated _).flip (namedVector W V (stdRowDatum σ 𝔠.χ s) q)
  have key β ξ p : T β ξ p = θ _ _ := rfl
  simp_rw [F, (by simp : ∀ (x : G E s') (y k : G E t'), (x, y * k) = (x, y) * ((1, k.1, 1) * (1,
    ↑k.2))), ← rep_apply_apply, pairWeil_stdRowDatum_eq_self _ (hs.mul N.blocks_spec.2.1) (_ :
    maxCompact ..).2.2 rfl, pairWeil_integrated_right, rankTwist_eq_mul_of_splitting A, card_unit,
    pow_one, lineTerm_pairWeil_levi A X hu, spaceChar_rankTwist hn, H₃] at key
  let J β : _ ≃ principalAdeleUnits E := (_root_.cond β 1 (.inv _ * starMulAut.1)).trans
    (.ofInjective _ (Units.map_injective (@toAdele E ..).injective))
  have P β p : _ = ∑' ξ, T β (toAdele ξ) p := Units.val_injective.tsum_eq fun _ ↦ Ne.isUnit ∘
    mt (by simp [invOnUnits, key, ·])
  let Θ σ p := Θ₀ p * (ideleAbs (p.1.1 * u)).rpow σ
  let Z β x := (L · <| coneIntegrand A X μ β x v ·).uncurry
  have o β : Z β = _ := funext₂ fun x p ↦ (map_smul ..).trans (mul_rotate ..).symm
  have hI β x h : Integrable (Z β x) (V.quotMeasure.prod _)
  · obtain ⟨m, i, -, H⟩ := stdRowDatum_mem σ 𝔠.χ, integrable_coneIntegrand A X μ β h hv
    exact (pairTheta_decay_of_onto W V _ _ _ q.1 (q.isSchwartzBruhat m) (fun _ ↦
      @m.2.2 _) 0).elim fun N ⟨Q, D, b⟩ ↦ (H
      Q).elim fun _ ⟨j, H⟩ ↦ ((j.comp_snd _).norm.const_mul _).mono' ((by simp [L]; fun_prop :
      Continuous (L · ·).uncurry).comp_aestronglyMeasurable₂ (by fun_prop) i.1.comp_snd)
      (.of_forall fun p ↦ (mul_one _).ge.trans ((b _ _ _ ((H _).trans_lt enorm_lt_top).ne).trans
      (by grw +useKAbstract [mul_right_comm, le_abs_self (D * _), H, toReal_enorm]; simp)))
  have B β s h : Integrable (Θ (τ β s)) m ∧ m[Θ (τ β s)] =
      R β s * (𝔠.ν.L 𝔠.S s * η β) * (V.quotMeasure.prod (haar.prod haar))[Z β s]
  · refine (?_ : _ = Θ _) ▸ ((((a ..).prod (.id _)).comp ((a ..).symm.comp (.comp (.prod (.id _)
         ((hε β).comp (measurePreserving_orbitMeasure.mul_right _ (u / (j β).symm K)))) ((a ..).comp
      ((measurePreserving_swap.comp (a ..)).prod (.id _)))))).fubini ((hI β s h.le).mul_prod ((M β s
      h).const_mul _))).imp (·.integral_prod_left)
      (by erw [·, ← Y β s h, mul_comm, ← integral_const_mul, ← integral_prod_mul])
    simp_rw [Θ, Θ₀, fun p ↦ (P _ p).trans (.trans ((tsum_lineTerm A X β).1 _) (P β p).symm), ←
      tsum_mul_left, ← tsum_mul_right, integral_count_eq_tsum, ← (J β).tsum_eq]
    congr! with ⟨⟨a⟩⟩ ξ; simp [MeasurableEquiv.prodAssoc, -map_mul]
    have e : toAdele ξ.1 = j β (J β ξ) := β.rec (eq_star_of_eq_star (star_toAdele _).symm) rfl
    generalize h : ε _ _ = y; rw [(by rw [← h, (Units.ext (Prod.fst_mul_snd _) : (ε β _).1.map
      (.inl ..) * finIdeleIncl (ε β _).2 = j β _)]; simp [Subgroup.smul_def, mul_assoc, K] : a =
      (j β).symm ((j β (J β ξ))⁻¹ * (y.1.map (.inl ..) * finIdeleIncl y.2 * finIdeleIncl c⁻¹ *
      scaleIdele E)) * u⁻¹), (β.rec rfl rfl : ⇑(j β).symm = _root_.cond β id star⁻¹)]
    have a a : ite .. = _ := show f ϖ.1 a = f 1 (a * c) by unfold f; simp +contextual [d₁, d₂,
      idem_mul_mem_Ô, (funext (d₁ _ <| 𝔠.star_notMem _ ·.2) : evalPlaces _ _ = 1)]
    cases β <;> simp [↓a, (congrArg _ (Units.ext e)).symm.trans (ideleAbs_toAdele ξ), e, key, o, hc,
      L, τ, R, K, pow_mul, fun x ↦ (congr(𝔠.ν.1 ⟨$(by simp [mul_comm]), _⟩) :
      𝔠.ν.baseChange.1 (star x) = 𝔠.ν.baseChange.1 x⁻¹), pow_add, 𝔠.hasWeight.baseChange_apply_inf,
      HeckeChar.finPart, finIdeleAbs, mul_pow, rpow_add, rpow_sub, inv_rpow, rpow_neg,
      mul_rpow, ← ofReal_pow, 𝔠.ν.baseChange.2 _ ⟨_, e⟩] <;> field (disch := simp [rpow_def_of_pos])
  have I := mellin_analytic_on_strip (by simp) (by fun_prop) (B false _ k').1.2 (B true _ k').1
  obtain ⟨a, a'⟩ := I.1 0 (by clear * - e; grind), EqOn.of_subset_closure (B β · ·.1 |>.2)
    (I.2.1.comp (by unfold τ; split <;> fun_prop) fun _ ↦ by clear * -; grind) (.mul (.mul (by
    fun_prop (disch := simp)) (((i.exists_hasPrimeDensity (by simp [Finite.star]) (i.ne_one (by simp
               [↓funext_iff, (𝔠.weight_pos _).ne']))).1.mono fun _ ↦ (·.1)).mul_const _)) (o β ▸
    (mellin_analytic_on_strip (by simp)
    (continuous_ideleAbs.comp (.units_map _ (.prodMk_left _))).snd'.snd'.measurable (o β ▸ hI β 1
    le_rfl).2 (o β ▸ hI β _ k'.le)).2.1)) Ioc_subset_Icc_self (by simp) ⟨k, by simp⟩
  simp [e, Θ] at a a'
  use a; erw [a', ← mul_assoc, integral_prod _ (hI β _ k)]
  rcongr; exact (L _).integral_comp_comm (integrable_coneIntegrand _ _ _ β k hv).1
  cases β <;> simp [hz, mul_pow, lValueProdInt, lValueProd, add_comm (1 : ℤ), R, K, d₃,
    Finset.prod_Icc_succ_top, ↓neg_add', ↓finprod_mem_coe_finset, card_ResField, ← 𝔠.S.prod_attach,
    hγ, TameLocalChar.ResidueRing, Nat.card_pi] at w ⊢ <;> field (disch := simp [w])
```
