---
type: proposition
title: "The integral finite data"
status: draft
source:
  kind: "original"
  location: "sections/seesaw.tex, lines 805-1062 (running text of the manuscript)"
depends_on: ["text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_pairing_two_consecutive_arrows", "text_the_lifts_at_finite_level", "text_the_period_of_the_standard_theta_functions", "text_weights_and_measures"]
uses_definitions: ["def_class_sum_products_and_integral_lattice", "def_finite_ideles_a_f_and_u_j", "def_finite_level_lift_data", "def_hermitian_spaces_x_j_y_j", "def_level_primes_g0_g1_and_pi_g", "def_principal_level_k_g", "def_self_dual_lattices_on_y_j", "def_split_prime_pi_n", "def_twist_and_composite_lift"]
tags: ["grh-manuscript", "sec-seesaw"]
---

The assertions established in this passage of the running text (`sections/seesaw.tex, lines 805-1062 (running text of the manuscript)`, under the heading “The integral finite data”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

The change \(xJ_j\mapsto\tilde a xJ_j\) permutes \(T_j\)
and preserves \(\mu\), since \(Q_{\tilde a x}=\tilde a
Q_x\tilde a^{-1}\) and \(\tilde a\) normalizes \(A_j\).
At a shared definite variable the two adjacent factors
transform by the source and target Weil actions, with the
dual action on the adjoint factor. Indeed the block extension
fixes the string frequency, and the changes of variables
in the zero terms preserve the removed line and give the
determinant factors of Section~\ref{sec:paired-arrow-evaluation}.
Applying this permutation at all shared variables, with
the terminal action one, thus fixes the sum of evaluated
tensors. The same argument at stage zero permutes the
original source classes. In the composed integral the
coset volume at each \(K_j^X\) cancels the reciprocal level
volume, and the stabilizers are trivial by the marked-level
condition of Section~\ref{sec:hermitian-spaces}.
Consequently the values are sums of compositions
of the Schur matrices of jets, without new
denominators from the classes. The coefficient
operations, the simultaneous \(N\)-translation
sum, and the branching map refer to the same
Weyl lattices for every twist.
For each \(\vartheta\), fix the finitely supported coefficient
function \(\Psi\) above, using the same \(c_{\rm ss}\ne0\) for
every allowed twist. Each arrow's bound holds for every supported
tuple and for both class representatives at that arrow, so the
product of the bounds can be taken before summing.
Writing \(B_{\vartheta,\Psi}\) for the map given by these
class sums and the final restriction, we obtain, for every
column \(\phi\in C_N\),
\begin{equation}\label{eq:seesaw-definite}
\Theta_\vartheta\mathsf P(c_{\rm ss}\phi)
=B_{\vartheta,\Psi}\phi,\qquad \phi\in C_N ,
\end{equation}
where \(\mathsf P\) denotes the original Poincar\'e map.
Indeed each step gives equality in the pairing with the
conjugate target test, by the transpose relation and the
finite orbit sum. At the final step the definite class-sum
pairing is nondegenerate, so equality of its pairings is
equality of the two lifts in the stated finite coordinates.

## Proof

*Transcribed verbatim: sections/seesaw.tex, lines 805-1062 (running text of the manuscript).*

\subsection{The integral finite data}

To evaluate the finite zero term on the original lattices,
change the frame at \(N\). Put \(P=\{w:w\mid\pi_N\}\) and \(j_P=1_P\).
Let \(\epsilon\in\widehat{\OO}_E^\times\) have
\(\epsilon\bar\epsilon=-1\), possible by the norm
surjectivity on local units. In the two last definite
directions \(e,e'\) put
\[
A_N=(\pi_N-1)j_P+(\bar\pi_N^{-1}-1)\bar j_P,\qquad
\rho_N=e+\bar\epsilon\,\bar j_P e',\qquad
\gamma_N=1+A_N\rho_N\rho_N^* .
\]
This is unitary because \(\rho_N^*\rho_N=1\) and
\((1+A_N)(1+\bar A_N)=1\). In the two local factors
its blocks are
\[
\begin{pmatrix}\pi_N&(\pi_N-1)\epsilon\\0&1\end{pmatrix},
\qquad
\begin{pmatrix}\bar\pi_N^{-1}&0\\
(\bar\pi_N^{-1}-1)\bar\epsilon&1\end{pmatrix}.
\]
For column \(x=\gamma_N e_a\), set
\(b_a=A_N\pi_N^{-1}(\epsilon j_P\mathbf1_{a=e'}
+\bar j_P\mathbf1_{a=e})\).
Then \(x\) is integral outside the two displayed
directions, \(\bar\pi_N x\) is integral, and the two
remainders \(b_a-x_e/\pi_N\) and
\(\bar\epsilon b_a-x_{e'}/\pi_N\) are integral.
These are the integrality conditions in the
two mixed coordinates \(e',u_jz\) of the old frame.
Indeed the coefficient on \(e'\) is
\(\bar\pi_N x_e\) and the coefficient on \(u_jz\)
is \(x_z/u_j-x_e/\pi_N\).

Let \(\delta\) be the quotient of the chosen
idele of \(\bar\pi_g\) by its conjugate, so it equals
one over \(N\). The scaling on the first flipped
factor in this pair is \(s_0=\bar\epsilon\bar\alpha/\alpha\).
Embed the above columns into the degree-zero
space with that scale on the first factor and add
\(s_0u_jb_a(z+z'')\). Since
\(u_{j+2}=u_j/(a_f/\bar a_f)\), the second scaled
middle coefficient is \(\bar\epsilon\delta b_a
=\bar\epsilon b_a\).
Thus the lifting matrix for the smaller lattice's
translations is integral in both old lattices.
In the final pair the new coordinate \(z/\pi_N\)
has the diagonal factor \(\delta\) in its finite frame.
The corresponding remainder is
\(-(x_e+\epsilon x_{e'})/\pi_N\), integral by
the same two congruences. This lifting matrix
annihilates the stacked frequency under adjunction,
since the frequency is zero on the definite
middle block.

In a mixed realization the finite zero term of a
translated vacuum is zero unless its frequency
in the integrated variables lies in the dual of
the integral subgroup used for that average.
The integral lifting matrix just constructed makes
the zero term of the original vacuum fixed by
translations in the transported smaller self-dual
lattice. The corresponding invariant line is
one-dimensional. Thus this term is a fixed scalar
times its vacuum. The translation formula in the
mixed realization gives the same scalar times a
root of unity times the vacuum translated by the
adjoint of the lifting matrix, with a zero factor
when the dual-lattice condition fails. To see the
integral shift, subtract an integral vector from
the original translation to put it in the sum of
the surviving coordinates and the isotropic
integration variable. The adjoint then reads the
surviving coordinates because it kills the
isotropic variable. Changing the subtracted vector
changes the residue by an integral vector and the
phase by a root of unity. This also explains why
the stacked frequency gives no additional shift
on the definite coordinates.

Away from \(N\) the frame \(\gamma_N\) is one and
the \(b_a\) vanish. The adjoint preserves integrality
after the factors \(\bar\pi_g,\pi_g\) on the two
sides of the flipped space. At the new final
coordinate it preserves the same conditions with
the factor \(\delta\) just described. Returning by
adjunction to the two arrows, the translations
are therefore integral after multiplication by
\(\pi_g\), at places away from \(qN\).
For the vacuum transform of a finite isometry \(k\)
the expansion over lattice translates is an average
over \(\widehat{\OO}_E^d/
(\widehat{\OO}_E^d\cap k^{-1}\widehat{\OO}_E^d)\)
with phases of absolute value one, times the
finite Weil multiplier of \(k\). This is obtained
by projection to the transported invariant line
by translations. The square of the multiplier's
absolute value is the index of the averaging group,
as follows by taking the norm of the vacuum projection.
If \(b_k\) is a basis matrix for the intersection lattice,
the multiplier of the average is \(\Delta_f(k)=\chi_f(\det b_k)\),
with \(\chi_f\) as in Section~\ref{sec:theta-period}. The coefficient
of the unnormalized sum is \(\Delta_f(k)/|\Delta_f(k)|^2\).
At places over
\(\ell\nmid q\) where \(k\) and \(k^{-1}\) are integral, take
the local basis equal to the original one. Thus this factor
and the averaging index are units at \(\ell\). The values
of the lift characters on such unit determinants are also
units since their finite unit parts are residue characters.
For the fixed diagonal factor \(\delta\) the index
divides \(g^{f d}\). Separate the fixed oscillator multiplier
and vacuum evaluation from the determinant characters in
the Weil action. The former give a scalar independent of
the twist. Retain each determinant value arising from
\(\vartheta\) among the finite tensor coefficients, including
its value on \(\delta\). The weight-zero character with finite
conductor factors through a finite quotient of the compact
norm-one idele class group, and hence these values are roots
of unity. Neither their absolute values under conjugation
nor their finite integrality changes the estimate.
For each moved datum of the original arrow the
residue delta has a Fourier average of norm at
most one in every conjugate. The part of its
denominator prime to \(q\) divides \(C_{\rm cut}\).
The evaluations of a pair add a divisor of
\(C_{\rm cut}^{\,2}\), since the rank of the
combined definite Hom space is at most \(2n_m^2\).

The remaining expansion at \(N\) has a particularly
simple form. At the conjugates of \(P\),
\(\gamma_N\widehat{\OO}_E^2\) is obtained by adjoining
\(\bar\pi_N^{-1}\widehat{\OO}_E(1,\bar\epsilon)\);
the other directions are unchanged. The disjoint
cosets give a sum indexed by \(y\) in the \(N\)-residue
space of the middle definite group at each \(w\in P\).
Under the inverse adjoint on the first arrow these
are the simultaneous translates
\[
-y/N\quad\text{in the first last column},\qquad
-\overline y/N\quad\text{in the second last row}.
\]
Before this expansion all the translations were
integral over \(N\), and they introduce no
additional \(y\)-dependent phase there. Projection
to the \(N\)-vacuum on both sides keeps just \(y=0\).
Applying the simultaneous sum to this projection
therefore recovers the original pair datum.
In particular the final translation tuples have entries
integral after multiplication by \(\pi_g\) at each place
away from \(qN\). Their coefficients satisfy the stronger
condition at all rational primes away from \(q\), including
\(N\).

The successive cuts give a finite coefficient sum.
In this sum use the normalized finite Heisenberg translates.
The phases relating them to the translations in the theta
product formula can also be included in their coefficients.
Use the vacua scaled by \(\kappa_0^{n_j n_{j+1}}\) from
Section~\ref{sec:theta-period} in each arrow. The corresponding
inverse factors are included once in the fixed scalar \(C_f\)
below.
For \(\mathfrak q=1\) its absolute sum is at most
\(C_{\rm cut}^{\,m}\) before the vacuum evaluation.
The fixed denominators used in the latter evaluation
are cleared by \(d_{\rm cut}=C_{\rm cut}^{\,2m}\).
If \(A_\infty\) is obtained by applying the successive
real cutoff integrals to the final compact averaging
coefficient and \(C_f\) is the product of the fixed finite
evaluation scalars, the original period equals
\(A_\infty C_f\) times the period of this finite sum
before clearing the denominators. Choose
\(c_{\rm ss}=d_{\rm cut}/(A_\infty C_f)\) if that product
is nonzero, and \(c_{\rm ss}=1\) with a zero datum when it
is zero. Thus the normalization on the Poincaré input
is nonzero and common to all the twists. The number of
terms in the \(N\)-expansion of each pair is at most
\(N^{fn_m}\). The resulting coefficient sum in the
case \(\mathfrak q=1\), after every \(\sigma\), is at most
\[
C_{\rm cut}^{\,3m}N^{fn_m m/2}\le \exp(x^{60}).
\]
The coefficients are integral at embeddings over
all primes not dividing \(q\), including those over
\(g\) and \(N\).

We verify that the definite column levels act on the weighted
cuts. For \(j<m\) let \(L_X\) be the standard lattice of \(X_j\)
and let \(D_\lambda\) multiply its last coordinate by \(\lambda\).
For an odd string the glued column is
\(\bar\pi_N^{-1}e+u_jz/N\), beside \(u_jz\).
A linear combination with coefficients \(b,c\) has string
component zero exactly when \(b/N+c=0\). It follows that
\[
\operatorname{pr}_{X_j}\Lambda_j=D_{\bar\pi_N^{-1}}L_X,
\qquad \Lambda_j\cap X_j=D_{\pi_N}L_X .
\]
For \(a\in K_j^X\), the last row of \(a-1\) is divisible by
\(\pi_N\). The same holds for \(a^{-1}=a^*\), so the last
column of \(a-1\) is divisible by \(\bar\pi_N\), and its last
diagonal entry by \(N\). Thus
\[
D_{\pi_N^{-1}}(a-1)D_{\bar\pi_N^{-1}}\in\End_{\widehat{\OO}_E}(L_X).
\]
The difference of the Levi extension \(\tilde a\) from the
identity is \((a-1)\operatorname{pr}_{X_j}\). It maps the
reference lattice into \(\Lambda_j\cap X_j\) by the displayed
test, as does the difference for the inverse. This proves
preservation of \(\Lambda_j\) at \(N\).
For even strings the projection and intersection on \(X_j\)
both give \(L_X\), as they do away from \(N\). At the marked places the glued basis has
unit denominators relative to the split definite and string
lattices, so the principal congruence on \(X_j\) gives the
principal congruence on \(\Lambda_j\). Therefore \(\tilde a\)
lies in \(H_j=S_j\cap A_j\), including at stage zero with
\(A_0=K(g)\).

The change \(xJ_j\mapsto\tilde a xJ_j\) permutes \(T_j\)
and preserves \(\mu\), since \(Q_{\tilde a x}=\tilde a
Q_x\tilde a^{-1}\) and \(\tilde a\) normalizes \(A_j\).
At a shared definite variable the two adjacent factors
transform by the source and target Weil actions, with the
dual action on the adjoint factor. Indeed the block extension
fixes the string frequency, and the changes of variables
in the zero terms preserve the removed line and give the
determinant factors of Section~\ref{sec:paired-arrow-evaluation}.
Applying this permutation at all shared variables, with
the terminal action one, thus fixes the sum of evaluated
tensors. The same argument at stage zero permutes the
original source classes. In the composed integral the
coset volume at each \(K_j^X\) cancels the reciprocal level
volume, and the stabilizers are trivial by the marked-level
condition of Section~\ref{sec:hermitian-spaces}.
Consequently the values are sums of compositions
of the Schur matrices of jets, without new
denominators from the classes. The coefficient
operations, the simultaneous \(N\)-translation
sum, and the branching map refer to the same
Weyl lattices for every twist.
For each \(\vartheta\), fix the finitely supported coefficient
function \(\Psi\) above, using the same \(c_{\rm ss}\ne0\) for
every allowed twist. Each arrow's bound holds for every supported
tuple and for both class representatives at that arrow, so the
product of the bounds can be taken before summing.
Writing \(B_{\vartheta,\Psi}\) for the map given by these
class sums and the final restriction, we obtain, for every
column \(\phi\in C_N\),
\begin{equation}\label{eq:seesaw-definite}
\Theta_\vartheta\mathsf P(c_{\rm ss}\phi)
=B_{\vartheta,\Psi}\phi,\qquad \phi\in C_N ,
\end{equation}
where \(\mathsf P\) denotes the original Poincar\'e map.
Indeed each step gives equality in the pairing with the
conjugate target test, by the transpose relation and the
finite orbit sum. At the final step the definite class-sum
pairing is nondegenerate, so equality of its pairings is
equality of the two lifts in the stated finite coordinates.
