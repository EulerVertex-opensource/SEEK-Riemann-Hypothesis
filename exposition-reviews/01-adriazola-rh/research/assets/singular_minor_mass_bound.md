---
type: lemma
title: "Mass of singular minors for a positive-type weight"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, eq. (10.12), p. 36"
depends_on: []
uses_definitions: []
tags: [part2_determinant, section10_spreading]
---
Let $\Gamma$ be a finite group, let $\beta:\Gamma\to\mathbb R_{\ge0}$
be of positive type, let $q$ be the residue field size and let $\pi$
be a representation of $\Gamma$ in $\mathrm{GL}_r(\mathbb F_q)$.
Suppose all stabilizers of nonzero columns of either of the
two injective frame maps $A_0,A_1:\mathbb F_q^j\to\mathbb F_q^r$
(with the action on the second frame contragredient) have
$\beta$-mass at most $Y_0$.
Then

$$
q\sum_{\det(A_1^t\pi(g)A_0)=0}\beta(g)
\le 2\sum_{\Gamma}\beta(g)+q^{j+r/2}Y_0 . \tag{10.12}
$$
## Proof

To verify this, take vectors $u_g$ realizing positive type,
$\langle u_a,u_b\rangle=\beta(a^{-1}b)$, and the delta and
Fourier orthonormal bases of $\ell^2(\mathbb F_q^r)$.
The squared norm of
$\sum_a\delta_{\pi(a)z}\otimes u_a$ is $|\Gamma|$ times
the stabilizer mass of $z$. The same identity in the Fourier
basis at $\pi(a)^{-t}v$ holds for the dual stabilizer.
The cross inner product is
$|\Gamma|q^{-r/2}\sum_g\psi(v^t\pi(g)z)\beta(g)$
for a nontrivial additive character $\psi$, with the Fourier
sign chosen accordingly. Cauchy--Schwarz bounds its real part,
so the weighted character sum has real part at most
$q^{r/2}Y_0$ for $v=A_1 y,z=A_0 x'$, both nonzero
parameter vectors. For $Z_g=A_1^t\pi(g)A_0$, additive
orthogonality gives
$\sum_{y\in\mathbb F_q^j}\mathbb E_{x'\in\mathbb F_q^j}
\psi(y^t Z_g x')=|\ker Z_g^t|$, at least $q$ if
$Z_g$ is singular. Since $\beta(g)\ge0$, multiply this pointwise lower bound by
$\beta(g)$ and sum. The
axes $y=0$ and $x'=0$ cost at most twice the total mass;
the remaining pairs cost at most $q^{j+r/2}Y_0$.
This proves (10.12). The weight in the application is a squared
Hilbert--Schmidt norm, so it satisfies the pointwise sign condition.
