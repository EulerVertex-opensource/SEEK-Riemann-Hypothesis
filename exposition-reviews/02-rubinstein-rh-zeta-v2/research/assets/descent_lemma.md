---
type: lemma
title: "Lemma (descent): norm of a map that factors through a quotient"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §3, Step 1, Lemma (descent), (III.170)–(III.172), p. 123"
uses_definitions: [size_bound_setup, size_input_s1, size_input_s2, size_input_s3]
tags: [part-iii, size]
---

# Lemma (descent): norm of a map that factors through a quotient

Fix a place $v$ and extend all spaces to $\mathbb C$ by the embedding at $v$. Assume the first two sentences of (S3). Then

$$
\|\Phi\|_v^2\le\frac{\|\Pi\|_v^2\prod_{j\in\mathcal J}\|K_j\|_v^2}{\varkappa_v\min_{p\in\mathcal I}\prod_{j\in\mathcal J}\lambda_{j,p}(v)} .
$$

Consequently, under (S1), (S2), (S3) and $\Phi\ne0$, $\log\|\Phi\|_v^2\le h_\Pi+\sum_j\Sigma_j(v)-\log\varkappa_v-\sum_jl_{6,j}$ for every $v$.

## Proof

Transcribed from the source:

*Proof.* Write $\mathfrak s_p=\varkappa_v\prod_j\lambda_{j,p}(v)$ and $\mathfrak s_{\min}=\min_p\mathfrak s_p$. Let $\Xi$ be the operator on $\bar U\otimes\mathbb C$ with $\langle\iota\mathbf x,\iota\mathbf x'\rangle_Y=\langle\Xi\mathbf x,\mathbf x'\rangle_{\bar U}$ for all $\mathbf x,\mathbf x'$. It is Hermitian. The hypothesis says $\langle\Xi\mathbf x,\mathbf x'\rangle=\mathfrak s_p\langle\mathbf x,\mathbf x'\rangle$ for $\mathbf x\in\bar U_p$ and all $\mathbf x'$, that is, $\Xi\mathbf x=\mathfrak s_p\mathbf x$ on $\bar U_p$. The spaces $\bar U_p\otimes\mathbb C$ span $\bar U\otimes\mathbb C$, so $\Xi$ is diagonalisable with all eigenvalues among the $\mathfrak s_p$. Eigenspaces of a Hermitian operator for different eigenvalues are orthogonal. Hence $\|\iota\mathbf x\|_Y^2=\langle\Xi\mathbf x,\mathbf x\rangle\ge\mathfrak s_{\min}\|\mathbf x\|_{\bar U}^2$ for every $\mathbf x$. Now let $\mathbf y\in Y\otimes\mathbb C$ and put $\mathbf x=\iota^{-1}\mathbf y$. Choose $\mathbf u$ with $\bar{\mathbf u}=\mathbf x$ and $\|\mathbf u\|_U=\|\mathbf x\|_{\bar U}$; this is possible by the definition of the quotient norm. By (III.142),
 $$
 |\Phi(\varphi)(\mathbf y)|=\big|\Pi(K_m\cdots K_1\varphi)(\mathbf u)\big|
 \le\|\Pi\|\,\prod_j\|K_j\|\,\|\varphi\|\,\|\mathbf u\|_U
 \le\|\Pi\|\,\prod_j\|K_j\|\,\|\varphi\|\,\frac{\|\mathbf y\|_Y}{\sqrt{\mathfrak s_{\min}}} . \tag{III.171}
 $$
  The norm of $\Phi(\varphi)$ in the dual of $Y$ is the supremum of $|\Phi(\varphi)(\mathbf y)|/\|\mathbf y\|_Y$. 
