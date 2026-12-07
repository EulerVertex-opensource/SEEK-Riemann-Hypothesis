---
type: lemma
title: "Normalization of the class sum of the determinant theta kernel by an L-value product"
status: draft
source:
  kind: note
depends_on: [grh_exchange_theorem, grh_real_pair_weil_poly_vector, grh_dense_range_poly_vector, grh_theta_kernel_exists_clm_lift, grh_pair_weil_integrated_right, grh_theta_integral_pair_weil, grh_pair_weil_mod_datum_kf, grh_integral_eq_class_integral_of_is_level, grh_mem_rapid_functions, grh_vac_elem_apply_eq_prod_line_theta, grh_is_tame_for_inv]
uses_definitions: [grh_weil_data, grh_std_space_2, grh_mod_kernel, grh_std_class_sum, grh_is_tame_for, grh_l_value_prod, grh_upsilon_u1, grh_aut_char, grh_modulus_2, lib_unitary_group_hermitian_adelic, grh_poly_vector, grh_fock_space, grh_integrated, grh_real_pair_weil, grh_pair_weil, grh_theta_integral, grh_mod_datum, grh_is_partner, grh_space_quot_measure, grh_space_theta, grh_kf, grh_mod_kernel_i]
tags: [lean, gap-at-import]
formal:
  system: lean4
  decl: "stdClassSum_det_modKernel_eq"
  module: "New.Rows.Carrier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Carrier.lean"
  lines: "159-171"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md); let $`\Phi`$ be its set of infinite places and $`\upsilon_{U(1)}`$ the [restriction of the splitting character to the norm-one adeles](../definitions/grh_upsilon_u1.md). Let $`m\ne0`$ be an even natural number, put $`d=m/2`$, and let $`c\colon\Phi\to\mathbb N`$. Write $`I_m`$ for the [standard definite space](../definitions/grh_std_space_2.md) on $`\{0,\dots,m-1\}`$, $`G(I_m)`$ for its full adelic unitary group, $`G_f(E,m)`$ for its finite adelic unitary group, and $`K_0\le G_f(E,m)`$ for the [stabilizer of the standard lattice](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Let $`P_c=\prod_{\tau\in\Phi}\det(X_{\tau,i,j})_{i,j< m}^{\,c(\tau)}`$ be the product of the $`c(\tau)`$-th powers of the determinants of the $`m\times m`$ matrices of variables at $`\tau`$.

Then there is a real number $`C`$ with the following property. Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$ with set of places $`S_{\mathfrak m}`$ (the finite places dividing $`\mathfrak m`$), let $`\alpha\in\widehat{[U(1)]}`$ be a [character of the norm-one adeles](../definitions/grh_aut_char.md), and let $`\chi`$ be a complex-valued multiplicative character of $`\mathcal O_E/\mathfrak m`$. Assume that $`\alpha`$ is [tame for](../definitions/grh_is_tame_for.md) $`\mathfrak m`$, the weight $`\tau\mapsto-c(\tau)`$ and the character $`\chi`$. Then there is $`\gamma\in\mathbb C`$ such that

```math
|\gamma|^2=\frac{C}{\mathcal L\bigl(S_{\mathfrak m},\ \alpha^{-1}\upsilon_{U(1)}^{\,d},\ d\bigr)}
```

(real division, with $`x/0=0`$), where $`\mathcal L`$ is the [L-value product](../definitions/grh_l_value_prod.md), and such that for every $`g\in G(I_m)`$

```math
\gamma\cdot\sum_{\Gamma\backslash G_f(E,m)/K_0}\Bigl(h\mapsto\theta^{I_m,I_m}_{\alpha,\alpha}\bigl[x\mapsto\chi(\det x),\,P_c\bigr]\bigl(g,(1,h)\bigr)\Bigr)=1.
```

Here $`\theta^{I_m,I_m}_{\alpha,\alpha}[\Psi,P]`$ is the [theta kernel modulo](../definitions/grh_mod_kernel.md) $`\mathfrak m`$ of the pair $`(I_m,I_m)`$, the element $`(1,h)\in G(I_m)`$ has identity infinite components and finite component $`h`$, and the outer sum is the [class sum for the standard definite space](../definitions/grh_std_class_sum.md) at level $`K_0`$ of the displayed function of $`h\in G_f(E,m)`$.

## Proof

We use [the exchange theorem](grh_exchange_theorem.md); no separate explicit matching theorem is assumed. Put $`J=I_m`$, let $`J_0=I_0`$ be the standard space on the empty index set, and put $`K_\infty=\prod_{\tau\in\Phi}U(m)`$. Since $`m`$ is positive and even, $`m=2d`$ and $`d\ge1`$.

**The determinant projection.** Let $`\mathcal F`$ be the [Fock space](../definitions/grh_fock_space.md) for $`\mathrm{Hom}(J,J)`$, all of whose signs are positive, and let $`v_P`$ denote a [polynomial vector](../definitions/grh_poly_vector.md). Consider the action $`\rho`$ of $`K_\infty`$ given by the [real pair Weil representation](../definitions/grh_real_pair_weil.md) of weights $`(-c,0)`$ at $`(1,u)`$. By [the archimedean polynomial action formula](grh_real_pair_weil_poly_vector.md),

```math
\rho(u)v_P=v_{T_uP},\qquad
(T_uP)((X_\tau)_\tau)=\left(\prod_\tau\det(u_\tau)^{-c(\tau)}\right)
P((u_\tau^{\mathsf T}X_\tau)_\tau).                                      \qquad\text{(1)}
```

Every $`u_\tau`$ commutes with the positive sign matrix, as required by that formula. In particular $`\rho(u)v_{P_c}=v_{P_c}`$.

This action is isometric in the Fock $`L^1`$ norm: its determinant factor has modulus one, the associated change of complex matrix coordinates is unitary, and so it preserves both the Gaussian and Lebesgue measure. The same conclusion on the whole Fock space follows from [density of polynomial vectors](grh_dense_range_poly_vector.md). The action is strongly continuous, first on the finite-dimensional polynomial spaces of bounded degree by (1), and then on their dense union and its closure by the isometric bound. The Fock space is complete. Indeed, if $`(f_n)`$ is Cauchy in its $`L^1`$ norm, take its $`L^1`$ limit $`f`$ and apply the reproducing integral to $`f`$. Its kernel has modulus at most one, so the reproduced function $`\widetilde f`$ satisfies $`|f_n(z)-\widetilde f(z)|\le\|f_n-f\|_1`$ at every $`z`$. An almost-everywhere convergent subsequence shows $`\widetilde f=f`$ almost everywhere. Thus $`\widetilde f`$ is integrable, has the reproducing identity, and is the Fock-space limit.

Consequently the Bochner average

```math
A(v)=\int_{K_\infty}\rho(u)v\,du
```

exists for every $`v\in\mathcal F`$, where $`du`$ is Haar probability measure. It is a bounded projection onto the fixed subspace: $`\|A(v)\|_1\le\|v\|_1`$, and left invariance of Haar measure gives $`\rho(u)A(v)=A(v)`$, while averaging fixes a fixed vector.

We show that its range is precisely $`\mathbb C v_{P_c}`$. For a polynomial $`P`$, the average $`A(v_P)`$ is $`v_Q`$ for a polynomial $`Q`$ of degree at most $`\deg P`$, since (1) acts within that finite-dimensional polynomial space. Fixedness is exactly

```math
Q((u_\tau^{\mathsf T}X_\tau)_\tau)
=\prod_\tau\det(u_\tau)^{c(\tau)}Q((X_\tau)_\tau).                         \qquad\text{(2)}
```

Here equality of polynomial vectors implies equality of polynomials, since their Gaussian is everywhere nonzero and complex conjugation is a bijection of the coordinate space. The covariance (2) extends from unitary matrices to arbitrary complex invertible matrices. To see this directly, differentiate (2) along $`u_\tau=\exp(tB)`$ for skew-Hermitian $`B`$ and real $`t`$. The resulting polynomial differential equation is complex linear in $`B`$. Every complex matrix is a complex linear combination of skew-Hermitian matrices, because its Hermitian and skew-Hermitian parts have that property. Thus the same equation holds for every complex $`B`$. Solving it along $`\exp(tB)`$ gives the covariance for $`\exp B`$. Every invertible complex matrix has a logarithm: on each Jordan block write $`\lambda(I+N)`$, choose a logarithm of $`\lambda\ne0`$, and use the finite nilpotent series for $`\log(I+N)`$. Conjugating these block logarithms proves the assertion. Apply this argument one place at a time.

Now set every $`X_\tau`$ initially equal to the identity and transform by the transpose of an arbitrary invertible matrix at each place. The extended (2) gives

```math
Q((X_\tau)_\tau)=Q((I_m)_\tau)\prod_\tau\det(X_\tau)^{c(\tau)}.
```

This polynomial equality holds everywhere, since invertible matrices are dense. Hence $`A(v_P)\in\mathbb C v_{P_c}`$ for every polynomial $`P`$. This line is closed and $`A`$ is bounded, so density gives the same conclusion for every Fock vector. Conversely $`v_{P_c}`$ is fixed and nonzero, the latter by evaluating its defining function on matrices whose holomorphic coordinates are identities. We have proved

```math
\mathrm{range}A=\mathbb C v_{P_c}.                                  \qquad\text{(3)}
```

The projection depends only on the fixed field, $`m`$, and $`c`$.

**The empty-space exchange.** Apply [the exchange theorem](grh_exchange_theorem.md) with ambient space $`W=J`$, larger space $`V=J`$, smaller space $`V'=J_0`$, and the canonical bijection $`\varnothing\sqcup\{0,\ldots,m-1\}\simeq\{0,\ldots,m-1\}`$. The negative-sign counts are all zero, the rank difference is $`m=0+2d`$, and the stable-range inequality is $`2\le m`$. Set the weight to $`\mu(\tau)=c(\tau)+d`$. Its required inequality is $`m\le2\mu(\tau)`$, which follows from $`m=2d`$ and $`c(\tau)\ge0`$. On $`\mathrm{Hom}(J_0,J)`$ take the constant polynomial vector $`1`$. This is rapid: its coordinate space is a singleton of mass one, so every weighted norm is one. The exchange gives a real constant $`D`$ and a fixed rapid vector $`x\in\mathcal F`$ before the modulus or characters are chosen. By (3) there is a scalar $`a\in\mathbb C`$, also fixed before that choice, such that

```math
A(x)=a v_{P_c}.                                                         \qquad\text{(4)}
```

Fix a tame triple $`(\mathfrak m,\alpha,\chi)`$ in the statement, write $`S=S_{\mathfrak m}`$, and put $`R=\mathcal O_E/\mathfrak m`$ and $`\nu=\alpha^{-1}\upsilon_{U(1)}^d`$. By [tameness under inversion](grh_is_tame_for_inv.md), $`\alpha^{-1}`$ is tame of weight $`c`$ and residue character $`\chi^{-1}`$. On a norm-one idele with integral finite part, that finite part is a unit: its inverse is its conjugate, which is integral as well. The Weil-datum formula for the splitting character therefore says that $`\upsilon_{U(1)}^d`$ has weight $`d`$ and trivial finite tame part. Multiplying the character formula for $`\alpha^{-1}`$ by this formula shows that $`\nu`$ is tame of weight $`c+d`$ and residue character $`\chi^{-1}`$. The residue characters witnessing inversion are nontrivial at exactly $`S`$, and multiplication by the trivial finite tame part leaves that support unchanged. The exchange rank twist is

```math
\nu^{-1}\upsilon_{U(1)}^{m/2}=\alpha.
```

Define $`\Phi_{\det}(X)=\chi(\det X)`$ on $`m\times m`$ matrices over $`R`$, and let $`\Psi=1`$ on the singleton space of $`m\times0`$ matrices. They are [partners](../definitions/grh_is_partner.md) for $`\chi^{-1}`$. In fact, the selected inverse rows are all rows of $`k^{-1}`$, and the selected columns are the empty matrix. Thus

```math
\Phi_{\det}(k^{-1})=\chi(\det k)^{-1}=\chi^{-1}(\det k)\Psi(\varnothing)
\qquad(k\in\mathrm{GL}_m(R)).
```

The support condition for $`\Phi_{\det}`$ holds because a multiplicative ring character vanishes on nonunits, and a square matrix over a commutative ring is invertible if its determinant is a unit. The support condition for $`\Psi`$ is witnessed by $`k=I_m`$. These check every partner condition, including the values on singular matrices.

The exchange therefore supplies $`z\in\mathbb C\setminus\{0\}`$ such that, writing $`L=\mathcal L(S,\nu,d)`$,

```math
|z|^2=DL,\qquad
\mathcal I_g(x)=z\int_{G(J_0)}
\theta^{J_0,J}_{\alpha,\alpha}[1,1](h,g)\,d\mu_{J_0}(h),                  \qquad\text{(5)}
```

where $`\mathcal I_g(v)`$ denotes the [theta integral](../definitions/grh_theta_integral.md) of the [modulus datum](../definitions/grh_mod_datum.md) $`v\otimes\Phi_{\det}\otimes\varphi^\circ`$ for the pair $`(J,J)`$ with characters $`(\alpha,1)`$, evaluated at $`g`$.

The zero-dimensional kernel in (5) is $`\alpha(\det g)`$. Indeed, its Hom space has one vector, its Gaussian vacuum is $`1`$, its polynomial and residue functions are $`1`$, and its integrated Heisenberg action is the identity. In these singleton coordinates the naming map of the constant $`1`$ is also the identity: the Schrödinger combination map sends coefficients to their total coefficient, and the Heisenberg combination map sends those same coefficients to that coefficient times the identity operator; their composition with a generalized inverse therefore sends $`1`$ to the identity. The ordinary Weil action on this zero-dimensional model is the identity. The pair character multiplier is $`\alpha(\det g)`$, since the other determinant is the empty determinant $`1`$. Finally, [vacuum theta factorization](grh_vac_elem_apply_eq_prod_line_theta.md) is the empty product $`1`$ here. Put

```math
M_0=\int_{G(J_0)}1\,d\mu_{J_0}.
```

This is finite and positive. The group and its rational subgroup are singletons; the cutoff condition for counting measure forces its density to be $`1`$. Its ambient Haar measure is nonzero and finite on the singleton compact group. Hence (5) becomes

```math
\mathcal I_g(x)=zM_0\alpha(\det g).                                      \qquad\text{(6)}
```

**Replacing the exchange vector by the determinant vector.** The functional $`\mathcal I_g`$ is continuous and complex linear on $`\mathcal F`$. To check the analytic premise, the constant function $`1`$ on the definite integrated group is automorphic: it is continuous, invariant under the rational group and under every finite right translation. By [rapid decay for definite groups](grh_mem_rapid_functions.md) it is rapid. Apply [continuous linear dependence of theta lift values on the datum](grh_theta_kernel_exists_clm_lift.md) to the swapped pair kernel and this constant function. Composition with the [integrated Heisenberg action](../definitions/grh_integrated.md), applied to the fixed named finite vacuum, gives the claimed continuous functional.

For $`u\in K_\infty`$, [equivariance of the integrated action on the right](grh_pair_weil_integrated_right.md) applies because $`\alpha`$ has weight $`-c`$ with the tame part provided by tameness. It identifies the datum with archimedean vector $`\rho(u)v`$ with the target translate of the datum with vector $`v`$. By [theta integral equivariance](grh_theta_integral_pair_weil.md), translation in that integrated target group leaves its integral unchanged. Thus

```math
\mathcal I_g(\rho(u)v)=\mathcal I_g(v).
```

Passing the continuous functional through the compact Bochner average and using (4) and (6) gives

```math
a\mathcal I_g(v_{P_c})=\mathcal I_g(Ax)=\mathcal I_g(x)
=zM_0\alpha(\det g).                                                     \qquad\text{(7)}
```

Changing the second character of the pair from $`1`$ to $`\alpha`$ multiplies the kernel at $`(g,h)`$ by $`\alpha(\det g)^{-1}`$, directly from the [pair Weil representation](../definitions/grh_pair_weil.md). Let

```math
F_g(h)=\theta^{J,J}_{\alpha,\alpha}[\Phi_{\det},P_c](g,h),\qquad
T_g=\int_{G(J)}F_g(h)\,d\mu_J(h).
```

The character value has modulus one, and linearity of the integral with respect to that scalar, together with (7), yields

```math
aT_g=zM_0.                                                             \qquad\text{(8)}
```

**The class sum and normalization.** The determinant datum is fixed by the target archimedean group by (1). For a target finite element $`k\in K_0`$, [the action on modulus data](grh_pair_weil_mod_datum_kf.md) gives scalar $`\alpha(\det_f k)`$ and changes $`\Phi_{\det}(X)`$ to $`\Phi_{\det}(\overline k^{-1}X)`$, where $`\overline k=\mathrm{red}_{\mathfrak m}(k)`$. The tame character formula on this integral norm-one determinant gives $`\alpha(\det_f k)=\chi(\det\overline k)`$. Since $`\det\overline k`$ is a unit, multiplicativity gives

```math
\Phi_{\det}(\overline k^{-1}X)=\chi(\det\overline k)^{-1}\Phi_{\det}(X).
```

The two scalars cancel, so the datum is fixed by $`k`$ as well. Consequently $`F_g`$ is right invariant under $`K_\infty\times K_0`$. It is continuous and left invariant under the rational unitary subgroup by the defining automorphy of the pair theta kernel; the automorphic characters are trivial on rational determinants.

Let $`V_\infty`$ be the mass of $`K_\infty`$ under the fixed archimedean Haar measure used in $`\mu_J`$. It is positive and finite because $`K_\infty`$ is a nonempty compact group and this Haar measure is nonzero. At fixed finite component $`h`$ the archimedean integral of $`F_g`$ is therefore $`V_\infty F_g(1,h)`$. Apply [adelic quotient integration as a finite-adelic class integral](grh_integral_eq_class_integral_of_is_level.md) with the standard space $`J`$, the continuous rational-invariant function $`F_g`$, and $`K=K_0`$. The level index is $`[K_0:K_0]=1`$. The function of the finite component is right $`K_0`$-invariant, so the stabilizer intersection in the definition of the class integral is $`K_0`$ itself and its extra index is also $`1`$. Hence, with exactly the stabilizer weights in the [standard class sum](../definitions/grh_std_class_sum.md),

```math
T_g=V_\infty\sum_{\Gamma\backslash G_f(E,m)/K_0}
\bigl(h\mapsto F_g(1,h)\bigr).                                           \qquad\text{(9)}
```

The factors $`a,D,V_\infty,M_0`$ were chosen independently of the tame triple. Define the real constant

```math
C=\frac{|a|^2V_\infty^2}{DM_0^2}
```

using the totalized real division stipulated in the statement. For the fixed tame triple, $`z\ne0`$ and $`|z|^2=DL`$ imply $`D\ne0`$ and $`L\ne0`$. Thus all divisions in the following computation are legitimate; if there are no tame triples there is no computation to check. Set

```math
\gamma=\frac{aV_\infty}{zM_0}.
```

Equations (8) and (9), divided by $`zM_0\ne0`$, give the required identity for every $`g`$. Moreover,

```math
|\gamma|^2
=\frac{|a|^2V_\infty^2}{|z|^2M_0^2}
=\frac{|a|^2V_\infty^2}{DLM_0^2}
=\frac{C}{\mathcal L(S,\alpha^{-1}\upsilon_{U(1)}^d,d)}.
```

This proves both conclusions with a single constant $`C`$ for the fixed initial data. The definition by totalized division also supplies a real $`C`$ when the family of tame triples is empty.

## Formalization

```lean
lemma stdClassSum_det_modKernel_eq (he : Even m) (c : _ → ℕ) : ∃ C, ∀ {𝔪 α χ},
  IsTameFor 𝔪 α (-c ·) χ → ∃ γ, ‖γ‖ ^ 2 = C / lValueProd
  𝔪.places (α⁻¹ * upsilonU1 ^ (m / 2)) (m / 2) ∧ ∀ g, γ * stdClassSum (Kf E (Fin m))
  (modKernelI (stdSpace ..) α α 𝔪 (χ ·.det) (∏ τ, letterMinor τ id id ^ c τ) g) = 1
```

With `variable (E) {m : ℕ} [NeZero m]`. Here `modKernelI S a b 𝔪 Ψ P g h = modKernel S (stdSpace E n') a b 𝔪 Ψ P g (1, h)` and `letterMinor τ id id` is the determinant of the variable matrix at τ.
