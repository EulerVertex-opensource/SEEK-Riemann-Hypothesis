---
type: lemma
title: "Root-of-unity specialization simultaneously for all powers"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.1, \"Powers of one character\", pp. 76-77"
depends_on: [root_of_unity_specialization]
uses_definitions: []
tags: [appendix, appendix_d_finite]
---
In the setting of the common root-of-unity point, suppose $v(P_i(x_i))\le\beta_i<\infty$ and fix $m\ge1$. There are roots of unity $\zeta_a$ of $\ell$-power order such that for every $1\le j\le m$

$$
v(\zeta_a-1)\le u/m,\qquad
v\bigl(P_i((\zeta_a^j-1)_a)\bigr)\le v(P_i(x_i))+\epsilon .
$$
If $u<1$, then also $v(\zeta_a^j-1)\le u$, so every required power has nontrivial inertia.

## Proof

Suppose instead that $v(P_i(x_i))\le\beta_i<\infty$, and fix
$m\ge1$. Apply the preceding argument to the polynomials

$$
P_{i,j}(Y)=P_i\bigl(((1+Y_a)^j-1)_a\bigr),\qquad 1\le j\le m .
$$
For each original coordinate $x$, the monic polynomial
$(1+Y)^j-(1+x)$ has $j$ integral roots whose product is
$\pm x$. At least one has valuation $\ge u/j\ge u/m$.
Use this preimage for the starting point of $P_{i,j}$, the radius
$u/m$, and the bound $m\sum_i\beta_i$.
The same tuple of roots now satisfies, for every $1\le j\le m$,

$$
v(\zeta_a-1)\le u/m,\qquad
 v\bigl(P_i((\zeta_a^j-1)_a)\bigr)\le v(P_i(x_i))+\epsilon .
$$
If $u<1$, a root of order $\ell^h$ so chosen cannot have order
dividing $j$, since otherwise
$v(\zeta_a-1)=1/\varphi(\ell^h)\ge1/j>u/m$.
Consequently
$v(\zeta_a^j-1)=\ell^{v(j)}v(\zeta_a-1)\le j\,u/m\le u$,
where $v(j)=v_\ell(j)$. This gives nontrivial inertia for every
one of the required powers.
