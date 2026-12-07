---
type: proposition
title: "Discriminants of pairs of links"
status: draft
source:
  kind: "original"
  location: "sections/sieve.tex, lines 433-709 (running text of the manuscript)"
depends_on: ["text_archimedean_trace_matching", "text_local_comparisons", "text_the_conjugacy_average_at_the_level_primes", "text_the_finite_and_real_factors_in_the_energy"]
uses_definitions: ["def_automorphic_data", "def_finite_ideles_a_f_and_u_j", "def_hermitian_spaces_x_j_y_j", "def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-sieve"]
---

The assertions established in this passage of the running text (`sections/sieve.tex, lines 433-709 (running text of the manuscript)`, under the heading “Discriminants of pairs of links”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:link-discriminant`.

## Proof

*Transcribed verbatim: sections/sieve.tex, lines 433-709 (running text of the manuscript).*

\subsection{Discriminants of pairs of links}
\label{sec:link-discriminant}

Write \(F=(f_0,\ldots,f_\varrho)\).
Suppose the two characters on the intersection of the
unipotent groups of \(F\) and \(\gamma F\) agree. If a
common vector of their \(a\)-th flags has coefficients
\(c,c'\) at position \(a\), the lists have such a vector
with coefficients \(c,c'\) at every later position as well.
For \(a<\varrho\), take an Eichler transvection with that
isotropic vector \(u\) and a vector \(v\) perpendicular to
both \(a\)-th flags. On either frame the only nontrivial
term of this transvection on a simple root is the
\((a,a+1)\)-entry. On the first frame it is
\(c\langle v,f_{a+1}\rangle\), and on the second it is
\(c'\langle v,\gamma f_{a+1}\rangle\).
Indeed, on a frame vector \(w\) perpendicular to \(u\), its
increment is \(u\langle v,w\rangle\).
Varying the additive parameter and using the
nondegeneracy of the additive character gives
\[
c f_{a+1}-c'\gamma f_{a+1}
\in \operatorname{span}(F_{\le a},\gamma F_{\le a}).
\]
This gives the next common vector. At the final position
the norm identity gives \(c\bar c=c'\bar c'\), since only
the negative vector has nonzero norm in the frame.

Take the least \(j\le\varrho+1\) for which the flags have
common vectors with a fixed ratio of norm one at every
position \(\ge j\). A common vector with its second
coefficient list supported in positions \(<j\) must be
zero. To see this, first eliminate the higher positions
of its first list by descending induction: a highest
nonzero coefficient on just one side is excluded by the
norm identity of the preceding argument. If a nonzero
coefficient remains, the highest position is the same
on both sides, and the common vector gives common
vectors at all subsequent positions. This contradicts
the minimality of \(j\).

For \(Z=F^*J\gamma F\), if \(Zy=D e_\varrho\)
and \(v=\gamma Fy\), then \(v\) is orthogonal to the
isotropic frame. Its \(z\)-coordinate is \(-D/N\), and
its \(X_0\)-component \(v_0\) satisfies
\[
N\|v_0\|^2=|D|^2-N^2|y_\varrho|^2
\]
at each real place. The last column of the adjugate of
\(Z\) gives \(D=\det Z\), \(y_\varrho=D_\varrho\).
This proves nonnegativity of \(\Delta_\gamma\) at
each place. When \(\Delta_\gamma=0\) and \(\det Z\ne0\),
it gives a nonzero common vector, since \(v_0=0\).
If \(\det Z=0\), use a nonzero \(y\in\ker Z\) in the
same identity, with \(D=0\). Then \(v\) belongs to the
isotropic frame and is again a nonzero common vector.
In both cases \(j\le\varrho\).
The leading \(j\)-minor is nonzero. Otherwise there is
a nonzero \(y\) supported on positions \(<j\) such that
\(Zy\) is zero on the first \(j\) rows. The common
vectors in positions \(\ge j\) are orthogonal to
\(\gamma Fy\), whose coefficient at \(\gamma z\)
is zero. Their triangular coefficient lists force
all the other rows of \(Zy\) to vanish. The norm
identity makes \(\gamma Fy\) a common vector with its
second list supported in the first \(j\) positions,
contrary to the preceding conclusion. At nonzero
\(\Delta_\gamma\), take \(j=\varrho+1\), with nonzero
leading minor by the same nonnegativity identity.

Use the full self-dual class lattice \(\Lambda_c\) and its positive
part \(L_c=\Lambda_c\cap X_0\). Put \(F=(F_X,z)\), with
\(F_X\) the isotropic frame, and \(Z=F^*J\gamma F\).
Write \(D_j\) for the leading minor at level \(j\),
\(j_0=\min(j,\varrho)\), and
\begin{align*}
d_\gamma&=\frac{|N_{E/\Q}D_j|}{N^{2f(j-\varrho)_+}},
&
B_\gamma&=\max\left(\prod_v |v(\Delta_\gamma)|,\ N^f d_\gamma\right),\\
\Delta_\gamma&=D_{\varrho+1}\bar D_{\varrho+1}-N^2D_\varrho\bar D_\varrho .
\end{align*}
Let \(R_\gamma\) denote the span of the columns of
\((\gamma F)^*JF_X\) in finite integral coordinates, and
\(i_\gamma\) the index of its first \(j_0\) generators in
\(R_\gamma\). Thus \(F_\gamma=B_\gamma/(i_\gamma i_{\gamma^{-1}})\)
is the gauge of Appendix~\ref{app:local}, with the classes
reversed for \(i_{\gamma^{-1}}\).

Let \(\mathcal L_\gamma\) be the image of
\(\Lambda_c\cap(X+\gamma X)^\perp\) in the link.
The kernel is \(X\cap\gamma X\), since a lift whose two
middle coordinates vanish lies in both isotropic spaces.
On the two middle spaces take the positive form
\(Q=\tfrac12\diag(1_k,N,1_k,N)\). Denote the square root
of the determinant index of a lattice with form \(Q\)
by \(\delta_Q\), using the ratio of finite covolumes for
a nonintegral Gram matrix. We first show
\begin{equation}\label{eq:link-disc}
\delta_Q(\mathcal L_\gamma)\,i_\gamma i_{\gamma^{-1}}s_\gamma
\le d_\gamma .
\end{equation}
Put \(d'=\varrho-j_0\). Use as columns \(U\) the original
isotropic frame followed by the first \(j_0\) transported
isotropic columns. The shared flag gives a basis of
\(X\cap\gamma X\) whose last \(d'\) isotropic coordinates
are the identity, by eliminating earlier shared columns.
The nonzero leading block at \(j\le\varrho\) ensures that
these are all the common isotropic directions. At the full
level, invertibility of \(Z\) gives \(X\cap\gamma X=0\).
Thus \(U\) spans \(X+\gamma X\). Let \(p\) be the list of
the last \(d'\) dual isotropic columns followed by \(z,\gamma z\).

Choose lifts of a rational link basis, with the last
\(d'\) isotropic coordinates zero, by subtracting kernel
vectors. The finite basis of the orthogonal lattice
in this rational frame is block triangular with diagonal
blocks \(a\) on the kernel and \(e\) on the link.
Write \(I\) for the index of \(U\) in its saturation.
Pairing the integral span of the two frames with \(F\)
maps it onto the reversed row module, and maps \(U\) onto
the first \(j_0\) generators. Hence \(s_\gamma i_{\gamma^{-1}}\)
divides \(I\). Pairing the integral kernel lattice with
\(\gamma F\) gives zero. Since its last \(d'\) coordinates
range over \(a\widehat{\OO}_E^{d'}\), and its earlier
coordinates are integral in the class basis, the index
\(i_\gamma\) of the leading generators divides the index
\([a]\) of these last coordinates.

Add \(N1_{d'+2}\) to the \(p\)-block of
\(\operatorname{Gram}(U,p)\). In the order with the original
isotropic columns and \(z\) first, the leading diagonal block
is zero. The determinant up to sign is \(\det B\,\overline{\det B}\),
where \(B\) is \(Z\) with the omitted isotropic columns
replaced by the corresponding unit columns. If \(j\le\varrho\),
take the common last frame vector with leading coefficients
\(1,c\) on the transported and original frames, with
\(c\bar c=1\). By subtracting common isotropic vectors
its transported coordinates in the omitted positions can
be made zero. Using this combination as the last column
replaces the last column of \(B\) by \(-Nc\) times the
last unit column, giving \(\det B=-NcD_j\).
At \(j=\varrho+1\), \(B=Z\).
The determinant index of the bordered matrix is therefore
\((N^{2f}d_\gamma)^2\).

For the same determinant use a finite basis \(U_0\) of the
saturation of \(U\) and a basis \(m_0\) of its orthogonal lattice.
Unimodularity gives columns \(a_0\) with \(U_0^*Ja_0=1\),
so \(C_0'=(a_0,m_0)\) is an integral basis.
Put \(A_0'=(C_0')^*JC_0'\) and \(p_0=(C_0')^{-1}p\).
The block matrix
\[
\begin{pmatrix}
(A_0')^{-1}&p_0\\ p_0^*&p_0^*A_0'p_0+N1
\end{pmatrix}
\]
has determinant \(N^{d'+2}/\det A_0'\), and the upper-left
block of its inverse is \(A_0'+N^{-1}A_0'p_0p_0^*A_0'\).
The complementary-minor identity gives the bordered
determinant for \(U_0,p\) as \(N^{d'+2}/\det A_0'\)
times the determinant of \(m_0^*(J+N^{-1}Jpp^*J)m_0\).
On the rational kernel and the chosen lifts the new
form is \(N^{-1}1_{d'}\oplus Q\): the duals evaluate
the last \(d'\) kernel coordinates, and the pairings with
\(z,\gamma z\) reverse the two negative squares in the
mean of the original middle forms. Its determinant
index on \(m_0\) is \(N^{-2fd'}[a]^2\delta_Q(\mathcal L_\gamma)^2\).
Returning from \(U_0\) to \(U\) introduces \(I^2\), while
\(\det A_0'\) is a unit. Equating the indices gives
\[
(N^{2f}d_\gamma)^2
=N^{4f}I^2[a]^2\delta_Q(\mathcal L_\gamma)^2 ,
\]
which proves \eqref{eq:link-disc}.

For a second term \(\gamma'\) let \(H\) be the intersection of
the two links, and \(H_0\subset H\) the subspace on which both
negative coordinates vanish. The first projection
identifies \(H_0\) isometrically with \(T^\circ\) for \(Q\),
since the two positive squares agree on a link.
Use \(Q\)-orthogonal complements \(A_1\) of \(H_0\) in
\(H\), and \(B_1\) of \(H\) in the first link. Bases
adapted to the lattice filtration give discriminants
\(\delta_0,\delta_A,\delta_B\) with product
\(\delta_Q(\mathcal L_\gamma)\), the last two on the projected
lattices. An integral lift of an element of
\(\mathcal L_\gamma\cap H_0\) has the form \(F_X\beta+x\),
with \(x\in L_c\cap T^\circ\) and \(\beta\) integral in
the isotropic coordinates. Since it is orthogonal to
\(\gamma X\) and has zero second negative coordinate,
\((\gamma F)^*Jx\in R_\gamma\). This gives
\(\delta_0\ge D_T o_\gamma\).

The link contains two vectors
\(\epsilon_1=(u,-1;0,a)\), \(\epsilon_2=(0,\bar a;u',-1)\),
where \(\Delta_\gamma=D_j\bar D_j(1-a\bar a)\).
For the degenerate flag use the common last vector, with
\(u=0\) and \(a\bar a=1\); for the full level use the lift
\(\gamma F(NZ^{-1}e_\varrho)\), taking \(a=ND_\varrho/D_j\).
Interchanging the two projections gives the second vector.
Isotropy for the difference of the two forms gives
\(\epsilon_i^*Qw=-N z_i(w)\), with \(z_i(w)\) the two
negative coordinates. In particular the Gram matrix of
\(\epsilon_1,\epsilon_2\) has diagonal \(N\) and off-diagonal
entries \(-N\bar a,-Na\). The rank of the negative-coordinate
map is one at \(j\le\varrho\) and two at \(j=\varrho+1\).
Its restriction to \(H\) has kernel \(H_0\).
With \(i\) denoting the codimension of \(H\) in the link of \(\gamma\),
this proves \(k-\dim T^\circ\le i+(j-\varrho)_+\).

On the projected lattice of \(A_1\), the pairings
with \(\epsilon_1,\epsilon_2\) are \(-N\) times the negative
coordinates of integral lifts. They are integral, being
the pairings with \(z,\gamma z\) before projection.
If \(A_1\) has rank zero then \(\delta_A=1\); in rank one,
a nonzero pairing and Cauchy--Schwarz give
\(\delta_A\ge N^{-f}\). In rank two, the discriminant
of the two comparison vectors is
\(\prod_v|v(\Delta_\gamma)|/d_\gamma\).
Determinant Cauchy--Schwarz yields
\(\delta_A\ge d_\gamma/\prod_v|v(\Delta_\gamma)|\).
For \(i=0,\ j=\varrho+1\), finite character agreement gives an
additional factor \(X_0\), the product of the marked norms.

At a marked residue factor \(w\), denote the reduction
of the finite position by \(k_w\). The two covectors
from integral lifts annihilate the isotropic columns
of both frames. If their \(2\times2\) determinant on
\(z,k_wz\) is invertible, every common relation
\(Fx=k_wFy\) has zero last coordinate on both sides.
Descend in the frame index \(a\), supposing all \(x_b=0\)
for \(b>a\) in every relation. Let \(m\) be any row
annihilating the original columns through \(a\) and
the transported isotropic columns. Lift the rows and
coefficients to the integral adeles with residues supported
at \(w\). The Eichler transformations associated to
\((rFx,m)\) and \((rFy,mk_w)\) reduce to
\(1+rFx\,m\) and \(1+rFy\,mk_w\), for any scalar \(r\)
at \(w\). In the Eichler formula the terms with
conjugate frame coefficients vanish at \(w\) and give
the inverse adjoint at its conjugate factor. The prefix
annihilations put both transformations in the unipotent.
They intertwine \(k_w\) because \(Fx=k_wFy\).
The simple-root sums of the two transformations
are the evaluations at the vectors with their frame
coefficients shifted one step towards the last coordinate.
The perfect additive pairing on the residue field and finite
character agreement for all \(r\) give \(m(Fx^+-k_wFy^+)=0\).
The shifted difference lies in the sum of the two annihilated prefix
spans. Subtracting the prefix terms gives a new relation whose coordinate \(a+1\)
on the left is \(x_a\). It too must vanish by induction.
There can therefore be no common nonzero frame vector.
This contradicts the marking. The argument at a
conjugate factor uses the inverse adjoint and proves
the determinant divisibility at each marked factor.
Their product gives the gain \(X_0\), as claimed.

In all cases, therefore, \(\delta_A\ge X'd_\gamma/B_\gamma\),
where \(X'=X_0\) at the full level with \(i=0\), and is one
otherwise. By \eqref{eq:link-disc} this gives
\(P_\gamma X'\delta_B\le F_\gamma\).
The indefinite difference of the two middle forms
pairs the complementary spaces \(B_1,B_1'\)
nondegenerately, by maximal isotropy of each link.
On integral lifts \(t,t'\) this pairing is
\(t^*J(1-\gamma(\gamma')^{-1})t'\), divisible by \(g\)
as the two terms have equal reduction. Projection away
from \(H\) leaves the pairing unchanged. Its operator norm
relative to \(Q\) is at most two. The determinant of the
pairing divided by \(g\) is integral and nonzero, so
\[
1\le (2/g)^{2if}\delta_B\delta'_B .
\]
Multiplying the two bounds proves \eqref{eq:pair-input}.
It also proves \(F_\gamma F_{\gamma'}\ge D_T^2\), since
the two frame indices and \(X'\) are at least one and \(g\ge2\).
