---
type: proposition
title: "The finite and real factors in the energy / The two moments at the principal level"
status: draft
source:
  kind: "original"
  location: "sections/finite-cell.tex, lines 876-1007; sections/local.tex, lines 3-228 (running text of the manuscript)"
depends_on: ["real_absolute_tail", "real_cutoff_estimates", "real_large_discriminant_terms", "real_thin_discriminant_terms", "text_a_weighted_count_of_frequencies", "text_additive_summation_along_the_flag", "text_bessel_integrals_at_the_real_places", "text_bessel_integrals_at_the_real_places_11", "text_bessel_integrals_at_the_real_places_13", "text_bessel_integrals_at_the_real_places_15", "text_bessel_integrals_at_the_real_places_3", "text_bessel_integrals_at_the_real_places_5", "text_bessel_integrals_at_the_real_places_9", "text_characters_of_the_norm_one_torus", "text_finite_measures_for_the_open_cell", "text_frame_coordinates_and_local_disintegration", "text_hermitian_spaces_and_levels", "text_spanning_at_the_principal_level", "text_subspace_and_congruence_counts", "text_the_bottom_term_for_the_marked_vectors", "text_the_class_lattices_in_the_two_link_sum", "text_the_finite_fourier_estimates", "text_the_lifts_at_finite_level", "text_the_measure_of_the_unipotent_quotient", "text_the_open_cell_and_its_local_estimates", "text_the_scale_of_the_open_cell_estimate", "text_the_top_kernel_and_the_genus_average", "text_the_two_energy_estimates", "text_weights_and_measures"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_finite_ideles_a_f_and_u_j", "def_haar_measures_on_unitary_groups", "def_hermitian_spaces_x_j_y_j"]
tags: ["grh-manuscript", "sec-finite-cell"]
---

The assertions established in this passage of the running text (`sections/finite-cell.tex, lines 876-1007; sections/local.tex, lines 3-228 (running text of the manuscript)`, under the heading “The finite and real factors in the energy / The two moments at the principal level”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:finite-cell-energy`.

Choose representatives modulo the two frame-fixing unipotent
lattices with bounded real frame coordinates.
Let \(F_\gamma\) be the gauge of such a
term at level \(j\). Its numerator is the larger of the
product of the real absolute values of the frame invariant
and \(N^f|N_{E/\Q}(D_j)|/N^{2fd_j}\).
Its denominator is the product of the two finite indices
of the spans of the first \(\min(j,\varrho)\) conjugate
rows in the corresponding full isotropic row spans.
Propositions~\ref{prop:real-large-class} and~\ref{prop:real-thin-class}
bound the cut amplitude divided by \(\nu\). In the large-class
bound the normalization of Section~\ref{sec:finite-cell-energy}
uses \(\prod_a c_a=v_E^n/S_0^2\), with \(S_0=\prod_{v,a}l_{v,a}\)
and \(S_1=F_{\rm sc}\). Thus
\[
r_0^2=\frac{c_G^f S_1^2}{B_\infty^2 S_0^2},\qquad
C_*=M_0N^{kf}g^{f\varrho(2k+2\varrho+1)}c_* .
\]
With \(d_I=B_\infty\) and \(v_E=m_E^f\) this gives the
large-class normalization. In both cases the bound is
\[
\alpha_j(\gamma)=\tau^2\left(
\frac{V_j}{M_0 g^{2kf\min(j,\varrho)} F_\gamma^{k+1}}
\right)^{1/2},\qquad
M_0=|\overline{\mathsf S}|\,\#\{c\}\,N^{-kf}.
\]
Take two representatives over the same \(c,s,c'\).
Let \(T^\circ\) be the image in the positive middle space
of the common link, requiring both components to be
orthogonal to the middle negative vector. Write
\(c_T=k-\dim T^\circ\) and \(D_T\) for the discriminant
of its intersection with the class lattice. For \(\gamma\)
denote by \(o_\gamma\) the index of the frame-pairing
values on that intersection and by \(s_\gamma\) the
saturation index of the two isotropic frames together.
Set \(P_\gamma=D_To_\gamma s_\gamma\).
The lattice comparison in Appendix~\ref{sec:link-discriminant}
gives
\begin{equation}\label{eq:pair-input}
P_\gamma P_{\gamma'} X'^{\,2}
\le (2/g)^{2if} F_\gamma F_{\gamma'},\qquad
c_T\le i+d_j .
\end{equation}
The integer \(i\ge0\) is zero only for equal links.
The factor \(X'\) is \(X_0\) for \(j=\varrho+1,\ i=0\),
and one otherwise.

## Proof

*Transcribed verbatim: sections/finite-cell.tex, lines 876-1007; sections/local.tex, lines 3-228 (running text of the manuscript).*

\subsection{The finite and real factors in the energy}
\label{sec:finite-cell-energy}

Write \(B_v\) for the number of real Bessel
coordinates at \(v\), and \(B_\infty=\prod_v B_v\),
so \(d_c=\#\{c\}B_\infty\).
Put \(V(j)=\prod_{a=1}^j 2\pi^a/(a-1)!\), the volume
before normalization to the compact-dual Haar measure.
Then
\[
c_G=\frac{V(k)}{V(r)}
\frac{2\pi^k}{(k-1)!},\qquad
F_{\rm sc}=\prod_{v,a\le\varrho}
l_{v,a}^{k+2(\varrho-a)},\qquad
r_0=\frac{c_G^{f/2}}{B_\infty}\,
\frac{F_{\rm sc}}{\prod_{v,a\le\varrho}l_{v,a}} .
\]
The factor at \(v\) in \eqref{eq:real-top-vector}, for scaled
pivots \(l_{v,a}v(p_a)\) and \(N^{-1}v(t)\), is
\[
\frac{\sqrt{c_G}}{B_v}
\bigl(|v(t)/N|^2-1\bigr)^{(k-1)/2}
\prod_{a<\varrho}|l_{v,a}v(p_a)|^{d_a}.
\]
Its product over \(v\) is \(\rho_p\) in
\eqref{eq:finite-cell-packet}. Multiplying by \(\gamma_\varrho(p,1)\)
gives \(r_0\sqrt{G_t}\) by the product formula on the \(S_f\)-units
\(p_a\). The Gram form is independent of the choice of the middle
isometry with last pivot \(t\), as proved after
\eqref{eq:real-top-vector}. Its transitions, frequencies and bottom
are \eqref{eq:real-pivot-recurrence}, \eqref{eq:real-band-bound} and
\eqref{eq:real-band-bottom}.

The stabilizer of the enlarged lattice at \(N\) acts on the
distinguished nonzero vector in the dual residue
representation. Section~\ref{sec:hermitian-spaces}
identifies its defining congruence with fixation
of that vector. Each of the \(f\) factors gives
index \(N^k-1\). The marked level then gives index
\(|\bar H_0|\), independently of the condition
at \(N\). With trivial class stabilizers as above,
\[
\#\{c\}=|\bar H_0|(N^k-1)^f M_k .
\]
The ratio of two successive standard masses can
be read from the same genus identity, using
integral vectors of norm one in dimension \(j+1\).
The orbit stabilizer gives the mass in dimension
\(j\): an integral norm-one vector splits off an
orthogonal unit line and its complement is unimodular.
All local unimodular complements are in the standard
genus, by the integral Hermitian basis argument above.
The integral over the finite adelic inverse different of
the fixed field contributes exactly \(v_E^{j+1}\). Indeed
the character on \((\langle x,x\rangle-1)/2\) is trivial
there for every integral vector in the given convention.
The complement
has absolute integral at most \(2^{-\varrho-1}\)
times this term, by the ideal sum at exponent
\(2\varrho+5\). Indeed \(8f\le2^\varrho\) and
\(j\ge4\varrho+12\); the zeta argument following
\eqref{eq:finite-cell-haar} applies. This gives
\[
\log\frac{M_{j+1}}{M_j}
= f\log\left(
\frac{\operatorname{rd}_E^{j+1/2} j!}{(2\pi)^{j+1}}
\right)+\delta_j,\qquad
|\delta_j|\le2^{1-\varrho}.
\]
All bounds here hold on the chosen scales,
since \(f\) is polynomial in \(x\) and \(\varrho\)
grows at least as a positive constant times
\(x^{1/2}\).

For \(c_a=v_E/(\prod_v l_{v,a}^2)\) and
\(E_0=d_c^2/(d_\infty M_r)\), insert
\eqref{eq:unipotent-covolume} and the formula
for \(C_*\) in \eqref{eq:finite-cell-packet}.
With \(d_U=\varrho(k+\varrho)\) the quotient is
\[
\begin{split}
\frac{C_*\prod_a c_a}{r_0^2\nu^2 E_0d_\infty}
={}&(1-N^{-k})^{-f}\frac{M_r}{M_k}
\left(\frac{V(r)}{2V(k)}\right)^f
v_E^{k+n+2d_U}|D_E|^{1/4-\varrho/2} \\
={}&(1-N^{-k})^{-f}\exp\left(\sum_{j=k}^{r-1}\delta_j\right).
\end{split}
\]
Use the consecutive compact volumes
\(V(j+1)/V(j)=2\pi^{j+1}/j!\)
and \(v_E=(2/\operatorname{rd}_E)^f\).
The total exponent of \(v_E\) is one more than
\(\sum_{j=k}^{r-1}j=k+n+2d_U-1\).
Both logarithmic errors in the last line are
\(o(b^{-9})\) on the chosen scales. In particular
the quotient is at most \(1+b^{-9}\) for large
\(x\).

For a finite set of rational packets, apply
\eqref{eq:finite-cell-packet} at each value of
\(t\), using one small \(L\) that works for all
the selected packets. Apply \eqref{eq:iterated-poisson}
to the product of the top forms with \(i=i_{\max}=\varrho\),
using \eqref{eq:finite-cell-frequency} for the
finite majorant. The finite bottom is
\((1+b^{-6})b^{-6k|\Sigma|}\) by
\eqref{eq:finite-cell-bottom}. The real bottoms
multiply to at most \((1+b^{-9})/d_\infty\)
since \(f\le b/1000\).
The bound at the end of Appendix~\ref{app:poisson}
is \(b^{-6kf-10}/d_\infty\) for the frequency
error divided by \(\prod_a c_a\).
The cutoffs off \(S_f\) are removed first on
each finite set of heads and packets by absolute
convergence, then the heads are exhausted.
The bound is uniform in these choices, so
the result holds for the sum of the retained
single-link squares in the nondegenerate open cell.
Dividing by \(r_0^2\nu^2\), their sum is bounded by
\begin{equation}\label{eq:finite-cell-single-link}
\begin{split}
&(1+b^{-6})(1+b^{-9})E_0
\left((1+b^{-6})(1+b^{-9})b^{-6k|\Sigma|}
+b^{-6kf-10}\right)\\
&\hspace{24mm}\le (1+b^{-4})b^{-6k|\Sigma|}E_0 .
\end{split}
\end{equation}
This is the single-link estimate entering
\eqref{eq:fixingset}. The subsequent coarse
estimate and positive-type argument take place
at the original finite quotient \(\GG\).

\subsection{The two moments at the principal level}

Let \(A^\flat\) use the cut Bessel functions of
Lemma~\ref{lem:real-cutoff}. By Corollary~\ref{cor:real-absolute-tail},
for each \(c,s\) the sum over \(c'\) of the integrated norms of
the kernel differences is at most \(\nu b^{-k^3 f}/2\).
Squaring this sum bounds the sum of its squares and gives
\[
\mathcal E(A_T-A_T^\flat,\Omega)
\le \tfrac14|\GG|\cdot\#\{c\}\, b^{-2k^3 f}
\le b^{-30}E_1 .
\]
Here \(|\GG|\le g^{fr^2}\), \(g\le b^{23}\), \(d_c\ge\#\{c\}\),
\(r<2k\) and \(2k^3 f-23fr^2\ge30\).

Use the rational discriminant
\(D_n\bar D_n-N^2D_\varrho\bar D_\varrho\) and the link
of Section~\ref{sec:open-cell-coordinates}.
At nonzero discriminant let \(w\) bound the sum of the retained
single-link squares divided by \(\nu^2\). Take \(C_0\ge E_1\),
with \(C_0\ge\tau^{20}E_1\) if the exceptional flag position can
occur. If some link is omitted, require
\(C_0\ge\tau^{12}E_0/X_0^k\), where \(X_0\) is the product
of the norms of the marked vector-fixing constraints.
For level \(j\), put \(d_j=j-\min(j,\varrho)\) and
\[
V_j=
\begin{cases}
E_0& j=\varrho+1,\\
\tau^{13-32j}E_1&0\le j\le\varrho .
\end{cases}
\]
The nonzero-discriminant terms have level \(j=\varrho+1\).
For either amplitude, only residues \(s\) satisfying finite
character agreement in Section~\ref{sec:spanning} contribute.
The same cancellation holds within each link, which is preserved
by independent left and right unipotent translations.
On the degenerate part, unfolding the class cutoffs leaves an
integral over the lattice quotient of the common unipotent subgroup.
It vanishes unless the relative character there is trivial, in
which case the product formula gives agreement of the finite
characters on the rational common subgroup.
Then Section~\ref{sec:link-discriminant} gives the level
\(0\le j\le\varrho\), with nonzero \(j\)-th leading minor and
a common norm-one leading coefficient in each subsequent position.

Choose representatives modulo the two frame-fixing unipotent
lattices with bounded real frame coordinates.
Let \(F_\gamma\) be the gauge of such a
term at level \(j\). Its numerator is the larger of the
product of the real absolute values of the frame invariant
and \(N^f|N_{E/\Q}(D_j)|/N^{2fd_j}\).
Its denominator is the product of the two finite indices
of the spans of the first \(\min(j,\varrho)\) conjugate
rows in the corresponding full isotropic row spans.
Propositions~\ref{prop:real-large-class} and~\ref{prop:real-thin-class}
bound the cut amplitude divided by \(\nu\). In the large-class
bound the normalization of Section~\ref{sec:finite-cell-energy}
uses \(\prod_a c_a=v_E^n/S_0^2\), with \(S_0=\prod_{v,a}l_{v,a}\)
and \(S_1=F_{\rm sc}\). Thus
\[
r_0^2=\frac{c_G^f S_1^2}{B_\infty^2 S_0^2},\qquad
C_*=M_0N^{kf}g^{f\varrho(2k+2\varrho+1)}c_* .
\]
With \(d_I=B_\infty\) and \(v_E=m_E^f\) this gives the
large-class normalization. In both cases the bound is
\[
\alpha_j(\gamma)=\tau^2\left(
\frac{V_j}{M_0 g^{2kf\min(j,\varrho)} F_\gamma^{k+1}}
\right)^{1/2},\qquad
M_0=|\overline{\mathsf S}|\,\#\{c\}\,N^{-kf}.
\]
Take two representatives over the same \(c,s,c'\).
Let \(T^\circ\) be the image in the positive middle space
of the common link, requiring both components to be
orthogonal to the middle negative vector. Write
\(c_T=k-\dim T^\circ\) and \(D_T\) for the discriminant
of its intersection with the class lattice. For \(\gamma\)
denote by \(o_\gamma\) the index of the frame-pairing
values on that intersection and by \(s_\gamma\) the
saturation index of the two isotropic frames together.
Set \(P_\gamma=D_To_\gamma s_\gamma\).
The lattice comparison in Appendix~\ref{sec:link-discriminant}
gives
\begin{equation}\label{eq:pair-input}
P_\gamma P_{\gamma'} X'^{\,2}
\le (2/g)^{2if} F_\gamma F_{\gamma'},\qquad
c_T\le i+d_j .
\end{equation}
The integer \(i\ge0\) is zero only for equal links.
The factor \(X'\) is \(X_0\) for \(j=\varrho+1,\ i=0\),
and one otherwise.

The summable weights of the two terms are
\[
w_{\gamma,\gamma'}=
\frac{D_T^{-k-1}
(g^{2f\min(j,\varrho)}o_\gamma s_{\gamma'})^{-k}}
{M_0(2\tau^2)^{c_T}} .
\]
Their total over ordered pairs at level \(j\) is at most
\(2\tau^2\), by Appendix~\ref{sec:link-count}.
In the product of class sizes use
\(F_\gamma F_{\gamma'}\ge D_T^2\) for the factor with
exponent \(-1/2\), and \eqref{eq:pair-input} for the
factor with exponent \(-k/2\). This gives
\[
\alpha_j(\gamma)\alpha_j(\gamma')
\le \frac{\tau^4 V_j(2\tau^2)^{d_j}c_{\rm ind}^{\,i}}{X'^{\,k}}
(w_{\gamma,\gamma'}w_{\gamma',\gamma})^{1/2}.
\]
Here \((2\tau^2)^{c_T}(2/g)^{ikf}\le
(2\tau^2)^{d_j}c_{\rm ind}^{\,i}\).
The prefactor is at most \(C_0/\tau^3\).
For \(j=\varrho+1,\ i>0\), use
\(\tau^{18}c_{\rm ind} E_0\le E_1\) and
\(c_{\rm ind}\le1\). For \(j=\varrho+1,\ i=0\), an
equal link is in this error only if omitted, and
\(\tau^{12}E_0/X_0^k\le C_0\).
For \(1\le j\le\varrho\) the prefactor is at most
\(\tau^{17-32j}E_1\), and the exceptional-position assumption
gives \(C_0/\tau^3\) at \(j=0\).
After removing the retained squares the arithmetic--geometric
mean and the weight sum give an error at level \(j\) of at most
\[
2C_0/\tau\le C_0 b^{-30}4^{-(\varrho+1-j)}.
\]
Use \(kf/4\ge31+\varrho+1-j\) and \(b\ge1000\).
Adjoin the degenerate levels in order starting with zero
amplitude. At each step the lower-level sum and the next
level have energy at most the displayed bound, so the enlarged
sum costs at most four times that bound. This gives
\(C_0b^{-30}\) for the entire degenerate amplitude.

Apply the weighted triangle inequality for the squared norm
with \(\epsilon=b^{-4}\), first to truncation and then to
the degenerate part. The top-level error gives
\begin{align*}
\mathcal E(A_T,\Omega)&\le (1+\epsilon)^2 w+
b^{-30}C_0\bigl((1+\epsilon)^2+(2+\epsilon)(1+\epsilon^{-1})\bigr)\\
&\le (1+b^{-4})^2w+b^{-12}C_0 ,
\end{align*}
since the parenthesis is at most \(8+4b^4\).
Use \(w=0\) for \eqref{eq:off-energy}.

For \eqref{eq:total-energy}, consider a set \(\Sigma\) of
marked places above \(g_0\). At each \(w\in\Sigma\) fix a
nonzero frame vector in the standard action or the dual
action. Let \(\Omega_\Sigma\) consist of the elements fixing
all these vectors, with the additional restriction that
at some chosen place over \(g_0\) all the leading frame
minors are nonzero. The additional restriction is omitted
if \(\Sigma\) consists of all the chosen places over \(g_0\).
With \(Y_\Sigma=b^{-6k|\Sigma|}E_0\), the single-link
quadratic sum on this set is bounded by
\((1+b^{-4})Y_\Sigma\) by \eqref{eq:finite-cell-single-link},
with the same marked vector conditions. To apply the coarse estimate
with \(C_0=Y_\Sigma\), note that
\(\tau^{20}E_1\le \tau^{-24}E_0\le Y_\Sigma\).
Links are omitted only if \(|\Sigma|=f\), when
\(X_0=g_0^f\) and \(\tau^{12}g_0^{-kf}\le b^{-7kf}\le
b^{-6kf}\). Thus the coarse estimate implies
\begin{equation}\label{eq:fixingset}
\mathcal E(A,\Omega_\Sigma)
\le (1-b^{-4})(1+9b^{-4})Y_\Sigma .
\end{equation}
In fact \((1+t)^3+t^3\le(1-t)(1+9t)\)
for \(0\le t=b^{-4}\le10^{-12}\).

Remove the leading-minor restriction by induction on the
number of missing places. Let \(\Theta\ge0\) be of positive type
on \(\GG\), with mass on each subset at most the energy there
and support fixing the prescribed vectors for \(\Sigma\).
Its total mass \(M\) satisfies \(M\le(1+9b^{-4})Y_\Sigma\)
when all \(f\) places are fixed, by \eqref{eq:fixingset}.
Assume the claim for larger \(\Sigma\) and suppose
\(M>(1+9b^{-4})Y_\Sigma\). At a missing place \(w\), multiply
by a nonzero vector's stabilizer indicator, a coefficient of a
permutation representation. This preserves positive type, and
induction bounds the mass by \(b^{-6k}M\) in either the
standard or dual action.

Let the residue field at \(w\) have size \(q\) and let
\(U,V\) be the two rectangular matrices defining a
leading \(m'\)-row minor \(V^{\mathsf t}s_w U\).
For \(x=Ua\), \(y=Vb\), let
\(\psi\) be a nontrivial additive character of the finite field.
If \(a,b\ne0\), the two fixed-vector bounds imply
\[
\left|\sum_s\Theta(s)\psi(y^{\mathsf t}s_w x)\right|
\le q^{r/2}b^{-6k}M .
\]
Write \(\Theta\) as the coefficient of a vector \(v\).
Average \(v\otimes\delta_x\) and \(v\otimes\widehat\delta_y\)
over \(\GG\) in its tensor product with the residue permutation
representation, with the Fourier vector normalized. The inner
product of the averages gives the sum divided by
\(|\GG|q^{r/2}\), up to conjugation. Their squared norms are
the two stabilizer masses divided by \(|\GG|\), proving
the estimate by Cauchy--Schwarz. If \(a=0\) or \(b=0\), use \(M\).

Summing over \(a\) and averaging over \(b\) counts the
kernel of the minor, by orthogonality of \(\psi\).
The contribution of \(a=0\) and \(b=0\) is at most \(2M\).
A singular minor contributes at least \(q\) to this count.
It follows that the mass of the singular-minor set is at most
\[
q^{-1}\bigl(2+q^{m'+r/2}b^{-6k}\bigr)M\le3b^{-10}M .
\]
Here \(q\le b^{11}\), \(m'\le\varrho+1\), and
\(11(m'+r/2)\le6k\) follow from the standing rank bound.
Thus at most \(3(\varrho+1)b^{-10}M<b^{-4}M\) lies outside
\(\Omega_\Sigma\), since every element outside has a
singular leading minor at \(w\).
On \(\Omega_\Sigma\) the mass is at most
\((1-b^{-4})(1+9b^{-4})Y_\Sigma<(1-b^{-4})M\).
This contradiction proves the induction.

Finally take \(\Sigma=\varnothing\) and
\(\Theta(s)=\|P^*\rho(s)P\|_{\rm HS}^2\).
This function is of positive type: it is the
Hilbert--Schmidt coefficient of \(PP^*\) under
\(A\mapsto\rho(s)A\rho(s)^*\). Its mass on any set equals
the energy on that set by \eqref{eq:unfold}. The claim is
exactly \eqref{eq:total-energy}.
