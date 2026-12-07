---
type: proposition
title: "A simultaneous family of regular twists"
status: draft
source:
  kind: "original"
  location: "sections/fit-twists.tex, lines 239-259 (\\label{prop:fit-twists})"
depends_on: ["denominator_on_original_level", "twist_for_strict_selmer_conditions"]
uses_definitions: ["assumption_galois_columns", "assumption_galois_rows", "assumption_galois_spherical_places", "conv_asymptotic_regime", "conv_ell_adic_normalization", "def_auxiliary_pairs_and_cuts", "def_cyclotomic_field_and_place_sets", "def_denominator_constants", "def_index_of_a_tuple", "def_main_term_and_error_allowance", "def_modulus_prime_and_quadratic_character", "def_pairs_and_rank_one_cuts", "def_value_ratio_r_p", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-fit-twists"]
manuscript_label: "prop:fit-twists"
---

\label{prop:fit-twists}
Suppose the Galois hypotheses above hold. For each
\((\ell,\iota)\) there is one finite-order tame anticyclotomic
character \(\vartheta_\iota\) of weight zero. Its support
\(Q_\iota\) consists of prime-norm places off \(\ell gN\), is
disjoint from its conjugate, and is the support of every
\(\vartheta_\iota^j\), \(1\le j\le m\). The estimate
\eqref{eq:tested-det} holds on \(Z_{j,\vartheta_\iota^j}\) and
every rank-one cut at \(j\). The same choice satisfies
\[
\big|\iota(\mathcal R_P(\vartheta_\iota^j,s)^{-1})\big|_\ell
\le \exp(9c_\ell\log\ell)
\]
for each ramified \(P\) and \(s=\pm1\).
For every finite set \(T\) of rational primes,
\[
\sum_{\ell\in T}B_\ell\log\ell\le B_0,\qquad
9\sum_{\ell\in T}c_\ell\log\ell\le x^{999},
\qquad B_0=\frac{\calB}{mk}.
\]

## Proof

*Transcribed from the manuscript text that proves this result (sections/fit-twists.tex lines 1420-2064); the manuscript has no proof environment for it.*

For every \(1\le j\le m\), \(\eta=\vartheta_\iota^j\) has exact
tame support \(Q_\iota\) and satisfies the strict Selmer length bound
for every row. Proposition~\ref{prop:original-level-denominator}
therefore applies to the actual cuts at each power. By
\eqref{eq:fit-measure-ratio}, the same powers satisfy the value
bound with factor \(\exp(9c_\ell\log\ell)\) for both signs of every
ramified pair. This gives the determinant and value estimates
of Proposition~\ref{prop:fit-twists} for a single twist.

\subsection{The uniform odd cocycle bound}
\label{sec:fit-odd-cocycles}

Write \(N_c=dN_1\), \(y=N_c+t+3\), and
\(H=\operatorname{Gal}(\overline{\Q}/\Q(\zeta_{N_c}))\).
We describe the reduction of the bound for the local
conditions of Section~\ref{sec:denominators} to the
rational Dirichlet components.

For \(1\le e<t\) choose a positive integer \(A_e\)
with the following two arithmetic properties. For
every prime \(\ell\), some \(c\equiv1\bmod N_c\)
prime to \(\ell\) has
\((c^e-1)(c^{e+1}-1)\mid A_e\). If
\(\chi\) is a Dirichlet character of modulus \(N_c\)
with \((-1)^e\chi(-1)=-1\), the integer \(A_e\)
satisfies, for \(c\equiv1\bmod N_c\),
\begin{equation}\label{eq:fit-stickelberger-congruence}
(c^{e+1}-1)A_e\equiv
2u_{c,\chi}\sum_{a<N_c m}
\left\lfloor\frac{ca}{N_c m}\right\rfloor a^e\chi(a)
\pmod{mO}
\qquad ((m,c)=1).
\end{equation}
Here \(O\) is a coefficient ring for \(\chi\), and
\(u_{c,\chi}\in O\) is independent of \(m\).

These properties follow from finite convolution and
a Bernoulli polynomial calculation. Set
\[
\begin{gathered}
P(X)=(e+3)!\,N_c^{e+2}B_{e+2}(X/N_c),\\
D_e=(e+3)!(e+2)N_c,\qquad b(X)=P'(X),
\end{gathered}
\]
where \(B_j(X)\) is the Bernoulli polynomial.
Then \(P\in\Z[X]\) by the Bernoulli recurrence,
\(P(X+N_c)-P(X)=D_e X^{e+1}\), and
\(b(X)=D_e N_c^e B_{e+1}(X/N_c)\). With
\(f=N_c m\), telescoping the first difference along
each residue class gives
\[
D_e\sum_{a<f}\chi(a)a^{e+1}
\equiv f\sum_{b_0<N_c}\chi(b_0)b(b_0)\pmod{f^2O}.
\]
The permutation \(a\mapsto ca\bmod f\), expanded
to first order modulo \(f^2\), gives
\[
(c^{e+1}-1)\sum_{a<f}\chi(a)a^{e+1}
\equiv (e+1)c^e f\sum_{a<f}
\left\lfloor\frac{ca}{f}\right\rfloor
a^e\chi(a)\pmod{f^2O}.
\]
Put \(b_1(a)=2b(a)+(-1)^e\mathbf1_{a=1}
+\mathbf1_{a=-1}\) on \((\Z/N_c\Z)^\times\),
using least nonnegative representatives in \(b(a)\).
The integral convolution matrix with entries
\(b_1(v/u)\) has eigenvalue
\(2\sum_{b_0<N_c}\chi(b_0)b(b_0)
+(-1)^e+\chi(-1)\) on the \(\chi\)-vector.
For \((-1)^e\chi(-1)=-1\), the two added terms
cancel and the Bernoulli sum is nonzero by the
Dirichlet functional equation at \(-e\).
In the other parity the Bernoulli sum is zero
and the added terms sum to \(2(-1)^e\).
Thus the determinant \(\Delta_e\) is nonzero.
The adjugate shows that each eigenvalue divides
\(\Delta_e\) in \(O\), since the eigenvector has
coordinate one at the identity. We may take
\[
A_e=|\Delta_e|\prod_{c\in\{N_c+1,\,2N_c+1\}}
(c^e-1)(c^{e+1}-1).
\]
The two choices of \(c\) are coprime, giving the
first property. In the two congruences above multiply
the second by \(D_e\), cancel \(f\), and use the
eigenvalue divisibility to get
\eqref{eq:fit-stickelberger-congruence}. The estimates
\(|B_j|\le j!\) from the Bernoulli recurrence and
\(|B_j(x)|\le3j!\) for \(0\le x\le1\) give
\(\log_2 A_e\le(N_c+e+3)^6\) by the determinant
expansion. Indeed, with \(Y=N_c+e+3\), each
matrix entry is at most \(8Y^{3e+6}\), its
dimension is at most \(Y\), and the two integer
factors together are at most \((2Y)^{4e+2}\).

Let \(\alpha\) be an \((O/\ell^u O)\)-valued cocycle
for \((\epsilon^e\chi)^{-1}\) on \(G_\Q\). Impose
vanishing at complex conjugation, on inertia in
\(H\) away from \(\ell\), and on the intersections
of \(H\cap\ker\epsilon\) with decomposition groups
over \(\ell\). We first show that \(4A_e^2\alpha=0\)
for odd parity. The case \(u=0\) is trivial, so set
\(m_\ell=\ell^u\) with \(u\ge1\), \(M=N_c m_\ell\),
and \(K=\Q(\zeta_M)\). Choose \(c\) prime to
\(\ell\) as in the first property of \(A_e\).
The restriction of \(\alpha\) to \(G_K\) is a
homomorphism unramified outside \(\ell\). At a
place above \(\ell\), take \(\delta\) in inertia
with \(\epsilon(\delta)=c\). This is possible since
the local \(\ell\)-power cyclotomic tower is totally
ramified. The element \(\delta\) fixes
\(\mu_{N_c}\), by the congruence on \(c\) at its
\(\ell\)-part and because the prime-to-\(\ell\)
roots are unramified. For \(g\in G_K\) in this
decomposition group, the commutator of \(\delta\)
and \(g\) is in the prescribed vanishing group
over \(\ell\). The cocycle rule gives both
\(\alpha(\delta g\delta^{-1})=\alpha(g)\) and
\(\alpha(\delta g\delta^{-1})=c^{-e}\alpha(g)\).
Thus \(2(c^e-1)\alpha|_{G_K}\) is unramified
everywhere and vanishes on the decomposition
groups above \(\ell\). The factor \(2\) also kills
the values on any real decomposition groups.

For a prime \(q\equiv1\bmod M\), choose a place
above \(q\) and the multiplicative character
\(\theta\colon \F_q^\times\to\mu_{q-1}\) reducing to
\(a\mapsto a^{-1}\) there. Write
\[
G_j=\sum_{a=1}^{q-1}\theta(a)^j\zeta_q^a,
\qquad 0\le j<q-1 .
\]
With \(\operatorname{ord}_q(q)=1\), these sums have
\(\operatorname{ord}_q(G_j)=j/(q-1)\). In the
expansion in \(\zeta_q-1\), the coefficient of
degree \(i\) reduces to
\(\sum_{a\in\F_q^\times}a^{-j}\binom{a}{i}\).
This is zero for \(i<j\) and nonzero for \(i=j\).
The coefficients lie in the unramified field of
the \((q-1)\)-st roots of unity. Hence the first
term giving the valuation has degree \(j\).
The sums are units away from \(q\). Indeed,
\(G_0=-1\) and, for \(j\ne0\), multiplication by
the sum with character \(\theta^{-j}\) gives \(q\)
times a root of unity.

For \(x\in M^{-1}\Z/\Z\), put \(G(x)=G_{(q-1)\{x\}}\)
and
\[
J_c(x)=\frac{G(x)^cG(-cx)}{G(cx)G(-x)^c}.
\]
Changing \(\zeta_q\) by its \(b\)-th power
multiplies \(G_j\) by \(\theta(b)^{-j}\).
These factors cancel in \(J_c(x)\). The action on
\(\mu_{q-1}\) changes \(x\) by the corresponding
cyclotomic multiplier. Thus \(J_c(x)\) is in \(K\)
and \(\sigma_a J_c(x)=J_c(ax)\) for
\(\sigma_a(\zeta_M)=\zeta_M^a\). At the chosen
place its valuation is
\(D_c(x)=\lfloor c\{x\}\rfloor-\lfloor c\{-x\}\rfloor\).
Apply principal Artin reciprocity over \(K\) to
\(J_c(1/M)\) and \(2(c^e-1)\alpha|_{G_K}\).
The local units contribute zero. If \(\phi\) is
arithmetic Frobenius at the chosen place, its
conjugate at the place translated by
\(\sigma_a^{-1}\) has \(\alpha\)-value
\(a^e\chi(a)\alpha(\phi)\). We obtain
\begin{equation}\label{eq:fit-odd-artin-law}
2(c^e-1)\alpha(\phi)
\sum_{a\in(\Z/M\Z)^\times}D_c(a/M)\,a^e\chi(a)=0 .
\end{equation}
Here the sum in \(O/\ell^u O\) uses least nonnegative
representatives.

Write \(S(f)\) for the floor sum in
\eqref{eq:fit-stickelberger-congruence} with
modulus \(f\). Odd parity makes the sum in
\eqref{eq:fit-odd-artin-law} equal to
\(2(S(M)-\ell^e\chi(\ell)S(M/\ell))\).
The terms with \(a\) nonunit modulo \(N_c\) vanish,
and the terms with \(\ell\mid a\) are precisely
the subtracted sum. Apply
\eqref{eq:fit-stickelberger-congruence} at
\(m_\ell\) and \(m_\ell/\ell\). As \(e\ge1\), the
second congruence can be multiplied by
\(\ell^e\chi(\ell)\) and read modulo \(\ell^u\).
Their difference shows that the sum in
\eqref{eq:fit-odd-artin-law} divides
\((c^{e+1}-1)A_e\) in \(O/\ell^u O\), since
\(1-\ell^e\chi(\ell)\) is a unit.
It follows that \(2A_e^2\alpha(\phi)=0\).
Chebotarev for primes split in \(K\) now gives
\(2A_e^2\alpha|_{G_K}=0\), because the zero set of
this restricted homomorphism is invariant under
Galois conjugation. The resulting cocycle factors
through the abelian group \(\Gal(K/\Q)\). In this
quotient the cocycle rule at complex conjugation,
where the character is \(-1\) and the cocycle
vanishes, gives another factor \(2\). This proves
the component annihilation, including at \(\ell=2\).

To detect the Dirichlet components, suppose
\(\ell>N_c+e+3\), put \(n=v_\ell(A_e)+1\), and
choose a positive \(a\equiv1\bmod N_c\) primitive
modulo \(\ell\). Thus \(a^e-1\) and \(a^{e+1}-1\)
are units modulo \(\ell\). Let \(\gamma\) be
an inertia element above \(\ell\) with
\(\epsilon(\gamma)=a\), and let
\(\lambda=\epsilon^{e+1}\chi\). For a finite set of
rational primes \(T\), write \(Y(T)\) for the
\(\lambda\)-cocycles with values in \(O/\ell^n O\)
that vanish at \(\gamma\) and on inertia in \(H\)
away from \(\ell\) and \(T\).

We use the following reciprocity implication.
Suppose \(z\) belongs to the component, is killed
by \(\ell\), and vanishes on decomposition groups
above the primes of \(T\). If \(q\equiv1\bmod N_c\ell\)
and \(z(\phi_q)\ne0\) at a Frobenius above \(q\),
then every element of \(Y(T\cup\{q\})[\ell]\)
vanishes on inertia at \(q\).

To see this, identify the \(\ell\)-torsion coefficient modules with
\(R=O/\ell O\). The reductions of
\((\epsilon^e\chi)^{-1}\) and \(\lambda\) have
orders prime to \(\ell\), so their images lie in
the coefficient field \(k\subset R\) lifting the
residue field \(k\) of \(O\). The lift is the set
of roots of \(X^{|k|}-X\) in \(R\). If
\(\kappa\in Y(T\cup\{q\})[\ell]\) were ramified
at the chosen place above \(q\), project \(z,\kappa\)
by \(k\)-linear maps from \(R\) to \(k\) preserving
their respective nonzero Frobenius and inertia
values there. The maps respect the coefficient
actions. The cup product of the projected
cocycles has coefficients in \(k(1)\). Over
\(\Q(\zeta_{N_c\ell})\) its local invariants vanish
outside \(q\). At primes above \(T\) this follows
from the vanishing of \(z\), and at \(\ell\)
the inertia-conjugation argument above applies
with \(a^e-1\) invertible. At all other primes both
cocycles are unramified on this field.

The local invariant at the chosen place above
\(q\) is nonzero by local reciprocity. Under the
pairing of an unramified class with a second
class, the invariant is, up to a nonzero
normalizing factor, the value of the first
class on arithmetic Frobenius times the value
of the second on the \(\ell\)-part of tame
inertia. Since the cup product is restricted
from \(\Q\) and \(q\) splits completely, the
invariants at the \(\varphi(N_c\ell)\) places
above \(q\) are equal. Their sum is zero by
global reciprocity, contradicting
\(\ell\nmid\varphi(N_c\ell)\). This proves
vanishing at inertia of the chosen place.
Every other inertia group above \(q\) is conjugate
to it, and the coefficient action is trivial
on that inertia. The cocycle conjugation formula
therefore gives the claimed vanishing at all
places above \(q\).

We next construct the Gauss-sum derivatives. Let \(Q\) be a finite set of primes
\(q\equiv1\bmod aN_c\ell^n\) and let \(p\) be
a prime with \(p\equiv1\bmod N_c\ell^n
\prod_{q\in Q}q\). For a chosen place above \(p\)
there are \(\kappa_S\in Y(\{p\}\cup S)\) for
\(S\subseteq Q\). For \(q\in Q\setminus S\), each
Frobenius value of \(\kappa_S\) above \(q\)
is a value of \(\kappa_{S\cup\{q\}}\) on
inertia at that place. If \(\kappa_\varnothing\)
vanishes on the chosen inertia at \(p\), then in
\(O/\ell^nO\) one has
\begin{equation}\label{eq:fit-odd-derivative-input}
(\lambda(\gamma)-1)
\sum_{b\in(\Z/N_c\ell^n\Z)^\times}
D_a(b/(N_c\ell^n))\,b^e\chi(b)=0 .
\end{equation}
Put \(L=\ell^n\) and \(M_0=N_c L\). Use additive notation
in \(\overline{\Q}^{\times}\) throughout this calculation.
At the chosen place over \(p\), use \(G(x)\) for the Gauss
sum with inverse Teichmüller character of exponent
\((p-1)\{x\}\), where the denominator of \(x\in\Q/\Z\)
divides \(p-1\). Fix a primitive \(p\)-th root in the
additive character. Put
\[
J(x)=aG(x)-G(ax)-aG(-x)+G(-ax).
\]
The expansion in \(\zeta_p-1\) above, with
\(j=(p-1)\{x\}\), gives \(v_p(G(x))=\{x\}\).
Taking the valuation of the four terms gives \(v_p(J(x))=D_a(x)\).
All the Gauss sums are units away from \(p\), by the
product with the opposite character. Changing the additive
character multiplies \(G(x)\) by a value of the multiplicative
character, and this factor cancels in \(J(x)\).
Consequently \(gJ(x)=J(b_g x)\), where \(b_g\) is the
cyclotomic value modulo \(p-1\).
For \(q\in Q\), the element \(\sum_{u\bmod q}J(x+u/q)-J(qx)\)
is torsion. Indeed,
\(\sum_{u\bmod q}\{x+u/q\}=\{qx\}+(q-1)/2\).
Since \(q\nmid a\), multiplication by \(a\) permutes
the shifts. The four contributions \((q-1)/2\), with
coefficients \(a,-1,-a,1\), cancel in the valuation at
the chosen place above \(p\). The same computation holds
at its conjugates by \(gJ(x)=J(b_gx)\), and all other
valuations are zero. The element is thus a unit.
Its complex conjugates all have modulus one in multiplicative
notation, since \(G(x)\) and \(G(-x)\) have the same modulus,
including at the trivial character. All its powers have
bounded degree and bounded monic integral polynomial
coefficients. There are only finitely many such roots,
which proves torsion.
At a place above \(q\), \(J(x+u/q)\) has the same reduction
as \(J(x)\). The extra character values of order \(q\)
reduce to one in the finite Gauss sum.

Choose \(y_x\in\overline{\Q}^{\times}\) with \(L y_x=J(x)\).
Fix a primitive \(L\)-th root in the same algebraic closure
to identify \(\mu_L\) with \(\Z/L\Z\). Define
\[
F_g(x)=(\gamma-g\gamma g^{-1})y_x\in\mu_L .
\]
The elements \(\gamma\) and \(g\gamma g^{-1}\) agree on
the cyclotomic field, so their difference annihilates torsion
and kills \(J(x)\) by its cyclotomic equivariance. Thus \(F_g\) is
independent of the root choices and locally constant in \(g\).
The identity on roots for the product \(g h\) gives
\[
F_{g h}(x)=F_g(x)+\epsilon(g)F_h(b_g^{-1}x).
\]
Also \(F_\gamma=0\). The product relation for \(J\) implies
\(\sum_{u\bmod q}F_g(x+u/q)=F_g(qx)\), since the
corresponding relation among the \(y_x\) holds up to torsion.

For \(q\in Q\) choose a surjective logarithm
\(L_q\colon \F_q^\times\to\Z/L\Z\). For shifts \(d_q\in\Z/L\Z\)
define
\[
\Lambda_S^{d}(F)=
\sum_{b\in(\Z/M_0\Z)^\times} b^e\chi(b)
\sum_{(u_q)\in\prod_{q\in S}\F_q^\times}
\prod_{q\in S}(L_q(u_q)-d_q)\,
F\left(\frac b{M_0}+\sum_{q\in S}\frac{u_q}{q}\right).
\]
Substitution \(x\mapsto c x\) for a unit modulo
\(M_0\prod_{q\in S}q\) changes the prefactor by
\(c^{-e}\chi(c)^{-1}\) and shifts \(d_q\) to \(d_q+L_q(c)\).
On \(F_g\), \(\Lambda_S^d\) is independent of \(d\).
For induction on \(|S|\), changing \(d_q\) produces, up to
the scalar change, \(\Lambda_{S\setminus\{q\}}^{d'}\)
applied to \(F_g(qx)-F_g(x)\), by the product relation.
This is zero by substitution and the induction hypothesis,
since \(q\equiv1\bmod M_0\).
It follows that \(\kappa_S(g)=\Lambda_S^0(F_g)\) is a
cocycle with coefficient character \(\lambda\), and
\(\kappa_S(\gamma)=0\). Inertia on \(H\) away from
\(\ell,p,S\) fixes the roots of unity in the arguments.
Both \(J(x)\) and \(J(b_\gamma x)\) are units there.
Their \(L\)-th roots are unramified since \(L\) is prime to
the residue characteristic. This gives
\(\kappa_S\in Y(\{p\}\cup S)\).

For the local relation, fix a place above \(q\in Q\setminus S\)
and let \(\varphi\) be arithmetic Frobenius there. Choose
\(\tau\) in its inertia such that \(\tau^{-1}\) acts on
\(\mu_q\) by \(g_q\in\F_q^\times\) with \(L_q(g_q)=1\).
The local cyclotomic extension of degree \(q-1\) is totally
ramified, and inertia fixes the prime-to-\(q\) roots of unity
in the arguments indexed by \(S\). For such an argument \(x\),
put \(x_u=x+u/q\). Write a tilde for reduction at this place.
The elements
\[
U_u=\widetilde{y_{x_u}-y_x},\qquad
V_u=\widetilde{\gamma(y_{x_u}-y_x)}
\]
belong to the reduced \(\mu_L\), by the Gauss-sum congruence
for the corresponding \(J\)'s. We have
\(\tau^{-1}y_{x_u}=y_{x_{g_q u}}+\xi_u\) with
\(\xi_u\in\mu_L\) and \(\widetilde{\xi_u}=U_u-U_{g_q u}\).
As \(\tau\) acts trivially on the residue field,
\[
\widetilde{F_\tau(x_u)}
=V_u-V_{g_q u}-\epsilon(\gamma)(U_u-U_{g_q u}).
\]
Multiply by \(L_q(u)\) and sum over \(u\ne0\).
Changing variables from \(u\) to \(g_q u\) in the translated
terms leaves \(\sum_{u\ne0}(V_u-\epsilon(\gamma)U_u)\).

Set \(W=\sum_{u\bmod q}y_{x_u}-q y_x\). The last sum equals
\(\widetilde{\gamma W}-\epsilon(\gamma)\widetilde W\).
By the product identity, \(R=W-\varphi y_x+q y_x\) is torsion.
Reduction gives \(\widetilde R=\widetilde W\in\widetilde{\mu_L}\)
because \(\varphi\) acts on the residue field by the \(q\)-th power.
The \(q\)-primary part of \(R\) reduces to the identity both
before and after applying \(\gamma\). Reduction preserves the
order of the prime-to-\(q\) part, so that part has order dividing
\(L\). Consequently
\(\widetilde{\gamma R}=\epsilon(\gamma)\widetilde W\).
The sum thus equals
\(\widetilde{\gamma\varphi y_x-\varphi\gamma y_x}
=\widetilde{F_\varphi(qx)}\).
Reduction is injective on \(\mu_L\). Applying \(\Lambda_S^0\)
and using \(q\equiv1\bmod M_0\) and shift independence gives
\(\kappa_{S\cup\{q\}}(\tau)=\kappa_S(\varphi)\).

Finally take a tame element \(\tau_p\) at the chosen place
above \(p\) that sends an \(L\)-th root of a uniformizer to
its product with the chosen primitive \(L\)-th root of unity.
Inertia fixes the \(L\)-th roots of local units.
The valuations of \(J(x)\) and \(\gamma J(x)\) give
\[
F_{\tau_p}(x)=\epsilon(\gamma)D_a(x)-D_a(b_\gamma x)
\quad\text{in }\Z/L\Z .
\]
If \(\kappa_\varnothing\) vanishes on inertia, apply
\(\Lambda_\varnothing^0\) to this equality and reindex the
second term by multiplication by \(b_\gamma\).
Multiplication by \(\epsilon(\gamma)^e\chi(b_\gamma)\)
gives \eqref{eq:fit-odd-derivative-input}.

Assume no \(n\) evaluations detect the component.
For any set \(T\) of at most \(n\) primes split in
\(\Q(\zeta_{N_c\ell})\), evaluating at one
Frobenius above each prime then gives a nonzero
component element vanishing at these Frobenius
elements. By multiplying by a power of \(\ell\)
one can arrange that this element is killed by
\(\ell\) and remains nonzero. Its local restriction
above each prime in \(T\) is an unramified
homomorphism, so the vanishing holds on
the decomposition groups at the chosen places.
The cocycle conjugation formula then gives the
same vanishing at all places above \(T\).

There are finitely many component elements
killed by \(\ell\) and finitely many elements of
\(Y(\varnothing)\). Indeed, after restriction to
the corresponding finite cyclotomic field
trivializing the action, each is a homomorphism of
bounded exponent unramified away from \(\ell\).
The local-unit and class-group description makes
the possible restrictions finite, and there
are finitely many values on coset representatives.
Every nonzero element \(z\) of the first set
and every nonzero element \(y_0\) of the second
has a nonzero restriction to the absolute Galois
group of any larger cyclotomic field. Otherwise
the cocycle would factor through an abelian
quotient. Its normalization at complex
conjugation or at \(\gamma\) would then force
it to be zero, since the corresponding
coefficient action minus \(1\) is a unit.
For each pair of such elements choose by
Chebotarev a prime \(q\equiv1\bmod aN_c\ell^n\)
with Frobenius at which both are nonzero.
One can impose both conditions since the
union of two proper subgroups cannot exhaust
the cyclotomic kernel. Take \(Q\) to be the
finite set of these primes. Choose also a
nonzero component element \(z\) killed by
\(\ell\) and then, by the same argument, a
prime \(p\equiv1\bmod N_c\ell^n\prod_{q\in Q}q\)
with \(z(\phi_p)\ne0\).

Say that \(T\) has the property
\(Y(T)[\ell]\subset Y(\varnothing)\).
The reciprocity implication proves this property
for \(T=\{p\}\), and allows adjoining \(q\) to a
set with this property whenever there is a
component element killed by \(\ell\) that
vanishes on decomposition at \(T\) and is
nonzero on a Frobenius above \(q\).
Use descending induction on \(i\) to show that
\(\ell^i\kappa_S\in Y(\varnothing)\) whenever
\(S\subset Q\), \(|S|\le i\), and
\(T=\{p\}\cup S\) has the property. The claim
holds for \(i=n\). For the induction step,
\(\ell^{i+1}\kappa_S\) already belongs to
\(Y(\varnothing)\). If this cocycle is nonzero,
choose a nonzero \(\ell\)-torsion component
element vanishing on decomposition at \(T\).
This is possible since \(|T|\le i+1\le n\).
Its paired prime \(q\in Q\) lies outside \(T\)
and allows adjoining it to \(T\). Then
\(\ell^{i+1}\kappa_{S\cup\{q\}}\) is in
\(Y(\varnothing)\) by induction. Its inertia
value above \(q\) is zero, contradicting the
nonzero Frobenius value of
\(\ell^{i+1}\kappa_S\) there. Thus
\(\ell^{i+1}\kappa_S=0\), and the property of
\(T\) gives the claim for \(\ell^i\kappa_S\).

At \(i=0\), the bottom derivative vanishes on
inertia at \(p\). In
\eqref{eq:fit-odd-derivative-input},
\(\lambda(\gamma)-1=a^{e+1}-1\) is a unit.
The divisibility argument following
\eqref{eq:fit-odd-artin-law}, applied with \(a\)
in place of \(c\), then gives \(A_e=0\) in
\(O/\ell^nO\). This contradicts the definition of
\(n\). It proves that \(v_\ell(A_e)+1\) evaluations suffice.

Let \(x\) belong to the odd module over \(E\) for
\(e>0\). Choose representatives \(u_a\) of
\(G_\Q/H=(\Z/N_c\Z)^\times\), with \(u_1=1\), and
write \(c_\infty\) for complex conjugation. For
each \(\chi\) define
\[
Z_\chi(g)=\sum_a(\epsilon^e\chi)(u_a)\,
x\bigl(u_a(c_\infty g c_\infty^{-1}g^{-1})u_a^{-1}\bigr).
\]
The inner argument is in \(H\), since \(G_\Q/H\)
is abelian. Changing \(u_a\) on the right by an
element of \(H\) leaves the summand fixed, by the
cocycle conjugation formula and the factor
\(\epsilon(u_a)^e\). The identity
\([c_\infty,gg']=[c_\infty,g]\,g[c_\infty,g']g^{-1}\)
and reindexing \(a\) prove the cocycle rule for
\((\epsilon^e\chi)^{-1}\). For each of the stated
local groups, the two conjugated factors inside
\(x\) belong to the corresponding local groups
over \(E\), so \(Z_\chi\) vanishes there. At
\(c_\infty\) the commutator is the identity.
Orthogonality of the characters of
\((\Z/N_c\Z)^\times\) gives, on \(G_E\),
\[
\sum_\chi Z_\chi(g)=-2\varphi(N_c)x(g).
\]
In fact the only surviving summand is \(u_1=1\)
and \(x([c_\infty,g])=-2x(g)\). Subtracting
this identity at \(g\) from its value at
\(c_\infty g c_\infty^{-1}\) yields
\[
4\varphi(N_c)x(g)=
-2\sum_{(-1)^e\chi(-1)=-1}Z_\chi(g).
\]
Hence \(C_e=4\varphi(N_c)\cdot4A_e^2\) kills
the odd module over \(E\).

If \(\ell>y^2\), the component detectors give
at most \(\varphi(N_c)^2(v_\ell(A_e)+1)\)
evaluations of \(x\) detecting all odd \(Z_\chi\).
Here \(4\varphi(N_c)\) is a unit, so they detect
\(x\), and their number is at most \(y^{20}\).
For \(\ell\le y^2\) take
\(F=\Q(\zeta_{N_c\ell^2})\) of degree at most
\(B=N_c\ell^2\le y^5\). A cocycle killed by
\(\ell\) restricts to an unramified-outside-\(\ell\)
homomorphism on \(G_F\), since \(G_F\) acts
trivially on the \(\ell\)-torsion coefficients.
Its values are detected by generators of the
maximal abelian quotient of exponent \(\ell\)
unramified outside \(\ell\). Class field theory
bounds the order of that quotient by
\(h_F\ell^{2|S_\ell|+[F:\Q]}\), with \(S_\ell\)
the places of \(F\) over \(\ell\). Indeed the
units off \(\ell\) and the local \(\ell\)-th
powers at \(S_\ell\) act trivially, and each such
local multiplicative group has \(\ell\)-th-power
index at most \(\ell^{2+[F_v:\Q_\ell]}\).
Counting also representatives for \(G_E/G_F\),
one needs at most \(B+\log_2 h_F+3B\log_2\ell\)
evaluations. The class-number estimate used
below and \(|\operatorname{disc} F|\le B^B\)
bound this by \(y^{20}\). A fixed set of
evaluations detecting the \(\ell\)-torsion
detects all the \(\ell\)-power torsion, by
multiplying any nonzero element of the kernel
by a power of \(\ell\) until it has order
\(\ell\).

At each detector the value belongs to
\((O/\ell^u O)[C_e]\), of normalized length
at most \(v_\ell(C_e)\). Thus the odd module
has normalized length at most
\(y^{20}v_\ell(C_e)\). For \(e=0\) the cocycle
is a homomorphism unramified everywhere,
giving normalized length at most \(v_\ell(h_E)\).
One can take the common integer
\[
X_{\rm odd}=h_E\prod_{1\le e<t} C_e^{\,y^{20}}.
\]
The bounds on \(A_e\), together with
\(\varphi(N_c)\le y\), give
\(X_{\rm odd}\le h_E\,2^{4y^{27}}\).

\subsection{Summation over the rational primes}
\label{sec:fit-summation}

For a positive integer \(C\), factorization gives
\(\sum_{\ell\in T} v_\ell(C)\log\ell\le\log C\).
The geometric series gives
\(\sum_{\ell\in T}2^{-\ell}\log\ell
\le\sum_{n\ge1}n2^{-n}=2\).
Consequently
\[
\sum_{\ell\in T}c_\ell\log\ell\le\log M_g+2.
\]
The group order bound
\(|\mathrm{GL}_{rt}(\F_q)|\le q^{(rt)^2}\)
gives \(\log M_g\le f(rt)^2\log g\), since here \(t=5r=t_{\max}\).
This is \(O_{q_0,d}(x^{32+\varepsilon})\), so the
second claimed bound holds for large \(x\).

The preceding construction gives
\(1\le X_{\rm odd}\le 2^{4(dN_1+t+3)^{27}}h_E\), with the class
number \(h_E\) also covering \(e=0\). Put \(n=[E:\Q]\).
By Minkowski's estimate each ideal class has a representative
of norm at most \(2^n|\operatorname{disc}E|\). An integral ideal
of norm \(A\) contains \(A\OO_E\). Over each \(p\mid A\) the
number of choices for a divisor of \(A\OO_E\) is at most
\(\prod_{w\mid p}(1+e_w v_p(A))\le p^{n v_p(A)}\),
where \(e_w\) is the ramification index. The inequality uses
\(1+j\le p^j\) and \(\sum_{w\mid p}e_w\le n\). Thus there are at
most \(A^n\) choices for an ideal of norm \(A\), and
\(h_E\le(2^n|\operatorname{disc}E|)^{n+1}\).
In particular \(\log X_{\rm odd}\) grows at most
polynomially in \(x\) by the field and parameter
bounds. If \(C_\lambda\) is the integer inside
the valuation defining \(\lambda_\ell\) in
Section~\ref{sec:denominators}, then
\[
\log C_\lambda
\le 2b_1\log(2b_1)
+60 h_2^6\log(b_1+30h_2^3)
=O_{q_0,d}(b\log b).
\]
Using the definitions of \(L_\ell\) and \(B_\ell\)
gives
\[
\sum_{\ell\in T}B_\ell\log\ell
\le h_2^{27}(\log M_g+2+\log X_{\rm odd})
+4\cdot10^6 f\frac mk
(b_1\log g+\log C_\lambda).
\]
The first term is polynomial in \(x\) and hence is
\(o(B_0)\). Dividing the second by
\(B_0=fa(\log b)^3/(mk)\) gives
\[
O_{q_0,d}\!\left(\frac{m^2 b}{a(\log b)^2}\right)=o(1).
\]
Each term in the bound for \(\sum_{\ell\in T}B_\ell\log\ell\)
is therefore at most \(B_0/2\) for sufficiently large \(x\), uniformly
in \(T\). This completes Proposition~\ref{prop:fit-twists}.
