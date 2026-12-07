---
type: proposition
title: "A quadratic twist free of zeros in a prescribed box"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition 6.1, pp. 11-12"
depends_on: [theta_integral_detects_zeros, quadratic_symbol_theta_mean]
uses_definitions: [theta_detection_integral, jacobi_symbol_family]
tags: [part1_analytic]
---
Let $Q$ be a positive multiple of $8$ and $a_0\bmod Q$ a unit class with $a_0\equiv7\pmod8$. For each prime $d\equiv a_0\pmod Q$ put $\chi_d(n)=(n/d)$.
For $H\ge0$ and $\beta>1/2$ there is a prime $d\equiv a_0\pmod Q$ such that

$$
L(s,\xi\chi_d)\ne0
\qquad (\xi\bmod Q,\ \Re s\ge\beta,\ |\Im s|\le H).
$$
## Proof

Source proof (Section 6.2); the remark after Proposition 6.1 reduces to $1/2<\beta<1$ and puts $\delta=(\beta-1/2)/9$.

Let $\psi$ be the primitive character of conductor $M\mid Q$ inducing
$\xi\bmod Q$. Every prime $d\equiv a_0\pmod Q$ is coprime to $Q$,
so $\psi\chi_d$ is primitive of conductor $Md$ and nonprincipal. The
finite Euler factors relating $L(s,\xi\chi_d)$ to $L(s,\psi\chi_d)$
are nonzero for $\Re s>0$. Since $d\equiv7\pmod8$, we have
$\chi_d(2)=1$. Quadratic reciprocity gives $\chi_d(n)=b_d(n)$ for
all $n\ge1$, including multiples of $d$. The parity $j$ of $\psi\chi_d$
is opposite to that of $\psi$ for every $d$ in the progression.

Take $X$ sufficiently large and set $T=\sqrt{QX}$. For $d\le X$ the
conductor $Md$ is at most $T^2$. A zero of $L(s,\xi\chi_d)$ in the box
therefore gives $J_j(\psi b_d,T)>T^{2\delta}$ by
Lemma 6.2. Equation (6.2)
bounds the number of such primes by $O_{\delta,H,Q}(T^{2-\delta})$.
Let $B(X)$ count primes $d\le X$ in the progression for which some
$\xi\bmod Q$ has a twist with a zero in the box. Summing over the
$\varphi(Q)$ characters gives

$$
B(X)\ll_{Q,H,\delta} X^{1-\delta/2}.
$$
Dyadic summation shows that the reciprocals of the exceptional primes
have finite sum. By Dirichlet's theorem in its analytic form [MV, Chapter 4], the
reciprocals of the primes in the reduced class have divergent sum.
Infinitely many primes in the class satisfy the proposition.


The formal argument uses the weight $(\log d)/d$ in the last step.
The exceptional sum still converges by the same dyadic bound, and the
sum over the progression diverges. The Gaussian normalization in the
Poisson transformation, with Gauss sum of absolute value $\sqrt q$,
is given in Dirichlet theta transforms.
The weighted selection argument is in
quadratic twist selection.
