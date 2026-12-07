---
type: lemma
title: "Equivariance of the zero term under the stabilizer of the isotropic frame"
status: draft
source:
  kind: note
depends_on: [grh_exists_eq_radical_elt_mul_levi, grh_levi_conj_radical_elt, grh_gap_exists_zero_term_omega_eq_smul, grh_gap_zero_term_omega_levi]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_g_mat, grh_k_adelic, grh_i_adelic, grh_splitting_zero_term, grh_space_omega, grh_chi_adelic, grh_splitting_levi, grh_g_of_mat, grh_std_form_2, grh_to_adele_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.zeroTerm_omega"
  module: "Lib.Weil.MixedModel.ZeroTermLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTermLaw.lean"
  lines: "100-106"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$.

Let $`g\in G(E,s)`$ and $`g_0\in G(E,s_0)`$ be elements of the [adelic unitary groups](../definitions/grh_g.md), with [underlying adelic matrices](../definitions/grh_g_mat.md) also written $`g`$ and $`g_0`$, and let $`a\in\mathrm{GL}_p(\mathbb A_E)`$. Assume $`\tilde\iota^\vee g\,\tilde\iota=g_0`$ and $`g\tilde k=\tilde k\,a`$, where $`\tilde k`$ and $`\tilde\iota`$ are the [isotropic frame](../definitions/grh_k_adelic.md) and the [inclusion](../definitions/grh_i_adelic.md) of $`D`$ in standard adelic coordinates and $`\tilde\iota^\vee`$ is the [Levi coordinate matrix](../definitions/grh_splitting_levi.md) $`C_i`$ for the inclusion. Let $`d\in\mathbb A_E^\times`$ with $`\det a=d`$. Then for every $`f\in\mathcal S(V)`$,
```math
Z_D\bigl(\omega_V(g)f\bigr)=\chi_{\mathbb A}(d)^{-1}\,\omega_{V_0}(g_0)\,Z_D(f),
```
where $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md), $`\omega_V`$ and $`\omega_{V_0}`$ are the [adelic Weil representations](../definitions/grh_space_omega.md), and $`\chi_{\mathbb A}`$ is the [normalized adelic splitting character](../definitions/grh_chi_adelic.md).

## Proof

**Notation.** Let $`x,x_0`$ be the adelic frames of $`V,V_0`$, let $`J,J_0`$ be their Gram matrices, and let $`k,l,i`$ be the matrices of $`D`$. Write $`\iota`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) $`E\to\mathbb A_E`$, applied entrywise, and $`J_s=J_{s,\mathbb A}`$, $`J_{s_0}=J_{s_0,\mathbb A}`$ for the [standard forms](../definitions/grh_std_form_2.md). As in the definition of the [Levi homomorphism](../definitions/grh_splitting_levi.md) $`m_D`$, put

```math
\tilde k=x^{-1}\iota(k),\quad \tilde\iota=x^{-1}\iota(i)x_0,\quad \tilde\ell=x^{-1}\iota(l),\quad C_k=\tilde\ell^*J_s,\quad C_i=J_{s_0}\tilde\iota^*J_s,\quad C_l=\tilde k^*J_s .
```

The dual coordinate map in the statement is $`\tilde\iota^\vee=C_i`$. For $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$, let $`\mathsf n_D(c,e)\in G(E,s)`$ be the radical element of [the decomposition lemma](grh_exists_eq_radical_elt_mul_levi.md). It is the [element with matrix](../definitions/grh_g_of_mat.md) $`1+R(c,e)`$, where

```math
R(c,e)=-\tilde\iota\,c\,C_l+\tilde k\,c^*J_{s_0}C_i-\tilde k\,Q(c,e)\,C_l,\qquad Q(c,e)=\iota(\tfrac12)\bigl(\iota(\jmath^{-1})(e+e^*)+c^*J_{s_0}c\bigr).
```

Group elements of $`G(E,s)`$ are identified with their [adelic matrices](../definitions/grh_g_mat.md) through a group isomorphism onto $`U(J_s)\subseteq\mathrm{GL}_n(\mathbb A_E)`$. So the matrix map is multiplicative and injective, and two group elements with the same matrix are equal. The same holds for $`G(E,s_0)`$, and the identity of $`G(E,s_0)`$ has matrix $`I_{n_0}`$. Scalars of $`\mathbb A_E`$ commute with all matrices. The conjugate transpose commutes with $`\iota`$, because the involution of $`\mathbb A_E`$ restricts on $`\iota(E)`$ to CM conjugation.

**Claim 1 (duality of frames and coordinates).**

```math
C_k\tilde k=1,\quad C_l\tilde k=0,\quad C_l\tilde\ell=1,\quad C_l\tilde\iota=0,\quad C_i\tilde k=0,\quad C_i\tilde\iota=1 .
```

*Proof.* The frame identity $`x^*\iota(J)x=J_s`$ gives $`(x^{-1})^*J_sx^{-1}=\iota(J)`$. Hence, for $`u,v\in\{k,l\}`$, $`\tilde u^*J_s\tilde v=\iota(u^*Jv)`$, $`\tilde\iota^*J_s\tilde v=x_0^*\iota(i^*Jv)`$, and $`\tilde\iota^*J_s\tilde\iota=x_0^*\iota(i^*Ji)x_0=x_0^*\iota(J_0)x_0=J_{s_0}`$, the last step by the frame identity of $`V_0`$. By the [splitting identities](../definitions/grh_splitting.md) $`k^*Jk=0`$, $`l^*Jk=I_p`$, $`i^*Jk=0`$ and $`i^*Jl=0`$, this gives:
- $`C_l\tilde k=\tilde k^*J_s\tilde k=0`$;
- $`C_k\tilde k=\tilde\ell^*J_s\tilde k=I_p`$;
- $`C_l\tilde\ell=(\tilde\ell^*J_s\tilde k)^*=I_p`$, using $`J_s^*=J_s`$;
- $`C_l\tilde\iota=(\tilde\iota^*J_s\tilde k)^*=0`$;
- $`C_i\tilde k=J_{s_0}\tilde\iota^*J_s\tilde k=0`$;
- $`C_i\tilde\iota=J_{s_0}^2=I_{n_0}`$, since $`J_{s_0}`$ is diagonal with entries $`\pm1`$.

$`\square`$

**Claim 2 (radical elements).** For all $`c,e`$:
(a) $`\mathsf n_D(c,e)\tilde k=\tilde k`$;
(b) $`C_i\,\mathsf n_D(c,e)\,\tilde\iota=I_{n_0}`$;
(c) with $`e'=\iota(\tfrac13)e`$, $`\mathsf n_D(c,e')\,\mathsf n_D(c,e)=\mathsf n_D(2c,4e')`$.

*Proof.* Every term of $`R(c,e)`$ ends in $`C_l`$ or $`C_i`$, and $`C_l\tilde k=C_i\tilde k=0`$ by Claim 1. So $`R(c,e)\tilde k=0`$, which is (a). For (b), Claim 1 gives $`C_i\tilde\iota=I`$ and $`C_l\tilde\iota=0`$, and the factor $`C_i\tilde k`$ vanishes. Hence

```math
C_i(1+R(c,e))\tilde\iota=I-(C_i\tilde\iota)c(C_l\tilde\iota)+(C_i\tilde k)(\cdots)-(C_i\tilde k)(\cdots)=I .
```

For (c), expand $`(1+R(c,e'))(1+R(c,e))=1+R(c,e')+R(c,e)+R(c,e')R(c,e)`$. In the product $`R(c,e')R(c,e)`$, each term of the left factor ends in $`C_l`$ or $`C_i`$, and each term of the right factor begins with $`\tilde\iota`$ or $`\tilde k`$. By Claim 1, $`C_l\tilde\iota=C_l\tilde k=C_i\tilde k=0`$ and $`C_i\tilde\iota=I`$. The only surviving product is therefore $`(\tilde kc^*J_{s_0}C_i)(-\tilde\iota cC_l)=-\tilde kc^*J_{s_0}cC_l`$. Hence

```math
(1+R(c,e'))(1+R(c,e))=1-\tilde\iota(2c)C_l+\tilde k(2c)^*J_{s_0}C_i-\tilde k\bigl(Q(c,e')+Q(c,e)+c^*J_{s_0}c\bigr)C_l .
```

The scalar $`\tfrac13`$ is fixed by the involution, so $`e'+e'^*=\iota(\tfrac13)(e+e^*)`$. Therefore

```math
Q(c,e')+Q(c,e)+c^*J_{s_0}c=\iota(\tfrac12)\iota(\jmath^{-1})\bigl((e'+e'^*)+(e+e^*)\bigr)+2c^*J_{s_0}c=\iota(2)\iota(\jmath^{-1})(e'+e'^*)+2c^*J_{s_0}c,
```

because $`(e'+e'^*)+(e+e^*)=\iota(\tfrac43)(e+e^*)=\iota(4)(e'+e'^*)`$. On the other side, $`Q(2c,4e')=\iota(\tfrac12)\bigl(\iota(\jmath^{-1})\cdot4(e'+e'^*)+4c^*J_{s_0}c\bigr)=\iota(2)\iota(\jmath^{-1})(e'+e'^*)+2c^*J_{s_0}c`$. The two expressions agree, so the product matrix is $`1+R(2c,4e')`$. The matrix map is multiplicative and injective, which gives (c). $`\square`$

**Claim 3.** Let $`a_2=\iota(2)I_p\in\mathrm{GL}_p(\mathbb A_E)`$, with inverse $`\iota(\tfrac12)I_p`$, and put $`m=m_D(a_2,1)`$. For all $`c,e`$, with $`e'=\iota(\tfrac13)e`$,

```math
m\,\mathsf n_D(c,e')=\mathsf n_D(c,e')\,\mathsf n_D(c,e)\,m .
```

*Proof.* [Conjugation of a radical element by a Levi element](grh_levi_conj_radical_elt.md), with $`a=a_2`$ and $`g=1`$, gives $`m\,\mathsf n_D(c,e')=\mathsf n_D(I_{n_0}c\,a_2^*,\ a_2e'a_2^*)\,m`$. Since $`a_2^*=\iota(2)I_p`$, the right side is $`\mathsf n_D(2c,4e')\,m`$. Claim 2(c) rewrites it as $`\mathsf n_D(c,e')\mathsf n_D(c,e)\,m`$. $`\square`$

**Step 1 (decomposition).** By hypothesis $`g\tilde k=\tilde k\,a`$. [The decomposition lemma](grh_exists_eq_radical_elt_mul_levi.md) gives $`c,e`$, $`t\in\mathrm{GL}_p(\mathbb A_E)`$ and $`g_0'\in G(E,s_0)`$ with

```math
g=\mathsf n_D(c,e)\,m_D(t,g_0'),\qquad t=a,\qquad g_0'=C_i\,g\,\tilde\iota\ \text{(as matrices)}.
```

By hypothesis $`C_ig\tilde\iota=g_0`$, so $`g_0'`$ and $`g_0`$ have the same matrix, and $`g_0'=g_0`$. Since $`t=a`$, $`\det t=\det a=d`$ in $`\mathbb A_E`$. Ideles are the units of $`\mathbb A_E`$ and are determined by their underlying values, so $`\det t=d`$ as ideles. Put

```math
\mathsf n=\mathsf n_D(c,e),\qquad \mathsf n'=\mathsf n_D(c,e'),\ e'=\iota(\tfrac13)e,\qquad m_1=m_D(t,g_0),
```

so that $`g=\mathsf n\,m_1`$.

**Step 2 (scalars).** Let $`e''\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$. By Claim 2(a),(b), the element $`\mathsf n_D(c,e'')`$ satisfies $`\mathsf n_D(c,e'')\tilde k=\tilde k\,I_p`$ and $`C_i\,\mathsf n_D(c,e'')\,\tilde\iota=I_{n_0}`$, the matrix of $`1\in G(E,s_0)`$. So [the scalar intertwining lemma](grh_gap_exists_zero_term_omega_eq_smul.md), with $`g_0=1`$ and $`a=I_p`$, gives a complex number $`\lambda(e'')`$ such that, for all $`F\in\mathcal S(V)`$,

```math
Z_D\bigl(\omega_V(\mathsf n_D(c,e''))F\bigr)=\lambda(e'')\,\omega_{V_0}(1)Z_D(F)=\lambda(e'')\,Z_D(F),
```

because $`\omega_{V_0}(1)=\mathrm{id}`$. By [the Levi law](grh_gap_zero_term_omega_levi.md) applied to $`(a_2,1)`$, with $`\kappa=\chi_{\mathbb A}(\det a_2)^{-1}`$, we have $`Z_D(\omega_V(m)F)=\kappa\,Z_D(F)`$ for all $`F`$. Applied to $`(t,g_0)`$ with $`\det t=d`$, the Levi law also gives

```math
Z_D\bigl(\omega_V(m_1)f\bigr)=\chi_{\mathbb A}(d)^{-1}\,\omega_{V_0}(g_0)\,Z_D(f)\qquad(f\in\mathcal S(V)).
```

**Step 3 (comparison).** Fix $`f\in\mathcal S(V)`$. Put $`A=m\,\mathsf n'\in G(E,s)`$ and $`F=\omega_V(A^{-1}m_1)f`$. The [Weil representation](../definitions/grh_space_omega.md) $`\omega_V`$ is a monoid homomorphism on the group $`G(E,s)`$, so $`\omega_V(xy)=\omega_V(x)\omega_V(y)`$ and $`\omega_V(1)=\mathrm{id}`$. Recall that $`Z_D`$ is complex-linear. Using $`\mathsf n\,m_1=\mathsf n\,A\,A^{-1}m_1=\mathsf n\,m\,\mathsf n'\,A^{-1}m_1`$ and Step 2 three times,

```math
Z_D\bigl(\omega_V(g)f\bigr)=Z_D\bigl(\omega_V(\mathsf n)\,\omega_V(m)\,\omega_V(\mathsf n')F\bigr)=\lambda(e)\,\kappa\,\lambda(e')\,Z_D(F).
```

On the other hand, $`m_1=A\,A^{-1}m_1`$, and $`A=\mathsf n'\,\mathsf n\,m`$ by Claim 3. Using Step 2 three times again,

```math
Z_D\bigl(\omega_V(m_1)f\bigr)=Z_D\bigl(\omega_V(\mathsf n')\,\omega_V(\mathsf n)\,\omega_V(m)F\bigr)=\lambda(e')\,\lambda(e)\,\kappa\,Z_D(F).
```

Complex numbers commute, so the two right sides are equal, and $`Z_D(\omega_V(g)f)=Z_D(\omega_V(m_1)f)`$. With the last display of Step 2,

```math
Z_D\bigl(\omega_V(g)f\bigr)=\chi_{\mathbb A}(d)^{-1}\,\omega_{V_0}(g_0)\,Z_D(f).
```

$`\blacksquare`$

## Formalization

```lean
lemma zeroTerm_omega (hi : D.iCoord * (g.mat * D.iAdelic) = g₀.mat) {a} (hk : D.ActsOnFrame g a) d
  (h : a.det = d.1) f : D.zeroTerm (V.ω g f) = (chiAdelic d)⁻¹ • V₀.ω g₀ (D.zeroTerm f) :=
```
