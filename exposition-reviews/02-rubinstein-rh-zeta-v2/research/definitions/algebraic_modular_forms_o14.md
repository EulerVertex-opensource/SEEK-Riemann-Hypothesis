---
type: definition
title: "Definition (O14: algebraic modular forms)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Definition O14, p. 179"
depends_on: [lattice_classes_genus_automorphisms, cm_type_places_cells]
tags: [part-iii, objects]
---

# Definition (O14: algebraic modular forms)

Transcribed from the source:

Let $\mathsf X$ be a positive definite Hermitian space of rank $r_1$, and $\mathcal G$ a set of lattices in $\mathsf X$ that is a union of finitely many classes (for instance a class, a genus, or a genus with a level structure). For $\tau\in\Phi$ let $U(\mathsf X_\tau)$ be the group of the complex linear maps of $\mathsf X_\tau$ that preserve $h_\tau$; in an orthonormal basis it is the group $U(r_1)$ of the unitary $r_1\times r_1$ matrices. Put $U_\infty=\prod_{\tau\in\Phi}U(\mathsf X_\tau)$, a product of $f$ such groups; an element $\gamma$ of $U(\mathsf X)$ gives the element $(\gamma_\tau)_\tau$ of $U_\infty$. A *unitary representation* of $U_\infty$ is a finite-dimensional complex vector space $W_\rho$ with an inner product, together with a continuous homomorphism $\rho$ of $U_\infty$ into the group of the linear maps of $W_\rho$ that preserve the inner product. It is *irreducible* if $W_\rho\ne0$ and no subspace other than $0$ and $W_\rho$ is mapped to itself by all $\rho(g)$. A *form of weight $\rho$ on $\mathcal G$* is a map $\phi:\mathcal G\to W_\rho$ with
$$
\phi(\gamma L)=\rho(\gamma)\,\phi(L)\qquad(\gamma\in U(\mathsf X),\ L\in\mathcal G). \tag{III.286}
$$
 The forms make a complex vector space $\mathcal F(\mathcal G,\rho)$. If $L_1,\dots,L_\kappa$ represent the classes in $\mathcal G$, then $\phi\mapsto(\phi(L_i))_i$ is an isomorphism of $\mathcal F(\mathcal G,\rho)$ onto $\bigoplus_iW_\rho^{\Gamma_{L_i}}$, the vectors fixed by the finite groups $\Gamma_{L_i}$. It carries the inner product
 $$
 \langle\phi,\phi'\rangle=\sum_{i=1}^\kappa\frac1{|\Gamma_{L_i}|}\,\big\langle\phi(L_i),\phi'(L_i)\big\rangle_{W_\rho} . \tag{III.287}
 $$
  It does not depend on the representatives: $\Gamma_{\gamma L}=\gamma\Gamma_L\gamma^{-1}$ has the order of $\Gamma_L$, and $\rho(\gamma)$ preserves the inner product of $W_\rho$. For $W_\rho=\mathbb C$ with trivial $\rho$ a form is a function on the finite set of classes, as in Part II, §6.1.

*Examples.* (1) The group $U(1)$ is the circle $|g|=1$. For an integer $\lambda_1$, $\rho(g)=g^{\lambda_1}$ on $\mathbb C$ is an irreducible unitary representation. (2) For integers $a\ge0$ and $a'$, the group $U(2)$ acts on the homogeneous polynomials $P$ of degree $a$ in two variables by $(\rho(g)P)(X)=\det(g)^{a'}P(Xg)$, $X=(X_1,X_2)$; this representation is irreducible of dimension $a+1$. (3) Take $\mathbb Q(i)$ in place of $E$, one embedding, $\mathsf X=\mathbb Q(i)$ with $h=\bar yy'$, and $\mathcal G$ the class of $L=\mathbb Z[i]$. Then $\Gamma_L=\{\pm1,\pm i\}$. For $\rho(g)=g^{\lambda_1}$ a form is a number $\phi(L)$ with $i^{\lambda_1}\phi(L)=\phi(L)$: the space of forms has dimension $1$ if $4\mid\lambda_1$ and $0$ otherwise, and $\langle\phi,\phi\rangle=\frac14|\phi(L)|^2$.
