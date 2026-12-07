---
type: proposition
title: "Proposition Le7 (the two values of §I.4.1)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le7, p. 231–232"
depends_on: [lemniscate_le6_identity_of_i41, lemniscate_le1_square_lattice]
uses_definitions: [gaussian_theta_series_def]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le7 (the two values of §I.4.1)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

$$
T_0=\sum_{n\in\mathbb Z}\frac1{\cosh\pi n}=\frac{\sqrt2\,\varpi}{\pi}=1.18034\ldots,\qquad
\frac{T_4}{T_0}=\frac14\Big(\frac\varpi\pi\Big)^4=0.12131\ldots \tag{III.389}
$$

## Proof

Transcribed from the source:

*Proof.* *The second value.* By (III.382), $\Phi(u)=\exp(2M(u))=1+u^4/6+O(u^8)$, so $T_4=4!\,T_0\,(\varpi/2\pi)^4/6$.

*The first equality.* $T_0=\sum_{N\ge0}r_2(N)e^{-\pi N}$, where $r_2(N)$ is the number of $\lambda\in\mathbb Z[i]$ with $|\lambda|^2=N$. By the two-squares theorem (C2), $r_2(N)=4\sum_{d\mid N}\chi_4(d)$ for $N\ge1$, where $\chi_4$ is the nonprincipal character modulo $4$. With $x=e^{-\pi}$ and $\sum_{d\ge1}\chi_4(d)y^d=y/(1+y^2)$,
$$
T_0=1+4\sum_{d,m\ge1}\chi_4(d)x^{dm}=1+4\sum_{m\ge1}\frac{x^m}{1+x^{2m}}=1+2\sum_{m\ge1}\frac1{\cosh\pi m}. \tag{III.390}
$$
 *The second equality.* Let $S(u)=\sum_{n\in\mathbb Z}1/\cosh\big(\pi(u+n\varpi)/\varpi\big)$. The series converges uniformly on compact sets away from its poles. It has the period $\varpi$, and $S(u+i\varpi)=-S(u)$ because $\cosh(y+i\pi)=-\cosh y$. Its poles are the points of $\frac12i\varpi+\mathcal P$; at $u=\frac12i\varpi+x$ the term $n=0$ is $1/(i\sinh(\pi x/\varpi))$, so the principal part is $-i\varpi/(\pi x)$. Hence $S^2$ is elliptic for $\mathcal P$ with a double pole of leading coefficient $-(\varpi/\pi)^2$ at $\frac12i\varpi$. An elliptic function with one pole in a period parallelogram has residue $0$ there ([Apo90], Theorem 1.7). So $S(u)^2+(\varpi/\pi)^2\wp(u-\frac12i\varpi)$ has no poles and is a constant $C$. Next, $S(\frac12i\varpi+x)=\sum_n1/(i\sinh(\pi(x+n\varpi)/\varpi))$ is odd in $x$ and has the period $\varpi$ in $x$; so it vanishes at $x=\varpi/2$. At that point $\wp(u-\frac12i\varpi)=\wp(\varpi/2)=1$, so $C=(\varpi/\pi)^2$. At $u=0$, by (III.373),
 $$
 S(0)^2=C-(\varpi/\pi)^2\,\wp(-\tfrac12i\varpi)=2\,(\varpi/\pi)^2, \tag{III.391}
 $$
  and $S(0)>0$. 
