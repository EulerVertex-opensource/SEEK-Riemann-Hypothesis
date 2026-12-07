---
type: proposition
title: "The two energy estimates"
status: draft
source:
  kind: "original"
  location: "sections/spanning.tex, lines 60-260 (running text of the manuscript)"
depends_on: ["real_absolute_tail", "text_archimedean_trace_matching", "text_bessel_integrals_at_the_real_places", "text_bessel_integrals_at_the_real_places_11", "text_bessel_integrals_at_the_real_places_15", "text_bessel_integrals_at_the_real_places_3", "text_bessel_integrals_at_the_real_places_5", "text_bessel_integrals_at_the_real_places_9", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_local_comparisons", "text_the_lifts_at_finite_level", "text_the_two_projections_in_the_period_identity", "text_weights_and_measures"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_definite_weights", "def_finite_ideles_a_f_and_u_j", "def_haar_measures_on_unitary_groups", "def_hermitian_spaces_x_j_y_j", "def_level_prime_n", "def_principal_level_k_g", "def_self_dual_lattices_on_y_j", "def_split_prime_pi_n"]
tags: ["grh-manuscript", "sec-spanning"]
---

The assertions established in this passage of the running text (`sections/spanning.tex, lines 60-260 (running text of the manuscript)`, under the heading “The two energy estimates”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Let \(u_{c,a}\) be the column basis vectors. With the Hermitian
product linear in the second argument, the unfolding gives
\begin{equation}\label{eq:unfold}
\langle \rho(s)Q u_{c',a'},Q u_{c,a}\rangle
=\vol(K(g))A(c,s,c')_{a,a'} .
\end{equation}
Thus \(Q^*\rho(s)Q\) has column matrix \(\vol(K(g))\overline{A(s)}\).
For a lift \(k\) of \(s\) in standard coordinates, write
\(y_f^0=\eta_B\Phi_f(g_f)\) and \(\gamma_f^{\rm latt}=B_f^{-1}\gamma B_f\).
Unfolding the two periodizations with the class cutoffs leaves
\(y_f^0\in h_cK(g)\) and
\((\gamma_f^{\rm latt})^{-1}y_f^0\Phi_f(k)\in h_{c'}K(g)\)
for the right translation \(\rho(s)\). As \(\Phi_f(k)\) normalizes
\(K(g)\) and has residue \(s\), the intersection is the first
coset exactly when
\(h_c^{-1}\gamma_f^{\rm latt}h_{c'}\in\Phi_f(k)K(g)\).
Its volume is then \(\vol(K(g))\), and the remaining integrals
give the entries of \(A(s)\).
Corollary~\ref{cor:real-absolute-tail} supplies absolute convergence.

Denote the image of the integral points of \(\mathsf S\) by
\(\overline{\mathsf S}\subset\GG\), and let \(\Omega_i\) be the
set of \(s\) whose \(i\)-th component occurs in
\(\overline{\mathsf S}\). Write \(d_\infty\) for the product of the
Bessel degrees and \(M_r\) for the mass of the standard self-dual
genus in rank \(r\). The two bounds on these matrices take the form
\begin{align}
\mathcal E(A_{\mathsf T},\Omega_i)&\le
b^{-12}|\overline{\mathsf S}|d_c,\qquad i=0,1,
\label{eq:off-energy}\\
\mathcal E(A,\GG)&\le(1+9b^{-4})\frac{d_c^2}{d_\infty M_r}.
\label{eq:total-energy}
\end{align}
The first estimate is for a union of entire fibers of the other
residue-group projection. This is what makes it useful after applying
a central projector in that factor.

## Proof

*Transcribed verbatim: sections/spanning.tex, lines 60-260 (running text of the manuscript).*

\subsection{The two energy estimates}

Use the cutoffs \(\beta_c\) of Section~\ref{app:real-cell},
whose translates under the class unipotent lattice sum to one.
For a subset \(T\) of rational
elements stable under left and right multiplication by \(\mathsf U\),
put
\begin{align*}
A_T(c,s,c')_{a,a'}
&=\sum_{\gamma}\int_{G_\infty}\beta_c(y)
\beta_{c'}(\gamma^{-1}y)
W_a(y)\overline{W_{a'}(\gamma^{-1}y)}\,dy ,
\end{align*}
where the sum is over \(\gamma\in T\) such that \(h_c^{-1}\gamma h_{c'}\)
lies in \(K_f\) and reduces to \(s\). In this formula the finite and
real coordinates of \(\gamma\) use the specified lattice basis and
rescaled real frame, respectively. Write \(A_T(s)\) for the full
block matrix. Let \(A=A_{\mathsf S}+A_{\mathsf T}\), where
\(\mathsf T\) is the complement of \(\mathsf S\). For
\(\Omega\subset\GG\) define
\[
\mathcal E(A_T,\Omega)=\nu^{-2}\sum_{s\in\Omega}\|A_T(s)\|_{\rm HS}^2.
\]
Let \(B_f\) be the finite lattice basis matrix on \(Y_0\) with
the string scale \(u_0\) set to \(1\), and extend \(\eta=u_0^{-1}1_k\in H_0(\A_f)\)
by the identity on the odd string to \(\widehat\eta\).
The map \(u_0\widehat\eta\) fixes \(X_0\), scales the string by \(u_0\),
and sends the exceptional basis vector to
\(\overline{\pi_N}^{-1}e+N^{-1}u_0z\). Thus the basis of
Section~\ref{sec:hermitian-spaces} is \(u_0\widehat\eta B_f\),
and the orthonormal frame there is \(x_f=u_0\widehat\eta B_f k_f\)
with \(k_f\) integral invertible and reducing to \(1\) at the
marked places. Put \(\eta_B=B_f^{-1}\widehat\eta B_f\).
The change from standard finite to lattice coordinates is
\[
\Phi_f(g_f)=\eta_B^{-1}B_f^{-1}x_f g_f x_f^{-1}B_f\eta_B
=k_f g_f k_f^{-1}.
\]
It identifies the stabilizers, reduction kernels, and quotient
actions. Since \(\eta\) is central in \(H_0(\A_f)\), \(\Phi_f\)
agrees there with the embedding in the basis \(B_f\).
For the columns, take values in the orthonormal Bessel coordinates
after right translation by \(u_0 1_k\). This permutes the classes
and commutes with residue scalar translations at \(N\).

Let \(Q\colon C\to V\) periodize \(\beta_c W_a\) in the rescaled
real frame with the specified Haar measure. The finite support
condition is \(h_c^{-1}\eta_B\Phi_f(g_f)\in K(g)\), with \(h_c\)
written in the basis \(B_f\). Rational left translation by
\(\gamma\) replaces \(\eta_B\Phi_f(g_f)\) by
\((B_f^{-1}\gamma B_f)\eta_B\Phi_f(g_f)\).

At a point meeting the support choose one rational translate.
Every other term for that class differs by a point of relative
finite component in \(K(g)\). The pointwise estimate in
Corollary~\ref{cor:real-absolute-tail}, with residue identity and
both classes \(c\), bounds the sum of absolute seed values
uniformly. The class-unipotent partition sums to one, and the
character is trivial on that lattice. The integrable real
idempotent thus reproduces the series by Fubini, and the cusp
and decay argument of Section~\ref{sec:seesaw-projections}
places it in \(V\).

Let \(u_{c,a}\) be the column basis vectors. With the Hermitian
product linear in the second argument, the unfolding gives
\begin{equation}\label{eq:unfold}
\langle \rho(s)Q u_{c',a'},Q u_{c,a}\rangle
=\vol(K(g))A(c,s,c')_{a,a'} .
\end{equation}
Thus \(Q^*\rho(s)Q\) has column matrix \(\vol(K(g))\overline{A(s)}\).
For a lift \(k\) of \(s\) in standard coordinates, write
\(y_f^0=\eta_B\Phi_f(g_f)\) and \(\gamma_f^{\rm latt}=B_f^{-1}\gamma B_f\).
Unfolding the two periodizations with the class cutoffs leaves
\(y_f^0\in h_cK(g)\) and
\((\gamma_f^{\rm latt})^{-1}y_f^0\Phi_f(k)\in h_{c'}K(g)\)
for the right translation \(\rho(s)\). As \(\Phi_f(k)\) normalizes
\(K(g)\) and has residue \(s\), the intersection is the first
coset exactly when
\(h_c^{-1}\gamma_f^{\rm latt}h_{c'}\in\Phi_f(k)K(g)\).
Its volume is then \(\vol(K(g))\), and the remaining integrals
give the entries of \(A(s)\).
Corollary~\ref{cor:real-absolute-tail} supplies absolute convergence.

\paragraph{Agreement at the marked places.}
Let \(\chi_f\) be the finite unipotent character paired with the real
Bessel character. By the product formula their values on rational
unipotents are inverse. For \(u,u'\in\mathsf U(\A_f)\cap K_f\)
with residues \(\bar u,\bar u'\), we have
\[
A_T(c,\bar u s\bar u'^{-1},c')
=\chi_f(u)^{-1}\chi_f(u')A_T(c,s,c').
\]
Choose rational unipotents \(\xi,\xi'\) with
\(h_c^{-1}\xi_f h_c\in uK(g)\) and
\(h_{c'}^{-1}\xi'_f h_{c'}\in u'K(g)\).
Such choices follow from rational density in the finite adelic
Lie algebra via the polynomial exponential and logarithm.
Since \(H_0\)-conjugation preserves the simple-root sum and
\(\chi_f\) is trivial on \(\mathsf U(\A_f)\cap K(g)\),
\(\chi_f(\xi_f)=\chi_f(u)\) and \(\chi_f(\xi'_f)=\chi_f(u')\).
Reindex by \(\xi\gamma\xi'^{-1}\) and change \(y\) to \(\xi_\infty y\)
to obtain the displayed character factor. Each rational translate
normalizes its class-unipotent lattice, since its finite position
in class coordinates lies in \(K_f\) and \(K(g)\) is normal there.
The transformed cutoffs still sum to one on the same two-sided
orbits, allowing their replacement by Corollary~\ref{cor:real-absolute-tail}.
The cut kernels obey the same formula, since the truncation is
left unipotent invariant. Hence a nonzero amplitude requires
\(\chi_f(u)=\chi_f(u')\) whenever \(\bar u s=s\bar u'\).

Denote the image of the integral points of \(\mathsf S\) by
\(\overline{\mathsf S}\subset\GG\), and let \(\Omega_i\) be the
set of \(s\) whose \(i\)-th component occurs in
\(\overline{\mathsf S}\). Write \(d_\infty\) for the product of the
Bessel degrees and \(M_r\) for the mass of the standard self-dual
genus in rank \(r\). The two bounds on these matrices take the form
\begin{align}
\mathcal E(A_{\mathsf T},\Omega_i)&\le
b^{-12}|\overline{\mathsf S}|d_c,\qquad i=0,1,
\label{eq:off-energy}\\
\mathcal E(A,\GG)&\le(1+9b^{-4})\frac{d_c^2}{d_\infty M_r}.
\label{eq:total-energy}
\end{align}
The first estimate is for a union of entire fibers of the other
residue-group projection. This is what makes it useful after applying
a central projector in that factor.

Set
\(\tau=b^{kf/4}\), \(c_{\mathrm{ind}}=2\tau^6/g^{kf}\),
\(E_0=d_c^2/(d_\infty M_r)\), and \(E_1=|\overline{\mathsf S}|d_c\).
The ratio of these two scales is
\begin{equation}\label{eq:energy-scale-ratio}
\log(E_0/E_1)=fk(\log g-\tfrac{15}{2}\log b)
+\log B_\infty+f\log((k-1)!)+o(fk\log b),
\end{equation}
where \(B_\infty=d_c/\#\{c\}\). To see this, use the class count
\(\#\{c\}=|\bar H_0|(N^k-1)^f M_k\) of
Section~\ref{sec:finite-cell-energy} and
\(|\overline{\mathsf S}|=|\bar H_0|g^{f\varrho(2k+2\varrho+1)}\).
The latter exponent counts the free entries of the unipotent
radical of the frame flag at each split residue field. In the
degree formula of Section~\ref{sec:infinite-tests}, the differences
within the first \(k-1\) entries contribute \(\prod_{j=0}^{k-2}j!\).
Each of their differences with a remaining entry is
\(w(v)+O(mh+k)\) in absolute value, and the differences among the
remaining entries are positive and polynomially bounded in \(x\).
Since \(mh+k=o(w(v))\) uniformly, this gives
\[
\log d_\infty=m(k-1)f\overline w
-f\sum_{j=k-1}^{r-1}\log(j!)+o(fk\log b).
\]
The successive mass ratios of Section~\ref{sec:finite-cell-energy}
give
\[
\log(M_r/M_k)=f\sum_{j=k}^{r-1}\log(j!)
+fk(m-1)\log(\operatorname{rd}_E/(2\pi))+o(fk\log b).
\]
Substitute these expressions into \(E_0/E_1\). Replacing
\(\log(N^k-1)\) by \(k\log N\) costs \(O(N^{-k})\), and
\(\varrho(2k+2\varrho+1)=(m-2)k+O(m^2)\).
The formula for \(\log N\) now gives \eqref{eq:energy-scale-ratio}.
The polynomial-coordinate count at \(v\) is
\(B_v=\binom{k-1+a_{v,1}}{k-1}\), where \(a_{v,1}=a\) at
\(v\in A\) and is zero elsewhere. Since \(a\le 2xb\), the
product expression for the binomial gives
\[
0\le\log B_\infty+f\log((k-1)!)\le(1+o(1))fk\log b.
\]
In particular, for large \(x\), \(B_\infty\le b^{2kf}\),
\(\tau^{44}E_1\le E_0\), and
\(\tau^{18}c_{\mathrm{ind}}E_0\le E_1\). The last inequality
uses \(\tau^{18}c_{\mathrm{ind}}=2b^{6kf}/g^{kf}\).
Also \(c_{\mathrm{ind}}\le1\) since \(g\ge b^{20}\).

At a chosen \(w\mid g_i\), an element counted by \(\Omega_i\)
fixes the first frame vector. At the conjugate place the action is
inverse transpose in the dual frame; it fixes the corresponding
first vector there as well. The product of the residue norms
in these constraints is \(X=g_i^{2f}\). Since
\(g\le b^{23}\) and \(g_i\ge b^{10}\),
\[
\frac{\tau^{12}}{X^k}\le
\frac{b^{6kf}}{g^{kf}}\le \tau^{18}c_{\mathrm{ind}}.
\]
The exceptional flag position in the coarse energy bound would
require, for every frame index \(a\), that the two flags agree
through the \(a\)-th line with the same norm-one leading coefficient
\(\zeta\). At \(a=0\), \(\zeta\) is integral and reduces to \(1\) at
every chosen place over \(g_i\). If \(\zeta\ne1\), its nonzero
algebraic norm \(N_{E/\Q}(\zeta-1)\) has absolute value at least
\(g_i^f\). All complex conjugates of \(\zeta\) have absolute value
one, so the same norm is at most \(2^{2f}\). Hence \(\zeta=1\).
Expressing the successive frame vectors in the common flag now
gives a unitriangular change of frame, which puts \(\gamma\) in
\(\mathsf S\). There are consequently no terms of this exceptional
position in \(A_{\mathsf T}\) over \(\Omega_i\). The coarse bound
has no retained link terms in this application. With allowance
\(C=E_1\), it gives \eqref{eq:off-energy}. The same summation
with the retained single-link squares gives \eqref{eq:total-energy}
in Appendix~\ref{app:local}.
