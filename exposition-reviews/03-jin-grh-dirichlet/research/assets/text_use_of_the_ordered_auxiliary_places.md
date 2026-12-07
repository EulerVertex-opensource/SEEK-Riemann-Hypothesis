---
type: proposition
title: "Use of the ordered auxiliary places"
status: draft
source:
  kind: "original"
  location: "sections/first-order-return.tex, lines 340-629 (running text of the manuscript)"
depends_on: []
uses_definitions: ["conv_ell_adic_normalization", "def_denominator_constants", "def_split_tests", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-first-order-return"]
---

The assertions established in this passage of the running text (`sections/first-order-return.tex, lines 340-629 (running text of the manuscript)`, under the heading “Use of the ordered auxiliary places”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `subsec:fo-ordered-places`.

## Proof

*Transcribed verbatim: sections/first-order-return.tex, lines 340-629 (running text of the manuscript).*

\subsection{Use of the ordered auxiliary places}
\label{subsec:fo-ordered-places}

We specify the reciprocity input to the ordered-prime selection.
For \(m_\nu=\ell^\nu\), put \(K_\nu=\ker(\epsilon\bmod m_\nu)\)
in the Galois group of \(E\). Fix a positive type \(e<t\), a list
of earlier degree-one Frobenii in \(K_\nu\) over distinct real-field
primes, and at most as many specified points in \(K_\nu\). The
primitive reciprocity assertion supplies a locally constant
function \(z\colon G_E\to\Z/m_\nu\) and a finite set of real-field
primes \(D_z\). On \(K_\nu\) the function is additive, is odd for
complex conjugation, and transforms under conjugation by \(g\)
by \(\epsilon(g)^{e+1}\). It kills the specified points and takes
a unit value somewhere on \(K_\nu\). For any new finite list of
degree-one Frobenii in \(K_\nu\) outside \(D_z\) with distinct
real-field primes below them, consider an even cocycle of twist
\(-e\) with ramification allowed at that list and its conjugates
and at \(\ell\). Require it to vanish at the earlier Frobenii
and on the cyclotomic kernels of the decomposition groups above
\(\ell\). If \(z\) vanishes at all but one Frobenius of the new
list, twice its value there annihilates the cocycle's tame value
at that prime. The assertion applies to cyclic coefficients and
then to all finite coefficient extensions by additive duality.

To apply split-prime duality over the real subfield \(K=E^+\),
extend the cyclotomic
character from \(G_E\) to \(G_K\) so that complex conjugation
acts by one on the extension. The extension is the product
\(\epsilon\eta_{E/K}\), where \(\eta_{E/K}\) is the quadratic
character. Use the module
\(M=(\Z/m_\nu)((\epsilon\eta_{E/K})^{-e})\). It is trivial at
the infinite places. Let \(S_K\) consist of the places above
\(\ell\) and the earlier real-field primes, and let \(s_\ell\)
and \(s_0\) be the numbers of places in these two parts of
\(S_K\), respectively. At the earlier primes impose the zero
local condition. Above \(\ell\) impose vanishing on the kernels
of the extended cyclotomic character in the decomposition
groups. Both conditions contain local coboundaries. For the
second condition the space of allowed \(\ell\)-torsion local
cocycles has cardinality at most \(\ell\), by evaluation at a
generator of the procyclic image of the extended character.

Put \(F=E(\mu_{m_\nu})\) and \(G=\operatorname{Gal}(F/K)\). Enlarge
\(S_K\) to a finite set \(S^+\) containing the places ramifying
in \(F\), and enough places to generate the class groups of the
intermediate fields by their primes above \(S^+\). This is possible
since there are finitely many intermediate fields and each class
group is finite. In this paragraph the conditions of the Selmer
group at the original \(S_K\) stay in force. Adjoin \(m_\nu\)-th
roots of the \(S^+\)-units of \(F\). This gives a finite Galois
extension of \(K\) by the unit theorem. For each element of its
Galois group over \(F\), choose one split test prime with that
arithmetic Frobenius action and a tame generator. Chebotarev
allows the primes to be distinct and outside \(S^+\). Denote their
number by \(d\), and denote by \(i(u)\) the index having the
action of \(u\in G_F\) on these roots. The arithmetic Frobenius
at test index \(i\) gives the power-residue homomorphism \(b_i\)
on the \(S^+\)-units of \(F\).

Let \(Y\) be the cocycle group for \(M\) with the local conditions
at \(S_K\), zero values at real conjugations, and ramification
allowed at the test primes. It is finite by restriction to the
splitting field and class field theory for characters of bounded
exponent and fixed ramification set. For a cocycle over \(F\) trivial on
the decomposition groups above \(S^+\) and unramified outside
the test primes, class field reciprocity gives the following
description of its tame values. Use the conjugates
\(\sigma^{-1}\tau_i\sigma\), \(\sigma\in G\), of the test
generators, with their symbols conjugated by the same element.
A tuple of values \(f_{i,\sigma}\in\Z/m_\nu\) occurs for a
homomorphism over \(F\) precisely when
\begin{equation}\label{eq:fo-sunit-annihilator}
\sum_{i,\sigma} f_{i,\sigma}\, b_i(\sigma u)=0
\qquad (u\in\OO_{F,S^+}^{\times}).
\end{equation}
Indeed on the ideles use trivial characters on the full local
groups above \(S^+\), the indicated power-residue characters on
test units, and trivial characters on the other units. These
subgroups together with principal ideles generate the ideles
because the \(S^+\)-class group is trivial. Their intersection
with principal ideles is exactly the \(S^+\)-units. The local
characters therefore extend to the idele class group precisely
under \eqref{eq:fo-sunit-annihilator}. Artin reciprocity realizes
the extended character. Orienting the tame generators by the
power-residue symbols gives the displayed signs. This argument
also applies after adding further split test primes.

Given \eqref{eq:fo-sunit-annihilator}, multiply its homomorphism
over \(F\) by any \(a'\in M\) and corestrict to \(K\). The
cocycle has tame value \(\sum_{\sigma}\sigma(f_{i,\sigma}a')\)
at test \(i\). The restriction at each place above \(S^+\)
is a coboundary by the local corestriction formula, so the
result satisfies the conditions at \(S_K\). It also vanishes
at real conjugations because its restriction there is a
coboundary and the coefficient action is trivial. This
constructs the balancing cocycles needed to compare test
indices. If a Frobenius action on the unit roots is the product
of two other actions, use their power-residue equality in
\eqref{eq:fo-sunit-annihilator}. The balancing vector has
entries \(a',-a',-a'\) at the three indices. For a conjugated
action the identity
\(b_{gug^{-1}}(y)=\epsilon(g)b_u(g^{-1}y)\) on the unit roots
gives the third entry \(-\epsilon(g)g^{-1}a'\) instead.
Consequently any annihilator \(n=(n_i)\) of the tame evaluation
on \(Y\) gives an additive equivariant map \(u\mapsto n_{i(u)}\)
on \(G_F\), valued in \(M^*(1)\). At a new split prime outside
the exceptional set, compare its symbol with the equal old
symbol at \(i(u)\). The balancing cocycle on the enlarged set
has the prescribed tame value at the new prime and its negative
at the old one. Subtract these cocycles at all the new primes
from a given Selmer cocycle. The result is unramified at the new
primes, since the tame values there vanish. Applying \(n\) on the
old test set proves the asserted sum of Frobenius--tame pairings.

For the count, put \(W=M[\ell]\) and let \(G_{F'}\) fix \(W\) and
\(\mu_\ell\). It contains \(G_F\), and \([F':K]\) is prime to
\(\ell\), since the two actions take values in
\(\F_\ell^\times\). Add at most two primes whose Frobenii represent
generators of \(\operatorname{Gal}(F/F')\). This quotient needs
at most two generators: it embeds in the product of the group
generated by the modified cyclotomic character modulo \(m_\nu\)
and the quadratic sign. The modified cyclotomic image is cyclic.
At \(\ell=2\) this uses \(E=K(\mathrm i)\): the quadratic sign
is the sign of the cyclotomic character modulo \(4\), so their
product lies in \(1+4\Z_2\).
For an \(\ell\)-th root of an \(S^+\)-unit of \(F'\), the old
test Frobenii detect the action of \(G_F\) because \(m_\nu\) is
divisible by \(\ell\). The new Frobenii then detect the rest
of \(G_{F'}\). Thus the joint power-residue map on the \(S^+\)-units
of \(F'\) modulo \(\ell\) is injective. The target is the sum of
at most \(d+2\) copies of the regular \(\F_\ell[\operatorname{Gal}(F'/K)]\)
module, using the symbols at all conjugates of the primes.

Write \(G'=\operatorname{Gal}(F'/K)\) and \(U_{S^+}\) for its
unit module. A cocycle with chosen local coboundary
trivializations at \(S^+\) and infinity gives a tame vector
in \(W^{d+2}\). By the forward direction of
\eqref{eq:fo-sunit-annihilator}, its joint pairing with the unit
symbols vanishes. The map
\[
W^{d+2}\oplus W^{G'}\longrightarrow
\operatorname{Hom}_{G'}(U_{S^+}\oplus\Z,W)
\]
given by these pairings and the value on the copy of \(\Z\)
is onto. Any equivariant functional on the units extends
over the regular modules, by averaging a linear extension
over the prime-to-\(\ell\) group \(G'\). Thus the number of
possible tame vectors is at most the size of this kernel.
With zero tame vector the cocycle restricts to zero over
\(F'\): its restricted character is everywhere unramified
and zero above \(S^+\), which generate the class group. It
descends to \(G'\) and is a coboundary. The number of these
coboundaries is \(\#W/\#W^{G'}\). The choices of local
trivializations for each are counted by
\(\operatorname{Hom}_{G'}(\Z[\mathcal P],W)\), where
\(\mathcal P\) is the set of places of \(F'\) above \(S^+\)
and infinity. The equivariant Dirichlet unit theorem gives
the same rational character for \(U_{S^+}\oplus\Z\) and
\(\Z[\mathcal P]\). Their free parts have the same character
multiplicity for \(W\) after reduction at \(\ell\), by the
character idempotent with denominator \(|G'|\). Torsion in the
unit module only increases the Hom count. Multiplying the three
bounds shows that the number of trivialized cocycles is at most
\(\#W^{d+3}\).

For the local count, attach arbitrary constants in \(W\) to
a cocycle of \(Y[\ell]\) at all \(S^+\) and infinite places. Send it to
its local restriction minus the indicated coboundary at each
place of \(S_K\), and to the adjusted Frobenius values at
\(S^+\setminus S_K\). The kernel consists of the trivialized
cocycles just counted. This follows because outside \(S_K\)
the cocycles are unramified at the chosen places of \(S^+\),
so the single Frobenius value determines each adjusted
restriction. At real places the cocycles vanish by definition.
The image has at most \(\ell^{s_\ell+|S^+\setminus S_K|}\)
elements by the local bounds. The two extra primes are
permitted ramification for this count, which also bounds
the original \(\ell\)-torsion. Cancelling the number of
arbitrary constants at the places in \(S^+\setminus S_K\)
gives
\begin{equation}\label{eq:fo-split-count}
\#Y[\ell]\;\ell^{s_0+s_\ell+[K:\Q]}
\le \ell^{d+3+s_\ell}.
\end{equation}

Since \([K:\Q]\ge4\), \eqref{eq:fo-split-count} gives
\(\#Y[\ell]\ell^{s_0+1}\le\ell^d\). Annihilate both the tame
evaluation and the coordinates prescribed by the at most \(s_0\)
specified points. A primitive vector remains. Otherwise this
joint annihilator lies in \(\ell(\Z/m_\nu)^d\), and the image of
the corresponding map to \(Y^\vee\times(\Z/m_\nu)^{s_0}\) has
quotient modulo \(\ell\) of size \(\ell^d\). Its \(\ell\)-torsion
has size at most \(\#Y[\ell]\ell^{s_0}<\ell^d\), a contradiction.
The unit coordinate of the vector is realized at a test
Frobenius. Restrict the dual homomorphism to \(G_E\), taking
inverses to read geometric Frobenii. The dual character
\(\epsilon(\epsilon\eta_{E/K})^e\) restricts to
\(\epsilon^{e+1}\) and is odd for complex conjugation.

An even cocycle on \(G_E\) extends to \(G_K\) by setting its value
at complex conjugation to zero. Evenness and the use of the
extended cyclotomic character give the cocycle identity.
Doubling the extension makes it vanish at real conjugations
and on the cyclotomic kernels above \(\ell\). An element of
such a kernel outside \(G_E\) squares into the corresponding
kernel over \(E\), and the value at its square is twice its
value. The extension is already zero at the earlier primes
by unramifiedness and the Frobenius conditions. At a split
prime its tame value for the
chosen generator over \(E\) is a multiple of the value at the
generator used over \(K\). Apply tame reciprocity to the doubled
extension. When only one Frobenius term survives, its
coefficient times twice the original tame value is zero, as
claimed in the primitive assertion.

For the ordered choice of auxiliary primes, first choose a cyclotomic
separating element \(\gamma\) such that \(\epsilon(\gamma)^d-1\)
divides \(\ell^h\) for every \(0<d<t\), with
\(h\le v_\ell(c)\). For \(\ell>h_2^2\) take a primitive residual
cyclotomic value on \(G_E\), possible since the cyclotomic
conductor of \(E\) is less than \(h_2\). Then \(h=0\).
Otherwise choose Frobenius at either original marked split prime
away from \(\ell\). Each relevant order difference divides
\(c\). Put \(a_0=\gamma^{-1}\) and \(C=\ell^{h_2h}\).
For a fixed type, the product of the cyclotomic differences
against other types, times an additional \((\ell^h)^3\), divides
\(C\). This includes the two factors of \(2\) in reciprocity and
in the even coboundary calculation. At \(\ell=2\), the original
marked primes are one modulo four and the chosen \(h\) can be
taken at least \(2\).

Take the index set \(J\) to be the pairs of a positive type and
a point of the detecting set \(S_0\), in lexicographic order.
To choose the detector \(S_0\), work first with \(\ell\)-torsion.
Over \(\Q(\zeta_{N_c\ell^2})\) all its Tate-twist actions are
trivial. Take lifts of generators of the maximal abelian quotient
of exponent \(\ell\) unramified outside \(\ell\) over this field,
and coset representatives over \(E\). They detect every
\(\ell\)-torsion cocycle of the required kind and hence every
cocycle with \(\ell\)-power coefficients, by multiplication to
order \(\ell\). The class-number and local-unit estimate of
Section~\ref{sec:fit-odd-cocycles} bounds the size of this list
by \(h_2^{20}\) when \(\ell\le h_2^2\), using \(N_c<h_2\).
This gives
\((|J|+|S_0|)v(C)\le h_2^{22}h\). For \(h=0\) that cost is zero.
The list is fixed before choosing \(\nu\).

At step \(j=(e,s)\), project the subgroup of integer lifts of
the possible law values on \(K_\nu\) to the coordinates of the
earlier laws of type \(e\). It is a subgroup of a free abelian
group of rank the number of those laws. Choose points of
\(K_\nu\) lifting the values of an integral basis. Use the
primitive assertion for the earlier Frobenii of type \(e\) to
choose a new law vanishing at these points. Subtract a combination
of the basis lifts from a point where the new law is a unit,
using additivity on \(K_\nu\). All earlier laws of type \(e\)
now vanish at the resulting point. Lift the scalars modulo \(m_\nu\)
to integers and apply to the abelianization of \(K_\nu\) the operator
\[
\prod_{b\ne e}\bigl(\operatorname{Ad}(\gamma)
-\epsilon(\gamma)^{b+1}\bigr).
\]
This kills
the earlier laws of different types, and multiplies the new
value by the product of the prescribed cyclotomic differences
up to a unit. Choose a representative \(u\in K_\nu\) of the result.
Let \(g_s=(a_0s)^{-1}(sa_0)\). Choose the next geometric Frobenius
near \(\delta^{m_\nu}g_s g_s^c u(u^c)^{-1}\), with the permitted
Frobenius restrictions achieved by \(\delta\) as above. This
Frobenius can avoid the earlier exceptional sets and real places.
It kills all the earlier laws, and its new law value is twice the
value at \(u\). Thus twice the new law value divides \(C\)
in \(\Z/m_\nu\). At the same point any unramified even cocycle
of type \(e\) takes the value twice its value at \(g_s\).
These finitely many cyclic conditions can be included in the
Frobenius neighborhood, and additive duality gives them over
every finite coefficient extension.

After the earlier tame values vanish, the earlier places may
be removed from the allowed ramification set. Apply the law
at step \(j\) to the remaining list. The later Frobenii kill
that law by construction, proving the required triangular tame
annihilation. If an even cocycle \(z\) is unramified at all these
places and vanishes on the Frobenii of its type, then \(2z(g_s)=0\)
at every detector \(s\). With \(d(g)=\xi_e(g)-1\), the map
\(g\mapsto d(a_0)\,2z(g)-d(g)\,2z(a_0)\) is a cocycle unramified
outside \(\ell\). It vanishes on the detector by the cocycle
evaluation at \(g_s\), hence vanishes everywhere. This is the
even coboundary relation used in the coefficient calculation.
