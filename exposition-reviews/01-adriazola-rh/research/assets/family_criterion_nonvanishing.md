---
type: theorem
title: "Family criterion for nonvanishing"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Theorem 7.1, pp. 12-13"
depends_on: [quadratic_twist_zero_free_box, transform_and_residues, one_sided_landau_criterion]
uses_definitions: [smoothed_prime_remainder, regularized_log_derivative_average]
tags: [part1_analytic]
---
Let $8\mid Q$, $Q>0$, and let $d_0$ be prime to $Q$ with $d_0\equiv7\bmod 8$. Fix $\beta>1/2$. Suppose that for each prime $d\equiv d_0\bmod Q$ there exists $Y_d$ such that

$$
R_{d,Q}(y)\le y^{\beta-1}\qquad(y\ge Y_d).
$$
Then for every character $\psi$ modulo $Q$ and every $\rho\ne1$ with $\Re\rho>\beta$, one has $L(\rho,\psi)\ne0$.

## Proof

Fix $\rho$ with $\Re\rho>\beta$, $\rho\ne1$. Apply Proposition 6.1 with $H=|\Im\rho|$. It gives a prime $d\equiv d_0\bmod Q$ for which $n_{Q,d}$ vanishes throughout $\Re s\ge\beta$, $|\Im s|\le H$. In particular $(d,Q)=1$ and $d\equiv7\bmod 8$. For this $d$ the assumed bound gives $E(v)=R_{d,Q}(e^v)\le e^{(\beta-1)v}$ whenever $e^v\ge Y_d$.

For real $\beta<u<1$, formula (5.2) now gives residue $n_Q(u)/[\varphi(Q)u(1-u)]\ge0$. The transform is regular at $1$. For $u>\max(1,\beta)$ the untwisted factors are also nonzero, so the residue is zero. Lemma 5.2 therefore gives holomorphy in $\Re s>\beta$. At $\rho$ the residue vanishes, and $n_{Q,d}(\rho)=0$ by the choice of $H$. Thus (5.2) gives $n_Q(\rho)=0$. This is a sum of nonnegative orders, so $D_\psi(\rho)\ne0$ for every $\psi\bmod Q$. As $\rho\ne1$, the same holds for $L(\rho,\psi)$.
