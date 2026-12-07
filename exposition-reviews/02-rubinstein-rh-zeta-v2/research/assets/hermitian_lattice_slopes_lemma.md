---
type: lemma
title: "Lemma O9 (slopes)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Lemma O9, p. 173–174"
uses_definitions: [hermitian_lattices_duals_slopes, hermitian_spaces_o7]
tags: [part-iii, objects]
---

# Lemma O9 (slopes)

Transcribed from the source:

*Let $\mathsf X$ be positive definite of rank $r_1$.*

1.  *If $L=\bigoplus_i\mathfrak o_Ee_i$ for a basis $(e_i)$ with Gram matrix $J$, then $\mu(L)=-\frac1{2nr_1}\sum_{\tau\in\Phi}\log\det\tau(J)$. In particular $\mu(\mathfrak o_E^{r_1})=0$ for the form $h(y,y')=\sum_i\bar y_iy_i'$.*

2.  *If $L'\subset L$ are lattices, then $\mu(L')=\mu(L)-\frac{1}{2nr_1}\log[L:L']$.*

3.  *For every lattice $L$, $\mu(L^\#)=-\mu(L)$. In case (a), $L^\#=\bigoplus_i\mathfrak o_Ee_i^\#$ for the dual basis ($h(e_i,e_j^\#)=\delta_{ij}$), whose Gram matrix is $J^{-1}$.*

## Proof

Transcribed from the source:

*Proof.* (a) For $r_1=1$ and $J=1$: the covolume of $\mathfrak o_E$ in $\bigoplus_{\tau\in\Phi}\mathbb C$ is $2^{-2n}|\mathrm{disc}\,E|^{1/2}$. Indeed, the $4n\times4n$ matrix with rows $(\tau(\omega_j),\overline{\tau(\omega_j)})_{\tau\in\Phi}$ has determinant of absolute value $|\mathrm{disc}\,E|^{1/2}$, and passing from $(\tau(y),\overline{\tau(y)})$ to $(\operatorname{Re}\tau(y),\mathrm{Im}\,\tau(y))$ divides the determinant by $2$ for each $\tau$. So $\log\mathrm{covol}(\mathfrak o_E)=2n\,\mathrm{cst}_E$ and $\mu(\mathfrak o_E)=0$. In general choose at each $\tau$ a matrix $A_\tau$ with $\tau(J)=\overline A_\tau^{\,t}A_\tau$. The map $y\mapsto A_\tau y$ carries $h_\tau$ to the standard form on $\mathbb C^{r_1}$. As a real linear map of $\mathbb C^{r_1}=\mathbb R^{2r_1}$ it has determinant $|\det A_\tau|^2=\det\tau(J)$: for $r_1=1$ multiplication by a complex number $\alpha$ is a rotation followed by the scaling by $|\alpha|$, of determinant $|\alpha|^2$; in general write $A_\tau$ as a product of a unitary matrix, which preserves volume, and a triangular one. So $\mathrm{covol}(L)=\mathrm{covol}(\mathfrak o_E)^{r_1}\prod_\tau\det\tau(J)$. (b) $\mathrm{covol}(L')=[L:L']\,\mathrm{covol}(L)$. (c) In case (a) write $y=\sum_iy_ie_i^\#$; then $h(e_i,y)=y_i$, so $y\in L^\#$ exactly when all $y_i\in\mathfrak o_E$. If $e_j^\#=\sum_la_{lj}e_l$, then $\delta_{ij}=\sum_lJ_{il}a_{lj}$, so $(a_{lj})=J^{-1}$, and the Gram matrix of the dual basis is $\overline{J^{-1}}^{\,t}JJ^{-1}=J^{-1}$. For a general lattice we use two cited facts. First (Steinitz; from memory), every lattice in $\mathsf X$ has the form $M=\mathfrak o_Ee_1\oplus\dots\oplus\mathfrak o_Ee_{r_1-1}\oplus\mathfrak be_{r_1}$ for a basis $(e_i)$ and an ideal $\mathfrak b$; since $[\mathfrak b:\mathfrak a\mathfrak b]$ is the norm $N(\mathfrak a)$, this gives $\mathrm{covol}(\mathfrak aM)=N(\mathfrak a)^{r_1}\mathrm{covol}(M)$ for an ideal $\mathfrak a$, and then for a quotient of ideals, with the norm extended multiplicatively. Second ([Neu99, Ch. III, §2]; from memory), the set $\mathfrak d^{-1}$ of the $a\in E$ with $\mathrm{Tr}_{E/\mathbb Q}(a\,\mathfrak o_E)\subset\mathbb Z$ is the inverse of an ideal $\mathfrak d$ of norm $|\mathrm{disc}\,E|$. Now put $T(y,y')=\mathrm{Tr}_{E/\mathbb Q}h(y,y')$. It is a symmetric $\mathbb Q$-bilinear form, and $\frac12T(y,y)=\|y\|^2$, because the trace of an element of $F$ is twice the sum of its images under the $\tau\in\Phi$. Let $L^{*}$ be the set of the $y$ with $\frac12T(y',y)\in\mathbb Z$ for all $y'\in L$. By the definition of $\mathfrak d^{-1}$, and because $L$ is an $\mathfrak o_E$-module, $L^*$ is the set of $y$ with $h(L,y)\subset2\mathfrak d^{-1}$, which is $2\mathfrak d^{-1}L^\#$ (if $h(L,y)\subset\mathfrak a$, then $\mathfrak a^{-1}y\subset L^\#$, so $y\in\mathfrak aL^\#$). So $\mathrm{covol}(L^*)=2^{4nr_1}|\mathrm{disc}\,E|^{-r_1}\mathrm{covol}(L^\#)$. But $L^*$ is the dual of $L$ for the Euclidean inner product, and a discrete subgroup of full rank and its Euclidean dual have covolumes with product $1$ (their bases are related by the inverse transpose). Hence $\mathrm{covol}(L)\,\mathrm{covol}(L^\#)=(2^{-2n}|\mathrm{disc}\,E|^{1/2})^{2r_1}=\mathrm{covol}(\mathfrak o_E^{r_1})^2$, and $\mu(L)+\mu(L^\#)=2\mu(\mathfrak o_E^{r_1})=0$. 
