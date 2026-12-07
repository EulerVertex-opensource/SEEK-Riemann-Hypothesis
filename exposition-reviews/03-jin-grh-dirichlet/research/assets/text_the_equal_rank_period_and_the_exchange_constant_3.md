---
type: proposition
title: "The equal-rank period and the exchange constant (part 3)"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange-global.tex, lines 60-236 (running text of the manuscript)"
depends_on: ["determination_by_unimodular_coefficients", "equal_rank_period_constant", "text_determination_by_the_unimodular_coefficients", "text_determination_by_the_unimodular_coefficients_3", "text_residue_measures_in_the_comparison_of_theta_kernels_6", "text_the_exchange_above_the_given_spaces"]
uses_definitions: []
tags: ["grh-manuscript", "sec-comparison-exchange-global"]
---

The assertions established in this passage of the running text (`sections/comparison-exchange-global.tex, lines 60-236 (running text of the manuscript)`, under the heading “The equal-rank period and the exchange constant (part 3)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

We next keep track of the scalar before evaluating the
equal-rank period. Suppose \(W\) has rank \(N=2(k+q)\)
with \(q\) negative signs, \(k\ge1\), and \(\mu_\tau\ge k\)
at each infinite place. Let \(Y=\mathbb H\oplus W\).
Fix rapid \(v_1\) for \((Y,Y)\). Set
\[
\lambda_\nu=J_Y(v_1,\nu;1),\qquad
R_\nu=\frac{|\lambda_\nu|^2}{\Pi_S(\nu,\dim Y/2)} .
\]
The matching above and one-plane removal give the following
statement for \(W\), and for any smaller even-rank space
\(W_0\) obtained from \(Y\) by removing at least one adapted
plane. Let \(U_0,V_0\) have ranks adding to \(\dim W_0\),
and let their negative signs add to those of \(W_0\).
Write \(b=\dim U_0\) and \(e=\dim V_0-\dim W_0/2\).
For each fixed rapidly decreasing datum on the small pair there is
a fixed rapidly decreasing datum on the large pair and a constant
\(D_0>0\), independent of \(\nu\) and its support, with
\begin{equation}\label{eq:exchange-implicit-constant}
D_0|c_\nu|^2=\Pi_S(\nu,e)R_\nu .
\end{equation}
Here \(c_\nu\) multiplies the small integral in the identity
with the large integral on the left.

## Proof

*Transcribed verbatim: sections/comparison-exchange-global.tex, lines 60-236 (running text of the manuscript).*

We next keep track of the scalar before evaluating the
equal-rank period. Suppose \(W\) has rank \(N=2(k+q)\)
with \(q\) negative signs, \(k\ge1\), and \(\mu_\tau\ge k\)
at each infinite place. Let \(Y=\mathbb H\oplus W\).
Fix rapid \(v_1\) for \((Y,Y)\). Set
\[
\lambda_\nu=J_Y(v_1,\nu;1),\qquad
R_\nu=\frac{|\lambda_\nu|^2}{\Pi_S(\nu,\dim Y/2)} .
\]
The matching above and one-plane removal give the following
statement for \(W\), and for any smaller even-rank space
\(W_0\) obtained from \(Y\) by removing at least one adapted
plane. Let \(U_0,V_0\) have ranks adding to \(\dim W_0\),
and let their negative signs add to those of \(W_0\).
Write \(b=\dim U_0\) and \(e=\dim V_0-\dim W_0/2\).
For each fixed rapidly decreasing datum on the small pair there is
a fixed rapidly decreasing datum on the large pair and a constant
\(D_0>0\), independent of \(\nu\) and its support, with
\begin{equation}\label{eq:exchange-implicit-constant}
D_0|c_\nu|^2=\Pi_S(\nu,e)R_\nu .
\end{equation}
Here \(c_\nu\) multiplies the small integral in the identity
with the large integral on the left.

For the construction, first change the order of the small
pair to source \(W_0\), receiver the opposite of \(U_0\),
as in the last calculation of
Section~\ref{sec:exchange-one-plane}. Denote that receiver
by \(U_0^-\). Take the top source
\(\widetilde W=\mathbb H^b\oplus Y\) and the top large
receiver \(U_0^-\oplus Y\). The difference of the large
and source half-ranks here is \(\dim Y/2\).
Extend the prescribed small datum to \((Y,U_0^-)\) by
tensoring with smooth compactly supported functions of
integral one in the Fourier-dual coordinates removed by
the opposite zero slices. Use this extension as \(v\),
with \(v_1\), in Section~\ref{sec:exchange-top}. The
construction adds the \(b\) further planes and has
normalized opposite slice \(v\).
The signs and ranks of the top large receiver exceed those
of \(V_0\) by those of a hyperbolic sum. In fact if \(a\)
planes are removed from the top source, then
\[
a=b+\frac{\dim Y-\dim W_0}{2},\qquad
\operatorname{neg}(U_0^-)+\operatorname{neg}(Y)
=\operatorname{neg}(V_0)+a.
\]
The finite frames are moved with the spaces when identifying
the split-off planes, giving only the phase described in
the one-plane calculation. The top coefficient matching
and Lemma~\ref{lem:exchange-fourier-determination} first
give the exchange on all standard tests. Its scalar is
given by the top fiber calculation, and its squared modulus
is a fixed multiple of \(|\lambda_\nu|^2\).
The rank-zero \(U_0\) case is precisely the equal-rank
constant at the top, with no \(b\) columns to match.
At each removal the exponent in \(\Pi_S\) falls by one
and the small real data pass to the opposite slice at zero.
Thus the top equality, the scalar relation for one plane,
and the product of the zero slices give the stated identity
on standard tests at \(W_0\) and \eqref{eq:exchange-implicit-constant}.
The finite averaging and column translates of
Section~\ref{sec:exchange-fourier-determination} extend it
to every partner. The small flip and the factors
\(a(\det g)^{-1}\) on the two sides cancel as calculated above.
Their phases have absolute value one.

We prove that one can choose \(v_1\) so that \(R_\nu\) is
strictly positive and independent of \(\nu\).
Put \(J=I_{2k}\). Since \(E/E^+\) is unramified at the
finite places, \(W\) with its standard real signs is
isometric to \(\mathbb H^q\oplus J\) with adapted finite
frames. The rational sign decomposition uses the
hyperbolic pairs from one positive and one negative
coordinate, and the complements of their finite primitive
frames have the same unimodular lattice class.
Thus \(Y\) may be taken to be \(\mathbb H^{q+1}\oplus J\).

If \(\lambda_\nu\) were zero for every rapid datum at
one tame \(\nu\), use source \(X=\mathbb H^{2k}\oplus Y\),
large receiver \(J^-\oplus Y\) and small receiver \(J^-\)
at that character. Here \(J^-\) is totally negative
of rank \(2k\). At the unimodular index of \(J^-\) unfold
as in Section~\ref{sec:exchange-top}. The contribution is
zero for every rapid large datum, by the vanishing on
\(Y\). Indeed the finite slice is the product of the
prescribed finite slices at \(J^-\) and the square
determinant test on \(Y\); the real slice is an integral
of pure tensors by the resolution into Gaussian translates.
The \(Y\)-period is zero on each pure tensor by
Lemma~\ref{lem:exchange-equal-rank-constant}.
Weighted Gaussian bounds as in the top unfolding justify
this integration.

A full-rank frame \(D\) of any other real signature has a
positive line at some real place. At an orbit representative
\(h\) its stabilizer integral \(T_h\) is invariant under
\(U((h^{-1}D)^\perp)\), by right translation in the quotient.
Choose a real receiver isometry \(s\) putting a line of
\(s^{-1}h^{-1}D\) in the fixed positive subspace. In
\(T_h(v)=T_{hs}(\omega(1,s^{-1})v)\) expand the translated
vector into coherent vectors. The projection of the aligned
frame onto the \(2k+q+1\) negative coordinates has rank at
most \(2k-1\). For each coherent vector take
also the negative projections of the \(q+1\) negative
source coordinates of \(Y\).
Their span together with the frame projections has
dimension at most \(2k+q\). Choose a unit negative
line perpendicular to this span. Rotation on that line
fixes the frame and is allowed in the stabilizer
integral. If the rotation is by \(\bar z\), the vacuum
factor in the reduced Weil action is
\(z^{p_Y-(\dim Y/2-\mu_\tau)}=z^{k+\mu_\tau}\).
The negative source coherent parameters on that line
are zero by its choice. The remaining parameters
contribute only nonnegative powers of \(z\), by the
holomorphic Gaussian expansion. The circle average
is therefore zero. More explicitly the coherent
exponential in those parameters has a uniformly
convergent power series on the circle, to which the
positive vacuum power is applied before integrating.
The chosen line may depend on the coherent vector:
the stabilizer integral is invariant under every
such rotation, so its value on each coherent vector
is zero. Absolute unfolding and continuity give the
vanishing on every rapid datum. The Fourier
determination now gives vanishing of the large theta
integral at the standard tests.

Remove \(2k+q+1\) planes from \(X\) and \(J^-\oplus Y\)
to obtain \(J\) and the zero space. Take the lower
Gaussian for this rank-zero receiver, and lift it
back to a determinant vector upstairs by the cone
surjectivity in Section~\ref{sec:exchange-one-plane},
with \(j_\tau=\mu_\tau-k\). The smaller integral is
zero at every step under the supposed vanishing upstairs,
since its multiplier is nonzero. At rank zero and
\(g=1\) the finite vacuum value and real Gaussian are
both one, a contradiction. This proves nonvanishing
of some rapid \(v_1\).

Fix such a vector. Apply \eqref{eq:exchange-implicit-constant}
with source \(J\), first with receivers \(V_0=J,U_0=0\)
and then with \(V_0=0,U_0=J\).
In the first application the small datum is the
rank-zero vacuum. If the resulting datum on \((J,J)\)
is \(y\), use it as the small datum in the second application.
The two scalars \(b_\nu,c_\nu\) satisfy
\[
D_1|b_\nu|^2=\Pi_S(\nu,k)R_\nu,\qquad
D_2|c_\nu|^2=\Pi_S(\nu,-k)R_\nu .
\]
In the first identity, multiplication by \(a_J(\det g)^{-1}\)
converts the large kernel to the one with both characters
\(a_J\). The small rank-zero kernel acquires the same
factor. Hence the resulting equal-rank theta integral on
\(J\) at the square determinant test is the constant \(b_\nu\).
In the second application use the same square datum and
both characters \(a_J\) under the small integral. Integrate
over \(g\in[U(J)]\). Both groups are definite and have
compact quotients, so Fubini is applicable.
On the right it yields \(c_\nu b_\nu\vol[U(J)]\).
On the left the rank-zero output is the value \(d_0\) of the
fixed resulting real datum times \(\vol[U(J)]\).
In particular \(d_0=c_\nu b_\nu\). Taking absolute squares
and using \(\Pi_S(\nu,k)\Pi_S(\nu,-k)=1\) gives
\[
R_\nu^2=D_1D_2|d_0|^2.
\]
Some \(R_\nu\) is positive by the preceding construction,
and all are nonnegative. Thus they equal the same positive
constant. Substitution in \eqref{eq:exchange-implicit-constant}
gives the normalized exchange for the spaces and the
positive weights in question.
