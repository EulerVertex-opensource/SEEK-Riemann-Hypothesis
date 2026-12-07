---
type: lemma
title: "Constancy of the equal-rank period"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange-global.tex, lines 11-14 (\\label{lem:exchange-equal-rank-constant})"
depends_on: ["text_determination_by_the_unimodular_coefficients", "text_determination_by_the_unimodular_coefficients_3", "text_residue_measures_in_the_comparison_of_theta_kernels_6", "text_the_equal_rank_period_and_the_exchange_constant"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-comparison-exchange-global"]
manuscript_label: "lem:exchange-equal-rank-constant"
---

\label{lem:exchange-equal-rank-constant}
Suppose the tame support \(S\) is nonempty. For rapid \(v\),
\(J_Z(v,\nu;g)\) is constant in \(g\).

## Proof

*Transcribed from the proof environment, sections/comparison-exchange-global.tex lines 16-59.*

Fix a selected split pair and put \(N=\dim Z\).
The split Weil actions of \(a\in\mathrm{GL}_N(E_w)\) on the
source and receiver send the square test \(\Phi(D)\) to
\(\chi_N(\det a)\Phi(Da)\) and
\(\chi_N(\det a)^{-1}\Phi(a^{-1}D)\), respectively, with
\(\chi_N\) as in Section~\ref{sec:exchange-fourier-determination}.
On invertible matrices, invariance under the receiver
action identifies the period with a multiple of
\(\int_{\mathrm{GL}_N(E_w)}\Phi(D)\chi_N(\det D)\,d^\times D\)
by uniqueness of left Haar measure. In this integral
\(D\mapsto Da\) cancels the source multiplier, giving
right invariance under the split source group.

Let \(w\) be one selected split place of \(E^+\).
The group \(\mathrm{SU}(Z)\) is simply connected and
absolutely almost simple, and at \(w\) it is
\(\mathrm{SL}_{\dim Z}(E^+_w)\), which is noncompact.
Strong approximation away from \(w\) applies
\cite[\S7.4, Theorem~7.12]{PlatonovRapinchuk}.
For \(s\in\mathrm{SU}(Z)(\A)\), approximate it off \(w\)
by rational \(\eta\). Correct the component at \(w\) of
\(\eta g\) by the right multiplier
\(g_w^{-1}\eta_w^{-1}s_w g_w\).
Continuity and the two invariances give
\(J_Z(v,\nu;sg)=J_Z(v,\nu;g)\).
Every adelic determinant of \(U(Z)\) is \(t/\bar t\)
for an idele \(t\), by Hilbert 90. At almost all places
one can take \(t\) to be a unit, by dividing a local
preimage by a base field uniformizer to remove its
valuation. The line Levi \(m(t,1)\) has determinant
\(t/\bar t\). Thus \(J_Z\) factors through this Levi,
and is already invariant under the radical of the line
parabolic, whose determinant is one.

Apply the large-side constant term of
Section~\ref{sec:exchange-one-plane} with the same space
on the two sides of the lift. The small auxiliary
complement of the row datum has rank zero. The formula
is valid at the line Levi \(m(t,1)\) for every \(t\),
since the two ranks are equal. Its right-hand side
is independent of \(t\); the constant term on its left
is the value of \(J_Z\). This proves constancy.
