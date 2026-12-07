---
type: lemma
title: "Classwise matching of the comparison forms"
status: draft
source:
  kind: "original"
  location: "sections/comparison-forms.tex, lines 490-499 (\\label{lem:comparison-classwise-match})"
depends_on: ["text_residue_measures_in_the_comparison_of_theta_kernels", "text_the_integral_comparison_forms"]
uses_definitions: ["def_angular_character_upsilon", "def_automorphic_data", "def_class_sum_products_and_integral_lattice", "def_residue_characters_and_lift_characters", "def_tame_exponent_m_omega"]
tags: ["grh-manuscript", "sec-comparison-forms"]
manuscript_label: "lem:comparison-classwise-match"
---

There are scalars \(\kappa_\eta\) and \(C_j\)\label{lem:comparison-classwise-match}
such that
\begin{equation}\label{eq:comparison-classwise-match}
F_i^\natural(g')=\kappa_\eta K_{\eta,i}(g'),
\qquad |\kappa_\eta|^2\Gamma_j(\eta)=C_j .
\end{equation}
The same scalar is used for every \(i,g'\), and \(C_j\)
is independent of \(\eta\).

## Proof

*Transcribed from the proof environment, sections/comparison-forms.tex lines 501-673.*

Put \(\alpha=b_\eta''\upsilon_1^m=\chi_\eta^{\rm glob} b_{\rm car}\).
Its exact tame support \(S_g\cup Q\) is nonempty.
At \(S_g\), the characters \(\omega_w^j\) have order
\(M_\omega/\gcd(M_\omega,j)>1\), and at \(Q\) the tame character
is that of \(\eta\). Both \(\mu^\flat\) and \(\upsilon_1\) are
unramified at finite places.
For the first exchange the small space is \(C^\pm\)
of rank \(3m\), the large signed space is \(C\oplus U'\)
of rank \(3m+n''\), and the definite receiver has rank
\(n''=3m+2d_0\), with \(d_0=(k+7m)/2\).
Both signed spaces have \(m\) negative coordinates.
The \(v\)-weight of \(\alpha\) is \(m-s_v\), and the
large rank is at least \(2m+2\). Use the \(s_v\) stacked
determinants of \(i\) and \(b_\eta''\) as the second
splitting character in the exchange. It gives a scalar
\(c_0(\eta)\) whose squared modulus is a fixed constant
divided by
\[
\Pi_{S_g\cup Q}\bigl(\alpha^{-1}\upsilon_1^{\,3m+d_0},d_0\bigr)
\]
as in \eqref{eq:exchange-normalized-values}.
The character in this product is
\(\alpha^{-1}\upsilon_1^{3m+d_0}=(\nu_{j,0}\eta)^{-1}\),
with \(\nu_{j,0}\) the first character of the table in
Section~\ref{sec:rank-one-height}.

The two exchanges for \(\mathcal F\) have the same exact tame support.
At equal definite rank \(m\), use the exchange with small
rank zero, \(d=m/2\), character \((\chi_\eta^{\rm glob})^{-1}\) and
empty determinant data. It gives a scalar \(c_-(\eta)\)
turning the corresponding maximal-level sum of the
determinant kernel into \(1\), after division by the mass
of the rank-zero group. Its squared modulus has denominator
\(\Pi_{S_g\cup Q}(\chi_\eta^{\rm glob}\upsilon_1^{m/2},m/2)\).
Changing the sign of its source and conjugating gives the
negative-block factor in \(\mathcal F\).
In the exchange for the other factor use small signed
space \(I_m^-\), large signed space \(I_m\oplus C^\pm\),
and definite receiver \(C\) of rank \(3m=m+2m\).
The splitting character on the large space is
\(\chi_\eta^{\rm glob}\upsilon_1^m\), of weight \(m\), with zero
stacked determinants. The matched negative determinant
has exponent \(4m-2m=2m\). The squared modulus of
the scalar \(c_+(\eta)\) has denominator
\(\Pi_{S_g\cup Q}((\chi_\eta^{\rm glob})^{-1}\upsilon_1^m,m)\).
Sum the first factor at maximal level in rank \(m\)
and multiply the two matched factors by the product
formula for the Weil kernel. This gives
\begin{equation}\label{eq:comparison-carrier-average}
c_{\rm car}(\eta)\sum_{[c']}
\frac{\Xi_\eta(c')}{|\operatorname{Aut}(c')|}
\mathcal K^{C^\pm,C}_{\upsilon_1^m,\chi_\eta^{\rm glob}}
[\chi_\eta\circ\det,1](x,c')
=\mathcal F(x).
\end{equation}
Here the modulus on the left is \(\mathfrak M_\eta\).
If \(\xi_C\) is the fixed phase for negating the
rank-\(m\) source and \(v_-\) is the finite integral
idele used in that change, then
\[
c_{\rm car}(\eta)=
c_+(\eta)\overline{c_-(\eta)}\,\xi_C/
\chi_\eta(v_-)^m .
\]
In the two column blocks the determinant datum is in
the rank-\(3m\) block and the other finite datum is the
vacuum. Integration in the rank-\(m\) block uses the
same class weights on both sides. Thus no volume of
an \(\eta\)-level enters \(|c_{\rm car}(\eta)|\).

For the classwise comparison, let \(A'\) range over
\(\mathrm{GL}_{3m}(R)\). In the first exchange use the
residue functions
\begin{align*}
\Phi_i(M',M'')&=
\chi_\eta(\det M'')
\sum_{A'} f_i(\overline{(M'')^{-1}M'}A'),\\
\Psi_i(N_C,N_U)&=
\chi_\eta(\det N_C)\sum_{A'} f_i(\overline{N_U}A').
\end{align*}
These functions are zero when the respective determinant
is a nonunit. For the complementary rows and columns of
an invertible matrix \(D\) and its inverse, the square
blocks satisfy \(\det M''\det D=\det N_C\) in the fixed
block ordering. Their orthogonality gives
\((M'')^{-1}M'=-N_U N_C^{-1}\). Reindex \(A'\) by the
reduction of \(-N_C^{-1}\) to obtain the partner
identity with character \(\chi_\eta^{-1}\). Each unit
square block gives the required full-rank support.

On the integral side the product of the \(C\)-kernel
with the \(U'\)-kernel is the kernel on \(C\oplus U'\).
For each \(A'\), lift it to the marked compact of the
carrier group and translate \(x\) by that lift. More explicitly,
with \(\Psi_{i,0}(N)=\chi_\eta(\det N_C)f_i(\overline{N_U})\),
\[
\Psi_i(N)=\sum_{A'}\chi_\eta(\det\widetilde A')^{-1}
\Psi_{i,0}(N\widetilde A').
\]
The determinant factor from the change of variables cancels
the coefficient of each translate. Each integral after
the sum over \(c'\)
in \eqref{eq:comparison-carrier-average} is therefore
the same. The averaging gives \(|\mathrm{GL}_{3m}(R)|\).
The full-rank support of the determinant datum gives
rapid decay on the carrier group, so the integral and
finite class sums can be interchanged.

On the class-sum side write \(D\) for the second square
residue block of size \(n''\). Let \(K_0\) be the standard
compact of \(V''\), \(K_i=J_{\eta,i}\), and \(\mathcal H\)
the image of \(K_i\) in the residue group at
\(\mathfrak M_\eta\). The full and restricted data are
\[
\begin{gathered}
F(M')=\sum_{A'} f_i(\overline{M'}A'),\\
\Phi_{K_0}(M',D)=\chi_\eta(\det D)F(D^{-1}M'),\qquad
\Phi_{K_i}=\mathbf1_{\{D\in\mathcal H\}}\Phi_{K_0}.
\end{gathered}
\]
The full datum is zero for noninvertible \(D\). For
\(A\in\mathcal H\) the relation \(s_i\bar A=s_i\) gives
\(F(AM')=F(M')\), so the restricted datum uses \(F(M')\)
on its support. Reduction at the selected split places is
surjective and \(K_i\) is the inverse image of \(\mathcal H\).
The finite action of a lift with residue \(A\) satisfies
\[
\chi_\eta(\det A)\Phi_{K_i}(A^{-1}M',A^{-1}D)
=\mathbf1_{\{D\in A\mathcal H\}}\Phi_{K_0}(M',D).
\]
The real compact action fixes the paired scalar integrand
by the weight identity for \(\alpha\). Thus the associated
integrands satisfy \(f_{K_0}(h)=\sum_{kK_i} f_{K_i}(hk)\),
where the sum is over \(K_0/K_i\).
On the same rational quotient, right invariance and
\eqref{eq:exchange-class-level} now give
\[
\Sigma_{K_i}f_{K_i}
=\frac{\int f_{K_i}}{\vol K_i}
=\frac{\int f_{K_0}}{\vol K_0}
=\Sigma_{K_0}f_{K_0}.
\]
The stabilizer of a \(K_0\)-class acts on \(K_0/K_i\), giving
the refined \(K_i\)-classes with weights equal to the reciprocals
of their own stabilizer orders. The factor \([K_0:K_i]\) in the
full integral cancels the same ratio of compact volumes.

The columns of \(D\) off \(J\) are those of the
identity, and the columns in \(J\) give
\eqref{eq:comparison-column-datum}. Expanding the
positive determinant product in its first \(p_j\) columns
gives the coefficients \(Q_{i,\lambda}\).
The negative padding has polynomial \(1\).
The remaining datum is \(\Psi_i^+\), whose \(C\)-column
average is \(F\) and whose other columns are the
prescribed inclusions. Multiplication of the kernels on
these three blocks and summation over \(c'\) give
\(K_{\eta,i}\). The positive padded and flat rows of
the integral give the factors \(\det(E'X_+)\) of
\(P_i^\natural\), while the negative exponent there is
\(s_v+\dim(C\oplus U')-2m=s_v+n''+m\).

It follows that the scalar in
\eqref{eq:comparison-classwise-match} is
\(\kappa_\eta=c_0(\eta)c_{\rm car}(\eta)/
|\mathrm{GL}_{3m}(R)|\).
The three Hecke products are precisely those defining
\(\Gamma_j(\eta)\), including the sign \(-1\) for the
pair with \(d=m/2\). The two initial class sums use
maximal level and the group order in the denominator
of \(\kappa_\eta\) is independent of \(Q\).
