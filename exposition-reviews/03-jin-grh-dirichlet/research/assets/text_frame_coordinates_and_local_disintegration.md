---
type: proposition
title: "Frame coordinates and local disintegration / Bessel integrals at the real places (part 19)"
status: draft
source:
  kind: "original"
  location: "sections/sieve.tex, lines 4-133; sections/real-cell.tex, lines 1314-1996 (running text of the manuscript)"
depends_on: ["real_cell_haar_measure", "real_cutoff_estimates", "text_a_weighted_count_of_frequencies", "text_additive_summation_along_the_flag", "text_bessel_integrals_at_the_real_places", "text_bessel_integrals_at_the_real_places_11", "text_bessel_integrals_at_the_real_places_15", "text_bessel_integrals_at_the_real_places_3", "text_bessel_integrals_at_the_real_places_5", "text_bessel_integrals_at_the_real_places_9", "text_subspace_and_congruence_counts", "text_the_class_lattices_in_the_two_link_sum", "text_the_measure_of_the_unipotent_quotient", "text_the_open_cell_and_its_local_estimates", "text_the_scale_of_the_open_cell_estimate"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_haar_measures_on_unitary_groups", "def_hermitian_spaces_x_j_y_j", "def_nominal_order_and_labels", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-sieve"]
---

The assertions established in this passage of the running text (`sections/sieve.tex, lines 4-133; sections/real-cell.tex, lines 1314-1996 (running text of the manuscript)`, under the heading “Frame coordinates and local disintegration / [Bessel integrals at the real places](./text_bessel_integrals_at_the_real_places.md) (part 19)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:open-cell-coordinates`.

We give the local disintegration in either frame. Write
\(G^{(a)}\) for the group fixing the first \(a\) hyperbolic pairs,
\(G^{(n)}=H_0\), and \(\mathsf Q_a=\mathsf U_{<a}G^{(a)}\), with
\(\mathsf U_{<n}=\mathsf U_{<\varrho}=\mathsf U\). The residual
space after pair \(a<\varrho\) has dimension
\(d_a=k-1+2(\varrho-a)\). In the Heisenberg group for that pair
the vector \(v\) in this space and the skew scalar \(\beta\) act by
\begin{equation}\label{eq:real-heis}
n_a(v,\beta)w=w+c v+
((\beta-h(v,v)/2)c-h(v,w))e_a,\qquad c=h(e_a,w).
\end{equation}
Its Haar measure \(\eta_a=dv\,d\beta\) uses Lebesgue measure at
infinity and integer volume one at the finite places. The
coordinates multiply triangularly with Jacobian one, so their
ascending product \(\eta_{<a}\) is Haar measure on
\(\mathsf U_{<a}\). For \(a\ge\varrho\) take \(\eta_a=\delta_1\).

For the change of variables in the diagonal terms, use a local
Bessel vector \(V\), let \(K_l^d(y,y')\) be the
\(\theta_{\ge l}\)-average of \(\langle V(\sigma y),V(d\sigma y')\rangle\),
and write \(d=w_q^{-1}w_p\). The pairing is linear in its second
argument. For \(j\le\varrho\) set
\begin{equation}\label{eq:open-cell-floor-form}
\begin{aligned}
\mathcal F_j^\phi(x,y)
&=\iint \phi(\sigma\tau^{-1})K_{j+1}^1(\sigma y,\sigma yx)\\
&\hspace{3em}\times
\overline{K_{j+1}^d(\tau w_p^{-1}y,\tau w_p^{-1}yx)}
\,d\theta_j(\sigma)d\theta_j(\tau),\\
\mathcal I_j^{\rm loc}(p,q;\phi)
&=\prod_{a<j}\operatorname{md}(p_aq_a)^{d_a/2}
\iint\mathcal F_j^\phi(x,y)\,dM_j(y)dM(x).
\end{aligned}
\end{equation}
Use \(\phi(s)=\psi(\xi h(e_j,s e_j))\), with \(e_\varrho=z\).
At a hyperbolic step the \(\tau\)-integrand is invariant under
the left stabilizer of \(e_j\) in \(G^{(j)}\). Its orbit measure
is right invariant, so write \(\tau=w_j(c)^{-1}u\sigma\). The
phase becomes \(\psi(\xi c)\), as \(u\) fixes \(e_j\).
Moving the first pair by \(u\) leaves its inner product unchanged
by covariance. Then \(u\sigma y\) has law \(M_{j+1}\), the heads
become \((p,c),(q,c)\) with the same ratio \(d\), and the quotient
of their head factors is \(\operatorname{md}(c)^{d_j}\). This
integrates the next form in the common pivot with character
\(\psi(\xi c)\).

Apply \eqref{eq:real-shell-estimate} to either phase in
\eqref{eq:real-two-phases}, with
\(t=\max(1,R_c^{24}|\xi|)\). The first-shell assumption
follows from \((\pi/|\xi|)^{k-1}\le
(\pi R_c^{24})^k t^{-s}\) if \(t>1\).
The form vanishes unless the absolute values of all
head partial products of \(p,q\) are at most \(R_c^{9n}\),
by the minor bound on the support.
Choose \(L\) to be the maximum of \(R_c\) and the
inverse absolute values of the head partial products.
Put \(\ell_K(a)=a^K\min(1,a^6)\) and
\(H_j(p)=\prod_{i<j}\ell_{n^6}(|p_0\cdots p_i|^{-1})\).
Then \(L^{10^9n^4}\le L^{n^6}
\le R_c^{9n(n^6+6)(2j+1)}H_j(p)H_j(q)\).
Since \(s-9.9\cdot10^6n^3\ge k-n^7+6\) and
\(R_c^{24}/t\le|\xi|^{-1}\), the estimate gives
\begin{equation}\label{eq:real-band-bound}
|\mathcal J_j^\omega(p,q)|\le
\Theta b^{2000n^9}\ell_{k-n^7}(|\xi|^{-1})H_j(p)H_j(q)
\end{equation}
in both cases. The exponent \(2000n^9\) contains
\((6n+2)(24n^7+9n(n^6+6)(2j+1))\),
and is independent of \(k\).

\paragraph{The common pivot and the bottom energy.}
For a common final entry of absolute value greater than one set
\begin{equation}\label{eq:real-top-vector}
\begin{split}
\mathcal C_V(g)&=\int_G V(y)\otimes V(g^{-1}y)^*\,dy,\\
\Xi(p)&=
\frac{\sqrt{c_G}}{|I|}
(|p_\varrho|^2-1)_+^{(k-1)/2}
\prod_{a<\varrho}|p_a|^{k-1+2(\varrho-a)}
\mathcal C_V(w_p t(p_\varrho)).
\end{split}
\end{equation}
Set \(\Xi(p)=0\) when \(|p_\varrho|\le1\).
On \(|c|>1\) take \(t(c)\) on the plane spanned
by \(x_0,z\) to have diagonal entries \(-\bar c,-c\)
and off-diagonal entries \(\sqrt{|c|^2-1}\), acting as
the identity on its orthogonal complement. Thus its
last frame pairing is \(c\).
The top form is \(J_{\varrho+1}(p,q)=
\langle\Xi(p),\Xi(q)\rangle\), hence is positive
semidefinite on a fixed last pivot. It is continuous.
To verify the local compact support in \(y\), move each
of the two cut points into the norm ball \(R_c\) by a
Bessel unipotent. The two inverse frames now have norm
at most \(R_c\) in every column. Their cross Gram matrix is
\(L^*\diag(p_0,\ldots,p_{\varrho-1},c)L'\), where \(L,L'\)
are the two upper unitriangular frame matrices.
Elimination in the leading \(\varrho\)-square block bounds
the leading blocks of \(L,L'\), because the pivots \(p_a\)
are locally bounded away from zero. The last row and column
of the cross Gram matrix bound the last columns of
\(L,L'\) by two triangular systems with those same pivots.
Thus the original two inverse frames are bounded.
Their isotropic columns include \(y^{-1}e_a\)
and nonzero multiples of \(y^{-1}e_a^*\), since \(t(c)\)
fixes these coordinates. The first frame includes \(y^{-1}z\).
The norm estimate for the negative directions used above
bounds \(\|y\|\) from these columns.
The argument uses only the first \(\varrho\) pivots, so it
also bounds the integrals as \(|c|\) tends to one.
The prefactor then tends to zero. If \(t(c)\) is replaced by
any \(t\in G_\varrho\) with last frame pairing \(c\),
the top inner product is unchanged. The compact
Cartan decomposition writes \(t=h\,t(c)\,h'\) with
\(h,h'\in H_0\) when \(|c|>1\). They commute with the heads,
and covariance of \(V\) and a Haar change of variables
act unitarily on the tensors in both slots. When \(|c|\le1\)
the prefactor vanishes.

The substitutions in Section~\ref{sec:open-cell-coordinates}
apply by \eqref{eq:real-shell-estimate}. At the last step
the compact translates act unitarily on both correlation
tensors. In their Gram product the two Haar factors
\(\lambda\) cancel \(\lambda^2\) in \eqref{eq:real-floor-form}.
The last quotient density times \(\vol U(k)/\vol U(r)\) is
\(c_G(|c|^2-1)_+^{k-1}\), giving precisely
\eqref{eq:real-top-vector}. Thus for \(j\le\varrho\),
\begin{equation}\label{eq:real-pivot-recurrence}
\mathcal J_j^{\,\psi(\xi Z_{jj})}(p,q)
=\int_{\C}\psi(\xi c) J_{j+1}((p,c),(q,c))\,dc .
\end{equation}

It remains to estimate \(J_0\). Write
\[
\delta_{AB}(x)=\lambda\int_{\mathsf U\backslash G}
\langle A(y),B(yx)\rangle\,d\dot y .
\]
Duality and \eqref{eq:real-derivative-Schur} at the
empty word give
\(\int_G|\delta_{VW}(x)|^2\,dx\le
\lambda^2 |I|^2/d\).
Multiplication by the normalization of \eqref{eq:real-floor-form}
and by the factor \(\lambda\) in the level measure gives at
most \(1/d\) by \eqref{eq:real-haar-ratio}.
Pointwise,
\[
|\delta_{VV}|^2\le|\delta_{VW}|^2+
2|\delta_{VV}|\,|\delta_{V,V-W}|.
\]
For the error use the positive mixed majorant in
\eqref{eq:real-shell-estimate}, with \(j=0\), \(t=1\),
\(L=R_c\), and \(\epsilon=b^{-5r^2}\) from
Lemma~\ref{lem:real-cutoff}. The contribution is bounded by
\[
2\Theta R_c^{10^9n^4+24k}b^{-5r^2}\le b^{-10}/d,
\]
since \(d\Theta\le b^{4r^2}\) and
\((6n+2)(10^9n^4+24k)+11\le r^2\).
Here the degree condition follows from the
compact-dual degree formula: the factorials in the
ratio of the compact-dual volumes cancel the
corresponding factors of \(d\), and the remaining
power of \(\pi\) is nonpositive. Bounding the weight
differences by \(L\) in the doubled-parameter convention
gives \(d\Theta\le L^{r(r-1)/2}\le b^{2r^2}\).
We have proved
\begin{equation}\label{eq:real-band-bottom}
|J_0|\le (1+b^{-10})/d .
\end{equation}
Equations \eqref{eq:real-band-bound},
\eqref{eq:real-top-vector}, \eqref{eq:real-pivot-recurrence}
and \eqref{eq:real-band-bottom} are the real-place input
to the additive summation in Appendix~\ref{app:poisson}.

## Proof

*Transcribed verbatim: sections/sieve.tex, lines 4-133; sections/real-cell.tex, lines 1314-1996 (running text of the manuscript).*

\subsection{Frame coordinates and local disintegration}
\label{sec:open-cell-coordinates}

Write \(n=\varrho+1\) and \(F=(e_0,\ldots,e_{\varrho-1},z)\), with
\(h(z,z)=-N\) in the rational frame. Write \(J\) for the
Hermitian matrix and \(D_j\) for the leading \(j\)-minor of
\(Z=F^*J\gamma F\), with \(D_0=1\). On the open
cell, elimination gives
\[
Z=L_-^*\diag(p_0,\ldots,p_{\varrho-1},t)L_+,
\qquad p_a=D_{a+1}/D_a,\qquad t=D_n/D_\varrho,
\]
with unitriangular \(L_-,L_+\). Let \(w_a(c)\) exchange the \(a\)-th
hyperbolic pair by \(e_a\mapsto ce_a^*\), \(e_a^*\mapsto e_a/\bar c\).
For a head \(p\) of length \(j\) put \(w_p=\prod_{a<j}w_a(p_a)\).
At each hyperbolic step the nonzero pivot fixes this exchange.
Unipotent changes clear its row and column, leaving the orthogonal
residual space. Thus the full head gives a relative element
\(w_p\sigma\) modulo the two unipotent groups, where \(\sigma\) lies
in the group fixing all the hyperbolic pairs. The residual element
is unique since the opposite unipotent subgroup intersects
\(\mathsf U G^{(\varrho)}\) trivially. The link is the image of \((X+\gamma X)^\perp\), for
\(X=\langle e_0,\ldots,e_{\varrho-1}\rangle\), in
\((X^\perp/X)^2\) under \(y\mapsto([y],[\gamma^{-1}y])\).
For \(w_p\sigma\) the link is the graph of \(\sigma^{-1}\)
on the residual space, since \(w_p X\) is the opposite
isotropic span. The unipotent factors act trivially on
\(X^\perp/X\). The last pairing is \(t=h(z,\sigma z)\).
The norm equation in \(X_0\oplus Ez\) shows that \(t\bar t-N^2\) is positive at every infinite place
when the positive component of \(\sigma z\) is nonzero.

At infinity the frame is scaled by a diagonal matrix \(S_v\) with
\(|(S_v)_{aa}|^2=l_{v,a}\), where
\(l_{v,a}=|\kappa_v|^{2(\varrho-a)}/N\). Thus \(Z_v=S_v^*v(Z)S_v\)
has pivots \(l_{v,a}v(p_a)\) and \(v(t)/N\), with
\[
|\det Z_v|^2-|D_\varrho(Z_v)|^2
=\Bigl(\prod_a l_{v,a}^2\Bigr)v(D_n\bar D_n-N^2D_\varrho\bar D_\varrho).
\]
At the finite places use the transported integral frame. The
class transports fix \(z\) and commute with the head, so the
middle element in that frame has the same last pairing \(t\).

We give the local disintegration in either frame. Write
\(G^{(a)}\) for the group fixing the first \(a\) hyperbolic pairs,
\(G^{(n)}=H_0\), and \(\mathsf Q_a=\mathsf U_{<a}G^{(a)}\), with
\(\mathsf U_{<n}=\mathsf U_{<\varrho}=\mathsf U\). The residual
space after pair \(a<\varrho\) has dimension
\(d_a=k-1+2(\varrho-a)\). In the Heisenberg group for that pair
the vector \(v\) in this space and the skew scalar \(\beta\) act by
\begin{equation}\label{eq:real-heis}
n_a(v,\beta)w=w+c v+
((\beta-h(v,v)/2)c-h(v,w))e_a,\qquad c=h(e_a,w).
\end{equation}
Its Haar measure \(\eta_a=dv\,d\beta\) uses Lebesgue measure at
infinity and integer volume one at the finite places. The
coordinates multiply triangularly with Jacobian one, so their
ascending product \(\eta_{<a}\) is Haar measure on
\(\mathsf U_{<a}\). For \(a\ge\varrho\) take \(\eta_a=\delta_1\).

Let \(\operatorname{md}(c)\) denote the additive modulus, equal to
\(|c|^2\) over \(\C\). Let \(\theta_a\), for \(a<\varrho\), be the law
of \(w_a(c)^{-1}u\) under
\(\operatorname{md}(c)^{d_a}\,dc\,d\eta_a(u)\). The orbit map
\(s\mapsto s^{-1}e_a\) sends it to the isotropic quadric measure.
In this chart the middle coordinates are \(cv\), and the trace
derivative in the norm equation cancels the Jacobian of the
opposite entry. This leaves exactly \(\operatorname{md}(c)^{d_a}\).
The zero-pivot set has measure zero, also at split places.
For \(a=\varrho\) let \(\theta_\varrho\) lift the norm fiber of
\(z\) by the orbit map \(s\mapsto s^{-1}z\), and take
\(\theta_n\) to be Haar measure on \(H_0\). The residual Haar
measure is \(M^{\rm mid}=\theta_n*\theta_\varrho\).
With descending convolutions \(\theta_{<j}\) and \(\theta_{\ge j}\)
over the indicated indices, put \(M_j=\eta_{<j}*\theta_{<j}\)
and \(M=M_{n+1}\). The residual isometries normalize the lower
unipotent groups and preserve their coordinate measure, giving
\(M_{j+1}=(\eta_j*\theta_j)*M_j\). At each step right translation
preserves the orbit measure and changes the section by an element
of the next stabilizer. Integrating over that stabilizer gives
right invariance of \(M\). The real scalar relating this measure
to compact-dual Haar is computed in \eqref{eq:real-haar-ratio}.

For the change of variables in the diagonal terms, use a local
Bessel vector \(V\), let \(K_l^d(y,y')\) be the
\(\theta_{\ge l}\)-average of \(\langle V(\sigma y),V(d\sigma y')\rangle\),
and write \(d=w_q^{-1}w_p\). The pairing is linear in its second
argument. For \(j\le\varrho\) set
\begin{equation}\label{eq:open-cell-floor-form}
\begin{aligned}
\mathcal F_j^\phi(x,y)
&=\iint \phi(\sigma\tau^{-1})K_{j+1}^1(\sigma y,\sigma yx)\\
&\hspace{3em}\times
\overline{K_{j+1}^d(\tau w_p^{-1}y,\tau w_p^{-1}yx)}
\,d\theta_j(\sigma)d\theta_j(\tau),\\
\mathcal I_j^{\rm loc}(p,q;\phi)
&=\prod_{a<j}\operatorname{md}(p_aq_a)^{d_a/2}
\iint\mathcal F_j^\phi(x,y)\,dM_j(y)dM(x).
\end{aligned}
\end{equation}
Use \(\phi(s)=\psi(\xi h(e_j,s e_j))\), with \(e_\varrho=z\).
At a hyperbolic step the \(\tau\)-integrand is invariant under
the left stabilizer of \(e_j\) in \(G^{(j)}\). Its orbit measure
is right invariant, so write \(\tau=w_j(c)^{-1}u\sigma\). The
phase becomes \(\psi(\xi c)\), as \(u\) fixes \(e_j\).
Moving the first pair by \(u\) leaves its inner product unchanged
by covariance. Then \(u\sigma y\) has law \(M_{j+1}\), the heads
become \((p,c),(q,c)\) with the same ratio \(d\), and the quotient
of their head factors is \(\operatorname{md}(c)^{d_j}\). This
integrates the next form in the common pivot with character
\(\psi(\xi c)\).

For the last transition put
\[
C_p(l)=\prod_{a<\varrho}\operatorname{md}(p_a)^{d_a/2}
\int V(y)\otimes\overline{V(lw_p^{-1}y)}\,dM(y).
\]
Expand \(\langle C_p(l),C_q(l)\rangle\), writing the two variables
as \(h\sigma y,h\sigma yx\) with measures \(\theta_n,\theta_\varrho,M_\varrho,M\).
In the integral over \(l\) use \(lh\sigma=h'\tau\), with
\((h',\tau)\) measured by \(\theta_n,\theta_\varrho\). The middle
group commutes with the heads, and \(h,h'\) fix \(z\), so the
phase \(\psi(\xi h(z,l^{-1}z))\) becomes
\(\psi(\xi h(z,\sigma\tau^{-1}z))\). The two stabilizer integrals
give the two \(K_n\)'s in \eqref{eq:open-cell-floor-form}. Hence
\(\mathcal I_\varrho^{\rm loc}\) is the correlation Gram integral against
\(M^{\rm mid}\) with this phase. These substitutions apply to
absolutely integrable forms. The finite and real bounds below
give this integrability and specify the last-pivot measures.


\subsubsection{Fourier bounds along the real flag}

Use Section~\ref{sec:open-cell-coordinates}, with \(G_a=G^{(a)}\),
\(Q_a=\mathsf Q_a\), and \(m_j=M_j\). Write \(N_{<j}=\mathsf U_{<j}\)
and \(N_a\) for the Heisenberg group of pair \(a\).
The real character is \(\psi(z)=\exp(z-\bar z)\).
The bound on \(u^{-1}(n_a(v,\beta)-1)e_a^*\) rescales the
vector variable by \(u^{-1}\) and intersects a disk of radius
proportional to \(|u|\) with the affine skew line. Its
coordinate-measure factor is
\[
\operatorname{fl}_a(u)=|u|^{2d_a+1}.
\]
The last quotient \(\theta_\varrho\) is the law of \(t(c)^{-1}h\)
with \(h\) of compact Haar probability and density
\(2\pi^k(|c|^2-1)_+^{k-1}/(k-1)!\) against \(dc\), by polar
integration in the positive \(k\)-space.

To fix its normalization,
write the floor product as the law of
left and right unipotents times the inverse of
\(\gamma_c=(\prod_{a<\varrho}w_a(c_a))t(c_\varrho)\)
and compact probability. Decompose the two unipotents
into their frame-fixing parts and their upper triangular
frame matrices. In Gauss coordinates
\(Z=L_-^*\diag(c)L_+\) the Jacobian for the complex
matrix entries is \(\prod_{a<\varrho}|c_a|^{4(\varrho-a)}\),
by successive elimination of the first row and column, and
\(\Delta(Z)=\prod_{a<\varrho}|c_a|^2(|c_\varrho|^2-1)\).
Thus \((\vol U(k)/\vol U(r))m_{n+1}\) has the
\(Z\)-density in \eqref{eq:real-cell-Haar}. To compare the
remaining integrals it suffices to test a compact norm ball,
which is bi-\(H_0\)-invariant and invariant under inversion.
Use Witt extension to replace the Gauss section by \(\gamma_Z\).
Unipotent translations and conjugation by \(H_0\) preserve
the unipotent Haar of the pointwise stabilizer, and the
compact probabilities are invariant under the shifts.
By \eqref{eq:real-cell-Haar} the integral on this norm ball
is at most its Haar measure after multiplying by
\(\vol U(k)/\vol U(r)\). Hence \(m_{n+1}\) is locally finite,
and it is nonzero since the floor densities have positive
mass. It follows that \(m_{n+1}=\lambda\,dg\), with \(\lambda>0\)
and
\begin{equation}\label{eq:real-haar-ratio}
\lambda\frac{\vol U(k)}{\vol U(r)}\le1 .
\end{equation}
The identity \(m_{n+1}=\eta_{<\varrho}*\theta_{<n+1}\)
then gives \(\int f\,d\theta_{<n+1}=\lambda\int f\,d\dot y\)
for nonnegative left \(\mathsf U\)-invariant \(f\).

For the cut \(V\) use the averages \(K_l^d\) of
Section~\ref{sec:open-cell-coordinates}. At level \(j\) we may also use
a bounded Bessel function \(V'\) of the same character if \(Q_jy\)
meets the norm box whenever \(V'(y)\ne0\). At \(j=0\) this holds
since \(Q_0=G\). The averages are invariant under common left
multiplication by \(Q_l\cap G_i\) when \(i\le l\) and \(d\) centralizes \(G_i\),
and transform on the lower unipotent by the difference of the
two Bessel characters, by absorption in the upper averages.
Their absolute convergence follows from the quadric-mass bound
below on the points whose first argument is brought into the
norm box by the unipotent. Call \(y\) near at \(a\) when \(Q_a y\)
meets that box. Set
\begin{equation}\label{eq:real-floor-form}
\mathcal J_j^\phi(p,q)=
\frac{\vol U(k)}{\vol U(r)}\,
\frac{\mathcal I_j^{\rm loc}(p,q;\phi)}{(\lambda |I|)^2},
\qquad J_j=\mathcal J_j^1.
\end{equation}
Here \(\kappa_j=\prod_{a<j}|p_aq_a|^{d_a}\) is the head factor
and the group variable \(x\) in \(\mathcal I_j^{\rm loc}\) is measured
by \(\lambda\,dx\).

The proof of absolute convergence and of the oscillatory
estimates uses a close-pair weight on each floor.

\paragraph{Weights and one-floor estimates.}
Take \(L\ge R_c\) bounding the inverse absolute values of the
initial products of both heads. Use disks of radius \(L^i\) for
size \(i\) and put \(\Lambda=L^2\). For a pair \(g,gx\), let \(U_a(g,x)\)
be the \(e_a^*\)-coordinate range of vectors \(z'\) with
earlier \(e_i^*\)-coordinates zero such that
\[
\|g^{-1}z'\|<1/4,\qquad
\|g^{-1}z'-(gx)^{-1}z'\|<1/4.
\]
Put \(s=k-3n-2\) and \(P_j(g,x)=\prod_{a<j}|U_a(g,x)|^s\),
where the bars are additive volume. Each range is open,
bounded, and contains zero. For a kernel \(K\) put
\[
\begin{split}
C_a(g,x)&=P_a(g,x)|K_{a+1}(g,gx)|^2,\\
B_a(g,x)&=\int(C_a+B_{a+1})(\sigma g,x)\,d\theta_a(\sigma),
\qquad B_{\varrho+1}=0,\\
Z_a(K,x)&=\int B_a(g,x)\,d\theta_{<a}(g).
\end{split}
\]
In these formulas \(U_a,P_j,C_a\) are used for interior
hyperbolic floors and \(P_\varrho\) at the last floor.
One has \(Z_a\le Z_0\) by expansion of the nonnegative sum,
and
\(\int |K_{a+1}(\sigma g,\sigma gx)|^2\,d\theta_a
\le B_a(g,x)/P_a(g,x)\), since the earlier ranges are invariant
under \(\sigma\in G_a\).

We record the real fiber estimates explicitly. In coordinates
\((a,t,u,w,u')\) on a floor, the form is
\(2\Re(\bar a t+\bar u\cdot u')+\|w\|^2\),
where \(w\in\C^{k-1}\).
Disintegrate with base \((p,w)\), \(p=(t,u)\), and residual
variables \(a,u'\). On the quadric solve
\(a=\bar t^{-1}(\gamma-h(u,w,u'))/2+it\beta\) for real
\(\beta\), where \(\gamma\) is the required square.
On a polydisc of radius \(B\) the fiber mass is bounded by
\((2B/|t|)(\pi B^2)^d\) for \(|t|,\|u\|_\infty\le B\),
with \(d\le\varrho\). Its integral over \(p\) is at most
\(4\pi B^2(\pi B^2)^{2d}\). The \(t=0\) set is null in
the defining chart. For ambient volume, integration over the
disk in \(a\) gives the bound \((\pi B^2)^{2d+2}\).
Thus both measures on vectors of size \(i\)
have integrated fiber cap at most \(\Lambda^{99n(i+6)}\),
including the at-most-four powers of \(L\) for the basis
change. This estimate is independent of the dimension of
the orthonormal block in its exponent.

For the inverse-volume bound with dimension-free exponent, work
in the positive orthonormal block \(e\C^{k-1}\). There impose at most \(\varrho\) specified linear equations and
require \(g^{-1}ew,(gx)^{-1}ew\) to lie in the positive
eigenspace of \(J\). The negative projection has rank \(n\),
so the common nullspace contains an \((s+1)\)-plane.
On it those two norms are exactly \(\|w\|\). In particular all
\(\|w\|\le1/9\) in the plane give close pairs.
For the orthogonal projection \(P\) to this plane,
the range of \(v^*w\) contains the disk of radius
\(\|Pv\|/9\). Conversely, if \(c\,v^*w\) is a difference
of the Hermitian pairings of two close pairs for all such
\(w\), then \(|c|\le3/\|Pv\|\), by expanding the difference
into two terms each with one close-pair difference.
The inverse volume and the volume of this capped range
are therefore both bounded by \(\phi(v)=36/\|Pv\|^2\).
On a size-\(i\) polydisc choose an enclosing Euclidean ball
of radius \(L^{i+3/2}\). Polar integration gives
\(\int_{\|w\|\le B} (36/\|w\|^2)^s\,dw
=36^s\pi^{s+1}B^2/s!\) on the \((s+1)\)-plane.
The complementary dimension is at most \(3n\), and
\((36\pi)^s/s!\le e^{144}\).
It follows that \(\int_{\text{size }i}\phi^s\le
\Lambda^{99n(i+1)}\).

These estimates give three weighted integrals used below.
On the support near the next floor, the \(\theta_a\)-integral
of \(P_a/P_{a+1}\) is at most \(\Lambda^{10^4 n}\).
Indeed test \(U_a(\sigma g,x)\) with \(\sigma ew\).
Its \(a\)-th opposite coordinate is \(h(\sigma^{-1}e_a,ew)\),
so its inverse volume is bounded by the inverse-volume
estimate just proved. The orbit vector \(\sigma^{-1}e_a\)
has size at most \(7\) after taking \(g\) in its near box.
Quadric fibers contribute \(\Lambda^{99n(13)}\)
and beam integration \(\Lambda^{99n(12)}\).

Second, for fixed \(g\) near at \(a\), the integral of
\(P_a(g,g^{-1}vy)\) over \(v\in N_{<a}\) with \(g^{-1}vy-1\)
of size one is at most
\(\prod_{i<a}( \pi^{2(k-1)}\Lambda^{4600n})\).
Choose \(s\in Q_a\) with \(sg\) in the near box and replace
\((g,y,v)\) by \((sg,sy,svs^{-1})\). The position \(g^{-1}vy\)
is unchanged. The triangular action of \(Q_a\) leaves each earlier
opposite coordinate on its successive quotient unchanged, so it
preserves \(P_a\). Conjugation on \(N_{<a}\) by the lower unipotent
and the residual isometry preserves Haar measure. We may thus take
\(g\) boxed. In the \(i\)-th integration, absorb one support point
\(\nu_0\) into \(y_0=\nu_0 y\) by right invariance of Haar measure.
Write another point as \(\nu n_i(v',\beta)y_0\), with
\(\nu\in N_{<i}\). For the positions \(x_0=g^{-1}y_0\) and
\(x'=g^{-1}\nu n_i(v',\beta)y_0\), the relative matrix
\((gx_0)(gx')^{-1}=n_i(v',\beta)^{-1}\nu^{-1}\) is a lower
unipotent times \(n_i(v',\beta)^{-1}\).
For a vector of opposite coordinate \(c\) in the new close
pair and a beam vector in the original close pair,
\eqref{eq:real-heis} gives the difference of their pairings
as \(\bar c (v')^*ew\): the lower unipotent changes the
first vector by earlier isotropic vectors, which pair to
zero with the beam. Hence the cap for \(U_i\) is
\(\phi(e^*v')\). The relative matrix of the two positions
bounds the relevant opposite column
of the shift by size \(14\). The central coordinate then
costs \(\Lambda^{16}\), the volume fibers
\(\Lambda^{99n(20)}\), and the beam integral
\(\Lambda^{99n(19)}\). Iterating proves the assertion,
with room for the factor \(\pi^{2(k-1)}\).

Third, take a head \(w_p\) and a point \(g\) near at \(j\).
Integrate \(P_j(w_p v g,x)^{-1}\) over the \(v\in N_{<j}\)
for which \(w_pvg\) is near at \(j\). The result is at most
\begin{equation}\label{eq:real-inverse-weight}
\Lambda^{10^6n^3}\prod_{a<j}\operatorname{fl}_a(p_a^{-1}).
\end{equation}
At each floor set the earlier isotropic entries of the
translated beam to zero. This imposes at most \(\varrho\)
linear conditions. The \(a\)-th opposite entry after the Weyl
step is \(-p_a(v')^*ew\) by \eqref{eq:real-heis}.
This gives the inverse bound on the scaled beam
\(-\bar p_a e^*v'\) and the column-measure factor
\(\operatorname{fl}_a(p_a^{-1})\).
To bound the scaled opposite column, first put the base
point in the box. A near-point translation factors as a
residual isometry followed by a lower unipotent. The
residual isometry commutes with the head and its conjugation
preserves the lower Haar, so this change of base is allowed.
On floor \(a\), let \(y=(n_a(v',\beta)\nu)g\) with
\(\nu\in N_{<a}\), and take
\(s=(n_a(v',\beta)\nu)^{-1}\), so \(sy=g\) is boxed.
Write \(\bar p\) for the conjugate head through \(a\).
The second boxed point is \(s'w_{\bar p}^{-1}y\) for
\(s'\in Q_{a+1}\), since \(w_{\bar p}^{-1}\) is the
original head through that floor. Set
\(C=(sy)(s'w_{\bar p}^{-1}y)^{-1}\).
Its first \(a+1\) frame columns are the columns
\(s e_i^*\) multiplied by \(\diag(\bar p_0,\ldots,\bar p_a)\)
and then an upper unitriangular matrix. For each entry \(u\)
of the last column, the minor on the opposite rows through
\(a-1\) and row \(u\) therefore equals
\[
\left(\prod_{i\le a}\bar p_i\right)(s e_a^*)_u .
\]
Indeed the first \(a\) opposite rows of the columns
\(s e_i^*\) are lower unitriangular with zero last column.
The entries of \(C\) have size at most \(7\), so these
minors and the principal products have size at most \(9n\).
Division by the preceding principal product, whose
inverse has size one, bounds \(\bar p_a s e_a^*\) and
\(\bar p_a\) by size \(10n\). Subtracting the unit column
gives size \(10n+1\) for
\(-\bar p_a(s-1)e_a^*\). Here \(s=\nu^{-1}n_a(v',\beta)^{-1}\),
which is the earlier lower translation allowed in the
column estimate.
The central coordinate, volume fiber and beam estimates
with this size have total exponent less than \(10^6n^2\).
The earlier factors are invariant under the current
residual group. Multiplying proves \eqref{eq:real-inverse-weight}.

\paragraph{Plancherel and the two different phases.}
In the coordinates used for the fiber bound, consider
\[
T(v)=\int\psi(\xi h(v+y,z))F(z)\,d\delta(z).
\]
The measure \(\delta\) is the quadric law of the actual
orbit point of the floor, and the scalar amplitude
\(F(z)\) is well defined since the averaged kernel is
invariant under the stabilizer of that point.
In the two copies of the coordinates
\((a,t,u,w,u')\), keep the fixed variables \(p=(t,u)\) and
\(p'\) fixed. The phase terms involving the residual
variables \(a,u'\) of \(v\) depend only on \(p'\) in the
second copy and can be dropped in absolute value before
integrating in \(p'\). The remaining dependence on \(w\)
is exactly the Euclidean Fourier transform in the
orthonormal coordinates of \(z\). Cauchy--Schwarz first in
the residual \(z\)-variables and then in \(p'\), with the
fiber cap as weight, gives
\begin{equation}\label{eq:real-floor-Plancherel}
\int |T(v)|^2 d\nu_0(v)
\le M_{\nu_0}M_\delta
(\pi^2/|\xi|^2)^{k-1}\int |F(z)|^2d\delta(z)
\end{equation}
on the respective boxes. Here \(M_\delta,M_{\nu_0}\)
are the integrated fiber caps. The factor is
\(\pi^2/|\xi|^2\) per complex coordinate since
\(\psi(z)=\exp(2i\Im z)\) and the measure is ordinary
Lebesgue measure. If a translated argument has size \(i\),
an orbit vector of a nonzero integrand has size \(i+6\):
write it using a representative in the next near box and
apply the inverse of that representative to the fixed
frame vector. Thus its cap in \eqref{eq:real-floor-Plancherel}
is at most \(\Lambda^{99n(i+12)}\).

For the Heisenberg phase at level \(a\) one also uses
\[
\sigma_{\mathsf U}(h n_a(v,\beta)h^{-1})
=-h_{\rm Herm}(v,h^{-1}f_{a+2})\qquad(h\in G_{a+1}),
\]
where \(\sigma_{\mathsf U}\) is the sum of the simple
superdiagonal entries. This is the \(a\)-th simple entry
in \eqref{eq:real-heis}; the other simple entries vanish.
Center a nonempty support at one of its points.
If the first transformed argument there has size \(i\),
and the difference of opposite columns after scaling
by \(u^{-1}\) has size \(l\), the linear variable in the
above pairing after centering is \(-\bar u\xi v\) for
character difference \(\xi\sigma_{\mathsf U}\).
The central coordinate integrates with its column bound.
Applying \eqref{eq:real-floor-Plancherel} in the remaining
variables costs at most
\begin{equation}\label{eq:real-Heis-Plancherel}
(\pi^2/|\xi u|^2)^{k-1}
\operatorname{fl}_a(u)\Lambda^{100n(i+l+31)}
\end{equation}
times the squared norm of the next upper average
integrated against \(\theta_{a+1}\).
Indeed the vector fiber caps are
\(\Lambda^{99n(i+12)}\) and \(\Lambda^{99n(l+6)}\),
and the central width costs \(\Lambda^{l+2}\).
All centering translations preserve \(\eta_a\).

For \(j\le\varrho\), define
\[
\mathfrak D_j(x)=
\Lambda^{3\cdot10^6 n^3}
\left(\prod_{a<j}\operatorname{fl}_a(p_a^{-1})\right)^2
Z_0(K^1,x)Z_j(K^{w_q^{-1}w_p},x).
\]
For a scalar weight \(|\omega|\le1\), let
\(F_j(x)=\int|\mathcal F_j^\omega(x,g)|\,dm_j(g)\);
let \(F_j^+(x)\) have the absolute values inside both
floor integrations. The same notation includes the
mixed kernel \(V,V'\) when needed. The relevant inequalities
are
\begin{equation}\label{eq:real-two-phases}
\begin{array}{ll}
F_j(x)^2\le(\pi^2/|\xi|^2)^{k-1}\mathfrak D_j(x)
& \omega(z)=\psi(\xi Z(z)_{jj}),\\
F_j(x)^2\le(\pi^2/|\xi|^2)^{k-1}\mathfrak D_j(x)
& \omega=1,\quad j=i+1,\quad \xi=p_i^{-1}-q_i^{-1}\ne0 .
\end{array}
\end{equation}
In the first case use
\(Z(\sigma\tau^{-1})_{jj}=h(\sigma^{-1}f_{j+1},\tau^{-1}f_{j+1})\).
A common residual element puts \(g,w_p^{-1}g\) in sizes
\(60n^2,99n^2\), respectively, whenever the two upper
averages are nonzero. For this assertion write a near
representative as a residual isometry times a lower
unipotent. The leading minors are bounded by \(L^{9n}\)
by expanding the corresponding minors of the product of
the two boxed matrices. Inserting a single other row in
these minors bounds each partial head product times the
corresponding opposite column by \(L^{9n}\) as well.
Multiplication by the inverse partial products costs \(L\).
Back substitution on the opposite columns, followed by
the adjoint identity for the inverse, gives the two stated
sizes. The residual element acts on both quadric measures
without changing their pairing. The quadratic estimate
\eqref{eq:real-floor-Plancherel} and Cauchy--Schwarz now
bound the double average by the product of its two
one-floor squared norms, with squared factor
\((\pi^2/|\xi|^2)^{k-1}\Lambda^{10^6n^3}\).
Integrate over \(m_j\) by Cauchy--Schwarz against the
weights \(P_j(g,x)^{-1}\) and \(P_j(w_p^{-1}g,x)^{-1}\).
After translating the second factor by the head, apply
\eqref{eq:real-inverse-weight} to both. The translation
preserves the quotient of \(m_j\) by the residual group:
disintegrate the invariant Haar \(m_{n+1}\) along its upper
factors, which commute with the head. This proves the
first inequality.

In the second case \(d=w_q^{-1}w_p\) scales \(e_i\) by
\(p_i/q_i\). On \(N_i\) the difference of characters is
\(-\xi p_i\sigma_{\mathsf U}\). Expand \(m_j\) along
\(\eta_i\) and apply \eqref{eq:real-Heis-Plancherel} with
\(u=p_i^{-1}\); the frequency then has modulus \(|\xi|\).
Write \(w_{p,<i}\) for the head through \(i-1\). On the twisted side retain
\[
{\bf1}_{\{w_pg\ {\rm near\ at}\ j\}}\,
\frac{P_j(g,x)}{P_i(w_{p,<i}g,x)}\,
|K_j^{d}(g,gx)|^2.
\]
The two weights are unchanged by the current \(N_i\).
On its support, both \(g\) and \(w_pg\) are near at
\(j\). Choose the size-\(60n^2\) representative above
for one support point and for each of the others.
The residual matrices fix \(e_i^*\), so comparing two
representatives bounds the centered \(i\)-th opposite
column by size \(200n^2\), including the factor \(p_i\)
from the head. Thus the exponent in
\eqref{eq:real-Heis-Plancherel} is at most \(10^6n^3\).
After that inequality the numerator \(P_j\) cancels
against the one-floor bound \(B_j/P_j\).
Apply \eqref{eq:real-inverse-weight} at \(i\) to the
remaining denominator. On the untwisted side the
Cauchy--Schwarz integrand is
\(C_i(g,x)/P_j(w_p^{-1}g,x)\), with \(C_i\) a term of
\(Z_0(K^1,x)\) after integrating against \(\theta_{<j}\).
Apply \eqref{eq:real-inverse-weight} at \(j\) there.
The factor \(\operatorname{fl}_i(p_i^{-1})\) from
\eqref{eq:real-Heis-Plancherel} completes the product
over \(a<j\) on the twisted side, proving the second
inequality.

\paragraph{Integration in the position.}
In the position integrals the twist acts only on head pairs below \(j\).
For an unaveraged kernel put
\[
\mathfrak N(K)=\iint |K(g,y)|^2
\,d\theta_{<n+1}(g)d\theta_{<n+1}(y).
\]
For a size bound \(L'\ge R_c\) on \(x-1\), with
\(\Lambda'=(L')^2\), one has
\begin{equation}\label{eq:real-position-self}
\int_{\text{size}(x-1)\le L'} Z_j(K,x)\,d(\lambda x)
\le n\,\pi^{2(k-1)\varrho}(\Lambda')^{4600n\varrho}
\mathfrak N(K).
\end{equation}
To see this, set \(M=\lambda dg\),
\(M=\eta_{<a}*\rho_a\), with
\(\rho_a=\eta_a*\cdots *\eta_{\varrho-1}*
\theta_{<n+1}\) in the order given by the ascending
Heisenberg product. Use in the \(a\)-th weighted square
the substitution \(y=g x\) and disintegrate \(M\) in
the second variable. The second weighted integral
above bounds its contribution by \(\prod_{i<a}K_i\),
where \(K_i=\pi^{2(k-1)}(\Lambda')^{4600n}\).
In detail, \(K_{a+1}(g,\nu y)\) differs from \(K_{a+1}(g,y)\)
by a unitary character for \(\nu\in N_{<a}\), and its
nonvanishing forces \(g\) to be near at \(a+1\), hence near
at \(a\) for the weight estimate. The
remaining integral is
\[
D_a=\iint |K_{a+1}(g,y)|^2\,{\bf1}_{\{m_a(g,y)>0\}}\,
d\rho_a(y)d\theta_{<a+1}(g),
\]
where \(m_a(g,y)\) is the measure of \(v\in N_{<a}\)
with \(g^{-1}vy-1\) of size one in the base \(L'\).
For \(a<\varrho\), expand \(\rho_a=\eta_a*\rho_{a+1}\).
Its inner integral is over \(n'\in N_a\) with
\(m_a(g,n'y)>0\) and \(K_{a+1}(g,n'y)\ne0\).
Fix one such \(n_0\) and choose
\(\nu_0,\nu'\in N_{<a}\) making
\(x_0=g^{-1}\nu_0n_0y\) and \(x'=g^{-1}\nu'n'y\)
positions in the box. Choose \(tq\in Q_{a+1}\) with
\(g_0=tq g\) boxed, where \(t\in Q_{a+1}\cap G_a\)
and \(q\in N_{<a}\). Then
\[
(g_0x_0)(g_0x')^{-1}=\nu\,t n_0(t n')^{-1}
\qquad\text{for some }\nu\in N_{<a},
\]
because \(N_a\) and \(G_a\) normalize \(N_{<a}\).
Subtracting one gives \(g_0(x_0-x')(g_0x')^{-1}\).
Its factors have sizes at most \(4\) and \(8\) after the
first multiplication, so the whole matrix has size at
most \(4+8+1\le14\). Here \((g_0x')^{-1}\) uses the
adjoint identity. This supplies the centered column
bound in \eqref{eq:real-Heis-Plancherel}. To undo the centering in
the next upper average, write \(t=n_t r\) with \(n_t\in N_a\),
\(r\in G_{a+1}\). The conjugates of \(n_t,n_0,q\) lie in
\(N_{<a+1}\) and disappear in the absolute square. Right
translation by \(r\) preserves the orbit measure of
\(\theta_{a+1}\) and restores the arguments \(g,y\). The twist \(d\)
commutes with \(N_a\), since \(a\ge j\). The character
difference for a shift of the second argument is thus
\(\sigma_{\mathsf U}\), and the cost at \(\xi=u=1\) and
sizes \(1,14\) is exactly \(K_a\).

The result has the indicator of \(m_{a+1}(g,y)>0\),
which holds when the preceding \(N_a\)-support has
positive measure. A simultaneous translate by
\(\sigma\in G_{a+1}\) preserves this indicator, since
\(\sigma\) normalizes \(N_{<a+1}\) and preserves its Haar.
Disintegrating \(M\) by that subgroup shows that
\(y\mapsto\sigma y\) preserves the \(\rho_{a+1}\)-integral
of left-\(N_{<a+1}\)-invariant functions. This absorbs its
action on the second variable. Its action on \(g\) adds
\(\theta_{a+1}\) to \(\theta_{<a+1}\), giving
\(D_a\le K_aD_{a+1}\).
At \(a=\varrho\) discard the indicator and use Jensen's inequality
for the remaining compact-group average. That group has probability
Haar measure, and left invariance absorbs the compact translate in
the second argument. The resulting bound is
\(D_{\varrho}\le\mathfrak N(K)\).
Thus each of the at most \(n\) expanded squares is bounded
by the right hand side without \(n\), proving
\eqref{eq:real-position-self}.

Let \(f_0(x)\le F_j^+(x)\) and suppose \(f_0^2\le e_0^2\mathfrak D_j\)
on a given size-\(L'\) band in \(x-1\).
Apply Cauchy--Schwarz and \eqref{eq:real-position-self}.
The change of the second kernel under \(w_q^{-1}w_p\)
on the upper measure has factor
\(\prod_{a<j}|p_a/q_a|^{2(k+2(\varrho-a))}\):
in a Weyl law it is precisely the change of its scalar
pivot in the density and \(dc\). In the square root,
this factor times
\(\kappa_j\prod_{a<j}\operatorname{fl}_a(p_a^{-1})\)
equals \(\prod_{a<j}|q_a|^{-1}\le L\).
It follows that
\begin{equation}\label{eq:real-position-band}
\begin{split}
&\kappa_j\int_{\mathrm{band}}f_0\,d(\lambda x)\\
&\qquad
\le e_0\pi^{2(k-1)\varrho} L^{3\cdot10^6n^3+2}
(L')^{10^5n^2}
\sqrt{\mathfrak N(K^1)\mathfrak N(K^{1}_{V,V'})}.
\end{split}
\end{equation}
In the second factor the kernel on the right is untwisted,
since its change-of-variables factor was included on the left.

To obtain an integrable majorant for all positions, put \(T_i=tL^{11ni}\), \(t\ge1\).
Shell \(i\) is \(\max |(x-1)_{ab}|\le T_{i+1}^{99n}\)
with the preceding shell sizes removed. If \(i\ge1\),
nonzero averages on that shell require one of the close
pair ranges at or above \(j\) to have area at most
\(\pi/T_i^2\). Indeed otherwise choose an opposite
coordinate \(c\) of modulus at least \(1/T_i\) in each
such range. For the boxed arguments \(A=uy,\ B=vyx\), the
normalized vectors are \(A(y^{-1}z')/c\) and \(B((yx)^{-1}z')/c\).
Since the vectors in parentheses have norm at most \(1/2\) and
\(|c|^{-1}\le T_i\), the columns and their differences have size
at most \(6\) in base \(T_i\).
For the earlier columns the same assertion follows from
the head minors, since \(T_i\ge L^{11n}\).
Back substitution in triangular order bounds the
relative unipotent minus \(1\), and its inverse by the
adjoint identity, by size \(6+4+(12+8)\varrho\).
The two boxed matrices then give size \(99n\) for \(x-1\),
a contradiction.

Weighted Cauchy--Schwarz on a floor with a cap of area
\(\sigma_0\) gives the factor \(\sigma_0^s\) in its squared
bound, by integrating \(P_a/P_{a+1}\) and the weighted
square \(C_a\). If the cap occurs later, expand
\(B_a\) and apply this inequality on the later floor.
The intervening inverse-volume integrals cost at most
\(\Lambda^{10^4n\varrho}\), already included in
\(\mathfrak D_j\). The floor mass bound, with no inverse
volume, is at most \(R_c^{24(k-1)+2574n}\) by the
size-\(7\) quadric estimate and the \(k-1\) beam coordinates.
Consequently \(F_j^+(x)^2\le e_i^2\mathfrak D_j(x)\)
on shell \(i\), with
\[
e_i=(\pi R_c^{24})^k R_c^{9999n}T_i^{-s}.
\]
At \(t=1,i=0\) the same bound uses no cap.
For \(t>1,i=0\) assume the bound with
\(e_0=(\pi R_c^{24})^k t^{-s}\).
Inserting \(L'=T_{i+1}^{99n}\) in
\eqref{eq:real-position-band} yields a geometric sum
bounded by twice its first term because
\(s>10^9 n^3\).
If \(\|V'\|_2\le\epsilon |I|^{1/2}\), then
\(\sqrt{\mathfrak N(K^1)\mathfrak N(K^{1}_{V,V'})}
\le \epsilon(\lambda |I|)^2\) by the quotient measure
identity and Cauchy--Schwarz. Thus the normalized bound is
\begin{equation}\label{eq:real-shell-estimate}
\frac{\vol U(k)}{\vol U(r)}
\frac{\kappa_j\int f_0\,d(\lambda x)}{(\lambda |I|)^2}
\le \Theta L^{10^9n^4} R_c^{24k}
t^{9.9\cdot10^6n^3-s}\epsilon.
\end{equation}
Here \(\Theta=(\vol U(k)/\vol U(r))\pi^{(2\varrho+1)k}\).
The losses from the first shell radius, the floor mass
and the geometric sum are contained in \(L^{10^9n^4}\):
their exponent is at most
\(3\cdot10^6n^3+2+11n(9.9\cdot10^6n^3)+9999n+1\).
Taking \(t=1\) proves absolute integrability of the
positive majorants, including those for a mixed kernel.

Apply \eqref{eq:real-shell-estimate} to either phase in
\eqref{eq:real-two-phases}, with
\(t=\max(1,R_c^{24}|\xi|)\). The first-shell assumption
follows from \((\pi/|\xi|)^{k-1}\le
(\pi R_c^{24})^k t^{-s}\) if \(t>1\).
The form vanishes unless the absolute values of all
head partial products of \(p,q\) are at most \(R_c^{9n}\),
by the minor bound on the support.
Choose \(L\) to be the maximum of \(R_c\) and the
inverse absolute values of the head partial products.
Put \(\ell_K(a)=a^K\min(1,a^6)\) and
\(H_j(p)=\prod_{i<j}\ell_{n^6}(|p_0\cdots p_i|^{-1})\).
Then \(L^{10^9n^4}\le L^{n^6}
\le R_c^{9n(n^6+6)(2j+1)}H_j(p)H_j(q)\).
Since \(s-9.9\cdot10^6n^3\ge k-n^7+6\) and
\(R_c^{24}/t\le|\xi|^{-1}\), the estimate gives
\begin{equation}\label{eq:real-band-bound}
|\mathcal J_j^\omega(p,q)|\le
\Theta b^{2000n^9}\ell_{k-n^7}(|\xi|^{-1})H_j(p)H_j(q)
\end{equation}
in both cases. The exponent \(2000n^9\) contains
\((6n+2)(24n^7+9n(n^6+6)(2j+1))\),
and is independent of \(k\).

\paragraph{The common pivot and the bottom energy.}
For a common final entry of absolute value greater than one set
\begin{equation}\label{eq:real-top-vector}
\begin{split}
\mathcal C_V(g)&=\int_G V(y)\otimes V(g^{-1}y)^*\,dy,\\
\Xi(p)&=
\frac{\sqrt{c_G}}{|I|}
(|p_\varrho|^2-1)_+^{(k-1)/2}
\prod_{a<\varrho}|p_a|^{k-1+2(\varrho-a)}
\mathcal C_V(w_p t(p_\varrho)).
\end{split}
\end{equation}
Set \(\Xi(p)=0\) when \(|p_\varrho|\le1\).
On \(|c|>1\) take \(t(c)\) on the plane spanned
by \(x_0,z\) to have diagonal entries \(-\bar c,-c\)
and off-diagonal entries \(\sqrt{|c|^2-1}\), acting as
the identity on its orthogonal complement. Thus its
last frame pairing is \(c\).
The top form is \(J_{\varrho+1}(p,q)=
\langle\Xi(p),\Xi(q)\rangle\), hence is positive
semidefinite on a fixed last pivot. It is continuous.
To verify the local compact support in \(y\), move each
of the two cut points into the norm ball \(R_c\) by a
Bessel unipotent. The two inverse frames now have norm
at most \(R_c\) in every column. Their cross Gram matrix is
\(L^*\diag(p_0,\ldots,p_{\varrho-1},c)L'\), where \(L,L'\)
are the two upper unitriangular frame matrices.
Elimination in the leading \(\varrho\)-square block bounds
the leading blocks of \(L,L'\), because the pivots \(p_a\)
are locally bounded away from zero. The last row and column
of the cross Gram matrix bound the last columns of
\(L,L'\) by two triangular systems with those same pivots.
Thus the original two inverse frames are bounded.
Their isotropic columns include \(y^{-1}e_a\)
and nonzero multiples of \(y^{-1}e_a^*\), since \(t(c)\)
fixes these coordinates. The first frame includes \(y^{-1}z\).
The norm estimate for the negative directions used above
bounds \(\|y\|\) from these columns.
The argument uses only the first \(\varrho\) pivots, so it
also bounds the integrals as \(|c|\) tends to one.
The prefactor then tends to zero. If \(t(c)\) is replaced by
any \(t\in G_\varrho\) with last frame pairing \(c\),
the top inner product is unchanged. The compact
Cartan decomposition writes \(t=h\,t(c)\,h'\) with
\(h,h'\in H_0\) when \(|c|>1\). They commute with the heads,
and covariance of \(V\) and a Haar change of variables
act unitarily on the tensors in both slots. When \(|c|\le1\)
the prefactor vanishes.

The substitutions in Section~\ref{sec:open-cell-coordinates}
apply by \eqref{eq:real-shell-estimate}. At the last step
the compact translates act unitarily on both correlation
tensors. In their Gram product the two Haar factors
\(\lambda\) cancel \(\lambda^2\) in \eqref{eq:real-floor-form}.
The last quotient density times \(\vol U(k)/\vol U(r)\) is
\(c_G(|c|^2-1)_+^{k-1}\), giving precisely
\eqref{eq:real-top-vector}. Thus for \(j\le\varrho\),
\begin{equation}\label{eq:real-pivot-recurrence}
\mathcal J_j^{\,\psi(\xi Z_{jj})}(p,q)
=\int_{\C}\psi(\xi c) J_{j+1}((p,c),(q,c))\,dc .
\end{equation}

It remains to estimate \(J_0\). Write
\[
\delta_{AB}(x)=\lambda\int_{\mathsf U\backslash G}
\langle A(y),B(yx)\rangle\,d\dot y .
\]
Duality and \eqref{eq:real-derivative-Schur} at the
empty word give
\(\int_G|\delta_{VW}(x)|^2\,dx\le
\lambda^2 |I|^2/d\).
Multiplication by the normalization of \eqref{eq:real-floor-form}
and by the factor \(\lambda\) in the level measure gives at
most \(1/d\) by \eqref{eq:real-haar-ratio}.
Pointwise,
\[
|\delta_{VV}|^2\le|\delta_{VW}|^2+
2|\delta_{VV}|\,|\delta_{V,V-W}|.
\]
For the error use the positive mixed majorant in
\eqref{eq:real-shell-estimate}, with \(j=0\), \(t=1\),
\(L=R_c\), and \(\epsilon=b^{-5r^2}\) from
Lemma~\ref{lem:real-cutoff}. The contribution is bounded by
\[
2\Theta R_c^{10^9n^4+24k}b^{-5r^2}\le b^{-10}/d,
\]
since \(d\Theta\le b^{4r^2}\) and
\((6n+2)(10^9n^4+24k)+11\le r^2\).
Here the degree condition follows from the
compact-dual degree formula: the factorials in the
ratio of the compact-dual volumes cancel the
corresponding factors of \(d\), and the remaining
power of \(\pi\) is nonpositive. Bounding the weight
differences by \(L\) in the doubled-parameter convention
gives \(d\Theta\le L^{r(r-1)/2}\le b^{2r^2}\).
We have proved
\begin{equation}\label{eq:real-band-bottom}
|J_0|\le (1+b^{-10})/d .
\end{equation}
Equations \eqref{eq:real-band-bound},
\eqref{eq:real-top-vector}, \eqref{eq:real-pivot-recurrence}
and \eqref{eq:real-band-bottom} are the real-place input
to the additive summation in Appendix~\ref{app:poisson}.
