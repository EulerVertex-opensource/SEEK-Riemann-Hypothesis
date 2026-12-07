---
type: proposition
title: "A reproducing function with a real peak"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 379-384 (\\label{prop:real-peak-supplier})"
depends_on: ["text_bessel_integrals_at_the_real_places"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "prop:real-peak-supplier"
---

\label{prop:real-peak-supplier}
For the indicated real parameter and compact type there is
a reproducing \(Y\) with \(\sigma(x)\le b^{5n}\), \(Y(x)\ne0\),
and the estimates used in Lemma~\ref{lem:real-cutoff}, with
\(\eta=8r^2+1+60(r+k)^2\).

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 386-421.*

In the graph Haar measure \(ds=du\,dh\) put
\[
Y(y)=\int_{\mathsf U H_0}\psi_0(x^{-1}sy)
e^{-\phi(s)}\operatorname{Sym}^{a}(h_s)^{-1}v_0\,ds .
\]
Right translation of \(ds\) gives the prescribed transformation
law. The norm is bounded by the integral of the absolute value
of the scalar coefficient, and its pairing at \(x\) with \(v_0\)
is \(\int\vartheta\).
For completeness, if \(\|x^{-1}sy\|\le u\) has a solution
\(s_0\), right translation by \(s_0^{-1}\) moves the set
into \(\|g_s\|\le u^2\). The volume estimate just proved
therefore bounds its volume by \(5^{2r^2}u^{8r^2}\mathfrak b\).
Layer integration with \(M=8r^2+1\) gives, uniformly in \(y\),
\(\int(2/\|x^{-1}sy\|)^M\,ds\le16^M\mathfrak b
\le b^M\beta^{20R_*}\|Y(x)\|\).
The decay estimate for exponent \(M\) gives absolute convergence,
uniformly in \(y\). On compact sets of \(y\), use the same decay
with the bound \(\|x^{-1}sy\|^{-1}\le
\|y^{-1}x\|\|g_s\|^{-1}\) to deduce continuity by dominated
convergence. The uniform bound also justifies interchanging
the defining integral with convolution by the integrable
coefficient \(d\psi_0\). Specifically Schur orthogonality of
the unit vector gives
\[
d\int_G\psi_0(t^{-1})\psi_0(ut)\,dt=\psi_0(u).
\]
Use \(u=x^{-1}sy\) in the inner integral to get
\(Y*(d\psi_0)=Y\). Also \(2M+j\le500r^3+A\) for
\(j=0,3r^3f\), so both decay exponents follow from
\eqref{eq:real-coefficient-decay}.
The inequalities
\(\eta+99r^2\le r^3\) and \(b\ge2000\) follow in the
standing rank range.
