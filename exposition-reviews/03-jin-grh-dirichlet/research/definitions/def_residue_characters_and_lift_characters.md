---
type: definition
title: "Definition (residue characters omega_w, characters mu-flat, chi_g, upsilon_1)"
status: draft
source:
  kind: "original"
  location: "sections/spaces.tex, lines 250-280"
depends_on: ["def_angular_character_upsilon", "def_automorphic_data", "def_cyclotomic_field_and_place_sets", "def_denominator_constants", "def_hermitian_spaces_x_j_y_j", "def_level_primes_g0_g1_and_pi_g", "def_main_term_and_error_allowance", "def_nominal_order_and_labels", "def_tame_exponent_m_omega", "def_twist_and_composite_lift", "def_weights_and_harish_chandra_parameters", "def_weil_representation_data"]
tags: ["grh-manuscript"]
---

*Transcribed verbatim from sections/spaces.tex, lines 250-280.*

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
