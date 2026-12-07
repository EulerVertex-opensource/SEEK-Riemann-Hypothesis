---
type: proposition
title: "Finite measures for the open cell"
status: draft
source:
  kind: "original"
  location: "sections/finite-cell.tex, lines 1-114 (running text of the manuscript)"
depends_on: ["text_frame_coordinates_and_local_disintegration"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_haar_measures_on_unitary_groups", "def_index_of_a_tuple", "def_principal_level_k_g", "def_residue_characters_and_lift_characters", "def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-finite-cell"]
---

The assertions established in this passage of the running text (`sections/finite-cell.tex, lines 1-114 (running text of the manuscript)`, under the heading “Finite measures for the open cell”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

The mass of \(\mathsf U\cap K\) is one and
\([\mathsf U\cap K:\mathsf U\cap K_1]=1/m_g\), with \(K_1=K(g)\).
Unfolding this subgroup leaves \(\Theta(\mathsf U K)\)
for \(M(K)\). A nonempty last stabilizer fiber is a coset of
\(H_0\cap K\), of mass one. Starting each preceding quotient
at a point of \(K\) by a stabilizer translation, its orbit
points are integral, so enlarging to the integral norm fiber
costs at most \(\zeta_R(m_f)\). Conversely unit pivots with
integral remaining coordinates have mass at least
\(\vol(R^\times)\) and have representatives in \(K\).
For the last step, if \(u\) is isotropic with \(h(u,x)\) the
\(z\)-coordinate and \(\beta=h(u,e)\in R^\times\), the map
\[
x\longmapsto x+u h(e-z,x)
-\beta^{-1}\bigl(e-z+h(e-z,e)u\bigr)h(u,x)
\]
preserves the form for \(h(e,e)=h(z,z)\) and sends \(e\) to
\(z\). Its inverse is integral by unimodularity. Thus
\begin{equation}\label{eq:finite-cell-haar}
\vol(R^\times)^n\le M(K)\le\zeta_R(m_f)^n\le 1+2^{-n}.
\end{equation}
For the last bound use \(\zeta_R(s)\le\zeta_E(s)\le
\zeta(s)^{[E:\Q]}\), \(\log\zeta(s)\le2^{1-s}\) for \(s\ge3\),
and \(n[E:\Q]\le2^{2\varrho}\) with \(m_f=n+2\varrho+4\).

Set \(K_1=K(g)\) in this finite group. Define
\(\chi_g(ux)=\psi(g^{-1}\sigma(u))\) for \(u\in\mathsf U\)
and \(x\in K_1\), and set it equal to zero elsewhere.
Here \(\sigma\) is the sum of the specified simple-root
entries. For \(K_1\subseteq Z\subseteq K\) with \(K_1Z=Z\), define
\[
W_Z(y)_a=\chi_g(ya^{-1}),\quad a\in K_1\backslash Z,
\qquad
R_Z=\frac{M(Z)M(K_1)}{m_g^2}.
\]
The character is trivial on \(\mathsf U\cap K_1\), so these
formulas are independent of the choices of representatives.
Use the Hermitian pairing linear in the second argument.
For \(a\in K_1\backslash Z\), the set of \(u\in\mathsf U\)
with \(uy\in K_1a\) is empty if \(\chi_g(ya^{-1})=0\).
Otherwise, choosing one such \(u_a\), it is
\((\mathsf U\cap K_1)u_a\), of Haar mass \(m_g\).
On this coset, \(1_Z(uy)=1\), and left \(\mathsf U\)-covariance
and right \(K_1\)-invariance give
\(\chi_g(uyx(uy)^{-1})=\overline{\chi_g(ya^{-1})}\chi_g(yxa^{-1})\).
Summing over \(K_1\backslash Z\) gives
\begin{equation}\label{eq:finite-cell-phase-pair}
m_g\pa{W_Z(y)}{W_Z(yx)}
=\int_{\mathsf U}1_Z(uy)\chi_g(uyx(uy)^{-1})\,du .
\end{equation}
Write
\(P_Z=\iint|\pa{W_Z(y)}{W_Z(y')}|^2\,d\Theta(y)\,d\Theta(y')\).
For fixed \(y\) with \(u_0y\in K\), the inner product
vanishes unless \(y'\in\mathsf U K_1u_0y\). That set of
unipotent cosets has measure \(M(K_1)/m_g\). Also,
\(m_g|\pa{W_Z(y)}{W_Z(y')}|\le\int_{\mathsf U}1_Z(uy)\,du\le1\).
Squaring and unfolding once gives
\begin{equation}\label{eq:finite-cell-pairing-norm}
m_g P_Z\le R_Z .
\end{equation}

## Proof

*Transcribed verbatim: sections/finite-cell.tex, lines 1-114 (running text of the manuscript).*

\subsection{Finite measures for the open cell}
\label{sec:finite-cell-measures}

Put \(n=\varrho+1\). In this subsection and the next, write
\(A_f^0=\prod_{w\in S_f}E_w\), where \(S_f\) is closed under
conjugation and contains all places over \(g\). We may enlarge it
to make the finitely many rational pivots under consideration
units off \(S_f\), and to make all specified changes of lattice
basis integral off \(S_f\). Write \(R=\prod_{w\in S_f}\OO_w\),
\(I(a)=\operatorname{md}(a)^{-1}\) for the inverse additive
modulus on \(A_f^0\), and
\[
D(a)=[R:R\cap a^{-1}R].
\]
The Haar measures on \(A_f^0\) and its skew subspace give their
integer rings volume one. In the finite lattice frame, the
character \(\psi(z)=\psi_f(-z/\varpi)\), with \(z\) extended
by zero, is self-dual for this measure. Indeed, \(\varpi\)
generates the different. The trace pairing on the local integer
rings is surjective, also at places above two, since
\(E/E^+\) is unramified there.

Use the disintegration of Section~\ref{sec:open-cell-coordinates},
with \(\theta_n=\lambda\) normalized by \(\lambda(H_0\cap K)=1\);
\(K\) is the integral stabilizer at \(S_f\).
Write \(\Theta_l=\theta_{\ge l}\), \(\Theta=\Theta_0\), and
\(m_a(u)=\operatorname{md}(u)^{d_a+1/2}\) for \(a<\varrho\).
For \(u=\bar u\), the congruence ball of depth \(u\) has
\(\eta_a\)-mass \(m_a(u)\), with exponent \(1/2\) from the skew coordinate.
Then \(m_g=\prod_{a<\varrho}m_a(g)\) is the mass of
\(\mathsf U\cap K(g)\).

For \(m_f=3n+2\) and \(k=\iota+2m_f+3\), the smaller
unimodular middle lattice has an integral basis with at
least \(m_f+1\) hyperbolic planes. The residue trace
pairing supplies a unit-norm vector, whose orthogonal
projection splits it off integrally. Units of the fixed
ring are norms, so repeated splitting gives a diagonal
unit basis and the indicated hyperbolic planes. At the
last floor the plane spanned by the distinguished definite
vector and \(z\) has an isotropic vector pairing with \(x\)
by its \(z\)-coordinate, by the trace-one construction.

For the first coordinates \(u\in R^{m_f+1}\) of these
planes with content \(J\), the variable complementary
coordinates \(v\) give a norm term \(\operatorname{Tr}(\bar u\cdot v)\)
of density at most \([R:J]\). Its image is
\(\operatorname{Tr}(J)\), of index at most \([R:J]\) in the
fixed integer ring. The \(u\)'s have measure at most
\([R:J]^{-m_f-1}\), giving the uniform norm density bound
\(\zeta_R(m_f)=\sum_{J\ne0}[R:J]^{-m_f}\).
This argument works in the product of the local rings.

The mass of \(\mathsf U\cap K\) is one and
\([\mathsf U\cap K:\mathsf U\cap K_1]=1/m_g\), with \(K_1=K(g)\).
Unfolding this subgroup leaves \(\Theta(\mathsf U K)\)
for \(M(K)\). A nonempty last stabilizer fiber is a coset of
\(H_0\cap K\), of mass one. Starting each preceding quotient
at a point of \(K\) by a stabilizer translation, its orbit
points are integral, so enlarging to the integral norm fiber
costs at most \(\zeta_R(m_f)\). Conversely unit pivots with
integral remaining coordinates have mass at least
\(\vol(R^\times)\) and have representatives in \(K\).
For the last step, if \(u\) is isotropic with \(h(u,x)\) the
\(z\)-coordinate and \(\beta=h(u,e)\in R^\times\), the map
\[
x\longmapsto x+u h(e-z,x)
-\beta^{-1}\bigl(e-z+h(e-z,e)u\bigr)h(u,x)
\]
preserves the form for \(h(e,e)=h(z,z)\) and sends \(e\) to
\(z\). Its inverse is integral by unimodularity. Thus
\begin{equation}\label{eq:finite-cell-haar}
\vol(R^\times)^n\le M(K)\le\zeta_R(m_f)^n\le 1+2^{-n}.
\end{equation}
For the last bound use \(\zeta_R(s)\le\zeta_E(s)\le
\zeta(s)^{[E:\Q]}\), \(\log\zeta(s)\le2^{1-s}\) for \(s\ge3\),
and \(n[E:\Q]\le2^{2\varrho}\) with \(m_f=n+2\varrho+4\).

Set \(K_1=K(g)\) in this finite group. Define
\(\chi_g(ux)=\psi(g^{-1}\sigma(u))\) for \(u\in\mathsf U\)
and \(x\in K_1\), and set it equal to zero elsewhere.
Here \(\sigma\) is the sum of the specified simple-root
entries. For \(K_1\subseteq Z\subseteq K\) with \(K_1Z=Z\), define
\[
W_Z(y)_a=\chi_g(ya^{-1}),\quad a\in K_1\backslash Z,
\qquad
R_Z=\frac{M(Z)M(K_1)}{m_g^2}.
\]
The character is trivial on \(\mathsf U\cap K_1\), so these
formulas are independent of the choices of representatives.
Use the Hermitian pairing linear in the second argument.
For \(a\in K_1\backslash Z\), the set of \(u\in\mathsf U\)
with \(uy\in K_1a\) is empty if \(\chi_g(ya^{-1})=0\).
Otherwise, choosing one such \(u_a\), it is
\((\mathsf U\cap K_1)u_a\), of Haar mass \(m_g\).
On this coset, \(1_Z(uy)=1\), and left \(\mathsf U\)-covariance
and right \(K_1\)-invariance give
\(\chi_g(uyx(uy)^{-1})=\overline{\chi_g(ya^{-1})}\chi_g(yxa^{-1})\).
Summing over \(K_1\backslash Z\) gives
\begin{equation}\label{eq:finite-cell-phase-pair}
m_g\pa{W_Z(y)}{W_Z(yx)}
=\int_{\mathsf U}1_Z(uy)\chi_g(uyx(uy)^{-1})\,du .
\end{equation}
Write
\(P_Z=\iint|\pa{W_Z(y)}{W_Z(y')}|^2\,d\Theta(y)\,d\Theta(y')\).
For fixed \(y\) with \(u_0y\in K\), the inner product
vanishes unless \(y'\in\mathsf U K_1u_0y\). That set of
unipotent cosets has measure \(M(K_1)/m_g\). Also,
\(m_g|\pa{W_Z(y)}{W_Z(y')}|\le\int_{\mathsf U}1_Z(uy)\,du\le1\).
Squaring and unfolding once gives
\begin{equation}\label{eq:finite-cell-pairing-norm}
m_g P_Z\le R_Z .
\end{equation}
