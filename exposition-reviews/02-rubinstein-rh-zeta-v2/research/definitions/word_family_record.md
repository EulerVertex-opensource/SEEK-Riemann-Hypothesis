---
type: definition
title: "Definition (the record of words: spaces C_w, M_w, maps P_w, B_w, the target H, the subspace E and the pairings)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.8 §1, 'The data', (III.215)–(III.216), pp. 136–137"
tags: [part-iii, rank, trace-formula]
---

# Definition (the record of words: spaces C_w, M_w, maps P_w, B_w, the target H, the subspace E and the pairings)

At a scale $x$ the source's record contains: a finite set $\mathsf W$ of *words* (each with distinct letters in $\{0,1\}^{k-2}$, fixing at each of the $f$ weight places a weight of a unitary group in $k$ variables); a complex inner product space $\mathcal H$ of dimension $D$ and a real $D_*>0$; for each word a complex inner product space $\mathcal C_{\mathsf w}$ of dimension $d_{\mathsf w}$, a subspace $\mathcal M_{\mathsf w}$ of dimension $d^{\rm ram}_{\mathsf w}$, a linear map $P_{\mathsf w}:\mathcal C_{\mathsf w}\to\mathcal H$ and $c_0(\mathsf w)\ge0$; with, when $c_0(\mathsf w)>0$, $B_{\mathsf w}=c_0(\mathsf w)^{-1/2}P_{\mathsf w}$, $K_{\mathsf w\mathsf w'}=B_{\mathsf w}^\dagger B_{\mathsf w'}$ (and $K_{\mathsf w\mathsf w}=0$ if $c_0=0$), $Q=\sum_{\mathsf w}B_{\mathsf w}B_{\mathsf w}^\dagger$; a space $\mathcal E_0$ of dimension $D_{\rm r}=(1-\delta_{\rm p})D$, $\delta_{\rm p}\le1$, with a norm-preserving *conjugate-linear* map $\mathsf s:\mathcal E_0\to\mathcal H$, image $\mathcal E$; pairings $\mathfrak B_{\mathsf w}:\mathcal M_{\mathsf w}\times\mathcal E_0\to\mathbb C$, bilinear; $\mathbb L$-structures $\mathcal M_{\mathsf w,\mathbb L}$, $\mathcal E_{\mathbb L}$ with lattices, $\dim_{\mathbb L}\mathcal E_{\mathbb L}=D_{\rm r}$, and $\mathbb L$-bilinear $\mathfrak B^{\rm alg}_{\mathsf w}$. $\mathsf G=\exp(C_{\mathsf G}m^5fx^\varepsilon)$. The words are the members $\alpha$ of §III.6; there is one record per translate. (Lean record `D7`; identification with automorphic forms by further hypotheses not read.)

*The words as weights (§III.8 §5, (III.250)–(III.251), p. 148).* At each weight place the source fixes rationals $\xi_0>\psi_0>\xi_1>\dots>\psi_{k-2}>\xi_{k-1}>-\theta_0$, $\theta_0<e_0'<\theta_1<\dots<\theta_{m-1}<e'_{m-1}$, with $\xi_i\in\mathbb Z+\frac12$, $\psi_i,\theta_j,e'_j\in\mathbb Z$ (`HCParam`, `Interlace`). The words are the weights $\xi$ interlacing one fixed $\psi$: consecutive $\psi_l$ differ by $4\Delta$, $\xi_0,\xi_{k-1}$ are common to all words, and $\xi_{l+1}=\psi_l-\frac12-\Delta\cdot(\text{the }l\text{th letter})$ for $0\le l\le k-3$.

*The $\mathbb L$-structures, precisely* (§III.8 §1, (III.215)–(III.216)). $\mathbb L\subset\mathbb C$ is a number field with a fixed embedding (the coefficient field $L_0$). There are $\mathbb L$-vector spaces $\mathcal M_{\mathsf w,\mathbb L}$ and $\mathcal E_{\mathbb L}$ with lattices, and $\mathbb L$-linear maps $\mathcal M_{\mathsf w,\mathbb L}\to\mathcal M_{\mathsf w}$ and $\mathcal E_{\mathbb L}\to\mathcal E_0$ (Lean `jN`, `jEE`) under which an $\mathbb L$-basis of $\mathcal M_{\mathsf w,\mathbb L}$ is a $\mathbb C$-basis of $\mathcal M_{\mathsf w}$ and an $\mathbb L$-basis of $\mathcal E_{\mathbb L}$ is a $\mathbb C$-basis of $\mathcal E_0$; in particular $\mathcal M_{\mathsf w,\mathbb L}\otimes_{\mathbb L}\mathbb C\cong\mathcal M_{\mathsf w}$, $\mathcal E_{\mathbb L}\otimes_{\mathbb L}\mathbb C\cong\mathcal E_0$ and $\dim_{\mathbb L}\mathcal E_{\mathbb L}=D_{\rm r}$. Elements of $\mathcal M_{\mathsf w,\mathbb L}$, $\mathcal E_{\mathbb L}$ are read in $\mathcal M_{\mathsf w}$, $\mathcal E_0$ through these maps.

*Parameters.* $x$ is the scale, $0<\varepsilon<\frac1{52}$, $b=\exp(x^\varepsilon)$; $k$ is the initial rank, $m$ the number of lifts, $f=2n$ the number of weight places (§III.4–III.5); $C_{\mathsf G}>0$ is a constant of the family.
