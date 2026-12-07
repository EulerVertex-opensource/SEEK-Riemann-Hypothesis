---
type: proposition
title: "The two projections in the period identity"
status: draft
source:
  kind: "original"
  location: "sections/seesaw.tex, lines 58-271 (running text of the manuscript)"
depends_on: ["text_bessel_integrals_at_the_real_places", "text_bessel_integrals_at_the_real_places_11", "text_bessel_integrals_at_the_real_places_15", "text_bessel_integrals_at_the_real_places_3", "text_bessel_integrals_at_the_real_places_5", "text_bessel_integrals_at_the_real_places_9", "text_spanning_at_the_principal_level"]
uses_definitions: ["conv_asymptotic_regime", "def_denominator_constants", "def_element_varpi", "def_finite_level_lift_data", "def_hermitian_spaces_x_j_y_j", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-seesaw"]
---

The assertions established in this passage of the running text (`sections/seesaw.tex, lines 58-271 (running text of the manuscript)`, under the heading “The two projections in the period identity”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:seesaw-projections`.

## Proof

*Transcribed verbatim: sections/seesaw.tex, lines 58-271 (running text of the manuscript).*

\subsection{The two projections in the period identity}
\label{sec:seesaw-projections}

\begin{samepage}
Write \(E_j\) for the real coefficient idempotent of \(Y_j\),
with the convention of Section~\ref{sec:spanning}. If \(q_\infty\)
is the vector just constructed and \(\omega\) the real Weil
representation, then
\begin{equation}\label{eq:seesaw-projectors}
\begin{gathered}
\omega(E_{j+1})\omega(E_j^\vee)q_\infty
=\omega(E_j^\vee)q_\infty=\omega(E_{j+1})q_\infty,\\
E_j^\vee(z)=E_j(z^{-1}).
\end{gathered}
\end{equation}
\end{samepage}
Put \(n=r+jt\), \(n'=n+t\), \(w=w_{j+1}(v)\), and
\(\epsilon_d=d\bmod 2\). Since \(r,t\) are odd, the
parity correction on \(L_j\) is \(\epsilon_{n'}\) and that
on \(L_{j+1}\) is \(\epsilon_n\). In the tensor description of
\(\operatorname{Hom}(Y_j,Y_{j+1})\) the column variable transforms
by \(x^{-\mathsf t}=J\bar xJ^{-1}\), where \(J\) is the source
signature matrix. This conjugate action carries the original dual
parameter \(-L_j/2\) to \(L_j/2\), with the coordinates in each
signature block ordered decreasingly. Take Ichino's \(V\) to be the
large Hermitian space and \(W\) the small dual space with its form
multiplied by \(v(j_E)\). The tensor form is unchanged by placing
this factor on either side \cite[\S2.2]{IchinoTempered}. The
Heisenberg factor is
\(\exp(-2\pi i\operatorname{Tr}_{\C/\R}(v(j_E)H)/2)\), so
\(\psi(x)=e^{-2\pi i x}\) and the skew-Hermitian signature is
the given signature since \(\operatorname{Im}v(j_E)>0\).

Write \((p,q)\) and \((p',q')\) for the small and large
signatures. On a large coordinate of sign \(\varepsilon\), the
vacuum exponent is \(\lfloor n/2\rfloor-w\) minus the number of
small coordinates of opposite sign. On a small coordinate it is
\(\lfloor n'/2\rfloor-w\) minus the number of large coordinates of
opposite sign, since inverse transpose inverts the original torus
coordinate. These are the half-signature shifts of
\cite[Lemma~7.10]{IchinoTempered} plus \(n_0/2\) and \(m_0/2\),
respectively, with
\[
\chi_V=(z/|z|)^{m_0},\quad \chi_W=(z/|z|)^{n_0},\qquad
m_0=-2w-\epsilon_{n'},\quad n_0=-2w-\epsilon_n.
\]
Indeed the difference of the two splittings is a unitary
character, determined by its restriction to the compact tori.

In the small group the centered entries are
\(c_i=(L_{j,i}+2w+\epsilon_{n'})/2\). For the last \(m\) positions
of the first block, indexed by \(l=1,\ldots,m\), they are
\(h_2+(j+1-l)h\). These positions have two positive signature
signs when \(l\le j+1\), and opposite signature signs when
\(l\ge j+2\). The first \(k-1\) entries and the earlier added
blocks have positive centered entries and two positive signature
signs. In Ichino's four lists, \(\alpha\) therefore consists of
all the positive centered entries, \(\gamma\) is empty, and
\(\beta,\delta\) divide the negative centered entries according
to their positive and negative small-group signs. The positive
entries are at least \((t+1)/2\), and the negative entries are at
most \(-(t+1)/2\). The corresponding counts satisfy
\(p'=p_++q_-+t\) and \(q'=p_-+q_+\).

Li's local formula \cite[proof of Lemma~8.2]{IchinoTempered} now
gives \({}^n A_{\mathfrak q}(\lambda')\) on the large group. Its
normalized weights \(\lambda'-n_0/2\) are the \(c_i\) on
singletons, with signature preserved for positive \(c_i\) and
reversed for negative \(c_i\). Between these is the zero weight
on one compact \(U(t)\) block. Order its positive roots by the
new coordinates. The half-sum \(\rho_{\mathfrak l}\) of positive
Levi roots adds \((t-1-2u)/2\), \(0\le u<t\), on this block,
so \(d=\lambda'+\rho_{\mathfrak l}=L_{j+1}/2\) in the assigned
signature coordinates. In the unnormalized induction write
\(a=\lambda'-\rho(\mathfrak u)=d-\rho\). This is an admissible
unitary Levi character, since it is integral, constant on the
compact block, and the consecutive gaps of \(d\) are at least
one in the decreasing order. The specified discrete series has
Casimir \(\langle d,d\rangle-\langle\rho,\rho\rangle\) and lowest
compact weight
\[
d+\rho-2\rho_c=a+2\rho(\mathfrak u\cap\mathfrak p),
\]
because the Levi is compact. These are the Casimir and compact
type in \cite[Proposition~6.1]{VoganZuckerman}. Thus this discrete
series is the lift. In the original action the pair is the dual
small series and the specified large series. Howe duality gives
the same pairing in the reverse direction
\cite[Theorems~1 and~2.1]{HoweDuality}.

For either group, let \(P\) be the Hilbert projection onto the
isotypic subspace of its series in this pair. The image under
\(P\) of the polynomial oscillator module is a quotient of the
maximal isotypic quotient. Indeed contraction against vectors in
the Hilbert multiplicity space gives intertwining maps to the
series that separate points of this image. By Howe duality this
quotient is admissible for the two compact groups and has finite
length. The invariant positive inner product splits each
submodule by taking orthogonal complements on the finite
dimensional compact isotypic spaces. Each irreducible summand
therefore has the stated partner on the other group. Schur
orthogonality gives the coefficient idempotent as projection
onto its chosen line in each copy of the series. For a unit
vector \(e\) in \(\pi\), put \(c_\pi(g)=\langle e,\pi(g)e\rangle\).
With the formal degree \(d_\pi\), the weight in the integrated
right translation of Section~\ref{sec:spanning} is
\(E(z)=d_\pi\overline{c_\pi(z)}\). This is the weight
\(d_\pi c_\pi(z^{-1})\) in the right convolution of
Appendix~\ref{app:real-cell}. With the inner product linear in
the second variable, \(P_ev=e\langle e,v\rangle\), so
\(P_e\pi(g)P_e=\langle e,\pi(g)e\rangle P_e\).
Schur orthogonality in the convolution gives
\[
E*\delta_g*E=\langle e,\pi(g)e\rangle E .
\]
Thus a unit vector fixed by the idempotent has coefficient
\(c_\pi\) and generates a copy of \(\pi\).

The two projections \(P_-=\omega(E_j^\vee)\) and
\(P_+=\omega(E_{j+1})\) commute. In each paired summand
\(P_-q_\infty\) is still a target compact highest vector of
the weight constructed above, since \(P_-\) commutes with
the target compact group. The corresponding lowest compact
type occurs once, and \(P_+\) fixes its highest line.
Thus \(P_+P_-q_\infty=P_-q_\infty\). In the reverse direction
the source highest line in the dual series gives
\(P_-P_+q_\infty=P_+q_\infty\). This proves
\eqref{eq:seesaw-projectors}.

For convergence in a Schr\"odinger realization, use
the norm of the coefficient of the unit Gaussian against
all its Heisenberg translates, integrated over phase space.
The inverse coefficient transform recovers the vector in
this norm. In particular the theta sum is continuous for it:
after inversion the sum of the absolute values of the
translated vacuum over the rational lattice is uniformly
bounded on its adelic quotient. This bound follows from
compact support at the finite places and from summing the
real Gaussian over translates of the resulting lattice.
The operator norm of a real symplectic transformation \(S\)
in this norm is at most \(C\|S\|^{D/2}\) in a real
Schr\"odinger space of dimension \(D\). For the calculation,
use the singular values \(s_i,s_i^{-1}\) in reciprocal
pairs. The inverse coefficient transform and Heisenberg covariance
bound this norm by the product of the norms of the transformed Gaussian
windows. In one coordinate
the Gaussian coefficient integral acquires the factor
\(((s_i+s_i^{-1})/2)^{1/2}\), by doing the two Gaussian
integrals. This gives the asserted bound. In our Hom space
\(D=nn'\) and the norm of the underlying tensor action is
at most \(\|g\|\|h\|\) on the two real groups. Thus each
insertion costs at most an \(nn'\)-th norm moment of its
coefficient. These moments exist by the decay bound
\eqref{eq:real-coefficient-decay}. Here the gaps exceed
\(500(n+n')^3+2nn'+8(n+n')^2\) for large \(x\): in
the shifted lists the first block carries the separated
orders \(w_l\), the added blocks have only positive
signs, and the gaps between opposite signs are bounded
below by \(h_2/2\). Convergence in the Gaussian norm
implies equality there from equality in the Hilbert norm.

At any fixed finite level, take the finitely many finite
adelic representatives and the real Siegel sets of the
corresponding arithmetic quotients. The same norm bound
then makes the kernel of at most polynomial growth in
each group on these sets, and multiplication in one real
variable satisfies the preceding moment estimate. Rapid
decrease on the source is enough for convolution and
theta integration to commute. Explicitly, substituting
\(g\mapsto gz^{-1}\) in the lift with \(f=R(E_j)f\)
inserts \(\omega(E_j^\vee)\) on its real vector. Right
convolution on the target inserts \(\omega(E_{j+1})\).
Equation \eqref{eq:seesaw-projectors} proves that the
target is reproduced by the target idempotent.

Convolution by this idempotent at fixed
finite level produces rapidly decreasing cusp forms even
when it is applied to the convergent theta integral before
its boundedness is known. First truncate that integral's
result as a function on the target quotient by bounding its
absolute value. Its convolution is square integrable and
has zero proper constant terms. Indeed, unfolding the
unipotent quotient expresses each constant term of the
convolution kernel using \(\int E_{j+1}(a u b)\,du\)
over the corresponding real unipotent radical. These
integrals vanish because this discrete-series coefficient is
finite under the center of the enveloping algebra and belongs to
the Harish--Chandra Schwartz space. Its left and right
translates therefore have zero proper constant terms
\cite[Theorem~9.1, p.~48]{HarishChandraCollectedV}.
The unfolding is absolute for a bounded function and an
integrable coefficient. At the fixed finite level there are
finitely many real arithmetic quotients. On each, the ideal of
the fixed infinitesimal character and the idempotent for the
fixed compact type give a finite-dimensional automorphic space
\cite[Theorem~8.4 in the author's notes]{BorelReductive};
see also \cite[Theorem~1]{HarishChandraAutomorphic}.
By the moment estimate, as the truncation threshold goes to
infinity the values of these convolutions converge to the
untruncated convolution. A finite-dimensional space of
functions is closed for pointwise convergence, by evaluation
at a finite determining set. The lift belongs to that
space, and has rapid decrease on the Siegel sets
\cite[Theorems~2.23 and~2.24]{MillerSchmidDecay}.
In the reverse integral the conjugate of a target form
inserts \(\omega(E_{j+1})\) on the same vector, and
\eqref{eq:seesaw-projectors} gives the dual source type. On
the two Siegel sets the joint norm estimate is a product of
polynomial bounds in the two real norms. Rapid decrease of
the two forms gives absolute convergence of the double
integral. Thus Fubini gives the transpose relation with the
same theta kernel and the stipulated level-volume factor on
the original lift.
