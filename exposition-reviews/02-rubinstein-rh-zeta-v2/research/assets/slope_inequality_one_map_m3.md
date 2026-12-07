---
type: lemma
title: "Lemma M3 (one injective map; proved here)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Lemma M3, p. 199–200"
depends_on: [sublattice_slope_lemma_l1]
uses_definitions: [lattices_with_norms_m2]
tags: [part-iii, assembly]
---

# Lemma M3 (one injective map; proved here)

Transcribed from the source:

*Let $\Lambda\subset V$ and $\Lambda'\subset V'$ be lattices with norms, $\Lambda$ of rank $r_1\ge1$, and $\phi:V\to V'$ an injective $K$-linear map with $\phi(\Lambda)\subset \Lambda'$. Then*
$$
\mu(\Lambda)\ \le\ \mu(\phi(\Lambda))+\mathrm{ht}(\phi)\ \le\ \mu_{\max}(\Lambda')+\mathrm{ht}(\phi), \tag{III.313}
$$
 *where $\phi(\Lambda)$ is the submodule of $\Lambda'$ with the norms restricted from $V'$. Moreover, for every $K$-linear map $\phi:V\to V'$, injective or not, and all $K$-subspaces $V_1\subset V$, $V_1'\subset V'$ with $\phi(V_1)\subset V_1'$: the induced map $\bar\phi:V/V_1\to V'/V_1'$ satisfies, for the quotient norms, $\|\bar\phi\|_\tau\le\|\phi\|_\tau$ for every $\tau$.*

## Proof

Transcribed from the source:

*Proof.* Fix $\tau$. The map $\phi_\tau$ is an injective complex linear map from $V_\tau$, of dimension $r_1$, onto its image. In orthonormal bases it is an $r_1\times r_1$ complex matrix $A$. Let $A^*$ be its conjugate transpose. The *singular values* $\sigma_1,\dots,\sigma_{r_1}\ge0$ of $A$ are the square roots of the eigenvalues of the Hermitian matrix $A^*A$. If $y$ is a unit eigenvector of $A^*A$ for $\sigma_i^2$, then $\|Ay\|^2=y^*A^*Ay=\sigma_i^2$; so $\sigma_i\le\|\phi\|_\tau$. And $|\det A|^2=\det(A^*A)=\prod_i\sigma_i^2$. As a real linear map of $\mathbb R^{2r_1}$, $A$ multiplies volumes by $|\det A|^2\le\|\phi\|_\tau^{2r_1}$. The Euclidean spaces are orthogonal sums over $\tau$, so $\mathrm{covol}(\phi(\Lambda))\le\mathrm{covol}(\Lambda)\prod_\tau\|\phi\|_\tau^{2r_1}$. By (III.310),
$$
\mu(\phi(\Lambda))\ \ge\ \mu(\Lambda)-\frac2{n_0r_1}\sum_\tau2r_1\log\|\phi\|_\tau=\mu(\Lambda)-\mathrm{ht}(\phi). \tag{III.314}
$$
 This is the first inequality of (III.313); the second is the definition of $\mu_{\max}$. For the last assertion, $\bar\phi_\tau$ is the composite of the inclusion of $V_{1,\tau}^\perp$ in $V_\tau$, of $\phi_\tau$, and of the orthogonal projection of $V'_\tau$ onto $(V'_{1,\tau})^\perp$; the first and the third have norm at most $1$. Injectivity is not used for this assertion. 
