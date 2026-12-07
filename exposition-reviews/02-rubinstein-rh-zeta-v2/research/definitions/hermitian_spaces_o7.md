---
type: definition
title: "Definition (O7: Hermitian spaces)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Definition O7, p. 173"
depends_on: [cm_field_e, cm_type_places_cells]
tags: [part-iii, objects]
---

# Definition (O7: Hermitian spaces)

Transcribed from the source:

Write $\bar y=c(y)$ for $y\in E$. A *Hermitian space* of rank $r_1$ over $E$ is an $E$-vector space $\mathsf X$ of dimension $r_1$ with a map $h:\mathsf X\times\mathsf X\to E$ that is $E$-linear in the second variable, satisfies $h(y,y')=\overline{h(y',y)}$, and is *nondegenerate*: if $h(y,y')=0$ for all $y'$, then $y=0$. In a basis $e_1,\dots,e_{r_1}$ it is given by its *Gram matrix* $J=(h(e_i,e_j))$, with $\overline J^{\,t}=J$ and $\det J\ne0$. For $\tau\in\Phi$ the matrix $\tau(J)$ is a complex Hermitian matrix (Lemma O2(c)). It has $r^+_\tau$ positive and $r^-_\tau$ negative eigenvalues, $r^+_\tau+r^-_\tau=r_1$; the pair $(r^+_\tau,r^-_\tau)$ is the *signature at $\tau$*, and it does not depend on the basis. The space is *positive definite* if $r^-_\tau=0$ for all $\tau\in\Phi$, *definite* if at each $\tau$ one of $r^+_\tau,r^-_\tau$ is $0$, and *indefinite at $\tau$* if $r^+_\tau r^-_\tau\ne0$. We write $\mathsf X_\tau$ for the complex vector space $\mathbb C^{r_1}$ with the Hermitian form $h_\tau$ of Gram matrix $\tau(J)$; a vector $y=\sum_iy_ie_i$ of $\mathsf X$ gives the vector $y_\tau=(\tau(y_i))_i$ of $\mathsf X_\tau$, and an $E$-linear map $\lambda$ gives a complex linear map $\lambda_\tau$, by applying $\tau$ to its matrix. The *unitary group* is
$$
U(\mathsf X)=\{\gamma:\mathsf X\to\mathsf X\ \text{$E$-linear and bijective}:\ h(\gamma y,\gamma y')=h(y,y')\ \text{for all }y,y'\}. \tag{III.283}
$$
 It is the group of Part II, §6.1 (there $\overline g^{\,t}Jg=J$).

*Examples.* (1) $\mathsf X=E^2$ with $J=\mathrm{diag}(1,\sqrt{qd})$. Since $\tau_{\rm b}(\sqrt{qd})=-(i\sqrt q)(i\sqrt d)>0$, a place $\tau$ with the cell $(v,s)$ has $\tau(\sqrt{qd})=(-1)^v\sqrt{qd}$. So the signature is $(2,0)$ at the places of row $0$ and $(1,1)$ at those of row $1$. (2) A *hyperbolic plane* is a Hermitian space with a basis $e,e'$ such that $h(e,e)=h(e',e')=0$ and $h(e,e')=1$. Its Gram matrix has the eigenvalues $\pm1$: the signature is $(1,1)$ at every place.
