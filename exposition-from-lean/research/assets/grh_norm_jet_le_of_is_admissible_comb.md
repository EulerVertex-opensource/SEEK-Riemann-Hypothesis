---
type: lemma
title: "Bounds for conjugates of theta jets and Schur jet operators"
status: draft
source:
  kind: note
depends_on: [grh_weyl_norm_sq_schur_le, grh_dot_product_schur_jet_mul_vec, grh_eval_schur_coeff_poly, grh_schur_map, grh_mul_vec_fin_vec, grh_pair_weil_apply, grh_norm_map_eq_one, grh_exists_semilinear_is_jet_conjugate, grh_on_hom_fin, grh_poly_vector_apply, grh_hol_coord_eq, grh_jet_jet_series_eq_theta, grh_norm_map_psi0, grh_space_omega_u3f1, grh_vac_elem_mem_finite_part, grh_omega_mem_finite_part, grh_rho_fin_vec_mem_finite_part, grh_theta_integrated, grh_big_omega_pos, grh_weyl_gram_pos_def, grh_coe_weyl_norm_sq]
uses_definitions: [grh_has_weight, grh_is_admissible_comb, grh_int_vacuum, grh_big_omega, grh_parameters_c, grh_parameters_n1, grh_parameters_phi, grh_jet_scale, grh_pair_weil, grh_std_space_2, grh_parameters_e, lib_fischer_pairing, grh_is_lift_weight, grh_weyl_norm_sq, grh_schur_jet, grh_diagram_weight, grh_rank_at, grh_has_gaussian_integral, grh_semichar, grh_place_perm, grh_parameters_2, grh_jet_series, grh_weyl_index_fam, grh_std_lattice_psi0, grh_fin_vec_2, grh_space_finite_part, grh_real_vec_2, grh_schur_coeff_poly, grh_fits_ranks, grh_fin_heis_op, grh_formalization_conventions, grh_space_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.norm_jet_le_of_isAdmissibleComb"
  module: "New.Rows.MemberKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MemberKernels.lean"
  lines: "47-88"
  statement_hash: "d07b90b2ace2"
  proof_hash: "4672ad6ca439"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Fix $`s\in\mathbb N`$ and finite index sets $`n,n'`$. Write $`E=E(P,s)`$ for the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K=\mathbb Q(i\sqrt d)`$ of order $`N_1(P,s)`$ (the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$ attached to $`P`$ and $`s`$), $`\Phi=\Phi(P,s)=V_E^\infty`$ for its [infinite places](../definitions/grh_parameters_phi.md), and $`I=\Phi\times n'\times n`$. Use the CM type and Weil data attached to $`E`$ by $`P`$. Put $`V=\mathrm{Hom}(I_n,I_{n'})`$, where $`I_n`$ and $`I_{n'}`$ are the [standard spaces](../definitions/grh_std_space_2.md) over $`E`$; both standard spaces have identity Gram matrix and adelic frame.

Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the rational points. Let $`e_a,e_b:\Phi\to\mathbb Z`$, and let $`\psi=(\psi_w)_w,\psi'=(\psi'_w)_w`$ be families of complex multiplicative characters of the residue fields at the finite places. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e_a`$ with tame residue characters $`\psi`$ and $`b`$ has weight $`e_b`$ with tame residue characters $`\psi'`$. For each of these pairs of data, only finitely many residue characters are nontrivial, and on a norm-one adele $`v`$ with integral finite part the character is the product of the archimedean factors $`v_\tau^{e(\tau)}`$ and the residue-character factors at the reductions of $`v`$.

Let $`B\in\mathbb R`$ and $`f\in\mathcal S(V)`$, the adelic Weil model. Suppose that $`f`$ is an [admissible combination](../definitions/grh_is_admissible_comb.md) of the [finite Heisenberg translates](../definitions/grh_fin_heis_op.md) of the [scaled vacuum](../definitions/grh_int_vacuum.md) $`f_0=\theta^{\mathrm{vac}}_V`$ on the whole index set, with both natural-number parameters equal to $`0`$, the size condition imposed, and bound $`B`$. Explicitly, there is a finitely supported complex coefficient function $`r`$ on the $`n'\times n`$ matrices over the finite adeles of $`E`$ such that
```math
f=\sum_{x\in\mathrm{supp}r}r(x)\varrho_f(x)f_0,
\qquad
\sum_{x\in\mathrm{supp}r}|\gamma(r(x))|\le B
\quad\text{for every field automorphism }\gamma\text{ of }\mathbb C.
```
The support condition is unrestricted, and the integrality condition is automatic because the denominator multiplier is zero.

For every field automorphism $`\sigma`$ of $`\mathbb C`$, every $`\zeta\in\mathbb C`$, and every $`g\in G_f(E,n)`$ and $`h\in G_f(E,n')`$, where $`G_f`$ is the finite adelic unitary group of the identity form, set
```math
\begin{aligned}
\Omega&=\Omega_{\mathrm{arch}}(P,s), & u&=\log\!\left(\frac{|\sigma(\zeta)|^2}{\Omega}\right),\\
M(L,w)&=B\exp\!\left(c(P)\big(N_1(P,s)|n'\times n|+1\big)^2+|I|\log(2L+2)+w\right),\\
F&=T_{V,\zeta\mathrm{per}_P(s)}\big(\omega_{a,b}((1,g),(1,h))f\big),
\end{aligned}
```
where $`\Omega_{\mathrm{arch}}(P,s)`$ is the [constant](../definitions/grh_big_omega.md) $`\Omega`$, $`c(P)`$ is the [parameter constant](../definitions/grh_parameters_c.md), $`\mathrm{per}_P(s)`$ is the [Taylor expansion scale](../definitions/grh_jet_scale.md), $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), and $`T_{V,\lambda}`$ is the [scaled formal theta series](../definitions/grh_jet_series.md) on $`V`$. The real logarithm uses item 3 of the [total-function conventions](../definitions/grh_formalization_conventions.md). For a polynomial $`Q`$ in the variables indexed by $`I`$, write $`J_Q(F)=\sum_\alpha\alpha! [X^\alpha]Q\,[X^\alpha]F`$, with $`\alpha!=\prod_{i\in I}\alpha_i!`$.

Both of the following hold.

1. For every $`Q\in\mathbb C[X_i:i\in I]`$, $`L\in\mathbb N`$, $`w\in\mathbb R`$, and $`A\in\mathbb R`$ with $`A\ge0`$, assume that for every $`z\in\mathbb C^I`$ and $`R\in\mathbb R`$,

   $`\displaystyle \sum_{i\in I}|\sigma(z_i)|^2\le \exp(u)(2L+2)R \quad\Longrightarrow\quad |\sigma(Q(z))|\le A\exp(w+LR).`$

   Then $`|\sigma(J_Q(F))|\le M(L,w)A`$.

2. For every positive integer $`L`$, every $`\kappa:\Phi\times\mathbb N\to\mathbb N`$, and every $`e:\Phi\to\mathbb Z`$, assume that $`(\kappa,e_b,e)`$ is a [lift weight](../definitions/grh_is_lift_weight.md) from $`n`$ to $`n'`$. This means $`|n|<|n'|`$ and, for every $`\tau\in\Phi`$, $`\kappa(\tau,k)=0`$ when $`|n|< k<|n'|`$ and $`e(\tau)=e_b(\tau)+\kappa(\tau,|n|)`$. Set

   $`\displaystyle \ell_{\tau j}=\sum_{j< k<|n'|}\kappa(\tau,k), \qquad w_\kappa=\frac12\sum_{\tau\in\Phi}\sum_{0\le j<|n|} \left(\frac{\ell_{\tau j}}{L}+\log(\ell_{\tau j}!)+\ell_{\tau j}u\right).`$

   For every complex vector $`\xi`$ indexed by the [Weyl index set](../definitions/grh_weyl_index_fam.md) $`I_{n,\kappa}`$ of the constant family $`\tau\mapsto n`$,

   $`\displaystyle \sqrt{\big\|\sigma\circ(\mathcal J_{\kappa}(F)\,\xi)\big\|_{G_{n',\kappa}}^2} \le M(L,w_\kappa)\sqrt{\|\sigma\circ\xi\|_{G_{n,\kappa}}^2}.`$

   Here the Weyl indices are [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), with rows in the specified index set and column heights strictly below its cardinality. The [Schur jet matrix](../definitions/grh_schur_jet.md) $`\mathcal J_\kappa(F)`$ is obtained by applying the jet pairing with $`F`$ to each entry of the Schur matrix in the universal $`n'\times n`$ matrix variables. On either coordinate space, the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) $`\|v\|_G^2`$ is $`\mathrm{Re}(\overline v^{\mathsf T}Gv)`$ with its corresponding integer Weyl Gram matrix $`G`$. The automorphism acts coordinatewise, and the real square root uses item 5 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Put $`C=c(P)(N_1(P,s)|n'\times n|+1)^2`$ and $`D=|I|`$. Fix $`\sigma,\zeta,g,h`$ as in the statement. For the scalar estimate, choose an automorphism $`\nu`$ of $`\mathbb C`$ fixing $`K`$ pointwise and satisfying $`|\nu(z)|=|\sigma(z)|`$ for every $`z\in\mathbb C`$. This is the reduction in matching the absolute values of a complex field automorphism by one fixing $`K`$. Indeed, $`\sigma`$ fixes the rationals and sends $`i\sqrt d`$ to one of the two roots of $`X^2+d`$. Use $`\sigma`$ if it fixes this generator, and postcompose it with complex conjugation if it sends the generator to its negative. Thus the scalar hypothesis, the scalar conclusion, and $`u`$ can all be computed using $`\nu`$.

Write $`p=((1,g),(1,h))`$. By [the description of the Hom action on finite inputs](grh_on_hom_fin.md), the image of $`p`$ in the unitary group of $`V`$ has the form $`(1,k_f)`$, with $`k_f`$ acting on finite matrices by $`x\mapsto hxg^{-1}`$. By [the evaluation of the twisted Weil representation](grh_pair_weil_apply.md) and the definition of the determinant character, the pair action is the Weil action of $`(1,k_f)`$ multiplied by $`\chi=a(\det(1,h))b(\det(1,g))^{-1}`$. Both determinants have archimedean part $`1`$, so [character values on norm-one adeles with trivial archimedean part have absolute value one](grh_norm_map_eq_one.md), which gives $`|\nu(\chi)|=1`$. Write $`\mathrm{sc}(x)`$ for the [semicharacter](../definitions/grh_semichar.md) at $`x`$. This is a value of the [additive character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$, so $`|\nu(\mathrm{sc}(x))|=1`$ by [the unit norm of its images](grh_norm_map_psi0.md). Using [the intertwining of the Heisenberg operators by the Weil representation](grh_space_omega_u3f1.md) and [matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md) to move the finite translation past the Weil operator, we obtain
```math
\omega_{a,b}(p)f
=\chi\sum_{x\in\mathrm{supp}r}r(x)\mathrm{sc}(x)v_x,
\qquad
v_x=\varrho_V(\lambda_f(k_f x))\,\omega_V(1,k_f)f_0.
```
Here $`\lambda_f`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md). Each $`v_x`$ belongs to the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$. The vacuum belongs to it by [the vacuum lying in the finite part](grh_vac_elem_mem_finite_part.md), and $`f_0`$ is a scalar multiple of the vacuum. The finite Weil action and then the finite Heisenberg action preserve this subspace by [the invariance of the finite part under the finite unitary group](grh_omega_mem_finite_part.md) and [under Heisenberg operators at finite vectors](grh_rho_fin_vec_mem_finite_part.md).

Apply [semilinear conjugation of theta jets](grh_exists_semilinear_is_jet_conjugate.md) to $`V`$, the empty set of finite places, and $`\nu`$. The [Hom-space construction](../definitions/grh_space_hom.md) gives $`V`$ all signs $`1`$ and the identity adelic frame because both factors are standard. The empty set is conjugation-disjoint, and $`\nu`$ fixes $`K`$. Let $`t\in\mathbb C`$ and $`\Lambda`$ be the scale and map it supplies, with $`|t|^2=\Omega^{-1}`$. Let $`\pi`$ act on $`I`$ by the [permutation](../definitions/grh_place_perm.md) $`v\mapsto\nu\cdot v`$ on the infinite place and by the identity on the matrix indices. On the finite part, coefficientwise application of $`\nu`$ to $`T_{V,\mathrm{per}_P(s)}v`$ gives $`T_{V,t}(\Lambda v)`$ with its variables renamed by $`\pi^{-1}`$. The pointwise bound in the same theorem gives $`|(\Lambda v_x)(b)|\le e^C`$ at every adelic vector $`b`$, using the moved-vacuum expression for $`v_x`$ above.

Fix $`Q,L,w,A`$ satisfying the hypotheses of part 1. Let $`Q^\nu`$ be $`Q`$ with $`\nu`$ applied to its coefficients, and set $`\widetilde Q(Y)=Q^\nu((\nu(\zeta)Y_{\pi(i)})_{i\in I})`$. Scaling the series by replacing $`\mathrm{per}_P(s)`$ with $`\zeta\mathrm{per}_P(s)`$ multiplies its coefficient of degree $`|\alpha|`$ by $`\zeta^{|\alpha|}`$. In the jet pairing this is equivalent to replacing $`Q(X)`$ by $`Q(\zeta X)`$. Now the compatibility of the jet pairing with change of coefficients applies $`\nu`$ to both sides of the pairing, and its invariance under renaming of variables transfers the inverse permutation on the series to the permutation $`\pi`$ on the polynomial. Hence
```math
\nu\big(J_Q(T_{V,\zeta\mathrm{per}_P(s)}v_x)\big)=J_{\widetilde Q}(T_{V,t}\Lambda v_x).
```
By the [expression of the jet pairing with the theta series as a theta value](grh_jet_jet_series_eq_theta.md), [theta evaluation of the integrated Heisenberg action](grh_theta_integrated.md), and [pointwise evaluation of polynomial Fock vectors](grh_poly_vector_apply.md), the right side is
```math
\int_{\mathbb C^I}\widetilde Q(t\overline y)\,e^{-q(y)/2}\,(\Lambda v_x)(\lambda_\infty(y))\,d\mu(y),
\qquad q(y)=\sum_{i\in I}|y_i|^2,
```
where $`\mu`$ is the [scaled Lebesgue measure](../definitions/grh_real_measure.md) on $`\mathbb C^I`$ and $`\lambda_\infty`$ is the [archimedean vector embedding](../definitions/grh_real_vec_2.md). The coordinatewise conjugation in this formula comes from [the coordinate formula for the holomorphic coordinate map](grh_hol_coord_eq.md), since all signs of $`V`$ are positive.

For each $`y`$, set $`R_y=q(y)/(2L+2)`$ and $`z_i=\zeta\,\nu^{-1}(t\overline{y_{\pi(i)}})`$. Then $`\widetilde Q(t\overline y)=\nu(Q(z))`$. The permutation preserves $`q`$, so
```math
\sum_{i\in I}|\nu(z_i)|^2=|\nu(\zeta)|^2|t|^2q(y)\le e^u q(y)=e^u(2L+2)R_y.
```
Indeed, [positivity of the period factor](grh_big_omega_pos.md) applies to $`P`$ and $`s`$, so $`|\nu(\zeta)|^2|t|^2=|\nu(\zeta)|^2/\Omega`$ is nonnegative. Its exponential of the logarithm equals it when positive and equals $`1`$ when it is zero by the real-logarithm convention in the statement. Thus the polynomial hypothesis bounds the modulus of the integrand by
```math
A e^{C+w}\exp\!\left(LR_y-\frac{q(y)}2\right)
=A e^{C+w}\exp\!\left(-\frac{q(y)}{2L+2}\right).
```
The one-dimensional complex [Gaussian integral](../definitions/grh_has_gaussian_integral.md) and its finite product give the Gaussian on the right an integral of $`(2L+2)^D`$ against $`\mu`$. This integral is positive, so the Gaussian is integrable by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The integral norm bound therefore gives $`|J_{\widetilde Q}(T_t\Lambda v_x)|\le A e^{C+w}(2L+2)^D`$. Linearity of the theta series and the jet pairing, the triangle inequality, and the two modulus-one factors now give
```math
|\sigma(J_Q(F))|=|\nu(J_Q(F))|
\le \left(\sum_{x\in\mathrm{supp}r}|\nu(r(x))|\right)A e^{C+w}(2L+2)^D
\le M(L,w)A.
```

For part 2, use the original $`\sigma`$ throughout. Fix $`L,\kappa,e,\xi`$ with the stated hypotheses. Write $`N(v)=\sqrt{\|v\|_G^2}`$ on the relevant Weyl coordinate space. On the output space put $`G=G_{n',\kappa}`$, with its entries viewed in $`\mathbb C`$. The [positive-definiteness theorem for the Weyl Gram matrix](grh_weyl_gram_pos_def.md) applies to the finite set of infinite places $`\Phi`$, the constant finite row family $`\tau\mapsto n'`$, and the column counts $`\kappa`$. The [Gram quadratic form identity for the squared Weyl norm](grh_coe_weyl_norm_sq.md) identifies $`\|y\|_G^2`$ with $`y^*Gy`$, where $`y^*`$ denotes conjugate transpose. Since $`G`$ is positive definite, this quantity is nonnegative and therefore equals $`N(y)^2`$.

Put $`v_{\mathrm{out}}=\mathcal J_\kappa(F)\xi`$ and $`w=\sigma\circ v_{\mathrm{out}}`$. By coordinatewise surjectivity of $`\sigma`$, choose an output vector $`\eta`$ with $`(\sigma\circ\eta)^{\mathsf T}=N(w)^{-1}w^*G`$. If $`w=0`$, then $`N(w)=0`$ and this row is zero by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The zero test satisfies $`|\sigma(\eta^{\mathsf T}v)|\le N(\sigma\circ v)`$ for every output vector $`v`$ and attains $`N(w)=0`$ at $`v_{\mathrm{out}}`$. If $`w\ne0`$, positive definiteness gives $`N(w)>0`$. Preservation of the bilinear dot product by $`\sigma`$ and Cauchy–Schwarz for the Hermitian form defined by $`G`$ give
```math
|\sigma(\eta^{\mathsf T}v)|=\frac{|w^*G(\sigma\circ v)|}{N(w)}\le N(\sigma\circ v)
\quad\text{for all output vectors }v.
```
At $`v=v_{\mathrm{out}}`$ the numerator is $`w^*Gw=N(w)^2`$, so the test again attains $`N(w)`$. For this $`\eta`$, let $`Q`$ be the [Schur coefficient polynomial](../definitions/grh_schur_coeff_poly.md) at $`(\eta,\xi)`$. By [the contraction of the Schur jet matrix](grh_dot_product_schur_jet_mul_vec.md), $`J_Q(F)=\eta^{\mathsf T}\mathcal J_{\kappa}(F)\xi`$. The stated lift-weight hypothesis is exactly the rank, column-count, and weight-shift condition in [the evaluation of the Schur coefficient polynomial](grh_eval_schur_coeff_poly.md). Thus $`Q(z)=\eta^{\mathsf T}S_\kappa(z)\xi`$, where $`z`$ is viewed as a family of matrices. The lift-weight hypothesis implies that $`n'`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$, so [the compatibility of Schur matrices with extension of coefficients](grh_schur_map.md) and entrywise preservation of finite matrix products give
```math
|\sigma(Q(z))|\le N\big(S_\kappa(\sigma\circ z)(\sigma\circ\xi)\big).
```

For each $`z`$, [the bound for the squared Weyl norm of a Schur matrix](grh_weyl_norm_sq_schur_le.md) applied to $`\sigma\circ z`$ gives nonnegative numbers $`\rho_{\tau j}`$ for $`0\le j<|n|`$, with $`\sum_j\rho_{\tau j}\le\sum_{b\in n',\,a\in n}|\sigma(z_{\tau b a})|^2`$ at each place. It bounds the squared Weyl norm of the quantity on the right by $`\big(\prod_{\tau,j}\rho_{\tau j}^{\ell_{\tau j}}\big)\|\sigma\circ\xi\|_{G_{n,\kappa}}^2`$. Taking the monotone real square root and factoring the nonnegative product out of it gives
```math
|\sigma(Q(z))|\le N(\sigma\circ\xi)\left(\prod_{\tau,j}\rho_{\tau j}^{\ell_{\tau j}}\right)^{1/2}.
```
Put $`v_0=u+1/L`$. For each factor, the term of degree $`\ell`$ in the exponential series at $`\rho e^{-v_0}\ge0`$ gives $`(\rho e^{-v_0})^\ell/\ell!\le\exp(\rho e^{-v_0})`$, hence $`\rho^\ell\le\exp(\log(\ell!)+\ell v_0+\rho e^{-v_0})`$. Multiplying these bounds and taking the square root bounds the product factor by
```math
\exp\!\left(w_\kappa+\frac{\sum_{\tau,j}\rho_{\tau j}}{2e^{u+1/L}}\right).
```
If $`z,R`$ satisfy the ball inequality of part 1, then $`R\ge0`$ and $`\sum_{\tau,j}\rho_{\tau j}\le e^u(2L+2)R`$. The extra term in the exponent is at most $`(L+1)e^{-1/L}R\le LR`$, since $`1+1/L\le e^{1/L}`$. Consequently $`Q`$ satisfies the hypothesis of part 1 with scalar growth parameter $`w_\kappa`$ and $`A=N(\sigma\circ\xi)`$. Part 1 bounds the tested scalar by $`M(L,w_\kappa)N(\sigma\circ\xi)`$. The chosen test realizes $`N(w)`$ at $`v_{\mathrm{out}}`$, which gives part 2.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MemberKernels.lean#L47-L88)

```lean
/-- Crude bounds for σ-conjugates of jets of ω(g,h)f, g, h finite, f a combination of translated
vacua of size B: at most B_L·A·e^w along Q if |σQ(z)| ≤ A·e^{w+LR} on balls of squared radius
(2L+2)R·e^u, u = log(|σc|²/Ω); likewise an operator bound for `schurJet`.

Crude denominators and conjugate bounds for theta jets. -/
lemma Parameters.norm_jet_le_of_isAdmissibleComb {s n n'} [Fintype n] [Fintype n'] {ea eb a b ψ ψ'}
  [AutChar.HasWeight a ea ψ] [hb : AutChar.HasWeight b eb ψ'] {B f} (H :
  IsAdmissibleComb (finHeisOp _ · (intVacuum _)) .univ 0 0 True B f) {σ : ℂ ≃+* ℂ} {c}
  g h : let u := log (‖σ c‖ ^ 2 / P.bigOmega s)
  let M L w := B * exp (P.c * (P.N₁ s * card (n' × n) + 1) ^ 2 +
    card (P.Φ s × n' × n) * log (2 * L + 2) + w)
  let F := jetSeries _ (c * P.jetScale s)
    (pairWeil (stdSpace (P.E s) n) (stdSpace _ n') a b ((1, g), 1, h) f)
  (∀ Q (L : ℕ) w {A}, 0 ≤ A → (∀ z R, ∑ i, ‖σ (z i)‖ ^ 2 ≤ exp u * (2 * L + 2) * R → ‖σ (eval z Q)‖
    ≤ A * exp (w + L * R)) → ‖σ (jet ℂ Q F)‖ ≤ M L w * A) ∧ ∀ (L : ℕ+) {κ e}, IsLiftWeight n n' κ eb
    e → ∀ ξ, √(weylNormSq (σ ∘ (schurJet κ F *ᵥ ξ))) ≤ M L ((∑ τ, ∑ i ∈ Finset.range (card n),
    (diagramWeight (rankAt n') κ (τ, i) / L + log (diagramWeight (rankAt n') κ (τ, i)).factorial +
    diagramWeight (rankAt n') κ (τ, i) * u)) / 2) * √(weylNormSq (σ ∘ ξ)) := by
  obtain ⟨⟨r, hr, ⟨⟩⟩, υ, hA⟩ := H, P.exists_algEquiv_norm_eq σ
  intro u; refine .symm ⟨fun L _ _ U ξ ↦ sqrt_weylNormSq_le_of_dual _ fun y k ↦ ?_, ?H⟩
  choose ρ i j using by simpa using weylNormSq_schur_le U.1
  grw [dotProduct_schurJet_mulVec, ?H]; simp; introv m
  grw [eval_schurCoeffPoly U, k, funext (f := σ ∘ _) (σ.toRingHom.map_mulVec _ _), ← schur_map U.1,
    j, sqrt_mul (by positivity), pow_le_exp_log_factorial_add _ _ (u + (↑L)⁻¹)]
  simp [← exp_sum, ← exp_half, sum_prod_type, ← sum_div, ↓← sum_mul] at *
  grw (transparency := default) [mul_comm, exp_add, ← add_one_le_exp _⁻¹, i, m]; congr! 2; field
  simp_intro Q L w A hY H [↓hA, -card_prod, Finsupp.sum, ω_ϱ, mulVec_finVec, finHeisOp, smul_smul,
    ↓pairWeil_apply, AutChar.HasWeight.norm_map_eq_one, funext_iff]
  choose t _ _ Λ _ _ l₁ _ l₃ _ using
    exists_semilinear_isJetConjugate ((stdSpace (P.E s) n).hom (stdSpace _ n')) disjoint_bot_left υ
  grw [← hr.3 ⟨⟩ υ, Finsupp.sum, sum_mul, sum_mul, norm_sum_le, add_right_comm]; gcongr
  erw [G.onHom_fin, norm_mul, (?_ : Q.bind₁ _ = bind₁ _ (Q.aeval (c • X))),
    ← jet_jetSeries_eq_theta, map_jet
    υ.toRingHom, l₁, jet_rename (Equiv.prodCongr _ 1).toEmbedding ((renameEquiv ..).right_inv _),
    jet_jetSeries_eq_theta, theta_integrated, integral_smul_measure, exp_add, exp_nat_mul]
  grw [norm_smul, norm_integral_le_of_norm_le
    (.const_mul (.of_integral_ne_zero ((HasGaussianIntegral.integral_exp_eq (t :=
    (2 * L + 2)⁻¹) (by bound)).trans_ne (by positivity))) (A * exp _)) (.of_forall fun y ↦ ?_)]
  simp (disch := positivity) [↓HasGaussianIntegral.integral_exp_eq, -card_prod, mul_pow,
    field, stdLattice.semichar, ↓integral_const_mul, exp_log]
  grw [polyVector_apply, norm_mul₃_le, l₃, (H (c • υ.symm ∘ (t • star y) ∘ (placePerm ..).prodCongr
    1) ((∑ i, ‖y i‖ ^ 2) / (2 * L + 2)) (by grw [← le_exp_log]; simp [mul_pow, ← mul_sum, field, *,
    -Equiv.prodCongr_apply, Equiv.sum_comp _ (‖y ·‖ ^ 2)])).trans_eq' (congrArg _ ?_)]
  simp [realVac, star_dot_self_eq_sum, mul_assoc, sq, ← exp_add]; congr! 2; field
  any_goals rw [Q.as_sum]; simp [monomial_eq, ← C_mul', mul_assoc, holCoord_eq]
  repeat apply_rules [rho_finVec_mem_finitePart, omega_mem_finitePart, Submodule.smul_mem,
    vacElem_mem_finitePart]
```
