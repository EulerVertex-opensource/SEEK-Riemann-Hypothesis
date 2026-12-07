---
type: proposition
title: "A family of short lifts"
status: draft
source:
  kind: "original"
  location: "sections/opening.tex, lines 348-361 (\\label{prop:short})"
depends_on: ["existence_of_comparison_data", "integral_recombination_at_n", "short_finite_comparison_submodule", "small_integral_columns_span", "sum_of_local_losses_bound", "text_a_period_under_one_lift", "text_characters_of_the_norm_one_torus", "text_conjugating_the_theta_derivatives", "text_hermitian_spaces_and_levels", "text_integral_comparisons_on_the_definite_spaces", "text_pairing_two_consecutive_arrows", "text_projection_and_the_proportion_spanned", "text_spanning_at_the_principal_level", "text_the_definite_expression_for_the_lifts", "text_the_dimension_comparison_at_the_principal_level", "text_the_finite_sum_in_an_unfolded_period", "text_the_integral_finite_data", "text_the_joint_highest_vectors", "text_the_lifts_at_finite_level", "text_the_period_of_the_standard_theta_functions", "text_the_two_energy_estimates", "text_the_two_projections_in_the_period_identity", "text_weights_and_measures"]
uses_definitions: ["conv_asymptotic_regime", "conv_ell_adic_normalization", "conv_joint_statements_on_one_datum", "def_automorphic_data", "def_class_sum_products_and_integral_lattice", "def_common_subtraction_and_r", "def_comparison_scales", "def_conjugate_squared_covolume", "def_cyclotomic_field_and_place_sets", "def_definite_weights", "def_denominator_constants", "def_hermitian_spaces_x_j_y_j", "def_index_of_a_tuple", "def_level_prime_n", "def_level_primes_g0_g1_and_pi_g", "def_main_term_and_error_allowance", "def_modulus_prime_and_quadratic_character", "def_nominal_order_and_labels", "def_prime_power_sum_p", "def_row_main_term_h_row", "def_self_dual_lattices_on_y_j", "def_twist_and_composite_lift", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-opening"]
manuscript_label: "prop:short"
---

\label{prop:short}
For the data of Proposition~\ref{prop:data}, some independent
tuple \(y_1,\ldots,y_n\) in \(W\) has index at most \(\delta\) and
satisfies
\begin{align}
n&\ge(1-4/b^2)D,
&
\delta&\le5D\log(1+b^2)\calB,\label{eq:short-index}\\
\mathcal V_\sigma(y)&\le
\exp\{n(H-m\mathcal R+\mathcal B_{\mathrm{cov}})\}
&&(\sigma\in\operatorname{Aut}(\C)).
\label{eq:short-vol}
\end{align}

## Proof

*Transcribed from the manuscript text that proves this result (sections/short-comparison.tex lines 1-433); the manuscript has no proof environment for it.*

\section{Divisibility and the short family}
\label{sec:short-comparison}

\subsection{Small integral columns}

The column space \(C\) consists of algebraic forms on \(X_0\)
at the level described in Section~\ref{sec:hermitian-spaces}.
Its Weyl representation is a tensor product over \(A\), with
one row of length \(a\) at each place. It is trivial at the
places in \(\Phi\setminus A\), and the determinant exponent is
zero. In the one-row representation, evaluation at a vector
\(z=(z_1,\ldots,z_k)\) has coordinates \(z^{\mathbf m}\) for
\(|\mathbf m|=a\). The squared norm is
\[
\sum_{|\mathbf m|=a}\frac{a!}{\mathbf m!}|z^{\mathbf m}|^2
=\left(\sum_{j=1}^k |z_j|^2\right)^a.
\]
Indeed the monomials are orthogonal for the differential
pairing with squared norms \(\mathbf m!\), and the highest
monomial has squared norm \(a!\). The dual form normalized
by this highest norm gives the displayed Weyl form.
In the local Weyl lattice these evaluation coordinates are
integral when the coordinates of \(z\) are integral.


> [Lemma \ref{lem:small-columns} (“[Small integral columns span C_N](./small_integral_columns_span.md)”) is stated and proved here in the manuscript; it is the separate node `small_integral_columns_span`.]


\subsection{Projection and the class-sum norm}
\label{sec:short-projection}

In the final definite space, write \(\Gamma(g',\iota)\)
for the action of \((g')^{-1}\) in the Weyl coordinates,
using at \(v\) the finite embedding \(u\mapsto
\iota(\overline{v(u)})\) of \(E\). The integral condition
on a form \(\phi\) at \(g'\) is that
\(\Gamma(g',\iota)\iota(\phi(g'))\) have coordinates in
\(\OO_{\C_\ell}\). Thus right translation by any element
of the lattice stabilizer preserves integrality. Indeed
the additional action on these coordinates is by an
integral invertible Weyl matrix, including its determinant
power. This verifies integrality at all representatives
from the same condition at one representative of each class.

For the central idempotent \(e_0\) the coefficients of
\(|\GG|e_0\) are algebraic integers. For an irreducible
finite representation \(\tau\) its contribution at \(s\)
is \((\dim\tau)\operatorname{tr}\tau(s^{-1})\), a sum
of roots of unity with integer multiplicities.
The sum of \((\dim\tau)^2\) over the representations
in the projector is at most \(|\GG|\), so the sum of
the absolute values of the coefficients is at most
\(|\GG|^2\) after any automorphism of \(\C\).
It follows from \eqref{eq:lift-equivariance} that applying
\(|\GG|\rho(e_0s)\) before \(\Theta_\vartheta\) preserves
each integral bound on the lift. If all the values of
\((\Theta_1 y)^\sigma\) have squared Weyl norm at most
\(M'\), then all values of
\((\Theta_1(|\GG|\rho(e_0s)y))^\sigma\) have squared norm
at most \(|\GG|^4 M'\). The triangle inequality is used
for the same positive definite Weyl Gram matrix at
each value.

For use in passing to the class sum, the number of
classes at any level containing the principal level
of \(gN\) on the standard positive space of rank
\(n\le n_m\) is at most \(\exp(x^{50})\) for large \(x\).
To prove this, choose an \(E\)-basis in any of its
self-dual class lattices consisting of vectors of
Euclidean norm at most \(U_0=2fnN_1d\), using the
transference argument of Lemma~\ref{lem:small-columns}
in rank \(n\). Its Gram entries are integral and are
bounded by \(U_0^2\) at every embedding. The number of
possible Gram matrices is at most
\((1+2\sqrt f\,U_0^2)^{2fn^2}\), by packing balls in the
lattice of algebraic integers, whose first minimum
is at least one. For each Gram matrix use the lattice
\(A'\) generated by the chosen basis over \(\OO_E\).
Every class lattice with that basis lies between \(A'\)
and its dual \((A')^\vee\). The group \((A')^\vee/A'\)
has order at most \(U_0^{4fn}\), by Hadamard's inequality
on the Gram determinant and the norm formula for the
index. A subgroup of this group has at most \(2fn\)
generators, since its inverse image in \((A')^\vee\)
is a free abelian group of rank \(2fn\). Thus there are
at most \(U_0^{8 f^2n^2}\) possibilities for the
overlattice up to the isometry specified by the
chosen basis. The principal level of \(gN\) adds at
most \((gN)^{2fn^2}\) classes in each fiber, by reducing
all matrix entries modulo \(gN\).
The logarithm of the resulting bound is
\[
O\bigl(f^2 n_m^2\log x+fn_m^2\log(gN)\bigr)\le x^{50}.
\]
Here \(n_m=O(x^{11/2})\), \(f=O(x^{12})\), and
\(\log(gN)=O(x^{1/2+\varepsilon})\).
Since the weights \(1/a_c\) of the class sum are at
most one, and \(\log|\GG|=O(fr^2\log g)\),
the previous pointwise bound gives class-sum norm
squared at most \(e^{x^{99}}M'\).


\subsection{Accumulation of the local losses}

For a prime \(p\) and \(0<u\le a\) write
\[
P_p(u,\tau)=\frac{1-\chi_d(p)}2
\sum_{\substack{e\ge1\\ e\ {\rm odd}\ {\rm or}\ p=d}}
\bigl(u/p^e-w([-p^e]\tau)\bigr)_+ .
\]
We have \(P(u,\tau)=2\sum_p P_p(u,\tau)\log p\).
For an inert prime only odd powers occur. At the ramified
prime \(d\) every power occurs with weight \(\log d\), which
accounts for the factor \(1/2\) in \(P_d\).
There is no contribution from split primes. All the sums
are finite, with support in \(p<x_1\), because
\(w(\tau)\ge a/x_1\). Define the gain
\[
G_p=m\left(\sum_{\tau\in A}P_p(a,\tau)
+k\sum_{\tau\in\Phi}P_p(w(\tau),\tau)\right).
\]
It is zero outside the nonsplit primes below \(x_1\).
For these primes put
\[
c_p=3fa(\log b)^2\frac{\xi_p}{p},
\qquad
\xi_p=
\begin{cases}
m,&p\equiv 1\text{ or }-1\bmod m,\\
1,&\text{otherwise}.
\end{cases}
\]
Put \(c_N=4mfb\), and put \(c_p=0\) at the other primes.
The level prime \(N\) is greater than \(x_1\).


> [Lemma \ref{lem:sum-local-loss} (“[Bound for the summed local losses](./sum_of_local_losses_bound.md)”) is stated and proved here in the manuscript; it is the separate node `sum_of_local_losses_bound`.]


Let \(Q_0\) be the restriction of the Poincaré map to \(C_N\),
multiplied by the common seesaw constant.
Put \(Q_s=|\GG|\rho(e_0s)Q_0\).
For an embedding \(\iota\colon \C\hookrightarrow\C_\ell\) write
\(C_{\iota}^{\rm int}\) for the columns integral at \(\iota\),
using the transported Weyl lattices on \(X_0\).


> [Text of `sections/marked-scale.tex` input here in the manuscript: the separate node `text_integral_comparisons_on_the_definite_spaces`.]


> [Lemma \ref{lem:short-N-index} (“[Integral recombination into M_N](./integral_recombination_at_n.md)”) is stated and proved here in the manuscript; it is the separate node `integral_recombination_at_n`.]


> [Text of `sections/marked-scale.tex` input here in the manuscript: the separate node `text_integral_comparisons_on_the_definite_spaces_2`.]


> [Text of `sections/marked-scale.tex` input here in the manuscript: the separate node `text_integral_comparisons_on_the_definite_spaces_3`.]


> [Lemma \ref{lem:short-finite-comparison} (“[Finite-place integrality of the scaled short lifts](./short_finite_comparison_submodule.md)”) is stated and proved here in the manuscript; it is the separate node `short_finite_comparison_submodule`.]


> [Text of `sections/marked-scale.tex` input here in the manuscript: the separate node `text_integral_comparisons_on_the_definite_spaces_4`.]


> [Text of `sections/marked-scale.tex` input here in the manuscript: the separate node `text_integral_comparisons_on_the_definite_spaces_5`.]


\subsection{The conjugate size of a lift}
\label{sec:short-conjugate-size}

For \(X_j\to X_{j+1}\), apply the polynomial differential
operators at zero to the Taylor series at scale
\(\bar\pi_g c_{\rm jet}\) to obtain the Schur matrix. The factor
\(c_{\rm jet}\) is the period normalization of
Appendix~\ref{sec:theta-period}.
The diagram uses the columns having height at most
\(n_j\). A full-height column on the source acts by a
determinant, and the determinant powers of the two
weights give the characters in the kernel. At the
real places the target and source exponents are
\(n_j/2-w_{j+1}(v)\) and
\(n_{j+1}/2-w_{j+1}(v)+a_{v,n_j}\), respectively.
The latter is \(n_{j-1}/2-w_j(v)\) for \(j\ge1\).
Here \(a_{v,n_j}=h-(t+1)\) for \(j\ge1\), and the
formula is interpreted using \(e_0=0\) at the first step.
This is the determinant contribution of the full-height
columns. The same Weyl forms are used on input and output.

Write \(d_{j,v,i}\) for the length of row \(i\) of
this diagram at \(v\), counting from zero. If \(Z_v\)
has squared singular values
\(\rho_{v,0}\ge\rho_{v,1}\ge\cdots\), then
\[
\|S_\kappa(Z)\|^2\le
\prod_{v,i}\rho_{v,i}^{d_{j,v,i}}
\]
in these Weyl norms. Indeed take the two unitary
changes of basis in a singular value decomposition.
On the diagonal matrix the eigenvalues of the squared
operator are the products of entries indexed by
tableaux. Each column of height \(h'\) uses \(h'\)
distinct entries, and its product is bounded by that
of the \(h'\) largest entries. Multiplying these
column bounds gives the claimed row exponents, including
the determinant contribution at full height.

After applying \(\sigma\) to the polynomial jet, the
Gaussian formula for derivatives and the conjugation
in Appendix~\ref{sec:arch-theta-conjugates} give its
matrix coefficient as an integral with the same
normalized Gaussian and polynomial scale squared \(g/\Omega\).
The factor \(g\) is \(|\sigma\bar\pi_g|^2\), from
\(\pi_g\bar\pi_g=g\). Explicitly, for a Schur matrix
coefficient polynomial \(P\), the integral is that of
\(P(c'\overline z)e^{-\|z\|^2/2}F'(z)\,dz/\pi^{H_j}\)
on \(\C^{H_j}\), where \(H_j=fn_jn_{j+1}\) and
\(|c'|^2=g/\Omega\). Its finite datum \(F'\) satisfies
\eqref{eq:conjugate-vacuum-bound}. The Gaussian formula
follows by differentiating the reproducing exponential
in the Fock integral. All polynomial coefficients,
including those of the two pairing vectors, are
conjugated before applying the formula. A conjugation
not fixing \(K\) has the same norm bound by composing
with complex conjugation, as all the Weyl Gram
matrices are real. The finite determinant characters
have absolute value one in every conjugate. After a
power their values are products of values of conjugates
of a rational norm-one number, by the class-group
argument for norm-one characters.

For \(L_0=a+1\) use
\[
t^d\le d!\left(\frac g\Omega\right)^d
\exp\!\left(\frac d{L_0}
+\frac{\Omega t}{g}e^{-1/L_0}\right).
\]
It follows by retaining the \(d\)-th term in the
exponential series. Apply it to each squared singular
value of \(c'Z\), with \(d=d_{j,v,i}\). Their sum
is \((g/\Omega)\|z\|^2\). Taking the square root and
integrating leaves a Gaussian of exponent
\((1-e^{-1/L_0})/2\), whose integral in this normalization
is at most \((2L_0+2)^{H_j}\).
Thus the log of the squared norm of each jet is bounded
by
\[
\sum_{v,i}J(d_{j,v,i})+
2H_j\log(2L_0+2)+2C_d(N_1n_jn_{j+1}+1)^2
+\sum_{v,i}d_{j,v,i}/L_0 .
\]
The sum over the arrows of the last three terms is
\(O_{q_0,d}(x^{60})\). This follows from \(n_m=O(x^{11/2})\),
\(\log(a+1)=O(\log b+\log x)\),
\(N_1=O_{q_0}(x^{11}\log x)\), \(f=O_{q_0}(x^{12})\),
and \(d_{j,v,i}\le 2a\) for large \(x\).

To read the main term, the column counts in
Section~\ref{sec:hermitian-spaces} give
\[
d_{j,v,i}\le
\begin{cases}
a_{v,1}+2b+h_2^2,& i=0,\\
w_0(v)+h_2^2,&0<i<k,\\
h_2^2,&i\ge k.
\end{cases}
\]
In fact the height-\(k\) contribution is at most
\(w_0(v)+h\), and the other tall columns contribute
at most \(n_m h\), whose sum with \(h\) is \(<h_2^2\).
Also \(w_1(v)\le 2b\) for large \(x\).
Since \(g>\Omega\) for large \(x\), increasing an
integer input to \(J\) by \(c\) costs at most
\(c(\log(2a+1)+\log(g/\Omega))\) in the indicated
range. The extra height costs summed over all arrows
are \(O_{q_0,d}(mfb\log b)\). Hence the total
factorial part and level adjustment are bounded by
\[
m\sum_{v\in A}J(a)+mk\sum_v J(w_0(v))-|A|a\log N
+O_{q_0,d}(mfb\log b).
\]
For the level adjustment use \eqref{eq:short-branch-norm}
and \(q_v\ge a_{v,1}-2b\). Indeed the square of the
absolute branching factor is \(N^{-\sum_v q_v}\).
All additional terms \(mfb\log b\) are \(o(\calB)\),
since \(m=O(\sqrt{x})\) and \(a\ge xb\).

In taking the class sums the number of choices at the
intermediate stages is at most \(\exp(mx^{50})\).
The coefficient sum in the trivial twist is at most
\(\exp(x^{60})\) in each conjugate by
Section~\ref{sec:seesaw}. Thus, applying the estimate
to the integral columns of Lemma~\ref{lem:small-columns}
and using the bounded class-sum and projector factors,
we obtain
\begin{equation}\label{eq:short-unscaled}
\|(\Theta_1Q_s z)^\sigma\|^2
\le \exp\!\left(H_N+2\sum_pG_p\log p+2\calB+x^{99}\right).
\end{equation}
In this inequality the two contributions to \(2\calB\)
are the input norm and the cumulative weight error.
The identity between the main factorial term and
\(H_N+2\sum_pG_p\log p\) follows directly from the
definition of \(G_p\).

\subsection{The common short family}

We combine the conjugate length bound \eqref{eq:short-unscaled}
on the integral spanning set \(S\) of Lemma~\ref{lem:small-columns}
with Lemma~\ref{lem:short-finite-comparison}. The latter applies
at each \(\ell,\iota\) to every integer \(\beta<G_\ell-c_\ell+1\).
It supplies a submodule of determinant cost at most
\(c_\ell\dim C\) whose ramified columns have integral lifts
after multiplication by \(\ell^{-\beta}\), uniformly in the
allowed twists at \(\ell\).

The rational scalar is fixed before the family is selected:
\[
u=\prod_p p^{\lfloor c_p-G_p\rfloor},\qquad P_s=uQ_s .
\]
From \eqref{eq:short-unscaled} and Lemma~\ref{lem:sum-local-loss},
the squared lengths of \((\Theta_1P_s z)^\sigma\) are at most
\(\exp(H_N+4\calB+x^{99})\). The bound for \(H_N\) in
Section~\ref{sec:parameter-choice} makes this at most
\(\exp(H-m\mathcal R+\mathcal B_{\mathrm{cov}})\) for large \(x\).

For a finite tuple chosen from the sets \(P_s S\), \(s\in T\)
with \(T\subset\GG\), put \(e_\ell=|T|(\dim C)c_\ell\log\ell\).
At \(\ell\) use \(\beta=-\lfloor c_\ell-G_\ell\rfloor\).
The quotient \(u/\ell^{-\beta}\) is an \(\ell\)-adic unit.
Group the tuple by its translate \(s\), choosing one preimage
in \(S\) for every entry. To see the cost for a group of any
length \(h'\), let \(B'\) be the basis matrix of a full lattice
contained in \(M\), with \(v_\ell(\det B')\le(\dim C)c_\ell\).
Take a basis matrix \(S'\) for the module generated by the
columns of \([B'\mid F]\), where \(F\) lists the preimages in
that group. A finitely generated submodule of a finite free
module over a valuation ring is free by Smith reduction.
The upper block row of
\[
\begin{pmatrix} (S')^{-1}B' & (S')^{-1}F\\0 & I_{h'}\end{pmatrix}
\]
is surjective. Using lifts of a basis of its target followed
by a basis of its kernel gives a unimodular column change.
The resulting lower right block \(U'\) satisfies
\[
v_\ell(\det U')=v_\ell(\det B')-v_\ell(\det S')\le v_\ell(\det B'),
\]
and \(FU'\) takes values in the lattice generated by \(B'\).
The new columns are also in \(C_N\) by linearity. The block
diagonal recombination of the original
tuple has determinant of valuation at most
\(|T|(\dim C)c_\ell\), and its lifted entries are integral.
This proves \eqref{eq:index} with these \(e_\ell\).
In particular the bound \(e_\ell\) is common to all embeddings
and twists at \(\ell\). By Lemma~\ref{lem:sum-local-loss},
\(\sum_{\ell\in U}e_\ell\le|T|(\dim C)\calB\) for any finite
set \(U\) of primes.

Finally, the rank estimate in Section~\ref{sec:spanning}
uses the images of the same \(Q_s\), since their common
nonzero multiplier preserves the images. Choose the set
\(T\) with \(|T|\dim C\le5D\log(1+b^2)\), and a basis
\(y_1,\ldots,y_n\) of \(\sum_{s\in T}\im P_s\) from the union
of the \(P_sS\), with \(n\ge(1-4/b^2)D\).
The index estimate gives \eqref{eq:short-index}. Hadamard's
inequality with the squared length bound gives
\eqref{eq:short-vol} for every \(\sigma\) on this same tuple.
This proves Proposition~\ref{prop:short}.
