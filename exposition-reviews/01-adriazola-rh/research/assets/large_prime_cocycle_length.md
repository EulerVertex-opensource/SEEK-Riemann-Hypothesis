---
type: lemma
title: "Length bound at large primes by global duality"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.5, \"A length bound at large primes by global duality\", pp. 82-83"
depends_on: [bernoulli_floor_congruence]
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

For $\ell>Y^2$ and $e>0$, $\operatorname{length}_{\mathbb Z_\ell}Z_e(E,n)\le v_\ell(\det T)\le v_\ell(X_e)$, and for a general coefficient ring $\mathcal O$ the length is at most $v_{\mathcal O}(X_e)$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (Poitou–Tate duality and localization [milneADT]; refined Coates–Sinnott theorem [gp, Thm. 6.11]; Ferrero–Washington [fw]):

Fix $\ell>Y^2$ and $e>0$, and set $j=e+1$, $\varepsilon=(-1)^j$.
First take $\mathcal O=\mathbb Z_\ell$. Let $S_0$ consist of the
$\ell$-adic and archimedean places of $E$.
Write $M_n=\mathbb Z/\ell^n(-e)$ and $M_n^D=\mathbb Z/\ell^n(j)$
for its Cartier dual. Passage to cohomology gives an injection

$$
Z_e(E,n)\lhook\joinrel\longrightarrow
\ker\left[H^1(G_{E,S_0},M_n)\longrightarrow
\bigoplus_{v\mid\ell}H^1(E_v,M_n)\right]^{c=\varepsilon}.
$$
Indeed coboundaries are invariant under precomposition by
$g\mapsto cgc^{-1}$, whereas our cocycles change sign, and $2$
is invertible. The inertia conditions give descent to $G_{E,S_0}$
because the coefficient action is unramified away from $\ell$.
The natural action of $c$ on cohomology includes its action
$(-1)^e$ on coefficients, yielding the displayed parity. At
$v\mid\ell$ a cocycle factors through the image of $\chi_\ell$ by
the local vanishing condition. This image is $\mathbb Z_\ell^\times$
because $E_v$ is unramified over $\mathbb Q_\ell$ ($\ell>C$).
On this abelian group, commutation with an element $b$ for which
$b^{-e}-1$ is a unit makes every cocycle a coboundary: equating
$z(bg)$ and $z(gb)$ gives $(b^{-e}-1)z(g)=(\chi_\ell(g)^{-e}-1)z(b)$.
Such $b$ exists since $0<e<\ell-1$. Complex places contribute zero.

Poitou--Tate duality for finite modules pairs this localization
kernel perfectly with the localization kernel in
$H^2(G_{E,S_0},M_n^D)$; the pairing respects field automorphisms,
so the same sign occurs on the dual. In particular

$$
\operatorname{length}_{\mathbb Z_\ell}Z_e(E,n)
\le \operatorname{length}_{\mathbb Z_\ell}
H^2(G_{E,S_0},\mathbb Z_\ell(j))^{c=\varepsilon}.
$$
Here the integral group surjects onto finite-level $H^2$:
the finite-module groups have $\ell$-cohomological dimension at most
two in this setting, and the finite cohomology groups in the inverse
system satisfy the Mittag--Leffler condition. Applying the sign
idempotent preserves surjectivity.

Let $S$ consist of $\infty$ and the primes of $\mathbb Q$ dividing $C$,
and write $U=\operatorname{Spec}\mathcal O_{E,S}[1/\ell]$.
The integral group just used injects into
$H^2_{\mathrm{\acute et}}(U,\mathbb Z_\ell(j))$. Indeed Galois cohomology
with ramification allowed at $S_0$ computes the cohomology of
$\operatorname{Spec}\mathcal O_E[1/\ell]$ for these coefficients.
By the localization sequence and purity the terms on the left when
the places $v\mid C$ are removed are $H^0(k_v,\mathbb Z_\ell(j-1))$.
They vanish because $|k_v|^{j-1}-1\ne0$.
These uses of finite-module duality and localization are the usual
Poitou--Tate theorem and the localization sequence for an arithmetic
curve (see J.\,S. Milne, Arithmetic Duality Theorems, 2nd ed.,
Parts I and II [milneADT]).

Apply the refined Coates--Sinnott theorem of C. Greither and
C.\,D. Popescu, An equivariant main conjecture in Iwasawa
theory and applications, J. Algebraic Geom., Thm. 6.11 [gp], to
$E/\mathbb Q,S,\ell,j$. This is an abelian CM extension of the
totally real field $\mathbb Q$, $j\ge2$, $S$ contains every ramified
prime, and $\ell$ is odd. The required $\mu$-invariant vanishes by
the Ferrero--Washington theorem [fw] since $E(\mu_\ell)$ is abelian over
$\mathbb Q$. Further, $H^1_{\mathrm{\acute et}}(U,\mathbb Z_\ell(j))$
has zero $\ell$-torsion by the coefficient exact sequence: already
$H^0(E,\mathbb Z/\ell(j))=0$ because $0<j<\ell-1$ and local inertia
maps onto $(\mathbb Z/\ell)^\times$. The theorem therefore identifies
the zeroth Fitting ideal of the $\varepsilon$-part of $H^2$ with the
ideal generated on that part by $\Theta_{E/\mathbb Q,S}(1-j)$.
Indeed its sign idempotent for this base field is
$(1+(-1)^jc)/2$.

To read its length, extend scalars to the integers $\mathcal R$ of
an unramified splitting field of $\operatorname{Gal}(E/\mathbb Q)$
over $\mathbb Q_\ell$. Such a field suffices since the group order
divides $\varphi(C)<\ell$. Its group ring is a product of copies of
$\mathcal R$. Base change preserves Fitting ideals, and the normalized
length of the extended module equals its original $\mathbb Z_\ell$-length.
Over each discrete valuation ring the valuation of the Fitting
generator is the length. Thus the required upper bound is the sum of
the valuations of $L_S(-e,\psi^{-1})$ over the characters of
$\operatorname{Gal}(E/\mathbb Q)$ of sign $\varepsilon$. Inflating
them to $H$ gives exactly the $L$-functions at modulus $C$, since
$S$ removes every prime dividing $C$. For the relevant parity their
values equal the eigenvalues $\lambda_{\psi^{-1}}$ of $T$ divided by
$-2D_r C r$, an $\ell$-adic unit. All other eigenvalues of the
integer matrix $T$ are $\ell$-integral. Consequently

$$
\operatorname{length}_{\mathbb Z_\ell}Z_e(E,n)
\le v_\ell(\det T)\le v_\ell(X_e).
$$
For general $\mathcal O$ the cocycle equations and local and parity
conditions hold coordinatewise in a $\mathbb Z_\ell$-basis of
$\mathcal O$. Hence $Z_e(E,n;\mathcal O)$ is the scalar extension
of $Z_e(E,n;\mathbb Z_\ell)$, and the length bound becomes
$v_{\mathcal O}(X_e)$, including for ramified coefficient rings.
