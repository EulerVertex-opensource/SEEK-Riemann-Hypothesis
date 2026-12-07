---
type: definition
title: "Definition (M2 (lattices with norms; slopes; heights))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Definition M2, p. 199"
depends_on: [number_field_lattice_slope]
tags: [part-iii, assembly]
---

# Definition (M2 (lattices with norms; slopes; heights))

Transcribed from the source:

Let $K$ be a number field of degree $n_0$ without real embeddings, $\mathfrak o_K$ its ring of integers, and $\Phi_K$ a set of $n_0/2$ embeddings $K\to\mathbb C$ containing one of each pair of complex conjugates. (In the assembly $K$ is the coefficient field $L_0$.) A *lattice with norms* is a $K$-vector space $V$ of finite dimension $r_1$, a finitely generated $\mathfrak o_K$-submodule $\Lambda\subset V$ that spans $V$, and for each $\tau\in\Phi_K$ a positive definite Hermitian form (Definition O7) on the complex vector space $V_\tau$, with norm $\|\cdot\|_\tau$. Here $V_\tau$ is the complex vector space with the same basis as $V$, the coefficients being embedded in $\mathbb C$ by $\tau$ (in symbols, $V\otimes_{K,\tau}\mathbb C$). Then $\|y\|^2=\sum_{\tau\in\Phi_K}\|y_\tau\|_\tau^2$, for $y=(y_\tau)_\tau$, is a Euclidean norm on the real vector space $V_{\mathbb R}=\bigoplus_\tau V_\tau$ of dimension $n_0r_1$. The space $V$ is embedded in $V_{\mathbb R}$ by its images in the $V_\tau$, and $\Lambda$ is a lattice in $V_{\mathbb R}$. The *rank* of $\Lambda$ is $r_1$. For $r_1\ge1$ the *slope* and the *degree* are
$$
\mu(\Lambda)=-\frac2{n_0\,r_1}\log\mathrm{covol}(\Lambda)+\mathrm{cst}_K,\qquad\deg \Lambda=r_1\,\mu(\Lambda),\qquad
\mathrm{cst}_K=-\log2+\frac{\log|\mathrm{disc}\,K|}{n_0}, \tag{III.310}
$$
 as in (III.285); and $\deg0=0$. A submodule $\Lambda'\subset \Lambda$ is a lattice with norms in the $K$-span $V'$ of $\Lambda'$, with the restricted forms. It is *saturated* if $\Lambda'=\Lambda\cap V'$. For a saturated $\Lambda'$ the quotient $\Lambda/\Lambda'$ is a lattice with norms in $V/V'$: at each $\tau$ the space $V_\tau/V'_\tau$ is identified with the orthogonal complement of $V'_\tau$ in $V_\tau$. Put
 $$
 \mu_{\max}(\Lambda)=\max_{0\ne \Lambda'\subset \Lambda}\mu(\Lambda'),\qquad
 \mu_{\min}(\Lambda)=\min_{\Lambda'\ne \Lambda\ \mathrm{saturated}}\mu(\Lambda/\Lambda') , \tag{III.311}
 $$
  over submodules $\Lambda'$; the extrema exist by (C6) below. So $\mu_{\min}(\Lambda)\le\mu(\Lambda)\le\mu_{\max}(\Lambda)$ (take $\Lambda'=0$ and $\Lambda'=\Lambda$). For a $K$-linear map $\phi:V\to V'$ between spaces with norms, let $\phi_\tau:V_\tau\to V'_\tau$ be the complex linear map with the same matrix as $\phi$, and let $\|\phi\|_\tau=\max\{\|\phi_\tau(y)\|_\tau:\ y\in V_\tau,\ \|y\|_\tau\le1\}$ be its *operator norm*. The *height* of $\phi\ne0$ is
 $$
 \mathrm{ht}(\phi)=\frac2{n_0}\sum_{\tau\in\Phi_K}\log\|\phi\|_\tau^2 , \tag{III.312}
 $$
  the mean over the $n_0/2$ places of the logarithm of the squared norm (Part II, §6.7).

*Example.* $K=\mathbb Q(i)$, $n_0=2$, $\Phi_K=\{\mathrm{id}\}$, $\mathrm{cst}_K=-\log2+\frac12\log4=0$. In $V=K^2$ with the standard form let $\Lambda=\mathbb Z[i]e_1\oplus\mathbb Z[i]\,2e_2$. Its covolume in $\mathbb C^2=\mathbb R^4$ is $4$, so $\mu(\Lambda)=-\frac12\log4=-\log2$ and $\deg \Lambda=-2\log2$. The submodule $\mathbb Z[i]e_1$ has slope $0$, and the quotient by it is $\mathbb Z[i]\,2e_2$, of slope $-\log4$. Here $\mu_{\max}(\Lambda)=0$, $\mu_{\min}(\Lambda)=-2\log2$, and $0+(-2\log2)=\deg \Lambda$. The map $\phi=\mathrm{diag}(2+i,3)$ of $\mathbb Z[i]^2$ into itself has $\mathrm{ht}(\phi)=\log9$ and image of index $5\cdot9=45$.
