---
type: proposition
title: "The finite sum in an unfolded period"
status: draft
source:
  kind: "original"
  location: "sections/seesaw.tex, lines 409-697 (running text of the manuscript)"
depends_on: ["text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_pairing_two_consecutive_arrows", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["def_element_varpi", "def_finite_ideles_a_f_and_u_j", "def_finite_level_lift_data", "def_hermitian_spaces_x_j_y_j", "def_principal_level_k_g", "def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-seesaw"]
---

The assertions established in this passage of the running text (`sections/seesaw.tex, lines 409-697 (running text of the manuscript)`, under the heading “The finite sum in an unfolded period”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/seesaw.tex, lines 409-697 (running text of the manuscript).*

\subsection{The finite sum in an unfolded period}

For a graded \(Y_j\), let \(B_j\) be the product of its definite
group with the upper unitriangular group of its graded
string. Let \(S_j=B_j(\A_f)\) and \(J_j=K_j(\vartheta)\).
Suppose \(A_j\) is compact open containing \(J_j\), and a
compact set \(D_j'\) meets each \(S_j\)-orbit of finite points
which can contribute. Choose one \(xJ_j\) from this set
per orbit and take the union \(T_j\) of their \(H_j\)-orbits,
where \(H_j=S_j\cap A_j\). This set is finite by compactness.
The group \(S_j\) is unimodular: the determinant of the
unitary Levi on the Lie algebra of the unipotent radical is
a rational character over \(E^+\), hence is trivial.
Give \(H_j\) volume one. For \(Q_x=S_j\cap xJ_jx^{-1}\), the
elements taking \(xJ_j\) into \(T_j\) are \(H_jQ_x\), of volume
\[
\mu(xJ_j)=[Q_x:Q_x\cap A_j].
\]
Starting at any other point of its \(S_j\)-orbit right
translates this set and preserves its volume. Thus
\(\mathbf 1_{T_j}/\mu\) has average one on a contributing orbit. For the product of a generic coefficient
and an automorphic test function, first disintegrate the
integral over \(B_j(E^+)\backslash U(Y_j)(\A)\) through
\(B_j(\A)\backslash U(Y_j)(\A)\). A nonnegative cutoff
\(\beta\) on the latter map with average one on each left
\(B_j(\A)\)-orbit gives the infinite weight
\(\int_{S_j}\beta(g_\infty,s)\,ds\) after insertion of the
finite cutoff. Suppose the inner \(B_j\)-period is
\[
\vol(J_j)^{-1}a_j(g_\infty)b_j(g_fJ_j).
\]
Fubini then gives the finite sum \(\sum_{x\in T_j}b_j(x)/\mu(x)\)
times the integral of the real factor against the above
cutoff. This constant is fixed once \(a_j\) and \(A_j\)
are fixed, before choosing \(J_j,T_j\) or \(b_j\).
The volume of each \(J_j\)-coset
cancels the reciprocal volume in the period. One can
first apply this argument to absolute values. If a
finite factor is nonzero, absolute integrability of
the period gives integrability of the separated real
factor against its cutoff. If all those factors are
zero the period is zero as well.

For these cuts take \(A_0=K(g)\) and, at later stages, let \(A_j\)
be the stabilizer of the reference lattice \(\Lambda_j\). We show
that the initial and intermediate coefficients have finite support
modulo the indicated Bessel groups. The initial Poincar\'e sum is
supported on orbits meeting \(K(g)\), by the finite support in its
periodization. At an intermediate stage put \(s=m-1-j\), let
\(V_j^{\rm str}\) be the string, and write its original basis as
\(e_{s,i}\), \(0\le i<s\). The Bessel group contains the unitary
matrices whose difference from the identity strictly raises grades.
Together with the definite group acting trivially on the string,
these matrices give \(B_j\).

Put \(c_{\rm st}=-(j_E g\varpi)^{-1}\in E^+\). For \(s\ge1\) the map
\(T\colon Y_j\to Y_{j+1}\) kills \(X_j\) and the last string
vector. On the surviving string vectors it lowers the grade by
one and sends each string position to the same position of the
shorter string. Its coefficients in the original basis are
\(1,-Nc_{\rm st},c_{\rm st}\) in the positive, zero and negative
source grades for odd \(s\), and \(c_{\rm st},1\) in the positive
and negative source grades for even \(s\).

Consider a nonzero finite zero term for this arrow. In the
self-dual Hom vacuum lattice \(\mathcal H\), the inclusion datum
is a sum of translates of the vacuum by elements of
\(\bar b_0^{-1}\mathcal H\). Here the ideal of \(b_0\) is that of
\(\overline{\alpha/a_f}\) times \(\mathfrak q\): the latter factor
adds one at each chosen twist place. This is the finite additive
expansion of the inclusion indicator. Its terms are fixed by
\(b_0\mathcal H\), by the Heisenberg commutator and vacuum
invariance. If \(a\) is the Hom isometry of the two finite points,
the moved test is fixed by \(M=b_0a\mathcal H\), whose dual is
\(\bar b_0^{-1}a\mathcal H\).
Let \(I\) be the Hom space of strictly positive degree. At the
zero coordinate, Heisenberg translation by \(u\in I\) acts by the
trivial modulation. Its quadratic phase is trivial as well:
\(u^*u\) strictly raises grades and has trace zero. Commuting
\(u\in I\cap M\) past the frequency \(\alpha^{-1}T\) shows that
this frequency annihilates \(I\cap M\). Testing all integral
multiples of \(u\) makes the pairing integral. The intersection
\(I\cap M\) is saturated in \(M\), so its integral functional
extends by a lattice complement. Perfect duality on \(M\) gives
a representative in \(\bar b_0^{-1}a\mathcal H\) agreeing on \(I\).
At a split pair this duality pairs the two conjugate factors.
Since opposite grades pair, in rational coordinates the result is
a map \(W'\) between the two moved lattices such that
\(W'-(\bar b_0/\alpha)T\) has degree at least zero.

To grade the two lattices within their Bessel orbits, take a local
basis \(B\) of a moved self-dual lattice adapted to the decreasing
grade filtration, extending bases at the successive saturated
intersections. Its degree-zero part \(D_0\) is
invertible and \(BD_0^{-1}-1\) strictly raises grades. Write
\(G=B^*JB\) and \(G_0=D_0^*JD_0\), where \(J\) is the rational
Gram matrix for the relevant space. With the grades on one axis
reversed, \(G\) is block triangular with diagonal blocks the
opposite-grade pairings of \(G_0\). The integrality of \(G,G^{-1}\)
therefore makes \(G_0\) integral and unimodular. The matrix
\(E_0=G_0^{-1}G-1\) is integral, \(G_0\)-self-adjoint and strictly
grade-raising. Choose a local integral \(\lambda\) of trace one.
At a split pair one can use \((1,0)\). At an unramified place
surjectivity of the residue trace gives an integral element
whose trace is a unit, so it can be divided by that trace.
This also applies in residue characteristic two. For \(C=1-\lambda E_0\) one has
\[
G_0^{-1}C^*GC
=(1-\bar\lambda E_0)(1+E_0)(1-\lambda E_0)
=1+(\lambda\bar\lambda-1)E_0^2+\lambda\bar\lambda E_0^3.
\]
The correction is integral and invertible, and at least doubles
the smallest degree of the error. Repeating gives an integral
unitriangular \(H\) with \(H^*GH=G_0\).
Thus \(BHD_0^{-1}\) is a unitary map from the graded lattice to
the moved one and belongs to the Bessel group. These choices are
the identity where the original lattice is already the standard
graded lattice, hence at almost all places.

Let \(r,r'\) carry the moved lattices to graded lattices \(L_j,L_{j+1}\).
Their degree-zero actions fix the string
and preserve the definite part. As \(T\) kills the definite
part, the degree-\(-1\) component of \(r'W'r^{-1}\) is
\[
\sum_d P'_{d-1}r'W'r^{-1}P_d=(\bar b_0/\alpha)T ,
\]
where \(P_d,P_d'\) are grade projections. This is an integral map
between the graded lattices, because every projection in the sum
preserves the relevant lattice. Put
\(L_j^-=L_j\cap V_j^{\rm str}\) and
\(L_j^+=\operatorname{pr}_{V_j^{\rm str}}L_j\), and use the same
notation for the reference lattice. With \(\#\) denoting Hermitian
duality on the string, \((L_j^+)^\#=L_j^-\) by self-duality of
\(L_j\), and \((L_j^-)^\#=L_j^+\) by biduality. Set
\(\varpi_{\mathfrak q}=b_0/\overline{\alpha/a_f}\).
Its ideal is \(\mathfrak q\), and the degree-\(-1\) comparison
gives
\[
(\overline{\varpi_{\mathfrak q}}/a_f)T L_j^+
\ \subseteq\ L_{j+1}^- .
\]

To compute the reference shift, use the string basis
\[
e_{s,i}^{\flat}=
\begin{cases}
c_{\rm st}^{\,i-\lfloor s/2\rfloor}e_{s,i},&2i<s,\\
-N c_{\rm st}^{\,i-\lfloor(s-1)/2\rfloor}e_{s,i},&2i\ge s .
\end{cases}
\]
The given coefficients of \(T\) send \(e_{s,i}^{\flat}\) to
\(e_{s-1,i}^{\flat}\) for \(i<s-1\). In particular, when an odd
string has length at least three, the coefficient \(-Nc_{\rm st}\)
takes its middle vector to the first vector of the second
half of the even string in this basis.
For \(s=2u\) and \(s=2u+1\), the definition in
Section~\ref{sec:hermitian-spaces} gives
\(u_j=(a_f/\bar a_f)^{u+1}\), since \(m-j=s+1\).
At even length the original multipliers are \(u_j/a_f\) and
\(u_j\bar a_f\). At odd length they are \(u_j\). The glued column
contributes \(u_jz/N\) to the middle projection, while its
nonzero definite component keeps it out of the intersection.
Also \(j_E\varpi\) generates the relative different and
\(\beta_g\bar\beta_g\) has ideal \((g)\), so \(c_{\rm st}\) and
\(a_f\bar a_f\) generate the same local ideals. Substitution
gives the coordinate ideals in the displayed basis
\[
\begin{aligned}
(\Lambda_j^-)_i&=a_f^{s-i}\bar a_f^{-1-i}
N^{-\mathbf1_{2i\ge s}}\widehat{\OO}_E,\\
(\Lambda_j^+)_i&=a_f^{s-i}\bar a_f^{-1-i}
N^{-\mathbf1_{2i+1\ge s}}\widehat{\OO}_E .
\end{aligned}
\]
For \(i<s-1\) the test \(2i+1\ge s\) is the test \(2i\ge s-1\)
on the shorter string, and the other factor changes by \(a_f\).
Hence \(T\Lambda_j^+=a_f\Lambda_{j+1}^-\), including the
zero string when \(s=1\).

Induct on the intermediate stage, using the representative
with lattice \(\Lambda_0\) for the first source. A nonzero next
coefficient has a point of the preceding integration where
both the incoming coefficient and the finite slice are nonzero.
For the source use the inductive upper inclusion
\(\varpi_{\mathfrak q}^{\,j} L_j^-\subseteq\Lambda_j^-\).
Its dual is
\(\overline{\varpi_{\mathfrak q}}^{\,j}\Lambda_j^+
\subseteq L_j^+\).
Apply the degree-\(-1\) comparison and the reference shift,
and dualize on the target, to obtain
\[
\overline{\varpi_{\mathfrak q}}^{\,j+1}\Lambda_{j+1}^-
\subseteq L_{j+1}^-,
\qquad
\varpi_{\mathfrak q}^{\,j+1} L_{j+1}^+
\subseteq\Lambda_{j+1}^+ .
\]
The target can be any graded representative of its orbit. These
are the required lower and upper inclusions for the string
intersection wherever \(\Lambda_{j+1}^+=\Lambda_{j+1}^-\).

At a place above \(N\) on an odd string,
\(\varpi_{\mathfrak q}\) is a unit and
\(\Lambda_{j+1}^+/\Lambda_{j+1}^-\) is one residue line.
A failure of the upper inclusion for the intersection forces
\(L_{j+1}^-=L_{j+1}^+=\Lambda_{j+1}^+\) there. The two moved
lattices on the conjugate halves are dual, so intersection and
projection also agree on the other half. This equality splits the
moved lattice into its definite and string parts at the pair.
At this even stage let \(Z\) act by the norm-one scalar \(z_w\)
of \(R_N\) on the definite part and by one on the string.
For the graded finite point \(x_*\) the element
\(x_*^{-1}Zx_*\) belongs to \(J_{j+1}\): it preserves the
lattice at this pair, and is one at every marked or twist place.
Consequently the last finite test of the paired evaluation
in Section~\ref{sec:paired-arrow-evaluation}, after transport
to \(x_*\), is fixed by \(Z\). This operation fixes the string
frequency and the removed line and preserves the measures of
the positive-degree spaces. The zero-term covariance thus
gives invariance under the corresponding scalar on the last
definite group. The earlier definite arrows intertwine the same
scalar on their two groups, since simultaneous scalar
translation acts trivially on Hom and the determinant
characters are unramified at \(N\). The resulting functional
\(F\) on source columns satisfies \(F\rho(z_w)=F\).
It vanishes on \(C_N=R_N C\) because the scalar translations
commute. The calculation holds for definite Levi translates,
which commute with \(Z\). The unipotent action multiplies the
coefficient by its character. The entire orbit
therefore gives zero, excluding the extra residue line.
We have proved for each intermediate contributing orbit that
\[
\overline{\varpi_{\mathfrak q}}^{\,j}\Lambda_j^-
\ \subseteq\ L_j^-\ \subseteq\
\varpi_{\mathfrak q}^{-j}\Lambda_j^- .
\]

These inclusions give finitely many string intersections, with
the reference intersection off the twist pairs. To pass to
orbits, two graded self-dual lattices with the same string
intersection can be identified by a local isometry fixing
the string pointwise. Indeed, the common intersection is
primitive in each full lattice. At an unramified place, reduce
the frames and split off a nondegenerate complement to their
radicals. In its orthogonal complement, choose dual vectors
for the radical and make the dual span isotropic by a
trace-one correction to its Gram matrix. Match the resulting
hyperbolic pairs, then extend to their complements, whose
nondegenerate Hermitian forms over the residue field are
determined by rank. At a split pair, the frames specify a subspace and a
space of covectors in one factor. The pairing on these frames
agrees. Extend on the kernel of evaluation by the covectors,
then choose corresponding lifts of a complementary quotient
basis. This gives an invertible map on one factor and its dual
on the other. In either case lift the residue isometry using
bases completed from the prescribed columns, so the columns
agree exactly. At order \(a\), write the Gram error as
\(\pi_w^a E\) for a uniformizer \(\pi_w\) of the fixed field.
Its block on the prescribed columns is zero. In these bases
solve \(U+U^*=-E\bmod\pi_w\) with the prescribed columns of
\(U\) zero, taking the opposite rectangular block from \(E\)
and the complementary diagonal block using a trace-one element.
Multiplying \(U\) by the inverse of the current Gram matrix
gives the first-order change of basis fixing the columns.
Iteration converges to an integral isometry. In rational
coordinates this isometry fixes the entire string and hence
acts on the definite part. The local comparisons can be
chosen integral at almost all places.

We can therefore take \(D_j'\) to be a finite union of
\(A_j\)-cosets, with their anchors supported only at the twist
pairs. At stage zero take \(A_0\). On the final definite
group, the Bessel group is the whole group and the identity
suffices as an anchor. For \(x\) in such a cut, \(x\) is
integral away from the twist pairs (in \(A_0\) at stage zero).
At a twist pair \(J_j\) is contained in the first principal
congruence subgroup. A sufficiently deep principal subgroup
is conjugated by \(x\) into \(A_j\). Its quotient in the first
principal subgroup has residue characteristic power order, by
the successive additive matrix quotients. Conjugate the
stabilizer in \(\mu(xJ_j)\) back by \(x^{-1}\) and reduce it in
the product of these finite quotients. The kernel is contained
in the intersection with \(A_j\) in the original coordinates,
so \(1/\mu\) has denominator supported on the primes dividing
\(q=\operatorname N\mathfrak q\). When \(\mathfrak q=1\),
\(D_j'=A_j\), \(\mu=1\), and the number of classes in the cut is
at most \(C_{\rm cut}=g^{fn_m^2}\) by marked reduction in
rank at most \(n_m\).
