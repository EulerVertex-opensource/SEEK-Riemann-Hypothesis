---
type: lemma
title: "Lemma O18 (a theta series defines a map of forms)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Lemma O18, p. 181–182"
depends_on: [theta_series_elementary_properties]
uses_definitions: [theta_series_pair_of_lattices, algebraic_modular_forms_o14]
tags: [part-iii, objects]
---

# Lemma O18 (a theta series defines a map of forms)

Transcribed from the source:

*Let $\mathcal G$, $\mathcal G'$ be sets of lattices in $\mathsf X$, $\mathsf X'$ as in Definition O14, and let $\rho$, $\rho'$ be unitary representations of $U_\infty$, $U'_\infty$ on $W_\rho$, $W_{\rho'}$. Let $\mathbf P$ be a polynomial in the matrix entries of the $\lambda_\tau$ whose values are linear maps $W_\rho\to W_{\rho'}$, such that*
$$
\mathbf P\big((\gamma'_\tau\lambda_\tau\gamma_\tau^{-1})_\tau\big)=\rho'(\gamma')\,\mathbf P(\lambda)\,\rho(\gamma)^{-1}
\qquad(\gamma\in U_\infty,\ \gamma'\in U'_\infty). \tag{III.296}
$$
 *For $L\in\mathcal G$, $L'\in\mathcal G'$ put $\mathbf K(L,L')=\mathbf P(\partial)\Theta_{L,L'}(0)=\sum_{\lambda\in\mathrm{Hom}(L,L')}\mathbf P(\lambda)e^{-\pi\|\lambda\|^2}$. Then for $\phi\in\mathcal F(\mathcal G,\rho)$ the sum*
 $$
 (K\phi)(L')=\sum_{L}\frac1{|\Gamma_L|}\,\mathbf K(L,L')\,\phi(L), \tag{III.297}
 $$
  *over representatives $L$ of the classes in $\mathcal G$, does not depend on the representatives, and $K\phi\in\mathcal F(\mathcal G',\rho')$. So $K$ is a linear map $\mathcal F(\mathcal G,\rho)\to\mathcal F(\mathcal G',\rho')$. In bases of $W_\rho$ and $W_{\rho'}$ each matrix entry of $\mathbf K(L,L')$ is a number $P(\partial)\Theta_{L,L'}(0)$ as in (III.295).*

## Proof

Transcribed from the source:

*Proof.* By Lemma O17(c) and (III.296), exactly as in the proof of (c), $\mathbf K(\gamma L,\gamma'L')=\rho'(\gamma')\mathbf K(L,L')\rho(\gamma)^{-1}$ for $\gamma\in U(\mathsf X)$, $\gamma'\in U(\mathsf X')$. Hence $\mathbf K(\gamma L,L')\phi(\gamma L)=\mathbf K(L,L')\phi(L)$, and $|\Gamma_{\gamma L}|=|\Gamma_L|$; so each term depends only on the class of $L$. And $(K\phi)(\gamma'L')=\rho'(\gamma')(K\phi)(L')$. 
