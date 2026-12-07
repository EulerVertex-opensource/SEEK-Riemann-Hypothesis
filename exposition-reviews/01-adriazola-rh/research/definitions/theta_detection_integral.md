---
type: definition
title: "Definition (theta integrals detecting zeros)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 6.1, p. 11"
depends_on: []
tags: [part1_analytic]
---
For $j=0,1$ and a sequence $c(n)$ of modulus at most one, put

$$
w_j(y)=y^j e^{-\pi y^2},\qquad
\theta_{j,c}(u)=u^{1/2}\sum_{n\ge1}c(n)w_j(nu),\qquad
G_j(s)=\tfrac12\pi^{-(s+j)/2}\Gamma((s+j)/2).
$$

Thus $G_j$ is the Mellin transform of $w_j$. Let $\chi$ be primitive and
nonprincipal of conductor $q$ and parity $j$. Suppress $j$ in $\theta$,
write $\mu$ for the M\"obius function, and for $T\ge\sqrt q$ put

$$
J(\chi,T)=\int_{1/T}^{\infty}
(|\theta_\chi(u)|+|\theta_{\mu\chi}(u)|)\frac{du}{u},\qquad
M_T(s)=\int_{1/T}^{\infty}\theta_{\mu\chi}(u)u^{s-1/2}\frac{du}{u}.
$$
