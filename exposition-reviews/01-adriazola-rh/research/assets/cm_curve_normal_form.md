---
type: lemma
title: "Normal form of the CM theta function at a nonsplit prime"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.1, pp. 57-58"
depends_on: []
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
Fix a prime $p$ and a field embedding $j:\mathbb C\hookrightarrow\mathbb C_p$ for the jet calculation. Here $\mathbb C_p$ is the completion of $\overline{\mathbb Q}_p$, $v(p)=1$, and $\mathcal O$ denotes its valuation ring. To apply the calculation to the index or height at $(p,\iota)$, use

$$
j:\mathbb C\xrightarrow{\ \iota\ }\overline{\mathbb Q}_p
\lhook\joinrel\longrightarrow\mathbb C_p.
$$
The last arrow is isometric. Thus $|j(x)|=|\iota(x)|$ for every complex coefficient $x$, and the lattice coefficient ring is $j^{-1}(\mathcal O)\subset\mathbb C$. The second test form in the height comparison uses $j\circ\mathrm{conj}$ with the same twist. For the nonsplit calculation put

$$
(\pi,q,i_0)=
\begin{cases}
(p,p^2,p+1)&p\text{ inert in } K,\\
(\sqrt{-d},p,2)&p=d,
\end{cases}
\qquad \rho=\frac{v(\pi)}{q-1},\quad
\gamma=\frac1{p-1}-\rho .
$$
These two local constants differ from the total prime gain in Theorem A.
Write $\tau_e=u(-p^e)\tau$ and let $I^\circ$ consist of the odd exponents at inert primes and all nonnegative exponents at $p=d$.

Let $\theta(0)=1$ be the translated CM theta function and $g=-\log\theta$. Assume the CM inputs: in the local
series ring, $T=z+\cdots$ is a generator whose degrees are $1\bmod(q-1)$.
The endomorphism $T(\pi z)$ is an integral series in $T$ with linear term
$\pi T$, a unit coefficient $b_1$ at $T^q$, and remaining degrees
$1\bmod(q-1)$. Moreover,

$$
qg(z)-g(\pi z)\in\pi\mathcal O[[T]],\qquad
\exp\!\big(\zeta^{-(p+1)}g(\zeta z)-g(z)\big)\in\mathcal O[[T]]
\quad(\zeta^{q-1}=1).
$$
Then with $\varpi^{q-1}=-\pi/b_1$, $Y(z)=T(\varpi z)/\varpi$, $g^\flat$ the part of $g$ in degrees $\equiv p+1\bmod(q-1)$, $s_0=\varpi^{p+1}/p$ and $\Xi=-g^\flat(\varpi z)/s_0$: $Y$ is integral and $Y\equiv\sum_{j\ge0}z^{q^j}\pmod\pi$; $\theta(\varpi z)=W\exp(s_0\Xi)$ with $W$ integral; $\Xi$ is integral with residue $\lambda Y^{p+1}$ (inert) or $\lambda(Y^2-z^2/2)$ (ramified), for some $\lambda\in\mathcal O$; the exponents that occur are those of $I^\circ$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (the CM inputs are stated in the source concordance):

Choose $\varpi^{q-1}=-\pi/b_1$ and set $Y(z)=T(\varpi z)/\varpi$.
In the endomorphism series the term of degree $1+j(q-1)$, divided by
$\pi\varpi$ after rescaling, has a factor $\varpi^{j(q-1)}/\pi$.
For $j\ge2$ this belongs to $\pi\mathcal O$. Hence

$$
\pi^{-1}Y(\pi z)=Y-Y^q+\pi E(Y),\qquad E\in z^2\mathcal O[[z]] .
$$
For $n\ge2$ the coefficient of degree $n$ determines $[z^n]Y$ from lower coefficients by division by $1-\pi^{n-1}$, a unit. Induction proves integrality. Reducing the identity gives $Y-Y^q=z$, hence
$Y\equiv\sum_{j\ge0}z^{q^j}\pmod{\pi}$ by iteration in increasing degree.

Let $g^\flat$ select the degrees $p+1\bmod(q-1)$ of $g$, and put
$s_0=\varpi^{p+1}/p$, $\Xi=-g^\flat(\varpi z)/s_0$.
Averaging over $\zeta^{q-1}=1$ expresses
$\exp(g^\flat-g)^{q-1}$ as the product of the integral exponentials above.
Since $q-1$ is a unit and the constant term is one, successive coefficient comparison gives $\exp(g^\flat-g)\in\mathcal O[[T]]$.
Rescaling in $z$ replaces $T$ by $\varpi Y$, so
$\theta(\varpi z)=W\exp(s_0\Xi)$ with $W$ integral.

Project the logarithmic identity to degrees $i_0\bmod(q-1)$.
The projection of the term in $\mathcal O[[T]]$ is $aT^{i_0}+T^{i_0+q-1}H(T)$ with $a,H$ integral. After scaling and division by $-qs_0$, the term of order $i_0$ is multiplied by the unit $-\pi\varpi^{i_0}/(qs_0)$ and the tail has the extra factor $\varpi^{q-1}$. Thus for some $\lambda\in\mathcal O$,

$$
(1-\pi^n/q)[z^n]\Xi-\lambda[z^n]Y^{i_0}\in\pi\mathcal O
\quad(n\ge0).
$$
Below $i_0$ the exponent is zero. For $n>2$, $\pi^n/q\in\pi\mathcal O$.
At $p=d,n=2$, the multiplier is $2$ because $\pi^2=-p$.
Consequently $\Xi$ is integral and its residue is
$\lambda Y^{p+1}$ in the inert case and $\lambda(Y^2-z^2/2)$ in the ramified case.
Here $p$ is odd. In the inert case $Y^{p+1}$ is the product of
$\sum_{j\ {\rm even}}z^{p^j}$ and $\sum_{j\ {\rm odd}}z^{p^j}$ modulo $\pi$.
An even and an odd index have difference $e$ odd and smaller index $j$.
Their monomial is $(z^{p^e}z)^{p^j}$. In the ramified case order the two indices in $Y^2$.
Off-diagonal terms have coefficient $2\lambda$ and diagonal terms have coefficient $\lambda$, except in degree two where the coefficient is $\lambda/2$.
This gives the advertised exponents $I^\circ$, including $e=0$ at $p=d$.
