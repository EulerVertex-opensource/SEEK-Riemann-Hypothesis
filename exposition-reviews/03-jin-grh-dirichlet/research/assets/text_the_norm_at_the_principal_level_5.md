---
type: proposition
title: "The norm at the principal level (part 5)"
status: draft
source:
  kind: "original"
  location: "sections/comparison-rallis.tex, lines 489-772 (running text of the manuscript)"
depends_on: ["small_integral_columns_span"]
uses_definitions: ["def_angular_character_upsilon", "def_automorphic_data", "def_definite_weights", "def_finite_ideles_a_f_and_u_j", "def_residue_characters_and_lift_characters", "def_self_dual_lattices_on_y_j", "def_split_tests"]
tags: ["grh-manuscript", "sec-comparison-rallis"]
---

The assertions established in this passage of the running text (`sections/comparison-rallis.tex, lines 489-772 (running text of the manuscript)`, under the heading “The norm at the principal level (part 5)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/comparison-rallis.tex, lines 489-772 (running text of the manuscript).*

\paragraph{Extension of a finite descent test.}
Consider a source of rank \(r_0\) and a definite receiver of rank
\(n\). At a marked split place take the indicator of the inclusion
\(e\) modulo the uniformizer. At a twist place use the residue
character \(\psi_w(\det(e^{\mathsf t}X))\) on integral matrices
with \(e^{\mathsf t}X\) invertible modulo the uniformizer. Assume
\(\psi_w\ne1\) there. Suppose the descents for these data vanish
for every real test and that the marked reflection sums annihilate
the receiving coefficient. Then the descents vanish for all finite
data vacuum away from these places and their conjugates.

Locally it suffices to work on boxes
\(X+a\operatorname{Mat}_{n,r_0}(\mathcal O_w)\) for \(a\ne0\).
Put \(D=1\) at a marked place. At a twist place let \(D\) multiply
the rows outside \(e\) by the uniformizer. Make the columns of
\(\binom{DX}{a I_{r_0}}\) primitive by a change
of basis over the local field. If their reduced span contains
\(\binom e0\), choose a further integral basis change with that
reduction. Write \(A\) for the total change, so \(DXA\) reduces to
\(e\) and \(aA\) to zero. At a twist place, the vanishing of the
rows of \(DXA\) outside \(e\) on reduction makes the corresponding
rows of \(XA\) integral. Thus \(XA\) belongs to the original support
and \(a\operatorname{Mat}_{n,r_0}(\mathcal O_w)A\) lies in the
original congruence lattice.

Expand the original datum in boxes with this lattice. For
any center \(X'\) in the support the integral matrix
\(M_{X'}=1+(X'-e)e^{\mathsf t}\) takes \(e\) to \(X'\) and
preserves the box lattice. At a marked place it reduces to the
identity. At a twist place
\(e^{\mathsf t}M_{X'}=(e^{\mathsf t}X')e^{\mathsf t}\).
The receiver covariance supplies the inverse of the residue
weight of \(X'\). Each box, multiplied by its weight in the
expansion, therefore gives the same descended function as the
box at \(e\). The original descent is their number times this
function, so each box, including the one at \(XA\), has zero
descent. The column change \(A\) is a translation of the source
argument up to a nonzero scalar, giving vanishing on the original box.

Otherwise the integral left annihilator of the primitive
columns contains a row \((l_0,l_1)\) with \(l_0e\ne0\) modulo
the uniformizer. Such a row is obtained by lifting a functional
on the reduced quotient by the primitive columns. The relation
\(l_0DX=-al_1\) shows that \(1+eu l_0D\) preserves the box,
for each integral column \(u\) for which this matrix is invertible.
At a marked place the weighted sum of these actions is the
reflection sum attached to \(l_0\), and annihilates the receiving
coefficient. At a twist place \(l_0D\) vanishes off the
designated rows modulo the uniformizer. As \(u\) varies, the
determinant on the designated block is \(1+l_0e u\), which can
take any nonzero residue. Taking a residue on which \(\psi_w\)
is nontrivial forces the box's descended value to vanish.
These operations are separate at the split places and
commute with the other level actions. Expanding locally
constant tests in boxes proves the assertion.

\paragraph{Vanishing after adding hyperbolic planes.}
Let the definite receiver \(V\) have rank \(n\) and the source \(W\)
rank \(r_0\) with splitting character \(a_0\), unramified away from
a conjugation-stable set of test places. Suppose every descent of a
conjugated receiving coefficient to \(W\), with vacuum off that set,
vanishes. Suppose the receiving form is spherical and annihilated
by \(H_w(s)\) from \eqref{eq:fit-split-test} at a split pair outside
the set, with \(|s|=q^{1+r_0/2-n}\) and \(q=Nw\).
If \(n>2r_0+2p_{\max}+3\), the descents also vanish after adding
\(p\) hyperbolic planes for \(0\le p\le p_{\max}\). The enlarged
source has rank \(d_p=r_0+2p\), splitting character \(a_0\upsilon_1^p\),
and the same finite tests. We take the receiver splitting
character to be one, since changing it only multiplies the
descent by its inverse character on the source determinant.

For \(p>0\), use an isotropic pair \(k=(1,1)\),
\(l=(C_0,-\overline{C_0})\) in the new sign plane. Its pairing
is one and its determinant is a unit. In the mixed model write
\(f[x]\) for the partial Fourier component indexed by the
coordinate \(x\) of the image of \(k\). Averaging over the
additive quotient along the new isotropic direction retains
\(f[0]\). A radical element with coordinates \(c,z\) sends
\(f[x]\) to its Heisenberg translate by \(xc^*J_0\) times the
central phase with argument \(\tfrac12\operatorname{tr}(z x^*J_V x)\),
where \(J_0\) is the sign form of the middle summand and \(J_V\)
that of the receiver.
Both actions are trivial at \(x=0\).
For a Levi element acting by \(m_0\) on \(k\) and \(g_0\) on
the middle summand, the coordinate is replaced by \(h^{-1}xm_0\).
The determinant on the polarized radical in the Hom space is
\(\det h\,\overline{m_0}^{\,n}\). The partial Fourier change of
variables contributes \(|m_0|_E^{n/2}\), and the oscillator
character contributes
\(\upsilon(\det h\,\overline{m_0}^{\,n})^{-1}\).
The extra \(\upsilon_1(\det h)\) in the source splitting
cancels the first term of this character. Since \(\upsilon\)
is trivial on norms, the scalar on the residual oscillator is
\(|m_0|_E^{n/2}\upsilon(m_0)^n\), independent of \(h\).

Use Iwasawa decomposition relative to the line \(Ek\).
At an unramified finite place the integral compact group
moves any primitive isotropic line to the standard one. To
complete a primitive isotropic vector to a plane, choose an
integral vector pairing to one with it, then subtract \(C_0\)
times its Hermitian square in the isotropic direction.
The complement is again self-dual of the required rank. At a
split place this is extension of an incident line and hyperplane
to an integral basis. At infinity the compact group can
align the positive and negative components of an isotropic
vector, which have equal length. Off the level the resulting
compact translate still lies on the vacuum line. Restriction to
\(x=0\) intertwines Heisenberg translation by the middle
summand, since its pairing with the plane is zero. The inherited
self-dual lattice acts through its vacuum character there, so
the restriction is again on the vacuum line, allowing zero.
The resulting datum has source character \(a_0\upsilon_1^{p-1}\).
The induction hypothesis now kills the average for every
source argument.

The remaining descent is bounded. Write \(H_{\min}\) for the
reciprocal of the first minimum of the moved source
lattice. When \(H_{\min}>2\) it contains a nonzero vector
\(\xi\) of length at most \(2/H_{\min}\). Its Hermitian square
is integral and has modulus less than one at every real
place, so it vanishes. Transport the new isotropic line
to \(E\xi\) by a rational isometry. With \(d\) a short
basis of the moved definite lattice and \(c=\xi\), write
\(d',c'\) for their coordinates at the two arguments of
the kernel. The isotropic Heisenberg translations in the
moved Hom space now have the form
\(\rho(d'z(c')^*J)\) for an adelic column \(z\), with
\(J\) the source sign form. Their product has no phase,
since \((c')^*Jc'=0\). Rational translation acts trivially
on the theta functional. The mean over \(z\bmod E^{\dim V}\)
is the same zero-term projection as before, by change of
basis from \(d\) to the rational receiver coordinates.

Let \(L\) be theta evaluation at the two translated arguments minus
this mean. For each test vector \(u\), the mean of
\(L(\rho(d'z(c')^*J)u)\) is zero. Hence \(L(u)\) is the mean of
\(L((1-\rho(d'z(c')^*J))u)\). Multiply compact representatives
of the additive quotient by a fixed nonzero integer \(M\), which
preserves quotient probability. Since \(d',c'\) have integral finite
coordinates, one \(M\) makes all these finite translations fix the
datum. Compact representatives of the definite receiving quotient
require finitely many rational bases and a common finite denominator.
The real translations have length \(O(H_{\min}^{-1})\). Iterating
the average \(A\) times gives a Schwartz seminorm
\(O(H_{\min}^{-A})\), since each real difference is the integral of
its derivative along the corresponding Heisenberg segment.
The squared theta evaluation is a sum of Heisenberg coefficients
over the rational phase space, by Poisson summation in the momenta.
The finite support bounds the displacements by a fixed fractional
multiple of the moved Hom lattice. To bound its first minimum,
use Euclidean transference in the source, as in the proof of
Lemma~\ref{lem:small-columns}. An integral nonzero map has
nonzero value on one of the independent vectors of length
\(O(H_{\min})\); the target minimum is bounded below on the compact
receiver quotient. Thus the displacement minimum is
\(\gg (1+H_{\min})^{-1}\). Summing the Schwartz bounds for the
Heisenberg coefficients gives polynomial growth in \(1+H_{\min}\),
uniformly for bounded test seminorms. The same bound holds for
the mean, since the translated tests have bounded seminorms.
Choose \(A\) above that growth exponent. This bounds the
descent, including at bounded \(H_{\min}\), uniformly over the
compact receiver quotient for each fixed datum.

It remains to use \(H_w(s_w)\). Write
\(\mathsf F_d(\xi,v)=q_v^{d/2}\xi_{\rm bc}(\varpi_v)
\upsilon(\varpi_v)^{-d}\) for the uniformizer scalar of
rank \(d\) and character \(\xi\).
Conjugating the receiving coordinate changes \(s\) to
\(X=\overline{s}\). Pairing in the theta
integral then moves \(H_w(X)\) to \(H_{\bar w}(X)\),
since the invariant bilinear pairing sends each lattice
coset to its inverse coset. At \(\bar w\), the test vector
is vacuum. Put
\(A_p=\mathsf F_{d_p}(a_0\upsilon_1^p,\bar w)\),
\(A_T=\mathsf F_n(1,\bar w)\).
Use the split matrix coordinate \(Y\in\operatorname{Mat}_{n,d_p}\)
at \(\bar w\). For a \(j\)-dimensional residue subspace \(U\),
take an integral representative \(B_U\) with reduced kernel
\(U\) and elementary divisors \(\varpi\) in exactly \(j\)
positions. They represent \(K\backslash D_j\), where
\(K\) is the integral compact subgroup and \(D_j\) the
double coset of these elementary divisors. In fact
\(B' B_U^{-1}\) and its inverse are integral when the reduced
kernels coincide. The target representatives are the transposes
in \(D_j/K\) at \(\bar w\). The source representatives at \(w\)
are the inverses \(B_U^{-1}\) when read at \(\bar w\).
The two vacuum tests are therefore the
indicators of integrality of \(B_U^{-\mathsf t}Y\) and
\(YB_U^{-1}\), respectively. Either condition implies that \(Y\)
is integral. The target condition says that the reduced columns
lie in \(U^\perp\). The source condition says that the reduced
rows annihilate \(U\). These equivalences follow
from the elementary divisors \(1,\varpi\). The square root
of the inverse Jacobian on the matrix space is
\(q^{d_p j/2}\) for the target and \(q^{nj/2}\) for the
source. The splitting characters on the determinants
give the remaining factors in \(A_p^j\) and \(A_T^j\),
respectively.

If \(Y\) has rank \(a\) on reduction, the target and source counts
in degree \(j\) are \(\genfrac{[}{]}{0pt}{}{n-a}{j}_q\) and
\(\genfrac{[}{]}{0pt}{}{d_p-a}{j}_q\), respectively. Weighting by
\(q^{j(j-1)/2}(-A_pX)^j\) and
\(q^{j(j-1)/2}(-A_T X')^j\) gives the products
of lengths \(n-a\) and \(d_p-a\) by the Gaussian binomial
formula. These are pointwise identities on the vacuum
test and pass through the compact receiver integral.
With \(X'=q^{n-d_p}A_p X/A_T\), the source product
is the part of the target product with \(n-d_p\le l<n-a\). Thus the
additional scalar in the transfer is
\(\prod_{l<n-d_p}(1-q^l A_pX)\).

For the test here \(|X|=q^{1+r_0/2-n}\).
Since \(|A_p|=q^{d_p/2}\) and \(|A_T|=q^{n/2}\), at
\(p>0\) each additional scalar factor
is nonzero, since \(|q^l A_pX|\le q^{-p}\), and
\(q^{d_p+1}|X'|\le1\) since
\(n>2r_0+2p_{\max}+3\). The bounded spherical descent is
therefore killed by a rank-\(d_p\) Hecke polynomial
at a parameter of that size. Its constant coefficient
is the identity. The sum of the moduli of all the
nonconstant terms in its coset expansion is bounded by
\[
\prod_{l<d_p}(1+q^l|X'|)-1
\le \exp(1/(q(q-1)))-1<1 .
\]
The supremum norm of the descent is at most this factor times
itself. It vanishes, completing the induction at the given split place.

\paragraph{Periods on a complementary summand.}
Let \(V=V_1\oplus V_2\) be a standard orthogonal coordinate
decomposition of a definite receiver, with \(\dim V_1=N\).
Write \(G=U(V)\), \(G_2=U(V_2)\), and let \(e\) be the inclusion
of \(V_1\). Suppose \(Y\) is a continuous automorphic function
on \(G\), fixed by the integral compact group away from the
test places and their conjugates. If its descents to the
split hyperbolic space of \(N\) planes, with source splitting
character \(\upsilon_1^N\), vanish for data vacuum off that set,
then
\[
\int_{[G_2]}Y(\operatorname{diag}(h_1,h))\,dh=0
\qquad(h_1\in U(V_1)(\mathbb A)).
\]

Take the Fourier coefficient on the center of the Siegel unipotent
with probability measure and the character of the Gram matrix of
\(e\). In the mixed model it retains the rational frames of that
Gram. Witt extension gives one orbit with stabilizer \(G_2\).
For \(t=\operatorname{diag}(h_1,1)\), evaluation at the Siegel Levi
with first block \(h_1\) gives the frame variable \(g^{-1}te\) on
\(G_2(\mathbb A)\backslash G(\mathbb A)\), equal to \(e\) at \(g=t\).
Weight the frame by the square of the vacuum modulus and any additive
character of its entries at infinity and at the test places, retaining
the vacuum off the level.

The unfolded integrals are zero. They converge absolutely since \(Y\)
is bounded on the compact definite quotient and the theta sum of the
nonnegative vacuum weight converges locally uniformly there. The
weighted period therefore pushes forward to a finite complex measure
on the product of the additive matrix spaces at infinity and at the
test places. Its Fourier transform vanishes identically. A smooth
compactly supported test at infinity times a locally constant compactly
supported finite test has integrable Fourier transform. Fubini and
Fourier inversion give zero against each such test, so the measure
vanishes.

Off the level the vacuum restricts to integral frames of unit
Gram matrix. These frames form one integral compact orbit.
At split places, extend the unimodular columns and the dual
rows to inverse bases. At nonsplit places, extend the
orthonormal columns in the unimodular Hermitian lattice,
using the surjectivity of norm and trace in the unramified
extension. Thus, on the support of the vacuum, the period
depends only on the projected frame. This period is continuous
in the local frame coordinates, since nearby frames have
continuous completions and the complementary quotient is
compact. The vacuum weight is positive on a neighborhood of
the coordinate frame in the orbit. If the period there were
nonzero, division by that value would give strictly positive
real part on a smaller neighborhood. Testing the pushforward
measure by a nonnegative function supported there would give
a nonzero integral. This proves the required vanishing.
