---
type: theorem
title: "Analytic implication: Hypothesis S gives GRH"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Theorem 1.1, p. 2; proof Section 7.2, p. 13"
depends_on: [one_sided_bound_all_cutoffs, family_criterion_nonvanishing]
uses_definitions: [hypothesis_s, smoothed_prime_remainder]
tags: [part1_analytic, main_result]
---
Assume Hypothesis S. For each positive modulus $q$ and each Dirichlet character $\chi\bmod q$, $L(s,\chi)$ is nonzero for $\Re s>1/2$, with the principal pole at $1$ excepted. Every zero in $0<\Re s<1$ has real part $1/2$. Every zero of $\zeta(s)$ outside the negative even integers has real part $1/2$.

## Proof

Fix a character $\chi\bmod q$, $q\ge1$. On $\Re s\ge1$ classical nonvanishing gives the assertion, with the principal pole at $1$ excepted. Take $\rho$ with $1/2<\Re\rho<1$ and choose $1/2<\beta<\Re\rho$. Put

$$
Q=18480q,\qquad d_0=Q/2-1=9240q-1 .
$$
Here $8\mid Q$, $d_0\equiv7\bmod 8$, and $(d_0,Q)=1$ since $d_0$ is odd and $Q=2(d_0+1)$. Under Hypothesis S, Theorem 4.2 with $\varepsilon=\beta-1/2$ gives $R_{d,Q}(y)\le y^{\beta-1}$ for all sufficiently large $y$, for each prime $d\equiv d_0\bmod Q$. Apply Theorem 7.1 to the character $\chi_Q$ induced at level $Q$. It gives $L(\rho,\chi_Q)\ne0$. The identity

$$
L(s,\chi_Q)=L(s,\chi)\!
\prod_{\substack{p\mid Q\\p\nmid q}}(1-\chi(p)p^{-s}) \tag{7.1}
$$
holds by the Euler product for $\Re s>1$ and elsewhere by meromorphic continuation. At $s=\rho$ the left side is nonzero, so $L(\rho,\chi)\ne0$.

Let $\psi$ be the primitive character inducing $\chi$. The additional Euler factors in (7.1), applied from the conductor of $\psi$ to $q$, are nonzero for $\Re s>0$ because $|\psi(p)p^{-s}|<1$. A zero of $L(s,\chi)$ in the open critical strip is therefore a zero of $L(s,\psi)$. The gamma factors are finite and nonzero in the strip, and the primitive functional equation [MV, §10.1] gives $L(1-s,\bar\psi)=0$. Half-plane nonvanishing at $s$ and $1-s$ gives $\Re s\le1/2$ and $1-\Re s\le1/2$, respectively.

For $q=1$ this gives the half-plane assertion for $\zeta$. Suppose $\zeta(s)=0$ outside the negative even integers. Then $s\ne1$ and $s\ne0$, since $\zeta(0)=-1/2$. The factor $\pi^{-s/2}\Gamma(s/2)$ is finite and nonzero at $s$, so the completed zeta function vanishes at both $s$ and $1-s$. If $\Re s<1/2$, then $\Re(1-s)>1/2$ and $1-s\ne1$. The gamma factor is finite and nonzero there, so $\zeta(1-s)=0$, contrary to half-plane nonvanishing. The same assertion rules out $\Re s>1/2$.
