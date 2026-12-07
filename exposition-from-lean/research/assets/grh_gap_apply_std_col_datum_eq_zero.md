---
type: lemma
title: "Vanishing coefficients at unimodular indices kill the standard column data"
status: draft
source:
  kind: note
depends_on: [grh_partner_mem_of_unimodular_vanishing, grh_freitag, grh_exists_at_places_eq, grh_local_char_apply_of_is_unit, grh_psi_apply, lib_weak_approximation_rational_group, lib_stone_weierstrass_torus, lib_haar_measure_uniqueness, grh_std_col_datum_mem_schwartz_bruhat, grh_is_partner_std_row_datum_std_col_datum, grh_has_integral_conductor_psi, grh_split_tame_char_reads_at, grh_gap_is_dual_family_rat_matrices, grh_exists_is_base_adapted_stage, grh_exists_orthonormal_ud4, grh_exists_eq_move, grh_is_ortho_integral_hyp_space, lib_adele_fundamental_domain_volume]
uses_definitions: [lib_base_change_u1_gl1, grh_cm_type_2, grh_weil_data, grh_split_tame_char, grh_space_2, grh_splitting, grh_is_base_adapted, grh_is_equivariant_lift, grh_local_char_2, grh_reads_at_2, grh_adapted_frame, grh_std_col_datum, grh_splitting_levi, grh_scale_idele, grh_represented_by, grh_reads_at_psi, grh_supported_on, grh_splitting_comp, grh_remove_planes, grh_mk_adelic_gl, lib_standard_additive_character_adeles, grh_std_form_2, grh_g_of_mat, grh_is_dual_family_2, grh_std_add_char, grh_std_lattice_psi0, grh_space_gamma, grh_quot_mean, grh_formalization_conventions, grh_std_row_datum, grh_loc_prod_2, grh_is_valuation_pair, grh_semilocal_field]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsEquivariantLift.apply_stdColDatum_eq_zero"
  module: "New.Exchange.StandardCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/StandardCoefficients.lean"
  lines: "18-78"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ with distinguished element $`\jmath`$. Let $`n,a,b,m`$ be finite index sets, $`\mu\colon V_E^\infty\to\mathbb Z`$, and $`\mathfrak c`$ a [split tame character](../definitions/grh_split_tame_char.md) of weight $`\mu`$, with character $`\nu`$ and finite set of places $`S`$. Put $`R=\prod_{w\in S}E_w`$, the product of the completions, with integral subring $`O`$, let $`\chi=\mathrm{BC}(\nu)_{S,0}`$ be the [local character](../definitions/grh_local_char_2.md) of $`R`$ attached to the [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) of $`\nu`$, and let $`x\mapsto x_S`$ be the evaluation at the places of $`S`$, which [reads the components](../definitions/grh_reads_at_2.md) at $`S`$.

Let $`X`$, $`W_1`$, $`W`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`r`$, $`s`$, $`t`$ on $`m`$, $`n`$, $`a`$. Let $`\rho`$ be a multiplicative character of $`R`$, $`M`$ a complex subspace of the functions $`\mathrm{Mat}_{m\times b}(R)\to\mathbb C`$, and $`\mathcal D`$ a complex-linear map from these functions to functions on $`G(E,r)`$ that is an [equivariant lift](../definitions/grh_is_equivariant_lift.md) on $`M`$ for $`(\mathfrak c,X,\rho)`$. Let $`D\in\mathrm{Spl}_b(X,W_1)`$ and $`D_1\in\mathrm{Spl}_{\{*\}}(W_1,W)`$ be [splittings](../definitions/grh_splitting.md), both [base-adapted](../definitions/grh_is_base_adapted.md), and let $`L'\in\mathrm{Mat}_{b\times m}(R)`$ be the block $`L'`$ of the [integral frame](../definitions/grh_adapted_frame.md) $`\mathrm{fr}^{x\mapsto x_S}_D`$. Write $`\Psi=\phi^{\mathrm{col}}_{\chi,L'}`$ for the [standard column datum](../definitions/grh_std_col_datum.md) of $`L'`$ and $`m_D`$ for the [Levi homomorphism](../definitions/grh_splitting_levi.md) of $`D`$. For $`c\in\mathrm{Mat}_{n\times b}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{b\times b}(\mathbb A_E)`$, write $`\mathsf n_D(c,e)`$ for the [radical element](grh_exists_eq_radical_elt_mul_levi.md) of $`D`$ with those parameters. For a function $`F`$ on $`G(E,r)`$ and a $`b\times b`$ matrix $`T`$ over $`E`$, write $`F^D_T(g)`$ for the Fourier coefficient of $`F`$ along the centre of the radical of $`D`$, the [Haar probability mean over matrix classes](../definitions/grh_quot_mean.md) of $`\psi_E(\mathrm{tr}(Tu))\,F(\mathsf z_D(u)g)`$, where $`u`$ is the fixed adelic representative of each class modulo rational $`b\times b`$ matrices, where $`\mathsf z_D(u)`$ is the [central radical element](grh_centre_coeff_rat_mul.md) of $`D`$ at $`u`$ and $`\psi_E`$ the standard additive character.

Let $`V'`$ be a Hermitian space with a chosen adelic point of signs $`t'`$ on $`b`$, with Gram matrix $`J_{V'}`$ and adelic point $`x_{V'}`$. Assume:

1. for all $`b\times b`$ matrices $`T`$ over $`E`$, all adelic matrices $`c`$ and $`e`$ of the sizes of the radical parameters, all $`q\in\mathrm{GL}_b(\mathbb A_E)`$ and all $`g`$ in the unitary group of $`W_1`$, if either (i) $`T=J_{V'}`$ and $`q=\xi_{\mathcal W}\,x_{V'}\,Y`$ for an adelic $`b\times b`$ matrix $`Y`$ whose finite part $`Y_f`$ satisfies $`Y_fk\in U(1)`$ for some $`k\in\mathrm{GL}_b(\widehat{\mathcal O}_E)`$, where $`\xi_{\mathcal W}`$ is the [scaling idele](../definitions/grh_scale_idele.md), $`\mathrm{GL}_b(\widehat{\mathcal O}_E)`$ the integral general linear group and $`U(1)`$ the unitary group of the identity form over $`\mathbb A_{E,f}`$, or (ii) $`T`$ is invertible and its adelic image is not [represented](../definitions/grh_represented_by.md) by $`\mathrm{diag}(t')`$ at every infinite place, then

   $`\displaystyle (\mathcal D\Psi)^D_{\jmath T}\bigl(\mathsf n_D(c,e)\,m_D(q,g)\bigr)=0;`$

2. $`\Psi\in M`$;

3. there is a bijection $`b\sqcup b\sqcup n\to m`$.

Then for every $`z\in\mathrm{Mat}_{b\times m}(R)`$ with entries in $`O`$,

```math
\mathcal D\bigl(\phi^{\mathrm{col}}_{\chi,z}\bigr)=0.
```

## Proof

The partner lemma reduces the claim to a vanishing statement for central Fourier coefficients. Weak approximation and Fourier expansion reduce that statement to the coefficients of $`\mathcal D\Psi`$ at points supported away from $`S`$. Freitag's vanishing theorem reduces these, in turn, to the unimodular indices covered by hypothesis 1. The ingredients with short proofs (means, Fourier vanishing, weak approximation, kernel stability, tameness, the shear law, the linear functional, shear invariance, and the radical–Levi algebra) are proved in Step 0′ as Claims A–L.

**Step 0 (notation and elementary facts).** Write $`F=R`$ with subring $`O`$, $`G=G(E,r)`$, and $`\mathrm{mat}(g)`$ for the adelic matrix of $`g\in G`$. Write $`\iota`$ for the diagonal embedding $`E\to\mathbb A_E`$, applied entrywise. The star $`^*`$ denotes conjugate transpose for the adelic involution. This involution is complex conjugation at the infinite components and is induced by CM conjugation on $`\mathbb A_{E,f}`$, so it exchanges the components at $`w`$ and $`\bar w`$. Moreover $`\iota(a)^*=\iota(a^*)`$. For an adelic matrix $`Y`$, $`Y_S`$ is the matrix over $`R`$ of the $`S`$-components of the finite parts of its entries. Since $`x\mapsto x_S`$ is a ring homomorphism, $`(Y_1Y_2)_S=(Y_1)_S(Y_2)_S`$. Put $`\Psi=\phi^{\mathrm{col}}_{\chi,L'}`$, $`f=\mathcal D\Psi`$, and $`\delta=\iota(\jmath)\,\xi\,\bar\xi`$ with $`\xi=\xi_{\mathcal W}`$. Since $`\bar\jmath=-\jmath`$ ([Weil datum](../definitions/grh_weil_data.md)), $`\bar\delta=-\delta`$.

Give the [finite product of completions](../definitions/grh_loc_prod_2.md) $`R`$ its product topology and Borel structure. It is a locally compact Polish ring, and $`O=\prod_{w\in S}\mathcal O_w`$ is compact and open since each $`\mathcal O_w`$ is compact and open and $`S`$ is finite. The product of the normalized local additive Haar measures is an additive Haar measure with $`\mathrm{vol}(O)=\prod_{w\in S}1=1`$. The tuple $`\varpi=(\varpi_w)_{w\in S}`$ of local uniformizers lies in $`O\cap R^\times`$, and its powers tend to zero coordinatewise. To check the [valuation-pair axiom](../definitions/grh_is_valuation_pair.md), take $`a,b\in R`$. At each $`w`$, the cyclic submodules $`\mathcal O_w a_w`$ and $`\mathcal O_w b_w`$ are comparable because $`\mathcal O_w`$ is a valuation ring. Set $`e_w=0`$ if $`\mathcal O_w b_w\subseteq\mathcal O_w a_w`$ and $`e_w=1`$ otherwise. Then $`e=(e_w)_w\in O`$ is idempotent, and the $`w`$-coordinate of $`a-e(a-b)`$ generates the larger submodule. Taking products gives $`O(a-e(a-b))=Oa+Ob`$, as required for the [semilocal field structure](../definitions/grh_semilocal_field.md).

Let $`\psi_S`$ be the [additive character](../definitions/grh_reads_at_psi.md) of $`R`$ attached to $`x\mapsto x_S`$. This map [reads the components](../definitions/grh_reads_at_2.md) at $`S`$ by [the reads-at lemma](grh_split_tame_char_reads_at.md), so $`\psi_S`$ has integral conductor by [the conductor lemma](grh_has_integral_conductor_psi.md): it is continuous, and for $`t\in R`$ we have $`\psi_S(tO)=1`$ if and only if $`t\in O`$.

(0.a) *Frames.* For a splitting $`H`$ of $`X`$ indexed by $`q`$, write $`\tilde k_H=x_X^{-1}\iota(k_H)`$, $`\tilde\ell_H=x_X^{-1}\iota(l_H)`$, $`\tilde\iota_H=x_X^{-1}\iota(i_H)x_0`$ (with $`x_0`$ the point of the target space) and $`\tilde l_H=\tilde k_H^*J_{r,\mathbb A}`$ (the coordinate matrix $`C_l`$ of the [Levi homomorphism](../definitions/grh_splitting_levi.md)). Since $`x_X^*\iota(J_X)x_X=J_{r,\mathbb A}`$, we have $`\tilde l_H=\iota(k_H^*J_X)x_X`$. Hence
$`\tilde l_H\tilde k_H=\iota(k_H^*J_Xk_H)=0`$ and $`\tilde\iota_H^*J_{r,\mathbb A}\tilde k_H=x_0^*\iota(i_H^*J_Xk_H)=0`$. Similarly $`\tilde\ell_H^*J_{r,\mathbb A}\tilde k_H=\iota(l_H^*J_Xk_H)=1`$. Write $`\tilde k=\tilde k_D`$, $`\tilde l=\tilde l_D`$, $`\tilde\iota=\tilde\iota_D`$. By the definition of the [integral frame](../definitions/grh_adapted_frame.md), $`L'=(\tilde k^*J_{r,\mathbb A})_S=\tilde l_S`$, and $`L'`$ has entries in $`O`$.

(0.a′) *Coordinates of $`D`$.* Write $`J_r=J_{r,\mathbb A}`$ and $`J_1=J_{s,\mathbb A}`$ ([standard forms](../definitions/grh_std_form_2.md)); they are Hermitian with $`J_r^2=1`$, $`J_1^2=1`$. Put $`\tilde\ell=\tilde\ell_D`$, $`C_k=\tilde\ell^*J_r`$, $`C_l=\tilde l=\tilde k^*J_r`$ and $`C_i=J_1\tilde\iota^*J_r`$, the coordinate matrices of the [Levi homomorphism](../definitions/grh_splitting_levi.md) $`m_D`$. From $`x_X^*\iota(J_X)x_X=J_r`$, $`x_{W_1}^*\iota(J_{W_1})x_{W_1}=J_1`$ and the identities of the [splitting](../definitions/grh_splitting.md) $`D`$ we get $`\tilde k^*J_r\tilde k=\tilde\ell^*J_r\tilde\ell=0`$, $`\tilde\ell^*J_r\tilde k=1`$, $`\tilde\iota^*J_r\tilde\iota=x_{W_1}^*\iota(i_D^*J_Xi_D)x_{W_1}=J_1`$ and $`\tilde\iota^*J_r\tilde k=\tilde\iota^*J_r\tilde\ell=0`$. Taking conjugate transposes where needed, these give the nine relations
$`C_k\tilde k=C_l\tilde\ell=C_i\tilde\iota=1`$ and $`C_k\tilde\ell=C_k\tilde\iota=C_l\tilde k=C_l\tilde\iota=C_i\tilde k=C_i\tilde\ell=0`$.
So the matrix with row blocks $`C_k,C_i,C_l`$ is a left inverse of $`[\tilde k\mid\tilde\iota\mid\tilde\ell]`$. This matrix is square because $`|m|=|n|+2|b|`$, so the left inverse is also a right inverse:
$`\tilde kC_k+\tilde\iota C_i+\tilde\ell C_l=1`$.
For $`a\in\mathrm{GL}_b(\mathbb A_E)`$ and $`g_0\in G(E,s)`$, the matrix of $`m_D(a,g_0)`$ is $`\tilde kaC_k+\tilde\iota\mathrm{mat}(g_0)C_i+\tilde\ell a^{-*}C_l`$. The nine relations give
$`\mathrm{mat}(m_D(a,g_0))\tilde k=\tilde ka`$, $`\mathrm{mat}(m_D(a,g_0))\tilde\iota=\tilde\iota\mathrm{mat}(g_0)`$, $`C_l\mathrm{mat}(m_D(a,g_0))=a^{-*}C_l`$ and $`C_i\mathrm{mat}(m_D(a,g_0))=\mathrm{mat}(g_0)C_i`$.
Finally, every $`g\in G`$ satisfies $`\mathrm{mat}(g)^*J_r\mathrm{mat}(g)=J_r`$, and every $`g_0\in G(E,s)`$ satisfies $`\mathrm{mat}(g_0)^*J_1\mathrm{mat}(g_0)=J_1`$.

(0.b) *Central elements and coefficients.* For a splitting $`H`$ indexed by $`q`$ and $`N\in\mathrm{Mat}_{q\times q}(\mathbb A_E)`$, $`\mathsf z_H(N)\in G`$ is the element with matrix $`1+\tilde k_H(N-N^*)\tilde l_H`$. For each class $`\bar N`$ in $`\mathrm{Mat}_{q\times q}(\mathbb A_E)/\mathrm{Mat}_{q\times q}(E)`$, let $`N`$ be its fixed representative. Then $`F^H_T(g)`$ is the integral of $`\psi_E(\mathrm{tr}(\iota(T)N))F(\mathsf z_H(N)g)`$ against Haar probability measure in $`\bar N`$, using item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The radical element $`\mathsf n_D(c,e)`$, for $`c\in\mathrm{Mat}_{n\times b}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{b\times b}(\mathbb A_E)`$, is the [element with matrix](../definitions/grh_g_of_mat.md)

```math
1-\tilde\iota\,c\,C_l+\tilde k\,c^*J_1\,C_i-\tilde k\,W(c,e)\,C_l,\qquad W(c,e)=\iota(\tfrac12)\Bigl(\iota(\jmath^{-1})(e+e^*)+c^*J_1c\Bigr).
```

We use the following three facts.

- (i) Since $`\tilde l_H\tilde k_H=0`$, multiplying matrices gives $`\mathsf z_H(N)\mathsf z_H(N')=\mathsf z_H(N+N')`$ and $`\mathsf z_H(0)=1`$. Since $`N-N^*`$ is unchanged when $`Y+Y^*`$ is added to $`N`$, also $`\mathsf z_H(N+Y+Y^*)=\mathsf z_H(N)`$.
- (ii) For $`c\in\mathrm{Mat}_{q\times q}(E)`$, the matrix of $`\mathsf z_H(\iota(c))`$ is $`x_X^{-1}\iota(u)x_X`$ with $`u=1+k_H(c-c^*)k_H^*J_X`$. Since $`k_H^*J_Xk_H=0`$ and $`(c-c^*)^*=-(c-c^*)`$, expanding gives $`u^*J_Xu=J_X`$. Hence $`\mathsf z_H(\iota(c))\in\Gamma_X`$.
- (iii) Let $`F_0`$ be continuous on $`G`$ with $`F_0(\gamma g)=F_0(g)`$ for $`\gamma\in\Gamma_X`$, and let $`h\in G`$. By (i) and (ii), $`N\mapsto F_0(\mathsf z_H(N)h)`$ is continuous and $`\mathrm{Mat}_{q\times q}(E)`$-periodic.

(0.c) *Conjugation invariance of $`\psi_E`$.* The infinite factor of $`\psi_E`$ depends only on the real parts of the infinite components. Write $`y\in\mathbb A_{E,f}`$ as $`y=a+u`$ with $`a\in E`$ and $`u\in\widehat{\mathcal O}_E`$. Then $`\bar y=\bar a+\bar u`$, and $`\mathrm{Tr}_{E/\mathbb Q}(\bar a)=\mathrm{Tr}_{E/\mathbb Q}(a)`$. By the description of the finite part in [the standard additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), $`\psi_E(\bar y)=\psi_E(y)`$ for all $`y\in\mathbb A_E`$. Since $`\mathrm{tr}(Y^*)=\overline{\mathrm{tr}Y}`$, it follows that $`\psi_E(\mathrm{tr}Y^*)=\psi_E(\mathrm{tr}Y)`$ for square adelic $`Y`$.

(0.d) *Compactness.* $`E`$ is totally complex, so $`\mathbb A_E`$ is its adele ring and $`\mathbb A_E/E`$ is compact by [the fundamental domain theorem](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md). Hence $`\mathrm{Mat}_{b\times b}(\mathbb A_E)/\mathrm{Mat}_{b\times b}(E)\cong(\mathbb A_E/E)^{b\times b}`$ is compact.

(0.e) *Primitive square matrices.* Let $`O'`$ be a subring of a commutative ring and let $`X_1,L_0`$ be square matrices over $`O'`$ with $`L_0X_1=1`$. Then $`\det L_0\det X_1=1`$, so $`X_1`$ is invertible with $`X_1^{-1}=L_0`$, and $`\det X_1`$ is a unit of $`O'`$.

(0.f) *Places.* $`S\cap\bar S=\emptyset`$ (definition of a split tame character). Let $`Q`$ be the set of finite places outside $`S\cup\bar S`$; then $`\bar Q=Q`$. For a set $`P`$ of finite places, $`e_P\in\mathbb A_E`$ is the idempotent with component $`0`$ at infinity, $`1`$ at the finite places in $`P`$ and $`0`$ elsewhere, and $`\bar e_P=e_{\bar P}`$. Thus $`\bar e_Q=e_Q`$ and $`e_Q(1-e_Q)=0`$. The adele $`1-e_Q`$ has component $`1`$ at the infinite places and at $`S\cup\bar S`$. Let $`G_f^{S}=\{h\in G_f:h_w=1\ (w\in S)\}`$. If $`h\in G_f^S`$ and $`w\in S`$, the $`\bar w`$-component of $`h^*h=1`$ reads $`\overline{h_w}^{\,t}h_{\bar w}=1`$, so $`h_{\bar w}=1`$. Hence $`G_f^S`$ is the group $`G_{f,Q}`$ of elements [supported](../definitions/grh_supported_on.md) on $`Q\cup\bar Q=Q`$. Moreover, for $`h\in G_f^S`$, $`\mathrm{mat}((1,h))_S=\mathrm{mat}((1,h)^{-1})_S=1`$.

(0.g) *Auxiliary splittings.*
- Let $`D^\vee\in\mathrm{Spl}_b(X,W_1)`$ have matrices $`(l_D,k_D,i_D)`$. The defining identities are symmetric in $`k`$ and $`l`$, because $`l^*Jk=1`$ is equivalent to $`k^*Jl=1`$ by taking conjugate transposes. Its frame matrix $`[\tilde k\mid\tilde\ell_D\mid\tilde\iota]`$ is a column permutation of that of $`D`$, so $`D^\vee`$ is base-adapted. Let $`\mathsf A=\mathrm{fr}^{x\mapsto x_S}_{D^\vee}`$ be its [integral frame](../definitions/grh_adapted_frame.md). By definition its blocks satisfy $`\mathsf A.L=\tilde k_S`$ and $`\mathsf A.K'=(\tilde k^*J_{r,\mathbb A})_S=L'`$.
- The [composite](../definitions/grh_splitting_comp.md) $`D\circ D_1\in\mathrm{Spl}_{b\sqcup\{*\}}(X,W)`$ has adelic frames $`[\tilde\ell_D\mid\tilde\iota\,\tilde\ell_{D_1}]`$, $`[\tilde k\mid\tilde\iota\,\tilde k_{D_1}]`$ and $`\tilde\iota\,\tilde\iota_{D_1}`$. Up to a column permutation, its frame matrix is therefore $`M_D\mathrm{diag}(1,M_{D_1})`$, with $`M_D,M_{D_1}`$ the frame matrices of $`D,D_1`$. At each infinite place, $`(M_D N)^*(M_DN)=N^*N=1`$ for $`N=\mathrm{diag}(1,M_{D_1})`$. The finite entries are sums of products of integral entries. Hence $`D\circ D_1`$ is [base-adapted](../definitions/grh_is_base_adapted.md).
- Let $`W_0=\mathbb H_b\oplus W`$ and $`B=s^{\mathrm{taut}}_{b,W}\in\mathrm{Spl}_b(W_0,W)`$ be the [tautological splitting](../definitions/grh_remove_planes.md). With $`x_{W_0}=\mathrm{diag}(x_H,x_W)`$, its frame matrix is $`x_{W_0}^{-1}[l_B\mid k_B\mid i_Bx_W]=\mathrm{diag}(x_H^{-1},1)`$. This matrix is orthonormal at infinity and integral by [the hyperbolic frame lemma](grh_is_ortho_integral_hyp_space.md), so $`B`$ is base-adapted.

**Step 0′ (auxiliary claims).** For a splitting $`H`$ of $`X`$ indexed by $`q`$ we use $`\tilde k_H`$, $`\tilde l_H`$, $`\mathsf z_H`$ and the coefficients $`F^H_T`$ as in (0.a) and (0.b).

**Claim A (means).** For a finite index set $`q`$ put $`B_q=\mathrm{Mat}_{q\times q}(\mathbb A_E)`$, $`\Lambda_q=\iota(\mathrm{Mat}_{q\times q}(E))`$ and $`K_q=B_q/\Lambda_q`$, with its Haar probability measure $`dq`$. For a continuous $`\Lambda_q`$-periodic $`F\colon B_q\to\mathbb C`$, let $`\mathrm{mean}(F)`$ be the integral over $`K_q`$ of $`F`$ at chosen representatives. Then:

- (i) $`F\mapsto\mathrm{mean}(F)`$ is linear;
- (ii) $`\mathrm{mean}(N\mapsto F(N+M))=\mathrm{mean}(F)`$ for every $`M\in B_q`$;
- (iii) for $`c\in\mathrm{GL}_q(E)`$, the function $`N\mapsto F(\iota(c)N\iota(c)^*)`$ is continuous and $`\Lambda_q`$-periodic, with the same mean as $`F`$.

*Proof.* As in (0.d), $`K_q\cong(\mathbb A_E/E)^{q\times q}`$ is compact. It is Hausdorff because $`E`$ is discrete in $`\mathbb A_E`$ ([the fundamental domain theorem](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md)). $`F`$ induces a continuous function $`\bar F`$ on $`K_q`$, and $`\mathrm{mean}(F)=\int_{K_q}\bar F\,dq`$ whatever the representatives. (i) is linearity of the integral. (ii) The translate $`N\mapsto F(N+M)`$ is continuous and periodic, and it induces $`\bar F`$ composed with translation by the class of $`M`$. Haar measure is translation invariant. (iii) The map $`\varphi(N)=\iota(c)N\iota(c^*)`$ (note $`\iota(c)^*=\iota(c^*)`$) is an additive homeomorphism of $`B_q`$ with inverse $`N\mapsto\iota(c^{-1})N\iota((c^*)^{-1})`$, and $`\varphi(\Lambda_q)=\Lambda_q`$. So $`F\circ\varphi`$ is continuous and periodic. Moreover $`\varphi`$ induces an isomorphism $`\bar\varphi`$ of the compact group $`K_q`$ with $`\overline{F\circ\varphi}=\bar F\circ\bar\varphi`$. By [uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), the image of $`dq`$ under $`\bar\varphi`$ is a positive multiple of $`dq`$. Both measures have mass $`1`$, so they are equal, and $`\int\bar F\circ\bar\varphi\,dq=\int\bar F\,dq`$.

**Claim B (Fourier vanishing).** For $`T\in\mathrm{Mat}_{b\times b}(E)`$ put $`\chi_T(N)=\psi_E(\mathrm{tr}(\iota(T)N))`$ on $`B_b`$. Let $`F\colon B_b\to\mathbb C`$ be continuous and $`\Lambda_b`$-periodic. Suppose that $`\mathrm{mean}(\chi_TF)=0`$ for every $`T`$ with the following property: $`\chi_T(a)=c`$ whenever $`a\in B_b`$, $`c\in\mathbb C`$ and $`cF(N+a)=F(N)`$ for all $`N`$. Then $`F=0`$.

*Proof.* By [the rational-matrix dual family](grh_gap_is_dual_family_rat_matrices.md), $`(\chi_T)_T`$ is a [dual family](../definitions/grh_is_dual_family_2.md) for $`\Lambda_b`$; we use its conditions 1–5. In particular each $`\chi_TF`$ is continuous and periodic.

First, $`\mathrm{mean}(\chi_TF)=0`$ for every $`T`$. Suppose $`T`$ lacks the property. Then there are $`a`$ and $`c`$ with $`cF(N+a)=F(N)`$ for all $`N`$ and $`\chi_T(a)\ne c`$. By Claim A(ii) and condition 3, $`\mathrm{mean}(\chi_TF)=\chi_T(a)\mathrm{mean}(N\mapsto\chi_T(N)F(N+a))`$. Multiplying by $`c`$ gives $`c\mathrm{mean}(\chi_TF)=\chi_T(a)\mathrm{mean}(\chi_TF)`$, so $`\mathrm{mean}(\chi_TF)=0`$.

Second, let $`\bar F`$ and $`\widetilde{\chi}_T`$ be the induced continuous functions on $`K_b`$, and let $`\mathcal A`$ be the linear span of the $`\widetilde{\chi}_T`$. By conditions 2 and 4, $`\chi_0=\chi_0^2`$ is nowhere zero, so $`\chi_0=1`$. Then $`\chi_T\chi_{-T}=\chi_0=1`$ and $`|\chi_T|=1`$ give $`\overline{\chi_T}=\chi_{-T}`$. So $`\mathcal A`$ is a subalgebra (condition 2) that contains the constants and is closed under complex conjugation. It separates points: if $`\chi_T(N)=\chi_T(N')`$ for all $`T`$, then $`\chi_T(N-N')=1`$ for all $`T`$ by conditions 3 and 4, so $`N-N'\in\Lambda_b`$ by condition 5. By the [Stone–Weierstrass theorem](../library/folland_real_analysis/assets/lib_stone_weierstrass_torus.md), $`\mathcal A`$ is uniformly dense in $`C(K_b)`$. By the first part and linearity, $`\int_{K_b}\bar F\varphi\,dq=0`$ for all $`\varphi\in\mathcal A`$. Approximating $`\overline{\bar F}`$ uniformly gives $`\int_{K_b}|\bar F|^2\,dq=0`$. Every nonempty open subset of $`K_b`$ has positive measure, since finitely many of its translates cover $`K_b`$. As $`|\bar F|^2`$ is continuous, $`\bar F=0`$, hence $`F=0`$.

**Claim C (weak approximation).** The set $`\{\gamma(1,h):\gamma\in\Gamma_X,\ h\in G_f^S\}`$ is dense in $`G`$.

*Proof.* $`J_X`$ is Hermitian and invertible, because $`x_X^*\iota(J_X)x_X=J_r`$ is and $`\iota`$ is injective. Let $`E^+`$ be the maximal totally real subfield of $`E`$ and $`\mathbf U`$ the unitary group of $`J_X`$, a connected linear algebraic group over $`E^+`$. For an $`E^+`$-algebra $`A'`$, $`\mathbf U(A')=\{u\in\mathrm{GL}_m(E\otimes_{E^+}A'):u^*J_Xu=J_X\}`$. Its rational points form $`U(J_X)(E)`$. For a place $`v`$ of $`E^+`$, $`\mathbf U(E^+_v)`$ is a closed subgroup of $`\prod_{w\mid v}\mathrm{GL}_m(E_w)`$; at an infinite $`v`$, $`E\otimes_{E^+}E^+_v\cong\mathbb C`$ through the chosen embedding.

Let $`g\in G`$ and let $`\mathcal U`$ be a neighbourhood of $`g`$. Put $`P=V_E^\infty\cup S\cup\bar S`$, a finite set of places closed under conjugation. By the definition of the restricted product topology, $`\mathcal U`$ contains a basic neighbourhood $`\prod_w\mathcal U_w`$ of $`g`$. Hence $`\mathcal U`$ contains every $`g'\in G`$ with $`g'_w\in\mathcal U_w`$ for $`w\in P`$ and $`g'_w=g_w`$ for $`w\notin P`$. The element $`u_0=x_Xgx_X^{-1}`$ satisfies $`u_0^*\iota(J_X)u_0=\iota(J_X)`$, so its components lie in $`\mathbf U(E^+_v)`$ for every $`v`$. Let $`P^+`$ be the finite set of places of $`E^+`$ below $`P`$; every place of $`E`$ above $`P^+`$ lies in $`P`$. By [weak approximation for rational groups](../library/platonov_algebraic_groups/assets/lib_weak_approximation_rational_group.md), which applies to unitary groups, there is $`\gamma_0\in U(J_X)(E)`$ with $`\iota(\gamma_0)_w\in x_{X,w}\,\mathcal U_w\,x_{X,w}^{-1}`$ for all $`w\in P`$; these sets are open neighbourhoods of the components of $`u_0`$. Put $`\gamma=x_X^{-1}\iota(\gamma_0)x_X\in\Gamma_X`$. Then $`\gamma_w\in\mathcal U_w`$ for $`w\in P`$. Let $`h`$ be the finite matrix with $`h_w=1`$ for $`w\in S\cup\bar S`$ and $`h_w=(\gamma^{-1}g)_w`$ at the other finite places. It differs from the finite part of $`\gamma^{-1}g\in G`$ at finitely many places only. Since $`S\cup\bar S`$ is closed under conjugation, $`h^*h=1`$ still holds, so $`h\in G_f^S`$. Then $`\gamma(1,h)`$ has component $`\gamma_w\in\mathcal U_w`$ at $`w\in P`$ and $`g_w`$ at $`w\notin P`$, so $`\gamma(1,h)\in\mathcal U`$.

**Claim D (kernel stability).** Let $`g\in\mathrm{GL}_m(R)`$, and let $`\Theta\in M`$ satisfy $`\mathcal D\Theta=0`$. Then $`\Theta_g(y)=\Theta(gy)`$ lies in $`M`$ and $`\mathcal D\Theta_g=0`$.

*Proof.* By [the lifting lemma](grh_exists_at_places_eq.md) at $`S`$, there is $`k\in G_f`$ with $`k_S=g`$ and $`k_w=1`$ at every finite $`w`$ with $`w\notin S`$ and $`\bar w\notin S`$. Thus $`k\in G_{f,S}`$. Condition 3 of an [equivariant lift](../definitions/grh_is_equivariant_lift.md) gives $`\Theta_g\in M`$ and $`\mathcal D\Theta_g(x'(1,k))=\rho(\det g)\,\mathcal D\Theta(x')=0`$ for all $`x'\in G`$. As $`x'\mapsto x'(1,k)`$ is a bijection of $`G`$, $`\mathcal D\Theta_g=0`$.

**Claim E (tameness).** Let $`k_w`$ be the residue field of $`E_w`$ and $`\mathfrak m_w`$ the maximal ideal of $`\mathcal O_w`$. Put $`\kappa=\prod_{w\in S}k_w`$, let $`\pi\colon O\to\kappa`$ be the product of the reductions, and put $`\eta(t)=\prod_{w\in S}\psi_w^{-1}(t_w)`$. Here $`\psi_w`$ are the residue characters of $`\mathfrak c`$ and $`\psi_w^{-1}`$ is the inverse multiplicative character, $`0`$ at $`0`$. Then $`\chi`$ is tame with this residue datum:

- (1) $`\kappa`$ is a finite commutative ring, and $`\pi`$ is a surjective ring homomorphism with $`\pi(x)=0`$ if and only if $`\varpi^{-1}x\in O`$;
- (2) $`\eta`$ is a multiplicative character of $`\kappa`$, and for every nonzero $`t\in\kappa`$ some $`c\in\kappa`$ has $`\eta(1+ct)\notin\{0,1\}`$;
- (3) for $`x\in O`$, $`\eta(\pi(x))=\chi(x)^{-1}`$ if $`x\in O^\times`$, and $`\eta(\pi(x))=0`$ otherwise.

*Proof.* Here $`O=\prod_{w\in S}\mathcal O_w`$. The distinguished unit $`\varpi`$ of $`R`$ is the tuple $`(\varpi_w)_w`$ of the chosen uniformizers; this is the semilocal structure on $`\prod_{w\in S}E_w`$. (1) The residue fields of the local fields $`E_w`$ are finite, and reductions are surjective ring homomorphisms. Moreover $`\pi(x)=0`$ iff $`x_w\in\varpi_w\mathcal O_w`$ for every $`w`$, iff $`\varpi^{-1}x\in O`$. (2) $`\eta`$ is a product of multiplicative characters composed with the projections, hence multiplicative with $`\eta(1)=1`$. Let $`t\ne0`$, say $`t_w\ne0`$. Since $`w\in S`$, $`\psi_w\ne1`$ ([split tame character](../definitions/grh_split_tame_char.md)), so some $`y\in k_w^\times`$ has $`\psi_w(y)\ne1`$. Let $`c\in\kappa`$ have component $`(y-1)t_w^{-1}`$ at $`w`$ and $`0`$ elsewhere. Then $`1+ct`$ has component $`y`$ at $`w`$ and $`1`$ elsewhere, so $`\eta(1+ct)=\psi_w(y)^{-1}\notin\{0,1\}`$. (3) If $`x\in O^\times`$, [the unit formula for the local character](grh_local_char_apply_of_is_unit.md) with $`k=0`$ gives $`\chi(x)=\prod_{w}\psi_w(x_w\bmod\mathfrak m_w)`$, a product of nonzero numbers. Hence $`\chi(x)^{-1}=\prod_w\psi_w^{-1}(x_w\bmod\mathfrak m_w)=\eta(\pi(x))`$. If $`x\in O`$ is not a unit, some $`x_w\in\mathfrak m_w`$, so $`\pi(x)_w=0`$ and $`\eta(\pi(x))=0`$.

**Claim F (shear law).** Let $`H`$ be a splitting of $`X`$ indexed by $`q`$, and let $`T\in\mathrm{Mat}_{q\times q}(E)`$ and $`\Theta\in M`$. Let $`a'`$ be a finite index set, and let $`\nu\in G`$, $`c\in\mathrm{Mat}_{m\times a'}(\mathbb A_E)`$, $`d\in\mathrm{Mat}_{a'\times m}(\mathbb A_E)`$ and $`B'\in\mathrm{Mat}_{m\times m}(\mathbb A_E)`$ satisfy $`\mathrm{mat}(\nu)=1+e_Scd-\bar e_SB'`$ and $`dc=0`$. For $`x\in G`$ put $`\Theta'(y)=\Theta\bigl(y+(\mathrm{mat}(x)^{-1}c)_S(d\mathrm{mat}(x))_Sy\bigr)`$. Then $`\Theta'\in M`$ and $`(\mathcal D\Theta')^H_T(x)=(\mathcal D\Theta)^H_T(\nu^{-1}x)`$.

*Proof.* Put $`c'=\mathrm{mat}(x)^{-1}c`$, $`d'=d\mathrm{mat}(x)`$ and $`g=x^{-1}\nu x`$. Since $`e_S`$ and $`\bar e_S`$ are scalars, $`\mathrm{mat}(g)=1+e_Sc'd'-\bar e_S\mathrm{mat}(x)^{-1}B'\mathrm{mat}(x)`$. The adeles $`e_S,\bar e_S`$ vanish at the infinite places and at the finite places outside $`S\cup\bar S`$. So $`g=(1,h)`$ with $`h\in G_{f,S}`$. At $`w\in S`$ we have $`(e_S)_w=1`$ and $`(\bar e_S)_w=0`$ by (0.f), so $`h_w=1+(c'd')_w`$ and $`h_S=1+c'_Sd'_S`$. Condition 3 of an equivariant lift, applied to $`\Theta`$ and $`h`$, gives that $`y\mapsto\Theta(h_Sy)=\Theta'(y)`$ lies in $`M`$, and that $`\mathcal D\Theta'(y'(1,h))=\rho(\det h_S)\,\mathcal D\Theta(y')`$ for $`y'\in G`$. By Sylvester's determinant identity, $`\det h_S=\det(1+d'_Sc'_S)=\det(1+(dc)_S)=1`$, and $`\rho(1)=1`$. Taking $`y'=\mathsf z_H(N)\nu^{-1}x`$ gives $`\mathcal D\Theta'(\mathsf z_H(N)x)=\mathcal D\Theta(\mathsf z_H(N)\nu^{-1}x)`$ for all $`N`$. Multiplying by $`\psi_E(\mathrm{tr}(\iota(T)N))`$ and taking means gives the claim.

**Claim G (linear functional).** Let $`H`$ be a splitting of $`X`$ indexed by $`q`$, and let $`T\in\mathrm{Mat}_{q\times q}(E)`$ and $`x\in G`$. There is a complex-linear functional $`L`$ on the space of all functions $`\mathrm{Mat}_{m\times b}(R)\to\mathbb C`$ such that for every $`\Theta\in M`$:

1. $`L(\Theta)=(\mathcal D\Theta)^H_T(x)`$;
2. for every $`z\in\mathrm{Mat}_{q\times q}(R)`$, the function $`\Theta_z(y)=\Theta\bigl(y+(\mathrm{mat}(x)^{-1}\tilde k_H)_S\,z\,(\tilde l_H\mathrm{mat}(x))_Sy\bigr)`$ lies in $`M`$, and $`L(\Theta_z)=\psi_S\bigl(\mathrm{tr}((\delta^{-1}\iota(T))_Sz)\bigr)L(\Theta)`$.

*Proof.* Let $`\Theta\in M`$. Then $`\mathcal D\Theta`$ is continuous and left $`\Gamma_X`$-invariant (condition 2). By (0.b)(iii) and condition 1 of the dual family (Claim B, with $`q`$ in place of $`b`$), the integrand $`N\mapsto\psi_E(\mathrm{tr}(\iota(T)N))\,\mathcal D\Theta(\mathsf z_H(N)x)`$ is continuous and periodic. By Claim A(i) and linearity of $`\mathcal D`$, the map $`\Theta\mapsto(\mathcal D\Theta)^H_T(x)`$ is linear on $`M`$. Choose a complement of $`M`$ in the space of all functions, and let $`L`$ be this map on $`M`$ and $`0`$ on the complement. Then part 1 holds.

*Translation.* Let $`f_1`$ be continuous and left $`\Gamma_X`$-invariant, and let $`M'\in\mathrm{Mat}_{q\times q}(\mathbb A_E)`$ and $`g\in G`$. By (0.b)(i), $`\mathsf z_H(N)\mathsf z_H(M')=\mathsf z_H(N+M')`$. Apply Claim A(ii) to $`N\mapsto\psi_E(\mathrm{tr}(\iota(T)(N-M')))f_1(\mathsf z_H(N)g)`$ and the translation by $`M'`$. With additivity of $`\psi_E`$ this gives

```math
(f_1)^H_T(\mathsf z_H(M')g)=\psi_E\bigl(-\mathrm{tr}(\iota(T)M')\bigr)\,(f_1)^H_T(g).
```

*Part 2.* Let $`z\in\mathrm{Mat}_{q\times q}(R)`$. Let $`N`$ be the adelic matrix whose entries have infinite components $`0`$, components the entries of $`z`$ at $`w\in S`$, and $`0`$ at the other finite places. These are finite adeles, since only finitely many components are nonzero. Then $`N_S=z`$ and $`e_SN=N`$. By (0.b), $`\nu:=\mathsf z_H(N)`$ has matrix $`1+\tilde k_H(N-N^*)\tilde l_H=1+e_S(\tilde k_HN)\tilde l_H-\bar e_S\,\tilde k_HN^*\tilde l_H`$, because $`N^*=\bar e_SN^*`$. Moreover $`\tilde l_H\tilde k_HN=0`$ by (0.a). So Claim F applies with $`(c,d,B')=(\tilde k_HN,\tilde l_H,\tilde k_HN^*\tilde l_H)`$. Since $`(\mathrm{mat}(x)^{-1}\tilde k_HN)_S=(\mathrm{mat}(x)^{-1}\tilde k_H)_Sz`$, it gives $`\Theta_z\in M`$ and $`(\mathcal D\Theta_z)^H_T(x)=(\mathcal D\Theta)^H_T(\mathsf z_H(-N)x)`$; here $`\nu^{-1}=\mathsf z_H(-N)`$ by (0.b)(i). By the translation identity, this equals $`\psi_E(\mathrm{tr}(\iota(T)N))\,(\mathcal D\Theta)^H_T(x)`$.

It remains to show $`\psi_E(\mathrm{tr}(\iota(T)N))=\psi_S(\mathrm{tr}((\delta^{-1}\iota(T))_Sz))`$. The adele $`y_1=\mathrm{tr}(\iota(T)N)`$ has infinite components $`0`$, so $`\psi_E(y_1)=\psi_{E,f}(y_{1,f})`$ by the definition of [the standard additive character](../definitions/grh_std_add_char.md). On the other side, $`x\mapsto x_S`$ is a ring homomorphism, so $`\mathrm{tr}((\delta^{-1}\iota(T))_Sz)=\mathrm{tr}((\delta^{-1}\iota(T)N)_S)`$, which is the image of $`y_2=\mathrm{tr}(\delta^{-1}\iota(T)N)_f`$. By [the value formula](grh_psi_apply.md) for $`\psi_S`$ and the definition of [the Weil-data character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$, $`\psi_S((y_2)_S)=\psi_0(e_Sy_2)=\psi_{E,f}(\iota(\jmath)\alpha\bar\alpha\,e_Sy_2)`$, where $`\alpha`$ is the finite part of $`\xi`$. The finite part of $`\delta`$ is $`\iota(\jmath)\alpha\bar\alpha`$ and $`e_SN=N`$, so $`\iota(\jmath)\alpha\bar\alpha\,e_Sy_2=y_{1,f}`$. With part 1, $`L(\Theta_z)=(\mathcal D\Theta_z)^H_T(x)=\psi_S(\mathrm{tr}((\delta^{-1}\iota(T))_Sz))\,L(\Theta)`$.

**Claim H (shear invariance).** Let $`s_1\in\mathrm{Mat}_{b\times m}(R)`$ have entries in $`O`$. Let $`u\in\mathrm{Mat}_{m\times\{*\}}(R)`$ and $`r_1\in\mathrm{Mat}_{\{*\}\times m}(R)`$ satisfy $`s_1u=0`$ and $`r_1u=0`$. Let $`\Lambda`$ be a linear functional on the space of all functions $`\mathrm{Mat}_{m\times b}(R)\to\mathbb C`$ such that $`\Lambda(y\mapsto\Theta(y+uz_1s_1y))=\Lambda(\Theta)`$ for all $`\Theta\in M`$ and $`z_1\in\mathrm{Mat}_{\{*\}\times b}(R)`$. Let $`\phi=\phi^{\mathrm{col}}_{\chi,s_1}`$ and $`\phi_{r_1}(y)=\phi(y+ur_1y)`$. If $`\phi\in M`$ and $`\phi_{r_1}\in M`$, then $`\Lambda(\phi_{r_1})=\Lambda(\phi)`$.

*Proof.* Let $`O_{m\times b}=\mathrm{Mat}_{m\times b}(O)`$, a compact open subgroup of $`\mathrm{Mat}_{m\times b}(R)`$, with Haar probability measure $`dt`$. For $`t\in O_{m\times b}`$ let $`\tau_t(y)=y+ur_1ts_1y`$. Since $`s_1u=0`$, we have $`s_1\tau_t(y)=s_1y`$ and $`\tau_{-t}\circ\tau_t=\mathrm{id}`$.

(a) *Averaging.* For $`\Theta\in M`$ put $`A\Theta(y)=\int\Theta(\tau_ty)\,dt`$. We show $`\Lambda(A\Theta)=\Lambda(\Theta)`$. By condition 1, $`\Theta`$ is locally constant with compact support $`C`$. The sets $`\mathrm{Mat}_{m\times b}(\varpi^kO)`$, $`k\ge0`$, are open subgroups forming a neighbourhood basis of $`0`$. Cover $`C`$ by finitely many cosets $`y_j+V_j`$ of such subgroups on which $`\Theta`$ is constant, and let $`V=\bigcap_jV_j`$. Then $`\Theta(y+\varepsilon)=\Theta(y)`$ for all $`y`$ and $`\varepsilon\in V`$:

- if $`y\in C`$, both points lie in the same coset $`y_j+V_j`$;
- if $`y+\varepsilon\in C`$, apply the previous case to $`y+\varepsilon`$ and $`-\varepsilon`$;
- otherwise both values are $`0`$.

The set $`s_1C`$ is compact, so there is an open subgroup $`V'\subseteq O_{m\times b}`$ with $`ur_1\varepsilon v\in V`$ for all $`\varepsilon\in V'`$ and $`v\in s_1C`$. Let $`t\in O_{m\times b}`$, $`\varepsilon\in V'`$ and $`y`$ arbitrary. If neither $`\tau_ty`$ nor $`\tau_{t+\varepsilon}y`$ lies in $`C`$, both values of $`\Theta`$ vanish. Otherwise $`s_1y=s_1\tau_ty=s_1\tau_{t+\varepsilon}y\in s_1C`$. Then $`\tau_{t+\varepsilon}y=\tau_ty+ur_1\varepsilon s_1y`$ with $`ur_1\varepsilon s_1y\in V`$, so the values agree. Hence $`t\mapsto\Theta\circ\tau_t`$ is constant on the cosets of $`V'`$, which are finitely many because $`O_{m\times b}`$ is compact. So $`A\Theta=\sum_j\mathrm{vol}(t_j+V')\,\Theta\circ\tau_{t_j}`$, with weights summing to $`1`$. Each $`\Theta\circ\tau_{t_j}`$ is $`y\mapsto\Theta(y+uz_1s_1y)`$ with $`z_1=r_1t_j`$, so $`\Lambda(\Theta\circ\tau_{t_j})=\Lambda(\Theta)`$. By linearity, $`\Lambda(A\Theta)=\Lambda(\Theta)`$.

(b) *$`A\phi_{r_1}=A\phi`$.* Fix $`y`$. Since $`r_1u=0`$, $`r_1\tau_ty=r_1y`$, so $`\phi_{r_1}(\tau_ty)=\phi\bigl(y+u(r_1ts_1y+r_1y)\bigr)`$. Suppose first that $`\phi(y+u\rho)=0`$ for every $`\rho\in\mathrm{Mat}_{\{*\}\times b}(R)`$. Then $`\phi_{r_1}(\tau_ty)`$ and $`\phi(\tau_ty)`$ vanish for all $`t`$. Otherwise pick $`\rho`$ with $`\phi(y+u\rho)\ne0`$. By the definition of the [standard column datum](../definitions/grh_std_col_datum.md), $`y'=y+u\rho`$ has entries in $`O`$ and $`\det(s_1y')\in O^\times`$. Now $`s_1y'=s_1y`$. So $`s_1y`$ is invertible, and its inverse $`p_1=(\det s_1y)^{-1}\mathrm{adj}(s_1y)`$ has entries in $`O`$. Put $`t_0=y'p_1\in O_{m\times b}`$. Then $`r_1t_0s_1y=r_1y'=r_1y`$. Hence $`r_1(t+t_0)s_1y=r_1ts_1y+r_1y`$ and $`\phi_{r_1}(\tau_ty)=\phi(\tau_{t+t_0}y)`$. By translation invariance of $`dt`$, $`A\phi_{r_1}(y)=A\phi(y)`$.

(c) By (a) for $`\phi_{r_1}`$ and for $`\phi`$, and by (b), $`\Lambda(\phi_{r_1})=\Lambda(A\phi_{r_1})=\Lambda(A\phi)=\Lambda(\phi)`$.

**Claim I (radical–Levi decomposition).** Let $`g\in G`$ and $`a\in\mathrm{Mat}_{b\times b}(\mathbb A_E)`$ with $`\mathrm{mat}(g)\tilde k=\tilde ka`$. Then $`a\in\mathrm{GL}_b(\mathbb A_E)`$, and there are $`c\in\mathrm{Mat}_{n\times b}(\mathbb A_E)`$, $`e\in\mathrm{Mat}_{b\times b}(\mathbb A_E)`$ and $`g_0\in G(E,s)`$ with $`g=\mathsf n_D(c,e)\,m_D(a,g_0)`$.

*Proof.* We use the relations of (0.a′). Put $`P=\mathrm{mat}(g)`$. Then $`(C_kP^{-1}\tilde k)a=C_k\tilde k=1`$, so $`a`$ is invertible. Since $`P^*J_rP=J_r`$, we have $`J_rP=P^{-*}J_r`$, and so $`C_lP=\tilde k^*P^{-*}J_r=(P^{-1}\tilde k)^*J_r=a^{-*}C_l`$. Put $`X_1=C_kP`$ and $`Y=C_iP`$. Multiplying $`P`$ on the left by $`\tilde kC_k+\tilde\iota C_i+\tilde\ell C_l=1`$ gives

```math
P=\tilde kX_1+\tilde\iota Y+\tilde\ell a^{-*}C_l,
```

and $`X_1\tilde k=C_k\tilde ka=a`$, $`Y\tilde k=0`$. Put $`g_0=Y\tilde\iota`$, $`c=-Y\tilde\ell a^*`$, $`Z=X_1\tilde\ell a^*`$ and $`e=-\iota(\jmath)Z`$. Then $`P\tilde\iota=\tilde kX_1\tilde\iota+\tilde\iota g_0`$ and $`P\tilde\ell=\tilde kX_1\tilde\ell+\tilde\iota Y\tilde\ell+\tilde\ell a^{-*}`$. We expand three Gram products with the Gram relations of (0.a′).

- (i) $`(P\tilde\iota)^*J_r(P\tilde\iota)=g_0^*J_1g_0`$ equals $`\tilde\iota^*J_r\tilde\iota=J_1`$. Since $`J_1`$ is invertible, $`g_0`$ is invertible, so $`g_0\in G(E,s)`$.
- (ii) $`(P\tilde\iota)^*J_r(P\tilde\ell)=(X_1\tilde\iota)^*a^{-*}+g_0^*J_1Y\tilde\ell`$ equals $`\tilde\iota^*J_r\tilde\ell=0`$. Hence $`X_1\tilde\iota=-a\tilde\ell^*Y^*J_1g_0=c^*J_1g_0`$.
- (iii) $`(P\tilde\ell)^*J_r(P\tilde\ell)=(X_1\tilde\ell)^*a^{-*}+(Y\tilde\ell)^*J_1(Y\tilde\ell)+a^{-1}X_1\tilde\ell`$ equals $`\tilde\ell^*J_r\tilde\ell=0`$. Multiplying by $`a`$ on the left and $`a^*`$ on the right gives $`Z^*+c^*J_1c+Z=0`$.

Multiplying $`X_1`$ and $`Y`$ on the right by the identity of (0.a′) gives $`X_1=aC_k+c^*J_1g_0C_i+Za^{-*}C_l`$ and $`Y=g_0C_i-ca^{-*}C_l`$. Hence

```math
P=\tilde kaC_k+\tilde\iota g_0C_i+\tilde\ell a^{-*}C_l-\tilde\iota ca^{-*}C_l+\tilde kc^*J_1g_0C_i+\tilde kZa^{-*}C_l .
```

Let $`\mathsf m`$ and $`\mathsf n`$ be the matrices of $`m_D(a,g_0)`$ and $`\mathsf n_D(c,e)`$. By (0.a′), $`C_l\mathsf m=a^{-*}C_l`$ and $`C_i\mathsf m=g_0C_i`$, so

```math
\mathsf n\mathsf m=\mathsf m-\tilde\iota ca^{-*}C_l+\tilde kc^*J_1g_0C_i-\tilde kW(c,e)a^{-*}C_l .
```

Since $`\bar\jmath=-\jmath`$, $`e^*=\iota(\jmath)Z^*`$, so $`\iota(\jmath^{-1})(e+e^*)=Z^*-Z`$. By (iii), $`W(c,e)=\tfrac12(Z^*-Z-Z-Z^*)=-Z`$. Comparing the two displays gives $`\mathsf n\mathsf m=P`$, that is, $`g=\mathsf n_D(c,e)m_D(a,g_0)`$.

**Claim J (conjugation law).** For $`a\in\mathrm{GL}_b(\mathbb A_E)`$, $`c\in\mathrm{Mat}_{n\times b}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{b\times b}(\mathbb A_E)`$,

```math
m_D(a,1)\,\mathsf n_D(c,e)=\mathsf n_D(ca^*,aea^*)\,m_D(a,1).
```

*Proof.* Let $`\mathsf m`$ be the matrix of $`m_D(a,1)`$. By (0.a′), $`\mathsf m\tilde\iota=\tilde\iota`$, $`\mathsf m\tilde k=\tilde ka`$, $`C_l\mathsf m=a^{-*}C_l`$ and $`C_i\mathsf m=C_i`$. Hence the matrix of the left side is $`\mathsf m-\tilde\iota cC_l+\tilde kac^*J_1C_i-\tilde kaW(c,e)C_l`$. Since $`\iota(\tfrac12)`$ and $`\iota(\jmath^{-1})`$ are scalars, $`W(ca^*,aea^*)=aW(c,e)a^*`$. So the matrix of the right side is $`\mathsf m-\tilde\iota ca^*a^{-*}C_l+\tilde kac^*J_1C_i-\tilde kaW(c,e)a^*a^{-*}C_l`$, which is the same.

**Claim K (rational Levi elements).** For $`a_1\in\mathrm{GL}_b(E)`$, $`m_D(\iota(a_1),1)\in\Gamma_X`$.

*Proof.* Since $`x_X^{-*}J_r=\iota(J_X)x_X`$, we have $`C_k=\iota(l_D^*J_X)x_X`$, $`C_l=\iota(k_D^*J_X)x_X`$ and $`C_i=J_1x_{W_1}^*\iota(i_D^*J_X)x_X`$. From $`x_{W_1}^*\iota(J_{W_1})x_{W_1}=J_1`$ and $`J_1^2=1`$, $`J_{W_1}`$ is invertible and $`x_{W_1}J_1x_{W_1}^*=\iota(J_{W_1}^{-1})`$. Substituting into the matrix of $`m_D(\iota(a_1),1)`$ gives $`x_X^{-1}\iota(u)x_X`$ with

```math
u=k_Da_1l_D^*J_X+i_DJ_{W_1}^{-1}i_D^*J_X+l_Da_1^{-*}k_D^*J_X\in\mathrm{Mat}_{m\times m}(E).
```

Write $`\mathsf m`$ for this matrix; it satisfies $`\mathsf m^*J_r\mathsf m=J_r`$. Hence $`\iota(u^*J_Xu)=x_X^{-*}\mathsf m^*J_r\mathsf m\,x_X^{-1}=x_X^{-*}J_rx_X^{-1}=\iota(J_X)`$. As $`\iota`$ is injective, $`u^*J_Xu=J_X`$, and $`u`$ is invertible because $`J_X`$ is. So $`u\in U(J_X)(E)`$ and $`m_D(\iota(a_1),1)\in\Gamma_X`$ ([rational subgroup](../definitions/grh_space_gamma.md)).

**Claim L (congruence law).** Let $`f_1`$ be continuous and left $`\Gamma_X`$-invariant. Let $`T\in\mathrm{Mat}_{b\times b}(E)`$, $`\gamma\in\Gamma_X`$ and $`c\in\mathrm{Mat}_{b\times b}(E)`$ with $`\mathrm{mat}(\gamma)\tilde k=\tilde k\iota(c)`$. Then $`(f_1)^D_T(\gamma g)=(f_1)^D_{c^*Tc}(g)`$ for every $`g\in G`$.

*Proof.* Put $`a=\iota(c)`$. As in Claim I, $`a`$ is invertible, so $`\iota(\det c)\ne0`$ and $`c\in\mathrm{GL}_b(E)`$. From $`\mathrm{mat}(\gamma)^{-1}\tilde k=\tilde ka^{-1}`$ and $`J_r\mathrm{mat}(\gamma)=\mathrm{mat}(\gamma)^{-*}J_r`$ we get $`\tilde l\mathrm{mat}(\gamma)=(\mathrm{mat}(\gamma)^{-1}\tilde k)^*J_r=a^{-*}\tilde l`$. Hence

```math
\mathrm{mat}(\gamma)^{-1}\bigl(1+\tilde k(N-N^*)\tilde l\bigr)\mathrm{mat}(\gamma)=1+\tilde ka^{-1}(N-N^*)a^{-*}\tilde l,
```

that is, $`\mathsf z_D(N)\gamma=\gamma\,\mathsf z_D(a^{-1}Na^{-*})`$. By $`\Gamma_X`$-invariance, $`f_1(\mathsf z_D(N)\gamma g)=f_1(\mathsf z_D(a^{-1}Na^{-*})g)`$. Let $`h_1(N)=\psi_E(\mathrm{tr}(\iota(c^*Tc)N))\,f_1(\mathsf z_D(N)g)`$, a continuous periodic function by (0.b)(iii); its mean is $`(f_1)^D_{c^*Tc}(g)`$. Since $`a^*\iota(T)a=\iota(c^*Tc)`$, we have $`\mathrm{tr}(\iota(c^*Tc)a^{-1}Na^{-*})=\mathrm{tr}(\iota(T)N)`$. Hence

```math
h_1(a^{-1}Na^{-*})=\psi_E\bigl(\mathrm{tr}(\iota(T)N)\bigr)\,f_1(\mathsf z_D(N)\gamma g).
```

The mean of the right side is $`(f_1)^D_T(\gamma g)`$. By Claim A(iii) with $`c^{-1}`$ in place of $`c`$, it equals $`\mathrm{mean}(h_1)=(f_1)^D_{c^*Tc}(g)`$.

**Step 1 (the partner lemma).** Choose a bijection from hypothesis 3 and precompose it with the canonical rebracketing if necessary to obtain $`\sigma\colon b\sqcup(b\sqcup n)\to m`$. Use this $`\sigma`$ in the [standard row datum](../definitions/grh_std_row_datum.md) $`\phi^{\mathrm{row}}_{\chi,z}(x)`$, placing the rows of $`z`$ and $`x`$ at the images of the first and second summands, respectively. Let $`P=\{\Psi'\in M:\mathcal D\Psi'=0\}`$, a complex subspace. Apply [the partner lemma](grh_partner_mem_of_unimodular_vanishing.md) with $`n:=m`$, $`a:=b\sqcup n`$, $`e:=\sigma`$, the middle index of the frame equal to $`n`$, the frame $`\mathsf A`$, the character $`\psi:=\psi_S`$, $`\mathcal M:=M`$, $`U`$ the set of matrices with a left inverse over $`R`$, $`\Phi=\phi^{\mathrm{row}}_{\chi,z}`$ and $`\Psi_z:=\phi^{\mathrm{col}}_{\chi,z}`$ in place of $`\Psi`$. The hypotheses hold as follows.

- $`\chi`$ is tame by Claim E.
- For $`g\in\mathrm{GL}_m(R)`$ and $`\Psi''\in P`$, the function $`y\mapsto\Psi''(gy)`$ lies in $`P`$ by Claim D (kernel stability).
- Every element of $`P\subseteq M`$ is locally constant, compactly supported and vanishes outside $`U`$ (condition 1 of an [equivariant lift](../definitions/grh_is_equivariant_lift.md)).
- $`\Psi_z`$ is locally constant by [the Schwartz–Bruhat lemma](grh_std_col_datum_mem_schwartz_bruhat.md), since $`z`$ is integral.
- $`\phi^{\mathrm{row}}_{\chi,z}`$ and $`\Psi_z`$ are partners for $`(O,\sigma,\chi)`$ by [the partner lemma for standard data](grh_is_partner_std_row_datum_std_col_datum.md), applied to the integral matrix $`z`$ and the same bijection $`\sigma`$.

By (0.g), the functions of the lemma are $`S_u(y)=\Psi(y+\tilde k_S\,u\,L'y)`$ for $`u\in\mathrm{Mat}_{b\times b}(R)`$, and $`S_0=\Psi`$. Once (a) and (b) of the lemma are verified (Steps 2–7), it gives $`\Psi_z\in P`$, that is, $`\mathcal D(\phi^{\mathrm{col}}_{\chi,z})=0`$.

**Step 2 ((a): $`S_u\in M`$).** Apply Claim G (linear functional) with $`H=D`$, $`T=0`$ and $`x=1`$ to $`\Psi\in M`$ (hypothesis 2). Part 2 gives $`y\mapsto\Psi(y+\tilde k_S u\tilde l_S y)\in M`$, and this function is $`S_u`$.

**Step 3 (reduction of (b)).** Let $`\Psi'\in M`$ satisfy the premise of (b):

(★) $`\Lambda(\Psi')=0`$ for every $`T_1\in\mathrm{Mat}_{b\times b}(R)`$ and every linear functional $`\Lambda`$ such that $`\Lambda(S_u)=\psi_S(\mathrm{tr}(T_1u))\Lambda(S_0)`$ for all $`u`$ and such that $`\Lambda(S_0)=0`$ when $`T_1`$ is primitive.

We show $`\mathcal D\Psi'=0`$, which gives $`\Psi'\in P`$. The function $`\mathcal D\Psi'`$ is continuous and left $`\Gamma_X`$-invariant (condition 2). By Claim C (weak approximation; $`S`$ is finite), the elements $`\gamma(1,h)`$ with $`\gamma\in\Gamma_X`$ and $`h\in G_f^S`$ are dense in $`G`$, and $`\mathcal D\Psi'(\gamma(1,h))=\mathcal D\Psi'((1,h))`$. So it suffices to show $`\mathcal D\Psi'((1,h))=0`$ for $`h\in G_f^S`$. Fix $`h`$, put $`x=(1,h)`$, and let $`F_1(N)=\mathcal D\Psi'(\mathsf z_D(N)x)`$ on $`B_1=\mathrm{Mat}_{b\times b}(\mathbb A_E)`$. By (0.b)(iii), $`F_1`$ is continuous and $`\mathrm{Mat}_{b\times b}(E)`$-periodic, and $`B_1/\mathrm{Mat}_{b\times b}(E)`$ is compact by (0.d). The characters $`\chi_T(N)=\psi_E(\mathrm{tr}(\iota(T)N))`$, $`T\in\mathrm{Mat}_{b\times b}(E)`$, form a dual family for $`\mathrm{Mat}_{b\times b}(E)`$ by [the rational-matrix dual family](grh_gap_is_dual_family_rat_matrices.md). The mean of $`\chi_TF_1`$ is $`(\mathcal D\Psi')^D_T(x)`$. By Claim B (Fourier vanishing, with $`F=F_1`$) and $`F_1(0)=\mathcal D\Psi'(x)`$, it suffices to show $`(\mathcal D\Psi')^D_T(x)=0`$ for every $`T`$ with property

(C) $`\chi_T(a)=c`$ whenever $`a\in B_1`$, $`c\in\mathbb C`$ and $`cF_1(N+a)=F_1(N)`$ for all $`N`$.

**Step 4 (applying (★)).** Fix $`T`$ with (C).

(4.a) *$`T^*=-T`$.* For $`Y\in B_1`$, (0.b)(i) gives $`F_1(N+Y+Y^*)=F_1(N)`$, so (C) gives $`\psi_E(\mathrm{tr}(\iota(T)(Y+Y^*)))=1`$. Now $`\mathrm{tr}(\iota(T)Y^*)=\overline{\mathrm{tr}(\iota(T^*)Y)}`$. By (0.c) and additivity, $`\psi_E(\mathrm{tr}(\iota(T+T^*)Y))=1`$ for all $`Y`$. Condition 6 of the dual family gives $`T+T^*=0`$.

(4.b) Let $`L`$ be the functional of Claim G for $`H=D`$, $`T`$ and $`x`$. Put $`T'=(\delta^{-1}\iota(T))_S`$. By (0.f), $`(\mathrm{mat}(x)^{-1}\tilde k)_S=\tilde k_S`$ and $`(\tilde l\mathrm{mat}(x))_S=L'`$. So part 2 of Claim G, applied to $`\Psi\in M`$, says $`L(S_u)=\psi_S(\mathrm{tr}(T'u))L(S_0)`$ for all $`u`$. Part 1 gives $`L(S_0)=L(\Psi)=f^D_T(x)`$ and $`L(\Psi')=(\mathcal D\Psi')^D_T(x)`$. Hence, by (★) with $`(T_1,\Lambda)=(T',L)`$, it suffices to prove:

(★★) if $`T'`$ is primitive, then $`f^D_T((1,h))=0`$.

**Step 5 (setting up Freitag's theorem).** Assume $`T'`$ is primitive. By (0.e), $`T'`$ is invertible with $`T'^{-1}`$ integral and $`\det T'\in O^\times`$. Since $`\det T'=(\delta^{-|b|}\iota(\det T))_S`$ and $`R\ne0`$, we get $`\det T\ne0`$. We apply [Freitag's theorem](grh_freitag.md) with the following data.

- The set of places is $`Q`$. Then $`Q\cup\bar Q=Q`$, so the idempotent there is $`e_Q`$ and the ring is $`O_Q=\{x:(e_Qx)_f\in\widehat{\mathcal O}_E\}`$.
- The spaces are $`X,W_1,W_2:=W,W_0=\mathbb H_b\oplus W`$, and the function is $`f`$.
- The splittings are $`D`$, an $`A_1`$ constructed below, and $`B`$.
- The index is $`T`$ (with $`\det T\neq 0`$), and $`U:=\bar S`$, which is nonempty.
- The point is $`g:=h\in G_f^S=G_{f,Q}`$.

Its standing hypotheses hold as follows.

- $`f`$ is continuous and left $`\Gamma_X`$-invariant (condition 2).
- $`f(g'(1,k))=f(g')`$ for $`k\in K_f\cap G_{f,Q}=K_f\cap G_f^S`$ (condition 4 and (0.f)).
- $`e_Qe_{\bar S}=0`$, since $`\bar S\cap Q=\emptyset`$.
- $`B`$ is base-adapted by (0.g).
- $`D\circ D_1`$ is base-adapted by (0.g). [The stage lemma](grh_exists_is_base_adapted_stage.md), with $`n_1=\{*\}`$, $`q=b`$ and the swap $`e\colon\{*\}\sqcup b\to b\sqcup\{*\}`$, gives a base-adapted $`A_1\in\mathrm{Spl}_{\{*\}}(X,W_0)`$ with $`k_{A_1\circ B}(\cdot,u)=k_{D\circ D_1}(\cdot,e(u))`$. Comparing the columns indexed by $`b`$ in $`[k_{A_1}\mid i_{A_1}k_B]`$ and $`[k_D\mid i_Dk_{D_1}]`$ gives $`i_{A_1}k_B=k_D`$. Hence $`\tilde k=x_X^{-1}\iota(i_{A_1})x_{W_0}\,x_{W_0}^{-1}\iota(k_B)=\tilde\iota_{A_1}\tilde k_B`$.

Freitag's conclusion is exactly (★★). It remains to verify its two hypotheses (Steps 6 and 7).

**Step 6 (radical invariance).** Let $`A'\in\mathrm{Spl}_{\{*\}}(X,W_0)`$ with $`\tilde k=\tilde\iota_{A'}\tilde k_B`$, and let $`g\in G`$ with $`\mathrm{mat}(g)(1-e_Q)\tilde k=(1-e_Q)\tilde k`$. Let $`\sigma_0\in\mathrm{Mat}_{\{*\}\times(\{*\}\sqcup b)}(E)`$, $`\nu\in G`$, $`c\in\mathrm{Mat}_{\{*\}\times m}(\mathbb A_E)`$ and $`a\in\mathrm{Mat}_{m\times m}(\mathbb A_E)`$ with $`c\tilde k_{A'}=0`$ and $`\mathrm{mat}(\nu)=1+\bar e_{\bar S}\tilde k_{A'}c-e_{\bar S}a=1+e_S\tilde k_{A'}c-\bar e_Sa`$. Put $`H=A'\circ B`$ and $`R_0=R_{\sigma_0}`$. We must show $`f^H_{R_0}(\nu g)=f^H_{R_0}(g)`$.

(6.a) *Frames of $`H`$.* $`\tilde k_H=[\tilde k_{A'}\mid\tilde\iota_{A'}\tilde k_B]=[\tilde k_{A'}\mid\tilde k]`$, hence $`\tilde l_H=\tilde k_H^*J_{r,\mathbb A}`$ has row blocks $`\tilde l_{A'}`$ and $`\tilde l`$. Moreover $`\tilde l\,\tilde k_{A'}=\tilde k_B^*\,\tilde\iota_{A'}^*J_{r,\mathbb A}\tilde k_{A'}=0`$ by (0.a).

(6.b) *$`(\tilde l\mathrm{mat}(\nu g))_S=L'`$.* Take conjugate transposes in $`(1-e_Q)\tilde k=\mathrm{mat}(g)(1-e_Q)\tilde k`$, using $`\bar e_Q=e_Q`$, and multiply on the right by $`J_{r,\mathbb A}\mathrm{mat}(g)`$. Since $`\mathrm{mat}(g)^*J_{r,\mathbb A}\mathrm{mat}(g)=J_{r,\mathbb A}`$, this gives $`(1-e_Q)\tilde l\mathrm{mat}(g)=(1-e_Q)\tilde l`$. As $`1-e_Q`$ is $`1`$ at $`S`$, $`(\tilde l\mathrm{mat}(g))_S=\tilde l_S`$. At $`w\in S`$ we have $`(e_S)_w=1`$ and $`(\bar e_S)_w=0`$, so $`\mathrm{mat}(\nu)_w=1+(\tilde k_{A'}c)_w`$. Then $`(\tilde l\mathrm{mat}(\nu))_w=\tilde l_w+(\tilde l\tilde k_{A'})_wc_w=\tilde l_w`$ by (6.a). Hence $`(\tilde l\mathrm{mat}(\nu g))_S=(\tilde l\mathrm{mat}(\nu))_S(\mathrm{mat}(g))_S=\tilde l_S(\mathrm{mat}(g))_S=L'`$.

(6.c) Let $`\Lambda`$ be the functional of Claim G for $`H`$, $`R_0`$ and the point $`\nu g`$. Put $`u=(\mathrm{mat}(\nu g)^{-1}\tilde k_{A'})_S`$, $`s=L'`$ and $`r_0=(c\mathrm{mat}(\nu g))_S`$. By (6.b), $`su=(\tilde l\,\tilde k_{A'})_S=0`$ and $`r_0u=(c\tilde k_{A'})_S=0`$. Let $`\Psi''\in M`$ and $`z_1\in\mathrm{Mat}_{\{*\}\times b}(R)`$, and take $`Z=\begin{pmatrix}0&z_1\\0&0\end{pmatrix}\in\mathrm{Mat}_{\{*\}\sqcup b}(R)`$. By (6.a) and (6.b),

```math
(\mathrm{mat}(\nu g)^{-1}\tilde k_H)_S\,Z\,(\tilde l_H\mathrm{mat}(\nu g))_S=u\,z_1\,s .
```

The second block row of $`\iota(R_0)`$ is $`(0\mid\iota(T))`$, so $`(\delta^{-1}\iota(R_0))_SZ`$ has zero diagonal blocks and trace $`0`$. Part 2 of Claim G then gives $`\Lambda(y\mapsto\Psi''(y+uz_1sy))=\psi_S(0)\Lambda(\Psi'')=\Lambda(\Psi'')`$.

(6.d) Apply Claim F (shear law) with $`H`$, $`R_0`$, $`\Theta=\Psi`$, the index set $`\{*\}`$ in place of $`a'`$, the element $`\nu`$, the matrices $`\tilde k_{A'}`$ (in place of $`c`$), $`c`$ (in place of $`d`$) and $`a`$ (in place of $`B'`$), and the point $`x=\nu g`$. Its hypotheses are $`\mathrm{mat}(\nu)=1+e_S\tilde k_{A'}c-\bar e_Sa`$ and $`c\tilde k_{A'}=0`$. It gives that $`\Psi_{r_0}(y)=\Psi(y+u\,r_0\,y)`$ lies in $`M`$ and that $`(\mathcal D\Psi_{r_0})^H_{R_0}(\nu g)=f^H_{R_0}(g)`$. Now apply Claim H (shear invariance) with $`s_1=L'`$ (integral by (0.a)), $`u`$, $`r_1=r_0`$, the functional $`\Lambda`$ and (6.c), together with $`\Psi=\phi^{\mathrm{col}}_{\chi,L'}\in M`$ and $`\Psi_{r_0}\in M`$. It gives $`\Lambda(\Psi_{r_0})=\Lambda(\Psi)`$. By part 1 of Claim G,

```math
f^H_{R_0}(\nu g)=\Lambda(\Psi)=\Lambda(\Psi_{r_0})=(\mathcal D\Psi_{r_0})^H_{R_0}(\nu g)=f^H_{R_0}(g).
```

**Step 7 (unimodular indices).** Let $`g_1\in G`$ and $`\gamma\in\mathrm{Mat}_{b\times b}(\mathbb A_E)`$ with $`\mathrm{mat}(g_1)\tilde k=\tilde k q_0`$, where $`q_0=e_Q\gamma+(1-e_Q)`$. Assume that $`T[\gamma]=\delta^{-1}\gamma^*\iota(T)\gamma`$ has entries in $`O_Q`$ and that $`y'T[\gamma]=1`$ for some $`y'`$ with entries in $`O_Q`$. We show $`f^D_T(g_1)=0`$.

(7.a) Put $`\tau=\delta^{-1}\iota(T)`$. By (4.a) and $`\bar\delta=-\delta`$, $`\tau^*=(-\delta^{-1})(-\iota(T))=\tau`$ and likewise $`T[\gamma]^*=T[\gamma]`$. Since $`\det T\ne0`$, $`\tau`$ is invertible, and $`\tau^{-1}`$ is Hermitian. Moreover $`\tau_S=T'`$ and $`(\tau^{-1})_S=T'^{-1}`$ have entries in $`O`$ (Step 5).

(7.b) *An integrality remark.* Let $`N^*=N`$ with $`N_S`$ integral, and let $`M_1`$ have entries in $`O_Q`$. Then the finite part of $`e_QM_1+(1-e_Q)N`$ is integral. Indeed:
- at $`w\in Q`$ the component is $`(M_1)_w`$, which is integral because $`(e_QM_1)_f`$ is integral;
- at $`w\in S`$ the component is $`N_w`$, which is integral;
- at $`w\in\bar S`$ the component is $`N_w`$, and $`N_{ij,w}=\overline{N_{ji,\bar w}}`$ with $`\bar w\in S`$, which is integral.

(7.c) By Claim I (radical–Levi decomposition) with $`a=q_0`$, $`g_1=\mathsf n_D(l_1,e_1)\,m_D(t,g_0)`$ with $`t=q_0\in\mathrm{GL}_b(\mathbb A_E)`$ and $`g_0\in G(E,s)`$. Put $`\beta_1=e_QT[\gamma]+(1-e_Q)\tau`$ and $`\beta_1'=e_Qy'+(1-e_Q)\tau^{-1}`$. Since $`e_Q(1-e_Q)=0`$, $`\beta_1'\beta_1=1`$. By (7.a) and (7.b), $`\beta_1`$ and $`\beta_1'`$ have integral finite parts, and $`\beta_1`$ is Hermitian. As $`q_0^*=e_Q\gamma^*+(1-e_Q)`$, we get $`\beta_1=\delta^{-1}q_0^*\iota(T)q_0`$. Since $`E`$ contains a primitive $`5040`$-th root of unity (Weil datum), [the orthonormal-frame lemma](grh_exists_orthonormal_ud4.md) applied to $`(\beta_1)_f`$ gives $`k_0\in\mathrm{GL}_b(\mathbb A_{E,f})`$ with $`k_0,k_0^{-1}`$ integral, so $`k_0\in\mathrm{GL}_b(\widehat{\mathcal O}_E)`$, and $`k_0^*(\beta_1)_fk_0=1`$.

(7.d) Put $`\beta=\jmath^{-1}T\in\mathrm{Mat}_{b\times b}(E)`$. Then $`\beta^*=(-\jmath)^{-1}(-T)=\beta`$ and $`\det\beta\ne0`$. Put $`q'=\xi^{-1}t`$. Since $`\delta=\iota(\jmath)\xi\bar\xi`$, we get $`\beta_1=q'^*\iota(\beta)q'`$, so $`(q'_fk_0)^*\beta\,(q'_fk_0)=1`$. The goal reads $`f^D_{\jmath\beta}(\mathsf n_D(l_1,e_1)m_D(\xi q',g_0))=0`$.

(7.e) *If $`\iota(\beta)`$ is not [represented](../definitions/grh_represented_by.md) by $`\mathrm{diag}(t')`$ at every infinite place,* the goal is hypothesis 1(ii) with $`(T,c,e,q,g)=(\beta,l_1,e_1,\xi q',g_0)`$.

(7.f) *If it is,* choose for each infinite place $`v`$ a complex $`C_v`$ with $`C_v^*\mathrm{diag}(t')C_v=\beta_v`$. Then $`C_v`$ is invertible since $`\det\beta\ne0`$. Let $`x''\in\mathrm{GL}_b(\mathbb A_E)`$ be the [assembled matrix](../definitions/grh_mk_adelic_gl.md) with infinite components $`C_v^{-1}`$ and finite component $`q'_fk_0`$. Then $`x''^*\iota(\beta)x''`$ is $`(C_v^{-1})^*C_v^*\mathrm{diag}(t')C_vC_v^{-1}=\mathrm{diag}(t')`$ at each $`v`$ and $`1`$ at the finite places. So $`V''=(\beta,x'')`$ is a Hermitian space with a chosen adelic point of signs $`t'`$ on $`b`$. [The moving lemma](grh_exists_eq_move.md) for $`V'`$ and $`V''`$ gives $`a_1\in\mathrm{GL}_b(E)`$ and $`g'\in G(E,t')`$ with $`a_1^*J_{V'}a_1=\beta`$ and $`x''=\iota(a_1)^{-1}x_{V'}\mathrm{mat}(g')`$. Thus $`\jmath\beta=a_1^*(\jmath J_{V'})a_1`$. Let $`\gamma_1=m_D(\iota(a_1),1)`$. Then $`\gamma_1\in\Gamma_X`$ by Claim K (rational Levi elements). By (0.a′), $`\mathrm{mat}(\gamma_1)\tilde k=\tilde k\,\iota(a_1)`$. Hence Claim L (congruence law, with $`f_1=f`$, $`T=\jmath J_{V'}`$, $`\gamma=\gamma_1`$, $`c=a_1`$), Claim J (conjugation law, with $`a=\iota(a_1)`$) and multiplicativity of $`m_D`$ give

```math
f^D_{\jmath\beta}\bigl(\mathsf n_D(l_1,e_1)m_D(\xi q',g_0)\bigr)=f^D_{\jmath J_{V'}}\bigl(\gamma_1\mathsf n_D(l_1,e_1)m_D(\xi q',g_0)\bigr)=f^D_{\jmath J_{V'}}\bigl(\mathsf n_D(c_1,e_2)\,m_D(q,g_0)\bigr),
```

with $`c_1=l_1\iota(a_1)^*`$, $`e_2=\iota(a_1)e_1\iota(a_1)^*`$ and $`q=\iota(a_1)\xi q'`$. Put $`Y=x_{V'}^{-1}\iota(a_1)q'`$. Then $`\xi x_{V'}Y=q`$, since $`\xi`$ is a scalar. Also $`Y_fk_0=(x_{V'}^{-1}\iota(a_1)x'')_f=\mathrm{mat}(g')_f\in U(1)`$, and $`k_0\in\mathrm{GL}_b(\widehat{\mathcal O}_E)`$. So hypothesis 1(i) with $`T=J_{V'}`$ shows that the last coefficient vanishes.

**Step 8 (conclusion).** Steps 6 and 7 verify the hypotheses of Freitag's theorem, so (★★) holds. By Step 4, $`(\mathcal D\Psi')^D_T((1,h))=0`$ for every $`T`$ with (C). By Step 3, $`\mathcal D\Psi'=0`$, which is (b). With (a) from Step 2, Step 1 gives $`\mathcal D(\phi^{\mathrm{col}}_{\chi,z})=0`$.

## Formalization

```lean
lemma IsEquivariantLift.apply_stdColDatum_eq_zero {E} [Field E] [CMType E] [H : WeilData E] {n a b
  m} [Fintype n] [Fintype a] [Fintype b] [Fintype m] {s t r μ} {𝔠 : SplitTameChar E μ} {ρ} {X :
  Space E m r} {W₁ : Space E n s} {W : Space E a t} {M 𝒟} (h : IsEquivariantLift 𝔠 X ρ M 𝒟) (D :
  X.Splitting W₁ b) (D₁ : W₁.Splitting W Unit) [IsBaseAdapted D] [IsBaseAdapted D₁] {t'} (V' : Space
  E b t') (h₀ : ∀ T c z q g, (∃ Y, ∃ k ∈ intGL b (Ô E), scaleIdele E • V'.x * Y = q ∧ Y.map (.snd
  ..) * k ∈ U 1 ∧ V'.J = T) ∨ IsUnit T ∧ ¬RepresentedBy t' (T.map toAdele) → D.centreCoeff (H.j • T)
  (𝒟 (stdColDatum 𝔠.χ (adaptedFrame 𝔠.readsAt D).L')) (D.radicalElt c z * D.levi (q, g)) = 0) (hΨ :
  stdColDatum 𝔠.χ (adaptedFrame 𝔠.readsAt D).L' ∈ M) (σ : b ⊕ b ⊕ n ≃ m) {z} (i : IsIntMatrix O z) :
  𝒟 (stdColDatum 𝔠.χ z) = 0 :=
```
