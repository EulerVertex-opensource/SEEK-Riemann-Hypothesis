---
type: proposition
title: "Terminal Selmer length estimate"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.2, \"Controlling the dual at a terminal set\", pp. 106-107"
depends_on: [selmer_dual_comparison, allowable_prime_existence]
uses_definitions: [terminal_selmer_datum]
tags: [appendix, appendix_g_selmer]
---
For every terminal Selmer datum, $\lambda_OZ_{i,e}(J)\le G_T+L_T$ at the terminal set of auxiliary primes.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Identify the underlying constant group of roots of unity of order dividing
$\ell^M$ with the corresponding subgroup of $\mathbb Q/\mathbb Z$
using a compatible primitive root; all Galois actions retain their
cyclotomic factors. Suppose $z\in Z_{i,j}(J)$ has some value with a unit
coordinate modulo $\pi^j$. On $H$, $z$ and each dual cocycle $y$
are homomorphisms. The span of $z(H)$ is $W$: it is stable under
$\rho(G)$, and $z([g,\sigma])=(1-\xi)z(g)$ since $z(\sigma)=0$.
A vector with a unit coordinate generates $W$ under the full matrix
algebra. The same spanning assertion holds for $z(H^c)$.

For $t\in O$ define the biadditive function

$$
B_t(h,h')= y(h')(t z(h))-y(h^c)(t z(h'^c)),\qquad h,h'\in H .
$$
We show $B_t(h,h)=0$. The restrictions of $y$ to inertia at $w_0$ and
$\bar w_0$ are zero: the dual of the unramified condition there is
unramified, and inertia acts trivially. The same holds for $z$ by the
zero tie. Their values at $\gamma_0 h$ and $(\gamma_0h)^c$ therefore
coincide with those at $h,h^c$. Choose a new auxiliary prime as in the
preceding construction, with Frobenius $\phi$ sufficiently close to
$\gamma_0h$ that these values of $y,z$ and their conjugates agree.
They are locally constant. Both $\phi$ and $\phi^c$ act trivially
on $W,W^*$. The terminal inclusion produces a cocycle $z'$ allowed to
ramify at this new pair with

$$
z'(\gamma)=z(\phi),\qquad z'(\gamma^{-c})=z(\phi^{-c})=-z(\phi^c).
$$
The sum of the local invariants of the global cup product of $tz'$ and
$y$ vanishes. At old places the classes are orthogonal by construction;
away from the new pair and the old places both are unramified. At the
new pair the dual class is unramified. For trivial action the local
pairing of a cocycle and an unramified dual class evaluates the latter
on Frobenius against the value of the former on normalized tame inertia
(up to a common sign from the cup-product order). In detail, cup
product followed by the tame residue contracts the restriction to
$\operatorname{Hom}(I^{\rm tame},W)$ with the unramified Frobenius
value; the normalization sends the tame generator acting on a
$q$th root of a uniformizer by the chosen primitive $q$th root to
$1$. For a cyclic summand of order $m\mid\ell^M$, identify it locally with $\mu_m$ using the compatible root. A Kummer class of $a\in E_w^\times$ has tame value $v_w(a)\bmod m$ in this normalization: the Kummer extension of a unit is unramified since $m$ is prime to the residue characteristic. Pairing with an unramified character evaluates that character on the local Artin symbol of $a$, hence on $v_w(a)$ times Frobenius. Additivity over the cyclic summands gives the assertion for $W$. At the conjugate place the normalized generator is the inverse
conjugate because $c$ inverts roots of unity. Replacing the two normalized
generators by $\gamma,\gamma^{-c}$ multiplies both evaluations by the
same unit modulo $\ell^M$. Thus the vanishing reads
$y(\phi)(t z(\phi))-y(\phi^c)(t z(\phi^c))=0$, as claimed.

Polarizing gives $B_t(h,h')+B_t(h',h)=0$. Conjugate its first argument
by $\sigma$. The two transformation rules are

$$
B_t(\sigma h\sigma^{-1},h')=B_{\xi t}(h,h'),\qquad
B_t(h',\sigma h\sigma^{-1})=B_{\xi^{-1} t}(h',h).
$$
Indeed $\sigma$ and $\sigma^c$ have opposite scalar actions on $W$,
and the dual actions invert these scalars. Substituting $\xi t$ in
the polarized identity with conjugated argument and subtracting the
original identity gives $B_{(\xi^2-1)t}(h,h')=0$. Thus $B_t=0$ for all $t$.

The assignment $z(h)\mapsto y(h^c)$ extends uniquely to an
$O$-linear map $\eta_y:W\to W^{*c}$. To see well-definedness, take a
relation $\sum_j a_j z(h_j)=0$. Evaluating
$\sum_j a_j y(h_j^c)$ on $t z(h'^c)$ gives zero for all $h',t$, by
$B_{a_jt}(h_j,h')=0$. These vectors span $W$ additively, including
all their scalar multiples. Conjugating $h$ by $g\in G$ gives
$\eta_y(\rho(g)z(h))=g^c\cdot y(h^c)$ since $H$ acts trivially
on both modules. Hence $\eta_y$ is equivariant. Coboundaries vanish
on $H$, so this is a linear map on dual classes. If $\eta_y=0$,
$y$ vanishes on $H$. Normalize $y(\sigma)=0$ by its unique
coboundary since $\xi^{-1}-1$ is a unit. Then
$y([g,\sigma])=(1-\xi^{-1})y(g)$ shows $y=0$.
Consequently $\lambda_O Y\leq G_T$ whenever such a $z$ exists.

Finally let $j$ be the largest exponent of the cyclic submodules of
the tied module at level $e$ (so these cyclic orders are $\pi^j$).
If $j=0$ the module is zero. Otherwise every value of every such cocycle
is in $\pi^{e-j}W_e$, for $W_e=T/\pi^e$. Identify $T/\pi^j$ with
this submodule by multiplication by $\pi^{e-j}$. Dividing values in
this identification embeds the top-level module in $Z_{i,j}(J)$:
all equations are homogeneous over $O$ and all inertia restrictions
are preserved. A cocycle of maximal order yields a unit coordinate
somewhere. The terminal inclusion was obtained for every level.
Applying the preceding argument at $j$ now gives
$\lambda_O Z_{i,e}(J)\leq G_T+L_T$ for every datum.
This closes the terminal estimate for the indicated Selmer data.
