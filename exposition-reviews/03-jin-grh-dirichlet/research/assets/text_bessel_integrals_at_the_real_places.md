---
type: proposition
title: "Bessel integrals at the real places"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 1-378 (running text of the manuscript)"
depends_on: []
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_finite_ideles_a_f_and_u_j", "def_haar_measures_on_unitary_groups", "def_modulus_prime_and_quadratic_character"]
tags: ["grh-manuscript", "sec-real-cell"]
---

The assertions established in this passage of the running text (`sections/real-cell.tex, lines 1-378 (running text of the manuscript)`, under the heading “Bessel integrals at the real places”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `app:real-cell`.

Let \(\lambda\) be the Harish--Chandra parameter of the
specified discrete series, with \(l=2\lambda\).
Order the roots by decreasing \(\lambda\) and let
\(\rho\) and \(\rho_c\) be half the sums of the positive
roots and the positive compact roots. Put
\(\mu=\lambda+\rho\), \(\Lambda=\mu-2\rho_c\).
In the positive block \(X\) of dimension \(k-1\) the
lowest type has weight zero. On the remaining \(2n\) coordinates
the signs are \((-1)^i\) and the weights \(\Lambda_i\)
are strictly decreasing in \([-3B,-B]\).
The compact type on \(H_0\) has weight \((a,0,\ldots,0)\),
with \(a\ge0\). We use \(B\ge1\), \(3B+a\le2b^2\), \(b\ge8n\),
\(|l_i|\le L\), and the same \(L\)-bound on twice the
Harish--Chandra parameter of the compact type.
Write \(\beta=b^3\) and \(T_0=(r+k)^2\log\beta\).
Suppose that \(|\lambda_i-\lambda_j|\ge500r^3+A\) for
opposite signs, where
\begin{equation}\label{eq:real-gap}
A\ge\max(3r^3 f,10^{30} T_0^3).
\end{equation}
The arguments below use \(r\ge348\), \(r+k+L+1\le b^3\), and
\(b^3\ge10^{12}\).
These inequalities specify the range of the real construction.

\paragraph{Decay and the local Gaussian estimate.}
Let \(D_z\) be the sign-block diagonal of the positive factor
\(z\) in \eqref{eq:real-FJ}. Since \(z^{-1}=JzJ\) and \(\det z=1\),
Jacobi and Fischer give \(\Delta_{S^c}(z)=\Delta_S(z)\ge1\).
Split the weight order into runs of equal sign with partial
unions \(S_i\). Fischer bounds \(\det D_z\) by the product of
the run minors. Applying it to the complement of a run bounds
its minor by \(\Delta_{S_{i-1}}\Delta_{S_i}\).
At each boundary of runs the weight difference of \(\mu\)
is at least \(500r^3+A\), since the two \(\rho\) entries are
in decreasing order. Thus, for \(0\le c\le500r^3+A\),
\[
m_{-\mu}(z)^2=m_\mu(z)^2\ge(\det D_z)^c .
\]
This holds for \(k^* z k\) with the same \(\det D_z\).
Cauchy--Schwarz in \eqref{eq:real-FJ} consequently gives
\(|\psi_0(g)|^2\le(\det D_z)^{-c}\).
In the positive Cartan blocks with parameters \(t_i\ge0\),
\(\det D_z=\prod_i\cosh^2(t_i)\), the largest singular
value is \(\exp(\max t_i)\), and the squared Hilbert--Schmidt
norm of the off-sign block of \(g\) is \(2\sum_i\sinh^2(t_i)\).
It follows that
\begin{equation}\label{eq:real-coefficient-decay}
|\psi_0(g)|\le(2/\|g\|)^c,\qquad
|\psi_0(g)|^4\le(1+\|g-D_g\|_{\rm HS}^2)^{-c}.
\end{equation}
Here \(D_g\) is the sign-block diagonal of \(g\) itself.

For either the noncompact or compact coefficient, if
\(\|g-1\|_{\rm HS}=\delta\) and
\(\delta T_0\le10^{-12}\), then for some \(0\le u_g\le1\)
\begin{equation}\label{eq:real-gaussian-coeff}
\left|\psi_0(g)
e^{-\tr(\diag(\Lambda)\log g)}-u_g\right|
\le u_g/10+e^{-100T_0}.
\end{equation}
Use Hilbert--Schmidt norms for commutators. For \(X=g-1\)
put \(y=(1-u)g(1-v)\), where \(u,v\) are the two strictly
triangular parts of \(X\) within signs, with \(u\) supported
on \(\lambda_i<\lambda_j\). The shifts give \(\psi_0(g)=\Phi(1,y)\).
For a lower-segment projector \(P\) put \(A_P=[P,X]\).
\begin{equation}\label{eq:real-minor-expansion}
\begin{aligned}
\log\Delta_P(k^*yk)&=\tr(P\log g)+\tfrac14\|A_P\|^2+r_P(k),\\
|r_P(k)|&\le
2\cdot10^5\delta\bigl(\|A_P\|^2+\|[P,k]\|^2\bigr).
\end{aligned}
\end{equation}
Indeed for any orthogonal projector \(Q\) and
\(\|H\|_{\rm HS}\le 1/100\), the power series gives
\[
\begin{aligned}
\log\det(1+QH)
&=\tr(Q\log(1+H))-\tfrac14\tr([Q,H]^2)+R,\\
|R|&\le16\|H\|_{\rm HS}\|[Q,H]\|^2.
\end{aligned}
\]
In the difference of the degree-\(m\) traces each path crosses
between \(Q\) and \(1-Q\) twice or more. Its sum is bounded by
\(2^m\|H\|_{\rm HS}^{m-2}\|[Q,H]\|^2\) for \(m\ge3\), and
degree two gives the commutator term. For \(H=y-1\),
\(\|H\|_{\rm HS}\le4\delta\) and
\(\|[P,H]-(A_P)_{\rm off}\|\le7\delta\|A_P\|\) by multiplication.
The shifts preserve the determinant and upper-segment minor.
Subtract the expansion for the upper segment from the determinant
expansion to obtain the quadratic term
\(\tfrac14\tr(A_P^2)-\tfrac12\tr((A_P)_{\rm off}^2)\).
Since \(\|A_P^*-JA_PJ\|\le3\delta\|A_P\|\) by unitarity, this
is \(\|A_P\|^2/4\) to within \(1000\delta\|A_P\|^2\).

\paragraph{Nonvanishing and the size of the peak.}
Put \(g_s=x^{-1}s x\) in the sign frame, \(h_s=h\), and
\(\phi(s)=\sigma_{\mathsf U}(u)-\overline{\sigma_{\mathsf U}(u)}\).
Set
\(\vartheta(s)=\psi_0(g_s)\overline{(h_s)_{00}^a}e^{-\phi(s)}\).
We show, with \(R_*=(r+k)^2\),
\begin{equation}\label{eq:real-peak-laplace}
ds\{s:\|g_s-1\|\le1\}\le
\beta^{20R_*}\left|\int\vartheta(s)\,ds\right|.
\end{equation}
Set \(e_*=10^{-13}/T_0\). If
\(\|g_s-D_{g_s}\|_{\rm HS}\ge e_*\), then
\eqref{eq:real-coefficient-decay} and \eqref{eq:real-gap}
give \(|\vartheta(s)|\le \beta^{-100R_*}\).
Independently
\(|\vartheta(s)|\le (2/\|g_s\|)^{16R_*}\).
The geometric mean of these bounds is
\(\beta^{-50R_*}(2/\|g_s\|)^{8R_*}\).

## Proof

*Transcribed verbatim: sections/real-cell.tex, lines 1-378 (running text of the manuscript).*

\subsection{Bessel integrals at the real places}\label{app:real-cell}

At a fixed infinite place use the scaled frame of
Section~\ref{sec:open-cell-coordinates}, with Hermitian involution \(J\).
Its pointwise stabilizer is \(\mathsf U^0H_0\) with \(H_0=U(k)\).
Use the compact-dual normalization, so
\(\vol U(d)=\prod_{a=1}^d2\pi^a/(a-1)!\) is the volume before
normalizing, and \(H_0\) has probability measure. The quotient
\(d\dot y\) on \(\mathsf U\backslash G\) uses Lebesgue measures
in the free entries of \(\mathsf U^0\) and the upper triangular
entries of \(\mathsf U/\mathsf U^0\). Put
\[
R_c=b^{6n+2},\qquad R_B=b^{2n^2},\qquad
\sigma(y)=\min_{s\in\mathsf U H_0}(1+\|sy\|).
\]
The minimum exists by closedness and properness. Write
\(\mathcal B_R=\{y:\|y^{-1}F_a\|\le R\text{ for every }a\}\)
for the frame box.

\subsubsection{The real Bessel functions}\label{sec:real-bessel-existence}

Let \(\lambda\) be the Harish--Chandra parameter of the
specified discrete series, with \(l=2\lambda\).
Order the roots by decreasing \(\lambda\) and let
\(\rho\) and \(\rho_c\) be half the sums of the positive
roots and the positive compact roots. Put
\(\mu=\lambda+\rho\), \(\Lambda=\mu-2\rho_c\).
In the positive block \(X\) of dimension \(k-1\) the
lowest type has weight zero. On the remaining \(2n\) coordinates
the signs are \((-1)^i\) and the weights \(\Lambda_i\)
are strictly decreasing in \([-3B,-B]\).
The compact type on \(H_0\) has weight \((a,0,\ldots,0)\),
with \(a\ge0\). We use \(B\ge1\), \(3B+a\le2b^2\), \(b\ge8n\),
\(|l_i|\le L\), and the same \(L\)-bound on twice the
Harish--Chandra parameter of the compact type.
Write \(\beta=b^3\) and \(T_0=(r+k)^2\log\beta\).
Suppose that \(|\lambda_i-\lambda_j|\ge500r^3+A\) for
opposite signs, where
\begin{equation}\label{eq:real-gap}
A\ge\max(3r^3 f,10^{30} T_0^3).
\end{equation}
The arguments below use \(r\ge348\), \(r+k+L+1\le b^3\), and
\(b^3\ge10^{12}\).
These inequalities specify the range of the real construction.

\paragraph{The coefficient formula.}
For integral \(w\), let \(m_w(A)\) be the product over integer
thresholds \(t\) of the principal minor on \(w_i\ge t\),
dividing a factor by \(\det A\) when \(t\le0\).
The factors outside the weight range cancel.
For a unit lowest-type vector the diagonal coefficient is
\begin{equation}\label{eq:real-FJ}
\psi_0(pzq^{-1})=
c_\Lambda^{-1}\int_K
\frac{m_\Lambda(pk)\overline{m_\Lambda(qk)}}
{m_{-\mu}(k^*zk)}\,dk,\qquad
c_\Lambda=\int_K|m_\Lambda(k)|^2\,dk .
\end{equation}
Here \(p,q\in K\), \(z>0\) belongs to the group, and \(dk\) is
probability Haar. In \cite[Theorem~6.3 and (26)]{SunMatrixCoefficients}
use the \(\theta\)-stable Borel with the indicated root order and
torus character \(\lambda-\rho\). Adding \(2(\rho-\rho_c)\) gives
the bottom weight \(\Lambda\), and adding \(2\rho\) gives the
torus exponent \(\mu\) in the integral. Apply (26) to \(z^{1/2}\)
and invert the compact variable. In the complex Iwasawa
decomposition \(k^*z^{1/2}=n a u\), the trailing minors of
\(k^*zk=n aa^*n^*\) give the torus factor \(m_{-\mu}(k^*zk)^{-1}\).
The two compact factors on the highest vector give the numerator,
and Schur orthogonality gives the dimension \(c_\Lambda^{-1}\).
The compact coefficient for \(v_0=x_0^{\otimes a}\) is \(h_{00}^a\).

For use near the identity set
\[
\Phi(d,z)=c_\Lambda^{-1}\int_K
\frac{m_\Lambda(dk)\overline{m_\Lambda(k)}}{m_{-\mu}(k^*zk)}\,dk .
\]
For block-diagonal \(d\), \(\Phi(d,d^{-1}g)\) is independent
of \(d\) on the domain where \(d^{-1}g\) has positive Hermitian
part. By the complementary-minor identity its integrand is
\[
\frac{m_\Lambda(dk)m_\Lambda(k^{-1})}
{m_\mu(k^{-1}g^{-1}dk)}.
\]
For a block-diagonal derivative \(d Z\) put \(A=k^{-1}Zk\).
Triangular covariance in the directions \(\lambda_i\ge\lambda_j\)
leaves \(\sum_i(\Lambda_i-\mu_i)A_{ii}\) times the integrand.
For a same-sign pair \(\lambda_i<\lambda_j\) the variation in
direction \(E_{ij}\) equals the right derivative in \(k\), since
the extra left elementary matrices have triangular diagonal one.
Haar integration by parts moves it onto \(A_{ij}\), whose
derivative is \(A_{ii}-A_{jj}\). With the integration-by-parts
sign the sum is \(\sum_i(2\rho_c)_i A_{ii}\), canceling the
diagonal contribution. The domain is convex in \(d\), as the
equivalent positivity of the Hermitian part of \(g^{-1}d\) is
linear. Hence \(\psi_0(g)=\Phi(1,g)\) near \(1\).
The same splitting with \(d=1-u\) gives
\(\Phi(1,(1-u)g)=\Phi(1,g)\) for \(u\) strictly triangular in
the sign blocks with \(\lambda_i<\lambda_j\); use left
triangular covariance of \(m_\Lambda\). Since
\(\Phi(1,z^*)=\overline{\Phi(1,z)}\), the right shift uses
the opposite triangle.

\paragraph{Decay and the local Gaussian estimate.}
Let \(D_z\) be the sign-block diagonal of the positive factor
\(z\) in \eqref{eq:real-FJ}. Since \(z^{-1}=JzJ\) and \(\det z=1\),
Jacobi and Fischer give \(\Delta_{S^c}(z)=\Delta_S(z)\ge1\).
Split the weight order into runs of equal sign with partial
unions \(S_i\). Fischer bounds \(\det D_z\) by the product of
the run minors. Applying it to the complement of a run bounds
its minor by \(\Delta_{S_{i-1}}\Delta_{S_i}\).
At each boundary of runs the weight difference of \(\mu\)
is at least \(500r^3+A\), since the two \(\rho\) entries are
in decreasing order. Thus, for \(0\le c\le500r^3+A\),
\[
m_{-\mu}(z)^2=m_\mu(z)^2\ge(\det D_z)^c .
\]
This holds for \(k^* z k\) with the same \(\det D_z\).
Cauchy--Schwarz in \eqref{eq:real-FJ} consequently gives
\(|\psi_0(g)|^2\le(\det D_z)^{-c}\).
In the positive Cartan blocks with parameters \(t_i\ge0\),
\(\det D_z=\prod_i\cosh^2(t_i)\), the largest singular
value is \(\exp(\max t_i)\), and the squared Hilbert--Schmidt
norm of the off-sign block of \(g\) is \(2\sum_i\sinh^2(t_i)\).
It follows that
\begin{equation}\label{eq:real-coefficient-decay}
|\psi_0(g)|\le(2/\|g\|)^c,\qquad
|\psi_0(g)|^4\le(1+\|g-D_g\|_{\rm HS}^2)^{-c}.
\end{equation}
Here \(D_g\) is the sign-block diagonal of \(g\) itself.

For either the noncompact or compact coefficient, if
\(\|g-1\|_{\rm HS}=\delta\) and
\(\delta T_0\le10^{-12}\), then for some \(0\le u_g\le1\)
\begin{equation}\label{eq:real-gaussian-coeff}
\left|\psi_0(g)
e^{-\tr(\diag(\Lambda)\log g)}-u_g\right|
\le u_g/10+e^{-100T_0}.
\end{equation}
Use Hilbert--Schmidt norms for commutators. For \(X=g-1\)
put \(y=(1-u)g(1-v)\), where \(u,v\) are the two strictly
triangular parts of \(X\) within signs, with \(u\) supported
on \(\lambda_i<\lambda_j\). The shifts give \(\psi_0(g)=\Phi(1,y)\).
For a lower-segment projector \(P\) put \(A_P=[P,X]\).
\begin{equation}\label{eq:real-minor-expansion}
\begin{aligned}
\log\Delta_P(k^*yk)&=\tr(P\log g)+\tfrac14\|A_P\|^2+r_P(k),\\
|r_P(k)|&\le
2\cdot10^5\delta\bigl(\|A_P\|^2+\|[P,k]\|^2\bigr).
\end{aligned}
\end{equation}
Indeed for any orthogonal projector \(Q\) and
\(\|H\|_{\rm HS}\le 1/100\), the power series gives
\[
\begin{aligned}
\log\det(1+QH)
&=\tr(Q\log(1+H))-\tfrac14\tr([Q,H]^2)+R,\\
|R|&\le16\|H\|_{\rm HS}\|[Q,H]\|^2.
\end{aligned}
\]
In the difference of the degree-\(m\) traces each path crosses
between \(Q\) and \(1-Q\) twice or more. Its sum is bounded by
\(2^m\|H\|_{\rm HS}^{m-2}\|[Q,H]\|^2\) for \(m\ge3\), and
degree two gives the commutator term. For \(H=y-1\),
\(\|H\|_{\rm HS}\le4\delta\) and
\(\|[P,H]-(A_P)_{\rm off}\|\le7\delta\|A_P\|\) by multiplication.
The shifts preserve the determinant and upper-segment minor.
Subtract the expansion for the upper segment from the determinant
expansion to obtain the quadratic term
\(\tfrac14\tr(A_P^2)-\tfrac12\tr((A_P)_{\rm off}^2)\).
Since \(\|A_P^*-JA_PJ\|\le3\delta\|A_P\|\) by unitarity, this
is \(\|A_P\|^2/4\) to within \(1000\delta\|A_P\|^2\).

For \(Q=kPk^*\) and \(D=Q-P\), the diagonal blocks of \(D\)
have total trace norm \(\|D\|^2\), since \(PDP=-PD^2P\) and
\((1-P)D(1-P)=(1-P)D^2(1-P)\). In the off-diagonal trace
with \(\log y\), the term \((A_P)_{\rm off}\) pairs to zero
with \([P,D]\) because \(D\) preserves signs. The error is
at most \(8\delta\|D\|^2+12\delta\|D\|\|A_P\|\).
The change in the quadratic term is at most
\(20\delta(\|D\|^2+\|A_P\|^2)\) by
\([Q,H]-[P,H]=[D,H]\). This proves \eqref{eq:real-minor-expansion}
also in the compact case.

Summing \eqref{eq:real-minor-expansion} over the
thresholds of \(-\mu\) gives
\[
\begin{aligned}
\psi_0(g)e^{-\tr(\diag(\Lambda)\log g)}
&=e^{-q}\,c_\Lambda^{-1}\int_K|m_\Lambda(k)|^2
e^{-r(k)}\,dk,\\
|r(k)|&\le10^6\delta\bigl(q+H_\Lambda(k)/2+r^2\bigr),
\end{aligned}
\]
where \(H_w(A)=\sum_{i,j}|w_i-w_j||A_{ij}|^2\) and
\(q=H_\mu(X)/4\). In summing, use that \(k\) preserves
signs and \(|(\mu_i-\mu_j)-(\Lambda_i-\Lambda_j)|\le2r\)
there. The difference of the two linear phases is
bounded by \(2r^2\delta\).
For \(k\) unitary, each squared principal minor is
\(\det(1-Pk(1-P)k^*P)\) on its range. Bounding this
by the exponential of the negative trace gives
\(|m_\Lambda(k)|^2\le e^{-H_\Lambda(k)/2}\).
In the compact Weyl dimension formula each numerator factor
is at most \(L+r\). Thus \(c_\Lambda^{-1}\le e^{T_0}\).
When \(|r(k)|\le1/20\), the replacement
of \(e^{-r(k)}\) by \(1\) has error at most \(1/10\).
On the complement,
\(q+H_\Lambda(k)/2+r^2\ge5\cdot10^4 T_0\), so
the exponential bound and the displayed estimate on
\(|r(k)|\) make the error at most \(e^{-100T_0}\)
even after the dimension factor. This proves
\eqref{eq:real-gaussian-coeff} with \(u_g=e^{-q}\).

\paragraph{A point with uncancelled Bessel integral.}
Let \(x_0\) denote the distinguished positive unit vector in
the compact type, and use the sign basis for the noncompact
group. Put \(t_0=0\), \(t_{i+1}=\Lambda_i-a\)
for \(0\le i<2n\), and
\[
c_i^2=\prod_{j\ne i}|t_i-t_j|,\quad
q_0=c_0\sum_{i=0}^{2n-1}c_{i+1}^{-1}e_i,\quad
q_j=\sum_{i=0}^{2n-1}
c_{i+1}^{-1}t_{i+1}^{\,j}e_i\quad(j\ge1).
\]
The \(e_i\) are the steep coordinates of the sign basis.
The distinct integral nodes give \(c_i\ge1\). Lagrange
interpolation yields \(\sum_i(-1)^i P(t_i)/c_i^2=[t^{2n}]P(t)\)
for \(\deg P\le2n\). Since the sign of \(e_i\) is \(-(-1)^{i+1}\),
\(q_0\) is positive unit and orthogonal to \(q_1,\ldots,q_n\),
and \(h(q_j,q_l)=-\mathbf1_{j+l=2n}\) for positive \(j,l\)
with \(j+l\le2n\). Independence through \(q_n\) follows by
polynomial evaluation at the nodes. Witt extension gives a
real isometry \(x\) sending \(X\) to the other positive
coordinates, \(q_0\) to \(x_0\), and \(q_1,\ldots,q_n\) to
the ordered frame with \(f_n=z\).

To bound \(\sigma(x)\), let \(M_1=\max_{1\le a<2n}\|q_a\|\)
with \(\|q_a\|\le\sqrt{2n}(2b^2)^a\). Ordinary Gram--Schmidt
on \(q_1,\ldots,q_n\) gives residual vectors \(w_j\) of norms
between \(M_1^{-1}\) and \(M_1\), since \(q_{2n-j}\) pairs
with \(w_j\) with absolute value one and pairs to zero with
the earlier columns. The triangular change is realized by
\(\mathsf U\). The \(Jw_j/\|w_j\|^2\) for the isotropic \(w_j\)
are paired isotropic duals orthogonal to the last frame
column and have norms at most \(M_1\). A second Witt extension
fixing the frame realizes them in the infimum for \(\sigma\).
The resulting inverse matrix \(T\) has
\(TT^*=J+T(1-J)T^*\). The \(n\) negative unit directions are
the differences of paired isotropic columns divided by
\(\sqrt2\), and the last frame column. Their images have
norm at most \(M_1\) by orthogonality of the paired columns.
Thus \(\|T\|^2\le1+2nM_1^2\) and
\(\sigma(x)\le8nM_1\le b^{5n}\).

Write \(A=x\diag(\Lambda)x^{-1}\) in the original frame,
including the fixed orthonormal change from the sign basis.
On \(X\) it is zero, on \(x_0\) it is \(a x_0+c_0 f_1\),
and \(A f_j=a f_j+f_{j+1}\) for \(j<n\).
It is self-adjoint for the Hermitian form. For \(s=uh\)
in the Bessel subgroup write its three blocks relative to
the two isotropic spans and the middle:
\[
s=\begin{pmatrix} U&B&C\\0&h\oplus1&D\\0&0&U^{-*}\end{pmatrix}.
\]
Then
\begin{equation}\label{eq:real-peak-phase}
\tr(A(s-1))-a(h_{00}-1)
=\sigma_{\mathsf U}(u)-\overline{\sigma_{\mathsf U}(u)} .
\end{equation}
The isotropic blocks of the trace give
\(\sum_{j<\varrho}(U_{j,j+1}-\overline{U_{j,j+1}})\),
and the middle block gives \(a(h_{00}-1)\). The remaining
terms are \(B_{\varrho,z}-D_{z,\varrho}\), with
\(D_{z,\varrho}=\overline{B_{\varrho,z}}\) by unitarity in the
last column of \(U^{-*}\). Also \(\tr(s-1)=\tr(h-1)\), and
\(U(X)\) embeds diagonally in the zero-weight blocks.

\paragraph{Nonvanishing and the size of the peak.}
Put \(g_s=x^{-1}s x\) in the sign frame, \(h_s=h\), and
\(\phi(s)=\sigma_{\mathsf U}(u)-\overline{\sigma_{\mathsf U}(u)}\).
Set
\(\vartheta(s)=\psi_0(g_s)\overline{(h_s)_{00}^a}e^{-\phi(s)}\).
We show, with \(R_*=(r+k)^2\),
\begin{equation}\label{eq:real-peak-laplace}
ds\{s:\|g_s-1\|\le1\}\le
\beta^{20R_*}\left|\int\vartheta(s)\,ds\right|.
\end{equation}
Set \(e_*=10^{-13}/T_0\). If
\(\|g_s-D_{g_s}\|_{\rm HS}\ge e_*\), then
\eqref{eq:real-coefficient-decay} and \eqref{eq:real-gap}
give \(|\vartheta(s)|\le \beta^{-100R_*}\).
Independently
\(|\vartheta(s)|\le (2/\|g_s\|)^{16R_*}\).
The geometric mean of these bounds is
\(\beta^{-50R_*}(2/\|g_s\|)^{8R_*}\).

On the complementary region we may translate \(s\)
on the left by the common \(U(X)\) so that both
\(\|g_s-1\|_{\rm HS},\|h_s-1\|_{\rm HS}\le10e_*\),
without changing \(\vartheta\).
Let \(Q\) be the isometric inclusion of the zero-weight
block in the sign frame, \(P=QQ^*\), and \(c=(1-P)(g_s-1)\).
The signed row norm identities of \(J\)-unitarity,
weighted by \(-\Lambda_i\in[B,3B]\) off \(X\), give
\[
B\|c\|_{\rm HS}^2 -2\Re\tr(\diag(\Lambda)(g_s-1))
\le6B e_*^2 .
\]
The real part of this trace equals that for \(h_s\)
with its nonnegative compact weight, and is nonpositive.
So \(\|c\|_{\rm HS}\le\sqrt6 e_*\).
Let \(W_0=(1+c/2)^{-1}\), \(N_0=(g_s-1)W_0Q\).
The columns \(W_0Q=Q-(1-P)N_0/2\) and
\(g_s W_0Q=Q+P N_0+(1-P)N_0/2\) have the same form;
thus \(R=1+N_0^*Q\) is unitary on \(X\).
Use \(R\) in the common compact block. For the translated
matrix \(g_s'=1+T\), the off-sign norm is unchanged,
\((1-P)T=c\), and \(PTW_0Q=0\).
Taking the trace after multiplication by \(Q^*\) gives
\(\tr c-\tr T=\tr((T-c)(W_0-1))\).
The norm identities now give
\(\|T\|^2+2\Re\tr T\le2e_*^2\) and
\(-2\Re\tr c\le\|c\|^2\), with Hilbert--Schmidt norms.
Since \(\|W_0-1\|_{\rm HS}\le\|c\|_{\rm HS}\), these imply
\((\|T\|-\|c\|)^2\le2e_*^2+4\|c\|^2\).
Thus \(\|T\|<8e_*\). The trace identity now gives
\[
\|h_s'-1\|^2=-2\Re\tr T
\le \|c\|^2+2(\|T\|+\|c\|)\|c\|<100e_*^2 .
\]
Both coefficients and the phase are unchanged by this
translation because both vectors have weight zero on \(X\).

The trace difference \eqref{eq:real-peak-phase} holds for
\(\log g_s',\log h_s'\). Indeed the phase is additive, so its
\(m\)-th finite difference at integer powers of \(s'\) is zero
for \(m\ge2\). The weighted traces of \((g_s'-1)^m\) and
\((h_s'-1)^m\) therefore agree. Sum the logarithm series and
apply \eqref{eq:real-gaussian-coeff} to both coefficients.
After phase cancellation their product is nonnegative real
up to relative error \(1/4\) and absolute error \(4e^{-100T_0}\).
Hence in both regions
\[
4|\vartheta(s)|\le
8\left(\Re\vartheta(s)+
16\beta^{-50R_*}(2/\|g_s\|)^{8R_*}\right).
\]
For the absolute error in the second region one can use
\(\|g_s\|\le2\), since the rotation is unitary.

Let \(\mathfrak b=ds\{\|g_s-1\|\le1\}\).
A maximal \(\beta^{-8}/2\)-separated set there in the two
matrix spaces has cardinal at most
\((1+8\beta^8)^{2(r^2+k^2)}\le\beta^{18R_*}\).
Each covering ball lies in a right translate of
\(\max(\|g_s-1\|,\|h_s-1\|)\le\beta^{-8}\), since the
inverse norms at its center are at most two. Thus the smaller
neighborhood has measure at least \(\beta^{-18R_*}\mathfrak b\).
Both coefficients have modulus at least \(1/2\) there.
In fact for \(\|g-1\|\le(200(r+L+1)^5)^{-1}\) each
compressed logarithm in \(\Phi(1,g)\) is bounded by twice
its dimension times \(\|g-1\|\), so the summed inverse
minor product is within \(1/2\) of \(1\). This also applies
to the compact coefficient, or use \(h_{00}^a\).
Hence \(\int|\vartheta|\,ds\ge\beta^{-18R_*}\mathfrak b/4\).
The same packing gives
\(ds\{\|g_s\|\le u\}\le(1+4u^2)^{2r^2}\mathfrak b\) for
\(u\ge1\), and layer integration bounds
\(\int(2/\|g_s\|)^{8R_*}\,ds\) by \(16^{8R_*}\mathfrak b\).
Integration of the preceding pointwise bound gives
\[
\Re\int\vartheta\,ds
\ge \mathfrak b\bigl(\beta^{-18R_*}/8
-16^{8R_*+1}\beta^{-50R_*}\bigr)
\ge\mathfrak b\beta^{-20R_*}>0.
\]
This is \eqref{eq:real-peak-laplace}.
