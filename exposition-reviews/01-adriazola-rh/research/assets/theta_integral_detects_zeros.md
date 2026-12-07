---
type: lemma
title: "A zero in the box forces a large theta integral"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma 6.2, p. 11"
depends_on: []
uses_definitions: [theta_detection_integral]
tags: [part1_analytic]
---
Let $1/2<\beta<1$, $H\ge0$, $\delta=(\beta-1/2)/9$, and let $\chi$ be primitive and nonprincipal of conductor $q$ and parity $j$.
For $T\ge\sqrt q$ above a threshold depending only on $\delta,H$, a zero $s$ of
$L(s,\chi)$ in the box of Proposition 6.1 implies
$J(\chi,T)>T^{2\delta}$.

## Proof

For $\Re s>1$, termwise integration gives the Mellin transform
$G_j(s)L(s,\chi)$ of $\theta_\chi$ at $s-1/2$. Poisson summation for
the primitive character gives
$|\theta_\chi(u)|=|\theta_{\bar\chi}(1/(qu))|$.
The weight $w_j$ is real, so $|\theta_{\bar\chi}|=|\theta_\chi|$.
Gaussian decay at infinity therefore gives rapid decay at zero and
continues the Mellin integral to every $s$. Splitting at $q^{-1/2}$
and substituting $u\mapsto1/(qu)$ in the lower integral gives,
on $\Re s=1/2$,

$$
|G_j(s)L(s,\chi)|\le 2\int_{q^{-1/2}}^\infty|\theta_\chi(u)|\frac{du}{u}
\le2J(\chi,T),\qquad |M_T(s)|\le J(\chi,T).
$$
On $\Re s=2$, absolute convergence identifies the full Mellin transform
for $\mu\chi$ with $G_j(s)/L(s,\chi)$. For $0<u\le1$ the Gaussian
sum gives $|\theta_{\mu\chi}(u)|\ll u^{-1/2}$, so truncation at $1/T$
costs $O(T^{-1})$ uniformly in $\chi$ and $\Im s$. The Dirichlet
series bounds $L(2+it,\chi)$ uniformly, and the Mellin integral for
$w_j$ bounds $G_j$ throughout $1/2\le\Re s\le2$. Thus

$$
F_T(s)=G_j(s)L(s,\chi)M_T(s)-G_j(s)^2
$$
is $O(T^{-1})$ on $\Re s=2$. If $J(\chi,T)\le T^{2\delta}$, the
bounds on $\Re s=1/2$ give $F_T(s)\ll T^{4\delta}$ on that line. For fixed
$\chi,T$ the Mellin integrals give a bounded holomorphic function on
the strip, continuous on its boundary. The three-lines theorem [brown, Lemma 4.6] now gives,
for $\beta\le\Re s\le1$,

$$
|F_T(s)|\ll T^{4\delta(1-\omega)-\omega}\le T^{-2\delta},\qquad
\omega=\frac{\Re s-1/2}{3/2}\ge6\delta .
$$
At a zero of $L(s,\chi)$ we have $|G_j(s)|^2\ll T^{-2\delta}$.
For $j=0,1$, the gamma factor has a positive lower bound in modulus
on $1/2\le\Re s\le1$, $|\Im s|\le H$, a contradiction for large $T$.
The Euler product excludes zeros for $\Re s>1$.
