---
type: lemma
title: "Determination by the unimodular coefficients"
status: draft
source:
  kind: "original"
  location: "sections/comparison-coefficients.tex, lines 36-55 (\\label{lem:exchange-fourier-determination})"
depends_on: ["text_characters_of_the_norm_one_torus", "text_determination_by_the_unimodular_coefficients", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_haar_measures_on_unitary_groups", "def_hermitian_spaces_x_j_y_j", "def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-comparison-coefficients"]
manuscript_label: "lem:exchange-fourier-determination"
---

\label{lem:exchange-fourier-determination}
Let \(S\) be a nonempty choice of halves of split pairs, and let
\(F\) be a continuous automorphic function on \(U(X)\), fixed
on the right by the integral compact groups off \(S\cup\bar S\).
Suppose that at all points \(Y\) fixing \(D\) at infinity and
on \(S\cup\bar S\), every bordered coefficient is invariant
under the following left translations. At \(w\in S\) use
\(1+u a_w\) with \(a_w u=0\) for \(D_+\), and
\(1+v a_w\) with \(a_w v=0\) for \(D_-\).
Use the conjugate inverse adjoints at \(\bar w\).
The condition is imposed for every adapted hyperbolic plane
orthogonal to \(D\).

Fix an invertible anti-Hermitian \(T\). Suppose \(F_T(Y)=0\)
when \(Y\) fixes \(D\) at infinity and on \(S\cup\bar S\),
and \(YD=D\gamma\) off these places with
\(C_\gamma\) everywhere integral and invertible over the
integer rings there. Then \(F_T(g)=0\) at every \(g\) whose
components at infinity and on \(S\cup\bar S\) are one.

## Proof

*Transcribed from the proof environment, sections/comparison-coefficients.tex lines 57-210.*

Use \(D_+=(u\ D)\) first. If a bordered coefficient at such
a \(Y\) is nonzero, its first row is zero. Indeed
\(n_{D_+}(M)\) with \(M\) supported on \(\bar S\) in the
first column acts at \(S\) by one of the allowed translations.
The center character attached to the first row must therefore
annihilate all first columns at one split place. Nondegeneracy
of the local pairing forces that rational row to vanish.

Write \(N_u\) for the radical of the stabilizer of the line
\(Eu\). In hyperbolic coordinates, a parameter \(c\) in the
complement of that plane sends \(v\) to
\(v-c-\tfrac12(c^*J_Xc)u\) up to a central term, and sends
a vector \(z\) in the complement to \(z+u c^*J_Xz\).
For \(c\) supported on \(\bar S\), the quadratic term is
zero and the action at \(S\) is an allowed translation.
For rational \(c\) these transformations are rational
and act on \((u\ D)\) by
\(\left(\begin{smallmatrix}1&c^*J_XD\\0&1\end{smallmatrix}\right)\).
Conjugation by this matrix fixes the coefficient with first
row zero, as does translation by the center of \(N_u\).
The sum of the rational parameters and the parameters supported
on the nonempty set \(\bar S\) is dense in the additive adele
space by additive strong approximation. The group law in
\(N_u\) adds the \(c\)'s with a correction in its center.
Continuity now shows that a nonzero bordered coefficient at
\(Y\) agrees with the coefficient with first row zero at
\(nY\) for every \(n\in N_u\). The same holds with \(u,v\)
interchanged.

Two consequences of compact Fourier inversion will be used.
First, suppose \(F_T\) vanishes at every point sharing the
off-\(S\cup\bar S\) finite component of \(Y\) and fixing
\(D\) at the other places. Its bordered coefficients at \(Y\)
vanish. In fact \(n_{D_+}(M)\) commutes with the center
for \(D\), and a second Fourier average of \(F_T\) along
\(D_+\) gives the bordered coefficient by Fubini. For the
integrand one may first take \(M\) rational plus a matrix
supported on \(\bar S\), a dense set. The rational translation
has no effect on \(F_T\), and the second preserves the
prescribed components and fixes \(D\). This argument does
not require \(F\) to be invariant under the ramified
translations in the hypothesis.

Second, put
\[
s_{+,d}=n_{D_-}\!
\begin{pmatrix}0&d\\0&0\end{pmatrix}.
\]
This fixes \(D\) and sends \(u\) to \(u-Dd^*\).
If all the bordered coefficients for \(D_+\) vanish at
\(s_{+,d}Y\) for every \(d\), then \(F_T(Y)=0\).
To see this, take the Fourier expansion of
\(M\mapsto F_T(n_{D_+}(M)Y)\).
Its indices have lower-right block \(T\), by the first
Fourier average. Any such index with lower-left block \(R\)
is carried to a bordered index by a rational shear, by solving
for \(d^*\) using \(T^{-1}R\).
For the rational change of frame the formula is
\(F_{T'}(qY)=F_{a^*T'a}(Y)\) when \(qD_+=D_+a\).
The formula follows by change of variables in probability
Haar measure. All Fourier coefficients vanish, so the
continuous function is zero. This reasoning also applies
to \(D_-\) and to a difference of right translates.

For a fixed \(g\) off the selected pairs, apply integral
Iwasawa to \((u\ D)\), obtaining \(q\) integral with
\(gq(u\ D)=(u\ D)\left(\begin{smallmatrix}t&*\\0&\gamma
\end{smallmatrix}\right)\) at the off-\(S\cup\bar S\)
finite places. The flag version follows by taking a
primitive basis in the lattice intersection with the flag
\(g^{-1}Eu\subset g^{-1}\operatorname{span}(u,D)\) and
moving it to the standard basis by integral Witt extension.
For the extension, a primitive isotropic frame admits an
integral dual by self-duality. Its Gram can be made zero by
adding multiples of the frame, since the trace on the
unramified integer algebra is onto. Split off these
hyperbolic pairs and identify the unimodular complements
as in Section~\ref{sec:hermitian-spaces}. The resulting
element of the parabolic is a line radical times a line
Levi. Its Levi acts on \((u\ D)\) by
\(\operatorname{diag}(t,\gamma)\) and on \((v\ D)\) by
\(\operatorname{diag}(\bar t^{-1},\gamma)\).

Prove vanishing of every bordered coefficient at points
\(Y\) sharing \(g\)'s off-\(S\cup\bar S\) finite component
and fixing \(D\) at the other places. Induct on the sum of
the finite determinant valuations of \(C_\gamma\) when
it is integral. For a nonzero bordered coefficient, right
translation by \(q\) and removal of the left radical, as
above, replace it by the zero-first-row coefficient at a
point \(Y_0\) with this Levi off \(S\cup\bar S\).
Right integral center elements based on \(D\) fix \(F\);
their conjugates multiply this coefficient by the characters
with indices \(C_\gamma\). Testing each matrix entry
against the integer ring shows \(C_\gamma\) integral.
In particular a nonintegral index always gives zero.

We give the induction step in a form that applies to either
choice of the line. If the action of a second point on the
same frame is \(\left(\begin{smallmatrix}\tau&0\\z&\gamma
\end{smallmatrix}\right)\), call the lower-right block of its
upper Iwasawa matrix \(\beta\). The matrix obtained by
multiplying the second action on the left by the inverse
of its upper Iwasawa matrix is integral. Indeed it is the
action of the inverse integral compact element on the frame,
read by the integral frame projections. Its two bottom
blocks are \(\beta^{-1}z,\beta^{-1}\gamma\).
Set \(H=\beta^{-1}\gamma\). A nonintegral \(\gamma^{-1}z\)
implies \(H\) is nonunimodular. If \(C_\beta\) is integral,
then \(C_\gamma=H^*C_\beta H\), so the determinant index for
\(C_\beta\) is strictly smaller. If it is nonintegral,
vanishing was already proved. Thus a nonzero bordered
coefficient at a second point of this shape forces
\(\gamma^{-1}z\) integral.

At \(Y_0\), choose \(d\) to be a row of \(C_\gamma^{-1}\)
at the off-\(S\cup\bar S\) places and zero elsewhere. We
claim that \(F_T(Ys_{+,d})=F_T(Y)\) at every \(Y\) sharing
the Levi component of \(Y_0\) and fixing \(D\) elsewhere.
Take the bordered coefficients for \(D_-\) of the difference
\(F(\cdot\,s_{+,d})-F\) at \(s_{-,x}Y\), where \(s_{-,x}\)
is defined by interchanging \(u,v\). Off \(S\cup\bar S\)
the frame action there has bottom blocks
\(z=-x^*\bar t^{-1},\gamma\).
The right shear is central for \(D_-\).
Conjugation of its upper-right block \(d\) by that frame
action gives the character with argument
\(d C_\gamma\gamma^{-1}z\). This is seen by pairing \(d\)
with the lower-left block \(\delta^{-1}\gamma^*Tz\)
of the transformed index.
If the bordered coefficient is nonzero, the preceding
paragraph gives \(\gamma^{-1}z\) integral. The chosen
row \(d C_\gamma\) is a standard coordinate row, so the
character is one. The bordered coefficients of the
difference therefore vanish for every \(x\) and every
first row. The second consequence of Fourier inversion
proves the claim.

The first consequence now shows that the zero-first-row
coefficient at \(Y_0s_{+,d}\) equals that at \(Y_0\).
The action on \(D_+\) at this point has lower-left
block \(-\gamma d^*\). For a nonzero coefficient the
induction step forces \(d^*\) integral. Using all rows
shows that \(C_\gamma^{-1}\) is integral. Hence
\(C_\gamma\) is unimodular. At every point sharing the
Levi component of \(Y_0\) and fixing \(D\) elsewhere,
the original frame \(D\) is acted on by this same
\(\gamma\). The assumed vanishing of \(F_T\) and the
first consequence contradict a nonzero bordered
coefficient at \(Y_0\). This closes the induction,
including determinant index zero. The second consequence
then yields the stated vanishing of \(F_T(g)\).
