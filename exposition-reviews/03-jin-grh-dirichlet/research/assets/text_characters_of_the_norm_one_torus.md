---
type: proposition
title: "Characters of the norm-one torus"
status: draft
source:
  kind: "original"
  location: "sections/spaces.tex, lines 195-281 (running text of the manuscript)"
depends_on: []
uses_definitions: ["def_angular_character_upsilon", "def_automorphic_data", "def_cyclotomic_field_and_place_sets", "def_denominator_constants", "def_element_varpi", "def_finite_ideles_a_f_and_u_j", "def_hermitian_spaces_x_j_y_j", "def_main_term_and_error_allowance", "def_nominal_order_and_labels", "def_residue_characters_and_lift_characters", "def_tame_exponent_m_omega", "def_weights_and_harish_chandra_parameters", "def_weil_representation_data"]
tags: ["grh-manuscript", "sec-spaces"]
---

The assertions established in this passage of the running text (`sections/spaces.tex, lines 195-281 (running text of the manuscript)`, under the heading “Characters of the norm-one torus”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/spaces.tex, lines 195-281 (running text of the manuscript).*

\subsection{Characters of the norm-one torus}

Write \(F=E^+\), and let \(U=E_\infty^\times
\prod_{w<\infty}\OO_w^\times\) in the ideles of \(E\).
There is a unitary idele-class character \(\upsilon\) with
\[
\upsilon(z)=\prod_{v\in\Phi}z_v/|z_v|\quad(z\in U),
\qquad \upsilon(\bar z)=\upsilon(z)^{-1}.
\]
We give the construction to fix the local characters. All
roots of unity in \(E\) have order dividing \(N_1\). Indeed,
\(E\subset\Q(\zeta_{N_1d})\), and adjoining a root of unity
of order \(a'\) to the latter field cannot preserve its degree
unless \(a'\mid N_1d\). This follows from the totient of
\(\operatorname{lcm}(a',N_1d)\), using \(2\mid N_1d\).
If \(d\mid a'\), the field \(E\) would contain
\(\Q(\zeta_{N_1d})\), of degree \((d-1)f>2f\).
The cyclotomic unit \(\delta=i(\zeta-1)\) satisfies
\(\delta/\bar\delta=\zeta\) and \(\prod_{v\in\Phi}v(\delta)=1\).
For the latter identity use the cyclotomic norms of the two
factors, which are both one. The norm of \(\zeta-1\)
is one since \(N_1\) has at least two prime divisors.
Thus every root of unity is a quotient
\(\delta'/\bar\delta'\) with \(\delta'\) a unit whose product
over \(\Phi\) is one.

The angular character on \(U\) is trivial on
\(U\cap E^\times N_{E/F}(\A_E^\times)\), with the norm embedded
as \(z\bar z\). To prove this, write an element of the
intersection as \(a'z\bar z\). Since \(a'/\bar a'\) is
a finite unit with every complex absolute value one, it is
a root of unity. This last fact follows by bounding the
coefficients of the integral polynomials of all its powers.
We may multiply \(a'\) by one of the units \(\delta'\)
above so that \(a'\delta'\in F^\times\), without changing
the angular product. At each finite place the idele
\(a'\delta' z\bar z\) is a unit and hence a local norm,
since \(E/F\) is unramified there. Reciprocity for \(E/F\)
now gives \(\prod_{v\in\Phi}\operatorname{sgn}(v(a'\delta'))=1\)
\cite[Chapter~V, Theorem~5.3]{MilneCFT}. This is the required
angular product. The angular character thus extends by
triviality on \(E^\times N_{E/F}(\A_E^\times)\), and then to
the full idele group by divisibility of the circle group.
The extension is continuous because \(U\) is open.
Its restriction to \(\A_F^\times\) is the quadratic
character of \(E/F\): it is trivial on \(F^\times\) and the
norms and is \(-1\) on an idele negative at just one real
place. In particular it takes the value \(-1\) at a finite
uniformizer of \(E\) coming from an inert place of \(F\).
The data for the Weil representation are \(\upsilon\),
the finite \(\alpha\) above, and \(j_E=-1/\sqrt{-d}\).
Here \(v(j_E)\) has positive imaginary part,
\((1-j_E^{-1})/2=C_0\) is integral, and \(j_E\alpha\bar\alpha\)
generates the inverse different at each finite place.

At each marked place \(w\) take a residue character of
order \(M_\omega^2\), possible since \(M_\omega^2\mid g_i-1\).
Let \(\omega_w\) be its \(M_\omega\)-th power, and use the
trivial character away from the marked places. All
\(\omega_w\) are trivial on the images of the roots of
unity, since \(N_1\mid M_\omega\). On the subgroup of
the norm-one ideles with unit finite components there
are two prescribed characters. The first has weight
\(-w_0(v)\) and is trivial at finite places, and the
second has weight zero and finite part \(\prod_w\omega_w\)
in the chosen split coordinates. Their restrictions to
rational norm-one units are trivial. Such units are roots
of unity, and for a root \(\zeta^a\) the angular product
in the first character is one: \(w_0(v)-h_2\) is a multiple
of \(N_1\) at every \(v\), and
\(\prod_{v\in\Phi}v(\zeta)=1\). Descending to the quotient
by rational points and extending from this open subgroup
gives automorphic characters \(\mu^\flat\) and \(\chi_g\).
Write \(\upsilon_1\) for the restriction of \(\upsilon\)
to norm-one ideles. The character of the \(j\)-th lift before
the rank shifts is
\[
\mu^\flat\bigl(\upsilon_1^{-h}\chi_g\bigr)^j\vartheta^j.
\]
It has weight \(-w_j(v)\) and residue character
\(\omega_w^j\vartheta_w^j\). For a pair of ranks \(n,n'\)
each character is shifted by the corresponding factor
\(\upsilon_1^{\lfloor n/2\rfloor}\) or
\(\upsilon_1^{\lfloor n'/2\rfloor}\), acting by the
target determinant and the inverse source determinant in
the Weil representation on \(\operatorname{Hom}(Y_{j-1},Y_j)\).
