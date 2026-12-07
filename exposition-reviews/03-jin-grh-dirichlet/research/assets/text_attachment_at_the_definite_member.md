---
type: proposition
title: "Attachment at the definite member"
status: draft
source:
  kind: "original"
  location: "sections/galois-rows.tex, lines 20-167 (running text of the manuscript)"
depends_on: ["text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["def_angular_character_upsilon", "def_prime_power_weights", "def_self_dual_lattices_on_y_j", "def_weil_representation_data"]
tags: ["grh-manuscript", "sec-galois-rows"]
---

The assertions established in this passage of the running text (`sections/galois-rows.tex, lines 20-167 (running text of the manuscript)`, under the heading “Attachment at the definite member”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

At a split spherical \(w\nmid\ell\), the Satake roots of the local
component multiplied by \(q_w^{(N-1)/2}\) are the roots of the
monic Hecke polynomial \(P_{w,f}\) in the lattice-counting
normalization. Indeed the coefficient of degree \(N-j\) is
\((-1)^j q_w^{\binom j2}\) times the eigenvalue of the double
coset of \(\diag(\varpi_w1_j,1_{N-j})\). The normalized Satake
transform of that coset is \(q_w^{j(N-j)/2}\) times the elementary
symmetric function of degree \(j\), giving the asserted factor.
The direct sum \(V_f\) thus satisfies
\begin{equation}\label{eq:galois-actually-spherical}
\det(X-V_f(\phi_w))=\iota(P_{w,f})(X)
\end{equation}
at every such place and every prolongation. Here and below a scalar
embedding on a polynomial is applied coefficientwise.

The split Frobenii of prime norm outside any prescribed finite set
meet every nonempty open subset of \(G_E\). To see this, choose a
finite Galois extension of \(\Q\) containing \(E\) and a finite
quotient that tests the open condition. Use Chebotarev over \(\Q\)
on an element in the image of \(G_E\), and use a prolongation
giving that element as geometric Frobenius. Its restriction to
\(E\) is the identity, so the rational prime splits completely in
the Galois field \(E\). The resulting prime of \(E\) has prime norm.
Consequently semisimple representations constructed from different
summands with the same prime-norm split Hecke system have the same
character and are isomorphic. This also gives a single
representation on a system present at more than one level.
In particular \eqref{eq:galois-actually-spherical} holds at a split
place where any realizing vector is spherical. Under base change
the components at \(w,\bar w\) are contragredient, so their
normalized roots are paired by \(\alpha\mapsto q_w^{N-1}/\alpha\).
Density gives
\begin{equation}\label{eq:galois-column-duality}
V_f^c\simeq V_f^\vee\otimes\epsilon^{1-N}.
\end{equation}
The trace pairing on the image algebra is nondegenerate. After
passing to the algebraically closed coefficient field, that algebra
is a product of matrix algebras acting with positive integral
multiplicities on its distinct simple constituents. The trace
pairing is the ordinary matrix trace pairing on each factor times
its multiplicity.

## Proof

*Transcribed verbatim: sections/galois-rows.tex, lines 20-167 (running text of the manuscript).*

\subsection{Attachment at the definite member}

Let \(f\ne0\) be a form on a definite unitary group of rank \(N\)
used here, at its specified finite level. Its weight consists, at
each place \(v\in\Phi\), of a highest weight
\(\lambda_1(v)\ge\cdots\ge\lambda_N(v)\), including the determinant
exponent. Thus, with differences \(\kappa_i(v)\) and determinant
exponent \(e(v)\), one has
\(\lambda_j=e+\sum_{j\le i<N}\kappa_i\). At the chosen embedding
and its conjugate the required jumps are, respectively,
\begin{equation}\label{eq:galois-unshifted-jumps}
\{\!\{j-1-\lambda_j(v): 1\le j\le N\}\!\},\qquad
\{\!\{N-j+\lambda_j(v):1\le j\le N\}\!\}.
\end{equation}
The infinitesimal parameters at the chosen embedding are
\(\lambda_j+(N+1)/2-j\), and at the conjugate embedding their
negatives. Subtracting these parameters from \((N-1)/2\) gives
\eqref{eq:galois-unshifted-jumps}.

The discrete automorphic spectrum of the definite group decomposes
the finite-dimensional space of forms of the given weight and
level. Projecting to an occurring irreducible summand preserves the
level, finite character and Hecke eigenvalues. Labesse's base-change
corollary applies to this summand. The field has totally real degree
\([E^+:\Q]\ge2\), and compactness at infinity supplies the discrete series
and the sign condition on pseudo-coefficient traces. The corollary
gives a transfer composed of discrete conjugate-self-dual factors.
It gives local base change at the split places, where the group is
identified with \(\mathrm{GL}_N(E_w)\), and at the unramified
spherical places. It compares the infinitesimal characters at
infinity~\cite[Corollary~5.3]{LabesseCM}.

By the residual-spectrum classification each factor is described by
a unitary cuspidal representation \(\pi\) of rank \(a\) and a length
\(d\). Its cuspidal support is the centered string of twists of
\(\pi\) by the powers \((d-1)/2-j\) of the norm, for \(0\le j<d\).
This is the residual-spectrum classification
\cite[\S\S I.10--I.11 and II.3]{MoeglinWaldspurger}.
At a finite place the local component of \(\pi\) is generic.
In the unitary classification the Speh factors of length greater
than one have linked segments and do not occur in a generic
representation. The remaining unitary pieces are tempered or
come in complementary pairs with exponents in \((-1/2,1/2)\)
\cite[Theorem~D]{TadicUnitary}
\cite[Theorem~9.7]{ZelevinskySegments}.
The intervals after the
successive twists of the string occur in descending order. The
local quotient therefore has parameter the sum of those of the
shifted terms. The normalized parabolic product of the discrete
unitary factors adds their Langlands data
\cite[Corollary~A.7(i)]{TadicUnitary}. Uniqueness of
the centered cuspidal support gives
\(\pi^c\simeq\pi^\vee\). At infinity the infinitesimal multiset of the
transfer is the union of the strings with these same shifts.

For a term of a string put \(u=(d-1)/2-j-(N-1)/2\). Its
contribution to the normalized local Langlands parameter of the
rank-\(N\) transfer is
\(\operatorname{rec}(\pi_w)|\cdot|_w^u\), with local reciprocity
in the geometric convention. Its infinity entries before the shift
are distinct, and after this shift integral, since the whole
infinitesimal multiset gives \eqref{eq:galois-unshifted-jumps}.
Put \(b=u+(a-1)/2\). If \(b\) is integral apply the cuspidal
attachment to \(\pi\) and twist it by the avatar of
\(|\cdot|_E^b\). If \(b\) is half-integral and nonintegral, apply it
to \(\pi\otimes(\upsilon\circ\det)\) and twist the result by the
avatar of \(\upsilon^{-1}|\cdot|_E^b\). The integrality criterion is
that the infinity exponents of \(\pi\) lie in
\((a-1)/2+\Z\) at each embedding for algebraicity in rank \(a\).
Indeed \(z+u\in\Z\) gives \(z-(a-1)/2\in\Z-b\).
For the second case the exponents of \(\upsilon\) are
\(1/2,-1/2\), so both the corrected cuspidal representation and the
compensating character are algebraic, the latter with exponents
\(b-1/2,b+1/2\). The character \(\upsilon\)
of Section~\ref{sec:hermitian-spaces} is conjugate self-dual and
unramified on finite units, including above \(\ell\). Both cuspidal
representations are regular and conjugate self-dual, hence are
polarized with the character \(\delta_{E/F}^a\) on \(F\).
Its pullback under the norm is trivial and its value on \(-1\)
at every real place is \((-1)^a\), the parity required in rank \(a\).
For \(a=1\) use the corresponding algebraic avatar directly.

For each cuspidal term the attachment is de Rham with the labeled
jumps read from its infinitesimal character, and its Weil--Deligne
parameter away from \(\ell\), after Frobenius semisimplification,
equals the normalized local correspondence. Above \(\ell\) it is
crystalline if the local automorphic representation is spherical.
The labeled jumps of the direct sum of the compensated terms are
\eqref{eq:galois-unshifted-jumps}. In fact the compensation adds
the jump of the character at the given embedding. For an infinity
entry \(z\) of \(\pi\) the resulting jump is \(-z-u\), in both
parities of \(b\). At a place above \(\ell\), the general comparison
gives the underlying Frobenius-semisimplified Weil representation
and bounds the monodromy partitions by those of the local
automorphic parameter. If the latter has zero monodromy, so does
the former, since the partition of a zero operator consists of
ones and is minimal for dominance. An underlying unramified
parameter at a spherical place makes every cuspidal term
unramified there. In this case the spherical crystallinity
assertion applies to every term. In the ramified case with zero
monodromy the representation becomes crystalline after killing its
finite inertial type. The de Rham and comparison theorems are for
arbitrary coefficient prime and include the completions of \(E\)
above ramified rational primes. \cite[Theorem~2.1.1]{BLGGTPotential}
\cite[Theorem~1.1 and \S3]{BLGGTLocalGlobal}

At a split spherical \(w\nmid\ell\), the Satake roots of the local
component multiplied by \(q_w^{(N-1)/2}\) are the roots of the
monic Hecke polynomial \(P_{w,f}\) in the lattice-counting
normalization. Indeed the coefficient of degree \(N-j\) is
\((-1)^j q_w^{\binom j2}\) times the eigenvalue of the double
coset of \(\diag(\varpi_w1_j,1_{N-j})\). The normalized Satake
transform of that coset is \(q_w^{j(N-j)/2}\) times the elementary
symmetric function of degree \(j\), giving the asserted factor.
The direct sum \(V_f\) thus satisfies
\begin{equation}\label{eq:galois-actually-spherical}
\det(X-V_f(\phi_w))=\iota(P_{w,f})(X)
\end{equation}
at every such place and every prolongation. Here and below a scalar
embedding on a polynomial is applied coefficientwise.

The split Frobenii of prime norm outside any prescribed finite set
meet every nonempty open subset of \(G_E\). To see this, choose a
finite Galois extension of \(\Q\) containing \(E\) and a finite
quotient that tests the open condition. Use Chebotarev over \(\Q\)
on an element in the image of \(G_E\), and use a prolongation
giving that element as geometric Frobenius. Its restriction to
\(E\) is the identity, so the rational prime splits completely in
the Galois field \(E\). The resulting prime of \(E\) has prime norm.
Consequently semisimple representations constructed from different
summands with the same prime-norm split Hecke system have the same
character and are isomorphic. This also gives a single
representation on a system present at more than one level.
In particular \eqref{eq:galois-actually-spherical} holds at a split
place where any realizing vector is spherical. Under base change
the components at \(w,\bar w\) are contragredient, so their
normalized roots are paired by \(\alpha\mapsto q_w^{N-1}/\alpha\).
Density gives
\begin{equation}\label{eq:galois-column-duality}
V_f^c\simeq V_f^\vee\otimes\epsilon^{1-N}.
\end{equation}
The trace pairing on the image algebra is nondegenerate. After
passing to the algebraically closed coefficient field, that algebra
is a product of matrix algebras acting with positive integral
multiplicities on its distinct simple constituents. The trace
pairing is the ordinary matrix trace pairing on each factor times
its multiplicity.
