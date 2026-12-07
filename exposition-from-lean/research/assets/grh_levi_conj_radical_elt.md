---
type: lemma
title: "Conjugating a radical element by a Levi element"
status: draft
source:
  kind: note
depends_on: [grh_mat_preserves_std_form]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_k_adelic, grh_i_adelic, grh_splitting_levi, grh_g_of_mat, grh_to_adele_2, grh_std_form_2, grh_place_embedding, grh_a, grh_g_mat, grh_to_unitary]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.levi_conj_radicalElt"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "227-228"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) with distinguished element $`\jmath`$. Let $`n,n_0,p`$ be finite index sets with signs $`s,s_0`$, let $`V,V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of these signs, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) with [adelic isotropic frame](../definitions/grh_k_adelic.md) $`\tilde k`$, [adelic embedding](../definitions/grh_i_adelic.md) $`\tilde\iota`$, coordinate matrices $`C_i=J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}`$, $`C_l=\tilde k^*J_{s,\mathbb A}`$ ([standard forms](../definitions/grh_std_form_2.md)) and [Levi homomorphism](../definitions/grh_splitting_levi.md) $`m_D`$. For $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ let $`\mathsf n_D(c,e)\in G(E,s)`$ be the [element with matrix](../definitions/grh_g_of_mat.md)

```math
1-\tilde\iota\,c\,C_l+\tilde k\,c^*J_{s_0,\mathbb A}\,C_i-\tilde k\,\iota(\tfrac12)\Bigl(\iota(\jmath^{-1})(e+e^*)+c^*J_{s_0,\mathbb A}\,c\Bigr)C_l ,
```

with $`\iota`$ the [diagonal embedding](../definitions/grh_to_adele_2.md). Then for all $`a\in\mathrm{GL}_p(\mathbb A_E)`$, $`g\in G(E,s_0)`$, $`c`$ and $`e`$ as above,

```math
m_D(a,g)\,\mathsf n_D(c,e)=\mathsf n_D\bigl(\mathrm{mat}(g)\,c\,a^*,\ a\,e\,a^*\bigr)\,m_D(a,g).
```

## Proof

**Notation.** Write $`J=J_{s,\mathbb A}`$ and $`J_0=J_{s_0,\mathbb A}`$. Let $`V=(J_V,x)`$ and $`V_0=(J_{V_0},x_0)`$, so that $`x^*\iota(J_V)x=J`$ and $`x_0^*\iota(J_{V_0})x_0=J_0`$. Here $`\iota`$ is applied entrywise and $`*`$ is the conjugate transpose for the involution of $`\mathbb A_E`$ ([complex conjugation at each infinite place, and the involution induced by the CM conjugation](../definitions/grh_to_unitary.md) of $`E`$ on $`\mathbb A_{E,f}`$). Let $`k,l,i`$ be the matrices of $`D`$, so that

```math
k^*J_Vk=0,\quad l^*J_Vl=0,\quad l^*J_Vk=I_p,\quad i^*J_Vi=J_{V_0},\quad i^*J_Vk=0,\quad i^*J_Vl=0 .
```

As in the definition of the [Levi homomorphism](../definitions/grh_splitting_levi.md), put $`\tilde k=x^{-1}\iota(k)`$, $`\tilde\iota=x^{-1}\iota(i)x_0`$, $`\tilde\ell=x^{-1}\iota(l)`$, and $`C_k=\tilde\ell^*J`$, $`C_i=J_0\tilde\iota^*J`$, $`C_l=\tilde k^*J`$. Then $`\mathrm{mat}(m_D(a,g))=M`$ with

```math
M=\tilde k\,a\,C_k+\tilde\iota\,G\,C_i+\tilde\ell\,a^{-*}C_l,\qquad G=\mathrm{mat}(g),\quad a^{-*}=(a^{-1})^* .
```

Put $`\lambda=\iota(\tfrac12)`$ and $`\mu=\iota(\jmath^{-1})`$. These lie in the commutative ring $`\mathbb A_E`$, so multiplication by them commutes with every matrix product. For $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$ put

```math
h(c,e)=\lambda\bigl(\mu(e+e^*)+c^*J_0c\bigr)\in\mathrm{Mat}_{p\times p}(\mathbb A_E),\qquad N(c,e)=1-\tilde\iota\,c\,C_l+\tilde k\,c^*J_0\,C_i-\tilde k\,h(c,e)\,C_l ,
```

so that $`\mathsf n_D(c,e)`$ is defined from $`N(c,e)`$ by the [group-matrix constructor](../definitions/grh_g_of_mat.md) once the form-preservation condition $`N(c,e)^*J\,N(c,e)=J`$ is verified (Claim 7 below). Conjugate transposition satisfies $`(XY)^*=Y^*X^*`$, $`(X^*)^*=X`$ and $`(X+Y)^*=X^*+Y^*`$. It is additive and multiplicative on scalars in the twisted sense $`(\nu X)^*=\bar\nu X^*`$. For invertible $`a`$ we have $`a^*a^{-*}=(a^{-1}a)^*=1`$.

**Claim 1 ($`\iota`$ commutes with the involutions).** For $`t\in E`$, $`\iota(\bar t)=\overline{\iota(t)}`$. Hence $`\iota(B^*)=\iota(B)^*`$ for every matrix $`B`$ over $`E`$.

*Proof.* Recall the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota(t)=((\Phi_w(t))_w,t)`$. At the finite part, the involution of $`\mathbb A_{E,f}`$ is induced by the CM conjugation of $`E`$, so it restricts on the image of $`E`$ to $`t\mapsto\bar t`$. At an infinite place $`w`$, let $`\Phi=\Phi_w`$ be the [chosen embedding](../definitions/grh_place_embedding.md). Let $`E^+`$ be the maximal real subfield, which is totally real, and let $`\kappa`$ be the CM conjugation, the nontrivial automorphism of $`E/E^+`$ ([CM type](../definitions/grh_cm_type_2.md)). The map $`\Phi'(t)=\overline{\Phi(\kappa(t))}`$ is a ring embedding $`E\to\mathbb C`$. It agrees with $`\Phi`$ on $`E^+`$, because $`\Phi(E^+)\subset\mathbb R`$ and $`\kappa`$ fixes $`E^+`$. The embeddings extending $`\Phi|_{E^+}`$ are exactly $`\Phi`$ and $`\Phi\circ \kappa`$. If $`\Phi'=\Phi\circ \kappa`$, then $`\overline{\Phi(u)}=\Phi(u)`$ for all $`u=\kappa(t)\in E`$, so $`\Phi(E)\subset\mathbb R`$, contradicting that $`E`$ is totally complex. Hence $`\Phi'=\Phi`$, i.e. $`\Phi(\kappa(t))=\overline{\Phi(t)}`$. Both components agree, which gives the first assertion. The matrix assertion follows entrywise. $`\square`$

**Claim 2 (standard forms).** $`J^*=J`$ and $`J^2=1`$, and likewise $`J_0^*=J_0`$ and $`J_0^2=1`$.

*Proof.* By definition $`J`$ is [diagonal](../definitions/grh_std_form_2.md), with $`i`$-th entry equal to $`s_i\in\{\pm1\}`$ at every infinite place and $`1`$ at the finite part. These entries are fixed by the involution of $`\mathbb A_E`$ [↗](../definitions/grh_a.md), which is a ring involution and so fixes the image of $`\mathbb Z`$. They also square to $`1`$. $`\square`$

**Claim 3 (pulled-back Gram matrix).** Put $`P=\iota(J_V)`$. Then $`P=(x^{-1})^*J\,x^{-1}`$, and $`P^*=P`$.

*Proof.* Multiply $`x^*Px=J`$ on the left by $`(x^*)^{-1}=(x^{-1})^*`$ and on the right by $`x^{-1}`$. Then $`P^*=(x^{-1})^*J^*x^{-1}=P`$ by Claim 2. $`\square`$

**Claim 4 (duality of coordinates and frames).**

```math
C_k\tilde k=1,\quad C_k\tilde\iota=0,\quad C_l\tilde k=0,\quad C_l\tilde\iota=0,\quad C_l\tilde\ell=1,\quad C_i\tilde k=0,\quad C_i\tilde\ell=0,\quad C_i\tilde\iota=1 .
```

*Proof.* For matrices $`u,v`$ over $`E`$ with $`n`$ rows, Claims 1 and 3 give

```math
(x^{-1}\iota(u))^*J\,(x^{-1}\iota(v))=\iota(u)^*(x^{-1})^*Jx^{-1}\iota(v)=\iota(u)^*P\,\iota(v)=\iota(u^*J_Vv).\qquad(\dagger)
```

Since $`P^*=P`$, we also have $`\iota(u)^*P\iota(v)=(\iota(v)^*P\iota(u))^*=\iota(v^*J_Vu)^*`$. Now:
- $`C_k\tilde k=\iota(l^*J_Vk)=\iota(I_p)=1`$.
- $`C_k\tilde\iota=\iota(l)^*P\iota(i)\,x_0=\iota(i^*J_Vl)^*x_0=0`$.
- $`C_l\tilde k=\iota(k^*J_Vk)=0`$.
- $`C_l\tilde\iota=\iota(k)^*P\iota(i)\,x_0=\iota(i^*J_Vk)^*x_0=0`$.
- $`C_l\tilde\ell=\iota(k)^*P\iota(l)=\iota(l^*J_Vk)^*=1`$.

For $`C_i`$ note $`\tilde\iota^*J=x_0^*\iota(i)^*(x^{-1})^*J`$, so by $`(\dagger)`$:
- $`C_i\tilde k=J_0x_0^*\iota(i^*J_Vk)=0`$.
- $`C_i\tilde\ell=J_0x_0^*\iota(i^*J_Vl)=0`$.
- $`C_i\tilde\iota=J_0x_0^*\iota(i^*J_Vi)x_0=J_0\,x_0^*\iota(J_{V_0})x_0=J_0J_0=1`$, by the frame identity of $`V_0`$ and Claim 2. $`\square`$

**Claim 5 (matrices determine elements).** On $`G(E,s)`$ the [matrix map](../definitions/grh_g_mat.md) $`g\mapsto\mathrm{mat}(g)`$ is injective and multiplicative. For an admissible $`m`$, $`\mathrm{mat}`$ of the element with matrix $`m`$ is $`m`$.

*Proof.* By definition, $`\mathrm{mat}`$ is the composite of the [group isomorphism](../definitions/grh_to_unitary.md) $`G(E,s)\xrightarrow{\sim}U(J)`$, the inclusion $`U(J)\subseteq\mathrm{GL}_n(\mathbb A_E)`$, and the map sending a unit to its underlying matrix. Each of these is injective and multiplicative. By the [definition of the element with matrix](../definitions/grh_g_of_mat.md) $`m`$, that element is the preimage under the isomorphism of the element of $`U(J)`$ whose underlying matrix is $`m`$. So its image under $`\mathrm{mat}`$ is $`m`$. $`\square`$

**Claim 6 (action of the Levi matrix).** $`M\tilde k=\tilde k\,a`$, $`M\tilde\iota=\tilde\iota\,G`$, $`C_lM=a^{-*}C_l`$ and $`C_iM=G\,C_i`$.

*Proof.* By Claim 4, $`M\tilde k=\tilde ka(C_k\tilde k)+\tilde\iota G(C_i\tilde k)+\tilde\ell a^{-*}(C_l\tilde k)=\tilde ka`$. Similarly, $`M\tilde\iota=\tilde ka(C_k\tilde\iota)+\tilde\iota G(C_i\tilde\iota)+\tilde\ell a^{-*}(C_l\tilde\iota)=\tilde\iota G`$. Next, $`C_lM=(C_l\tilde k)aC_k+(C_l\tilde\iota)GC_i+(C_l\tilde\ell)a^{-*}C_l=a^{-*}C_l`$. Finally, $`C_iM=(C_i\tilde k)aC_k+(C_i\tilde\iota)GC_i+(C_i\tilde\ell)a^{-*}C_l=GC_i`$. $`\square`$

**Claim 7 (admissibility of the radical matrix).** For all $`c\in\mathrm{Mat}_{n_0\times p}(\mathbb A_E)`$ and $`e\in\mathrm{Mat}_{p\times p}(\mathbb A_E)`$, we have $`N(c,e)^*J\,N(c,e)=J`$. Consequently, $`N(c,e)`$ satisfies the form-preservation premise of the [group-matrix constructor](../definitions/grh_g_of_mat.md) and $`\mathrm{mat}(\mathsf n_D(c,e))=N(c,e)`$.

*Proof.* First check the scalar identities for $`\lambda=\iota(\tfrac12)`$ and $`\mu=\iota(\jmath^{-1})`$. Since $`E`$ has characteristic $`0`$, $`\tfrac12+\tfrac12=1`$ in $`E`$; because $`\iota`$ is a ring homomorphism, $`\lambda+\lambda=\iota(1)=1`$. CM conjugation is a field involution of $`E`$, so it fixes $`\tfrac12\in\mathbb Q`$, and hence $`\bar\lambda=\iota(\overline{\tfrac12})=\lambda`$ by Claim 1. By the definition of a [Weil datum](../definitions/grh_weil_data.md), $`\bar\jmath=-\jmath`$ with $`\jmath\ne0`$, so $`\overline{\jmath^{-1}}=(\bar\jmath)^{-1}=-\jmath^{-1}`$, and Claim 1 gives $`\bar\mu=\iota(\overline{\jmath^{-1}})=-\mu`$.

Write $`h=h(c,e)=\lambda\bigl(\mu(e+e^*)+c^*J_0c\bigr)`$ and $`N=N(c,e)`$. Since $`(e+e^*)^*=e+e^*`$ and $`(c^*J_0c)^*=c^*J_0^*c=c^*J_0c`$ (by Claim 2), taking conjugate transposes yields

```math
h^*=\bar\lambda\bigl(\bar\mu(e+e^*)^*+(c^*J_0c)^*\bigr)=\lambda\bigl(-\mu(e+e^*)+c^*J_0c\bigr),
```

and therefore

```math
h+h^*=(\lambda+\lambda)\,c^*J_0c=c^*J_0c.
```

Next, from $`C_l=\tilde k^*J`$, $`C_i=J_0\tilde\iota^*J`$ and Claim 2 ($`J^*=J`$, $`J_0^*=J_0`$, $`J_0^2=1`$), we have the adjoint relations

```math
C_l^*=J\tilde k,\qquad C_i^*=J\tilde\iota J_0,\qquad C_i^*J_0=J\tilde\iota,\qquad \tilde k^*J=C_l,\qquad \tilde\iota^*J=J_0C_i.
```

Taking the conjugate transpose of $`N=1-\tilde\iota\,c\,C_l+\tilde k\,c^*J_0C_i-\tilde k\,h\,C_l`$ and multiplying on the right by $`J`$ gives

```math
N^*J=\bigl(1-C_l^*c^*\tilde\iota^*+C_i^*J_0c\,\tilde k^*-C_l^*h^*\tilde k^*\bigr)J=J-C_l^*c^*J_0C_i+C_i^*J_0c\,C_l-C_l^*h^*C_l.
```

On the other hand, right multiplication by $`N`$ gives

```math
JN=J-C_i^*J_0c\,C_l+C_l^*c^*J_0C_i-C_l^*h\,C_l,
```

using $`J\tilde\iota=C_i^*J_0`$ and $`J\tilde k=C_l^*`$, while Claim 4 ($`C_i\tilde\iota=1`$, $`C_i\tilde k=0`$, $`C_l\tilde\iota=0`$, $`C_l\tilde k=0`$) gives

```math
C_iN=C_i-c\,C_l,\qquad C_lN=C_l.
```

Combining these identities yields

```math
\begin{aligned}
N^*JN &= JN-C_l^*c^*J_0(C_iN)+C_i^*J_0c\,(C_lN)-C_l^*h^*(C_lN)\\
      &= \bigl(J-C_i^*J_0c\,C_l+C_l^*c^*J_0C_i-C_l^*h\,C_l\bigr)-C_l^*c^*J_0(C_i-c\,C_l)+C_i^*J_0c\,C_l-C_l^*h^*C_l\\
      &= J+C_l^*\bigl(c^*J_0c-h-h^*\bigr)C_l\\
      &= J,
\end{aligned}
```

since $`h+h^*=c^*J_0c`$. Hence $`N(c,e)`$ is admissible, and Claim 5 yields $`\mathrm{mat}(\mathsf n_D(c,e))=N(c,e)`$. $`\square`$

**Comparison of matrices.** Fix $`a,g,c,e`$ and put $`c'=Gca^*`$ and $`e'=aea^*`$.

*Left side.* By Claim 6 (and since $`\lambda,\mu`$ are central),

```math
M\,N(c,e)=M-\tilde\iota\,G\,c\,C_l+\tilde k\,a\,c^*J_0\,C_i-\tilde k\,a\,h(c,e)\,C_l .
```

*Right side.* By Claim 6,

```math
N(c',e')\,M=M-\tilde\iota\,c'\,a^{-*}C_l+\tilde k\,c'^*J_0\,G\,C_i-\tilde k\,h(c',e')\,a^{-*}C_l .
```

We now simplify the three correction terms.
- $`c'a^{-*}=Gc\,a^*a^{-*}=Gc`$.
- $`c'^*=(Gca^*)^*=a\,c^*G^*`$. By [the preservation of the standard form](grh_mat_preserves_std_form.md), applied to $`g\in G(E,s_0)`$, $`G^*J_0G=J_0`$. Hence $`c'^*J_0G=a\,c^*(G^*J_0G)=a\,c^*J_0`$.
- $`e'+e'^*=aea^*+ae^*a^*=a(e+e^*)a^*`$ and $`c'^*J_0c'=ac^*G^*J_0Gca^*=a\,c^*J_0c\,a^*`$. So $`h(c',e')=\lambda\bigl(\mu\,a(e+e^*)a^*+a\,c^*J_0c\,a^*\bigr)=a\,h(c,e)\,a^*`$, and therefore $`h(c',e')a^{-*}=a\,h(c,e)`$.

Substituting gives

```math
N(c',e')\,M=M-\tilde\iota\,G\,c\,C_l+\tilde k\,a\,c^*J_0\,C_i-\tilde k\,a\,h(c,e)\,C_l=M\,N(c,e).
```

**Conclusion.** By Claim 7 applied to $`(c,e)`$ and $`(c',e')`$, both $`N(c,e)`$ and $`N(c',e')`$ preserve $`J`$ and satisfy $`\mathrm{mat}\bigl(\mathsf n_D(c,e)\bigr)=N(c,e)`$ and $`\mathrm{mat}\bigl(\mathsf n_D(c',e')\bigr)=N(c',e')`$. Together with $`\mathrm{mat}\bigl(m_D(a,g)\bigr)=M`$ and the multiplicativity of $`\mathrm{mat}`$ (Claim 5), this gives $`\mathrm{mat}\bigl(m_D(a,g)\,\mathsf n_D(c,e)\bigr)=M\,N(c,e)`$ and $`\mathrm{mat}\bigl(\mathsf n_D(c',e')\,m_D(a,g)\bigr)=N(c',e')\,M`$. These matrices are equal, and $`\mathrm{mat}`$ is injective, so

```math
m_D(a,g)\,\mathsf n_D(c,e)=\mathsf n_D\bigl(\mathrm{mat}(g)\,c\,a^*,\ a\,e\,a^*\bigr)\,m_D(a,g). \qquad\blacksquare
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L227-L228)

```lean
lemma levi_conj_radicalElt a g : D.levi (a, g) * D.radicalElt c b = D.radicalElt (g.mat * c * a.1ᴴ)
  (a.1 * b * a.1ᴴ) * D.levi (a, g) := ext_mat (by simp [mat, ofMat, ← U.form_mul_inv_eq]; abel)
```
