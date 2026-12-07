---
type: lemma
title: "Integral character descent for odd cocycles"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.5, \"Integral character descent\", p. 81"
depends_on: [stickelberger_cocycle_annihilation, bernoulli_floor_congruence]
uses_definitions: []
tags: [appendix, appendix_d_finite]
---
Write $C=q_1d$, $Y=C+t+3$ and $G_F=\operatorname{Gal}(\overline{\mathbb Q}/F)$.
Let $\chi_\ell$ be the cyclotomic character and $c$ a fixed complex conjugation.
For a finite extension of $\mathbb Q_\ell$ with integer ring $\mathcal O$ put
$A_n=\mathcal O/\ell^n\mathcal O$.
We use the integral valuation $v_{\mathcal O}$ with $v_{\mathcal O}(\pi)=1$.
The module $Z_e(E,n)$ consists of continuous cocycles for $A_n(-e)$
which vanish on inertia away from $\ell$. For $e>0$ they satisfy
$z(cgc^{-1})=-z(g)$ and vanish on the kernel of $\chi_\ell$ in every
decomposition group above $\ell$. For $e=0$ they vanish on inertia
above $\ell$ as well and there is no parity requirement. These are
cocycles before quotienting by coboundaries. We establish the uniform bound in Appendix D using ordinary
cyclotomic class groups at small primes and the refined Coates--Sinnott
theorem at large primes.

Let $1\le e<t$, with $H=(\mathbb Z/C\mathbb Z)^\times$, $T$ and $X_e=|\det T|\prod_{u\in\{C+1,2C+1\}}(u^e-1)(u^{e+1}-1)$ as in [A common integer from Bernoulli polynomials](bernoulli_floor_congruence.md). Suppose $\mathcal O$ contains the roots of unity of order $\exp H$. Then $B_e=16|H|X_e^2$ annihilates $Z_e(E,n)$ for all $\ell$, including $\ell=2$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Suppose $\mathcal O$ contains the roots of unity of order
$\exp H$. Choose lifts $\sigma_a\in G_{\mathbb Q}$ for $a\in H$ with
$\sigma_1=1$, and put $\delta(g)=cgc^{-1}g^{-1}$. All conjugates
of $\delta(g)$ belong to $G_{\mathbb Q(\mu_C)}\subset G_E$ and have
trivial cyclotomic character. For $z\in Z_e(E,n)$ set

$$
z_\psi(g)=\sum_{a\in H}\alpha(\sigma_a)\,
z(\sigma_a\delta(g)\sigma_a^{-1}).
$$
The summand does not depend on the choice of lift: replacing $\sigma_a$
by $h\sigma_a$ for $h\in G_{\mathbb Q(\mu_C)}$ multiplies the $z$-value
by $\chi_\ell(h)^{-e}$ and its scalar by $\chi_\ell(h)^e$.
This uses the cocycle identity for conjugation of an element acting
trivially on the coefficient module. Now
$\delta(gg')=\delta(g)\,g\delta(g')g^{-1}$.
Right multiplication permutes the cosets of the lifts, so
$z_\psi(gg')=z_\psi(g)+\alpha(g)^{-1}z_\psi(g')$.
It vanishes at $c$. If $g$ belongs to one of the designated local
sets in $G_{\mathbb Q(\mu_C)}$, both its conjugates by $\sigma_a$
and by $\sigma_a c$ lie in the corresponding local sets of $G_E$,
so their quotient has zero cocycle value. Hence $z_\psi\in V_\psi$.

For $h\in G_E$ orthogonality of the characters gives

$$
\sum_\psi z_\psi(h)=|H|z(\delta(h))
=|H|\{z(chc^{-1})-z(h)\}=-2|H|z(h).
$$
If all odd components vanish, the left side is invariant under
$h\mapsto chc^{-1}$ because each even component is zero at $c$ and
has $\alpha(c)=1$. Consequently $4|H|z=0$.
Applying this fact to $2X_e^2 z$ proves in particular that $B_e=16|H|X_e^2$
annihilates $Z_e(E,n)$ for all $\ell$, including $\ell=2$.
