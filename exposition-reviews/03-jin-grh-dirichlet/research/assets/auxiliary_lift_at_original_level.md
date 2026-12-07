---
type: lemma
title: "The auxiliary lift at its original level"
status: draft
source:
  kind: "original"
  location: "sections/comparison-rallis.tex, lines 201-218 (\\label{lem:comparison-rallis-injective})"
depends_on: ["text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_the_norm_at_the_principal_level", "text_the_two_projections_in_the_period_identity", "text_weights_and_measures"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_angular_character_upsilon", "def_auxiliary_pairs_and_cuts", "def_class_sum_products_and_integral_lattice", "def_element_varpi", "def_finite_ideles_a_f_and_u_j", "def_haar_measures_on_unitary_groups", "def_hermitian_spaces_x_j_y_j", "def_residue_characters_and_lift_characters", "def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-comparison-rallis"]
manuscript_label: "lem:comparison-rallis-injective"
---

\label{lem:comparison-rallis-injective}
The auxiliary theta lift is injective on the full principal
space of rapidly decreasing forms of the indicated real type.
In particular each \(u_{\eta,j}\) is injective on \(\mathcal W_j\).
On the same principal space the class-sum norm pairing
is the sum of the vacuum coefficients
\(\langle\phi_0,\omega_{1,b_\eta}(g,1)\phi_0\rangle\)
against the source translation pairing, with common scalar
\[
A_j\delta_\eta |R|^{-nr},
\qquad A_j=\vol[U(V)]\,d_{\kappa_j} J_j ,
\]
where \(d_{\kappa_j}\) is the dimension of the receiver Weyl
representation. The cosets in the sum are the cosets of the
subgroup integral off \(S\cup\bar S\), and the representatives
are supported off \(S\cup\bar S\).

## Proof

*Transcribed from the proof environment, sections/comparison-rallis.tex lines 220-432.*

The adjoint of the class-sum descent is the theta lift
with the highest polynomial just used. This follows by
integrating first over the compact real receiver group and then
over a finite orbit of its level. For the unit highest vector the factors of
Section~\ref{sec:hermitian-spaces} are \(d_{\kappa_j}^{-1}\)
in the compact integral and \(\vol(K_\eta)=[K_{0,V}:K_\eta]^{-1}\)
in the finite integral. They give the conversion between the
scalar Petersson form and the Weyl class-sum form.

Write \(f=v_j\otimes F_\eta\). For a Schwartz function \(f'\)
on the same pair put \(\Theta_{f'} y'\) for its theta lift
before the Weyl conversion. The doubled source is
\(W_j\oplus W_j^{-}\), with the two opposite hermitian forms.
The Siegel--Weil formula for this split doubled group applies
in the convergent range \(n>2r\)
\cite[Theorem~2.1(1)]{LiuArithmeticTheta}.
Equivalently \cite[\S\S51--52]{WeilSiegel} applies in the
unitary case, with the receiver globally anisotropic and with
a full-rank isotropic frame at a marked split place. In split
coordinates the full-rank frames are pairs \(A\colon E_w^r\to E_w^n\)
injective and \(B\colon E_w^n\to E_w^r\) surjective, with Gram
matrix \(BA\). For Gram zero take \(A\) in the first \(r\)
coordinates and \(B\) on the next \(r\). At any fixed Gram
matrix the intersection \(\im A\cap\ker B=A\ker(BA)\)
determines how to match \(\im A\) and \(\ker B\) for two
pairs. Extend their matching to a complement by taking
lifts of a common basis of the cokernel of \(BA\).
This gives a change of basis in \(\mathrm{GL}_n(E_w)\) taking
one pair to the other. In returning from the probability
mean to the quotient integral one multiplies by \(\vol[U(V)]\).

To pass to the opposite summand, choose the finite unit
\(c_f\) with \(c_f\bar c_f=-1\) used to frame \(W_j^{-}\).
Its finite frame is \(c_f\) times that of \(W_j\).
Conjugate the oscillator coefficients of \(f'\) and change their
argument by \((1,c_f^{-1})\). Rational Heisenberg invariance determines
the theta functional up to scalar. In a rational Schr\"odinger
polarization its translates are periodizations of
\(\psi(\langle \xi,t\rangle)f'(x+t)\) over rational \(t\).
Character orthogonality in \(\xi\) gives the mean square
\(\sum_t |f'(x+t)|^2\). Integration in \(x\) over the additive quotient
gives the squared oscillator norm in the self-dual measure. Since
conjugation and the frame change preserve the normalized measure and
norm, a unit phase makes the transported functional the complex
conjugate of the original. The opposite splitting characters are
\(a_j^{-1}\upsilon_1^r,b_\eta^{-1}\upsilon_1^n\), where
\(a_j=\upsilon_1^{r-a}\). In the doubling the two source
actions are absorbed into the two test vectors. The two
receiver characters multiply to \(\upsilon_1^r\), the split
doubling character. Thus the theta kernel of the transported \(f'\)
is the complex conjugate of that of \(f'\) before the
change of frame. Form the doubled tensor with this
transported vector. A nongraph rational Lagrangian meets
the first summand in a nonzero vector \(c\). Its zero term is
invariant under the Heisenberg translations in that direction.
At a marked split place, choose the translations on the
conjugate half. Their effect on the first test in the matrix
realization is the additive character of the pairing with
\(Dc\). The translated test is still supported on injective
matrices at that place. On the compact support, \(Dc\)
therefore stays outside a neighborhood of zero. Averaging
over a sufficiently large compact additive group in the dual
matrix coordinates kills the test under that zero term.
The surviving Lagrangians are exactly the graphs
\(\{(\delta u,-u)\}\) of rational source isometries. For the
diagonal graph the zero term is integration of
\(f\overline{f'}\) in the self-dual measure. In the graph
polarization the dual coordinate to \((u,-u)\) is
\((J_W^{-1}u,J_W^{-1}u)/2\) in a rational frame. Its pairing
with the graph coordinate is the original one. Consequently
Fourier inversion in the graph calculation introduces no
determinant factor. The coordinate \(c_f^{-1}\) cancels the
opposite finite frame in this calculation. Translation by
\(\delta\) gives the
coefficient \(\langle f',\omega_{1,b_\eta}(\delta^{-1},1)f\rangle\).

For the absolute doubling integral, the receiver is compact
modulo rational points. On reduced representatives the norm
of a translate of either test grows at most polynomially in
the height of the source point, by the Gaussian lattice bound
and the oscillator operator bound of
Section~\ref{sec:seesaw-projections}. Rapid decrease makes
the product integrable over the two source points, uniformly
over the receiver quotient. For the absolute unfolding, the
Siegel sum of the absolute
values of a fixed Schwartz section is bounded by a positive
scalar Siegel series at \(s_0=(n-r)/2\).
Finitely many right translates of a Schwartz section nonzero at the
identity have a sum of absolute values bounded below on the compact
factor of Iwasawa decomposition. These translates are Schwartz
sections at \(s_0\), so the sum of their absolute Siegel series
bounds the scalar series at the identity.
Under right translation by the two source variables the scalar
bound grows by at most a fixed power of their heights.
Indeed the Siegel height is the norm of the exterior product
of the standard isotropic frame, and an invertible right
translation changes that norm by factors between its exterior
operator norm and the reciprocal norm of its inverse.
The two rapidly decreasing source forms make this majorant
integrable on reduced representatives. Thus Fubini applies
both to the doubled integral and to the unfolding over the
graphs. Changing variables from the second source point to
its ratio with the first unfolds the rational graph sum and gives
\begin{equation}\label{eq:rallis-comparison-doubling}
\langle\Theta_{f'}y',\Theta_f y\rangle_{\mathrm{Pet}}
=\vol[U(V)]\int_{U(W_j)(\A)}
\langle f',\omega_{1,b_\eta}(g,1)f\rangle
\langle y',R(g)y\rangle_{\mathrm{Pet}}\,dg .
\end{equation}
Here \(R(g)y(x)=y(xg)\), and the two pairings are linear in
their second entries.

We describe the mixed test for using
\eqref{eq:rallis-comparison-doubling} as a nonvanishing
argument. At a conjugation-stable finite set of places
where \(f\) is vacuum,
put \(X=(1,\omega,0)^{\mathsf t}\) in blocks of sizes
\(r,r,n-2r\), with each of the first two blocks scalar
times \(1_r\) and \(\omega\bar\omega=-1\).
Such a unit \(\omega\) exists at split places by taking
components \(1,-1\), and at nonsplit places by surjectivity
of the unramified unit norm. Then \(X^*X=0\). In that
finite set choose \(z\) with \(\bar z=-z\) and
\(|z|_w>1\), and take \(b=1+zXX^*\) in the receiver.
It is unitary, with inverse \(1-zXX^*\).
Let \(Y_0\) be the frame with first block \(1_r\) and the
rest zero. Write \(F=E^+\). In the finite frames let \(L\) be the self-dual
Hom lattice and \(H_{\rm Hom}\) its Hermitian pairing.
The alternating pairing is
\(\operatorname{Tr}_{E/F}(j_E\alpha\bar\alpha H_{\rm Hom})\).
For the trace-one integer \(C_0\) of
Section~\ref{sec:hermitian-spaces} put
\[
C(X,Y)=\operatorname{Tr}_{E/F}
(j_E\alpha\bar\alpha C_0 H_{\rm Hom}(X,Y)).
\]
Rephase the Weyl operators by setting
\[
\widetilde\rho(X)=\psi_F(-C(X,X)/2)\rho(X).
\]
Since the alternating pairing is \(C(X,Y)-C(Y,X)\), the new
cocycle is \(\psi_F(C(X,Y))\). Trace duality makes it trivial
on \(L\times L\), and the lattice vacuum is fixed by this action
of \(L\), including at dyadic places. The pairing \(C\) is
invariant under the isometries. For unit vacuum \(\phi_0\),
its \(\widetilde\rho\)-coefficient is \(1_L\), by commuting with
\(L\) and using self-duality. Averaging over \(bL\) with
probability Haar projects onto the line of \(\omega(1,b)\phi_0\)
and gives the positive relative mass of \(bL\cap L\) as the
squared overlap. Since \(\widetilde\rho(Y_0)\phi_0=\phi_0\),
scale \(\widetilde\rho(Y_0)\omega(1,b)\phi_0\) to have the
original pairing with \(\phi_0\).

This modified matrix coefficient agrees with the original
one at integral source points, since they act on the vacuum
line. For a nonintegral source matrix choose an entry
\(g_{ia}\) of maximal norm \(>1\), using the inverse on the
source if required by the right action on the matrices.
In the common stabilizing lattice for the two unshifted
vectors use the translate of the single-entry matrix in
position \((a,i)\) by the source action and by \(b\),
multiplied by \(d\sigma\), where
\[
|\sigma|_w^{-1}=\max(|z|_w,|g_{ia}|_w),\qquad d\in\OO_w.
\]
It belongs to both lattices. After applying \(b^{-1}\)
this follows from \(|\sigma g_{ib}|_w\le1\) for each column
\(b\). After applying the inverse source action it follows
from \(|\sigma|_w\le1\) and \(|\sigma z|_w\le1\). In the
Heisenberg commutator with \(Y_0\) the identity term of the
shear is integral. The remaining pairing is \(d\sigma z
g_{ia}\) up to an integral unit, since the pivot block of
\(X\) is the identity. Its coefficient of \(d\) has norm
\(\min(|z|_w,|g_{ia}|_w)>1\). For some integral \(d\) the
self-dual additive character is therefore nontrivial.
Both unshifted vectors are fixed by the same
\(\widetilde\rho\)-action on the common lattice.
Conjugating by \(\widetilde\rho(Y_0)\) multiplies the coefficient
by the nontrivial character, so it vanishes.
This argument at one place of any conjugate pair suffices,
and at the other places the tests remain unchanged. Hence
the mixed coefficient cuts off the original coefficient
exactly on source points integral at the chosen finite set.

If \(\Theta_f y=0\), insert these mixed tests and \(y'=y\)
into \eqref{eq:rallis-comparison-doubling}. As the finite
set exhausts the places off \(S\cup\bar S\), dominated
convergence leaves the integral on points integral at all
those places. The sharp residue coefficient computed above
then gives \(c_\eta\) times the real integral. For a source
vector of the indicated type Schur orthogonality gives
\[
\langle y',R(x)y\rangle_{\mathrm{Pet}}
=\frac{\overline{e_j(x)}}{e_j(1)}
\langle y',y\rangle_{\mathrm{Pet}}
\]
at the real points. With \(y'=y\) the resulting product is
\(c_\eta J_j\|y\|_{\mathrm{Pet}}^2\), so \(y=0\).
The Weyl conversion gives
the same injectivity for the class-sum adjoint \(u_{\eta,j}\).

For the pairing with \(f'=f\), partition the absolutely
convergent integral into cosets of the subgroup integral
off \(S\cup\bar S\). The vacuum there contributes its
matrix coefficient at the coset representative. Translating
the source pairing by that representative commutes with the
real projection. The integral over the remaining factors is
therefore \(c_\eta J_j\) times the translated Petersson
pairing. Multiplication by \(\vol[U(V)]\) and by the
receiver conversion \(d_{\kappa_j}[K_{0,V}:K_\eta]\)
gives the scalar in the statement.
