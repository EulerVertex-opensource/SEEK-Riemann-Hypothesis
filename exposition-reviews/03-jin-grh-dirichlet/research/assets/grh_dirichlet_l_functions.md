---
type: theorem
title: "Generalized Riemann hypothesis for Dirichlet L-functions"
status: draft
source:
  kind: "original"
  location: "sections/opening.tex, lines 4-9 (\\label{thm:grh})"
depends_on: ["existence_of_comparison_data", "family_of_short_lifts", "lower_bound_for_covolume", "one_sided_zero_criterion", "prime_power_distribution_identity", "text_complementary_forms_at_the_principal_level", "text_determination_by_the_unimodular_coefficients", "text_determination_by_the_unimodular_coefficients_3", "text_integral_comparisons_on_the_definite_spaces", "text_integral_comparisons_on_the_definite_spaces_3", "text_projection_and_the_proportion_spanned", "text_residue_measures_in_the_comparison_of_theta_kernels", "text_residue_measures_in_the_comparison_of_theta_kernels_3", "text_residue_measures_in_the_comparison_of_theta_kernels_5", "text_residue_measures_in_the_comparison_of_theta_kernels_6", "text_spanning_at_the_principal_level", "text_the_constant_term_for_one_plane", "text_the_determinant_polynomials_in_the_exchange", "text_the_dimension_comparison_at_the_principal_level", "text_the_equal_rank_period_and_the_exchange_constant", "text_the_equal_rank_period_and_the_exchange_constant_3", "text_the_exchange_above_the_given_spaces", "text_the_integral_comparison_forms", "text_the_integral_comparison_forms_3", "text_the_norm_at_the_principal_level", "text_the_norm_at_the_principal_level_5", "text_the_rank_one_height_contribution", "text_the_two_energy_estimates"]
uses_definitions: ["conv_asymptotic_regime", "def_common_subtraction_and_r", "def_comparison_scales", "def_cyclotomic_field_and_place_sets", "def_entire_l_function", "def_main_term_and_error_allowance", "def_mean_and_constant_c_q", "def_modulus_prime_and_quadratic_character", "def_prime_power_weights", "def_smoothed_remainder"]
tags: ["grh-manuscript", "sec-opening"]
manuscript_label: "thm:grh"
---

\label{thm:grh}
For every Dirichlet character \(\chi\), every zero of \(L(s,\chi)\)
in \(0<\Re s<1\) lies on \(\Re s=1/2\). In fact,
\(L(s,\chi)\ne 0\) for \(\Re s>1/2\), except that for the principal
character this statement excludes its pole at \(s=1\).

## Proof

*Transcribed from the manuscript text that proves this result (sections/opening.tex lines 398-533); the manuscript has no proof environment for it.*

\subsection{Cancellation of the main term}

Take the tuple from Proposition~\ref{prop:short} and put
\(h=H-m\mathcal R+\mathcal B_{\mathrm{cov}}\). Apply Proposition~\ref{prop:long} with \(V_{\mathrm{up}}=nh\).
Independence gives \(n\le D\), and \eqref{eq:crude-main} gives
\(-h\le b^2 x^{99}\). Hence the cost of the dimensions missing from the
tuple is bounded also when \(h<0\):
\[
nh=Dh+(D-n)(-h)\le Dh+4D x^{99}.
\]
Together with the index bound this gives
\[
D(H-3\mathcal B_{\mathrm{cov}})\le
D(H-m\mathcal R+\mathcal B_{\mathrm{cov}})+4Dx^{99}
+10D\log(1+b^2)\calB.
\]
In particular
\begin{equation}\label{eq:star-reduction}
m\mathcal R\le4\mathcal B_{\mathrm{cov}}+4x^{99}+10\log(1+b^2)\calB
\le fa(\log b)^5
\end{equation}
for sufficiently large \(x\) at the scales \eqref{eq:scales-exact}.
For the last inequality, divide by \(\mathcal B_{\mathrm{cov}}\). Since
\(a\ge xb=x\exp(x^\varepsilon)\) and \(f\ge1\), \(x^{99}/\mathcal B_{\mathrm{cov}}\)
tends to zero. The ratio \(\log(1+b^2)/\log b\) tends to \(2\).
The resulting bounded expression is eventually at most \(\log b\).
This calculation uses the sign of neither \(\mathcal R\) nor \(H\).

The short family involves a single rational scaling at all
places. The rank estimate in Section~\ref{sec:spanning} and
the divisibility estimates in Section~\ref{sec:short-comparison}
enter on its unscaled and scaled images respectively.

Section~\ref{sec:lower-volume} derives the lower comparison from
the finite denominator bound and the theta comparisons. The two
integral tests there charge the index on the original tuple once
in each argument of a single Gram pairing.

\subsection{The estimate at the second scale}

The normalization of \(R_q\) matters here. Let
\(E_q(t)=\sum_{n\le t}\lambda_q(n)-t/\varphi(q)\).
For fixed \(q,d\) and every \(J>0\), the prime number theorem
in progressions gives
\begin{equation}\label{eq:pnt-error}
E_q(t)=O_{q,d,J}\!\left(t(\log t)^{-J}\right).
\end{equation}
Indeed, apply Siegel--Walfisz \cite[Corollary~11.19]{MV} to the
unit classes modulo \(qd\), which is fixed. The class modulo \(q\)
is \(1\). On units modulo \(d\), the sum of the weights
\(1-(a/d)\) is \(d-1\), yielding the main term
\(t/\varphi(q)\) by the Chinese remainder theorem. The prime powers
of \(d\) contribute \(O(\log t)\). Prime powers of a prime dividing
\(q\) do not lie in the class \(1\bmod q\). For \(q=1\) the same
argument uses just the classes modulo \(d\).

Integrating \(\int_n^y t^{-2}\,dt=1/n-1/y\) term by term yields
\[
R_q(y)=\int_1^y E_q(t)\frac{dt}{t^2}-c_q.
\]
For \(\Re s>1\), character orthogonality and the Euler products
give
\[
G_q(s)=\sum_{n\ge1}\lambda_q(n)n^{-s}
-\frac{s}{\varphi(q)(s-1)}
=s\int_1^\infty E_q(t)t^{-s-1}\,dt .
\]
The subtraction accounts for the single principal character:
\(\psi\chi_d\) is nonprincipal for each \(\psi\bmod q\).
For real \(s\downarrow1\), \eqref{eq:pnt-error} with \(J>1\)
gives an integrable majorant for the integral. Thus
\(G_q(1)=\int_1^\infty E_q(t)t^{-2}\,dt\) is real and equals
\(c_q\). Taking \(J=B_0'+1\) for \(B_0'>0\), we obtain
\begin{equation}\label{eq:pnt-smoothed}
|R_q(y)|=\left|\int_y^\infty E_q(t)\frac{dt}{t^2}\right|
=O_{q,d,B_0'}\!\bigl((\log y)^{-B_0'}\bigr).
\end{equation}

Solve \eqref{eq:distribution} for \(R_{q_0}(x)\), using
\eqref{eq:star-reduction} and \(f=\varphi(q_0)|A|\).
At the same \(x_1\) in Proposition~\ref{prop:data} this gives
\begin{align*}
R_{q_0}(x)
&\le \frac{\varphi(q_0)(\log b)^6}{m}
+|R_{q_0}(x_1)|+(\log b)|R_1(x_1)|\\
&\le \varphi(q_0)x^{-1/2+6\varepsilon}
+O_{q_0,d,\varepsilon}(x^{-2}).
\end{align*}
For the last line choose \(B_0'\varepsilon/6\ge3\) in
\eqref{eq:pnt-smoothed}; \(\log x_1=x^{\varepsilon/6}\)
and \(\log b=x^\varepsilon\). Both remainders before the factor
\(\log b\) have size \(O(x^{-3})\). The bound is obtained for
each fixed \(d\) of the required class and all sufficiently large
real \(x\). Uniformity in \(d\) is unnecessary.

\subsection{Passage to all characters}

Let \(\chi\) be a character modulo \(q\ge1\), and put
\(q_0=18480q\). Induce \(\chi\) to a character \(\psi\bmod q_0\).
Their Euler products differ by the factors
\(1-\chi(p)p^{-s}\) for \(p\mid q_0\), \(p\nmid q\).
Each is nonzero in \(\Re s>0\), since
\(|\chi(p)p^{-s}|<1\) there. The equality of the products
extends meromorphically from \(\Re s>1\).
If \(\Re\rho>1/2\), take
\[
1/2<\beta<\min\{1,\Re\rho\},\qquad
0<\varepsilon<\min\{1/100,(\beta-1/2)/6\}.
\]
The bound at the second scale gives \(R_{q_0}(x)\le x^{\beta-1}\)
eventually for every prime \(d\equiv q_0/2-1\bmod q_0\).
Apply Proposition~\ref{prop:zeros} with this residue class.
It excludes zeros of \(L^\natural(s,\psi)\) at \(\rho\).
If \(\rho=1\) and the original character is principal, \(L\)
has a pole as specified in the statement. At all other points in
question, \(L(\rho,\chi)\ne0\) by the comparison of Euler factors.

For a primitive character of conductor \(q'\), the completed
function in the strip \(0<\Re s<1\) is
\[
(q'/\pi)^{(s+a_\chi)/2}\,
\Gamma((s+a_\chi)/2)\,L(s,\chi),
\qquad (-1)^{a_\chi}=\chi(-1),\quad a_\chi\in\{0,1\}.
\]
The completion has the same zeros as \(L\) in this strip and
the functional equation reflects a zero at \(\rho\) to a zero of
the completion for \(\overline\chi\) at \(1-\rho\).
The reflecting equation is valid also for the trivial primitive
character of conductor \(1\), with the poles of the completed
zeta function outside the open strip. The half-plane result
therefore rules out zeros on the left of \(\Re s=1/2\)
in the strip. For an imprimitive character the Euler factors
relating it to its primitive inducer are again nonzero throughout
the open strip. This proves Theorem~\ref{thm:grh} from
Propositions~\ref{prop:data}--\ref{prop:zeros}.
