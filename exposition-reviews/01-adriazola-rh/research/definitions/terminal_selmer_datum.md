---
type: definition
title: "Definition (Selmer datum for the terminal estimate)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Appendix G.2, p. 105"
depends_on: []
tags: [appendix, appendix_g_selmer]
---
**Setting (Appendix G.1).** Let $O$ be the integer ring of a finite extension of $\mathbb Q_\ell$, with uniformizer
$\pi$ and residue field $k$. Write $v(\ell)=1$, and use $\lambda_O$ for ordinary
composition length. The normalized length is $\lambda_O/v_\pi(\ell)$.
We first explain how the auxiliary primes for several lattices can be chosen by a
single descent, and then construct the polynomials governing the finite-level lengths.
Throughout this subsection the finite-level modules consist of cocycles satisfying
the specified linear relations. Passing to a quotient by coboundaries in the
middle of the argument would change the lengths.

Fix a torsion level $\ell^M$, and put $e=v_\pi(\ell^M)$.
For a finite family of lattices of ranks $n_i$, write $Z_{i,h}(J)$ for the
cocycles modulo $\pi^h$ unramified outside the designated places and $J\cup\bar J$,
satisfying the original relations and the following new conditions.
At each $w\in J$ fix a tame inertia generator $\gamma_w$, a Frobenius
$\phi_w$ and a slope $s_{i,w}\in O$. Require

$$
z(\gamma_w)=s_{i,w}z(\phi_w),\qquad
z(\gamma_w^{-c})=s_{i,w}z(\phi_w^{-c}),\qquad
g^{-c}=(cgc^{-1})^{-1}
$$

for the chosen complex conjugation $c$. Take the auxiliary primes and conjugates
off the old ramification, distinct from one another, and prime to $\ell$.
At a prospective new prime $w$, let $C_{i,h}$ allow ramification at $w,\bar w$
without imposing either new relation. The maps $A,B$ evaluate a cocycle on the
two indicated inertia and Frobenius elements, respectively. Here $d=2n_i$.

Here $\rho:G_E\to\mathrm{GL}_n(O)$ is the continuous action on the lattice $T=O^n$, and $J$ is a set of auxiliary primes with distinguished first prime $w_0$ (zero slope). An auxiliary prime is *allowable* for datum $i$ if the auxiliary data extend to it with arbitrary slope for $i$ and zero slope for every other datum (Proposition G.2). The set $J$ is *terminal* if $B(Z_{i,j}(J))\subseteq A(C_{i,j})$ for every allowable prime, index $i$ and level $1\le j\le e$ (the terminal inclusion produced by Proposition G.2).

**Datum for the terminal estimate (Appendix G.2).** We give the length estimate used in §G.1
for a Selmer datum satisfying the following hypotheses. Write $T=O^n$,
$G=G_E$ for a CM field $E$, and $S$ for a finite set containing the primes over $\ell$, outside which $\rho$ is unramified. Fix the torsion level $M$ and take $N>M$. Fix the common element $g_0$ in inertia at a bad place away from $\ell$ and a common open neighborhood imposing the prescribed congruences there. At each $v\mid\ell$
specify a finite free lattice $Z_v$ of local integral cocycles containing
the coboundaries. Impose on the torsion cocycles all the homogeneous
linear relations among evaluations valid on $Z_v$. Require

$$
\sum_{v\mid\ell}\operatorname{rank} Z_v
\leq (\#\{v\mid\ell\}+r_2(E))n .
$$

Assume $\rho(G)$ spans $M_n(O)$ over $O$. Suppose there is
$\sigma$ in inertia at a prime of $S$ away from $\ell$ such that
$\rho(\sigma)=\rho(\sigma^{-c})=\xi I$, with $\xi^2-1$ a unit.
Add the normalization $z(\sigma)=0$ to the global cocycles.
For $W=T/\pi^j$, let $W^*=\operatorname{Hom}(W,\mu_{\ell^\infty})$
be the Tate dual with the contragredient action and let $W^{*c}$ carry
the action pulled back by $g\mapsto g^c=cgc^{-1}$. In additive
notation for characters, scalars in $O$ act by precomposition.
Define $G_T=\sup_j\lambda_O\operatorname{Hom}_G(W,W^{*c})$.
For $v\nmid\ell$ let $b_v$ be the supremum over $j$ of the positive
part of $\lambda_O C_v(W)-\lambda_O W$, where $C_v(W)$ consists of
restrictions to $G_{E_v}$ of all continuous global cocycles with values
in $W$ and unrestricted ramification. Put $L_T=\sum_{v\in S,\ v\nmid\ell} b_v$.
Suprema over all nonzero scalar ideals give the same definitions.
The argument presumes finiteness of these terms as in the datum.
