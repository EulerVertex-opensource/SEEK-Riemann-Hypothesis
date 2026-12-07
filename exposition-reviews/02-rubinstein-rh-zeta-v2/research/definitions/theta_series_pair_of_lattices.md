---
type: definition
title: "Definition (O16: the theta series of a pair of lattices)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Definition O16, p. 181"
depends_on: [hermitian_lattices_duals_slopes]
tags: [part-iii, objects]
---

# Definition (O16: the theta series of a pair of lattices)

Transcribed from the source:

Let $(\mathsf X,h)$, $(\mathsf X',h')$ be positive definite Hermitian spaces over $E$ of ranks $r_1$, $r_2$, and $L\subset\mathsf X$, $L'\subset\mathsf X'$ lattices. (In this subsection $\mathsf X'$ is any such space, not the space of Hypothesis O12(ii).) Put
$$
\mathrm{Hom}(L,L')=\{\lambda:\mathsf X\to\mathsf X'\ \text{$E$-linear}:\ \lambda(L)\subset L'\}, \tag{III.292}
$$
 a discrete subgroup of full rank in the $E$-vector space of the $E$-linear maps, which has dimension $r_1r_2$. For $\tau\in\Phi$ let $\lambda_\tau:\mathsf X_\tau\to\mathsf X'_\tau$ be the complex linear map induced by $\lambda$, and $\|\lambda\|^2=\sum_{\tau\in\Phi}\mathrm{tr}(\lambda_\tau^*\lambda_\tau)$, the adjoint being taken for $h_\tau$ and $h'_\tau$. The variable is $z=(z_\tau)_{\tau\in\Phi}$, where $z_\tau$ is a complex linear map $\mathsf X'_\tau\to\mathsf X_\tau$; in orthonormal bases $z_\tau$ is a complex $r_1\times r_2$ matrix, and there are $fr_1r_2$ complex variables in all. Put $\langle z,\lambda\rangle=\sum_\tau\mathrm{tr}(z_\tau\lambda_\tau)$ and
 $$
 \Theta_{L,L'}(z)=\sum_{\lambda\in\mathrm{Hom}(L,L')}\exp\big(-\pi\|\lambda\|^2+\langle z,\lambda\rangle\big). \tag{III.293}
 $$
  For $E$ replaced by $\mathbb Q(i)$, $\Phi$ by one embedding and $L=L'=\mathbb Z[i]$ with $h=\bar yy'$ this is the function $\Theta(z)$ of §I.4.1, since $\mathrm{Hom}(L,L')=\mathbb Z[i]$. In this subsection $\lambda$ without a lower index $1,2,\dots$ is an element of $\mathrm{Hom}(L,L')$, and $z$, $\nu$, $P$ have the meaning of §I.4.1.
