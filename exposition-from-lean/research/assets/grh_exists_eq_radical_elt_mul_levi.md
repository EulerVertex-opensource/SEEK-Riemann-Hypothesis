---
type: lemma
title: "An element stabilising the isotropic frame is a radical element times a Levi element"
status: draft
source:
  kind: note
depends_on: [grh_mat_preserves_std_form, grh_map_j]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_k_adelic, grh_i_adelic, grh_splitting_levi, grh_g_of_mat, grh_to_adele_2, grh_std_form_2, grh_g_mat, grh_to_unitary, grh_a]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.exists_eq_radicalElt_mul_levi"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "240-249"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) with distinguished element $`\jmath`$. Let $`n,n_0,p`$ be finite index sets with signs $`s,s_0`$, let $`V,V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of these signs, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md). Write $`\tilde k`$ for its [adelic isotropic frame](../definitions/grh_k_adelic.md), $`\tilde\iota`$ for its [adelic embedding](../definitions/grh_i_adelic.md), $`\tilde\ell=x_V^{-1}\iota(l)`$, and $`C_i=J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}`$, $`C_l=\tilde k^*J_{s,\mathbb A}`$ for the coordinate matrices of the [Levi homomorphism](../definitions/grh_splitting_levi.md) $`m_D`$; $`J_{s,\mathbb A}`$, $`J_{s_0,\mathbb A}`$ are the [standard forms](../definitions/grh_std_form_2.md) and $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md). For $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ let $`\mathsf n_D(c,e)\in G(E,s)`$ be the [element with matrix](../definitions/grh_g_of_mat.md)

```math
1-\tilde\iota\,c\,C_l+\tilde k\,c^*J_{s_0,\mathbb A}\,C_i-\tilde k\,\iota(\tfrac12)\Bigl(\iota(\jmath^{-1})(e+e^*)+c^*J_{s_0,\mathbb A}\,c\Bigr)C_l .
```

Let $`g\in G(E,s)`$ and $`a\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ with $`\mathrm{mat}(g)\tilde k=\tilde k\,a`$. Then there are $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$, $`e\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$, $`t\in\mathrm{GL}_p(\mathbb A_E)`$ and $`g_0\in G(E,s_0)`$ with

```math
g=\mathsf n_D(c,e)\,m_D(t,g_0),\qquad t=a,\qquad \mathrm{mat}(g_0)=C_i\mathrm{mat}(g)\,\tilde\iota .
```

## Proof

**Notation.** Write $`J=J_{s,\mathbb A}`$ and $`J_0=J_{s_0,\mathbb A}`$, and use $`B^*`$ for the conjugate transpose of a matrix over $`\mathbb A_E`$ (resp. over $`E`$, for CM conjugation). Let $`x=x_V`$, $`x_0=x_{V_0}`$ and $`J_V,J_{V_0}`$ be the frames and Gram matrices of $`V,V_0`$, and let $`k,l,i`$ be the matrices of $`D`$. Then $`\tilde k=x^{-1}\iota(k)`$, $`\tilde\ell=x^{-1}\iota(l)`$ and $`\tilde\iota=x^{-1}\iota(i)x_0`$. Following the definition of the [Levi homomorphism](../definitions/grh_splitting_levi.md), the coordinate matrices are $`C_k=\tilde\ell^*J`$, $`C_i=J_0\tilde\iota^*J`$ and $`C_l=\tilde k^*J`$, and

```math
\mathrm{mat}(m_D(t,g_0))=\tilde k\,t\,C_k+\tilde\iota\,\mathrm{mat}(g_0)\,C_i+\tilde\ell\,(t^{-1})^*\,C_l .
```

Here and below $`\mathrm{mat}(h)`$ is the [adelic matrix](../definitions/grh_g_mat.md) of $`h\in G(E,s)`$, and $`t`$ also denotes the underlying matrix of $`t\in\mathrm{GL}_p(\mathbb A_E)`$. Through the [identification](../definitions/grh_to_unitary.md) $`G(E,s)\cong U(J)`$, the map $`\mathrm{mat}`$ is an injective group homomorphism into $`\mathrm{GL}_n(\mathbb A_E)`$. Put $`M=\mathrm{mat}(g)`$, so the hypothesis reads $`M\tilde k=\tilde ka`$. The [ring](../definitions/grh_a.md) $`\mathbb A_E`$ is commutative, so scalars from $`\mathbb A_E`$ commute with all matrix products.

**Claim 1 (involution and scalars).** (a) $`J^*=J`$, $`J^2=1`$, $`J_0^*=J_0`$ and $`J_0^2=1`$. (b) For $`z\in E`$, $`\overline{\iota(z)}=\iota(\bar z)`$. Hence $`\iota(B)^*=\iota(B^*)`$ for every matrix $`B`$ over $`E`$. (c) $`\overline{\iota(\jmath)}=-\iota(\jmath)`$, $`\iota(\jmath)\iota(\jmath^{-1})=1`$ and $`2\,\iota(\tfrac12)=1`$.

*Proof.* (a) $`J`$ and $`J_0`$ are diagonal. Their diagonal entries have components $`\pm1`$ at the infinite places and $`1`$ at the finite part, and these entries are fixed by the involution and square to $`1`$.

(b) At the finite part, the involution of $`\mathbb A_{E,f}`$ is the one induced by the CM conjugation $`c`$ of $`E`$, so it agrees with $`c`$ on the image of $`E`$. At an infinite place $`w`$, let $`E^+`$ be the maximal real subfield, so every complex embedding maps $`E^+`$ into $`\mathbb R`$. Since $`[E:E^+]=2`$ and the characteristic is $`0`$, we have $`E=E^+(\eta)`$ with $`\eta^2=\delta\in E^+`$, and $`c`$ is the non-trivial automorphism of $`E/E^+`$, so $`c(\eta)=-\eta`$. Now $`\Phi_w(\delta)\in\mathbb R`$. If $`\Phi_w(\delta)\ge0`$, then $`\Phi_w(\eta)\in\mathbb R`$ and $`\Phi_w(E)=\Phi_w(E^+)(\Phi_w(\eta))\subset\mathbb R`$, which is impossible because $`E`$ is totally complex. Hence $`\Phi_w(\delta)<0`$ and $`\Phi_w(\eta)`$ is purely imaginary. For $`z=u+v\eta`$ with $`u,v\in E^+`$,

```math
\Phi_w(\bar z)=\Phi_w(u)-\Phi_w(v)\Phi_w(\eta)=\overline{\Phi_w(u)+\Phi_w(v)\Phi_w(\eta)}=\overline{\Phi_w(z)} .
```

Thus the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota`$ intertwines the two involutions. Applying this entrywise gives $`\iota(B)^*=\iota(B^*)`$.

(c) The [Weil datum](../definitions/grh_weil_data.md) gives $`\bar\jmath=-\jmath`$, so by (b) $`\overline{\iota(\jmath)}=\iota(-\jmath)=-\iota(\jmath)`$. The other two identities hold because $`\iota`$ is a ring homomorphism. $`\square`$

**Claim 2 (frame relations).** The following hold:

```math
\begin{aligned}
C_k\tilde k&=1, & C_k\tilde\iota&=0, & C_k\tilde\ell&=0,\\
C_i\tilde k&=0, & C_i\tilde\iota&=1, & C_i\tilde\ell&=0,\\
C_l\tilde k&=0, & C_l\tilde\iota&=0, & C_l\tilde\ell&=1,
\end{aligned}
```

together with $`\tilde\ell^*J=C_k`$, $`\tilde k^*J=C_l`$, $`\tilde\iota^*J=J_0C_i`$ and $`C_l^*=J\tilde k`$. Moreover $`\tilde\ell^*J\tilde k=1`$, $`\tilde\ell^*J\tilde\ell=0`$, $`\tilde\ell^*J\tilde\iota=0`$, $`\tilde\iota^*J\tilde k=0`$ and $`\tilde\iota^*J\tilde\iota=J_0`$.

*Proof.* By [the adelic form of the Gram matrix](grh_map_j.md), $`\iota(J_V)=(x^{-1})^*Jx^{-1}`$. Hence, by Claim 1(b), for matrices $`A,B`$ over $`E`$ with rows indexed by $`n`$,

```math
(x^{-1}\iota(A))^*\,J\,(x^{-1}\iota(B))=\iota(A)^*(x^{-1})^*Jx^{-1}\iota(B)=\iota(A^*J_VB).
```

The [splitting](../definitions/grh_splitting.md) relations $`k^*J_Vk=0`$, $`l^*J_Vl=0`$ and $`l^*J_Vk=1`$ therefore give $`\tilde k^*J\tilde k=0`$, $`\tilde\ell^*J\tilde\ell=0`$ and $`\tilde\ell^*J\tilde k=1`$. Since $`\tilde\iota=x^{-1}\iota(i)x_0`$, the same computation gives $`\tilde\iota^*J\tilde k=x_0^*\iota(i^*J_Vk)=0`$ and $`\tilde\iota^*J\tilde\ell=x_0^*\iota(i^*J_Vl)=0`$. It also gives $`\tilde\iota^*J\tilde\iota=x_0^*\iota(i^*J_Vi)x_0=x_0^*\iota(J_{V_0})x_0=J_0`$, by the Gram condition of the [space](../definitions/grh_space_2.md) $`V_0`$. Taking conjugate transposes and using $`J^*=J`$ gives $`\tilde k^*J\tilde\ell=1`$, $`\tilde k^*J\tilde\iota=0`$ and $`\tilde\ell^*J\tilde\iota=0`$.

The nine products follow. $`C_k\tilde k=\tilde\ell^*J\tilde k=1`$, $`C_k\tilde\iota=\tilde\ell^*J\tilde\iota=0`$ and $`C_k\tilde\ell=\tilde\ell^*J\tilde\ell=0`$. Next, $`C_l\tilde k=\tilde k^*J\tilde k=0`$, $`C_l\tilde\iota=\tilde k^*J\tilde\iota=0`$ and $`C_l\tilde\ell=\tilde k^*J\tilde\ell=1`$. Finally, $`C_i\tilde k=J_0\tilde\iota^*J\tilde k=0`$, $`C_i\tilde\ell=0`$ and $`C_i\tilde\iota=J_0J_0=1`$. The relations $`\tilde\ell^*J=C_k`$ and $`\tilde k^*J=C_l`$ are definitions. Also $`J_0C_i=J_0^2\tilde\iota^*J=\tilde\iota^*J`$, and $`C_l^*=J^*\tilde k=J\tilde k`$. $`\square`$

**Claim 3 (one-sided inverses).** Let $`R`$ be a commutative ring and let $`P,Q`$ be finite sets with $`|P|=|Q|`$. If $`F\in\mathrm{Mat}_{Q\times P}(R)`$ and $`H\in\mathrm{Mat}_{P\times Q}(R)`$ satisfy $`HF=1_P`$, then $`FH=1_Q`$. In particular, a square matrix with a left inverse is invertible, with that left inverse as its inverse.

*Proof.* Choose a bijection $`Q\to P`$ and use it to reindex, so that $`F,H`$ become square matrices $`F',H'`$ with $`H'F'=1`$. Then $`\det H'\det F'=1`$, so $`\det F'`$ is a unit and $`F'`$ has the inverse $`(\det F')^{-1}\mathrm{adj}F'`$. Hence $`H'=H'F'F'^{-1}=F'^{-1}`$, so $`F'H'=1`$. Undoing the reindexing gives $`FH=1_Q`$. $`\square`$

**Claim 4 (completeness).** $`\tilde kC_k+\tilde\iota C_i+\tilde\ell C_l=1_n`$.

*Proof.* Let $`P=p\sqcup p\sqcup n_0`$. Let $`F\in\mathrm{Mat}_{n\times P}(\mathbb A_E)`$ be the matrix with column blocks $`\tilde\ell,\tilde k,\tilde\iota`$, and let $`H\in\mathrm{Mat}_{P\times n}(\mathbb A_E)`$ be the matrix with row blocks $`C_l,C_k,C_i`$. The $`(3\times3)`$-block matrix $`HF`$ has the entries $`C_l\tilde\ell,C_l\tilde k,\dots,C_i\tilde\iota`$, so $`HF=1_P`$ by Claim 2. Since $`|n|=|n_0|+2|p|=|P|`$, Claim 3 gives $`FH=1_n`$, and $`FH=\tilde\ell C_l+\tilde kC_k+\tilde\iota C_i`$. $`\square`$

**Claim 5 ($`a`$ is invertible).** $`a`$ is invertible. Choose $`t\in\mathrm{GL}_p(\mathbb A_E)`$ with underlying matrix $`a`$, and write $`a^{-*}=(a^{-1})^*=(a^*)^{-1}`$.

*Proof.* By [unitarity of the adelic matrix](grh_mat_preserves_std_form.md), $`M^*JM=J`$. So $`N=JM^*J`$ satisfies $`NM=J(M^*JM)=J^2=1`$, and $`MN=1`$ by Claim 3. Put $`B=C_kN\tilde k`$. Then $`Ba=C_kN\tilde ka=C_kNM\tilde k=C_k\tilde k=1`$ by Claim 2. By Claim 3, $`a`$ is invertible. $`\square`$

**Claim 6.** $`C_lM=a^{-*}C_l`$.

*Proof.* Multiply $`M^*JM=J`$ on the right by $`\tilde ka^{-1}`$. Since $`M\tilde ka^{-1}=\tilde kaa^{-1}=\tilde k`$, this gives $`M^*J\tilde k=J\tilde ka^{-1}`$. Taking conjugate transposes and using $`J^*=J`$ gives $`\tilde k^*JM=a^{-*}\tilde k^*J`$, that is, $`C_lM=a^{-*}C_l`$. $`\square`$

**Claim 7 (expansion of $`M`$).** Put $`X=C_kM`$, $`Y=C_iM`$, $`U=Y\tilde\iota`$, $`W=Y\tilde\ell`$ and $`Z=X\tilde\ell`$. Then

```math
M=\tilde kX+\tilde\iota Y+\tilde\ell a^{-*}C_l, \qquad\text{(E1)}
```

```math
M=\tilde k\,a\,C_k+\tilde k\,(X\tilde\iota)\,C_i+\tilde k\,Z\,C_l+\tilde\iota\,U\,C_i+\tilde\iota\,W\,C_l+\tilde\ell\,a^{-*}\,C_l. \qquad\text{(E2)}
```

*Proof.* (E1) is $`M=1\cdot M`$ expanded with Claim 4, where Claim 6 gives the last term. By the hypothesis and Claim 2, $`X\tilde k=C_kM\tilde k=C_k\tilde ka=a`$ and $`Y\tilde k=C_i\tilde ka=0`$. Expanding $`X=X\cdot1`$ and $`Y=Y\cdot1`$ with Claim 4 gives $`X=aC_k+(X\tilde\iota)C_i+ZC_l`$ and $`Y=UC_i+WC_l`$. Substituting these into (E1) gives (E2). $`\square`$

**Claim 8 (unitarity identities).**

```math
\text{(i)}\ \ X\tilde\iota=-a\,W^*J_0U,\qquad \text{(ii)}\ \ U^*J_0U=J_0,\qquad \text{(iii)}\ \ a^{-1}Z+Z^*a^{-*}=-W^*J_0W .
```

*Proof.* Take conjugate transposes in (E1), using $`(a^{-*})^*=a^{-1}`$, and multiply by $`J`$. By the relations of Claim 2 for $`\tilde k^*J`$, $`\tilde\iota^*J`$, $`\tilde\ell^*J`$ and $`C_l^*`$, this gives

```math
M^*J=X^*C_l+Y^*J_0C_i+J\tilde k\,a^{-1}C_k .
```

By (E1) and Claim 2, $`M\tilde\iota=\tilde kX\tilde\iota+\tilde\iota U`$ (because $`C_l\tilde\iota=0`$) and $`M\tilde\ell=\tilde kZ+\tilde\iota W+\tilde\ell a^{-*}`$ (because $`C_l\tilde\ell=1`$). Multiply the formula for $`M^*J`$ by these and use the nine products of Claim 2. Then $`M^*JM=J`$ yields

```math
J\tilde\iota=Y^*J_0U+J\tilde k\,a^{-1}X\tilde\iota,\qquad J\tilde\ell=X^*a^{-*}+Y^*J_0W+J\tilde k\,a^{-1}Z .
```

In the first product only $`Y^*J_0C_i\tilde\iota U`$ and $`J\tilde ka^{-1}C_k\tilde kX\tilde\iota`$ survive. In the second only $`X^*C_l\tilde\ell a^{-*}`$, $`Y^*J_0C_i\tilde\iota W`$ and $`J\tilde ka^{-1}C_k\tilde kZ`$ survive.

Now use Claim 2 again: $`\tilde\ell^*J\tilde\iota=0`$, $`\tilde\ell^*J\tilde k=1`$, $`\tilde\iota^*J\tilde\iota=J_0`$, $`\tilde\iota^*J\tilde k=0`$ and $`\tilde\ell^*J\tilde\ell=0`$. Also $`\tilde\ell^*Y^*=W^*`$, $`\tilde\iota^*Y^*=U^*`$ and $`\tilde\ell^*X^*=Z^*`$. Multiplying the first identity on the left by $`\tilde\ell^*`$ gives $`0=W^*J_0U+a^{-1}X\tilde\iota`$, which is (i). Multiplying it on the left by $`\tilde\iota^*`$ gives $`J_0=U^*J_0U`$, which is (ii). Multiplying the second identity on the left by $`\tilde\ell^*`$ gives $`0=Z^*a^{-*}+W^*J_0W+a^{-1}Z`$, which is (iii). $`\square`$

**Claim 9 (well-definedness of $`\mathsf n_D(c,e)`$).** For arbitrary $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$, put $`\mathcal Q=\iota(\tfrac12)\bigl(\iota(\jmath^{-1})(e+e^*)+c^*J_0c\bigr)`$ and

```math
R=1-\tilde\iota\,c\,C_l+\tilde k\,c^*J_0\,C_i-\tilde k\,\mathcal Q\,C_l .
```

Then $`R^*JR=J`$, so the [group-matrix constructor](../definitions/grh_g_of_mat.md) defines $`\mathsf n_D(c,e)\in G(E,s)`$ with $`\mathrm{mat}(\mathsf n_D(c,e))=R`$.

*Proof.* Applying conjugation on $`\mathbb A_E`$ to the identities $`2\,\iota(\tfrac12)=1`$ and $`\iota(\jmath)\iota(\jmath^{-1})=1`$ of Claim 1(c) gives $`2\,\overline{\iota(\tfrac12)}=1`$ and $`-\iota(\jmath)\overline{\iota(\jmath^{-1})}=1`$ (using $`\overline{\iota(\jmath)}=-\iota(\jmath)`$); multiplying by $`\iota(\tfrac12)`$ and $`-\iota(\jmath^{-1})`$ respectively yields $`\overline{\iota(\tfrac12)}=\iota(\tfrac12)`$ and $`\overline{\iota(\jmath^{-1})}=-\iota(\jmath^{-1})`$. Since $`(e+e^*)^*=e+e^*`$ and $`(c^*J_0c)^*=c^*J_0^*c=c^*J_0c`$ by Claim 1(a), taking conjugate transposes gives

```math
\mathcal Q^*=\iota(\tfrac12)\bigl(-\iota(\jmath^{-1})(e+e^*)+c^*J_0c\bigr) ,
```

and hence $`\mathcal Q+\mathcal Q^*=2\,\iota(\tfrac12)\,c^*J_0c=c^*J_0c`$ by Claim 1(c).

Next, $`C_i^*=(J_0\tilde\iota^*J)^*=J\tilde\iota J_0`$ by Claim 1(a). Using also $`(c^*J_0)^*=J_0c`$, $`C_l^*=J\tilde k`$, $`\tilde k^*J=C_l`$, $`\tilde\iota^*J=J_0C_i`$ (Claim 2) and $`J_0^2=1`$ (Claim 1(a)), we obtain

```math
\begin{aligned}
R^*J &= J - C_l^*\,c^*\,\tilde\iota^*J + C_i^*\,J_0\,c\,\tilde k^*J - C_l^*\,\mathcal Q^*\,\tilde k^*J \\
&= J\bigl(1 - \tilde k\,c^*J_0\,C_i + \tilde\iota\,c\,C_l - \tilde k\,\mathcal Q^*\,C_l\bigr) .
\end{aligned}
```

By Claim 2, $`C_l\tilde\iota=C_l\tilde k=0`$, $`C_i\tilde\iota=1`$ and $`C_i\tilde k=0`$, so $`C_lR=C_l`$ and $`C_iR=C_i-c\,C_l`$. Multiplying the displayed expression for $`R^*J`$ on the right by $`R`$ therefore gives

```math
\begin{aligned}
R^*JR &= J\Bigl(R - \tilde k\,c^*J_0\,(C_i-c\,C_l) + \tilde\iota\,c\,C_l - \tilde k\,\mathcal Q^*\,C_l\Bigr) \\
&= J\Bigl(1 + \tilde k\bigl(c^*J_0c-\mathcal Q-\mathcal Q^*\bigr)C_l\Bigr) = J ,
\end{aligned}
```

since $`\mathcal Q+\mathcal Q^*=c^*J_0c`$. Hence the [group-matrix constructor](../definitions/grh_g_of_mat.md) defines $`\mathsf n_D(c,e)\in G(E,s)`$ with $`\mathrm{mat}(\mathsf n_D(c,e))=R`$. $`\square`$

**Conclusion.** By Claim 8(ii), $`U`$ satisfies $`U^*J_0U=J_0`$. So there is an [element](../definitions/grh_g_of_mat.md) $`g_0\in G(E,s_0)`$ with matrix $`\mathrm{mat}(g_0)=U=C_iM\tilde\iota`$. Put

```math
c=-W a^*,\qquad e=-\iota(\jmath)\,Z\,a^*,
```

and take $`t`$ from Claim 5, so $`t=a`$ as matrices. We show $`g=\mathsf n_D(c,e)\,m_D(t,g_0)`$.

Let $`L=\mathrm{mat}(m_D(t,g_0))=\tilde kaC_k+\tilde\iota UC_i+\tilde\ell a^{-*}C_l`$. By Claim 2, $`C_lL=a^{-*}C_l`$ and $`C_iL=UC_i`$. Write $`\mathcal Q=\iota(\tfrac12)\bigl(\iota(\jmath^{-1})(e+e^*)+c^*J_0c\bigr)`$. Then by Claim 9,

```math
\mathrm{mat}(\mathsf n_D(c,e))\,L=L-\tilde\iota\,c\,a^{-*}C_l+\tilde k\,c^*J_0U\,C_i-\tilde k\,\mathcal Q\,a^{-*}C_l .
```

We evaluate the three correction terms.

- $`-c\,a^{-*}=Wa^*a^{-*}=W`$.
- $`c^*=-aW^*`$, so $`c^*J_0U=-aW^*J_0U=X\tilde\iota`$ by Claim 8(i).
- By Claim 1(c), $`e^*=-aZ^*\,\overline{\iota(\jmath)}=\iota(\jmath)\,aZ^*`$. Hence $`e+e^*=\iota(\jmath)(aZ^*-Za^*)`$ and $`\iota(\jmath^{-1})(e+e^*)=aZ^*-Za^*`$. By Claim 8(iii),

  $`\displaystyle c^*J_0c=a\,W^*J_0W\,a^*=-a\bigl(a^{-1}Z+Z^*a^{-*}\bigr)a^*=-Za^*-aZ^* .`$

  Hence $`\mathcal Q=\iota(\tfrac12)(-2Za^*)=-Za^*`$, and $`-\mathcal Q\,a^{-*}=Z`$.

Therefore

```math
\mathrm{mat}(\mathsf n_D(c,e))\,L=\tilde kaC_k+\tilde\iota UC_i+\tilde\ell a^{-*}C_l+\tilde\iota WC_l+\tilde k(X\tilde\iota)C_i+\tilde kZC_l=M
```

by (E2). Since $`\mathrm{mat}`$ is an injective homomorphism, $`g=\mathsf n_D(c,e)\,m_D(t,g_0)`$. We also have $`t=a`$ and $`\mathrm{mat}(g_0)=C_i\mathrm{mat}(g)\tilde\iota`$, which proves the lemma. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L240-L249)

```lean
lemma exists_eq_radicalElt_mul_levi (hk : D.ActsOnFrame g a) : ∃ c b t g₀,
    g = D.radicalElt c b * D.levi (t, g₀) ∧ t.1 = a ∧ g₀.mat = D.iCoord * (g.mat * D.iAdelic) := by
```
