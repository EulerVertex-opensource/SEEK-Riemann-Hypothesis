---
type: proposition
title: "The norm at the principal level"
status: draft
source:
  kind: "original"
  location: "sections/comparison-rallis.tex, lines 1-200 (running text of the manuscript)"
depends_on: ["text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_the_two_projections_in_the_period_identity", "text_weights_and_measures"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_angular_character_upsilon", "def_auxiliary_pairs_and_cuts", "def_denominator_constants", "def_finite_ideles_a_f_and_u_j", "def_haar_measures_on_unitary_groups", "def_nominal_order_and_labels", "def_residue_characters_and_lift_characters", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-comparison-rallis"]
---

The assertions established in this passage of the running text (`sections/comparison-rallis.tex, lines 1-200 (running text of the manuscript)`, under the heading “The norm at the principal level”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:comparison-rallis`.

For use in the doubling formula set
\begin{equation}\label{eq:rallis-comparison-mass}
\begin{split}
c_\eta&=
\frac{g_Q^2\prod_{w\in Q}(Nw)^{tr}}
{|R|^{nr}|\mathrm{GL}_r(R)|},\\
\delta_\eta&=[K_{0,V}:K_\eta]\,
\frac{g_Q^2\prod_{w\in Q}(Nw)^{tr}}{|\mathrm{GL}_r(R)|}.
\end{split}
\end{equation}
There are \(tr\) free residue entries at each \(w\in Q\)
and none at \(\mathcal M\), which gives the numerator.
Each residue matrix has mass \(|R|^{-nr}\) in the finite
oscillator inner product, since the original matrix lattice
has volume one. The support matrices are primitive, with the
same left inverse \(i_w^{\mathsf t}\) modulo \(w\). If \(D\)
and \(Dg_w\) both belong to the support in the integral lifts,
left inverses for the two primitive matrices show that \(g_w\)
and \(g_w^{-1}\) have integral entries. Reducing the two
left-inverse identities now gives \(g_w=1\bmod w\).
On that congruence group the determinant character is trivial.
Thus, on the elements integral off \(S\cup\bar S\), the
finite matrix coefficient of the datum in
\eqref{eq:rallis-comparison-residue} equals its squared norm
on \(J\) and vanishes outside \(J\). The volume of \(J\) is
\(|\mathrm{GL}_r(R)|^{-1}\), yielding \(c_\eta\). The source
principal level contains \(J\).

## Proof

*Transcribed verbatim: sections/comparison-rallis.tex, lines 1-200 (running text of the manuscript).*

\subsection{The norm at the principal level}
\label{sec:comparison-rallis}

For the fixed step \(j\), let \(V=I_{r+t}\) be the receiver,
\(W_j\) the rank-\(r\) source, and \(\mathcal W_j\) its good
forms at level \(g\).
We compute the norm of the auxiliary lift using the residue test
on matrices, and use a second Schwartz function to isolate its
integral finite contribution. The same computation applies to
the whole principal space of the prescribed real type.

Let \(Q\) be the support of \(\eta\), \(S=\mathcal M\cup Q\),
and \(R=\prod_{w\in S}k_w\), where \(k_w=\F_w\). Write
\(n=r+t\), \(K_\eta\) for the level on \(V\), and \(J\) for the
kernel of reduction to \(\mathrm{GL}_r(R)\) on the source.
Conjugate places are read by inverse transpose. Write \(i\) for
the inclusion of the \(r\) designated coordinates in \(R^n\) and
put
\[
g_Q=\prod_{w\in Q}|\mathrm{GL}_r(k_w)|.
\]
The Schwartz function with residue values \(F_\eta(D)\) below is
read with the standard finite vacuum away from \(S\cup\bar S\).
On the residue matrices its values are
\begin{equation}\label{eq:rallis-comparison-residue}
F_\eta(D)=g_Q\,\mathbf 1\bigl[
D_w=i_w\ (w\in\mathcal M),\
i_w^{\mathsf t}D_w=1\ (w\in Q)
\bigr].
\end{equation}
Indeed the original datum at \(Q\) has factor
\(\eta_w(\det(i_w^{\mathsf t}D_w))\), extended by zero.
If \(i_w^{\mathsf t}D_w\) is invertible, precisely one right
translate by \(\mathrm{GL}_r(k_w)\) makes this top block the
identity. In the sum of the translates of its indicator, the
Weil determinant character restores the original factor. If the
block is singular, every term is zero. The lifts of the translating
matrices are integral, and trivial at \(\mathcal M\). The source
forms are right invariant under those lifts, so after integration
each summand gives the same lift. This gives \(g_Q\) in
\eqref{eq:rallis-comparison-residue}, including \(g_\varnothing=1\).
The argument also works with \(Q\) held fixed for powers of a
character.

For use in the doubling formula set
\begin{equation}\label{eq:rallis-comparison-mass}
\begin{split}
c_\eta&=
\frac{g_Q^2\prod_{w\in Q}(Nw)^{tr}}
{|R|^{nr}|\mathrm{GL}_r(R)|},\\
\delta_\eta&=[K_{0,V}:K_\eta]\,
\frac{g_Q^2\prod_{w\in Q}(Nw)^{tr}}{|\mathrm{GL}_r(R)|}.
\end{split}
\end{equation}
There are \(tr\) free residue entries at each \(w\in Q\)
and none at \(\mathcal M\), which gives the numerator.
Each residue matrix has mass \(|R|^{-nr}\) in the finite
oscillator inner product, since the original matrix lattice
has volume one. The support matrices are primitive, with the
same left inverse \(i_w^{\mathsf t}\) modulo \(w\). If \(D\)
and \(Dg_w\) both belong to the support in the integral lifts,
left inverses for the two primitive matrices show that \(g_w\)
and \(g_w^{-1}\) have integral entries. Reducing the two
left-inverse identities now gives \(g_w=1\bmod w\).
On that congruence group the determinant character is trivial.
Thus, on the elements integral off \(S\cup\bar S\), the
finite matrix coefficient of the datum in
\eqref{eq:rallis-comparison-residue} equals its squared norm
on \(J\) and vanishes outside \(J\). The volume of \(J\) is
\(|\mathrm{GL}_r(R)|^{-1}\), yielding \(c_\eta\). The source
principal level contains \(J\).

We specify the real factor as well. Let \(\lambda_v(p)\) be the
ordered source parameter of Section~\ref{sec:hermitian-spaces},
with \(p\) starting at zero. Set \(a=k+j-1\), and on the
receiver place the \(t\) added coordinates between the first \(a\)
and the last \(r-a\) inherited coordinates. In this numbering
the doubled receiver parameters are
\[
\begin{cases}
r-2a+2(\lambda_v(p)+w_j(v)),
&\text{at the inherited position }p,\\
r-2a+t-1-2u,       &\text{at the added position }0\le u<t .
\end{cases}
\]
To obtain this list from the two column shapes, take successive
differences on the positive columns and reversed differences on
the negative columns. The clipping endpoints in
Section~\ref{sec:fit-twists} place the added block between them.
In the weight of the negative columns, reflection of the column
height \(s\) to \(n-s\) adds their total column multiplicity to
every coordinate. The determinant exponent subtracts that
multiplicity. The remaining sums telescope to the displayed
parameters, with the common shift \(r-2a\).
The two splitting characters are
\(\upsilon_1^{\,r-a}\) and
\(b_\eta=\mu_j^0\eta\,\upsilon_1^{\,n/2}\).
Subtracting the vacuum shifts gives the pair of opposite
entries \(2(\lambda_v(p)+w_j(v))\) and
\(-2(\lambda_v(p)+w_j(v))\) at each inherited position.
The added centered entries are \(t-1-2u\) because \(t\) is odd.
For \(p<a\), \(\lambda_v(p)+w_j(v)>t/2\).
In the part \(\lambda_v(p)=h_2-w_{p+2-k}(v)\) this follows
from \(p+2-k\le j\). For \(p\ge a\) one has \(p+2-k\ge j+1\)
and \(w_{p+2-k}-w_j\ge h=2h_2\), so
\(\lambda_v(p)+w_j(v)<-t/2\). Across opposite signs the
source gap is at least \(h\). The receiver is definite.
The lowest compact weights match by the same subtraction of the
vacuum and count of columns as in
Section~\ref{sec:seesaw-projections}. Thus the highest polynomial
of the two Weyl shapes on \(V\) is the joint harmonic \(v_j\)
for these two types. Use the Fischer product
\((\overline P(\partial)Q)(0)\) and vacuum norm one.
The real vector and its product are independent of the
weight-zero twist.

Let \(e_j\) be the lowest-type coefficient idempotent on the
source, using the real Haar measure already fixed. Define
\[
J_j=\int_{U(W_j)_\infty}
\langle v_j,\omega_\infty(x,1)v_j\rangle
\frac{\overline{e_j(x)}}{e_j(1)}\,dx .
\]
To prove positivity, work first at one real place. The
two highest vectors span corresponding compact highest lines
and generate copies of the same irreducible compact type \(E_0\)
in the oscillator representation and the dual discrete series.
With probability Haar on the compact group, averaging their
tensor with the second factor conjugated gives
\(d_0^{-1}\sum_a j_1 v_a\otimes\overline{j_2 v_a}\), where
\(d_0=\dim E_0\), the vectors \(v_a\) form an orthonormal basis, and \(j_1,j_2\)
are the two compact embeddings. The mixed coefficient integral
becomes \(d_0^{-2}\) times the integral of the trace of the
product of the two compressed Cartan operators. These averages
are justified since the lowest coefficient is integrable in
the gap of the source and the oscillator coefficient is bounded
by its squared norm.

On a positive Cartan element the discrete-series compression
is positive. In the polar integral for that coefficient
\cite[Theorem~6.3 and equation~(26)]{SunMatrixCoefficients}, it is a
Gram matrix of the compact translates of the lowest line,
weighted by a positive character of the Cartan part.
The Levi of the discrete-series Borel is a torus fixed by \(\theta\).
In Sun's formula the holomorphic extension of its unitary character
takes the value \(|\chi(y)|^2\) at \(y\overline{\theta(y^{-1})}\).
For the oscillator compression let \(Y=Y^*\) be the
Cartan generator, anticommuting with the source signature
matrix \(J_W\). For an eigenvalue pair \(\nu,-\nu\) of \(Y\),
write \(E_\nu\) for the sum of its two spectral projections
and \(N_\nu\) for their difference. On Fock polynomials use
the derived operators
\begin{align*}
A&=d\omega(Y\otimes1),&
N&=d\omega(N_\nu\otimes1),\\
S'&=d\omega(J_WN_\nu\otimes J_V),&
H&=d\omega(J_WE_\nu\otimes J_V).
\end{align*}
The lowering equation is \(NP=S'P\) on the joint harmonics.
Multiplication of the indicated matrices gives
\([A,N]=0\), \([A,S']=-2\nu H\), \([A,H]=-2\nu S'\).
The operator \(N\) is skew adjoint, whereas \(S',H\) are
self-adjoint for the Fischer product. The degree-preserving
operators \(H_\mu\) for the different pairs commute. For the
lowering operators \(L_\nu=N_\nu-S'_\nu\) the same matrix
multiplication gives \([H_\mu,L_\nu]=-2\delta_{\mu\nu}L_\nu\),
so the \(H_\mu\) preserve their common kernel. If \(HP=m_\nu P\),
moving \(S'\pm H\) past
\(\omega(\exp(sY))\) and using \(NQ=S'Q\) on another harmonic
\(Q\) gives
\[
\langle Q,\omega(\exp(sY))NP\rangle
=-m_\nu\tanh(\nu s)
\langle Q,\omega(\exp(sY))P\rangle .
\]
For this move, the two commutator eigenvalues are
\(-2\nu,2\nu\), and the coefficient of \(H\) after elimination
is \(-\sinh(2\nu s)/(1+\cosh(2\nu s))\).
Polynomial vectors are analytic for these operators. Indeed a
quadratic creation or annihilation operator has norm
\(O(d+2)\) on degree at most \(d\) and changes it by at most
two. Its iterates on a fixed polynomial have bounds
\(C^q q!\) after enlarging \(C\). Differentiating the matrix
coefficient and summing the last display over the eigenvalue
pairs gives the positive multiplier
\(\prod_{\nu>0}(\cosh\nu)^{-m_\nu}\) from \(s=0\) to \(s=1\).
Thus the oscillator compression is positive. At the identity
the product trace is strictly positive, and by continuity its
integral is positive. Multiplication over the real places gives
the assertion about \(J_j\).

This calculation applies also to the indefinite receivers below.
It uses the source lowering equations and \(J_V^2=1\), with the
actual receiver signature matrix. For a joint highest harmonic
of a matched pair, the source coefficient is integrable by the
same gap bound. The positive Cartan compressions then give a
strictly positive matrix element of the source idempotent at the
harmonic. Its projection is consequently a nonzero vector on
the lowest line of the unique real partner.
