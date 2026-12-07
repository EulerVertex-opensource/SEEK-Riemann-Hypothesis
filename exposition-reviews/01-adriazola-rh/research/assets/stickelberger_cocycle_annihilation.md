---
type: lemma
title: "Annihilation of character cocycles by Stickelberger reciprocity"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.5, \"Annihilation by classical Stickelberger reciprocity\", pp. 80-81"
depends_on: [bernoulli_floor_congruence]
uses_definitions: []
tags: [appendix, appendix_d_finite]
---
For each $\psi:H\to\mathcal O^\times$ write $\alpha=\chi_\ell^e\psi$,
inflating $\psi$ to $G_{\mathbb Q}$. Let $V_\psi$ be the continuous
cocycles on $G_{\mathbb Q}$ for $\alpha^{-1}$ with values in $A_n$
which vanish at $c$ and at those elements of $G_{\mathbb Q(\mu_C)}$
lying in inertia away from $\ell$ or in a decomposition group at
$\ell$ with trivial cyclotomic character. Suppose $\alpha(c)=-1$. Then $2X_e^2V_\psi=0$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (cites [washington, Thm. 6.10] for Stickelberger's theorem):

We claim $2X_e^2 V_\psi=0$. We may take $n\ge1$.
Set $F=C\ell^n$, $K'=\mathbb Q(\mu_F)$, and choose
$u\in\{1+C,1+2C\}$ coprime to $\ell$.
If $z\in V_\psi$, the restriction $z|_{G_{K'}}$ is a homomorphism:
$\alpha$ is trivial on $G_{K'}$ modulo $\ell^n$. It vanishes on
inertia outside $\ell$. At a place above $\ell$, choose $\tau$ in
local inertia with $\chi_\ell(\tau)=u$. This is possible because the
local $\ell$-power cyclotomic extension is totally ramified with full
group $\mathbb Z_\ell^\times$. Inertia fixes prime-to-$\ell$ roots of
unity and $u\equiv1\bmod C$, hence $\psi(\tau)=1$.
If $h$ belongs to the local decomposition subgroup of $G_{K'}$,
then the commutator $\tau h\tau^{-1}h^{-1}$ has cyclotomic character one
and fixes $\mu_C$. Its $z$-value is zero by the stated local condition;
the cocycle rule evaluates that value as $(u^{-e}-1)z(h)$ in $A_n$.
It follows that $y=(u^e-1)z|_{G_{K'}}$ factors by global reciprocity
through the ordinary class group $\operatorname{Cl}(K')$.
No archimedean modulus occurs because $K'$ is totally imaginary.

Put $\theta_F=\sum_{b\in(\mathbb Z/F)^\times}(b/F)\sigma_b^{-1}$,
where $0<b<F$ and $\sigma_b$ raises roots of unity to the $b$th power.
The classical Stickelberger theorem annihilates $\operatorname{Cl}(K')$
by the integral group-ring element

$$
(u-\sigma_u)\theta_F=\sum_{b\in(\mathbb Z/F)^\times}
\lfloor ub/F\rfloor\,\sigma_b^{-1}
$$
(L. C. Washington, Introduction to Cyclotomic Fields, 2nd ed.,
Thm. 6.10 [washington]). The extension is abelian over $\mathbb Q$ and $(u,F)=1$,
as required by that theorem. Conjugation by a lift of $\sigma_b^{-1}$
on $G_{K'}$ multiplies the value under $y$ by $b^e\psi(b)$ in $A_n$;
this is the cocycle identity and the fact that the conjugated element
acts trivially. Reciprocity is equivariant for field automorphisms.
Consequently $U_n y=0$, where $U_n$ denotes the sum of
$\lfloor ub/F\rfloor b^e\psi(b)$ over the units modulo $F$.

Write $T_i$ for the full floor sum at modulus $C\ell^i$. Terms divisible
by $\ell$ give $\ell^e\psi(\ell)T_{n-1}$; terms noncoprime to $C$ vanish.
Thus $U_n=T_n-\ell^e\psi(\ell)T_{n-1}$. Apply the Bernoulli congruence
at $m=\ell^n$ and $\ell^{n-1}$ with the same $w$. Since $e\ge1$ it gives

$$
2wU_n\equiv(1-\ell^e\psi(\ell))(u^{e+1}-1)X_e\pmod{\ell^n}.
$$
The first factor on the right is a unit. Hence
$(u^{e+1}-1)X_e(u^e-1)z|_{G_{K'}}=0$. Since
$(u^{e+1}-1)(u^e-1)\mid X_e$, the cocycle $X_e^2 z$ is zero
on $G_{K'}$. It therefore descends to the abelian group
$\operatorname{Gal}(K'/\mathbb Q)$. Comparing its values on $gc$ and
$cg$, using $z(c)=0$ and $\alpha(c)=-1$, gives $2 X_e^2z=0$.
