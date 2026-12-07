---
type: proposition
title: "The top kernel and the genus average"
status: draft
source:
  kind: "original"
  location: "sections/finite-cell.tex, lines 601-875 (running text of the manuscript)"
depends_on: ["text_a_weighted_count_of_frequencies", "text_additive_summation_along_the_flag", "text_bessel_integrals_at_the_real_places", "text_bessel_integrals_at_the_real_places_11", "text_bessel_integrals_at_the_real_places_13", "text_bessel_integrals_at_the_real_places_15", "text_bessel_integrals_at_the_real_places_3", "text_bessel_integrals_at_the_real_places_5", "text_bessel_integrals_at_the_real_places_9", "text_finite_measures_for_the_open_cell", "text_frame_coordinates_and_local_disintegration", "text_subspace_and_congruence_counts", "text_the_bottom_term_for_the_marked_vectors", "text_the_class_lattices_in_the_two_link_sum", "text_the_finite_fourier_estimates", "text_the_measure_of_the_unipotent_quotient", "text_the_open_cell_and_its_local_estimates", "text_the_scale_of_the_open_cell_estimate"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_haar_measures_on_unitary_groups", "def_residue_characters_and_lift_characters"]
tags: ["grh-manuscript", "sec-finite-cell"]
---

The assertions established in this passage of the running text (`sections/finite-cell.tex, lines 601-875 (running text of the manuscript)`, under the heading “The top kernel and the genus average”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

For the exact factor let
\(R_{pq}=\pa{\rho_{p}B_{p,i}}{\rho_q B_{q,i}}\),
where \(B_{p,i}\) is the real cut correlation,
and suppose these Gram matrices are independent
of the middle matrix \(\sigma_i\) with the given
\(t\). The real application below uses just this
Gram identity. If
\(\rho_p\gamma_\varrho(p,1)=r_0\sqrt{G_t}\),
the contribution of each \((a,b)\) above is
\(G_t M(K_1)^2 r_0^2\|\sum_p\mathcal A_i(p)\|^2\).
Summing \(b\) and multiplying by the stabilizer
measure gives the coefficient
\[
\lambda(H_0\cap K_1)[Z:K_1]M(K_1)^2
=\frac{R_Z}{|\overline{\mathsf S}|\,|\bar U|},
\qquad |\bar U|=1/m_g .
\]
Indeed \(\lambda(H_0\cap K_1)=1/|\bar H_0|\)
and \(|\overline{\mathsf S}|=|\bar H_0||\bar U|\).
Integrating the fiberwise lower bound in
\eqref{eq:finite-cell-genus}, with the same
disintegration used in \(J_n\), now gives
\begin{equation}\label{eq:finite-cell-packet}
r_0^2\sum_i\left\|\sum_p\mathcal A_i(p)\right\|^2
\le (1+b^{-6})C_*\Re\sum_{p,q}R_{pq}J_n(p,q;t,L),
\end{equation}
where \(C_*=|\overline{\mathsf S}|\,|\bar U|\,\#\{c\}\,c_*\).

## Proof

*Transcribed verbatim: sections/finite-cell.tex, lines 601-875 (running text of the manuscript).*

\subsection{The top kernel and the genus average}
\label{sec:finite-cell-packets}

Take the correlation \(C_p(l)\) of
Section~\ref{sec:open-cell-coordinates} for \(V=W_Z\), with
\(M^{\rm top}=M^{\rm mid}=\lambda*\theta_\varrho\).
Let \(L\) be a compact open additive subgroup of
\(A_f^0\). The top finite kernel for heads with common
last entry \(t\) is
\[
J_n(p,q;t,L)=\frac{1}{R_Z\vol(L)}
\int_{h(z,l^{-1}z)-t\in L}
\pa{C_p(l)}{C_q(l)}\,dM^{\rm top}(l).
\]
It is a positive semidefinite matrix on such heads.
In the defining correlation the two arguments
belong to \(\mathsf U K\) and differ by the full Weyl
element and a middle-group element. The leading-minor
bounds and triangular substitution confine \(y\) to a
compact set uniformly for heads near \(p\).
Right invariance under \(K_1\) then gives local
constancy of \(C_p(l)\) for nearby heads and small
right translations of \(l\), uniformly in \(l\).
Together with the open slab condition this also gives
continuity of the top kernel.

For \(j\le\varrho\) put \(J_j=\mathcal I_j(p,q;1)/R_Z\).
The common-pivot identities of Section~\ref{sec:open-cell-coordinates}
apply to these forms. In the last one the slab average multiplies
the Fourier integral by
\(\vol(L)^{-1}\int_L\psi(-\xi u)\,du\), of modulus at most one and
equal to one at \(\xi=0\). The two correlation variables are
confined to the full-head compact set just described, and the
successive floor-mass bounds give absolute integrability.
Together with \eqref{eq:finite-cell-frequency} and
\eqref{eq:finite-cell-bottom} this gives the finite factors
for \eqref{eq:iterated-poisson}.

We record the sharp estimate for a finite sum of
rational packets. Fix \(t\in E^\times\) with
\(|v(t)|>N\) at all infinite places, and write
\[
\beta=(t\bar t-N^2)/N,\qquad
G_t=\prod_{v\in\Phi}(|v(t)|^2-N^2)^{k-1}.
\]
For the genus average, suppose finitely many
pairs \((c,y)\) with \(y\in E^k\) of norm \(\beta\),
and with \(h_c^{-1}y\) integral off \(S_f\), are
assigned lower weights \(a_{c,y}\ge0\).
A weight is valid when a neighborhood of the
corresponding norm \(-N\) vector at \(S_f\), saturated
by \(H_0\cap K_1\), has value at least \(a_{c,y}\)
for the nonnegative function being integrated.
Denote this function by \(F\).
Taking the maximum of the weights on these
saturated compact open neighborhoods gives an
invariant compactly supported locally constant
function \(0\le\Psi\le F\).

We use Weil's one-vector genus identity for the norm
form on \(E^k\) in the convergent range \(k>2\), in
the Hermitian case of type (I\(_2\)) with \(\epsilon=1/2\)
\cite[\S52, Theorem~5 and \S44, Theorem~2]{WeilSiegel}.
The group is definite, so the adelic quotient is
compact. The actual column level is the inverse image
of \(K_1\) in \(H_0\). Its class stabilizers are trivial.
In fact they are finite, and at a split marked place
the kernel of reduction of \(\mathrm{GL}_k(\Z_{g_0})\)
has no torsion, by the logarithm on
\(1+g_0 M_k(\Z_{g_0})\). Thus the genus integral with
probability Haar measure is the average over the
\(\#\{c\}\) classes.

The measure on the norm fiber in this identity is
the quotient of the additive volume on \(E^k\) by
that on \(E^+\). In the infinite coordinates, the
measure induced by Euclidean volume on the fiber
of norm \(v(\beta)>0\), as a density with respect to
the norm variable, is
\(\pi^k v(\beta)^{k-1}/(k-1)!\).
One may use a radial Gaussian as the infinite test
and cancel its constant value on this fiber.
In the finite coordinates on \(E^k\) give the
integer rings volume one, with common factor \(v_E^k\)
as in Appendix~\ref{app:poisson}. Use volume one
for the inverse different in the conjugation-fixed
Fourier variable. The Fourier dual to covolume-one
additive measure on \(E^+\) gives that inverse
different mass \(|D_{E^+}|^{1/2}=|D_E|^{1/4}\).
This accounts for the common factor \(|D_E|^{1/4}\)
in the fiber formula. The character in this formula
is \(\psi_f(a(Q(y)-\beta)/2)\) with \(a=\bar a\),
\(Q(y)=\sum_i y_i\bar y_i\). It is the trace
character of \(E^+\), since the two conjugate
contributions are equal.

We bound the product of the finite densities off
\(S_f\). At the remaining places use the test of
integral vectors. If \(J_a\) is the annihilator ideal
for the pairing \((u,v)\mapsto\psi_f(a\bar u v)\)
on the integer ring, differencing two vectors gives
\[
\left|\int_{\OO} \psi_f(a y\bar y/2)\,dy\right|
\le[\OO:J_a]^{-1/2}.
\]
Indeed, after the substitution \(y'=y-u\), the
integral in \(y\) is zero unless \(u\in J_a\).
For a prescribed ideal \(J\), the possible \(a\) lie in
at most \([\OO:J]\) cosets of the inverse different of the
real field, by the characters on \(\OO/J\).
Thus the absolute Fourier integral in the \(k\)
independent variables is bounded by
\(\zeta_E(m_f)\le1+2^{-n}\), by summing over the
ideals supported off \(S_f\).
Here \(k\ge 2(m_f+1)\), and this argument also
establishes absolute convergence of the density
integrals.

At \(S_f\) write a point in the standard middle
coordinates as \((y,-\tau/N)\), so
\(h(z,e)=\tau\) and
\(Q(y)=\tau\bar\tau/N-N\) on the \(-N\) quadric.
The change to the integral middle coordinates
replaces one positive vector by
\(\bar\pi^{-1}e+N^{-1}z\), with
\(\pi\bar\pi=N\). Its inverse basis matrix has
determinant \(\bar\pi\). The full Jacobian in
\((y,\tau)\), including \(-\tau/N\), is
\(\operatorname{md}(\bar\pi/N)=\operatorname{md}(\pi)^{-1}\).
The norm variable is unchanged by this basis
change, so the same factor applies to the
coarea density. In particular the slab integral
of \(\Psi\) equals \(\operatorname{md}(\pi)^{-1}\)
times the integral over \(\tau\in t+L\) of the
\(\Psi\)-tested norm fibers in the \(y\)-coordinates.
The latter fiber integrals are continuous for
\(\tau\) near \(t\), by the implicit function
theorem on the nonzero norm fiber and compact
support. Here \(\operatorname{md}(\pi)=N^{-f}\),
since \(\pi\) is integral-unit off \(S_f\) and
\(\pi\bar\pi=N\).
On choosing \(L\) small enough, the loss in replacing
the fiber at \(t\) by its neighborhood average can
be absorbed by the strict inequality
\(1+2^{-n}<1+b^{-6}\). We obtain
\begin{equation}\label{eq:finite-cell-genus}
\sum_{c,y}a_{c,y}\vol(L)
\le (1+b^{-6})\#\{c\}\,c_* G_t
\int_{h(z,e)-t\in L}F(e)\,d\theta_\varrho(e),
\end{equation}
where \(c_*=(\pi^k/((k-1)!N^k))^f |D_E|^{1/4}v_E^k\).
In the integral here \(\theta_\varrho\) denotes its
pushforward to the quadric. The powers of \(N\)
come from \(\beta_v^{k-1}\) at infinity and
\(\operatorname{md}(\pi)\) at \(S_f\).

Apply \eqref{eq:finite-cell-genus} to the nondegenerate
packets \(w_p\sigma\) of Section~\ref{sec:open-cell-coordinates}.
Their last entry \(t=h(z,\sigma z)\) satisfies \(|v(t)|>N\).
Write \(\mathcal A_i(p)\) for the cut
amplitude of this packet with prescribed head \(p\),
left and right classes \(c,c'\), reduction \(\bar k_i\),
and with the left unipotent translate integral
off \(S_f\) in the left class lattice.
Take finitely many distinct packets with common
\(t=h(z,\sigma_i z)\). Enlarge \(S_f\) so that
\(h_c^{-1}w_p\sigma_i h_{c'}\) is integral off \(S_f\)
for the finite set of heads under consideration.
Assume \(k_{i,S_f}\in Z\) for a lift of the
reduction. It suffices that \(\bar k_i\) occur in
\(\Omega_\Sigma\).

Put \(l_i=(h_c^{-1}\sigma_i h_{c'})_{S_f}^{-1}\).
For each \(b\in K_1\backslash Z\) there is a unique
\(a\) with \(ab^{-1}\equiv k_i\pmod{K_1}\).
The coordinate \((a,b)\) of \(C_p(l_i)\) is
\(\gamma_\varrho(p,1)\) times
\[
\int \chi_g(x)
\overline{\chi_g((h_c^{-1}w_p\sigma_i h_{c'})_{S_f}^{-1}
x k_{i,S_f})}\,dM(x).
\]
This is the substitution \(y=xa\) in the defining
correlation. Multiply this coordinate by the
archimedean cut Bessel correlation at \(w_p\sigma_i\).
The result is
\(\gamma_\varrho(p,1)M(K_1)\mathcal A_i(p)\).
To see this, insert the two class-unipotent
partitions of unity on the real integral.
At a finite point \(x\) each nonzero phase fixes
a congruence condition on the unipotent translate
in its own class. The left condition is
\(h_c^{-1}u h_c x\in K_1\). The right one applies
in the same manner to
\((h_c^{-1}w_p\sigma_i h_{c'})^{-1}x k_i\).
Multiplying the two congruences gives the original
reduction of \(uw_p\sigma_i v^{-1}\).
The needed rational translates of finite unipotents
exist by additive approximation in the successive
free row and skew coordinates of
\eqref{eq:unipotent-covolume}. The factors on both
sides of the product use the same simple-root
character, by the product formula for
\(\psi_E\), so the phases cancel. Each surviving
first congruence contributes one coset of mass
\(M(K_1)\).

For a given positive semidefinite matrix \(R_{pq}\),
define the fiber function on \(e=l^{-1}z\) by
\[
F(e)=\int_{H_0}\sum_{a,b}\sum_{p,q}R_{pq}
\overline{C_p(hl)_{a,b}}C_q(hl)_{a,b}\,d\lambda(h).
\]
It is nonnegative and independent of the lift \(l\),
by Haar invariance on \(H_0\). Integration of \(F\)
over the slab is exactly the corresponding Gram
combination of the unnormalized top kernels.
The positive coordinates \(y_i\) of \(\sigma_i z\)
have norm \(\beta\). The vector \(h_c^{-1}y_i\)
is integral off \(S_f\) by the position condition
and the integral change of basis there.
For fixed \((c,y_i)\) the points \(l_i^{-1}z\)
on the local quadric agree. If \(l_i l_{i'}^{-1}\)
lies in \(K_1\), then \(\sigma_i^{-1}\sigma_{i'}\)
is in \(H_0(E)\) and conjugates the two right
class representatives modulo the original column
level. Here integrality off \(S_f\) is needed,
so that a local membership in \(K_1\) supplies
the full adelic membership. Therefore the right
classes agree, and their stabilizer being trivial
forces \(\sigma_i=\sigma_{i'}\). With \((a,b)\) fixed,
the reduction \(k_i\) agrees as well.
Hence for each coordinate \((a,b)\) the
corresponding cosets of \(H_0\cap K_1\) in the fiber
are disjoint. Their measure is \(\lambda(H_0\cap K_1)\)
apiece. Since the correlation is invariant under
left multiplication of \(l_i\) by \(H_0\cap K_1\),
they give lower bounds for the nonnegative Gram
quadratic form in the fiber. The bounds persist
near the point on the quadric: apply a common
small right translation of the \(l_i\), using a
local section of the orbit map, and use local
constancy of \(C_p\) on the finite heads.
This gives the neighborhoods required in
\eqref{eq:finite-cell-genus}.

For the exact factor let
\(R_{pq}=\pa{\rho_{p}B_{p,i}}{\rho_q B_{q,i}}\),
where \(B_{p,i}\) is the real cut correlation,
and suppose these Gram matrices are independent
of the middle matrix \(\sigma_i\) with the given
\(t\). The real application below uses just this
Gram identity. If
\(\rho_p\gamma_\varrho(p,1)=r_0\sqrt{G_t}\),
the contribution of each \((a,b)\) above is
\(G_t M(K_1)^2 r_0^2\|\sum_p\mathcal A_i(p)\|^2\).
Summing \(b\) and multiplying by the stabilizer
measure gives the coefficient
\[
\lambda(H_0\cap K_1)[Z:K_1]M(K_1)^2
=\frac{R_Z}{|\overline{\mathsf S}|\,|\bar U|},
\qquad |\bar U|=1/m_g .
\]
Indeed \(\lambda(H_0\cap K_1)=1/|\bar H_0|\)
and \(|\overline{\mathsf S}|=|\bar H_0||\bar U|\).
Integrating the fiberwise lower bound in
\eqref{eq:finite-cell-genus}, with the same
disintegration used in \(J_n\), now gives
\begin{equation}\label{eq:finite-cell-packet}
r_0^2\sum_i\left\|\sum_p\mathcal A_i(p)\right\|^2
\le (1+b^{-6})C_*\Re\sum_{p,q}R_{pq}J_n(p,q;t,L),
\end{equation}
where \(C_*=|\overline{\mathsf S}|\,|\bar U|\,\#\{c\}\,c_*\).
