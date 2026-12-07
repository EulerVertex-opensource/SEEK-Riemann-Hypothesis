---
type: lemma
title: "Lemma O17 (elementary properties)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Lemma O17, p. 181"
uses_definitions: [theta_series_pair_of_lattices]
tags: [part-iii, objects]
---

# Lemma O17 (elementary properties)

Transcribed from the source:

*Write $\|z\|^2=\sum_\tau\mathrm{tr}(z_\tau^*z_\tau)$.*

1.  *The series (III.293) converges absolutely and uniformly on bounded sets, so $\Theta_{L,L'}$ is an entire function of the $fr_1r_2$ variables. Moreover*
    $$
    |\Theta_{L,L'}(z)|\le S\,\exp\Big(\frac{\|z\|^2}{2\pi}\Big),\qquad
    S=\sum_{\lambda\in\mathrm{Hom}(L,L')}e^{-\pi\|\lambda\|^2/2}. \tag{III.294}
    $$

2.  *Let $P$ be a polynomial in the matrix entries of the $\lambda_\tau$, written $P(\lambda)=\sum_\nu P_\nu\lambda^\nu$ in the coordinates $\lambda_i$ dual to the coordinates $z_i$ of $z$, so that $\langle z,\lambda\rangle=\sum_iz_i\lambda_i$. Let $\Theta_{L,L'}(z)=\sum_\nu c_\nu z^\nu$. Then*
    $$
    P(\partial)\Theta_{L,L'}(0)=\sum_\nu P_\nu\,\nu!\,c_\nu=\sum_{\lambda\in\mathrm{Hom}(L,L')}P(\lambda)\,e^{-\pi\|\lambda\|^2}. \tag{III.295}
    $$

3.  *For $\gamma\in U(\mathsf X)$ and $\gamma'\in U(\mathsf X')$, $\Theta_{\gamma L,\gamma'L'}(z)=\Theta_{L,L'}\big((\gamma_\tau^{-1}z_\tau\gamma'_\tau)_\tau\big)$.*

## Proof

Transcribed from the source:

*Proof.* (a) The pairing $\langle z,\lambda\rangle$ is at most $\|z\|\,\|\lambda\|$ in absolute value, by the Cauchy--Schwarz inequality for the Hilbert--Schmidt norm, and $\|z\|\,\|\lambda\|\le\frac\pi2\|\lambda\|^2+\frac1{2\pi}\|z\|^2$. So the term of $\lambda$ is at most $e^{-\pi\|\lambda\|^2/2}e^{\|z\|^2/(2\pi)}$ in absolute value. The sum $S$ converges because $\|\cdot\|^2$ is a positive definite quadratic form on the real vector space spanned by the discrete group $\mathrm{Hom}(L,L')$, so the number of $\lambda$ with $\|\lambda\|^2\le R$ is $O(R^{2nr_1r_2})$. (b) Expand $e^{\langle z,\lambda\rangle}=\sum_\nu z^\nu\lambda^\nu/\nu!$; then $c_\nu=\frac1{\nu!}\sum_\lambda\lambda^\nu e^{-\pi\|\lambda\|^2}$, the interchange being justified by (a). And $P(\partial)z^\nu|_{z=0}=P_\nu\nu!$. (c) $\mathrm{Hom}(\gamma L,\gamma'L')=\gamma'\,\mathrm{Hom}(L,L')\,\gamma^{-1}$. The norm is unchanged, since $\gamma_\tau$, $\gamma'_\tau$ are unitary, and $\mathrm{tr}(z_\tau\gamma'_\tau\lambda_\tau\gamma_\tau^{-1})=\mathrm{tr}(\gamma_\tau^{-1}z_\tau\gamma'_\tau\lambda_\tau)$. 
