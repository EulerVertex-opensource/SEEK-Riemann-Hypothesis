---
type: lemma
title: "Integral finite unitary elements fix the rank-twisted standard row datum"
status: draft
source:
  kind: note
depends_on: [grh_split_tame_char_reads_at, grh_std_row_datum_mem, grh_smul_name, grh_is_partner_std_row_datum_std_col_datum, grh_nu_det_of_mem_kf, grh_upsilon_u1_det_of_mem_kf, grh_is_partner_left_mul, grh_local_char_apply_of_is_unit, grh_is_unit_iff_residue_at_ne_zero, grh_pair_weil_integrated_fin, grh_reads_at_is_schwartz_bruhat, grh_pair_weil_name_of_mem, grh_proj_on_vac_elem, grh_pair_weil_eq_smul_of_proj_on_eq]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_split_tame_char, grh_local_datum, grh_std_row_datum, grh_split_tame_char_chi, grh_pair_weil, grh_rank_twist, grh_weil_data, grh_has_weight, grh_reads_at_2, grh_std_col_datum, grh_integrated, grh_kf, grh_semilocal_field, grh_residue_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_stdRowDatum_eq_self"
  module: "Lib.SiegelWeil.Tower.LargeSideConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean"
  lines: "45-52"
  statement_hash: "177030ce43e8"
  proof_hash: "57de64d76ddf"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\mu`$ be an integer-valued function on the infinite places of $`E`$. Let $`n,r,r'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:r\to\mathbb Z^\times`$ be sign vectors, and let $`W\in\mathrm{Space}(E,n,s)`$ and $`V\in\mathrm{Space}(E,r,t)`$. These spaces carry adelic frames in which their Gram matrices are $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(t)`$ at the infinite places and the identity at the finite places.

Let $`\mathfrak c`$ be a [split tame character](../definitions/grh_split_tame_char.md) of weight $`\mu`$, with norm-one adelic character $`\nu`$ and tame residue characters $`\psi_w`$. Thus $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`\mu`$ and tame part $`\psi`$, $`\mu`$ is positive at every infinite place, and $`S=\{w:\psi_w\ne 1\}`$ is a nonempty finite set of finite places disjoint from its conjugate. Put $`F=\prod_{w\in S}E_w`$ and $`O=\prod_{w\in S}\mathcal O_{E_w}`$. Write $`\chi=\chi_{\mathfrak c}`$ for the [local character attached](../definitions/grh_split_tame_char_chi.md) to $`\mathfrak c`$, the character of $`F`$ whose value on $`u\in F^\times`$ is $`\nu(\tilde u/\overline{\tilde u})`$, where $`\tilde u`$ is the idele with components $`u`$ at $`S`$ and $`1`$ elsewhere. Its value is zero on nonunits of $`F`$.

Let $`c`$ be any continuous circle-valued character of the norm-one adeles that is trivial on rational points. Let $`v`$ be a vector in the archimedean vacuum model for the Heisenberg datum with signs $`t(i)s(j)`$ on the coordinates $`(w,i,j)\in V_E^\infty\times r\times n`$, where $`V_E^\infty`$ is the set of infinite places, with Gaussian vacuum $`e^{-\|x\|^2/2}`$ and measure $`\pi^{-d}`$ times Lebesgue measure, where $`d`$ is the number of complex coordinates. Take $`z\in\mathrm{Mat}_{r'\times n}(F)`$, $`k\in G_f(E,r)`$, $`f\in\mathcal S(\mathrm{Hom}(W,V))`$, and a bijection $`\sigma:r'\sqcup r\to n`$. Here $`G_f(E,r)`$ is the finite adelic unitary group for the identity form and $`\mathcal S`$ is the adelic vacuum model.

Assume that every entry of $`z`$ belongs to $`O`$ and that $`k\in K_0(E,r)=G_f(E,r)\cap\mathrm{GL}_r(\widehat{\mathcal O}_E)`$, the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the ring of everywhere integral finite adeles. For $`x\in\mathrm{Mat}_{r\times n}(F)`$, form the square matrix $`M(x)`$ with the rows of $`z`$ and $`x`$ placed according to $`\sigma`$. Put $`\Phi(x)=\chi(\det M(x))^{-1}`$ if $`M(x)\in\mathrm{GL}_n(O)`$, and $`\Phi(x)=0`$ otherwise. Assume that $`f=\varphi_{v,\Phi}`$ is the [local datum](../definitions/grh_local_datum.md) with archimedean vector $`v`$, local function $`\Phi`$ read through [evaluation](grh_split_tame_char_reads_at.md) at $`S`$, and the vacuum at the other finite places.

Let $`\upsilon_{U(1)}`$ be the restriction of the Weil splitting character to the norm-one adeles. In standard adelic coordinates, with $`\omega_{a,b}`$ the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) on $`\mathcal S(\mathrm{Hom}(W,V))`$ and $`\nu^{-1}\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}`$ the [rank twist](../definitions/grh_rank_twist.md),

```math
\omega_{\nu^{-1}\upsilon_{U(1)}^{\lfloor |n|/2\rfloor},\,c}\bigl(1,(1,k)\bigr)f=f.
```

## Proof

Write $`a\mapsto a_S`$ for evaluation of a finite adele at $`S`$ and set $`g=(k^{-1})_S`$, the matrix obtained by applying this evaluation entrywise to $`k^{-1}`$. By the entrywise characterization of the integral general linear group, both $`k`$ and $`k^{-1}`$ have entries in $`\widehat{\mathcal O}_E`$. Evaluation at $`S`$ sends this ring into $`O`$ by restriction of integral finite adeles to a finite set of places. Since evaluation preserves matrix multiplication and the identity, the evaluated matrix of $`k`$ is $`g^{-1}`$. Thus both $`g`$ and $`g^{-1}`$ have entries in $`O`$, and $`g\in\mathrm{GL}_r(O)`$.

We first verify that $`\chi`$ is tame for the [semilocal field](../definitions/grh_semilocal_field.md) $`F=\prod_{w\in S}E_w`$ with distinguished subring $`O=\prod_{w\in S}\mathcal O_{E_w}`$ and uniformizer tuple $`\varpi=(\varpi_w)_{w\in S}\in F^\times`$. Set $`R=\prod_{w\in S}k_w`$, where $`k_w=\mathcal O_{E_w}/\mathfrak m_w`$ is the residue field of $`E_w`$; since $`S`$ is finite and each $`k_w`$ is a finite field, $`R`$ is a finite commutative ring. Let $`\pi\colon O\to R`$ be coordinatewise reduction $`u=(u_w)_{w\in S}\mapsto(u_w\bmod\mathfrak m_w)_{w\in S}`$, given by the [reduction maps](../definitions/grh_residue_at_2.md) at the places of $`S`$. Because each local reduction $`\mathcal O_{E_w}\to k_w`$ is surjective with kernel $`\mathfrak m_w=\varpi_w\mathcal O_{E_w}`$, the ring homomorphism $`\pi`$ is surjective, and for $`u\in O`$ we have $`\pi(u)=0`$ if and only if $`\varpi_w^{-1}u_w\in\mathcal O_{E_w}`$ for every $`w\in S`$, that is, $`\varpi^{-1}u\in O`$ (equivalently $`\ker\pi=\varpi O`$). Define $`\eta\colon R\to\mathbb C`$ by $`\eta(a)=\prod_{w\in S}\psi_w^{-1}(a_w)`$, where $`\psi_w^{-1}\colon k_w\to\mathbb C`$ is the inverse multiplicative character (equal to $`\psi_w(a_w)^{-1}`$ on $`k_w^\times`$ and $`0`$ at $`0`$). Since each $`\psi_w^{-1}`$ is a multiplicative character of the field $`k_w`$, $`\eta`$ is a multiplicative character of $`R`$, vanishing on nonunits because any nonunit in $`\prod_{w\in S}k_w`$ has a zero coordinate. For any nonzero $`a=(a_w)_{w\in S}\in R`$, pick $`w\in S`$ with $`a_w\ne 0`$. Since $`w\in S`$, we have $`\psi_w\ne 1`$, and because $`\psi_w`$ and the trivial character both vanish at $`0`$, there exists $`b_w\in k_w^\times`$ with $`\psi_w(b_w)\ne 1`$. Define $`q\in R`$ by $`q_w=(b_w-1)a_w^{-1}`$ and $`q_{w'}=0`$ for $`w'\in S\setminus\{w\}`$; then $`1+qa`$ has coordinate $`b_w`$ at $`w`$ and $`1`$ at every $`w'\in S\setminus\{w\}`$, so $`\eta(1+qa)=\psi_w(b_w)^{-1}\notin\{0,1\}`$ because $`\psi_w(b_w)\in\mathbb C^\times\setminus\{1\}`$. Hence $`\eta`$ is primitive. Next, let $`u=(u_w)_{w\in S}\in O`$. If $`u\in O^\times`$, then since $`\chi`$ is the local base-change character of $`\mathfrak c`$ at exponent $`0`$, [evaluation of the local base-change character on integral units](grh_local_char_apply_of_is_unit.md) gives $`\chi(u)=\prod_{w\in S}\psi_w(u_w\bmod\mathfrak m_w)`$ (exponent $`0`$ removes the norm factors, and $`S\cap\overline S=\varnothing`$ gives the residue formula); by the [unit criterion by reduction at each finite place](grh_is_unit_iff_residue_at_ne_zero.md), each $`u_w\bmod\mathfrak m_w`$ is nonzero, so each factor is nonzero and $`\chi(u)^{-1}=\prod_{w\in S}\psi_w(u_w\bmod\mathfrak m_w)^{-1}=\eta(\pi(u))`$. If $`u\in O\setminus O^\times`$, then the reciprocal on integral units vanishes at $`u`$ by definition, while the same [unit criterion](grh_is_unit_iff_residue_at_ne_zero.md) gives $`u_w\bmod\mathfrak m_w=0`$ for some $`w\in S`$, so $`\eta(\pi(u))=0`$. Thus $`(R,\pi,\eta)`$ shows that $`\chi`$ is tame.

Therefore [Schwartz–Bruhat membership of the standard row datum](grh_std_row_datum_mem.md) places $`\Phi=\phi^{\mathrm{row}}_{\chi,z}`$, the [standard row datum](../definitions/grh_std_row_datum.md) for $`\sigma`$, in the Schwartz–Bruhat space of functions vanishing outside the matrices whose transposes have left inverses over $`F`$. Put $`\alpha=\nu^{-1}\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}`$ and $`H=\mathrm{Hom}(W,V)`$, with adelic vacuum vector $`\varphi^\circ_H`$, and define $`\Psi\colon(\mathbb A_{E,f})^{r\times n}\to\mathbb C`$ by $`\Psi(y)=\Phi\bigl((\mathrm{vec}^{-1}(y))_S\bigr)`$, so that $`f=\varphi_{v,\Phi}=I_H(v)\bigl(\mathcal N_S(\Psi)\varphi^\circ_H\bigr)`$ by the definition of the [local datum](../definitions/grh_local_datum.md). By [finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md), applied with $`1\in G_f(E,n)`$ and $`k\in G_f(E,r)`$,

```math
\omega_{\alpha,c}\bigl(1,(1,k)\bigr)f=I_H(v)\Bigl(\omega_{\alpha,c}\bigl(1,(1,k)\bigr)\bigl(\mathcal N_S(\Psi)\varphi^\circ_H\bigr)\Bigr).
```

By [evaluation](grh_split_tame_char_reads_at.md) at $`S`$, evaluation at $`S`$ [reads the components](../definitions/grh_reads_at_2.md) at $`S`$, so $`S\cap\overline S=\varnothing`$ and [Schwartz–Bruhat pullback along a map that reads the components](grh_reads_at_is_schwartz_bruhat.md) at $`S`$ shows that $`\Psi`$ is Schwartz–Bruhat above $`S`$. Since the finite components of $`1=(1,1)`$ and $`(1,k)`$ belong to $`K_0(E,n)`$ and $`K_0(E,r)`$ respectively, [equivariance of the mixed-model name operator under integral finite components](grh_pair_weil_name_of_mem.md) gives

```math
\omega_{\alpha,c}\bigl(1,(1,k)\bigr)\bigl(\mathcal N_S(\Psi)\varphi^\circ_H\bigr)=\mathcal N_S(\Psi')\Bigl(\omega_{\alpha,c}\bigl(1,(1,k)\bigr)\varphi^\circ_H\Bigr),
```

where $`\Psi'(y)=\Psi\bigl(\mathrm{vec}(k^{-1}\mathrm{vec}^{-1}(y))\bigr)=\Phi\bigl((k^{-1}\mathrm{vec}^{-1}(y))_S\bigr)=\Phi\bigl(g\,(\mathrm{vec}^{-1}(y))_S\bigr)`$ because entrywise evaluation at $`S`$ is a ring homomorphism and hence preserves matrix multiplication. Let $`\Sigma_f`$ be the set of all finite places of $`E`$; by [the projection fixing the vacuum vector](grh_proj_on_vac_elem.md), $`P^{\Sigma_f}_H\varphi^\circ_H=\varphi^\circ_H`$. Since $`1\in K_0(E,n)`$ and $`k\in K_0(E,r)`$ vacuously equal the identity outside $`\Sigma_f\cup\overline{\Sigma_f}=\Sigma_f`$, the [scalar action of the pair Weil representation on vectors fixed by the finite-place projection](grh_pair_weil_eq_smul_of_proj_on_eq.md) yields

```math
\omega_{\alpha,c}\bigl(1,(1,k)\bigr)\varphi^\circ_H=\bigl[\alpha(\det_f k)\,c(\det_f 1)^{-1}\bigr]\cdot\varphi^\circ_H.
```

Complex linearity of $`\mathcal N_S(\Psi')`$ and $`I_H(v)`$ pulls this scalar out. If $`D=\det_f(k)`$ is the norm-one adelic determinant of $`(1,k)`$, then since $`\det_f 1=1`$ makes $`c(\det_f 1)^{-1}=1`$, the action on $`f`$ is

```math
\lambda\,\varphi_{v,\,x\mapsto\Phi(gx)},\qquad
\lambda=\nu(D)^{-1}\upsilon_{U(1)}(D)^{\lfloor |n|/2\rfloor}.
```

The factor involving $`c`$ is $`1`$ because the determinant of the identity is $`1`$. Since $`\upsilon_{U(1)}`$ [is trivial on determinants of integral finite unitary elements](grh_upsilon_u1_det_of_mem_kf.md), $`\upsilon_{U(1)}(D)=1`$. By the [local character formula for the determinant of an integral finite adelic unitary matrix](grh_nu_det_of_mem_kf.md), we have $`\nu(D)=\chi(\det g^{-1})`$. The determinant of $`g`$ is a unit of $`O`$ and hence of $`F`$. Multiplicativity gives $`\chi(\det g)\chi(\det g^{-1})=1`$, so $`\lambda=\chi(\det g)`$.

The entrywise integrality of $`z`$ shows that $`\Phi`$ and the [standard column datum](../definitions/grh_std_col_datum.md) $`\phi^{\mathrm{col}}_{\chi,z}`$ are [partners](grh_is_partner_std_row_datum_std_col_datum.md). [Left multiplication](grh_is_partner_left_mul.md) by $`g\in\mathrm{GL}_r(O)`$ in the partnership relation gives, for every $`x\in\mathrm{Mat}_{r\times n}(F)`$,

```math
\chi(\det g)\,\Phi(gx)=\Phi(x).
```

For fixed $`v`$ and evaluation at $`S`$, the local datum $`\varphi_{v,Q}`$ is complex-linear in its local function $`Q\colon\mathrm{Mat}_{r\times n}(F)\to\mathbb C`$. Its construction pulls back $`Q`$ by entrywise evaluation, applies the linear naming map to the vacuum $`\varphi^\circ_H`$, and then applies the continuous linear operator $`I_H(v)`$ of [integrated Heisenberg action](../definitions/grh_integrated.md). Applying this to $`Q(x)=\Phi(gx)`$, the scalar $`\lambda`$ moves inside $`I_H(v)`$ and then into the local function by [compatibility of the naming map with scalar multiplication](grh_smul_name.md), giving $`\lambda\,\varphi_{v,Q}=\varphi_{v,\lambda Q}`$. Since $`\lambda=\chi(\det g)`$, the displayed pointwise identity gives $`\lambda Q=\Phi`$, and the resulting local datum $`\varphi_{v,\Phi}`$ is $`f`$ by hypothesis.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean#L45-L52)

```lean
/-- A datum f with real part v, the standard function `stdRowDatum` at the places of 𝔠 and the
vacuum elsewhere is fixed by the integral finite points k of U(V), when the character on
U(V) is ν⁻¹υ^⌊rk W/2⌋. -/
lemma pairWeil_stdRowDatum_eq_self {𝔠 : SplitTameChar E μ} {c v z k f} (σ : r' ⊕ r ≃ n) (hz :
  IsIntMatrix O z) (hk : k ∈ Kf E r) (e : localDatum W V v (stdRowDatum σ 𝔠.χ z) 𝔠.readsAt = f) :
  pairWeil W V (rankTwist 𝔠.ν⁻¹ n) c (1, k) f = f := by
  erw [← e, 𝔠.readsAt.pairWeil_localDatum_of_mem_Kf (stdRowDatum_mem ..) (by simp) hk, ← map_smul,
    smul_name]
  congr!; convert (isPartner_stdRowDatum_stdColDatum σ hz).left_mul (g :=
    atPlaces _ k⁻¹) _ <;> cases mem_intGL.1 hk <;> simp_all [atPlaces,
    rankTwist, ↓← 𝔠.nu_det_of_mem_Kf (s := t), ← map_inv, mem_intGL, evalPlaces_mem_O]
```
