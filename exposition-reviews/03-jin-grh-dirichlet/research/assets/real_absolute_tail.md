---
type: proposition
title: "Absolute convergence and tail of the unfolding (corollary)"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 628-636 (\\label{cor:real-absolute-tail})"
depends_on: ["real_cutoff_estimates", "real_near_packing", "text_bessel_integrals_at_the_real_places_5"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "cor:real-absolute-tail"
---

\label{cor:real-absolute-tail}
For fixed \(c,s\) the sum in the unfolding formula
\eqref{eq:unfold} is absolutely convergent. For any stable set of
rational terms the sum over \(c'\) of the integrals of the norms
of the differences between the full and cut kernels is at most
\(\nu b^{-k^3 f}/2\). The same bound holds with any measurable
nonnegative weight on the real points and rational terms whose
sum over each left-right class-unipotent orbit is one.

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 638-665.*

Write \(A_v,\mu_v\) for \eqref{eq:real-majorant} at \(v\).
For fixed \(y\), apply \eqref{eq:real-near-packing} after inserting
right translations by \(t=(t_v)\) of law \(\prod_v\mu_v\). If a
term contributes, its relative point translated by \(t\) is in
the cut, and a right class-unipotent representative puts it in
the frame box by \eqref{eq:real-frame-indicator}. The frame
dimension is at most \(2rnf\). Tonelli and the second inequality
in \eqref{eq:real-majorant} give
\[
\sum_{c',\gamma}\beta_{c'}(\gamma^{-1}y)
\prod_v A_v((\gamma^{-1}y)_v)
\le b^{12rn^3f}\prod_v\mu_v(G).
\]
Multiply by \(\beta_c(y)\prod_v A_v(y_v)\) and use
\eqref{eq:real-class-unfold}. The integrated majorant is at most
\(\nu b^{(12rn^3+2r^3)f}\prod_v|I_v|\).
On a nonzero kernel difference some local full and cut factors
differ, so the integrand has the extra factor \(2b^{-3r^3 f}\).
Use \(\prod_v|I_v|\le b^{2kf}\), \(f\ge k\), and \(r\ge20n^2\).
In particular \(r^3-k^3=(2n-1)(r^2+rk+k^2)\ge
20rn^3\), so
\(2b^{(12rn^3+2r^3)f+2kf-3r^3 f}\le b^{-k^3f}/2\).
For a different orbit cutoff, insert its partition identity
under the original integrals, use invariance of the kernel and
of Haar measure, and sum by Tonelli. This proves both equality
of the integrals and the unchanged bound for the difference.
