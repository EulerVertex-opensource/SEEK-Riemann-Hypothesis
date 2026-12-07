---
type: proposition
title: "The cut systems and their normalizations"
status: draft
source:
  kind: "original"
  location: "sections/galois-rows.tex, lines 274-488 (running text of the manuscript)"
depends_on: ["text_attachment_at_the_definite_member", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_projection_and_the_proportion_spanned", "text_spanning_at_the_principal_level", "text_the_dimension_comparison_at_the_principal_level", "text_the_lifts_at_finite_level", "text_the_two_energy_estimates", "text_weights_and_measures"]
uses_definitions: ["assumption_galois_columns", "def_angular_character_upsilon", "def_auxiliary_pairs_and_cuts", "def_class_sum_products_and_integral_lattice", "def_denominator_constants", "def_finite_ideles_a_f_and_u_j", "def_nominal_order_and_labels", "def_pairs_and_rank_one_cuts", "def_residue_characters_and_lift_characters", "def_self_dual_lattices_on_y_j", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-galois-rows"]
---

The assertions established in this passage of the running text (`sections/galois-rows.tex, lines 274-488 (running text of the manuscript)`, under the heading “The cut systems and their normalizations”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

For the rest of the argument write \(n=n_i\), \(t'=t_i\) and
\(N=n+t'\) for one of the cuts. Put \(\mu_0=\mu_j^0\) in rank
\(r\) and \(\mu_0=\nu\) for a rank-one test. The integers \(n\)
and \(t'\) are odd, \(1\le n\le r\), and \(t'\le 5r\).
Let \(a=\upsilon_1^{r_-}\) and \(b=(\mu_0\xi)\upsilon_1^{N/2}\)
be the two characters in the local Weil action. Define the
algebraic characters
\begin{equation}\label{eq:galois-row-avatar}
\alpha=\operatorname{bc}(a^{-1})\upsilon^n|\cdot|_E^{n/2},
\qquad
\beta=\operatorname{bc}(\mu_0^{-1})|\cdot|_E^{(n-t')/2}.
\end{equation}
We use subscripts \(\ell\) to denote avatars. The angular exponents
of \(\upsilon^n\) and those of \(|\cdot|_E^{n/2}\) combine to
integral exponents at both embeddings. The characters to which
\(\operatorname{bc}\) is applied have integral weights. In
particular \(\alpha_\ell\) is unramified away from \(\ell\) and
crystalline above \(\ell\). On local units at the marked places,
\(\beta\) is the inverse determinant character \(\omega_w^{-j}\)
on the chosen side and its conjugate inverse on the other.
Its remaining finite components are unramified. Put
\(R_i=\beta_\ell V_i\), where \(V_i\) is the representation of
the definite source just constructed, and put \(U_x=\alpha_\ell V_x\)
on each receiver system. These definitions use the same
\(R_i\) for all twists. On geometric Frobenius away from
\(\ell\), \(\alpha_\ell(\phi_w)=\iota(a_w)^{-1}\) by the formula
for \(a_w\) in Section~\ref{sec:fit-twists}. Rescale the
monic polynomial in \eqref{eq:galois-actually-spherical}
and apply \(\iota\) to its coefficients to obtain
\begin{equation}\label{eq:galois-normalized-spherical}
\det(X-U_x(\phi_w))=\iota\bigl(a_w^{-N}P_{w,x}(a_wX)\bigr)
=\iota(Q_{w,x}).
\end{equation}
Since
\(\alpha\alpha^c=|\cdot|_E^n\) and
\(\beta\beta^c=|\cdot|_E^{n-t'}\),
\eqref{eq:galois-column-duality} gives the trace law with exponent
\(1-t'\) for both normalizations. In particular the condition of
inverse conjugation on the labeled inertia operators remains
valid for both normalized representations.

## Proof

*Transcribed verbatim: sections/galois-rows.tex, lines 274-488 (running text of the manuscript).*

\subsection{The cut systems and their normalizations}

Fix an index \(j\) and a good joint eigensystem on \(\mathcal W_j\).
It occurs at the definite member \(\mathcal W_m\) with the same
finite labels and weight parameter. In fact the trace comparison
of Section~\ref{sec:spanning} applies to \(\mathcal W_j\) and
\(\mathcal W_m\). The two marked factors carrying cuspidal labels
are still available in each good tuple. The away-from-level tests
are the same on the identified finite groups. The archimedean
tests have the same infinitesimal parameter, the prescribed gap,
and the constant-signature trace factor whose product is one.
For a finite union of systems on the two spaces, an individual
system is cut out by a polynomial in the common split Hecke
operators. For every other system choose one operator on which
they differ, and take the product of the linear factors that
are one at the individual system and zero at the corresponding
other system. The trace of this product on each good-label summand
is its multiplicity. The trace comparison proves the occurrence
in the same label at \(\mathcal W_m\). We apply the definite
attachment there. The rank-one occurrence is the constant system
with trivial representation and jump zero before its normalization.

For the rest of the argument write \(n=n_i\), \(t'=t_i\) and
\(N=n+t'\) for one of the cuts. Put \(\mu_0=\mu_j^0\) in rank
\(r\) and \(\mu_0=\nu\) for a rank-one test. The integers \(n\)
and \(t'\) are odd, \(1\le n\le r\), and \(t'\le 5r\).
Let \(a=\upsilon_1^{r_-}\) and \(b=(\mu_0\xi)\upsilon_1^{N/2}\)
be the two characters in the local Weil action. Define the
algebraic characters
\begin{equation}\label{eq:galois-row-avatar}
\alpha=\operatorname{bc}(a^{-1})\upsilon^n|\cdot|_E^{n/2},
\qquad
\beta=\operatorname{bc}(\mu_0^{-1})|\cdot|_E^{(n-t')/2}.
\end{equation}
We use subscripts \(\ell\) to denote avatars. The angular exponents
of \(\upsilon^n\) and those of \(|\cdot|_E^{n/2}\) combine to
integral exponents at both embeddings. The characters to which
\(\operatorname{bc}\) is applied have integral weights. In
particular \(\alpha_\ell\) is unramified away from \(\ell\) and
crystalline above \(\ell\). On local units at the marked places,
\(\beta\) is the inverse determinant character \(\omega_w^{-j}\)
on the chosen side and its conjugate inverse on the other.
Its remaining finite components are unramified. Put
\(R_i=\beta_\ell V_i\), where \(V_i\) is the representation of
the definite source just constructed, and put \(U_x=\alpha_\ell V_x\)
on each receiver system. These definitions use the same
\(R_i\) for all twists. On geometric Frobenius away from
\(\ell\), \(\alpha_\ell(\phi_w)=\iota(a_w)^{-1}\) by the formula
for \(a_w\) in Section~\ref{sec:fit-twists}. Rescale the
monic polynomial in \eqref{eq:galois-actually-spherical}
and apply \(\iota\) to its coefficients to obtain
\begin{equation}\label{eq:galois-normalized-spherical}
\det(X-U_x(\phi_w))=\iota\bigl(a_w^{-N}P_{w,x}(a_wX)\bigr)
=\iota(Q_{w,x}).
\end{equation}
Since
\(\alpha\alpha^c=|\cdot|_E^n\) and
\(\beta\beta^c=|\cdot|_E^{n-t'}\),
\eqref{eq:galois-column-duality} gives the trace law with exponent
\(1-t'\) for both normalizations. In particular the condition of
inverse conjugation on the labeled inertia operators remains
valid for both normalized representations.

For the Hecke action on the lifts at a split place, write \(q=q_w\) and \(b_w=q^{N/2}\operatorname{bc}(b)(\varpi_w)
\upsilon(\varpi_w)^{-N}\), where \(w,\bar w\) are away from the
marked and twist level. In the mixed model the local kernel
at \(w\) is the indicator of integral homomorphisms
\(\OO_w^n\to\OO_w^N\). On the matrix variable \(Z\) the split
Weil action of \((g,h)\) substitutes \(h^{-1}Zg\). The scalar
is
\[
\frac{(\operatorname{bc}(a)\upsilon^{-n})(\det h)}
{(\operatorname{bc}(b)\upsilon^{-N})(\det g)}
|\det g|_w^{N/2}|\det h|_w^{-n/2},
\]
where the norm factors are the square root of the Jacobian in
the substitution. A basic double coset of index \(q^i\) is
indexed by codimension-\(i\) residue subspaces. On the receiver
side each summand is \(a_w^i\) times the indicator that the image
of \(Z\) reduces to the indicated subspace. The inverse action
on the source side gives \(b_w^i\) times the same indicator for
the transpose of \(Z\). For residue rank \(h\) the two counts
are the numbers of codimension-\(i\) subspaces in dimensions
\(N-h\) and \(n-h\). The finite binomial identity is
\[
\sum_i \genfrac{[}{]}{0pt}{}{d}{i}_q q^{\binom i2}(-Z)^i
=\prod_{u=0}^{d-1}(1-q^uZ).
\]
It follows by induction on \(d\), separating subspaces containing
a fixed line from those projecting injectively along the line. The
receiver sum at \(T\) is the source sum at \(q^{t'}a_wT/b_w\)
times \(\prod_{i<t'}(1-q^ia_wT)\), by cancellation of the last
\(n-h\) factors. The equality holds for each residue matrix and
thus for the kernel. Moving the source sum through the invariant
pairing gives the source Hecke operator at \(w\); the inverse
translation in the kernel becomes the direct translation on the
source form. This also applies to the rank-one class sum, where
the source eigenvalue is the trivial one. Consequently the
reciprocal receiver polynomial on an occurring lift is
\[
H_{w,x}(T)=\prod_{i<t'}(1-q^ia_wT)\,
H_{w,i}\bigl(q^{t'}a_w T/b_w\bigr),
\]
where \(H_{w,i}\) is the reciprocal source polynomial on the
actual occurring system. The finite label projector commutes
with this lift since the finite Weil kernel intertwines
translation in the first block with its twisted parahoric action.

The identity \(\operatorname{bc}(\upsilon_1)=\upsilon^2\)
follows from \(\upsilon(\bar x)=\upsilon(x)^{-1}\). Since \(N\)
is even, this gives \(b_w=q^{N/2}\operatorname{bc}(\mu_0\xi)(\varpi_w)\).
Thus \(q^{t'}/b_w\) is the value of
\(\beta\operatorname{bc}(\xi^{-1})\) at the uniformizer. The
coefficient of \(T\) in the reciprocal identity, divided by
\(-a_w\) and evaluated via \(\iota\), is the trace identity
\eqref{eq:fit-row-string} at the split geometric Frobenii.
Density and continuity give it for every \(\gamma\in G_E\).
Brauer--Nesbitt identifies the semisimple normalized lift with
\[
\psi R_i\ \oplus\ \bigoplus_{0\le b<t'}\epsilon^{-b}.
\]
In particular at \(\gamma\) its characteristic polynomial is
the product of that of \(\psi(\gamma)R_i(\gamma)\) and the
cyclotomic string polynomial. This argument uses the trace
identity for the actual lift, including whenever a different
form at the same level realizes its system.

The source jumps at \(\sigma\) before twisting are
\((n-1)/2-s_\sigma\varsigma_i(v)\) in rank \(r\), because the
Harish--Chandra entries for the definite source are exactly the
\(\varsigma_i(v)\) of Section~\ref{sec:hermitian-spaces}. Here
\(v\) is the real place of \(\sigma\). The weighted inverse
character in \(\beta\) adds \(-(n-t')/2-s_\sigma w_j(v)\).
The normalized jumps are therefore
\begin{equation}\label{eq:galois-row-jumps}
\frac{t'-1}{2}-s_\sigma(\varsigma_i(v)+w_j(v)),\qquad 0\le i<r.
\end{equation}
For the first \(k-1\) entries the quantity \(s_\sigma u+w_j(v)\)
is \(s_\sigma(t'-1)/2-\varsigma_i(v)\), of absolute value at most
\(5r\). These entries have \(|u|>2h_2^2\) by the size of
\(w_j(v)\). The remaining \(m=r-k+1\) entries use
\(\varsigma_i(v)+w_j(v)=h_2(1+2(j-i-2+k))\), an odd multiple of
\(h_2\). Its absolute value is between \(h_2\) and
\((2m+1)h_2\). Adding the shift \((t'-1)/2\) leaves
\(h_2/2\le |u|\le h_2^2\). The lower count is at most \(m\)
and \(mk\le rm\). At conjugate embeddings the jumps pair to
\(t'-1\), so at most one in each pair is negative.

For the rank-one cut the normalized jump is
\(u=z-1-s_\sigma c(v)\). The restrictions
\(m<z\le r\) and \(w_j(v)+r-5r\le c(v)\le w_j(v)\) give
\[
-(z-1)\le s_\sigma u+w_j(v)\le 4r+z-1<5r.
\]
The size of \(w_j(v)\) again gives \(|u|>2h_2^2\), and the
sum of the two conjugate jumps is \(2z-2\). The jump multiset
is thus within the same bounds. At each receiver weight the
normalized jumps depend only on the weight and on \(\alpha\).
An occurring lift has the row jumps and \(0,\ldots,t'-1\),
by the displayed direct sum and the fact that \(\psi\) has
finite order. A competing system at that weight has the same
jump multiset, even after changing the auxiliary level. Each
statement here applies at all inducing embeddings. If \(e\)
identifies a prolongation with one in \(\overline{\Q}_\ell\),
the jump for the labeled embedding \(g^{-1}\circ e|_E\)
is read at \(\sigma=\iota^{-1}\circ g^{-1}\circ e|_E\).
Replacing \(e\) conjugates the local action and relabels the
embeddings. Both the period invariants and their filtered pieces
commute with finite extension of the coefficient field.

For one tuple \(c_0\) take the image of its finite idempotent
in the smooth definite space at the receiver weight. The level
away from the finitely many auxiliary places stays fixed. At
the latter places impose the principal congruence condition and
then the indicated finite character space. Their groups act
at different places, so the same idempotent acts at every one
of these levels. The central idempotent of an irreducible finite
representation \(\tau\) of degree \(d\) is
\((d/|G|)\sum_{g\in G}\operatorname{tr}(\tau(g^{-1}))g\).
Its coefficients are integral after multiplication by \(|G|\).
The order of the product of the marked groups divides \(M_g\),
and the determinant multipliers are roots of unity. This gives
the integral operator \(M_g\mathcal P_{c_0}\) on the original
class lattice and at each auxiliary cut.

The local type calculation applies to every occurring system
on these spaces. At a coefficient place off \(g\) the vectors
are spherical, since the twist and auxiliary places avoid
\(\ell\). At a nonsplit place the extension of completions
in \(E/F\) is unramified. The integral unitary group of the
self-dual lattice becomes \(\mathrm{GL}_N\) after this finite
\'etale extension of valuation rings. It is therefore a
reductive model with hyperspecial group of points. Labesse's
local comparison for the unramified spherical Hecke algebra
then gives spherical base change at this place. These conditions
are relative to \(E/F\), so they hold at every nonsplit coefficient
place, including when \(F_v/\Q_\ell\) is ramified.
\cite[Theorem~4.2, \S4.10 and Corollary~5.3]{LabesseCM}
Thus the normalized rows and
columns are crystalline at all places above \(\ell\) off \(g\).
Away from \(\ell\) and the indicated levels the same calculation
gives unramified representations. If \(\ell\mid g\), the marked
places over \(\ell\) split completely in \(E\), and the exact
zero-monodromy calculation at the marked type gives potential
crystallinity with its tame polynomial. The other marked prime
is then off \(\ell\). When \(\ell\nmid g\) both marked primes
are in the finite-inertia case. These arguments include \(\ell=2\)
and primes dividing the conductor of \(E\), since the
spherical comparison and the rank-one construction have no
unramified-base-field restriction. Multiplying by the
normalizing characters does not change any of these assertions.
At the chosen marked places it scales the row labels by
\(\omega_w^{-j}\) and leaves the receiver label equal to the
scaled label with \(t'\) roots \(1\) adjoined, as above.
