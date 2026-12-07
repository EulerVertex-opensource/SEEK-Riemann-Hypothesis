---
type: proposition
title: "The integral comparison forms (part 3)"
status: draft
source:
  kind: "original"
  location: "sections/comparison-forms.tex, lines 674-1384 (running text of the manuscript)"
depends_on: ["archimedean_convolution", "auxiliary_lift_at_original_level", "classwise_match_of_comparison_forms", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_exchange_above_the_given_spaces", "text_the_lifts_at_finite_level", "text_the_norm_at_the_principal_level", "text_the_norm_at_the_principal_level_5", "text_weights_and_measures"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_angular_character_upsilon", "def_automorphic_data", "def_auxiliary_pairs_and_cuts", "def_class_sum_products_and_integral_lattice", "def_comparison_scales", "def_cyclotomic_field_and_place_sets", "def_denominator_constants", "def_haar_measures_on_unitary_groups", "def_level_primes_g0_g1_and_pi_g", "def_nominal_order_and_labels", "def_residue_characters_and_lift_characters", "def_self_dual_lattices_on_y_j", "def_split_tests", "def_tame_exponent_m_omega", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-comparison-forms"]
---

The assertions established in this passage of the running text (`sections/comparison-forms.tex, lines 674-1384 (running text of the manuscript)`, under the heading “The integral comparison forms (part 3)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Define the small table theta function by
\[
\theta_i^\circ(\zeta)(g')=
\sum_c \overline{
\mathcal K^{W_j,V^\circ}_{a_j,b^\circ}
[1_{\{T=Z\}},P^-_{\overline{\zeta_{i,c}}}](g',c)} .
\]
Its modulus is \(\mathfrak m^2\) and \(P^-_\xi\) is the
negative Weyl polynomial in the prescribed oscillator
variables. Small-class stabilizers are trivial. Let
\(\mathcal E\) be the kernel of the reduction from
\(\mathrm{GL}_r(R)\) to \(\mathrm{GL}_r(\OO_E/\mathfrak m)\),
and let \(\Delta_i\) be the determinant idele of
\(\gamma_i\) on the selected places and one elsewhere.
The finite Weil scalar of the divided lattice is
\[
\beta_i=\frac{(a_j)_{\rm bc}(\Delta_i)
\upsilon(\Delta_i)^{-r}}
{|\Delta_i|_{\A_f}^{r/2}} .
\]
This is the determinant character and the \(r\)-column
measure factor in the finite polarization. In particular
it is nonzero and independent of \(\eta\). The adjunction
reads
\begin{equation}\label{eq:comparison-adjunction}
\overline{\kappa_\eta}\langle F,u_\eta^* B_\eta\zeta\rangle
=\sum_i a_i\int_{[U(W_j)]}
\overline{F(g')F_i^\natural(g')}\,
\theta_i^\circ(\zeta)(g')\,dg'.
\end{equation}
Here \(a_i=|\mathcal E|g^\Lambda\overline{\beta\beta_i}\).
To obtain the adjunction, first evaluate the theta integral of
one point form by unfolding at its defining class. The finite
translation by \(\gamma_i\) contributes its Weil multiplier. At
the chosen places its support condition is the equation for
\(G_0X\) above. On each term of the indicator sum change
variables by a lift of \(Y\) on the rank-\(r\) group. The determinant
character at the chosen places is unchanged since \(Y\equiv I\)
modulo \(\mathfrak m\); at the twist places the lift is the identity.
The polynomial of the Cartan product is the product of the positive
and negative polynomials on the two blocks. Thus each term carries
one large-block kernel and one small-block kernel at the same
translated argument. Summing the point forms over \(h'\) replaces
the large-block kernel by the coset kernel with line multiplier.
In the pairing with \(F\), right translation by each lift of \(Y\)
preserves the measure and fixes \(F\). Every term therefore gives
the same integral. Multiplication by \(\overline{\kappa_\eta}\)
substitutes \(\overline{F_i^\natural}\) for the conjugate coset
kernel, and the sum over the other class index yields
\(\theta_i^\circ(\zeta)\). This proves
\eqref{eq:comparison-adjunction} from the coset kernel comparison.

In the resulting period the level on the small block
is principal \(\mathfrak m^2\). In fact for \(k\equiv1\)
modulo \(\mathfrak m^2\),
\[
\gamma_i^{-1}\diag(1,k)\gamma_i\equiv1\pmod{\mathfrak m}
\]
at the selected places, since one inverse denominator
at most \(\pi^{-1}\) occurs in that conjugation. At
the twist places \(\gamma_i=1\) and the fixed twist
rows lie in the large block. The negative Weyl
covariance cancels the compact real action on this
period. Dividing it by the small-level volume is
therefore exactly the small class sum. By the Weyl
Gram pairing, evaluation of \(\theta_i^\circ\) is
pairing with the conjugated small-kernel vector.
Applying \(B_\eta\) to the table of these vectors
leaves, at each fixed large class, just the small
class sum shown to be zero. Consequently
\begin{equation}\label{eq:comparison-adjoint-table-zero}
\theta_i^\circ(B_\eta^*\Xi)=0
\qquad\text{for all }i.
\end{equation}

## Proof

*Transcribed verbatim: sections/comparison-forms.tex, lines 674-1384 (running text of the manuscript).*

Define the small table theta function by
\[
\theta_i^\circ(\zeta)(g')=
\sum_c \overline{
\mathcal K^{W_j,V^\circ}_{a_j,b^\circ}
[1_{\{T=Z\}},P^-_{\overline{\zeta_{i,c}}}](g',c)} .
\]
Its modulus is \(\mathfrak m^2\) and \(P^-_\xi\) is the
negative Weyl polynomial in the prescribed oscillator
variables. Small-class stabilizers are trivial. Let
\(\mathcal E\) be the kernel of the reduction from
\(\mathrm{GL}_r(R)\) to \(\mathrm{GL}_r(\OO_E/\mathfrak m)\),
and let \(\Delta_i\) be the determinant idele of
\(\gamma_i\) on the selected places and one elsewhere.
The finite Weil scalar of the divided lattice is
\[
\beta_i=\frac{(a_j)_{\rm bc}(\Delta_i)
\upsilon(\Delta_i)^{-r}}
{|\Delta_i|_{\A_f}^{r/2}} .
\]
This is the determinant character and the \(r\)-column
measure factor in the finite polarization. In particular
it is nonzero and independent of \(\eta\). The adjunction
reads
\begin{equation}\label{eq:comparison-adjunction}
\overline{\kappa_\eta}\langle F,u_\eta^* B_\eta\zeta\rangle
=\sum_i a_i\int_{[U(W_j)]}
\overline{F(g')F_i^\natural(g')}\,
\theta_i^\circ(\zeta)(g')\,dg'.
\end{equation}
Here \(a_i=|\mathcal E|g^\Lambda\overline{\beta\beta_i}\).
To obtain the adjunction, first evaluate the theta integral of
one point form by unfolding at its defining class. The finite
translation by \(\gamma_i\) contributes its Weil multiplier. At
the chosen places its support condition is the equation for
\(G_0X\) above. On each term of the indicator sum change
variables by a lift of \(Y\) on the rank-\(r\) group. The determinant
character at the chosen places is unchanged since \(Y\equiv I\)
modulo \(\mathfrak m\); at the twist places the lift is the identity.
The polynomial of the Cartan product is the product of the positive
and negative polynomials on the two blocks. Thus each term carries
one large-block kernel and one small-block kernel at the same
translated argument. Summing the point forms over \(h'\) replaces
the large-block kernel by the coset kernel with line multiplier.
In the pairing with \(F\), right translation by each lift of \(Y\)
preserves the measure and fixes \(F\). Every term therefore gives
the same integral. Multiplication by \(\overline{\kappa_\eta}\)
substitutes \(\overline{F_i^\natural}\) for the conjugate coset
kernel, and the sum over the other class index yields
\(\theta_i^\circ(\zeta)\). This proves
\eqref{eq:comparison-adjunction} from the coset kernel comparison.

\paragraph{Reproduction and separation.}
We record the equivariance at the original marked places.
Let \(\theta_\eta\) be the full descent on the receiving
form space. Its restriction to the \(e_0\)-part takes
values in the good source forms and is \(u_\eta^*\) there.
Indeed, for \(s=(s_w)_{w\in S_g}\), the marked action on
receiving forms is right translation by a lift of
\(\diag(s_w,1)\) times \(\prod_{w\in S_g}\chi_{\eta,w}(\det s_w)\).
On source forms it is right translation by a lift of \(s_w\).
In the split matrix model the simultaneous source and
receiver translations preserve the prescribed inclusion
at \(S_g\). The Weil determinant multiplier is the inverse
of the displayed character before taking the conjugate
kernel. This gives the equality of the two actions under
\(\theta_\eta\), with the twist-place data unaffected.
In particular \(\theta_\eta(e_0H)=e_0\theta_\eta(H)\).
The image \(Z_\eta\) is in the \(e_0\)-part by adjunction
and unitarity of the marked actions.

For finite reproduction on either indefinite group, let \(S,T\)
be the kernel spaces, with \(T\) definite and \(\dim T>2\dim S\).
Use unramified splitting characters and the finite vector
\(1_{\{X=e\}}\) modulo \(\mathfrak m^2\) for a coordinate
embedding \(e\colon S\to T\). Suppose that a nonzero holomorphic
Fock vector \(v_0\) has the normalized real matrix coefficient
\(M_{\mathbf u}\) on \(U(S)\), and that this coefficient is
integrable. At each definite class \(c\) of principal level
\(\mathfrak m^2\), take finitely many polynomials whose
Fock vectors span the real compact orbit of \(v_0\) on the
second group. Then at every \(x\) the functional
\begin{equation}\label{eq:comparison-reproducing}
\psi\longmapsto
\int_{U(S)(F_\infty)}\psi(xh)M_{\mathbf u}(h)\,dh
\end{equation}
is a linear combination of the pairings with the
corresponding theta kernels. Here \(\psi\) ranges over
rapidly decreasing forms of principal level \(\mathfrak m^2\).

Indeed subtract the rational and compact finite translates
from an arbitrary target argument to reduce it to a chosen
class representative and a real compact translate. The
compact finite factor fixes the named vector and the
unramified determinant characters. Thus the common kernel
of those finitely many pairings is contained in the kernel of
the entire lift of \(v_0\otimes 1_{\{X=e\}}\). With this
datum the split finite norm coefficient at the marked
places is a positive scalar times the indicator of
principal level \(\mathfrak m^2\). In the split Schr\"odinger
model a nonzero coefficient requires \(X\) and \(XD\)
to be in the fiber of \(e\). Both have integral left
inverses, so \(D\) and \(D^{-1}\) are integral. Reduction
then gives \(eD=e\) and hence \(D=1\bmod\mathfrak m^2\).
The coefficient there is the positive mass of
the fiber of \(e\). At the remaining finite places use
the vacuum. The mixed form of the stable-range norm
calculation in Corollary~\ref{lem:comparison-rallis-real-convolution}
then says that a zero lift gives, for every rapidly
decreasing \(\psi'\),
\[
\int M_{\mathbf u}(h)\,
\langle \psi',R(h)\psi\rangle\,dh=0.
\]
In this calculation the mixed test kills the finite
translations outside the integral compact subgroups,
so only the identity coset and the positive marked mass
remain. Integrability of \(M_{\mathbf u}\) and boundedness
of the rapid functions justify the interchange with the
Petersson product. The convolution is continuous and
bounded. The same calculation against rapidly decreasing
test functions shows that it vanishes first as a
distribution, then pointwise. This proves the kernel
inclusion for \eqref{eq:comparison-reproducing}.
A functional vanishing on the common kernel of finitely
many linear functionals factors through their joint
linear map, giving the asserted linear combination.

Apply this to \(S=W_j,T=V^\circ\) with the negative
highest minor vector, whose compact translates lie in the
negative Weyl representation. This is the actual small-table
function. Here \(n^\circ>2r\). Apply it also to
\(S=C^\pm,T=I^\flat\), with the product of the
\(2m\)-column positive highest determinants, \(h'\) at
each place. Since \(6m+1>2(3m)\), reproduction holds at
this rank. The real compact translates of its polynomial
are spanned by the determinants of the specified rows of
\(D_i^\flat\). For each class, expand each translated row
as a linear combination of the rows of that invertible
short basis. Multilinearity of the determinant and
expansion of the product give exactly the ordered lists
in the definition of \(i\). The real coefficient in this
application is \(M_{\boldsymbol\varsigma}\), where
\(\boldsymbol\varsigma\) has value \(-h'\) on the positive
\(2m\) rows and \(6m+1\) on the negative rows. All stated
weights include the vacuum shifts.

Write \(F_{\mathrm{hol}}=\overline F\). By Lemma~\ref{lem:comparison-rallis-injective}
the good adjoint \(u_1^*\) is onto. Any \(F\) is therefore
the full descent of an \(H\in Z_1\), by the marked
equivariance just proved. The joint highest polynomial
in that descent gives \(F_{\mathrm{hol}}\) holomorphic of lowest compact
weight \(\mathbf k\) for the negative of the row parameter.
Write \(\mathbf w\) for the weight of the unconjugated
small kernel. Its value at a row of sign \(s\)
and index \(o\) in that sign is
\[
j-m/2+n^\circ 1_{\{s=-1\}}
+1_{\{s=-1\}}\sum_{o<a<n^\circ}k^-_a(v).
\]
Use the order \(-1-o\) on the positive rows and \(o\)
on the negative rows. The positive kernel in \(K_{1,i}\)
has the weight
\[
s_v+n''1_{\{s=-1\}}
-1_{\{s=1\}}\sum_{o<a<n''}k^+_a(v).
\]
Indeed each minor of size \(a\) uses this row exactly when
\(a>o\), and the vacuum gives the first two terms. The
same counts in the joint harmonic on \(V\) use the sum
of these two vacuum shifts and both lists of minors.
Thus \(\mathbf k=\mathbf w+\operatorname{wt}(F_i^\natural)\).
The sums have the required compact dominance in the indicated
order. The bound on the row parameters gives
\(|\mathbf k|\le 2b+r\le5b\) after the shift by the
half-sums of roots.

For the small kernel and \(F_i^\natural\) use the definite
partners \(V^\circ\) and \(V''\), the latter by
\eqref{eq:comparison-classwise-match} at \(\eta=1\).
In these realizations the antiholomorphic root operators
are sums of mixed second derivatives in opposite-sign source
rows with the same receiver column. They kill the one-sign
minor polynomials. The compact raising operators kill the
highest minors by row addition. Compact receiver translates
commute with both source actions and span the Weyl coordinates.
This gives holomorphic covariance with the weights just counted.
For \(F_{\mathrm{hol}}\) the mixed derivatives also vanish,
since the two signs of the joint harmonic use disjoint columns.

For the opposite-sign gap, put \(a_-=m-j\). If \(a_->0\),
the row parameter at \(p_j-1\) plus \(w_j(v)\) is at
least \(h_2\), and the row parameter at \(p_j\) plus
\(w_j(v)\) is at most \(-h_2\). In the negative diagram
the column of height \(a_-\) clips the first of these
parameters at \(-w_j(v)-\lfloor t/2\rfloor\), then
subtracts the second parameter and one. It therefore
has multiplicity at least \(h_2-\lfloor t/2\rfloor-1\).
Every negative row lies in each such column. Hence
the difference between any negative and positive weight
in \(\mathbf w\) is at least \(h_2-t\). Adding the
positive-kernel weight preserves this lower bound.
Here \(h_2-t\ge300\nu\) with \(\nu=2ft^3\).
When \(a_-=0\), there are no opposite-sign pairs.
The theta kernels have moderate growth. The products
\(F F_i^\natural\) are rapid and have principal level
\(\mathfrak m^2\), by \eqref{eq:comparison-classwise-match}
at the trivial twist.

For either of these weights \(M_{\mathbf u}\) is its
holomorphic principal-minor coefficient, normalized
at \(1\). Put \(I_{\mathbf k}=\int |M_{\mathbf k}|^2>0\).
The bound used in the circle argument is
\begin{equation}\label{eq:carrier-moment-bound}
\int \|h\|^{6\nu}|M_{\mathbf w}(h)|\,dh
\le (5b)^{7\nu} I_{\mathbf k},
\end{equation}
where \(\|h\|\) is the maximum archimedean operator norm.
To bound the moment at a real place of rank \(n\), write \(P,N\) for the two sign blocks and set
\(e=|\det h_{PP}|=|\det h_{NN}|\). The equality follows
from Jacobi's identity and \(h^{-1}=Jh^*J\).
Every singular value of \(h_{PP}\) and \(h_{NN}\) is at
least one, by the sign-unitary equations. The same equations
bound each off-diagonal block by a diagonal block, so
\(\|h\|\le 2e\). Every principal minor within one sign
block has modulus at most \(e\), by the exterior-power
bound on the compression of that block. A minor on all
of \(P\) and part of \(N\) has the same modulus as its
complementary minor within \(N\), again by Jacobi's identity.

With nonincreasing weights within each block and \(P\) first,
the principal-minor formula is
\[
M_{\mathbf u,v}(h)=(\det h)^{u_n}
\prod_{i<n}\Delta_i(h)^{u_i-u_{i+1}},
\]
where \(\Delta_i\) is the leading minor of order \(i\).
Indeed near the identity the upper factor of the Gauss
decomposition fixes the highest vector, the lower factor
fixes its dual line in the pairing, and the diagonal factor
gives the displayed character. Polynomial vectors are analytic
for this calculation, since \(j\) applications of a quadratic
oscillator operator are bounded by a constant to the power
\(j\) times \(\prod_{i=1}^j(D+2i)\) at initial degree \(D\).
The only possible negative exponent occurs at \(i=\dim P\),
where \(|\Delta_i|=e>0\). The identity extends by real
analyticity. The minor bounds and \(|\det h|=1\) give
\(|M_{\mathbf u,v}(h)|\le e^{u_1-u_n}\le e^{-c}\).
For a definite group, \(\|h\|=1\) and the bound is \(1\).

To bound the volume of a norm ball relative to
\(I_v=\int |M_{\mathbf k,v}|^2\), use the same minor
formula near the identity, now with the shift
\(2\sum_i |k_i|\). If \(\|h-1\|\le 1/2\), the logarithm
of the modulus of a principal minor is bounded by
\(2n\|h-1\|\). There are at most \(20(n+1)b+2\)
numerator and denominator factors, since \(|k_i|\le5b\).
Thus \(|M_{\mathbf k,v}|\ge1/2\) on the ball of
radius \((200(n+10b+2)^5)^{-1}\).
A norm ball of radius \(R_0\ge 1\) is covered by at most
\((2000(n+10b+2)^6 R_0^2)^{2n^2}\) translates of
that ball. Indeed use a Euclidean net in the real
\(2n^2\) matrix coordinates and
\(\|h^{-1}\|=\|h\|\) to convert the ambient net distances
to distances from the identity. This bounds its volume
by \(4 I_v\) times the covering number.
For \(s=0,6\nu\) and \(c\ge300\nu\), keep \(s+4n^2+1\)
powers of \(e^{-1}\) at the given place. Summing on
\(2^a\le\|h\|<2^{a+1}\), \(a\ge0\), bounds the moment
of degree \(s\), divided by \(I_v\), by
\[
2^{s+8n^2+4}
\bigl(2000(n+10b+2)^6\bigr)^{2n^2}.
\]
Bound the maximum to the power \(6\nu\) by the sum of the
local powers and use \(I_{\mathbf k}=\prod_v I_v\). The
logarithmic loss is at most
\[
6\nu\log 2+\log f+
f\bigl((8n^2+4)\log 2+2n^2\log(2000(n+10b+2)^6)\bigr).
\]
For \(n=r\) this is at most \(7\nu\log(5b)\) for large
\(x\), since \(t=5r\) and \(\nu=2ft^3\). The same
bound holds on \(C^\pm\) for the weights used below,
of rank \(3m\) and opposite-sign gaps at least \(300\nu\).

\paragraph{Approximation by the carrier kernels.}
For a nonzero holomorphic rapidly decreasing form \(G\)
fixed by principal level \((\tau_0)\), where
\(\tau_0\) is purely imaginary, assume its weights
are bounded in modulus by \(B\ge2\), the opposite-sign
gap is at least one, and
\(0<\operatorname{Im}(\tau_0)_v\le L\) with \(L\ge1\).
At a point with \(|G(x)|>\sup|G|/2\), the moved
lattice has first minimum at least \((BL)^{-1/2}\).
Indeed a shorter lattice vector \(v\) is isotropic
by taking the norm of its integral Hermitian
square. Extend the rank-one unipotent along \(v\)
to the complex parameter \(z\) at each real place by
\[
U_v(z)=1-(\tau_0)_v(z-\mathrm i) v_vv_v^*J_v .
\]
Its holomorphic evaluation has period one by the
rational unipotent and the level. At \(z=\mathrm i\)
it equals the original value. Put
\(a_v=\operatorname{Im}(\tau_0)_v\|v_v\|^2\). Each
\(a_v\) is positive because the embedding of the nonzero
rational vector is nonzero and \(\operatorname{Im}(\tau_0)_v>0\).
Also \(\sum_v a_v<1/B\).
In triangular decomposition of \(U_v(z)\) the squared
diagonal ratios are given by the successive ratios of
\[
p_i(z)=1-2\operatorname{Re}\big((\tau_0)_v(z-\mathrm i)\big)
\sum_{l<i}s_l|(v_v)_l|^2 .
\]
This follows by taking the leading minors of
\(U_v(z)^*J_v U_v(z)\). The \(p_i\) are positive.
The \(L_i=\log(p_{i+1}/p_i)\) sum to zero. By isotropy the squared
norm on the positive block is \(\|v_v\|^2/2\), so the sum there is
\(\log(1+(\operatorname{Im}z-1)a_v)\).
When \(\operatorname{Im}z\ge1\), the \(L_i\) are
nonnegative on the positive block and nonpositive
on the negative block. The weight gap bounds the
weighted sum by minus the positive-block sum.
When \(0<\operatorname{Im}z<1\), reverse those signs
and use the bound \(B\) on the weights to bound the
weighted sum by
\(-2B\log(1+(\operatorname{Im}z-1)a_v)\).
These bounds give a triangular character of modulus
at most \(e^{2B a_v}/\sqrt{1+a_v\operatorname{Im}z}\).
The holomorphic evaluation is therefore bounded by
\(e^2\sup|G|\) and tends to zero at \(+\mathrm i\infty\).
It defines a bounded holomorphic function of
\(q=e^{2\pi\mathrm i z}\) vanishing at zero.
The Schwarz bound at \(q=e^{-2\pi}\) contradicts
\(|G(x)|>\sup|G|/2\).
For \(F_{\mathrm{hol}}\) take \(B=5b\), \(\tau_0=\sqrt{-d}\,g\)
and \(L=b^{23}\) to obtain \((5b^{24})^{-1/2}\).

The carrier \(\mathcal F\) is nonzero. Its source is
compact of rank \(m\), its receiver has rank \(3m>2m\),
and the real determinant vector is invariant on the
source and nonzero. If its lift were zero,
Corollary~\ref{lem:comparison-rallis-real-convolution}
for the maximal-level vacuum would force the integral of
that coefficient against the constant source form to be zero.
This integral is the squared Fock norm times the volume of
the compact real source. Formula~\eqref{eq:comparison-carrier-average}
with \(\eta=1\) and the invertible determinant support
give rapid decay. The defining kernel at modulus one
gives maximal finite level, and counting its negative
minors gives holomorphic weight \(0\) on the positive
rows and \(3m\) on the negative rows. Choose \(x_0\)
with \(|\mathcal F(x_0)|>\sup|\mathcal F|/2\).
The first minimum there is at least \((5bx_1)^{-1/2}\),
by the same argument with \(\tau_0=\sqrt{-d}\) and \(L=x_1\).

Let \(T'=W_j\oplus I_j^-\oplus I_{3m-j}\).
In \(P_i^\natural\) omit the flat determinant factors,
and let \(v_0\) be the Fock vector of the resulting
polynomial of degree \(D_0\) on \(\operatorname{Hom}(C^\pm,T')\).
It is nonzero and independent of \(i\). For real \(u\)
on \(C^\pm\) and \(y\) on \(W_j\) put
\[
C(u,y)=\langle v_0,\omega(u,\diag(y,1))v_0\rangle .
\]
It is bounded by \(C(1,1)=\|v_0\|^2\). Put
\(c_v=s_v+n''+m\), and let \(\mathbf k_0\) have
entries \(-(c_v+m)\) on the positive carrier rows and
zero on the negative rows. The Bargmann integral at \(y=1\) gives
\[
C(u,1)=C(1,1)M_{\mathbf v}(u)
\overline{M_{\mathbf k_0}(u)},
\qquad
\mathbf v+\boldsymbol\varsigma+(0,3m)=\mathbf k_0 .
\]
The positive and negative minors have multiplicities
\(s_v-h'\) and \(c_v\). The principal minors of
\(u^{-1}\) acting on these columns give the entries
\(-(s_v-h')-c_v-(m-s_v)\) and
\(\dim T'-m-c_v-(m-s_v)\) of \(\mathbf v\).
Applying Jacobi's identity on the two complementary
sign blocks in the Gaussian determinant gives the
conjugate coefficient in the display. Adding the
flat weight and \((0,3m)\) gives the asserted equality.
The coefficients needed for the moment estimate have
opposite-sign gaps at least \(300\nu\) and
\(|\mathbf k_0|\le5b\), since \(s_v\ge h'=h_2-(t+1)/2\)
and \(s_v+n''+2m\le5b\).

Set
\[
K(y)=\int \mathcal F(x_0u)M_{\boldsymbol\varsigma}(u)
C(u,y)\,du .
\]
The moment bound makes \(K\) bounded. The product
\[
\mathcal F(x_0u)M_{\boldsymbol\varsigma}(u)M_{\mathbf v}(u)
\]
is holomorphic of weight \(\mathbf k_0\). Use the diagonal circle
\(a_\theta\) with exponents \(o_i=-1-o\) on positive rows and \(o_i=o\)
on negative rows, in increasing order. For a holomorphic form \(J_0\)
with diagonal character \(\chi_{\mathbf u}\), write \(h=L_0D_0U_0\)
in the dense complex Gauss cell. Right upper triangular covariance
expresses \(\chi_{\mathbf u}(a_\theta)^{-1}J_0(za_\theta h)\) as the
evaluation on \(a_\theta L_0a_\theta^{-1}\) times
\(\chi_{\mathbf u}(D_0)=M_{\mathbf u}(h)\).
For \(\zeta=e^{2\pi i\theta}\) the lower factor contracts holomorphically
to \(1\) at \(\zeta=0\). The matrix-ball coordinate is multiplied on
the left by \(\diag(\zeta^{o_i})_{i\in N}\) and on the right by
\(\diag(\zeta^{-o_i})_{i\in P}\), so its norm stays below one on the
closed disk. Cauchy's formula and continuity give the mean
\(J_0(z)M_{\mathbf u}(h)\) for every \(h\). Haar invariance and
diagonal covariance of \(M_{\mathbf u}\) then give
\(\int J_0(zh)\overline{M_{\mathbf u}(h)}\,dh
=J_0(z)\int|M_{\mathbf u}|^2\).
At \(y=1\), with \(I_0=\int |M_{\mathbf k_0}|^2\), this gives
\[
K(1)=C(1,1)\mathcal F(x_0) I_0\ne0 .
\]

We next approximate \(C(u,y)\) by kernels of modulus
\(\mathfrak m^2\). For the moved pair \((x_0,(x_{\mathrm{pt}},1))\),
let \(L_C,L_T\) be the source and target lattices, with Euclidean
first minima \(\lambda_C,\lambda_T\). The Euclidean dual of \(L_C\)
is \(2J_C\mathfrak D_E^{-1}L_C\) by Hermitian self-duality,
where the signature matrix \(J_C\) is a Euclidean isometry.
Since \(N_1d\in\mathfrak D_E\), the dual minimum is at least
\(\lambda_C/(N_1d)\). Euclidean transference
\cite[Theorem~2.1]{BanaszczykTransference} gives
\(2f\dim C^\pm\) independent vectors of length at most
\(2f\dim C^\pm\,N_1d/\lambda_C\). A nonzero integral
homomorphism takes one of these to a nonzero point of \(L_T\).
The Hom minimum is thus at least
\(\lambda_C\lambda_T/(2f\dim C^\pm\,N_1d)\).
The fixed padding has minimum one. If
\(\lambda(W_{j,x_{\mathrm{pt}}})\ge(5b^{24})^{-1/2}\), the
nonzero displacements in the Fourier pairing have
real Euclidean length at least \(M_0=b^7 x\).
In fact multiplication by \(N_1/\overline{\pi_g}^{\,2}\)
puts a displacement in the Hom lattice, since
\(\mathfrak m^2=(\overline{\pi_g}^{\,2})\) and
\(N_1\alpha_{\rm Weil}\) is integral in the finite Weil
coordinates. The finite splitting idele is defined in
Section~\ref{sec:hermitian-spaces}, and the Weil scale is
specified in Section~\ref{sec:exchange-top}.
At infinity the multiplier has modulus \(N_1/g\).
The real coordinate factor is
\(\sqrt{2\pi\operatorname{Im}\jmath_v}\) for the
imaginary parameter of the real polarization.
The two minimum bounds, \(g\ge b^{20-o(1)}\) and
\(x_1=b^{o(1)}\) give the asserted \(M_0\) including
the rank and different factors.

Let \(N_*=2\nu\), and write \(\mathcal X_R\) for the residue
Hom matrix space dual to the data on \(C^\pm\times T'\).
For \(t\in\mathcal X_R\) put \(\Psi_t(X)=\mathbf e_R(\tr(tX))\).
Use the residue datum
\[
\frac{1}{|\mathcal X_R|}\sum_{t\in\mathcal X_R}
\overline{\mathcal K^{C^\pm,T'}_{\upsilon_1^m,b_{\rm car}}
[\Psi_t,P_0](x_0,(x_{\mathrm{pt}},1))}\,\Psi_t ,
\]
where \(P_0\) is the polynomial of \(v_0\). In rational Schrödinger
coordinates, sum the Heisenberg pairings over rational positions and
momenta. Poisson summation in the momenta restricts the position
integral to rational points, and summation over the position shifts
gives the product of the conjugated theta evaluation and the theta
evaluation. Self-dual additive measure gives coefficient one.

Weil covariance moves the common finite arguments to the displacements.
In the pairing for \(\Psi_t\), the finite vacuum requires integrality
in Weil coordinates. At the marked places \(\mathbf e_R(\tr(tX))\) contributes the character of the
position residue. The average over \(t\) therefore restricts the
position to zero modulo \(\mathfrak m^2\) in the specified split
factors. The zero displacement gives \(C(u,y)\) with coefficient one,
and the other terms are on the separated lattice.
Let \(a\) be the number of complex Fock variables, \(D\) the
polynomial degree, \(w\ne0\) a real displacement and \(G\) the
induced real isometry. In these coordinates take the self-adjoint
field operator \(Q=(a_e+a_e^*)/2\) in the direction
\(e=w/\|w\|\), where \(a_e\) is annihilation in that direction.
Then \(\rho(w)^*Q\rho(w)=Q+\|w\|\).
On vectors of degree at most \(D\), iterating the creation
and annihilation bounds gives
\(\|Q^{2N_*}v\|\le(D+2N_*)^{N_*}\|v\|\).
Weil covariance gives the same bound for \(\omega(G)v\)
with an additional factor \(\|G\|^{2N_*}\).
Split the pairing by the spectral projection onto
\(|Q|\ge\|w\|/2\). On its complement the translation puts the
second vector in the corresponding tail before translation.
The moment bound on the two tails and Cauchy--Schwarz give
\[
|\langle v,\rho(w)\omega(G)v\rangle|
\le 2\|v\|^2\|G\|^{2N_*}
\left(\frac{4(D+2N_*)}{\|w\|^2}\right)^{N_*}.
\]
Here \(a<N_*\). Disjoint balls of radius \(M_0/2\)
give at most \((1+2R/M_0)^{2a}\) points of length
at most \(R\). Integrating this counting bound against
\(R^{-2N_*}\) bounds the separated sum of
\((M_0/\|w\|)^{2N_*}\) by \(9^{N_*}N_*\).
Since \(2N_*36^{N_*}\le100^{N_*}\), there is a residue
function \(\Psi_{x_{\mathrm{pt}}}\) for which
the kernel differs from \(C(u,y)\) by at most
\[
\|v_0\|^2\delta_0\,\|u\|^{6\nu}\|y\|^{6\nu},
\qquad
\delta_0=\left(\frac{100(D_0+4\nu)}{(b^7x)^2}\right)^{2\nu}.
\]
Here the padded embedding does not increase the
operator norm.

Use this kernel in the integral defining \(K\).
The product of \(\mathcal F\) and the new kernel is a rapid form of
level \(\mathfrak m^2\). Reproduction on \(C^\pm\) expresses its
integral as a linear combination of periods against the flat kernels,
with coefficients depending on \(x_0\) and the flat data. By direct sum of
the splitting characters and oscillator data, the product of the
kernels is the kernel on \(T'\oplus I^\flat\). Its finite datum is
the product of \(\Psi_{x_{\mathrm{pt}}}\) and the flat inclusion
indicator, and the polynomial adds the ordered flat determinants.
The perfect trace pairing writes the residue datum as a linear
combination of the \(f_i\).
The class and row-list choices span the flat
compact orbit as above. Thus the resulting
\(K_{x_{\mathrm{pt}}}(y)\) is a linear combination of
\(F_i^\natural(x_{\mathrm{pt}}y)\). The moment bound on \(C^\pm\)
gives
\[
|K_{x_{\mathrm{pt}}}(y)-K(y)|\le\epsilon\|y\|^{6\nu},\qquad
\epsilon=2|\mathcal F(x_0)|\,\|v_0\|^2
I_0(5b)^{7\nu}\delta_0.
\]
Since \(D_0=O(fmb)\), we have
\(\delta_0\le b^{-24\nu}\) for large \(x\).
Consequently
\(|K(1)|>(4(5b)^{7\nu}+1)\epsilon\).

Suppose that all the integrals on the right of
\eqref{eq:comparison-adjunction} are zero. If \(F_{\mathrm{hol}}\ne0\), take
\(z\) with \(|F_{\mathrm{hol}}(z)|>\sup |F_{\mathrm{hol}}|/2\). The cusp estimate for holomorphic
forms at this level and weight gives first minimum at least
\((5b^{24})^{-1/2}\) at all \(x_{\mathrm{pt}}\) with \(|F_{\mathrm{hol}}(x_{\mathrm{pt}})|\ge |F_{\mathrm{hol}}(z)|\).
Rotate \(z\) on the right by the diagonal circle \(a_\theta\),
whose entries in the chosen order are \(e^{2\pi i\theta o_i}\).
These points have the same absolute value of \(F_{\mathrm{hol}}\) and hence
admit \(K_{za_\theta}\). By the reproducing formula and the assumed
vanishing,
\[
\int \overline{F_{\mathrm{hol}}(za_\theta h)} K_{za_\theta}(h)
M_{\mathbf w}(h)\,dh=0.
\]
Replace \(K_{za_\theta}\) by \(K_z\). By
\eqref{eq:carrier-moment-bound} the absolute error is at most
\[
4\epsilon|F_{\mathrm{hol}}(z)|(5b)^{7\nu}I_{\mathbf k}.
\]
Multiply by the
weight-\(\mathbf k\) torus character at \(a_\theta\) and average.
The holomorphic circle mean replaces the weighted
\(\overline{F_{\mathrm{hol}}(za_\theta h)}\) by
\(\overline{F_{\mathrm{hol}}(z)M_{\mathbf k}(h)}\). The function
\(K_z M_{\mathbf w}\) is holomorphic of weight \(\mathbf k\).
Integrating it against \(\overline{M_{\mathbf k}}\) gives
\(I_{\mathbf k}K_z(1)\), by the same circle mean and Haar
invariance. Thus \(|K_z(1)|\le4\epsilon (5b)^{7\nu}\), in
contradiction with the bound on \(|K(1)|\). This proves separation
from the stated approximation and reproducing inputs.

\paragraph{Orthogonality at one split place.}
Put \(V=I_{r+t}\), \(n=r+t\), and take
\(\Xi\in\im e_0\cap Z_\eta^\perp\cap\ker H_w(s_w)\) at
a split place of \eqref{eq:fit-split-test}. Since the
descent intertwines the marked projector, its value
on \(\Xi\) lies in the good space. Pairing this value
with every good form shows that the descent is zero.
Keep the finite descent datum \(f_{\eta,f}\) fixed. Let
\(K_V=U(V)_\infty\) and let \(\mathcal E_\Xi\) be the space
spanned by the right \(K_V\)-translates of the highest scalar
coordinate of \(\Xi\). For \(\Xi\ne0\) this is a copy of the
receiver type of the joint highest vector \(v_j\), by the
intertwining map from the irreducible Weyl representation
to the scalar coordinates. For \(\xi\in\mathcal E_\Xi\) put
\[
\mathcal D_\xi(f_\infty)(g_S)=
\int_{[U(V)]}\overline{\xi(g)}
\Theta_{f_\infty\otimes f_{\eta,f}}(g_S,g)\,dg .
\]
The vanishing descent is \(\mathcal D_\xi(v_j)\)
for the highest coordinate, up to the nonzero Schur and
volume factors of Lemma~\ref{lem:comparison-rallis-injective}.
Right translation and Haar invariance give
\[
\begin{aligned}
\mathcal D_\xi(\omega(h,1)f_\infty)(g_S)&=\mathcal D_\xi(f_\infty)(g_Sh),
&&h\in U(W_j)_\infty,\\
\mathcal D_\xi(\omega(1,k)f_\infty)&=\mathcal D_{R(k^{-1})\xi}(f_\infty),
&&k\in K_V .
\end{aligned}
\]
The compact torus in the second identity allows only the
weight of \(v_j\) in \(\mathcal E_\Xi\). That highest
weight line has multiplicity one, so \(\mathcal D_\xi(v_j)=0\)
for every \(\xi\).

On compact sets of \(g_S\), choose compact representatives for
\([U(V)]\). The finite translates of \(f_{\eta,f}\) have common
compact support, so the rational Schr\"odinger variables lie
in a fixed lattice. The real Weil operators are equicontinuous
on Schwartz space on these sets, by their expressions in
symplectic charts as Fourier transforms, linear substitutions
and quadratic multipliers. Summing \((1+\|z\|)^{-M}\) for \(M\)
larger than the real lattice dimension bounds the absolute
theta sum by a Schwartz seminorm. The same holds after any
fixed number of derived Weil operators, which are quadratic
in position and differentiation. This gives continuity in the
test and permits differentiation of the first translation identity.

By compact-member oscillator duality
\cite[\S3, (3.9)(a)]{HoweDuality}, \(v_j\) generates its
receiver isotypic polynomial space under \(K_V\) and the
enveloping algebra of the source. The two translation
identities give zero on this space. Compact Schur orthogonality
gives zero on the other receiver types. Finite Hermite sums
are dense in Schwartz space, so the descent vanishes for every
real Schwartz test with \(f_{\eta,f}\) and every conjugated
coordinate of \(\Xi\).

At a marked place a reflection sum with row \(l\ne0\)
is the sum of
\(\psi_w(\det(1+ul))^{-1}(1+ul)\) over the invertible
matrices of this shape. It annihilates \(\im e_0\).
In fact, after a choice of complement to \(\ker l\)
this is the projection onto the \(\psi_w\)-line
in the restriction to the unipotent radical and the
rank-one Levi factor, multiplied by the subgroup order.
By Frobenius reciprocity a nonzero projection can occur only in a
constituent of parabolic induction with \(\psi_w\) on the rank-one Levi
factor. Every such constituent has that degree-one label by Green's
induction formula \cite[Theorems~13 and~14]{Green}. The labels of
\(e_0\) exclude it since \(\psi_w=\omega_w^j\) has order dividing
\(M_\omega\). Reflection sums at the other marked places commute
with this projection.

The finite test has the indicated inclusion at the marked places
and the determinant character of \(\eta_w\) on each twist block.
The finite extension in Section~\ref{sec:comparison-rallis}
therefore gives vanishing for all data which are vacuum off this
level and its conjugate.

Apply the descent argument of Section~\ref{sec:comparison-rallis}
with \(r_0=r\), \(N=n''\), and \(a_0=a_j\).
The split test \eqref{eq:fit-split-test} gives the annihilation condition
with parameter of modulus \(q^{1+r/2-n}\). Since \(n=r+t>2r+2n''+3\),
the descents also vanish on \(W_j\oplus\mathbb H^{n''}\).

The complementary-period argument of the same section applies
with \(V_1=V''\), \(V_2=V^\circ\). For a coefficient \(Y\) with
the indicated vanishing descent to \(\mathbb H^{n''}\) it gives
\begin{equation}\label{eq:comparison-complementary-period}
\int_{[U(V^\circ)]}Y(\operatorname{diag}(h_1,h))\,dh=0
\end{equation}
for every \(h_1\).

Apply this result to the product of the theta kernel
on \(W_j\times V\) with the conjugated coefficients of
\(\Xi\), translated by \(\gamma_i\) and the compact
permutation at \(Q\). In this product the small
oscillator vector is the negative Weyl polynomial at
the fixed evaluation point of \(\theta_i^\circ\); the
large oscillator vector has finite vacuum. Multiplying
a test kernel from the hyperbolic space by this kernel
is the oscillator product for
\(W_j\oplus\mathbb H^{n''}\). Its splitting character
is \(a_j\upsilon_1^{n''}\). The translating element
is supported at the original level, so all required
descents of this product vanish by the preceding claim.
Choose the real vector of the large block with nonzero
theta value at the fixed \(h_1\). This is possible
because the finite vacuum is nonzero and the
distribution on the real model includes a rational
point of its support. A real vector concentrated near
one such point has nonzero evaluation. The oscillator
product on the two blocks therefore divides out this
nonzero factor in \eqref{eq:comparison-complementary-period}.

In the resulting period the level on the small block
is principal \(\mathfrak m^2\). In fact for \(k\equiv1\)
modulo \(\mathfrak m^2\),
\[
\gamma_i^{-1}\diag(1,k)\gamma_i\equiv1\pmod{\mathfrak m}
\]
at the selected places, since one inverse denominator
at most \(\pi^{-1}\) occurs in that conjugation. At
the twist places \(\gamma_i=1\) and the fixed twist
rows lie in the large block. The negative Weyl
covariance cancels the compact real action on this
period. Dividing it by the small-level volume is
therefore exactly the small class sum. By the Weyl
Gram pairing, evaluation of \(\theta_i^\circ\) is
pairing with the conjugated small-kernel vector.
Applying \(B_\eta\) to the table of these vectors
leaves, at each fixed large class, just the small
class sum shown to be zero. Consequently
\begin{equation}\label{eq:comparison-adjoint-table-zero}
\theta_i^\circ(B_\eta^*\Xi)=0
\qquad\text{for all }i.
\end{equation}
