---
type: lemma
title: "Strong approximation forces constancy of an invariant automorphic function"
status: draft
source:
  kind: note
depends_on: [grh_weak_approximation, grh_splitting_iwasawa, grh_exists_eq_radical_elt_mul_levi, grh_std_form_vec_at_point, grh_mat_rat_embed, lib_strong_approximation, grh_g_mat_inv]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_supported_on, grh_splitting_levi, grh_k_adelic, grh_i_adelic, grh_g_mat, grh_g_of_mat, grh_to_adele_2, grh_std_form_2, grh_space_gamma, grh_rat_embed, grh_component_on, grh_cut_gl, grh_trivial_on]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsAutFunction.apply_eq_apply_one"
  module: "Lib.SiegelWeil.StrongApproximation.EqualRankConstant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/StrongApproximation/EqualRankConstant.lean"
  lines: "21-63"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,m`$ be finite index sets, $`W`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ on $`n`$, and $`W_0`$ one of signs $`s_0`$ on $`m`$. Let $`H\in\mathrm{Spl}_{\{*\}}(W,W_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`W`$ over $`W_0`$ along one line, with [Levi homomorphism](../definitions/grh_splitting_levi.md) $`m_H\colon\mathrm{GL}_1(\mathbb A_E)\times G(E,s_0)\to G(E,s)`$. Write $`W=(J,x)`$ and $`W_0=(J_0,x_0)`$, and let $`k`$ be the first isotropic frame and $`i`$ the embedding matrix of the splitting $`H`$ over $`E`$. In standard adelic coordinates, set $`\tilde k=x^{-1}k_{\mathbb A}`$ and $`\tilde\iota=x^{-1}i_{\mathbb A}x_0`$, where the subscript $`\mathbb A`$ denotes entrywise diagonal embedding into $`\mathbb A_E`$. For an adelic $`m\times1`$ matrix $`c`$ and an adelic $`1\times1`$ matrix $`z`$, write $`\mathsf n_H(c,z)\in G(E,s)`$ for the element of the unipotent radical of the isotropic-line stabiliser attached to $`(c,z)`$ by the [matrix formula in the Iwasawa decomposition](grh_splitting_iwasawa.md) for a singleton index set. Its matrix in standard adelic coordinates fixes $`\tilde k`$ and sends $`\tilde\iota`$ to $`\tilde\iota+\tilde k c^*J_{s_0,\mathbb A}`$, where $`J_{s_0,\mathbb A}`$ is the standard adelic form for $`s_0`$ and $`c^*`$ is the conjugate transpose.

Let $`S`$ be a nonempty set of finite places of $`E`$ and let $`D\colon G(E,s)\to\mathbb C`$ be a function on the [adelic unitary group](../definitions/grh_g.md) that is automorphic for $`W`$ (continuous and left invariant under $`\Gamma_W`$). Assume that $`D`$ is right invariant under the [subgroup](../definitions/grh_supported_on.md) $`G_{f,S}`$ of elements supported on $`S\cup\overline S`$ and under $`K_0(E,n)\cap G_f^{S}`$, the intersection of the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) with the subgroup of elements trivial at the places of $`S`$. Assume finally that if $`D(\mathsf n_H(c,z)g)=D(g)`$ for all $`c`$, $`z`$ and $`g\in G(E,s)`$, then there is a function $`F\colon G(E,s_0)\to\mathbb C`$ with $`D(m_H(t,g))=F(g)`$ for all $`t\in\mathrm{GL}_1(\mathbb A_E)`$ and $`g\in G(E,s_0)`$. Then

```math
D(g)=D(1)\qquad\text{for every }g\in G(E,s).
```

## Proof

**Step 0 (notation and standing facts).** Write $`\mathbb A=\mathbb A_E`$ and $`\iota\colon E\to\mathbb A`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md); for a matrix $`M`$ over $`E`$ write $`M_{\mathbb A}`$ for its entrywise image. The map $`\iota`$ is an injective ring homomorphism compatible with the involutions, and in adelic formulas an element of $`E`$ stands for its image. $`M^*`$ is the conjugate transpose and $`1\times1`$ matrices are identified with adeles. Write $`W=(J,x)`$ and $`W_0=(J_0,x_0)`$, and $`\varepsilon=J_{s,\mathbb A}`$, $`\varepsilon_0=J_{s_0,\mathbb A}`$ for the [standard forms](../definitions/grh_std_form_2.md); they are diagonal with entries $`\pm1`$ and $`1`$, so $`\varepsilon^*=\varepsilon`$, $`\varepsilon^2=1`$, and likewise for $`\varepsilon_0`$. The splitting $`H`$ has matrices $`k,l\in E^{n\times1}`$ and $`i\in E^{n\times m}`$, with [adelic frames](../definitions/grh_k_adelic.md) $`\tilde k=x^{-1}k_{\mathbb A}`$, $`\tilde\iota=x^{-1}i_{\mathbb A}x_0`$ (the [adelic embedding](../definitions/grh_i_adelic.md)) and $`\tilde\ell=x^{-1}l_{\mathbb A}`$, and coordinate matrices $`C_k=\tilde\ell^*\varepsilon`$, $`C_i=\varepsilon_0\tilde\iota^*\varepsilon`$, $`C_l=\tilde k^*\varepsilon`$ as in the [Levi homomorphism](../definitions/grh_splitting_levi.md). Let $`\jmath\in E`$ be the distinguished element of the Weil datum, so $`\bar\jmath=-\jmath\ne0`$. The radical element $`\mathsf n_H(c,z)`$ is the [element with matrix](../definitions/grh_g_of_mat.md)

```math
\mathrm{mat}\mathsf n_H(c,z)=1-\tilde\iota\,c\,C_l+\tilde k\,c^*\varepsilon_0\,C_i-\tilde k\,\beta(c,z)\,C_l,\qquad \beta(c,z)=\tfrac12\bigl(\jmath^{-1}(z+z^*)+c^*\varepsilon_0c\bigr)\in\mathbb A,
```

exactly as in [the Iwasawa decomposition](grh_splitting_iwasawa.md) and [the radical-times-Levi factorisation](grh_exists_eq_radical_elt_mul_levi.md); by Claim 1 below it fixes $`\tilde k`$ and sends $`\tilde\iota`$ to $`\tilde\iota+\tilde kc^*\varepsilon_0`$. An element $`g`$ of $`G(E,s)`$ or $`G(E,s_0)`$ is determined by its [adelic matrix](../definitions/grh_g_mat.md) $`M=\mathrm{mat}(g)`$. The [group topology](../definitions/grh_g.md) is induced by the pair $`(M,M^{-1})`$, since assembling the archimedean and finite matrices just rearranges the factors in the entrywise product topology. In either group the relevant standard form $`B`$ is $`\varepsilon`$ or $`\varepsilon_0`$, with $`B^2=1`$. Since $`M`$ preserves $`B`$, the [inverse-matrix formula](grh_g_mat_inv.md) gives $`M^{-1}=B^{-1}M^*B=BM^*B`$. The adelic involution and matrix multiplication are continuous, so the inverse coordinate is a continuous function of $`M`$. Conversely, $`M`$ is the continuous first projection of the pair. Thus the group topology is induced by $`M`$ alone, and a map into either group is continuous as soon as its adelic matrix entries are continuous. For a finite place $`w`$, $`g_w`$ is the component at $`w`$.

(a) *Hermitian forms.* From $`x^*J_{\mathbb A}x=\varepsilon`$ we get $`J_{\mathbb A}=x^{-*}\varepsilon x^{-1}`$, which is self-adjoint; by injectivity of $`\iota`$, $`J^*=J`$. Likewise $`J_0^*=J_0`$, and $`(J_0)_{\mathbb A}=x_0^{-*}\varepsilon_0x_0^{-1}`$ is invertible, so $`\det J_0\ne0`$. We also record $`x^{-*}\varepsilon=J_{\mathbb A}x`$ and $`x_0^{-*}\varepsilon_0=(J_0)_{\mathbb A}x_0`$.

(b) *Gram relations.* From the [splitting](../definitions/grh_splitting.md) identities: $`\tilde\ell^*\varepsilon\tilde k=l_{\mathbb A}^*x^{-*}\varepsilon x^{-1}k_{\mathbb A}=(l^*Jk)_{\mathbb A}=1`$. In the same way $`\tilde k^*\varepsilon\tilde k=0`$, $`\tilde\ell^*\varepsilon\tilde\ell=0`$, $`\tilde\iota^*\varepsilon\tilde\iota=x_0^*(i^*Ji)_{\mathbb A}x_0=x_0^*(J_0)_{\mathbb A}x_0=\varepsilon_0`$, $`\tilde\iota^*\varepsilon\tilde k=0`$ and $`\tilde\iota^*\varepsilon\tilde\ell=0`$. Taking adjoints gives $`\tilde k^*\varepsilon\tilde\ell=1`$, $`\tilde k^*\varepsilon\tilde\iota=0`$ and $`\tilde\ell^*\varepsilon\tilde\iota=0`$.

**Claim 1 (frames and coordinates).** Let $`P=(\tilde k\mid\tilde\iota\mid\tilde\ell)`$, an $`n\times n`$ matrix because $`|n|=|m|+2`$, and let $`Q`$ be the matrix with row blocks $`C_k,C_i,C_l`$. Then $`QP=1`$ and $`PQ=\tilde kC_k+\tilde\iota C_i+\tilde\ell C_l=1`$. So every column $`X`$ over $`\mathbb A`$ is uniquely $`X=\tilde k\alpha+\tilde\iota u+\tilde\ell\lambda`$ with $`(\alpha;u;\lambda)=QX`$, its coordinates. In these coordinates $`\mathsf n_H(c,z)`$ acts by the block matrix

```math
\begin{pmatrix}1&c^*\varepsilon_0&-\beta(c,z)\\0&1&-c\\0&0&1\end{pmatrix}.
```

Moreover $`H^{\mathrm s}=(l,k,i)`$, with the two isotropic frames exchanged, is again a splitting of $`W`$ over $`W_0`$ along one line. Its radical elements $`\mathsf n_{H^{\mathrm s}}(c,z)`$ are given by the same formula with $`(\tilde k,C_k)`$ and $`(\tilde\ell,C_l)`$ exchanged, and act in the coordinates of $`H`$ by

```math
\begin{pmatrix}1&0&0\\-c&1&0\\-\beta(c,z)&c^*\varepsilon_0&1\end{pmatrix}.
```

*Proof.* The nine block entries of $`QP`$ are the Gram relations of (b): $`C_k\tilde k=\tilde\ell^*\varepsilon\tilde k=1`$, $`C_k\tilde\iota=C_k\tilde\ell=0`$; $`C_i\tilde\iota=\varepsilon_0\varepsilon_0=1`$, $`C_i\tilde k=C_i\tilde\ell=0`$; $`C_l\tilde\ell=1`$, $`C_l\tilde k=C_l\tilde\iota=0`$. For square matrices $`QP=1`$ implies $`PQ=1`$. Inserting these relations in the formula for $`\mathrm{mat}\mathsf n_H(c,z)`$ gives $`\mathsf n_H(c,z)\tilde k=\tilde k`$, $`\mathsf n_H(c,z)\tilde\iota=\tilde\iota+\tilde kc^*\varepsilon_0`$ and $`\mathsf n_H(c,z)\tilde\ell=\tilde\ell-\tilde\iota c-\tilde k\beta(c,z)`$, which are the columns of the first block matrix. For $`H^{\mathrm s}`$ the splitting identities are $`l^*Jl=0`$, $`k^*Jk=0`$, $`k^*Jl=(l^*Jk)^*=1`$ (by $`J^*=J`$), $`i^*Ji=J_0`$, $`i^*Jl=0`$, $`i^*Jk=0`$ and the same cardinality condition. Its adelic frames are $`(\tilde\ell,\tilde\iota,\tilde k)`$ and its coordinate matrices $`(C_l,C_i,C_k)`$, so the same computation gives that $`\mathsf n_{H^{\mathrm s}}(c,z)`$ fixes $`\tilde\ell`$, sends $`\tilde\iota`$ to $`\tilde\iota+\tilde\ell c^*\varepsilon_0`$ and $`\tilde k`$ to $`\tilde k-\tilde\iota c-\tilde\ell\beta(c,z)`$. $`\square`$

(c) *Cut maps.* For a set $`T`$ of finite places let $`\hat T=T\cup\bar T`$ and let $`e_T\in\mathbb A`$ have component $`1`$ at the places of $`\hat T`$ and $`0`$ at all other places, the infinite ones included. Then $`e_T^2=e_T`$ and $`e_T^*=e_T`$, since $`\hat T`$ is stable under conjugation. Let $`\pi_T\colon G\to G`$ be $`\pi_T(g)=(1,(g_f)_T)`$, where $`(\cdot)_T`$ is the [component map](../definitions/grh_component_on.md) of $`T`$; define $`\pi_T`$ on $`G(E,s_0)`$ in the same way. By the component formula, $`\mathrm{mat}\pi_T(g)=e_T\mathrm{mat}(g)+(1-e_T)`$. So $`\pi_T`$ is a continuous group endomorphism, and $`\pi_T(g)`$ depends only on $`g_f`$. For $`u\in G_f`$ and a finite place $`w`$, the involution of $`\mathbb A_{E,f}`$ carries the component at $`\bar w`$ to the component at $`w`$, so $`u^*u=1`$ gives $`(u^{-1})_w=\overline{u_{\bar w}}^{\,T}`$. Hence $`u_w=1`$ if and only if $`u_{\bar w}=1`$.

**Claim 2.** If $`u\in G`$ and $`\mathrm{mat}(u)=1+e_SY`$ for some adelic matrix $`Y`$, then $`u=(1,u_f)`$ with $`u_f\in G_{f,S}`$; hence $`D(gu)=D(g)`$ for every $`g\in G`$.

*Proof.* The component of $`e_S`$ is $`0`$ at the infinite places and at the finite places $`w\notin\hat S`$. So $`u_\infty=1`$ and $`u_w=1`$ whenever $`w\notin S`$ and $`\bar w\notin S`$, which is the definition of $`G_{f,S}`$ [↗](../definitions/grh_supported_on.md). The last assertion is the assumed right invariance. $`\square`$

**Claim 3.** For $`H'\in\{H,H^{\mathrm s}\}`$, every set $`T`$ of finite places, and all $`c,z`$: $`\pi_T(\mathsf n_{H'}(c,z))=\mathsf n_{H'}(e_Tc,e_Tz)`$.

*Proof.* In the formula for $`\mathrm{mat}\mathsf n_{H'}(e_Tc,e_Tz)`$, the terms other than $`1`$ are linear in $`e_Tc`$ and $`(e_Tc)^*=e_Tc^*`$, or involve $`e_T(z+z^*)`$ and $`(e_Tc)^*\varepsilon_0(e_Tc)=e_Tc^*\varepsilon_0c`$. Since $`e_T`$ is a scalar, this matrix is $`1+e_T(\mathrm{mat}\mathsf n_{H'}(c,z)-1)=e_T\mathrm{mat}\mathsf n_{H'}(c,z)+(1-e_T)=\mathrm{mat}\pi_T(\mathsf n_{H'}(c,z))`$. Elements are determined by their matrices. $`\square`$

**Claim 4.** For every set $`T`$ of finite places, $`t\in\mathrm{GL}_1(\mathbb A)`$ and $`g\in G(E,s_0)`$: $`\pi_T(m_H(t,g))=m_H(\mathrm{cut}(t),\pi_T(g))`$. Here $`\mathrm{cut}(t)=e_Tt+(1-e_T)`$ is the [cut endomorphism](../definitions/grh_cut_gl.md) of $`\mathrm{GL}_1(\mathbb A)`$ at the idempotent $`e_T`$.

*Proof.* By definition $`\mathrm{mat}m_H(t,g)=\tilde ktC_k+\tilde\iota\mathrm{mat}(g)C_i+\tilde\ell(t^{-1})^*C_l`$. Write $`1-e_T=(1-e_T)(\tilde kC_k+\tilde\iota C_i+\tilde\ell C_l)`$ by Claim 1. Then

```math
e_T\mathrm{mat}m_H(t,g)+(1-e_T)=\tilde k\bigl(e_Tt+1-e_T\bigr)C_k+\tilde\iota\bigl(e_T\mathrm{mat}(g)+1-e_T\bigr)C_i+\tilde\ell\bigl(e_T(t^{-1})^*+1-e_T\bigr)C_l .
```

Since $`\mathrm{cut}`$ is a group endomorphism, $`\mathrm{cut}(t)^{-1}=\mathrm{cut}(t^{-1})`$, and with $`e_T^*=e_T`$ its adjoint is $`e_T(t^{-1})^*+1-e_T`$. The middle factor is $`\mathrm{mat}\pi_T(g)`$. So the right side is $`\mathrm{mat}m_H(\mathrm{cut}(t),\pi_T(g))`$. $`\square`$

**Step 1 (invariance under radical elements).**

**Claim 5.** For $`H'\in\{H,H^{\mathrm s}\}`$, $`Y\in E^{m\times1}`$ and $`A\in E`$: $`\mathsf n_{H'}(x_0^{-1}Y_{\mathbb A},A_{\mathbb A})\in\Gamma_W`$.

*Proof.* Take $`H'=H`$; for $`H^{\mathrm s}`$ exchange $`k`$ and $`l`$. Put $`c=x_0^{-1}Y_{\mathbb A}`$. By (a), $`C_l=k_{\mathbb A}^*x^{-*}\varepsilon=k_{\mathbb A}^*J_{\mathbb A}x`$ and $`C_i=\varepsilon_0x_0^*i_{\mathbb A}^*J_{\mathbb A}x`$. Hence $`\tilde\iota cC_l=x^{-1}(iYk^*J)_{\mathbb A}x`$. Also $`\tilde kc^*\varepsilon_0C_i=x^{-1}k_{\mathbb A}Y_{\mathbb A}^*x_0^{-*}\varepsilon_0^2x_0^*i_{\mathbb A}^*J_{\mathbb A}x=x^{-1}(kY^*i^*J)_{\mathbb A}x`$. Next $`c^*\varepsilon_0c=Y_{\mathbb A}^*x_0^{-*}\varepsilon_0x_0^{-1}Y_{\mathbb A}=(Y^*J_0Y)_{\mathbb A}`$, so $`\beta(c,A_{\mathbb A})=b_{\mathbb A}`$ with $`b=\tfrac12(\jmath^{-1}(A+\bar A)+Y^*J_0Y)\in E`$. Therefore $`\mathrm{mat}\mathsf n_H(c,A_{\mathbb A})=x^{-1}\gamma_{\mathbb A}x`$ with

```math
\gamma=1-iYk^*J+kY^*i^*J-k\,b\,k^*J\in M_n(E).
```

Since $`\gamma_{\mathbb A}=x\mathrm{mat}(\mathsf n_H)x^{-1}`$ is invertible, $`\iota(\det\gamma)`$ is a unit and $`\det\gamma\ne0`$. From $`\mathrm{mat}(\mathsf n_H)^*\varepsilon\mathrm{mat}(\mathsf n_H)=\varepsilon`$ and $`x^{-*}\varepsilon x^{-1}=J_{\mathbb A}`$ we get $`(\gamma^*J\gamma)_{\mathbb A}=J_{\mathbb A}`$, hence $`\gamma^*J\gamma=J`$. So $`\gamma\in U(J)(E)`$, and by [the matrix of the rational embedding](grh_mat_rat_embed.md) the element $`\rho_W(\gamma)`$ has matrix $`x^{-1}\gamma_{\mathbb A}x`$. Thus $`\mathsf n_H(c,A_{\mathbb A})=\rho_W(\gamma)\in\Gamma_W`$ by the definition of $`\Gamma_W`$ [↗](../definitions/grh_space_gamma.md). $`\square`$

**Claim 6 (matrix strong approximation).** Since $`S\ne\emptyset`$, the set

```math
\Omega=\bigl\{(x_0^{-1}Y_{\mathbb A}+e_SC,\;A_{\mathbb A}+e_SZ):Y\in E^{m\times1},\ C\in\mathbb A^{m\times1},\ A\in E,\ Z\in\mathbb A\bigr\}
```

is dense in $`\mathbb A^{m\times1}\times\mathbb A`$.

*Proof.* First, $`E+e_S\mathbb A`$ is dense in $`\mathbb A`$. Pick $`v_0\in S`$; then $`e_Sb=b`$ for every adele $`b`$ supported at $`v_0`$. A basic neighbourhood of $`a\in\mathbb A`$ has the form $`U_{v_0}\times U'`$, with $`U_{v_0}`$ open in $`E_{v_0}`$ and $`U'`$ a basic open neighbourhood in the restricted product $`\mathbb A^{(v_0)}`$ over the places $`v\ne v_0`$. By [strong approximation](../library/cassels_global_fields/assets/lib_strong_approximation.md) with the omitted place $`v_0`$, there is $`\xi\in E`$ whose diagonal image lies in $`U'`$. Let $`b`$ be the adele with $`b_{v_0}=a_{v_0}-\xi`$ and all other components $`0`$. Then $`\xi+e_Sb=\xi+b`$ has component $`a_{v_0}`$ at $`v_0`$ and agrees with $`\xi`$ elsewhere, so it lies in $`U_{v_0}\times U'`$. Taking this entrywise, $`\{Y_{\mathbb A}+e_SC\}`$ is dense in $`\mathbb A^{m\times1}`$ (product topology). Left multiplication by $`x_0^{-1}`$ is a homeomorphism of $`\mathbb A^{m\times1}`$ and $`x_0^{-1}(Y_{\mathbb A}+e_SC)=x_0^{-1}Y_{\mathbb A}+e_S(x_0^{-1}C)`$, so the first components of $`\Omega`$ form a dense set. A product of dense sets is dense in the product. $`\square`$

**Claim 7.** For $`H'\in\{H,H^{\mathrm s}\}`$, all $`c\in\mathbb A^{m\times1}`$, $`z\in\mathbb A`$ and $`g\in G`$: $`D(\mathsf n_{H'}(c,z)g)=D(g)`$.

*Proof.* Fix $`g`$. The map $`\varphi(c,z)=D(\mathsf n_{H'}(c,z)g)`$ is continuous. Indeed, $`\mathrm{mat}\mathsf n_{H'}(c,z)`$ is a polynomial in the entries of $`c,z,c^*,z^*`$, the involution of $`\mathbb A`$ is continuous, matrix multiplication is continuous, and $`D`$ is continuous. Let $`(c,z)=(c_0+e_SC,z_0+e_SZ)\in\Omega`$ with $`c_0=x_0^{-1}Y_{\mathbb A}`$ and $`z_0=A_{\mathbb A}`$. Expanding with $`e_S^*=e_S=e_S^2`$: we have $`c^*\varepsilon_0c=c_0^*\varepsilon_0c_0+e_S(C^*\varepsilon_0c_0+c_0^*\varepsilon_0C+C^*\varepsilon_0C)`$ and $`z+z^*=z_0+z_0^*+e_S(Z+Z^*)`$. Hence $`\mathrm{mat}\mathsf n_{H'}(c,z)=\mathrm{mat}\mathsf n_{H'}(c_0,z_0)+e_SY`$ for some adelic matrix $`Y`$. Put $`b=\mathsf n_{H'}(c_0,z_0)g`$ and $`u=b^{-1}\mathsf n_{H'}(c,z)g`$. Then $`\mathrm{mat}(u)=1+e_S\mathrm{mat}(g)^{-1}\mathrm{mat}\mathsf n_{H'}(c_0,z_0)^{-1}Y\mathrm{mat}(g)`$. By Claim 2, $`D(\mathsf n_{H'}(c,z)g)=D(bu)=D(b)`$, and $`D(b)=D(g)`$ by Claim 5 and the $`\Gamma_W`$-invariance of $`D`$. So $`\varphi\equiv D(g)`$ on the dense set $`\Omega`$ (Claim 6). Since $`\varphi`$ is continuous and $`\mathbb C`$ is Hausdorff, $`\varphi\equiv D(g)`$. $`\square`$

By Claim 7 for $`H'=H`$, the last hypothesis gives $`F\colon G(E,s_0)\to\mathbb C`$ with

```math
D(m_H(t,g))=F(g)\qquad(t\in\mathrm{GL}_1(\mathbb A),\ g\in G(E,s_0)).\qquad\text{(1)}
```

Let $`\mathrm{Stab}=\{a\in G:D(ay)=D(y)\text{ for all }y\in G\}`$, a subgroup of $`G`$. By Claim 7 it contains every $`\mathsf n_H(c,z)`$ and every $`\mathsf n_{H^{\mathrm s}}(c,z)`$.

**Step 2 (reduction to the finite adelic group).** By [weak approximation](grh_weak_approximation.md) for $`W`$ with the empty set of places (for which $`G_f^{\emptyset}=G_f`$), the elements $`\gamma(1,h)`$ with $`\gamma\in\Gamma_W`$, $`h\in G_f`$ are dense in $`G`$. Suppose $`D((1,h))=D(1)`$ for every $`h\in G_f`$. Then $`D(\gamma(1,h))=D((1,h))=D(1)`$, so the continuous functions $`D`$ and $`D(1)`$ agree on a dense set, hence everywhere. Fix $`h\in G_f`$; it remains to show $`D((1,h))=D(1)`$.

**Step 3 (Iwasawa decomposition and cut).** By [the Iwasawa decomposition](grh_splitting_iwasawa.md) (with $`p`$ a point and weight $`0`$) applied to $`(1,h)`$, there are $`\kappa\in K`$, $`t\in\mathrm{GL}_1(\mathbb A)`$, $`c\in\mathbb A^{m\times1}`$, $`z\in\mathbb A`$ and $`x'\in G(E,s_0)`$ with $`(1,h)\kappa=\mathsf n_H(c,z)\,m_H(t,x')`$, and $`\kappa_w\in\mathrm{GL}_n(\mathcal O_w)`$ for every finite $`w`$. The entries of $`h`$ and $`h^{-1}`$ are integral at all but finitely many places, so there is a finite set $`R`$ of finite places with $`h_w\in\mathrm{GL}_n(\mathcal O_w)`$ for $`w\notin R`$. Put $`y=h^{-1}(h\kappa_f)_R\in G_f`$. For $`w\in\hat R`$, $`y_w=h_w^{-1}h_w\kappa_w=\kappa_w`$. For $`w\notin\hat R`$ we have $`w\notin R`$, so $`y_w=h_w^{-1}\in\mathrm{GL}_n(\mathcal O_w)`$. Thus $`y\in K_0(E,n)`$. Split $`y=ab`$ with $`a=(y)_S`$ and $`b=a^{-1}y`$. By the component formula, $`a\in G_{f,S}`$, and $`a\in K_0(E,n)`$ since each component of $`a`$ is $`y_w`$ or $`1`$. Also $`b_w=1`$ for $`w\in\hat S\supseteq S`$, so $`b\in K_0(E,n)\cap G_f^S`$. Using the two right invariances, then $`\pi_R((1,h)\kappa)=(1,(h\kappa_f)_R)=(1,hy)`$, then Claim 3 and Claim 7:

```math
D((1,h))=D((1,h)(1,a))=D((1,h)(1,a)(1,b))=D(\pi_R((1,h)\kappa))=D\bigl(\mathsf n_H(e_Rc,e_Rz)\,\pi_R(m_H(t,x'))\bigr)=D(\pi_R(m_H(t,x'))).
```

So it suffices to prove

```math
D(\pi_R(m_H(t,x)))=D(1)\qquad\text{for every }x\in G(E,s_0).\qquad\text{(2)}
```

**Step 4 (quasi-reflections).** Let $`\rho_0\colon U(J_0)(E)\to G(E,s_0)`$ be the [rational embedding](../definitions/grh_rat_embed.md) of $`W_0`$; by [its matrix formula](grh_mat_rat_embed.md), $`\mathrm{mat}\rho_0(\gamma)=x_0^{-1}\gamma_{\mathbb A}x_0`$. Define

```math
P=\bigl\{\gamma\in U(J_0)(E):\pi_R(m_H(t',\rho_0(\gamma)))\in\mathrm{Stab}\text{ for some }t'\in\mathrm{GL}_1(\mathbb A)\bigr\}.
```

The map $`\Phi(t',\gamma)=\pi_R(m_H(t',\rho_0(\gamma)))`$ is a homomorphism $`\mathrm{GL}_1(\mathbb A)\times U(J_0)(E)\to G`$, so $`\Phi^{-1}(\mathrm{Stab})`$ is a subgroup, and its projection $`P`$ to the second factor is a subgroup of $`U(J_0)(E)`$. For $`v\in E^m`$ and $`\sigma\in E^\times`$ with $`\sigma+\bar\sigma=v^*J_0v`$, the *quasi-reflection* is $`q_{v,\sigma}=1-\sigma^{-1}vv^*J_0`$. Using $`J_0^*=J_0`$,

```math
q_{v,\sigma}^*J_0q_{v,\sigma}=J_0+(\sigma\bar\sigma)^{-1}\bigl(v^*J_0v-\sigma-\bar\sigma\bigr)J_0vv^*J_0=J_0,
```

and $`\det J_0\ne0`$ makes $`q_{v,\sigma}`$ invertible, so $`q_{v,\sigma}\in U(J_0)(E)`$.

**Claim 8.** Every quasi-reflection $`q_{v,\sigma}`$ lies in $`P`$.

*Proof.* Put $`c=x_0^{-1}v_{\mathbb A}\in\mathbb A^{m\times1}`$. By [the standard form on rational vectors](grh_std_form_vec_at_point.md), $`c^*\varepsilon_0c=(v^*J_0v)_{\mathbb A}=\sigma+\bar\sigma`$. By (a), $`c^*\varepsilon_0=v_{\mathbb A}^*x_0^{-*}\varepsilon_0=v_{\mathbb A}^*(J_0)_{\mathbb A}x_0`$. For $`\xi\in E`$ put $`w(\xi)=-\jmath\xi(\jmath\sigma+1)\in E`$ and $`M(\xi)=\mathsf n_{H^{\mathrm s}}(\xi c,w(\xi))`$, with $`\beta_\xi=\beta(\xi c,w(\xi))=\tfrac12\bigl(\jmath^{-1}(w(\xi)+\overline{w(\xi)})+\bar\xi\xi(\sigma+\bar\sigma)\bigr)`$. Using $`\bar\jmath=-\jmath`$:

- for $`\xi=\jmath`$: $`\jmath^{-1}(w+\bar w)=-\jmath^2\sigma+\jmath^2\bar\sigma-2\jmath`$ and $`\bar\xi\xi(\sigma+\bar\sigma)=-\jmath^2(\sigma+\bar\sigma)`$, so $`\beta_{\jmath}=-\jmath(\jmath\sigma+1)`$;
- for $`\xi=\sigma^{-1}`$: $`\jmath^{-1}(w+\bar w)=-2\jmath-\sigma^{-1}+\bar\sigma^{-1}`$ and $`\bar\xi\xi(\sigma+\bar\sigma)=\sigma^{-1}+\bar\sigma^{-1}`$, so $`\beta_{\sigma^{-1}}=\bar\sigma^{-1}-\jmath`$;
- $`\beta(0,1)=\jmath^{-1}`$.

By Claim 1, in the coordinates of $`H`$ (and since $`(\xi c)^*\varepsilon_0=\bar\xi c^*\varepsilon_0`$), the elements $`M(\jmath)`$, $`\mathsf n_H(0,1)`$ and $`M(\sigma^{-1})`$ act by

```math
\begin{pmatrix}1&0&0\\-\jmath c&1&0\\\jmath(\jmath\sigma+1)&-\jmath c^*\varepsilon_0&1\end{pmatrix},\qquad
\begin{pmatrix}1&0&-\jmath^{-1}\\0&1&0\\0&0&1\end{pmatrix},\qquad
\begin{pmatrix}1&0&0\\-\sigma^{-1}c&1&0\\\jmath-\bar\sigma^{-1}&\bar\sigma^{-1}c^*\varepsilon_0&1\end{pmatrix}.
```

Let $`g=M(\sigma^{-1})\,\mathsf n_H(0,1)\,M(\jmath)\in G`$.

(i) The coordinates of $`\tilde k`$ are $`(1;0;0)`$. Applying $`M(\jmath)`$ gives $`(1;-\jmath c;\jmath(\jmath\sigma+1))`$. Applying $`\mathsf n_H(0,1)`$ gives $`(1-(\jmath\sigma+1);-\jmath c;\jmath(\jmath\sigma+1))=(-\jmath\sigma;-\jmath c;\jmath(\jmath\sigma+1))`$. Applying $`M(\sigma^{-1})`$, the middle coordinate becomes $`\jmath c-\jmath c=0`$. The last becomes

```math
(\jmath-\bar\sigma^{-1})(-\jmath\sigma)-\jmath\bar\sigma^{-1}(\sigma+\bar\sigma)+\jmath(\jmath\sigma+1)=-\jmath^2\sigma+\jmath\sigma\bar\sigma^{-1}-\jmath\sigma\bar\sigma^{-1}-\jmath+\jmath^2\sigma+\jmath=0 .
```

Hence $`\mathrm{mat}(g)\tilde k=\tilde k\,(-\jmath\sigma)`$.

(ii) The coordinate blocks of $`\tilde\iota`$ are $`(0;1;0)`$. Applying $`M(\jmath)`$ gives $`(0;1;-\jmath c^*\varepsilon_0)`$, and applying $`\mathsf n_H(0,1)`$ gives $`(c^*\varepsilon_0;1;-\jmath c^*\varepsilon_0)`$. Applying $`M(\sigma^{-1})`$, the middle block becomes $`1-\sigma^{-1}cc^*\varepsilon_0`$. Hence $`C_i\mathrm{mat}(g)\tilde\iota=1-\sigma^{-1}cc^*\varepsilon_0`$.

By (i) and [the radical-times-Levi factorisation](grh_exists_eq_radical_elt_mul_levi.md) with $`a=-\jmath\sigma`$, there are $`c',e',t'`$ and $`g_0\in G(E,s_0)`$ with $`g=\mathsf n_H(c',e')\,m_H(t',g_0)`$ and $`\mathrm{mat}(g_0)=C_i\mathrm{mat}(g)\tilde\iota`$. By (ii) and the formula for $`c^*\varepsilon_0`$,

```math
\mathrm{mat}(g_0)=1-\sigma^{-1}x_0^{-1}v_{\mathbb A}v_{\mathbb A}^*(J_0)_{\mathbb A}x_0=x_0^{-1}(q_{v,\sigma})_{\mathbb A}x_0=\mathrm{mat}\rho_0(q_{v,\sigma}),
```

so $`g_0=\rho_0(q_{v,\sigma})`$. Applying the endomorphism $`\pi_R`$ and Claim 3,

```math
\pi_R(m_H(t',\rho_0(q_{v,\sigma})))=\mathsf n_H(e_Rc',e_Re')^{-1}\,\mathsf n_{H^{\mathrm s}}(e_R\sigma^{-1}c,e_Rw(\sigma^{-1}))\,\mathsf n_H(0,e_R)\,\mathsf n_{H^{\mathrm s}}(e_R\jmath c,e_Rw(\jmath)).
```

Every factor lies in $`\mathrm{Stab}`$ by Claim 7, so the product does, and $`q_{v,\sigma}\in P`$. $`\square`$

**Step 5 (Witt's theorem by quasi-reflections).**

**Claim 9.** A subgroup $`P\le U(J_0)(E)`$ containing every quasi-reflection is all of $`U(J_0)(E)`$.

*Proof.* Write $`\langle a,b\rangle=a^*J_0b`$ for $`a,b\in E^m`$; it is linear in $`b`$ and $`\overline{\langle a,b\rangle}=\langle b,a\rangle`$. Since $`E`$ is a CM field, conjugation is nontrivial, so there is $`z_1\in E`$ with $`z_1\ne\bar z_1`$; in particular $`z_1\ne0`$. Let $`\gamma\in U(J_0)(E)`$ with columns $`y_i=\gamma e_i`$. We show by induction on subsets $`s`$ of the index set $`m`$ that there is $`g\in P`$ with $`ge_i=y_i`$ for all $`i\in s`$. For $`s=\emptyset`$ take $`g=1`$. Let $`g`$ work for $`s`$ and let $`j\notin s`$. Put $`x''=ge_j`$ and $`y=y_j`$. As $`g,\gamma`$ are unitary, $`\langle x'',y_i\rangle=\langle ge_j,ge_i\rangle=\langle e_j,e_i\rangle=\langle y,y_i\rangle`$ for $`i\in s`$, and $`\langle x'',x''\rangle=\langle y,y\rangle`$.

*Case A: $`\delta=\langle y,y-x''\rangle\ne0`$.* Put $`v=x''-y`$. Then $`\langle v,v\rangle=2\langle y,y\rangle-\langle x'',y\rangle-\langle y,x''\rangle=\delta+\bar\delta`$, so $`q=q_{v,\delta}`$ is a quasi-reflection, with $`qu=u-\delta^{-1}v\langle v,u\rangle`$. Now $`\langle v,x''\rangle=\langle y,y\rangle-\langle y,x''\rangle=\delta`$, so $`qx''=x''-v=y`$. For $`i\in s`$, $`\langle v,y_i\rangle=\langle x'',y_i\rangle-\langle y,y_i\rangle=0`$, so $`qy_i=y_i`$. Thus $`qg\in P`$ works for $`s\cup\{j\}`$.

*Case B: $`\delta=0`$.* Let $`a`$ be row $`j`$ of $`g^{-1}`$ and $`b`$ row $`j`$ of $`\gamma^{-1}`$. Then $`a(ge_i)=b(y_i)=[i=j]`$, so the row vectors $`a`$, $`b`$, $`a+b`$ all vanish on $`y_i`$ for $`i\in s`$. If $`a(y)=0`$ and $`b(x'')=0`$, then $`(a+b)(y)\,(a+b)(x'')=1\cdot1\ne0`$. Hence some $`\phi\in\{a,b,a+b\}`$ has $`\phi(y)\phi(x'')\ne0`$. As $`J_0`$ is invertible, $`\phi=\langle v_2,\cdot\rangle`$ with $`v_2=(\phi J_0^{-1})^*`$. Let $`r=\langle v_2,v_2\rangle=\bar r`$ and $`\sigma'=z_1(r-\bar z_1)/(z_1-\bar z_1)`$. Then $`\sigma'+\bar\sigma'=\bigl(z_1(r-\bar z_1)-\bar z_1(r-z_1)\bigr)/(z_1-\bar z_1)=r`$. Also $`\sigma'\ne0`$: $`z_1\ne0`$, and $`r=\bar z_1`$ would give $`\bar z_1=\bar r=z_1`$. So $`q'=q_{v_2,\sigma'}`$ is a quasi-reflection. It fixes each $`y_i`$, $`i\in s`$, since $`\phi(y_i)=0`$. Hence $`g'=q'g\in P`$ satisfies $`g'e_i=y_i`$ for $`i\in s`$, and $`g'e_j=x''-\sigma'^{-1}v_2\phi(x'')`$. Then

```math
\langle y,y-g'e_j\rangle=\delta+\sigma'^{-1}\langle y,v_2\rangle\phi(x'')=\sigma'^{-1}\overline{\phi(y)}\,\phi(x'')\ne0,
```

so Case A applies to $`g'`$ and gives an element of $`P`$ that works for $`s\cup\{j\}`$. For $`s=m`$ we get $`g\in P`$ with $`ge_i=\gamma e_i`$ for all $`i`$, that is $`\gamma=g\in P`$. $`\square`$

**Step 6 (conclusion).** We prove (2). The set $`\mathcal C=\{x\in G(E,s_0):D(\pi_R(m_H(t,x)))=D(1)\}`$ is closed. Indeed, $`x\mapsto\pi_R(m_H(t,x))`$ is continuous, because the matrix $`\tilde ktC_k+\tilde\iota\mathrm{mat}(x)C_i+\tilde\ell(t^{-1})^*C_l`$ is continuous in $`\mathrm{mat}(x)`$ and $`\pi_R`$ is continuous, and $`D`$ is continuous. By [weak approximation](grh_weak_approximation.md) for $`W_0`$ and the finite set $`R`$, the elements $`\rho_0(\gamma)(1,h_0)`$, with $`\gamma\in U(J_0)(E)`$ (so that $`\rho_0(\gamma)`$ runs over $`\Gamma_{W_0}`$) and $`h_0\in G_f(E,m)`$ such that $`(h_0)_w=1`$ for $`w\in R`$, are dense in $`G(E,s_0)`$. For such $`h_0`$, (c) gives $`(h_0)_w=1`$ for all $`w\in\hat R`$, so $`\pi_R((1,h_0))=1`$ and $`\pi_R(\rho_0(\gamma)(1,h_0))=\pi_R(\rho_0(\gamma))`$. By Claims 8 and 9, $`\gamma\in P`$. So there is $`t'`$ with $`\pi_R(m_H(t',\rho_0(\gamma)))\in\mathrm{Stab}`$, whence $`D(\pi_R(m_H(t',\rho_0(\gamma))))=D(\pi_R(m_H(t',\rho_0(\gamma)))\cdot1)=D(1)`$. By Claim 4 and (1),

```math
D\bigl(\pi_R(m_H(t,\rho_0(\gamma)(1,h_0)))\bigr)=D\bigl(m_H(\mathrm{cut}(t),\pi_R\rho_0(\gamma))\bigr)=F(\pi_R\rho_0(\gamma))=D\bigl(m_H(\mathrm{cut}(t'),\pi_R\rho_0(\gamma))\bigr)=D\bigl(\pi_R(m_H(t',\rho_0(\gamma)))\bigr)=D(1).
```

So $`\mathcal C`$ contains a dense set and is closed, hence $`\mathcal C=G(E,s_0)`$. This is (2). By Step 3, $`D((1,h))=D(1)`$, and by Step 2, $`D(g)=D(1)`$ for every $`g\in G(E,s)`$. $`\blacksquare`$

## Formalization

```lean
lemma IsAutFunction.apply_eq_apply_one {E n m : Type} [Field E] [CMType E] [WeilData E] [Fintype n]
  [Fintype m] {s s₀} {W : Space E n s} {W₀ : Space E m s₀} (H : W.Splitting W₀ Unit) {S D} (hD :
  IsAutFunction W D) (hS : S.Nonempty) (on : HasLevel D (supportedOn n S)) (hK :
  HasLevel D (Kf E n ⊓ Gf.trivialOn n S)) (h : (∀ c z g,
  D (H.radicalElt c z * g) = D g) → ∃ F : _ → ℂ, ∀ t g, D (H.levi (t, g)) = F g) : ∀ g, D g = D 1 :=
```
