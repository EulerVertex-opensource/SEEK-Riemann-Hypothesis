---
type: proposition
title: "An archimedean convolution (corollary)"
status: draft
source:
  kind: "original"
  location: "sections/comparison-rallis.tex, lines 434-453 (\\label{lem:comparison-rallis-real-convolution})"
depends_on: ["auxiliary_lift_at_original_level"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-comparison-rallis"]
manuscript_label: "lem:comparison-rallis-real-convolution"
---

Use the field and unimodular finite frames of
Section~\ref{sec:hermitian-spaces}.\label{lem:comparison-rallis-real-convolution}
For unitary spaces of ranks
\(r,n\) with \(n>2r\) and a receiver of global Witt index
\(w<n-r\), let \(f=v\otimes F\).
Assume either the source is definite or the receiver is
definite and the finite test is supported on primitive
matrices at a marked split place. Suppose the test is vacuum
off \(S\cup\bar S\). On the subgroup integral off
\(S\cup\bar S\), let its finite matrix coefficient be a nonzero
constant times the indicator of a compact open subgroup \(J\).
If a rapidly decreasing source form \(y\) invariant by \(J\)
has zero lift by \(f\), and
\(k(x)=\langle v,\omega_\infty(x,1)v\rangle\) is integrable, then
\[
\int k(x)y(gx)\,dx=0
\]
at every source point \(g\).

## Proof

*Transcribed from the proof environment, sections/comparison-rallis.tex lines 455-488.*

The graph unfolding of \eqref{eq:rallis-comparison-doubling}
uses either the support at the marked split place or
anisotropy of the definite source. In the latter case
projection of an isotropic graph to the second source is
injective because its kernel would be an isotropic
subspace of the first. For the definite source, take compact representatives
of the quotient. The translates of the doubled datum have common compact finite
support and bounded real Schwartz seminorms. In the rational
Schr\"odinger model, a nonnegative Schwartz majorant uses the
indicator of the common compact open support at finite places and a
smooth partition on dyadic annuli weighted by the rapidly decreasing
suprema at infinity. The receiver acts by linear substitutions and
unit-modulus multipliers. The theta sum of the majorant therefore
bounds the sum of absolute values uniformly over the source
representatives and is integrable on the receiver quotient by
\cite[\S51, Proposition~8]{WeilSiegel}, since \(n-w>r\).

Take \(y'\) rapidly decreasing. The mixed coefficient in each finite
cutoff is the original coefficient times the indicator of integrality
at the selected places. By absolute integrability of the graph
integrand, dominated convergence exhausts the places off \(S\cup\bar S\).
The remaining finite integral has mass \(c\,\vol(J)\), with \(c\ne0\)
the constant on \(J\). Finite translations on \(J\) fix \(y\) and
commute with the real ones, giving \(c\,\vol(J)\) times the Petersson
product of \(y'\) with the convolution.
The convolution belongs to \(L^2\), since it is an integral
of translates by the integrable coefficient \(k\).
Rapid test forms are dense in \(L^2\) of the source quotient.
It follows that the convolution vanishes almost everywhere.
It is continuous by boundedness of \(y\) and dominated
convergence in the convolution. Positivity of Haar measure
on open subsets gives the pointwise equality.
