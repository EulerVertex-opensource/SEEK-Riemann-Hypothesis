---
type: definition
title: "Definition (the setting of the size bound: scales, chain, the map Phi, lattices and the record)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §1, 'Notation', (III.142)–(III.143), pp. 119–120"
depends_on: [lattices_with_norms_m2, cm_field_e]
tags: [part-iii, size]
---

# Definition (the setting of the size bound: scales, chain, the map Phi, lattices and the record)

Transcribed from the source (§III.7 §1). *Supplementary precision* (from §III.7 §1 and §III.4, §III.11 of the source): $K$ is the totally complex number field over which the matrices of the maps $K_j$ are defined; $\mathrm{rd}_E\ge1$ is the root discriminant of the CM field $E$; $f=2n\ge1$ is the number of weight places and $m\ge1$ the number of lifts. $\mu(\mathcal L)$ is the normalised slope of Definition M2 (twice the Euclidean slope, $-\frac{2}{[K:\mathbb Q]\,\mathrm{rk}}\log\operatorname{covol}$, plus the constant $\mathrm{cst}_K$ depending only on $K$), and $\mu_{\max}$ the largest such slope of a sublattice. $\mathcal R\subset Y$ is the lattice given by the source with $\Phi$ taking values in $\mathcal R^\vee$; $\mathcal R_0\subset Y_0$ is the lattice given by the source at the lower level, built from the same data; neither is constructed in the paper. The letters are local to §III.7; $h(u)=u\log u-u$, $H(\cdot)$ is the hook product.

*Scales.* $x>1$ and $\varepsilon>0$ are real numbers; $L_{\rm sc}=x^{\varepsilon}$, $b=e^{L_{\rm sc}}$, $a=x\,b$, $L_a=\log(a\,\mathrm{rd}_E)$, $B_0=f\,m\,b\,x^{\varepsilon}$, and $N_c\ge0$. (In the application $f=2n$ and $N_c=|T_2|\,k\,b\,x^{2\varepsilon}/n^2$; the proofs below use only $N_c\ge0$.) As in §III.4, $h(u)=u\log u-u$ for $u>0$ and $h(0)=0$. So $a_t\log a_t-a_t$ means $0$ when $a_t=0$ (the convention $0\cdot\log0=0$).

*Index sets.* $\mathcal J=\{1,\dots,m\}$ indexes the lifts. $\mathcal P$ is the set of weight places; it has at most $f$ elements. $T\subseteq\mathcal P$ is the set of distinguished places, with a real number $a_t\ge0$ for each $t\in T$. When an element of $T$ is called $\tau$ this number is written $a_\tau$. For a statement $\mathsf S$ the symbol $[\mathsf S]$ is $1$ if $\mathsf S$ holds and $0$ otherwise.

*The field and its places.* $K$ is the number field of the first remark above. In the source it is totally complex. $v$ runs over its archimedean places, $s$ is their number, and $\langle u\rangle=s^{-1}\sum_vu(v)$ for a real function $u$ of $v$.

*The chain and its end.* A Hermitian norm at $v$ on a $K$-vector space $W$ means a positive definite Hermitian norm on the complex space $W\otimes_{K,v}\mathbb C$. $V_0,\dots,V_m$ are finite-dimensional $K$-vector spaces with a Hermitian norm at each $v$, and $K_j:V_{j-1}\to V_j$ $(j\in\mathcal J)$ are $K$-linear maps. $U$ is a finite-dimensional $K$-vector space with a positive definite Hermitian norm at each $v$, and $U_0\subseteq U$ is a $K$-subspace. $\bar U=U/U_0$, and $\bar{\mathbf u}\in\bar U$ is the class of $\mathbf u\in U$. $\bar U$ carries at each $v$ the quotient norm, $\|\mathbf x\|=\min\{\|\mathbf u\|:\bar{\mathbf u}=\mathbf x\}$, where $\mathbf x$ is in $\bar U\otimes_{K,v}\mathbb C$ and $\mathbf u$ runs over $U\otimes_{K,v}\mathbb C$ (the minimum is attained there). $Y$ is a $K$-vector space with a Hermitian norm at each $v$, and $\iota:\bar U\to Y$ is a $K$-linear bijection. $\Pi:V_m\to U^{*}$ is a $K$-linear map into the dual space (the pairing at the end of the chain). Dual spaces carry the dual norms. The map of the inequality is the $K$-linear map $\Phi:V_0\to Y^{*}$ determined by
$$
\Phi(\varphi)\big(\iota\,\bar{\mathbf u}\big)=\Pi\big(K_m\cdots K_1\varphi\big)(\mathbf u)
\qquad(\varphi\in V_0,\ \mathbf u\in U). \tag{III.142}
$$
 It exists as soon as the right side vanishes for $\mathbf u\in U_0$; this is part of input (S3). If $\Phi\ne0$, its height is $\mathrm{ht}(\Phi)=\langle\log\|\Phi\|_v^2\rangle$; §III.4 writes $h(P)$ for the height of a map $P$. In the source the chain is a chain of matrix steps, and one step may contain several lifts (Lean: a map `lf` from the lifts to the steps); the bound (S1) is then a bound for the matrix of a step. We state everything for one lift in each step. The argument is the same.

*Lattices and slopes.* A lattice $\mathcal L$ is a finitely generated $\mathcal O_K$-module that spans a $K$-vector space with norms at every $v$. $\mu(\mathcal L)$ denotes the normalised slope of the source (`muDef`): twice the slope of $\mathcal L$ for these norms, plus a constant depending only on $K$. It is the normalisation for squared norms. $\mathcal L^\vee$ is the dual lattice in the dual space, with the dual norms, and $\mu_{\max}(\mathcal L)$ is the largest normalised slope of a sublattice. $\mathcal R\subset Y$ is the lattice whose dual receives the values of $\Phi$, and $\mu_{\rm CC}=\mu(\mathcal R^\vee)$. There is a second lattice $\mathcal R_0$, in a space $Y_0$ of the same kind, built from the same data at a lower level; $\mu_0=\mu(\mathcal R_0^\vee)$.

*The record.* The following real numbers are given: $\log\mathcal T\ge0$; $\log\Omega_E$; for $j\in\mathcal J$ and $\tau\in\mathcal P$ nonnegative kernel degrees $\nu_{j\tau i}$ $(1\le i\le r_\nu)$ with sum $n_{j\tau}=\sum_i\nu_{j\tau i}$, a number $\log H_{j\tau}$ (in the application the logarithm of the hook product $H(A^+_\tau)$ of step $j$), a number $w_{j\tau}$ (the weight shift), and two error terms $\mathfrak e_{j\tau}$, $\mathfrak d_{j\tau}$; for $j\in\mathcal J$ a number $p_j$; and parameters $k,N_m,S_{\rm c},t_0,\eta,w'',b',\lambda_0,\varrho,L$ and constants $C_0,c_e,C_h$. (In the source the kernel degrees are padded by zeros to $r_\nu=N_m$.) Put
$$
\begin{aligned}
h_A&=-\sum_{t\in T}a_t\log\mathcal T+C_h\big(|T|\,b'N_m+f(m\eta+S_{\rm c})N_m+fN_m^2\big)L_a,\\
h_{B,j}&=\sum_{\tau\in\mathcal P}\Big(\sum_ih(\nu_{j\tau i})-n_{j\tau}\log\Omega_E\Big)
+C_hfN_m^2\big(L_a+m^3L_{\rm sc}\big),\\
h_{X,j}&=\sum_{\tau\in\mathcal P}\log H_{j\tau}-C_hf\,\varrho^2L,\\
\mathcal H&=h_A+\sum_{j\in\mathcal J}\big(h_{B,j}-h_{X,j}\big).
\end{aligned}
$$
 *(equations (III.143))* These are the quantities $h_A$, $h_{B,j}$, $h_{X,j}$ of the paragraph "Relation to the Lean proof" of §III.4 (Lean: `RecNums.hA`, `hB`, `hX`, `hu`).
