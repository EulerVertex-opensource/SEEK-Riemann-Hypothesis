---
type: lemma
title: "Forms of a given level are spanned by their isotypic parts"
status: draft
source:
  kind: note
depends_on: [grh_le_span_is_spherical_off, grh_forms_of_level_le_level_space, grh_exists_isotypic_of_is_spherical_off, grh_level_of_le_kf, grh_is_open_level_of, grh_gap_finite_form_translation_level_space]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_cm_type_2, grh_space_2, grh_base_level, grh_forms_of_level, grh_isotypic_2, grh_space_forms, grh_eigenforms_at, grh_hecke_split, grh_hecke_gl, grh_is_spherical_off, grh_has_hecke_poly_at, grh_level_of_2, grh_rep_off, grh_component_on, lib_unitary_group_hermitian_adelic]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "BaseLevel.formsOfLevel_le_of_eigensystem"
  module: "Lib.LocalGL.TaylorWiles.HeckeAlgebra"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TaylorWiles/HeckeAlgebra.lean"
  lines: "52-57"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with a [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$, and let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md). Let $`n`$ be a finite index set, $`V`$ a [space](../definitions/grh_space_2.md) on $`n`$ with all signs $`1`$, $`\kappa`$ a weight, $`c\in\mathbb N`$, $`D`$ a [base-level datum](../definitions/grh_base_level.md) for $`(V,\kappa,c)`$, $`J`$ a finite set and $`L\colon J\to\Sigma_f`$ a family of finite places. Write $`\mathrm{Forms}(L)`$ for the [forms of level](../definitions/grh_forms_of_level.md) $`L`$ and $`\mathcal X(L)`$ for the set of [isotypic spaces](../definitions/grh_isotypic_2.md) $`x`$ with $`x\cap\mathrm{Forms}(L)\ne0`$.

If $`M`$ is a complex subspace of the space of forms with $`x\cap\mathrm{Forms}(L)\subseteq M`$ for every $`x\in\mathcal X(L)`$, then

```math
\mathrm{Forms}(L)\subseteq M .
```

## Proof

**Notation.** Write $`F=\mathcal A_\kappa(V)`$ for the [space of forms](../definitions/grh_space_forms.md) and $`R`$ for right translation, $`(R(g)f)(a)=f(ag)`$. Then $`R(gh)=R(g)R(h)`$. Let $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^\dagger g=I\}`$, and let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). For a set $`T`$ of finite places, $`G_f^{T}`$ is the subgroup of elements with identity component at every place of $`T`$. Let $`S`$ and $`Y`$ be the place set and the subspace of the [base-level datum](../definitions/grh_base_level.md) $`D`$. Let $`g\mapsto g_S`$ be the [component cutoff](../definitions/grh_component_on.md) keeping the components at $`S\cup\overline S`$, and let $`g\mapsto g_{\mathrm{off}}`$ keep the components outside $`S\cup\overline S`$. Thus $`R^{\mathrm{off}}(g)=R(g_{\mathrm{off}})`$ is the [off-level translation](../definitions/grh_rep_off.md). Since multiplication in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ is componentwise, $`g=g_Sg_{\mathrm{off}}`$. Let $`K(L)`$ be the [congruence level](../definitions/grh_level_of_2.md) of the elements of $`K_0`$ that reduce to $`1`$ at every $`L(j)`$. By definition, the [forms of level](../definitions/grh_forms_of_level.md) $`L`$ are

```math
\mathcal F:=\mathrm{Forms}(L)=\{f\in Y: R(k_{\mathrm{off}})f=f\text{ for all }k\in K(L)\}.
```

Put $`A=L(J)`$, which is finite because $`J`$ is finite, and $`S'=A\cup S`$, a finite set of finite places. For a finite place $`w`$, $`\bar w`$ is its conjugate place. Let $`K_w`$ be the subgroup of $`K_0`$ whose elements have identity components at all places outside $`\{w,\bar w\}`$. If $`w`$ is split ($`\bar w\ne w`$), let $`\mathcal O_w`$ be the valuation ring of $`E_w`$, $`U_w=\mathrm{GL}_n(\mathcal O_w)`$, $`\iota_w\colon\mathrm{GL}_n(E_w)\to G_f`$ the split-place embedding, and $`T_{w,j}`$ the [Hecke operator](../definitions/grh_hecke_split.md) of $`R`$ at $`w`$:

```math
T_{w,j}=\sum^{\mathrm{fin}}_{q\in\mathrm{GL}_n(E_w)/U_w}\mathbf 1_{D_{w,j}}(\tilde q)\,R(\iota_w(\tilde q)),
```

where $`\tilde q`$ is the fixed representative of $`q`$, $`D_{w,j}`$ is the basic double coset, and $`\sum^{\mathrm{fin}}`$ is the finitary sum (zero if infinitely many terms are nonzero). Complex conjugation on $`E`$ induces ring isomorphisms $`c_w\colon E_w\to E_{\bar w}`$, and the involution of $`\mathbb A_{E,f}`$ satisfies $`\bar a_{\bar w}=c_w(a_w)`$. Consequently $`(g^\dagger)_{\bar w}=c_w(g_w)^{\mathsf T}`$ for every matrix $`g`$ over $`\mathbb A_{E,f}`$.

Two componentwise facts are used repeatedly.

- (U) *Unitarity.* For $`g\in G_f`$ and every finite place $`w`$, evaluating $`g^\dagger g=I`$ at $`\bar w`$ gives $`c_w(g_w)^{\mathsf T}g_{\bar w}=I`$, so $`g_{\bar w}=c_w(g_w^{-1})^{\mathsf T}`$. In particular, $`g_w=I`$ implies $`g_{\bar w}=I`$.
- (K) *Integrality.* A matrix $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ lies in $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ exactly when $`g`$ and $`g^{-1}`$ have entries in $`\widehat{\mathcal O}_E`$. Since $`\widehat{\mathcal O}_E`$ consists of the finite adeles integral at every place, this holds exactly when $`g_v\in U_v=\mathrm{GL}_n(\mathcal O_v)`$ for every finite place $`v`$. So $`g\in G_f`$ lies in $`K_0`$ if and only if all its components are integral units.

The split-place embedding has the matrix $`\iota_w(h)=h^{(w)}\bigl((h^{-1})^{(w)}\bigr)^\dagger`$. Here $`h^{(w)}`$ has component $`h`$ at $`w`$ and $`I`$ elsewhere. By the formula for $`\dagger`$, the factor $`\bigl((h^{-1})^{(w)}\bigr)^\dagger`$ has component $`c_w(h^{-1})^{\mathsf T}`$ at $`\bar w`$ and $`I`$ elsewhere. Since $`w\ne\bar w`$,

```math
\iota_w(h)_w=h,\qquad \iota_w(h)_{\bar w}=c_w(h^{-1})^{\mathsf T},\qquad \iota_w(h)_v=I\ \ (v\notin\{w,\bar w\}).\qquad\text{(E)}
```

The map $`h\mapsto c_w(h^{-1})^{\mathsf T}`$ is multiplicative, so $`\iota_w`$ is a group homomorphism.

**Claim 1.** $`\mathcal F`$ is finite-dimensional.

*Proof.* By axiom 4 of a base-level datum, there are an open subgroup $`K\le G_f`$ and a monoid homomorphism $`\chi\colon K\to\mathbb C`$ with $`R(k_S)f=\chi(k)f`$ for $`f\in Y`$ and $`k\in K`$. Let $`f\in\mathcal F`$ and $`k\in K\cap K(L)`$. Then

```math
R(k)f=R(k_S)R(k_{\mathrm{off}})f=R(k_S)f=\chi(k)f.
```

The second equality holds because $`k\in K(L)`$, and the third because $`f\in Y`$ and $`k\in K`$. So $`\mathcal F`$ lies in the level space of $`(K\cap K(L),\chi|_{K\cap K(L)})`$. The subgroup $`K(L)`$ is open because $`J`$ is finite ([openness of level subgroups](grh_is_open_level_of.md), with $`H`$ the trivial subgroup). Hence $`K\cap K(L)`$ is open, and that level space is finite-dimensional by [finite-dimensionality of level spaces](grh_gap_finite_form_translation_level_space.md). A subspace of a finite-dimensional space is finite-dimensional. $`\square`$

**Claim 2.** Every $`f\in\mathcal F`$ satisfies $`R(k)f=f`$ for all $`k\in K_0\cap G_f^{S'}`$. If $`w,\bar w\notin S'`$, then $`K_w\subseteq K_0\cap G_f^{S'}`$, so every $`f\in\mathcal F`$ is fixed by $`R(K_w)`$.

*Proof.* The first assertion is [right-translation invariance of base-level forms](grh_forms_of_level_le_level_space.md). For the second, let $`k\in K_w`$. Every place $`v\in S'`$ lies outside $`\{w,\bar w\}`$, so $`k_v=I`$. Hence $`k\in K_0\cap G_f^{S'}`$. $`\square`$

**Claim 3.** Let $`w`$ be a split place and $`j\in\mathbb N`$.

(a) If $`g\in G_f`$ has $`g_w=I`$, then $`R(g)T_{w,j}=T_{w,j}R(g)`$ on $`F`$.

(b) For $`h\in U_w`$ we have $`\iota_w(h)\in K_w`$. Conversely, every $`k\in K_w`$ equals $`\iota_w(k_w)`$ with $`k_w\in U_w`$.

(c) If $`f\in F`$ is fixed by $`R(K_w)`$, then so is $`T_{w,j}f`$.

(d) If $`g\in K_0`$ and $`f\in F`$ is fixed by $`R(K_w)`$, then $`T_{w,j}R(g)f=R(g)T_{w,j}f`$.

*Proof.* (a) By (U), $`g_{\bar w}=I`$. For $`h\in\mathrm{GL}_n(E_w)`$, (E) shows that $`\iota_w(h)`$ has identity components outside $`\{w,\bar w\}`$, while $`g`$ has identity components at $`w,\bar w`$. Since multiplication is componentwise, $`g\iota_w(h)=\iota_w(h)g`$, so $`R(g)R(\iota_w(h))=R(\iota_w(h))R(g)`$. The coefficients $`\mathbf 1_{D_{w,j}}(\tilde q)`$ do not depend on the vector. If infinitely many of them are nonzero, then $`T_{w,j}=0`$ and both sides vanish. Otherwise $`T_{w,j}`$ is a finite sum $`\sum_q\mathbf 1_{D_{w,j}}(\tilde q)R(\iota_w(\tilde q))`$, and $`R(g)`$ commutes with each term, so it commutes with the sum.

(b) Let $`h\in U_w`$. By (E), $`\iota_w(h)`$ has components $`h`$, $`c_w(h^{-1})^{\mathsf T}`$ and $`I`$; these lie in $`U_w`$, $`U_{\bar w}`$ (since $`c_w`$ maps $`\mathcal O_w`$ onto $`\mathcal O_{\bar w}`$) and $`U_v`$ respectively. So $`\iota_w(h)\in K_0`$ by (K). It has identity components outside $`\{w,\bar w\}`$, so $`\iota_w(h)\in K_w`$. Conversely, let $`k\in K_w`$. Then $`k_w\in U_w`$ by (K), and $`k_{\bar w}=c_w(k_w^{-1})^{\mathsf T}`$ by (U). The other components of $`k`$ are $`I`$. Comparing with (E), $`k=\iota_w(k_w)`$.

(c) First, $`D_{w,j}`$ is stable under left and right multiplication by $`U_w`$. Let $`a,b\in U_w`$ and $`g\in D_{w,j}`$. The entries of $`agb`$ are integral. We have $`\varpi(agb)^{-1}=b^{-1}(\varpi g^{-1})a^{-1}`$, which has integral entries. Finally, $`\det(agb)=\det a\det g\det b`$ with $`\det a,\det b`$ units, so $`\det(agb)`$ has the same valuation as $`\det g`$. By the description of $`D_{w,j}`$ in the [Hecke operator definition](../definitions/grh_hecke_split.md), $`agb\in D_{w,j}`$.

Let $`k\in K_w`$. By (b), $`k=\iota_w(u)`$ with $`u\in U_w`$. Left multiplication by $`u`$ is a bijection $`\lambda`$ of $`\mathrm{GL}_n(E_w)/U_w`$. For a coset $`q`$, write $`u\tilde q=\widetilde{\lambda(q)}\,m_q`$ with $`m_q\in U_w`$. Then $`\mathbf 1_{D_{w,j}}(\tilde q)=\mathbf 1_{D_{w,j}}(u\tilde q)=\mathbf 1_{D_{w,j}}(\widetilde{\lambda(q)})`$ by bi-invariance. Moreover

```math
R(k)R(\iota_w(\tilde q))f=R(\iota_w(u\tilde q))f=R(\iota_w(\widetilde{\lambda(q)}))R(\iota_w(m_q))f=R(\iota_w(\widetilde{\lambda(q)}))f,
```

since $`\iota_w(m_q)\in K_w`$ by (b) and $`f`$ is fixed by $`R(K_w)`$. The coefficient families $`q\mapsto\mathbf 1_{D_{w,j}}(\tilde q)`$ and $`q\mapsto\mathbf 1_{D_{w,j}}(\widetilde{\lambda(q)})`$ coincide, so the bijection $`\lambda`$ matches their supports. If the support is infinite, $`T_{w,j}=0`$ and $`R(k)T_{w,j}f=0=T_{w,j}f`$. If it is finite, reindexing the finite sum by $`\lambda`$ gives

```math
R(k)T_{w,j}f=\sum_q\mathbf 1_{D_{w,j}}(\widetilde{\lambda(q)})\,R(\iota_w(\widetilde{\lambda(q)}))f=\sum_{q'}\mathbf 1_{D_{w,j}}(\tilde q')\,R(\iota_w(\tilde q'))f=T_{w,j}f.
```

(d) Put $`u=\iota_w(g_w)`$. Since $`g\in K_0`$, (K) gives $`g_w\in U_w`$, so $`u\in K_w`$ by (b). Let $`g'=gu^{-1}`$. By (E) and (U), $`u_w=g_w`$ and $`u_{\bar w}=c_w(g_w^{-1})^{\mathsf T}=g_{\bar w}`$. Hence $`g'_w=I`$ (and $`g'_{\bar w}=I`$). Using that $`f`$ and $`T_{w,j}f`$ are fixed by $`R(u)`$ (the latter by (c)) and part (a) for $`g'`$,

```math
R(g)T_{w,j}f=R(g')R(u)T_{w,j}f=R(g')T_{w,j}f=T_{w,j}R(g')f=T_{w,j}R(g')R(u)f=T_{w,j}R(g)f.\qquad\square
```

**Claim 4.** Let $`w`$ be a split place with $`w\notin S'`$ and $`\bar w\notin S'`$, and let $`j\in\mathbb N`$. Then $`T_{w,j}f\in\mathcal F`$ for every $`f\in\mathcal F`$.

*Proof.* (i) $`T_{w,j}f\in Y`$. The operator $`T_{w,j}`$ is a complex-linear endomorphism of $`F`$. Let $`k\in K_0`$. Since $`w\notin S`$ and $`\bar w\notin S`$, the place $`w`$ is not in $`S\cup\overline S`$, so $`(k_S)_w=I`$. By Claim 3(a), $`R(k_S)`$ commutes with $`T_{w,j}`$. Axiom 3 of the base-level datum then gives $`T_{w,j}(Y)\subseteq Y`$.

(ii) Let $`k\in K(L)`$. Then $`k\in K_0`$ by [the inclusion of the level subgroup](grh_level_of_le_kf.md) in $`K_0`$. The element $`k_{\mathrm{off}}\in G_f`$ has components $`k_v`$ or $`I`$, all in $`U_v`$, so $`k_{\mathrm{off}}\in K_0`$ by (K). By Claim 2, $`f`$ is fixed by $`R(K_w)`$. Claim 3(d) with $`g=k_{\mathrm{off}}`$ gives

```math
R(k_{\mathrm{off}})T_{w,j}f=T_{w,j}R(k_{\mathrm{off}})f=T_{w,j}f,
```

since $`f\in\mathcal F`$. With (i), $`T_{w,j}f\in\mathcal F`$. $`\square`$

**Claim 5.** $`\mathcal F`$ is contained in the complex span of the set $`\mathcal T`$ of nonzero $`f\in\mathcal F`$ fixed by $`R(K_0\cap G_f^{S'})`$ for which there is a family $`P\colon\Sigma_f\to\mathbb C[X]`$ with the following property. For every split place $`w`$ with $`w,\bar w\notin S'`$, the form $`f`$ is fixed by $`R(K_w)`$, and there is $`t\colon\mathbb N\to\mathbb C`$ with

```math
P(w)=\sum_{j=0}^{|n|}(-1)^jq_w^{\binom j2}t(j)X^{|n|-j}\quad\text{and}\quad T_{w,j}f=t(j)f\quad\text{for all }j.
```

*Proof.* Apply [spanning by Hecke eigenforms off a finite set](grh_le_span_is_spherical_off.md) with the finite set $`S'`$ and the subspace $`\mathcal F`$. Its hypotheses hold. $`\mathcal F`$ is fixed pointwise by $`K_0\cap G_f^{S'}`$ (Claim 2). It is finite-dimensional (Claim 1). It is stable under every $`T_{w,j}`$ with $`w`$ split and $`w,\bar w\notin S'`$ (Claim 4). The conclusion of that lemma is exactly the assertion. $`\square`$

**Claim 6.** $`\mathcal T\subseteq M`$.

*Proof.* Let $`f\in\mathcal T`$ with family $`P`$. Then $`f\ne0`$, and $`f`$ is fixed by every element of $`K_0`$ with identity components at the places of $`S'`$. At each split $`w`$ with $`w,\bar w\notin S'`$, the form $`f`$ is fixed by $`K_w`$ and has Hecke eigenvalues $`t_w`$ with $`P(w)`$ of the displayed form. These are the hypotheses of [the existence of an isotypic space containing a spherical eigenform](grh_exists_isotypic_of_is_spherical_off.md) for the finite set $`S'`$. That lemma gives an [isotypic space](../definitions/grh_isotypic_2.md) $`x`$ with $`f\in x`$. Then $`f\in x\cap\mathcal F`$ and $`f\ne0`$, so $`x\cap\mathrm{Forms}(L)\ne0`$, that is, $`x\in\mathcal X(L)`$. By the hypothesis on $`M`$, $`f\in x\cap\mathrm{Forms}(L)\subseteq M`$. $`\square`$

**Conclusion.** $`M`$ is a complex subspace containing $`\mathcal T`$ (Claim 6), so it contains $`\mathrm{span}_{\mathbb C}\mathcal T`$. By Claim 5, $`\mathrm{Forms}(L)\subseteq\mathrm{span}_{\mathbb C}\mathcal T\subseteq M`$. $`\blacksquare`$

## Formalization

```lean
lemma formsOfLevel_le_of_eigensystem {N} (H : ∀ x : D.Eigensystem L, x.1.1 ⊓ D.formsOfLevel L ≤ N) :
  D.formsOfLevel L ≤ N := by
```
