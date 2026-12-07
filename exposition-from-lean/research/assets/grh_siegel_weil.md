---
type: lemma
title: "Siegel–Weil formula in the convergent range, with summable zero-term functionals"
status: draft
source:
  kind: note
depends_on: [grh_theta_normalised_torus_le, grh_gap_zero_term_congr, grh_gap_source_term_levi, grh_theta_integral_pair_weil, grh_gap_hom_source_zero_term_pair_weil, grh_splitting_iwasawa, grh_continuous_pair_weil, grh_minkowski_second, grh_exists_has_fund_domain_to_adele, grh_space_witt, grh_pair_weil_of_mem_gamma, grh_zero_term_apply, grh_exists_splitting, grh_gap_exists_is_adapted_and_frame_eq, grh_gap_mixed_term_omega_vac_elem, grh_gap_zero_term_omega, grh_theta_vac_elem_eq_prod_line_theta, grh_hecke_transfer_of_equivariant, grh_hecke_poly_op_eq_sum, grh_q_binomial_submodule, grh_proj_on_vac_elem, grh_omega_name_on, grh_name_box_indicator, grh_gap_omega_name_of_is_mixed_law, grh_ext_integrated, lib_degree_one_primes_density_one, grh_is_split_of_q_prime, grh_proj_on_fin_heis_op, grh_proj_on_integrated, grh_space_theta_apply, grh_space_theta_u3f1, grh_is_theta_functional_raw_theta, grh_theta_eq_raw_theta]
uses_definitions: [grh_weil_data, grh_space_2, grh_space_hom, grh_splitting, grh_std_space_2, grh_splitting_zero_term, grh_space_theta, grh_pair_weil, grh_upsilon_u1, grh_space_quot_measure, grh_dyadic_diag, grh_splitting_levi, grh_name, grh_proj_on, grh_is_schwartz_bruhat_2, grh_chi_adelic, grh_det_on_2, grh_basic_coset_rep, grh_frame_at, grh_is_ortho_integral, grh_fin_frame_vector, grh_fin_vec_2, grh_fin_heis_op, grh_integrated, grh_poly_vector, grh_space_omega, grh_adelic_heis, grh_vac_elem, grh_heis_rep, grh_splitting_comp, grh_raw_theta, grh_dual_frame, grh_a, grh_cm_type_2, grh_pair_theta_ker, grh_to_adele_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "siegel_weil"
  module: "Lib.SiegelWeil.Formula.SiegelWeilFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Formula/SiegelWeilFormula.lean"
  lines: "20-109"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m,p`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$ be sign functions, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,t)`$.

**Lagrangians and complete splittings.** A *Lagrangian* of $`S`$ is an $`E`$-subspace $`L\subseteq E^n`$ such that, for every $`y\in E^n`$, $`y\in L`$ if and only if $`x^*J_Sy=0`$ for all $`x\in L`$. A *complete splitting* of $`S`$ indexed by a finite set $`q`$ is a [splitting](../definitions/grh_splitting.md) of $`S`$ relative to the [standard space](../definitions/grh_std_space_2.md) $`I_\varnothing`$ on the empty index set, indexed by $`q`$: matrices $`k,l\in E^{n\times q}`$ (and the empty matrix) with $`k^*J_Sk=l^*J_Sl=0`$, $`l^*J_Sk=1_q`$ and $`|n|=2|q|`$. Its Lagrangian is the column span $`kE^q`$. For every Lagrangian $`L`$ of $`S`$ fix, by a choice made once and for all, a natural number $`r_L`$ and a complete splitting $`P_L=(k_L,l_L)`$ of $`S`$ indexed by $`\{1,\dots,r_L\}`$ whose Lagrangian is $`L`$.

**Zero terms.** For a Lagrangian $`L`$ let $`P_L^T`$ be the splitting of the [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(S,T)`$ relative to $`\mathrm{Hom}(I_\varnothing,T)`$, indexed by $`m\times\{1,\dots,r_L\}`$, with matrices

```math
J_T^{-1}\otimes(k_L^*J_S)^{\mathsf T},\qquad 1\otimes(l_L^*J_S)^{\mathsf T},
```

and the empty matrix. The *zero term* along $`L`$ is the continuous linear functional

```math
Z_L=\theta_{\mathrm{Hom}(I_\varnothing,T)}\circ Z_{P_L^T}\colon\mathcal S(\mathrm{Hom}(S,T))\to\mathbb C,
```

where $`Z_{P_L^T}`$ is the [zero-term operator](../definitions/grh_splitting_zero_term.md) of $`P_L^T`$ and $`\theta_{\mathrm{Hom}(I_\varnothing,T)}`$ is the [theta functional](../definitions/grh_space_theta.md) of the zero-dimensional Hom space $`\mathrm{Hom}(I_\varnothing,T)`$. (This is evaluation at $`0`$ in the mixed model of $`P_L`$.) Write $`\|Z_L\|`$ for its operator norm with respect to the $`L^1`$ norm of the Weil model.

**The Weil representation.** Let $`\upsilon_1`$ be the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md), let $`\omega^{\mathrm{sp}}=\omega^{S,T}_{\upsilon_1^{\lfloor|n|/2\rfloor},1}`$ be the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$ with characters $`\upsilon_1^{\lfloor|n|/2\rfloor}`$ on $`\det h`$ and $`1`$ on $`\det g`$, and let $`\theta`$ be the theta functional of $`\mathrm{Hom}(S,T)`$. Let $`\mu_T`$ be the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G(E,t)`$, and write $`\mu_T(G(E,t))^{\mathbb R}`$ for its total mass read as a real number (with $`\infty`$ read as $`0`$).

Let $`P`$ be a complete splitting of $`S`$ indexed by $`p`$ and assume

```math
2|p|<|m|.
```

Then:

1. the family $`(\|Z_L\|)_L`$, indexed by the set of all Lagrangians $`L`$ of $`S`$, is summable;
2. for every $`f\in\mathcal S(\mathrm{Hom}(S,T))`$ the function $`h\mapsto\theta\bigl(\omega^{\mathrm{sp}}(1,h)f\bigr)`$ is $`\mu_T`$-integrable on $`G(E,t)`$, and

```math
\int_{G(E,t)}\theta\bigl(\omega^{\mathrm{sp}}(1,h)f\bigr)\,d\mu_T(h)=\mu_T(G(E,t))^{\mathbb R}\sum_{L}Z_L(f),
```

the sum running over all Lagrangians $`L`$ of $`S`$.

## Proof

The proof assumes the prerequisites listed below.

The proof first establishes integrability and uniform summable heights, then uses strong induction on the source dimension. The lower-rank formula gives cusp decay; a compact reduction gives global boundedness; an explicit finite Hecke identity, with the vacuum phases evaluated in an adapted mixed model, forces the discrepancy to vanish.


The proof uses the following model definitions: [Weil data](../definitions/grh_weil_data.md), [pointed Hermitian spaces](../definitions/grh_space_2.md), [Hermitian Hom spaces](../definitions/grh_space_hom.md), [splittings](../definitions/grh_splitting.md), [standard spaces](../definitions/grh_std_space_2.md), [zero-term operators](../definitions/grh_splitting_zero_term.md), [theta functionals](../definitions/grh_space_theta.md), [twisted pair Weil representations](../definitions/grh_pair_weil.md), [the restricted splitting character](../definitions/grh_upsilon_u1.md), and [the cutoff-weighted quotient measure](../definitions/grh_space_quot_measure.md). The torus notation additionally uses [dyadic diagonals](../definitions/grh_dyadic_diag.md) and [the Levi homomorphism of a splitting](../definitions/grh_splitting_levi.md).

The proof uses the following analytic and equivariance inputs:

- [An integrable majorant for theta along the normalised torus of a complete splitting](../assets/grh_theta_normalised_torus_le.md), for the same S,T,P and 2|p|<|m|. Its conclusion supplies N uniformly for every x,h,f. This proof assumes that exact conclusion; it does not prove the rational-matrix-count integrability within its proof.
- [Splittings with orthogonal isotropic frames and the same inclusion have the same zero term](../assets/grh_gap_zero_term_congr.md), allowing distinct finite index sets for the isotropic frames.
- [The source mixed term of a Levi element](../assets/grh_gap_source_term_levi.md), specialized to the identity source Levi block and an arbitrary target element h. Its source character is a times $`\upsilon_1`$^{|p|}; taking a=b=1 gives exactly the target's character because |n|=2|p|.
- [Right-translation equivariance of the theta integral under the pair Weil representation](../assets/grh_theta_integral_pair_weil.md), specialized to p=(1,h) and g=1. This identity is necessary because the cutoff-weighted measure on the ambient group must not simply be treated as right Haar measure.

The compact-height and arithmetic arguments also assume the following statements in the forms specified below:

- [Zero term on the source Hom space intertwines the twisted Weil representations](../assets/grh_gap_hom_source_zero_term_pair_weil.md), with complete source splitting, trivial residual group, and a=b=1. This supplies the exact parabolic covariance, including its modulus exponent and a circle-valued scalar.
- [Iwasawa decomposition along a splitting](../assets/grh_splitting_iwasawa.md), with complete splitting and weight zero. This supplies a right compact factor and a frame action, and a radical-times-Levi factorization.
- [Joint continuity of the determinant-twisted Weil representation of a unitary pair](../assets/grh_continuous_pair_weil.md), used only to bound representation operators on a fixed compact group.
- [Adelic Minkowski second theorem over a CM field](../assets/grh_minkowski_second.md), used with index set p. Its determinant-product upper bound and individual column bounds imply compact profile bases by the argument in Part 7; compact profile bases is not separately assumed.
- [A volume-one fundamental domain for a totally complex number field in its adeles](../assets/grh_exists_has_fund_domain_to_adele.md), used coordinatewise to give a compact cover for adelic matrices modulo rational matrices. Only the existence of its compact cover is needed.
- [Witt’s extension theorem for frames in a Hermitian space with an adelic point](../assets/grh_space_witt.md), used on two injective isotropic frames of equal size.
- [Pullback formula for the Weil representation at rational unitary points](../assets/grh_pair_weil_of_mem_gamma.md), used with a rational source element and identity target element, and [Pointwise formula for the zero term of a splitting](../assets/grh_zero_term_apply.md). Their defining evaluations agree because the Heisenberg operator at zero is identity. Together they give rational transport of zero terms as proved in Part 7.

For a finite index set $`a`$, $`\mathrm{Mat}_a(R)`$ denotes the square matrices indexed by $`a`$ over a ring $`R`$; the analogous notation with two indices denotes rectangular matrices. We write $`\lambda_f`$ for the finite vector embedding of the Weil datum. Additional notation in Parts 10–12 uses the [naming map](../definitions/grh_name.md), [finite-place projection](../definitions/grh_proj_on.md), [Schwartz–Bruhat functions above a set of places](../definitions/grh_is_schwartz_bruhat_2.md), [normalized adelic splitting character](../definitions/grh_chi_adelic.md), [supported determinant idele](../definitions/grh_det_on_2.md), [basic coset representatives](../definitions/grh_basic_coset_rep.md), [adapted frames](../definitions/grh_frame_at.md) with [orthonormal and integral columns](../definitions/grh_is_ortho_integral.md), [finite frame vectors](../definitions/grh_fin_frame_vector.md), [finite vector embedding](../definitions/grh_fin_vec_2.md), [finite Heisenberg operators](../definitions/grh_fin_heis_op.md), [integrated archimedean Heisenberg operators](../definitions/grh_integrated.md), and [polynomial Fock vectors](../definitions/grh_poly_vector.md). The [adelic Weil representation](../definitions/grh_space_omega.md), [adelic Heisenberg datum](../definitions/grh_adelic_heis.md), and [vacuum vector](../definitions/grh_vac_elem.md) use their stated draft model conventions.

### 1. Normalization, integrability, and the bounded theta integral

Set
```math
X=\mathcal S(\mathrm{Hom}(S,T)),\qquad
d=d_\infty,\qquad q=|m|,\qquad
\lambda(x)=2^{dq\sum_{i\in p}x_i},
```
and write
```math
g_x=m_P(\mathrm{diag}(2_\infty^x),1),\qquad
A_x=\lambda(x)^{-1}\omega^{\mathrm{sp}}(g_x,1).
```
The scalar lambda(x) is positive and nonzero. At x=0 the dyadic diagonal is the identity, the Levi map sends identity to identity, and the representation sends identity to the identity operator. Also lambda(0)=1. Therefore A_0=Id_X, with no assumption about the cardinality of p. This is precisely the normalization in the checked majorant statement, not its square or its square root.

Assume the stated majorant and choose its measurable N. Write mu=mu_T. Since its nonnegative extended integral is finite, N is finite almost everywhere. Define a real measurable function n_0 by n_0(h)=N(h) at finite values and n_0(h)=0 where N(h)=infinity. Then
```math
C_N:=\int n_0\,d\mu=\left(\int N\,d\mu\right)^{\mathbb R}<\infty.
```
The exceptional set has measure zero. The orbit maps of the Weil representation and theta are continuous, so each complex scalar function
```math
F_{x,f}(h)=\theta\bigl(\omega^{\mathrm{sp}}(1,h)A_xf\bigr)
```
is measurable, and is strongly measurable because its codomain is the separable Banach space C. The majorant gives the almost-everywhere real inequality
```math
|F_{x,f}(h)|\le n_0(h)\|f\|.
```
The right side has integral C_N||f||. Thus F_{x,f} is integrable for every x,f, uniformly in x. In particular, taking x=0 proves the integrability conclusion of the target for every f, conditionally on the majorant, without first assuming summability of zero terms.

Define
```math
I(f)=\int F_{0,f}(h)\,d\mu(h).
```
For $`f_1,f_2\in X`$ and $`a,b\in\mathbb C`$, the integrand of $`I(af_1+bf_2)`$ is $`aF_{0,f_1}+bF_{0,f_2}`$ by linearity of $`\theta`$ and of the representation operators. Each of these functions is integrable, so linearity of the integral gives $`I(af_1+bf_2)=aI(f_1)+bI(f_2)`$. The integral triangle inequality and the displayed majorant give
```math
|I(f)|\le C_N\|f\|.
```
Consequently I is a continuous complex-linear functional on X, with operator norm at most C_N. Applying the same argument to A_xf and then using the majorant directly, rather than estimating the possibly growing operator norm of A_x, gives |I(A_xf)|<=C_N||f|| for every x. No operator-valued integration or operator-norm measurability claim is needed.

### 2. Independence of a complete splitting and invariance of zero terms

Assume the zero-term congruence and source-Levi prerequisites listed above. Let P and P' be complete splittings with the same Lagrangian L. Every column of k and k' belongs to L, and L is isotropic, so k'^*J_Sk=0. Let Q=P^T and Q'=P'^T be the induced splittings of the Hom space. Their inclusions are both empty. Their isotropic matrices are
```math
K=J_T^{-1}\otimes(k^*J_S)^{\mathsf T},\qquad
K'=J_T^{-1}\otimes(k'^*J_S)^{\mathsf T}.
```
The Gram matrix of the Hom space is J_H=J_T tensor (J_S^{-1})^T. The original Gram matrices are Hermitian: this follows by conjugate-transposing the adelic Gram identity, canceling the invertible frame, and using injectivity of E into its adeles. The same identity gives their invertibility. Kronecker multiplication and conjugate transpose therefore give
```math
K'^*J_HK
=J_T^{-1}\otimes(k^*J_Sk')^{\mathsf T}=0.
```
For example, the second tensor factor is obtained from
```math
\overline{k'^*J_S}\,(J_S^{-1})^{\mathsf T}
(k^*J_S)^{\mathsf T}
=k'^{\mathsf T}J_S^{\mathsf T}(J_S^{-1})^{\mathsf T}
J_S^{\mathsf T}\bar k
=(k^*J_Sk')^{\mathsf T}.
```
Thus Q,Q' meet exactly the two hypotheses of zero-term congruence, even if their isotropic frames are indexed by different finite sets. It follows that Z_Q=Z_Q'. Composing with the same zero-dimensional theta functional proves that Z_L may be evaluated using any complete splitting with Lagrangian L, not just the fixed choice in the target.

Now fix any L and use its chosen splitting P_L, whose index set has size r_L. Its dimension identity gives |n|=2r_L and hence floor(|n|/2)=r_L. Specialize the source-Levi identity to a=b=1, the identity GL block, the identity complement element, and x=0, while retaining an arbitrary h in G(E,t). Its source representation is then exactly omega^sp. The determinant character at 1 and the modulus at 1 are both 1, and h^{-1}0=0. The complementary Hom space is Hom($`I_\varnothing`$,T), which has zero dimension. Its pair representation with a=b=1 is the identity: its Hom-group element is the unique element of the zero-dimensional unitary group, and both determinant character factors are 1. The identity therefore reduces to
```math
Z_{P_L^T}\bigl(\omega^{\mathrm{sp}}(1,h)f\bigr)
=Z_{P_L^T}f.
```
At x=0 the Heisenberg operator occurring in the source mixed term is the identity, so this specialization is an equality of the zero-term operators themselves. Composing with theta gives
```math
Z_L\bigl(\omega^{\mathrm{sp}}(1,h)f\bigr)=Z_L(f).
```
This proves invariance separately for each L; there is no reindexing of an infinite sum in this step.

### 3. Invariance of the integral

Assume additionally the checked theta-integral equivariance statement. Use its characters alpha=$`\upsilon_1`$^{floor(|n|/2)} and beta=1, and its element p=(1,h_0), with g=1. In that statement I_u(g) denotes a function on the source group, whereas I defined in Part 1 is its value at g=1. Its conclusion is exactly
```math
I\bigl(\omega^{\mathrm{sp}}(1,h_0)f\bigr)=I(f).
```
Every integral here is an actual integrable integral by Part 1. This argument does not assert that the density defining mu_T is itself invariant under right translation. That assertion would be unjustified for a cutoff-weighted measure on the ambient group.

### 4. Empty cases and the real total-mass convention

If n is empty, E^n is the zero vector space and has exactly one subspace, L=0, which is its only Lagrangian. A complete splitting then has |p|=0 by |n|=2|p|. The same applies to the chosen complete splitting for L. Both Hom(S,T) and Hom($`I_\varnothing`$,T) are zero-dimensional pointed spaces, canonically identified by their unique coordinate bijection. The defining quotient in their zero-term operator is the one-point additive quotient. It has Haar probability measure of mass 1. Hence the defining zero-term formula is Z_{P_L^T}f=f, and therefore Z_L(f)=theta(f). This equality uses only identity on the zero-dimensional model; a separate numerical normalization of theta is unnecessary.

The family of operator norms thus has one member, the finite number ||theta||, and is summable. Also omega^sp(1,h) is identity for every h: the exponent floor(|n|/2) is zero, the other twisting character is 1, and the zero-dimensional Hom-group action is identity. The integrand is the constant c=theta(f). It is integrable by Part 1. If c=0 its integral and the required right-hand side both vanish, regardless of the total mass. If c is nonzero, integrability of this constant implies |c|mu(G(E,t))<infinity and therefore mu(G(E,t))<infinity. The integral is then exactly mu(G(E,t))^R c by the integral formula for constants on a finite measure space. This proves the formula in both cases, with precisely the convention that infinite mass read in R is 0.

There are no remaining cases with empty target index set: 2|p|<|m| rules out |m|=0. Nor can p be empty with nonempty n, because |n|=2|p|. The datum f=0 is already covered by linearity and does not require dividing by its norm.

### 5. The summable-height reduction and discrepancy

We use the following uniform summable-height estimate, proved in Part 7: there exists a nonnegative real family c_L such that
```math
\sum_L c_L<\infty,\qquad
\|Z_L\circ A_x\|\le c_L\quad\text{for every }x,L.
\qquad\text{(H)}
```
We first give its functional-analytic consequences; its arithmetic proof follows in Parts 6–7.

Since A_0=Id, (H) gives ||Z_L||<=c_L. Thus the family Z_L is absolutely summable in the Banach dual X*. To see the convergence directly, let F,F' be finite sets of Lagrangians containing a common finite set F_0. The norm of the difference of their partial sums is at most the sum of c_L outside F_0, which tends to 0 as F_0 increases. Completeness of X* gives a limit
```math
\mathcal E=\sum_L Z_L\in X^*,\qquad
\|\mathcal E\|\le\sum_L c_L.
```
The same finite-tail estimate gives $`\sum_L`$||Z_L||<infinity, which is the exact part 1 of the target. For any f, the finite partial sums evaluated at f converge to $`\mathcal E`$(f), because evaluation at f has operator norm at most ||f||. Moreover
```math
\sum_L|Z_L(f)|\le\|f\|\sum_L\|Z_L\|<\infty,
\qquad
\mathcal E(f)=\sum_L Z_L(f).
```
This justifies evaluation of the operator-valued sum and every splitting of the scalar series into a subset and its complement. A bijection of Lagrangians preserves the finite-subset net and hence preserves this sum. No countability assumption on the entire Lagrangian set is required; finite total c_L implies that the indices with c_L>0 form a countable union of finite sets.

More generally, if C is any norm-bounded set of data, choose R>=sup_{f in C}||f||. Then (H) gives
```math
\sup_{x,\ f\in C}\sum_{L\notin F}|Z_L(A_xf)|
\le R\sum_{L\notin F}c_L\longrightarrow0.
```
This supplies uniform tail control for the future cusp argument. If individual terms indexed by L in some subset tend uniformly to zero for f in C along the required filter, the sum tends uniformly to zero too: first choose F with the displayed tail less than epsilon/2, then make the finitely many terms in F less than epsilon/(2 max(1,|F|)). This elementary argument is the needed series dominated convergence, including when the subset or its complement is empty.

Put M=mu_T(G(E,t))^R, exactly as defined in the target; M is a finite nonnegative real number even when the extended mass is infinite. Define
```math
\ell=M\mathcal E-I\in X^*.
```
The estimates above and Part 1 give
```math
\|\ell\|\le M\sum_L c_L+C_N,
\qquad
\ell(f)=M\sum_L Z_L(f)
-\int\theta(\omega^{\mathrm{sp}}(1,h)f)\,d\mu_T(h).
```
Under the conditional invariance inputs in Part 2–3, every Z_L and I is target-invariant. Passing to the convergent series yields ell(omega^sp(1,h)f)=ell(f). For nonempty source, it remains to prove ell=0; Parts 8–12 do this by induction, cusp decay, and a finite Hecke relation.

### 6. Parabolic covariance and the compact height estimate

Here and below write D_z=diag(2_infinity^z), for an integer vector z, and r=|p|. Write k,l for the adelic frames of P and C_k,C_l for their coordinate matrices, so
```math
C_k k=C_l l=1,\quad C_k l=C_l k=0,\quad
kC_k+lC_l=1,\quad m_P(a,1)=kaC_k+l(a^{-1})^*C_l.
```
These follow by multiplying the Gram relations of a complete splitting: in its basis (l,k), the Gram matrix has off-diagonal blocks 1 and diagonal blocks 0. Thus (l,k) is invertible and its inverse has rows (C_l,C_k). Use primes for the corresponding data of P'. In the following argument k and k' can have different finite index sets; the rectangular blocks have the indicated frame dimensions.

First suppose b is in the stabilizer of the frame k', with bk'=k'a for an adelic invertible a. The source-Hom covariance prerequisite, with complete splitting P', has no residual coordinates. Its residual representation is identity, its character exponent is |p'|=floor(|n|/2), and its character scalar has absolute value 1. Composing the stated identity with the zero-dimensional theta functional and using Part 2 therefore gives the exact norm identity
```math
|Z_{L_{P'}}(\omega^{\mathrm{sp}}(b,1)v)|
=|\det a|_{\mathbb A}^{q/2}|Z_{L_{P'}}(v)|.
\qquad\text{(6.1)}
```
In particular this also holds when v=omega^sp(b',1)f. No assertion that the character scalar equals 1 is needed.

We will use an elementary bound on determinants in an additive compact set. If B is compact in $`\mathrm{Mat}_j`$(A_E), there are a positive integer h and R>=1 such that every entry of every matrix in B has infinite components of absolute value at most R, and finite component in h^{-1}$`\widehat{\mathcal O}_E`$. To see the latter assertion, the sets h^{-1}$`\widehat{\mathcal O}_E`$, as h ranges over positive integers, cover the finite adele ring and are open; finitely many cover a given compact set, and a common multiple of their denominators works. Determinant expansion puts det B in a set with bounded infinite components and finite component in h^{-j}$`\widehat{\mathcal O}_E`$. Consequently
```math
|\det b|_{\mathbb A}\le B_0\quad(b\in B\cap\mathrm{GL}_j(\mathbb A_E))
\qquad\text{(6.2)}
```
for a fixed B_0>=1: all finite normalized absolute values of an integral finite idele are <=1, and the finite module of h^{-j} is fixed. This proves an upper bound without asserting continuity of the module on the additive adele ring.

Joint continuity of the representation also gives a constant M_K for its operator norms on any compact set K. Indeed, continuity at (b,0) gives a neighborhood U_b of b and $`\delta_b`$>0 on which ||omega(c,1)v||<=1 for ||v||<$`\delta_b`$. Scaling v gives ||omega(c,1)||<=2/$`\delta_b`$ on U_b. A finite subcover of K gives the uniform bound. This applies, in particular, to the inverse of the compact subgroup in the Iwasawa statement. Denote that subgroup by K_max and its uniform operator bound by M_max. Its compactness follows directly from its definition: at infinity it is a closed subgroup of a finite product of ordinary unitary groups; at the finite places it is the closed set of integral matrices satisfying u^*u=1, inside $`\mathrm{Mat}_n`$($`\widehat{\mathcal O}_E`$). Its inverse is u^*, so the group topology recording inverses agrees with this compact matrix realization.

Fix a compact set K and a matrix Z with Zk'=1. For g in K and x,u in N^p satisfying $`ZgkD_x`$=$`ZgkD_u`$, put h=g m_P(D_x,1). Iwasawa for P' gives kappa in K_max and a in GL_{p'}(A_E) such that
```math
h\kappa k'=k'a.
```
Multiplication by Z and the formula for the Levi matrix give
```math
a=ZglD_{-x}^*C_l\kappa k'+ZgkD_uC_k\kappa k'.
\qquad\text{(6.3)}
```
Consider the block matrix, indexed by p' disjoint-union p,
```math
\mathcal B=
\begin{pmatrix}
ZglD_{-x}^*C_l\kappa k'&Zgk\\
-C_k\kappa k'&D_{-u}
\end{pmatrix}.
```
The lower-right block is invertible. Multiplying on the left by the block upper unitriangular matrix with upper-right block -$`ZgkD_u`$ makes the upper-right block zero and changes the upper-left block to the right-hand side of (6.3). Its determinant is 1. Thus
```math
\det\mathcal B=\det(a)\det(D_{-u})
=\det(a)/\det(D_u).
\qquad\text{(6.4)}
```
Both D_{-x} and D_{-u} have archimedean entries in the closed unit disk and finite integral entries, so they range in a fixed additive compact matrix set. Every block of Bcal therefore ranges in a compact set as g,kappa,x,u vary as above. In (6.2) use the compact set of all such block matrices, allowing the two diagonal contractions to vary independently. Equation (6.4) yields
```math
|\det a|_{\mathbb A}
\le B_0 |\det D_u|_{\mathbb A}
=B_0\,2^{2d\sum_i u_i}.
```
Finally h=(h kappa)kappa^{-1}. Apply (6.1), then the operator-norm bound on omega(kappa^{-1},1), then the definition of A_x. The result is
```math
\begin{aligned}
|Z_{L_{P'}}(\omega^{\mathrm{sp}}(g,1)A_xf)|
&\le 2^{-dq\sum_i x_i}|\det a|_{\mathbb A}^{q/2}
\|Z_{L_{P'}}\| M_{\max}\|f\|\\
&\le R\|f\|\,2^{dq(\sum_i u_i-\sum_i x_i)},
\qquad R=B_0^{q/2}\|Z_{L_{P'}}\|M_{\max}.
\end{aligned}
\qquad\text{(6.5)}
```
This proves the compact-height estimate with all constants independent of x,u,g,f. In particular, setting u=x proves a bound independent of x whenever g ranges over a fixed compact set. Setting just one coordinate of u to zero is permitted only when the matrix hypothesis holds; that additional hypothesis is reserved for the later cusp argument.

### 7. Compact parabolic form and a summable uniform height bound

We prove (H), including its arithmetic count. All prerequisites for this paragraph are listed explicitly above. The case r=0 was handled in Part 4, so take r>0.

**Compact profile bases.** We first need a slight strengthening of the compact determinant discussion. For a compact additive matrix set B and epsilon>0, the set of b in GL_r(A_E) with b in B and |det b|_A>=epsilon is contained in a compact subset of GL_r(A_E). Indeed, as in (6.2), the determinant has bounded infinite components and its finite component has bounded denominators. After multiplying the finite determinant by a fixed positive integer, it is integral; the lower module bound implies that its finite module is bounded below. Its ideal therefore has bounded positive integral norm. There are finitely many such ideals: an ideal of index n contains n O_E, and O_E/nO_E is finite, so for each bounded n only finitely many ideals occur. This bounds the denominators of the inverse finite determinant. The lower module bound, together with upper bounds on all remaining factors, also bounds the reciprocal determinant at each infinite place. The adjugate formula now bounds b^{-1} in an additive compact matrix set. The pairs (b,b^{-1}) belong to a compact product, and their closure satisfies bc=cb=1, a closed condition. That closure is a compact subset of GL_r(A_E) in its topology recording both a matrix and its inverse.

Apply the exact adelic Minkowski second theorem to a in GL_p(A_E). Transposing its matrix of row vectors into a column frame, obtain Y in GL_p(E) and z in Z^p such that
```math
B=a^{-1}Y_{\mathbb A}D_{-z}
```
has archimedean entries bounded by 1, finite integral entries, and
```math
|\det a|_{\mathbb A}\,2^{2d\sum_i z_i}\le C_0,
\qquad C_0=(8dr\mathrm{rd}(E))^{dr}>0.
```
The product formula gives |det Y_A|_A=1. Hence |det B|_A>=C_0^{-1}. The preceding compactness argument supplies a single compact M in GL_p(A_E) containing every such B. We have proved the profile factorization
```math
a=Y_{\mathbb A}D_{-z}B^{-1},\qquad B\in M.
\qquad\text{(7.1)}
```
Only this factorization, without any ordering on z, is used below.

**Normal form.** Write $`X_S`$ and $`X_T`$ for the pointed adelic matrices of $`S`$ and $`T`$. Write $`\varepsilon_t`$ for the standard adelic sign form of $`T`$, and define
```math
B_T=(X_T^{-1})^*\varepsilon_t,\qquad B_T^{-1}=\varepsilon_t X_T^*.
```
Thus $`B_T`$ is the [dual adelic frame of the pointed target space](../definitions/grh_dual_frame.md). These formulas give its meaning wherever it occurs below; it is a matrix of the target space, independent of any splitting. Identify a rational isometry delta with its embedded adelic matrix X_S^{-1}$`\delta_{\mathbb A}`$ X_S. In the following formulas delta always has this meaning when multiplied with adelic group elements. Let
```math
n(v)=1-k\,\iota(\jmath^{-1}/2)(v+v^*)C_l,
\qquad v\in\mathrm{Mat}_p(\mathbb A_E).
```
This is the radical element of the Iwasawa statement with empty residual part. The identities C_l k=0 and the Gram identities give
```math
n(v)n(w)=n(v+w),\quad n(v)k=k,\quad
m_P(a,1)n(v)m_P(a,1)^{-1}=n(ava^*).
\qquad\text{(7.2)}
```
The first follows by expanding the product: its quadratic term has the factor C_l k=0. The conjugation identity follows from m_P(a,1)k=ka and C_l m_P(a,1)^{-1}=a^*C_l. The defining unitarity follows since j^*=-j and k is isotropic. For rational v, n(v) is a rational isometry, since conjugation by X_S expresses its formula using the rational matrices k_S,l_S,J_S and j. It depends only on v+v^*.

The compact-cover prerequisite gives a compact set N of adelic p-by-p matrices such that every v has a rational b with v+b_A in N; apply the scalar compact cover independently to the finitely many entries. Increase N to include 0 if necessary.

Fix g and a rational gamma. Iwasawa and (7.1) give
```math
\gamma^{-1}g=n(z)m_P(a,1)\kappa^{-1}
=m_P(Y,1)n(Y^{-1}zY^{-*})m_P(D_{-x},1)
m_P(B^{-1},1)\kappa^{-1}.
```
Here x is the integer vector in (7.1), z is now the unipotent matrix, and kappa belongs to K_max. Choose a rational v with $`\nu=Y^{-1}zY^{-*}-v_{\mathbb A}`$ in N; the sign is immaterial for the compact-cover property. Put
```math
\delta=\gamma m_P(Y,1)n(v),\qquad
\kappa_0=m_P(B^{-1},1)\kappa^{-1}.
```
Both m_P(Y,1) and n(v) are rational, and they stabilize $`kE^p`$. Thus delta is rational, delta($`kE^p`$)=gamma($`kE^p`$), and
```math
g=\delta n(\nu)m_P(D_{-x},1)\kappa_0,
\quad \nu\in N,\quad \kappa_0\in K_0,
\qquad\text{(7.3)}
```
where K_0=m_P(M^{-1},1)K_max^{-1} is compact. In particular (nu, m_P(D_x,1)n(-nu)delta^{-1}g) belongs to the compact product N times K_0. This proves the compact parabolic normal form used here, with a rational change differing from gamma by its parabolic stabilizer.

**Nonnegative heights.** For each L choose a rational isometry $`\gamma_L`$ with $`\gamma_L`$($`kE^p`$)=L. This follows from the exact Witt statement applied to k_S and the chosen k_L, after any bijection of their index sets; their dimensions agree by 2|p|=|n|=2r_L, their Gram matrices are zero, and their left inverses are l_S^*J_S and l_L^*J_S. Apply (7.3) with g=1 and gamma=$`\gamma_L`$. Obtain $`\delta_L`$,nu_L,x(L),kappa_{0,L} with $`\delta_L`$($`kE^p`$)=L and
```math
\delta_L=\kappa_{0,L}^{-1}m_P(D_{x(L)},1)n(-\nu_L).
```
Consequently its rational frame has columns
```math
(\delta_L k_S)_{\mathbb A}
=X_S\kappa_{0,L}^{-1}kD_{x(L)}.
\qquad\text{(7.4)}
```
For each column j the entries of X_S $`\kappa_0`$^{-1}k, for $`\kappa_0`$ in K_0, range in a compact adelic set B_j. There is an integer e_j such that a rational a with 2_infinity^{-v}a in B_j and v<e_j is zero. Indeed, choose a positive integer h clearing all finite denominators of B_j and R bounding its infinite absolute values. Such an a has ha in O_E and every complex embedding bounded by $`hR2^v`$. Choose e_j with $`hR2^{e_j}`$<1. If v<e_j and a is nonzero, its nonzero integer absolute norm is at most ($`hR2^v`$)^{2d}<1, a contradiction. The same e_j works for every entry in the column. Since $`\delta_L`$ k_S has nonzero columns, (7.4) forces x(L)_j>=e_j.

Put e=(e_j) and t(L)=x(L)-e in N^p, and kappa_{1,L}=m_P(D_{-e},1)kappa_{0,L}. The latter ranges over a fixed compact K_1. Equation (7.3), with g=1, becomes
```math
\delta_L^{-1}=n(\nu_L)m_P(D_{-t(L)},1)\kappa_{1,L}.
\qquad\text{(7.5)}
```
Choose b_L in $`\mathrm{Mat}_p`$(E) so that
```math
c_L'=b_{L,\mathbb A}+D_{t(L)}\nu_L D_{t(L)}^*\in N.
```
Use c_L' only for this compact-cover parameter; it is not the scalar majorant c_L in (H). Then (7.2) and (7.5) give
```math
q_L:=n(b_L)m_P(D_{t(L)},1)\delta_L^{-1}
=n(c_L')\kappa_{1,L}\in K_2:=n(N)K_1.
\qquad\text{(7.6)}
```
The set K_2 is compact and is independent of L.

**Rational transport and the decay bound.** Let $`P_\delta`$=(delta k_S,delta l_S) for a rational isometry delta. Its induced Hom isotropic frame in adelic coordinates is
```math
K_{P_\delta^T}=(1_m\otimes\delta^{-\mathsf T})K_{P^T}.
```
For verification, the source coordinate C_l changes to C_l delta^{-1}, and the Hom frame is $`B_T`$^{-1} tensor C_l^T, as follows by substitution in its definition. The rational pullback prerequisite with source element delta^{-1} sends an adelic Hom argument v to (1_m tensor delta^{-T})v. Apply the pointwise zero-term formula at residual coordinate zero. Both integrals have the same parameter quotient A_E^{m times p}/E^{m times p}, the same Haar probability measure, and the arguments agree by the displayed frame identity. Evaluations by theta and raw theta agree since rho(0)=1. Independence of splitting from Part 2 now gives
```math
Z_{\delta(kE^p)}(f)=Z_{kE^p}(\omega^{\mathrm{sp}}(\delta^{-1},1)f).
\qquad\text{(7.7)}
```
This is an equality, including its scalar, for the exact rational pullback prerequisite.

Solve (7.6) for $`\delta_L`$^{-1} and apply (6.1) to its parabolic factor:
```math
\begin{aligned}
|Z_L(A_xf)|
&=|Z_{kE^p}(\omega^{\mathrm{sp}}
(m_P(D_{-t(L)},1)n(-b_L)q_L,1)A_xf)|\\
&=2^{-dq\sum_i t(L)_i}
|Z_{kE^p}(\omega^{\mathrm{sp}}(q_L,1)A_xf)|\\
&\le R_2\,2^{-dq\sum_i t(L)_i}\|f\|.
\end{aligned}
\qquad\text{(7.8)}
```
In the last line use (6.5) for P'=P, Z=C_k, g in K_2, and u=x; its matrix hypothesis is then an identity. The radical fixes k, so it contributes determinant 1 in the second line. Thus R_2 is independent of L,x,f.

**The height-fiber injection and count.** Put H_L=b_L+b_L^*, a rational Hermitian matrix. For a=t(L), (7.6) implies
```math
D_{-a}H_{L,\mathbb A}D_{-a}^*
=D_{-a}(c_L'+c_L'^*)D_{-a}^*-(\nu_L+\nu_L^*).
\qquad\text{(7.9)}
```
The right side lies in a fixed additive compact set B_H: both c_L' and nu_L lie in N, and D_{-a} ranges in the compact matrix set with infinite entries in the unit disk and finite integral entries. This supplies the fixed compact set used in the following count.

Choose an integer h clearing the finite denominators of B_H. Since D_a has finite component 1, every H_L belongs entrywise to h^{-1}O_E. At infinity, (7.9) bounds its (i,j) entry by R_H2^{a_i+a_j}, simultaneously at the d chosen embeddings. A rational Hermitian matrix has real diagonal entries at each chosen embedding; its upper off-diagonal entries are complex and its lower entries are their conjugates. Thus its ambient real coordinate space has dimension dr^2. The rational Hermitian matrices with entries in h^{-1}O_E form a discrete subgroup in that space: if all coordinates of a nonzero difference were sufficiently small, any nonzero entry multiplied by h would be a nonzero algebraic integer with all its conjugates of absolute value <1, impossible by its integer norm. Choose an open coordinate cube U of positive volume whose translates by this subgroup are disjoint, and with all coordinate radii at most u.

The allowed matrices lie in a coordinate box with radii R_H2^{2a_i} for each of the d diagonal coordinates i, and R_H2^{a_i+a_j} for each of the 2d real coordinates belonging to an upper off-diagonal entry (i,j). Increase R_H to at least 1. The disjoint translates H+U are contained in the same box enlarged in each coordinate by u. Since all a_i>=0, each enlarged radius is at most (R_H+u) times its dyadic factor. Comparing volumes, first for finite subsets and then taking their supremum, bounds the number of possible H by
```math
C_H\,2^{d\sum_i2a_i+2d\sum_{i< j}(a_i+a_j)}
=C_H\,2^{2dr\sum_i a_i}.
\qquad\text{(7.10)}
```
Here any order on the finite index set p may be used; the exponent is independent of that choice.

To count the L with a fixed pair (a,H), choose one representative L_0 in a nonempty such fiber. All n(b_L) agree, because n depends only on b_L+b_L^*=H. Equations (7.6) give
```math
q_{L_0}^{-1}q_L=\delta_{L_0}\delta_L^{-1}
\in \Gamma_S\cap K_2^{-1}K_2.
```
The set on the right is finite. Indeed, conjugating its compact matrix set by X_S gives bounded archimedean rational matrices with uniformly bounded finite denominators; their entries lie in a fixed fractional ideal, whose archimedean embedding is discrete by the same integer-norm argument. Packing finitely many bounded coordinates gives finitely many rational matrices. Let F be the cardinality of this intersection. The displayed map from the fiber into this finite set is injective: equality forces $`\delta_L`$=$`\delta_M`$, and hence L=$`\delta_L`$($`kE^p`$)=$`\delta_M`$($`kE^p`$)=M. Together with (7.10) this proves the requested explicit fiber estimate
```math
\#\{L:t(L)=a\}\le FC_H\,2^{2dr\sum_i a_i}.
\qquad\text{(7.11)}
```
This is the compact overlap factor and its injection; local compactness alone was not used to assert a rational count.

Define the scalar majorant in (H) by
```math
c_L=R_2\,2^{-dq\sum_i t(L)_i}\ge0.
```
Equation (7.8), for all f, implies ||Z_L composed with A_x||<=c_L. Every height fiber is finite by (7.11), and N^p is countable, so all sums here may also be computed as ordinary countable nonnegative sums. Equation (7.11) gives
```math
\begin{aligned}
\sum_L c_L
&\le R_2FC_H\sum_{a\in\mathbb N^p}
2^{-d(q-2r)\sum_i a_i}\\
&=R_2FC_H\prod_{i\in p}\left(\sum_{v=0}^\infty
2^{-d(q-2r)v}\right)
=R_2FC_H(1-2^{-d(q-2r)})^{-r}<\infty.
\end{aligned}
\qquad\text{(7.12)}
```
The product identity follows by iterating nonnegative sums over the finite Cartesian product N^p. Since d>=1 and q>2r, its geometric ratio lies strictly between zero and one. This proves (H), conditionally on exactly the stated prerequisites. In particular the conclusions of Part 5, including operator-norm summability and the continuous invariant discrepancy, now apply. The proof of (H) does not use the theta majorant or its rational-matrix integrability proof; those enter only the integral side in Part 1.


### 8. Lagrangian reduction and the uniform one-coordinate cusp implication

We use strong induction on |n|, assuming the complete assertion for every smaller source index set. Part 4 supplies the starting case. It does not presume the assertion at the current rank. The additional explicit draft prerequisite is [Existence of a hyperbolic splitting with a prescribed isotropic frame](../assets/grh_exists_splitting.md). The argument also uses the defining joint continuity and isometry of the [Heisenberg representation](../definitions/grh_heis_rep.md), [composition of splittings](../definitions/grh_splitting_comp.md), and the [raw theta functional](../definitions/grh_raw_theta.md). For $`V=\mathrm{Hom}(S,T)`$, a framed Hermitian space over the given CM field with Weil data, the [rational invariance of raw theta](grh_is_theta_functional_raw_theta.md) gives $`\theta_V^{\mathrm{raw}}(\varrho_V(\gamma)u)=\theta_V^{\mathrm{raw}}(u)`$ for every rational vector $`\gamma\in R_V`$ and every model vector $`u`$. In the transported case, Weil–Heisenberg covariance carries the translation by $`\gamma`$ to translation by $`g_0\gamma`$ on the signed space, where $`g_0`$ is the chosen transporting element. Its defining property makes $`g_0\gamma`$ rational there, so the signed theta functional is invariant under that translation. In the other case the chosen functional is rationally invariant by definition. The [equality of theta and raw theta](grh_theta_eq_raw_theta.md) gives the same invariance for $`\theta_V`$, since $`\varrho_V(0)`$ is the identity.

Fix a coordinate iota in p and put e=k_S(:,iota). The identity l_S^*J_S k_S=1 implies e is nonzero and admits a rational left inverse; also e^*J_Se=0. The stated splitting-existence prerequisite gives a one-plane splitting D=(e,l,i) of S over a pointed space S_1, with |n_1|=|n|-2. Its Gram identities give the direct decomposition
```math
E^n=eE\oplus lE\oplus iE^{n_1},\qquad
e^\perp=eE\oplus iE^{n_1}.
```
Indeed the Gram matrix in these coordinates is the invertible block matrix with hyperbolic two-by-two block and residual block J_{S_1}; the dimension identity then makes the coordinate map an isomorphism. Define
```math
\sigma(L_1)=eE+iL_1,\qquad
\tau(L)=\{w\in E^{n_1}:iw\in L\}.
\qquad\text{(8.1)}
```
These maps are inverse bijections between Lagrangians of S_1 and Lagrangians of S containing e. To check this without a dimension shortcut, if L contains e then L=L^perp lies in e^perp. Thus every v in L has a unique expression ea+iw, and ea belongs to L, so iw belongs to L. For w in E^{n_1}, orthogonality of iw to L is exactly orthogonality of w to tau(L), since i preserves the residual form. Consequently w is in tau(L) if and only if it is orthogonal to tau(L). This proves tau(L) is Lagrangian and sigma(tau(L))=L. Conversely, a vector orthogonal to $`eE+iL_1`$ has zero l-coordinate, and its residual coordinate lies in L_1^perp=L_1, so sigma(L_1) is its own orthogonal complement and tau(sigma(L_1))=L_1.

We first construct and fix a complete splitting of $`S_1`$ for every Lagrangian $`L_1`$ of $`S_1`$. Let $`L_1\subseteq E^{n_1}`$ be any Lagrangian of $`S_1`$, put $`r_1=\dim_E L_1`$, and let $`k_1\in\mathrm{Mat}_{n_1\times\{1,\dots,r_1\}}(E)`$ be a matrix whose columns form an $`E`$-basis of $`L_1`$, so that $`L_1=k_1E^{\{1,\dots,r_1\}}`$. Extending these columns to an $`E`$-basis of $`E^{n_1}`$ and projecting onto the first $`r_1`$ coordinates yields a rational left inverse $`M_1\in\mathrm{Mat}_{\{1,\dots,r_1\}\times n_1}(E)`$ with $`M_1k_1=I_{r_1}`$. Since $`x\mapsto x^*J_{S_1}y`$ is conjugate-linear in $`x`$, a vector $`y\in E^{n_1}`$ satisfies $`k_1^*J_{S_1}y=0`$ if and only if $`y\in L_1^\perp=L_1`$; in particular, applying this to each column of $`k_1`$ gives $`k_1^*J_{S_1}k_1=0`$. Moreover, $`J_{S_1}`$ is invertible (by the adelic Gram identity of $`S_1`$, as in Part 2), so $`(k_1^*J_{S_1})(J_{S_1}^{-1}M_1^*)=I_{r_1}`$. Hence the $`E`$-linear map $`y\mapsto k_1^*J_{S_1}y`$ from $`E^{n_1}`$ to $`E^{\{1,\dots,r_1\}}`$ is surjective with kernel $`L_1^\perp=L_1`$, and rank–nullity gives $`\dim_E L_1^\perp=|n_1|-r_1`$, hence $`2r_1=|n_1|`$. Applying [Existence of a hyperbolic splitting with a prescribed isotropic frame](grh_exists_splitting.md) to $`S_1`$ and $`k_1`$ gives $`m_0\in\mathbb N`$, a sign function $`s_0\colon[m_0]\to\mathbb Z^\times`$, a pointed space $`V_0`$ for $`(E,[m_0],s_0)`$, and a splitting $`(k_1,l_1,i_1)`$ of $`S_1`$ over $`V_0`$ indexed by $`\{1,\dots,r_1\}`$ with $`|n_1|=m_0+2r_1`$. Since $`2r_1=|n_1|`$, this dimension identity forces $`m_0=0`$, so the complementary index set $`[m_0]`$ is empty. Replacing $`V_0`$ and the empty matrix $`i_1`$ with the standard space $`I_\varnothing`$ on $`\varnothing`$ and the empty matrix $`0\in\mathrm{Mat}_{n_1\times\varnothing}(E)`$ preserves all splitting conditions (every matrix with an empty index set is uniquely $`0`$, and $`|n_1|=|\varnothing|+2r_1`$), producing a complete splitting $`(k_1,l_1)`$ of $`S_1`$ indexed by $`\{1,\dots,r_1\}`$ with Lagrangian $`L_1`$. Here $`2r_1=|n_1|=|n|-2=2(r-1)`$, so $`r_1=r-1`$. For every Lagrangian $`L_1`$ of $`S_1`$, fix once and for all such a natural number $`r_{L_1}=r-1`$ and complete splitting $`P_{L_1}=(k_{L_1},l_{L_1})`$ of $`S_1`$ indexed by $`\{1,\dots,r_{L_1}\}`$ with Lagrangian $`L_1`$, and define the residual zero terms $`Z_{L_1}`$ using these fixed choices.

Write B=Z_{D^T}. For every L_1 and v in X one has the exact identity
```math
Z_{\sigma(L_1)}(v)=Z_{L_1}(Bv).
\qquad\text{(8.2)}
```
Here is the integral compatibility underlying it. Take $`D_1=P_{L_1}`$, the fixed complete splitting of $`S_1`$ for $`L_1`$ (indexed by $`p_1=\{1,\dots,r_{L_1}\}`$, with frames $`k_1=k_{L_1}`$ and $`l_1=l_{L_1}`$); its composite with $`D`$ is a complete splitting of $`S`$ with source $`k`$-frame $`[e,ik_1]`$, Lagrangian $`eE+iL_1=\sigma(L_1)`$, and no residual coordinates. On the Hom space, let K_D,I_D be the isotropic and residual adelic frames of D^T, and K_1 the isotropic frame of D_1^T. The composite of the two Hom splittings has frame [K_D,$`I_DK_1`$]. Its column span is the same as that of (D composed with D_1)^T: in rational covector coordinates the annihilator frame is spanned by e^*J_S and k_1^*i^*J_S. This also follows by multiplying i^*J_Si=J_{S_1} and i^*J_Se=0 in the Hom-frame formulas. Both residual inclusions are empty and their frames are mutually orthogonal. Thus the zero-term congruence premise identifies their zero terms. The pointwise zero-term formula for the successive maps gives, at residual coordinate zero,
```math
\int_{\mathbb A_E^{m\times p_1}/E^{m\times p_1}}
\int_{\mathbb A_E^m/E^m}
\theta\bigl(\varrho(K_Da+I_DK_1b)v\bigr)\,da\,db.
```
Write $`z=K_Da+I_DK_1b`$. A rational shift $`(\alpha,\beta)`$ of the two parameters adds $`\gamma=K_D\alpha+I_DK_1\beta\in R_V`$ to $`z`$, since both frame blocks are rational matrices expressed in the adelic frame of $`V`$. Each block is isotropic and the blocks are mutually orthogonal, so the Heisenberg multiplier for $`\gamma`$ and $`z`$ is $`1`$. Thus $`\theta_V(\varrho_V(z+\gamma)v)=\theta_V(\varrho_V(\gamma)\varrho_V(z)v)=\theta_V(\varrho_V(z)v)`$ by the rational invariance above. The coefficient is continuous by continuity of the Heisenberg action and of $`\theta_V`$, so it descends continuously to the compact product quotient. Hence it is integrable and Fubini identifies the displayed iterated integral with the single Haar probability mean for the concatenated frame. Independence of complete splitting from Part 2 proves (8.2), including its scalar.

Since $`e=k_S(:,\iota)\in k_SE^p`$, the subspace $`\tau(k_SE^p)`$ is a Lagrangian of $`S_1`$, so its fixed complete splitting $`P_1:=P_{\tau(k_SE^p)}`$ is a complete splitting of $`S_1`$ indexed by $`p_1=\{1,\dots,r-1\}`$, with $`|p_1|=r-1`$ and $`|n_1|=2(r-1)<|n|`$. The smaller-rank induction hypothesis applies to $`(S_1,T,P_1)`$ with the fixed complete splittings $`P_{L_1}`$ for all Lagrangians $`L_1`$ of $`S_1`$, since $`2(r-1)< q`$. At the identity source Levi block, the source-Levi prerequisite has residual character $`\upsilon_1^{r-1}`$ and original character $`\upsilon_1^r`$. It therefore gives
```math
B\omega^{\mathrm{sp}}(1,h)=\omega^{\mathrm{sp}}_1(1,h)B.
\qquad\text{(8.3)}
```
Use the smaller-rank formula on the datum $`BA_xf`$, reindexing the sum over all Lagrangians $`L_1`$ of $`S_1`$ via the bijection $`\sigma`$ of (8.1) and substituting (8.2) and (8.3). With $`M`$ from Part 5 it follows that
```math
M\sum_{L\ni e} Z_L(A_xf)
=\int\theta_1\bigl(B\omega^{\mathrm{sp}}(1,h)A_xf\bigr)\,d\mu(h).
\qquad\text{(8.4)}
```
The subset series is absolutely convergent by (H); the lower-rank formula guarantees the integral is integrable. This reasoning uses no positivity or finiteness assertion about the extended total mass.

We prove that the difference between the right side of (8.4) and I(A_xf) tends uniformly to zero on any compact C in X as x_iota tends to infinity, independently of the other nonnegative coordinates. Put R=sup_{f in C}||f||, taking R=0 for an empty C. Let c_D be the adelic l-coordinate row of D; since its k-frame is the chosen column of P,
```math
c_D=e_{\mathbb A}^*J_{S,\mathbb A}X_S,
\qquad c_D g_x=2_\infty^{-x_{\iota}}c_D.
\qquad\text{(8.5)}
```
The second equality is the iota row of P's l-coordinate Levi identity. For h define the linear map
```math
K_h=(h^{-1}B_T^{-1})\otimes c_D^{\mathsf T}
:\mathbb A_E^m\longrightarrow\mathbb A_E^{m\times n}.
```
It is the Hom isotropic frame of D^T transported by the inverse target element. The pointwise zero-term formula and Weil-Heisenberg covariance consequently express the integrand difference in (8.4) as
```math
\int_{Q_m}\theta\Bigl(\omega^{\mathrm{sp}}(1,h)A_x
\bigl[\varrho(s_xK_h\widetilde a)f-f\bigr]\Bigr)\,da,
\qquad Q_m=\mathbb A_E^m/E^m,\quad s_x=2_\infty^{-x_{\iota}}.
\qquad\text{(8.6)}
```
For completeness covariance needs no extra theorem here. In the defining Weil integral, substitute y=z+a in omega(g)varrho(a)f. The Heisenberg multiplication law and preservation of the bicharacter give the integrand beta(a,z)f(z)varrho(g(z+a))vac, which is exactly the integral for varrho(ga)omega(g)f. The substitutions are valid Bochner substitutions since ||varrho(a)f||=||f|| and the defining integrands are integrable. Determinant twists are scalars and commute with varrho. Applying this covariance first to the inverse target action and then the inverse source action gives K_h and the scalar s_x in (8.6), by (8.5).

Choose a compact Omega in A_E^m whose rational translates cover A_E^m, using the compact-cover premise already employed in Part 7. Define the nonnegative real function
```math
w(a,h)=\max_{c\in\Omega,\ f\in C}
\|\varrho(aK_hc)f-f\|,
\qquad\text{(8.7)}
```
with value 0 for empty C. Joint continuity of varrho, continuity of h inverse, and compactness of Omega times C imply continuity of this maximum: on a neighborhood of any parameter, compactness supplies a common continuity neighborhood in the compact variables, which bounds the change of all values and hence of their maximum. Also w(0,h)=0 and w(a,h)<=2R by isometry. Set
```math
J(a)=\int n_0(h)w(a,h)\,d\mu(h).
```
This is finite; the measurable dominating function 2R n_0 is integrable. Dominated convergence gives J(a) tending to 0 as a tends to 0 in the full adele ring. This parameter assertion follows from the sequential dominated-convergence theorem because the adelic ring is first countable: failure at a=0 would supply a sequence in successively smaller neighborhoods contradicting that theorem.

Given epsilon>0 choose a product neighborhood $`U_\infty`$ times U_f of zero on which J<epsilon. There exists a positive integer H with H_A,f in U_f: every finite-adelic zero neighborhood contains a product of prescribed prime powers at finitely many places and integral conditions elsewhere, and a sufficiently divisible positive integer meets all these conditions. For sufficiently large x_iota, the infinite component of H_A s_x belongs to $`U_\infty`$, while its finite component is H_A,f. Thus J(H_A s_x)<epsilon, uniformly in the other coordinates.

It remains to justify use of H in this estimate. For every representative tilde a of Q_m choose c in Omega and b in E^m with c=tilde a/H+b_A. Then H_Ac=tilde a+(Hb)_A. The integrand before its transformation to (8.6) is periodic under rational changes of tilde a: its frame is the rational isotropic frame of D^T, the theta functional is rational invariant, and the bicharacter of two vectors of this isotropic frame is 1. Its value is therefore unchanged when tilde a is replaced by H_Ac. After that replacement the majorant from Part 1 bounds the absolute value in (8.6), outside the fixed null set where that majorant is infinite, by
```math
n_0(h)w(H_As_x,h).
```
Taking its probability mean over Q_m and integrating over h bounds the absolute difference in (8.4) from I(A_xf) by J($`H_{\mathbb A}s_x`$)<epsilon. This is a pointwise bound independent of f in C and of the quotient representative; it requires no measurable selection of c. The original integrand is measurable, continuous and periodic in its quotient variable, so the probability mean is legitimate. This proves the required uniform convergence of the integral difference. In particular it never asserts s_x tends to zero in the full adele ring; its finite component is 1. The integer H is chosen after a full-adelic continuity neighborhood has been obtained and is inserted using rational periodicity.

We bound the complementary series separately. If e is not in L, a frame k_L for L together with the column e is linearly independent. Extend a basis of L followed by e to a basis of E^n and define Y:E^n to E^{r_L} by Yk_L=1, Ye=0 and Y=0 on all further basis columns. This gives a rational left inverse of k_L whose rows annihilate e. Set Z=Y_A X_S. Then Z k_{L,adelic}=1 and the iota column of Z $`k_{\mathrm{adelic}}`$ is zero. For u obtained from x by setting x_iota to 0, this implies the exact matrix equality
```math
Z k_{\mathrm{adelic}}D_x=Z k_{\mathrm{adelic}}D_u.
```
Apply (6.5) with g=1 and this Z to get a constant R_L such that
```math
\sup_{f\in C}|Z_L(A_xf)|\le R_LR\,2^{-dq x_{\iota}}\longrightarrow0,
\qquad\text{(8.8)}
```
uniformly in all other coordinates. The global estimate (H) also gives |Z_L(A_xf)|<=Rc_L. The finite-tail argument of Part 5 therefore gives uniform convergence of the entire complementary series to zero. This uses the summable family Rc_L; the integral argument above instead uses the independent integrable function 2Rn_0(h). Neither domination is substituted for the other.

Finally the definition of ell and (8.4) give
```math
\ell(A_xf)=
\left[\int\theta_1(B\omega^{\mathrm{sp}}(1,h)A_xf)\,d\mu(h)-I(A_xf)\right]
+M\sum_{L\not\ni e}Z_L(A_xf).
```
Both terms tend uniformly to zero on C by the preceding two arguments. Thus, under the smaller-rank induction hypothesis,
```math
\sup_{f\in C}|\ell(A_xf)|\longrightarrow0
\quad\text{as }x_{\iota}\longrightarrow+\infty,
\qquad\text{(8.9)}
```
with the other coordinates arbitrary in N. This is the cusp implication needed below. At the present rank we next prove global boundedness and then the Hecke vanishing comparison, which close the induction.


### 9. Siegel sets, a nonvanishing vacuum value, and global boundedness

We first derive the required Siegel set from the profile argument already proved in Part 7. This supplies the additional reduction argument explicitly; no general Siegel-set theorem is assumed.

Put J=J_S and let y=X_S g, with g ranging over G(E,s). Then y^*J_Ay=Q, where Q is the fixed standard adelic form, an invertible matrix. Apply the profile factorization of Part 7, now on the index set n, to write
```math
y=Y_A D_{-z}B^{-1},\qquad Y\in\mathrm{GL}_n(E),\quad z\in\mathbb Z^n,\quad B\in\mathcal M,
\qquad\text{(9.1)}
```
with fixed compact Mcal in GL_n(A_E). Thus
```math
G:=Y^*JY,\qquad G_A=D_z B^*QB D_z.
```
The middle matrix ranges in a compact additive matrix set. The rational smallness argument used in Part 7 provides an integer c such that G_ij=0 whenever z_i+z_j<c. Set d_i=0 if 2z_i<c, and d_i=1 otherwise, and put
```math
W=(Y^*J)^{-1},\quad Z=W\mathrm{diag}(d),\quad a=W_A^{-1}y.
```
All columns of Y indexed by d_i=0 span an isotropic rational subspace: for two such indices z_i+z_j<c. Moreover
```math
a=D_zB^*Q,\qquad y^{-1}Z_A=Q^{-1}B^{-*}D_{-z}\mathrm{diag}(d).
\qquad\text{(9.2)}
```
Here B^{-*} means (B^*)^{-1}. The finite component a_f=(B^*Q)_f ranges in a compact subset of GL_n(A_{E,f}). The last matrix in (9.2) ranges in a fixed compact additive matrix set, because the surviving coordinates satisfy z_i>=ceil(c/2); all others are zero. Hence
```math
(Z^*JZ)_A=(y^{-1}Z_A)^*Q(y^{-1}Z_A)
```
ranges in a compact matrix set. Rational matrices in this set are finite in number, by the fixed-denominator and bounded-embedding argument of Part 7. There are also only finitely many choices of d. We have obtained finitely many pairs (d,H), with H=Z^*JZ, and a fixed compact set containing every y^{-1}Z_A. Notice that the finite component of a is invertible and belongs to a compact subset of its group, although only the compactness of y^{-1}Z_A is used below.

For each such pair for which it is possible, choose once a rational n-by-p matrix R such that diag(d)R has a left inverse and R^*HR=0. Every pair arising above allows this choice. Indeed, let A consist of the columns of Y for which d_i=0. These columns are independent and isotropic. Their number is at most r: in the complete hyperbolic coordinates of P, a totally isotropic subspace injects into the sum of one positive coordinate block at any infinite embedding, which has dimension r. Apply Witt extension to match these columns with the same number of independent columns of k_S. It gives a rational isometry gamma such that A is contained in gamma(k_SE^p). This latter space is isotropic, so all rows of Y^*J gamma k_S indexed by d_i=0 vanish. Set R=Y^*J gamma k_S; then diag(d)R=R, ZR=gamma k_S, and R^*HR=k_S^*Jk_S=0. Left invertibility follows because W is invertible and gamma k_S has a left inverse. This proves the existence required for choosing R for each of the finitely many pairs.

For the fixed representative R of an occurring pair, ZR is an independent isotropic p-frame. Witt extension now gives a rational isometry $`\gamma_0`$ with $`\gamma_0`$ k_S=ZR. Apply the compact parabolic normal form (7.3) to this $`\gamma_0`$ and g. We get
```math
g=\delta n(\nu)m_P(D_{-x},1)\kappa_0,
\quad \nu\in N,\quad\kappa_0\in K_0,
\quad\gamma_0 k_S=\delta k_S v
\qquad\text{(9.3)}
```
for a rational invertible p-by-p matrix v. Consequently
```math
g^{-1}\gamma_0 k_{\mathrm{adelic}}
=\kappa_0^{-1}k_{\mathrm{adelic}}D_xv_A
=y^{-1}Z_A R_A.
```
The right side ranges in a fixed compact additive matrix set because the choices of R are finite. Multiplying by C_k $`\kappa_0`$ shows that $`D_xv_{\mathbb A}`$ also ranges in a fixed compact matrix set. For each row i, its entries are 2_infinity^{x_i} times rational entries. The smallness bound from Part 7 therefore gives an integer b_i such that x_i<=b_i: if x_i exceeded b_i, every rational entry in row i of v would be zero, contradicting invertibility. The bound is uniform in g and the chosen pair.

Choose an integer vector b with these bounds, and put t=b-x in N^p. Using the radical conjugation identity (7.2), equation (9.3) becomes
```math
g=\delta m_P(D_t,1)\kappa,
\qquad
\kappa=n(D_{-t}\nu D_{-t}^*)m_P(D_{-b},1)\kappa_0.
\qquad\text{(9.4)}
```
The contractions D_-t range in a fixed compact matrix set and nu in N, so all kappa lie in one compact set Omega. This proves the precise required Siegel-set decomposition with a rational delta, nonnegative t, and compact Omega.

We next prove strict positivity of the modulus of the vacuum zero term. Here we use, explicitly as additional draft prerequisites, [Some adapted element realizes the frame of a splitting up to reordering](../assets/grh_gap_exists_is_adapted_and_frame_eq.md), [The mixed model of a translated vacuum is a Gaussian times the vacuum](../assets/grh_gap_mixed_term_omega_vac_elem.md), and [Equivariance of the zero term under the stabilizer of the isotropic frame](../assets/grh_gap_zero_term_omega.md). The normalized adelic splitting character in the last premise is nonzero. Only nonvanishing is needed here; its module is not replaced by 1.

Let V=Hom(S,T), Q=P^T, and let K,L be the two adelic isotropic frames of Q. This is a complete splitting. For any u in its unitary group, Iwasawa gives $`\kappa_u`$ in its maximal compact subgroup and a_u invertible such that u $`\kappa_u`$ K=K a_u. Choose u_0 adapted to 1 using the adapted-element premise, and choose its Iwasawa factor $`\kappa_0`$ and the associated invertible block $`a_0`$ satisfying $`u_0\kappa_0 K=Ka_0`$. For the given u put
```math
u'=u_0\kappa_0\kappa_u^{-1}.
```
The frame of u' at 1 is
```math
(u')^{-1}[L,K]=\kappa_u\kappa_0^{-1}u_0^{-1}[L,K].
```
It is orthonormal at infinity and integral at finite places: the last frame is so by adaptedness, and left multiplication by the displayed maximal-compact factor preserves both conditions. Thus u' is adapted to 1. The Gaussian premise at x=0 gives
```math
Z_Q(\omega_V(u')\varphi_V^\circ)=c\varphi_0^\circ,
\qquad c\ne0,
```
since the vacuum function at 0 equals 1. Both u $`\kappa_u`$ and u_0 $`\kappa_0`$ stabilize K, so p=u(u')^{-1} stabilizes K with invertible frame block a_u a_0^{-1}. The stabilizer covariance premise, whose residual representation is the identity, gives
```math
Z_Q(\omega_V(u)\varphi_V^\circ)
=\chi_{\mathbb A}(\det(a_u a_0^{-1}))^{-1}c\varphi_0^\circ\ne0.
```
The theta value of the zero-dimensional vacuum is 1: specialize [Factorization of the translated vacuum theta value into line theta values](../assets/grh_theta_vac_elem_eq_prod_line_theta.md) to the empty index set; its rational-subgroup condition is automatic and its empty product is 1. Apply this to u=the Hom image of (g,1). The determinant twist is circle-valued and nonzero. Independence of splitting therefore gives
```math
v(g):=|Z_{k_SE^p}(\omega^{\mathrm{sp}}(g,1)\varphi^\circ)|>0
\quad(g\in G(E,s)).
\qquad\text{(9.5)}
```
Continuity of v follows from continuity of the orbit map and boundedness of Z. The compact set
```math
C_f=\{v(\kappa)^{-1}\omega^{\mathrm{sp}}(\kappa,1)f:
\kappa\in\Omega\}\subset X
```
is consequently well defined and compact. Apply the cusp implication (8.9) to C_f with tolerance 1. For each coordinate i choose b_i such that x_i>=b_i implies |ell(A_x c)|<=1 for every c in C_f, with the other coordinates unrestricted. Outside the finite box F={x in N^p:x_i<b_i for every i}, there is such a coordinate, and hence
```math
|\ell(\omega^{\mathrm{sp}}(m_P(D_x,1)\kappa,1)f)|
\le\lambda(x)v(\kappa)
=|Z_{k_SE^p}(\omega^{\mathrm{sp}}(m_P(D_x,1)\kappa,1)\varphi^\circ)|.
\qquad\text{(9.6)}
```
The equality is the parabolic norm law (6.1). For x in F and kappa in Omega, the left side of (9.6) has some finite upper bound B_f by continuity on a finite union of compact sets. Increase B_f to be nonnegative. Thus for every x,kappa the left side is at most B_f plus the sum of the vacuum zero-term moduli; this sum is finite by the operator-norm summability already proved, applied to the fixed translated vacuum.

Finally rational source automorphy is exact. The rational pullback premise from Part 7, evaluated at Hom coordinate 0, gives theta(omega(delta,1)v)=theta(v). It commutes with the target action, so integration gives I(omega(delta,1)v)=I(v). Equation (7.7) permutes the zero terms by L mapping to delta^{-1}L; absolute summability justifies that permutation, both for $`\mathcal E`$ and for the sum of vacuum moduli. Hence ell is rational source invariant and that positive sum is rational source invariant as well. Apply (9.4) and remove its rational delta. We obtain, for every f,
```math
\sup_{g\in G(E,s)}\left(
|\ell(\omega^{\mathrm{sp}}(g,1)f)|-
\sum_L|Z_L(\omega^{\mathrm{sp}}(g,1)\varphi^\circ)|
\right)\le B_f<\infty.
\qquad\text{(9.7)}
```
This proves the required global bound using the smaller-rank induction hypothesis and the enumerated draft prerequisites. The following Hecke argument turns this bound into vanishing.


### 10. The explicit finite Hecke relation and strict eigenvalue comparison

We establish the finite Hecke identity and its strict coefficient comparison, and then show how its local sign property implies vanishing. Part 11 proves that sign property from the mixed-model formulas. For the Hecke argument, assume the following statements: [Spherical Hecke transfer under finite adelic equivariance](../assets/grh_hecke_transfer_of_equivariant.md), [Subspace-sum formulas for the Hecke polynomials at conjugate split places](../assets/grh_hecke_poly_op_eq_sum.md), [The q-binomial theorem for subspaces](../assets/grh_q_binomial_submodule.md), and [The projection P^S fixes the vacuum vector](../assets/grh_proj_on_vac_elem.md).

To avoid confusing the target dimension q=|m| with a residue-field cardinality, put
```math
N=|n|=2r,\quad M_T=|m|,\quad k=M_T-N>0,
\qquad Q_w=|k_w|,\quad t_w=\sqrt{Q_w}>1.
```
Fix any split place w and a datum v fixed by the finite-place projection P^{\{w\}}. Write zeta=upsilon($`\varpi_w`$), with |zeta|=1. The base-change character of alpha=$`\upsilon_1`$^r is upsilon^{2r}=upsilon^N, since upsilon(bar a)=upsilon(a)^{-1}. Therefore the two Frobenius values in the transfer statement, for alpha and beta=1, are
```math
A=t_w^N,\qquad B=\zeta^{-M_T}t_w^{M_T},\qquad
Q_w^kA/B=\zeta^{M_T}t_w^k.
\qquad\text{(10.1)}
```
The required unramifiedness is satisfied: the base-change characters are powers of upsilon, and the defining finite-unit condition in the Weil datum makes upsilon trivial on local units. The same argument applies to the identity character.

Let F_v(g)=ell(omega^{sp}(g,1)v). Apply the exact transfer premise with Lambda(v) the function F_v on the full source adelic group, pi the right finite-source translation, and rho the trivial target representation. The hypothesis Lambda(omega(a,h)v)=pi(a)rho(h)Lambda(v) is the representation law followed by the target invariance of ell; it holds for every v. The target Hecke polynomial on this trivial representation is prod_{j<M_T}(1-Q_w^j X), by the stated subspace-sum formula and the q-binomial identity. Specialize X=-1. For each subspace U of k_w^n put d_U=dim U and $`h_U=(1,\iota_w(g_U^{-1}))`$, where $`g_U`$ is the basic coset representative and $`\iota_w`$ is the split-place embedding: its $`w`$-component is the given matrix, its component away from $`w,\bar w`$ is the identity, its $`\bar w`$-component is determined by unitarity, and its infinite component is the identity. Dividing the transfer relation by the positive number prod_{j<k}(1+t_w^{N+2j}) gives the exact finite identity
```math
\tau F_v(g)=\sum_{U\subseteq k_w^n} a_U F_v(gh_U),
\qquad
\tau=\frac{\prod_{j=0}^{M_T-1}(1+t_w^{2j})}
{\prod_{j=0}^{k-1}(1+t_w^{N+2j})},
\qquad
 a_U=\zeta^{M_Td_U}t_w^{kd_U+d_U(d_U-1)}.
\qquad\text{(10.2)}
```
Indeed the source subspace coefficient is c_{-zeta^{M_T}t_w^k}(U)=a_U. All sums here are finite. In particular their moduli
```math
b_U=|a_U|=t_w^{kd_U+d_U(d_U-1)}>0
```
are positive, and
```math
S_w:=\sum_U b_U=\prod_{j=0}^{N-1}(1+t_w^{k+2j}).
\qquad\text{(10.3)}
```
This last equality is again the q-binomial theorem, with X=-t_w^k. Identity (10.2) holds also with ell replaced by any Z_L, since Part 2 proved target invariance of each such functional, and with v the vacuum, since the explicit vacuum-projection premise fixes it.

The comparison tau>S_w can now be verified without a generic spectral assertion. In tau cancel the denominator against the numerator factors with indices r through r+k-1. Pair the two remaining r-blocks to obtain
```math
\tau=\prod_{j=0}^{r-1}
(1+t_w^{2j})(1+t_w^{2j+2r+2k}),
\qquad
S_w=\prod_{j=0}^{r-1}
(1+t_w^{k+2j})(1+t_w^{k+2j+2r}).
```
For each j the difference of these paired factors is exactly
```math
t_w^{2j}(t_w^k-1)(t_w^{k+2r}-1)>0.
\qquad\text{(10.4)}
```
Every factor in both products is positive; since n is nonempty, r>=1, so taking their finite products gives tau>S_w. This is exactly where the strict dimension inequality and nonempty-source assumption enter the Hecke comparison.

For the maximum principle put
```math
E^\circ(g)=\sum_L|Z_L(\omega^{\mathrm{sp}}(g,1)\varphi^\circ)|.
```
The local calculation in Part 11 establishes
```math
 a_U\frac{Z_L(\omega^{\mathrm{sp}}(gh_U,1)\varphi^\circ)}
 {Z_L(\omega^{\mathrm{sp}}(g,1)\varphi^\circ)}\in[0,\infty)
\quad\text{for every }U,L,g,
\qquad\text{(10.5)}
```
for all the indicated data. The denominator is nonzero by (9.5), and (10.2) for Z_L gives
```math
\tau |Z_L(\omega^{\mathrm{sp}}(g,1)\varphi^\circ)|
=\sum_U b_U|Z_L(\omega^{\mathrm{sp}}(gh_U,1)\varphi^\circ)|.
```
Absolute summability at each of the finitely many gh_U permits summing over L, giving tau E^circ(g)=$`\sum_U`$ b_U E^circ(gh_U). The triangle inequality in (10.2) then gives
```math
\tau D_v(g)\le\sum_U b_U D_v(gh_U),
\qquad D_v(g)=|F_v(g)|-E^\circ(g).
```
By (9.7), D_v is bounded above. The source group is nonempty and D_v is real-valued, so its finite supremum s=$`\sup_g`$ D_v(g) exists. Taking the supremum in this inequality gives tau s<=S_w s; tau>S_w implies s<=0. Thus |F_v(g)|<=E^circ(g). The same argument applies to every scalar multiple cv, keeping the same E^circ and the same place w. Letting |c| grow forces F_v(g)=0, and in particular ell(v)=0. Part 11 establishes its input (10.5), so this implication will apply unconditionally relative to the listed premises.

### 11. The local phase and the nonnegative mixed slice

We establish (10.5), using precisely [The finite Weil action on a mixed-model name supported at conjugate pairs](../assets/grh_omega_name_on.md), [The integral-box indicator names the adelic projection](../assets/grh_name_box_indicator.md), and [A mixed law applied to a named Schwartz–Bruhat vector](../assets/grh_gap_omega_name_of_is_mixed_law.md) as additional draft prerequisites. In this paragraph the set of places is denoted B={w}, to distinguish it from the source space S. Its conjugate is disjoint from B, since w is split.

Put V=Hom(S,T), and write H_U for the Hom image of (h_U,1). It has identity infinite component and finite component the identity outside {w,bar w}; its w-component is
```math
(H_U)_w=1_m\otimes g_U^{\mathsf T}.
```
Indeed h_U has w-component g_U^{-1}, and the source Hom action is inverse transpose. Thus H_U lies in the finite unitary group required by the finite naming premise. Let $`\Lambda_B`$ be the box of finite vectors integral in every coordinate at $`w`$, put $`\Psi_0=\mathbf 1_{\Lambda_B}`$ on the finite coordinate space of $`V`$, and put $`\Psi_U(z)=\Psi_0(H_U^{-1}z)`$. Both are Schwartz–Bruhat above B: they depend only on z_w, are locally constant, and their w-supports are respectively the compact open lattices O_w^{m times n} and (H_U)_w O_w^{m times n}. Embedding these supports by zero at all other places gives the required compact subset of the finite adeles. The vacuum-projection and box-naming premises give N_B($`\Psi_0`$)vac=vac. Consequently the finite naming identity says exactly
```math
\omega_V(H_U)\varphi^\circ
=\eta_U\,\mathcal N_B(\Psi_U)\varphi^\circ,
\qquad
\eta_U=\overline{\chi_{\mathbb A}(\det_B H_U)}.
\qquad\text{(11.1)}
```
There is no extra source determinant twist: in omega^sp(g,1) both character arguments contribute 1, because its source character is trivial and the target element is 1.

The defining basic double coset gives $`\mathrm{ord}_w`$(det g_U)=d_U. Write det g_U=$`\varpi_w`$^{d_U}$`\epsilon_U`$, with $`\epsilon_U`$ a local unit. The determinant of 1_m tensor g_U^T is (det g_U)^{M_T}; hence
```math
|\det_B H_U|_{\mathbb A_E}=Q_w^{-M_Td_U},
\qquad
\upsilon(\det_B H_U)=\zeta^{M_Td_U}.
```
For the second equality, the idele supported at w with component $`\epsilon_U`$ has integral-unit finite part and infinite part 1, so its upsilon value is 1 by the Weil datum. Using the defining normalized character $`\chi_{\mathbb A}`$(a)=upsilon(a)|a|_A^{-1/2}, not just its unitary part, yields
```math
\eta_U=\zeta^{-M_Td_U}Q_w^{M_Td_U/2}.
\qquad\text{(11.2)}
```
In particular the factor after its displayed phase is a strictly positive real number.

Fix any L and use its complete Hom splitting D=P_L^T, whose residual space V_0 has empty index set. Denote its adelic k- and l-frames by K and L_D, to distinguish the second frame from the Lagrangian L. Define the continuous family of mixed operators
```math
T_D(x)=Z_D\circ\varrho_V(L_Dx).
```
We check the mixed-law hypothesis required in the slice premise. First Z_D $`\varrho_V`$(Kb)=Z_D for every b. At residual coordinate zero the defining quotient integral for its left side is the mean of $`\theta_V^{\mathrm{raw}}`$($`\varrho_V`$(Kc)$`\varrho_V`$(Kb)f). Isotropy makes the Heisenberg multiplier 1, so this is the mean of $`\theta_V^{\mathrm{raw}}`$($`\varrho_V`$(K(c+b))f). The function of c is continuous and periodic modulo the rational parameter vectors: Kxi is a rational vector of V for xi rational, raw theta is invariant by that Heisenberg action, and the pairing of any two K-vectors is 1. It therefore descends continuously to the compact additive quotient, and translation invariance of its Haar probability measure gives the claimed equality. In the empty residual space evaluation at zero identifies the model with C, so equality at this coordinate is equality of the output vectors.

For y=L_Da+Kb, write $`\beta_V`$ for the adelic bicharacter of $`V`$ and $`\beta_1`$ for the all-positive adelic bicharacter on the splitting parameter space. The Gram identities give $`\beta_V`$(L_Dx,Kb)=$`\beta_1`$(x,b), and $`\beta_V`$(Kb,L_Dz)=$`\beta_1`$(b,z)=$`\beta_1`$(z,b)^{-1}. Both same-frame pairings are 1. Applying the defining Heisenberg multiplication law on each side gives
```math
\begin{aligned}
\varrho_V(L_Dx)\varrho_V(y)
 &=\beta_1(x,b)\varrho_V(L_D(x+a)+Kb),\\
\varrho_V(Kb)\varrho_V(L_D(x+a))
 &=\beta_1(x+a,b)^{-1}\varrho_V(L_D(x+a)+Kb).
\end{aligned}
```
Apply Z_D and its K-translation invariance, then multiply the two coefficients. The result is
```math
T_D(x)\varrho_V(y)f
=\beta_1(2x+a,b)T_D(x+a)f.
\qquad\text{(11.3)}
```
Here $`a=\tilde\ell^\vee y`$ and $`b=\tilde k^\vee y`$, where these are the coordinate maps in the basis $`[L_D,K]`$; the residual coordinate and its Heisenberg operator are the unique empty ones. Thus (11.3) is exactly the required mixed law, including its phase and ordering. Continuity of T_D(x) follows from the defining Heisenberg action and continuity of Z_D. This verifies that hypothesis rather than assuming a mixed-law theorem not listed among the premises.

Let u be the Hom image of (g,1). Use the construction in Part 9 with this D to write u=p u', where u' is adapted to 1 and p stabilizes K. More explicitly, take an adapted u_0, apply Iwasawa to u and u_0 to find compact $`\kappa_u`$,$`\kappa_0`$ with u $`\kappa_u`$ K=Ka_u and u_0 $`\kappa_0`$ K=Ka_0, and set u'=u_0 $`\kappa_0`$ $`\kappa_u`$^{-1}. Its frame (u')^{-1}[L_D,K] is $`\kappa_u`$ $`\kappa_0`$^{-1}u_0^{-1}[L_D,K], orthonormal at infinity and integral at finite places: compact unitary matrices preserve the former, and their finite matrices and inverses are integral, preserving the latter. Also p=u(u')^{-1} satisfies $`pK=Ka_u a_0^{-1}`$. The stabilizer premise therefore supplies the same nonzero scalar
```math
c_p=\chi_{\mathbb A}(\det(a_u a_0^{-1}))^{-1}
```
in Z_D $`\omega_V`$(u)f=c_p Z_D $`\omega_V`$(u')f for every f. Its residual operator is the identity; this also checks that hypothesis of the stabilizer premise. The adapted-vacuum premise gives Z_D $`\omega_V`$(u')vac=c_{u'}$`\varphi_0^\circ`$ with c_{u'} nonzero.

Apply the mixed-slice premise with this complete splitting D, the set B, the function $`\Psi_U`$, the adapted g=u', the matrix t=1, the just-verified family T_D, and x=0 in the finite parameter space. All of its other hypotheses were checked above. Since (t^{-1})^*$`\lambda_f`$(0)=0, T_D(0)=Z_D. The factor $`\psi_0`$(0^*e_Bb) is 1, and the residual finite vector is the unique zero vector. Thus the slice is the scalar
```math
R_{U,L,g}=\int_{\Lambda_{B^c}}
\Psi_U\bigl(\mathrm{fr}_{D,f}(u',1)(0,0,b)\bigr)\,d\mu_f(b)\ \in[0,\infty).
\qquad\text{(11.4)}
```
The arguments in the frame are the l-coordinate 0, the empty residual coordinate 0, and the k-coordinate b, in the order specified in the slice premise. The integrand is an indicator, with no remaining character. It is measurable. The complete frame [L_D,K] is invertible because its Gram matrix is the invertible hyperbolic block matrix; multiplying by (u')^{-1} preserves invertibility. The integrand has compact support: at places other than w the integration domain imposes integrality on b, while at w its image under the injective k-column block of the invertible frame lies in the compact lattice (H_U)_w O_w^{m times n}. A left inverse of that block bounds b_w in a compact set. The product of this compact set at w and the integral lattices elsewhere is compact in the finite adeles; it has finite Haar measure. Hence the slice integral is an actual finite nonnegative real integral.

The naming operator on V_0 for its constant function R_{U,L,g} is R_{U,L,g} times the identity. Indeed its finite vector space is a singleton, its box indicator is 1, the naming map is linear, and box naming is the identity projection on that zero-dimensional space. The same vacuum-projection premise gives P_V^B vac=vac. The slice conclusion therefore reduces to
```math
Z_D\omega_V(u')\mathcal N_B(\Psi_U)\varphi^\circ
=R_{U,L,g}\,Z_D\omega_V(u')\varphi^\circ.
```
Multiplying by the common scalar c_p gives the same equality with u in place of u'. Substitute (11.1) into the finite action on the vacuum and compose with $`\theta_0`$ to obtain
```math
Z_L(\omega^{\mathrm{sp}}(gh_U,1)\varphi^\circ)
=\eta_U R_{U,L,g}\,
Z_L(\omega^{\mathrm{sp}}(g,1)\varphi^\circ).
\qquad\text{(11.5)}
```
Its denominator is nonzero by Part 9, applied to this L. Combining (10.2), (11.2), and (11.5) now gives explicitly
```math
a_U\frac{Z_L(\omega^{\mathrm{sp}}(gh_U,1)\varphi^\circ)}
{Z_L(\omega^{\mathrm{sp}}(g,1)\varphi^\circ)}
=t_w^{(k+M_T)d_U+d_U(d_U-1)}R_{U,L,g}\ \in[0,\infty).
```
This proves (10.5), including phase cancellation, the normalized-character modulus, and every adapted-frame and mixed-law condition needed to establish its sign.

### 12. Polynomial tests, vanishing, and closure of the induction

With (10.5) established, the maximum-principle argument in Part 10 proves ell(v)=0 for every v fixed by P_V^{ {w} }, at any split finite place w. It applies to every such v and all of its scalar multiples: target invariance was proved in Parts 2–3, the Hecke formula is finite, the vacuum series is absolutely convergent by (H), and the required global bound is (9.7). Thus no limiting interchange involving an infinite Hecke sum occurs.

To pass to all f in X, apply [Vanishing on projection-fixed vectors from polynomial vacuum tests](../assets/grh_ext_integrated.md) with the set of places empty, Y=C, and the bounded map ell. Here P_V^empty is the identity: its defining finite Heisenberg average has $`e_\varnothing`$=0, the integrand is $`\varrho_f`$(0)=Id, and its averaging lattice has Haar mass one. Therefore every f meets the fixed-vector hypothesis. The restriction on the finite test vector y at places of the conjugation closure is vacuous. It remains to prove vanishing on every test
```math
v_{P,y}=I_V(v_P)(\varrho_f(y)\varphi^\circ),
```
where P is any complex polynomial on the archimedean coordinate set and y is any finite adelic vector.

The finite coordinate index set of V is m times n. Each coordinate of y is integral away from finitely many places, so their union of exceptional places is finite; adjoining its conjugates still gives a finite exceptional set F_y. By the exact draft library premise [Primes of degree one have density one](../library/neukirch_algebraic_number_theory/assets/lib_degree_one_primes_density_one.md), there are infinitely many finite places of prime absolute norm. Choose one w outside F_y. The root-of-unity assumption in the Weil datum is precisely that of [A finite place of prime absolute norm is split](../assets/grh_is_split_of_q_prime.md), which implies w differs from bar w. Every coordinate of y is integral at both w and bar w.

The vacuum is fixed by P_V^{ {w} } by the vacuum-projection premise. [Projection of a finite Heisenberg translate of a fixed vector](../assets/grh_proj_on_fin_heis_op.md) therefore gives
```math
P_V^{\{w\}}(\varrho_f(y)\varphi^\circ)
=\mathbf1_{\Lambda_{\{w,\bar w\}}}(y)\varrho_f(y)\varphi^\circ
=\varrho_f(y)\varphi^\circ.
```
Next [Finite-place projection commutes with the integrated archimedean Heisenberg action](../assets/grh_proj_on_integrated.md), with its archimedean argument v_P, gives P_V^{ {w} }v_{P,y}=v_{P,y}. Hence the proved Hecke vanishing implication at this w gives ell(v_{P,y})=0. The place may depend on y; the implication holds at every split w and requires no common place for all tests. All hypotheses of the polynomial-test premise now hold, so ell(f)=0 for every f in X.

We have proved the strong-induction step on |n|. The empty-source case was proved in Part 4. For a nonempty completely split source its dimension is 2r with r positive; Part 8 uses only the formula for the strictly smaller source of dimension |n|-2, whose convergence inequality follows from 2(r-1)<|m|. Parts 9–12 then prove vanishing of the present-rank discrepancy. Strong induction therefore covers every source index set in the statement. The norm summability is (H) at x=0, integrability is Part 1, and ell=0 with its definition in Part 5 is exactly
```math
\int\theta(\omega^{\mathrm{sp}}(1,h)f)\,d\mu_T(h)
=\mu_T(G(E,t))^{\mathbb R}\sum_L Z_L(f).
```
The real total-mass convention and all empty cases were retained in Part 4. This completes the proof conditional on the explicitly named draft prerequisites and definitions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Formula/SiegelWeilFormula.lean#L20-L109)

```lean
lemma siegel_weil {E n m p} [Field E] [CMType E]
    [WeilData E] [Fintype n] [Fintype m] [Fintype p] {s t} {S : Space E n s} (T : Space E m t) (P :
  CompleteSplitting S p) (hm : 2 * card p < card m) : Summable (‖Lagrangian.zeroTerm (S :=
  S) T ·‖) ∧ ∀ f, Integrable (θ _ <| splitWeil S T ⟨1, ·⟩ f) T.quotMeasure ∧ ∫ h, θ _ (splitWeil S T
  (1, h) f) ∂T.quotMeasure = T.quotMeasure.real univ * tsum (Lagrangian.zeroTerm T · f) := by
```

`Lagrangian`, `CompleteSplitting`, `CompleteSplitting.lagrangian`, `Lagrangian.completeSplitting`, `Lagrangian.zeroTerm` (`= mixedValue T L.completeSplitting.1.2 0`) and `splitWeil` are defined in Lib/SiegelWeil/Formula/ZeroTermHeight.lean (lines 19-75); `Space.Splitting.homSource` is in Lib/Weil/DualPair/PairSplitting.lean (lines 210-213). Since the Heisenberg operator at $`0`$ is the identity, `mixedValue T P 0` is $`\theta\circ Z_{P^T}`$ as stated.
