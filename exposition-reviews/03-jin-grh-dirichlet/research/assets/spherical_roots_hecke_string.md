---
type: lemma
title: "Spherical roots"
status: draft
source:
  kind: "original"
  location: "sections/denominators.tex, lines 193-197 (\\label{lem:denominator-hecke-string})"
depends_on: []
uses_definitions: ["assumption_galois_columns", "assumption_galois_rows", "assumption_galois_spherical_places", "def_split_tests"]
tags: ["grh-manuscript", "sec-denominators"]
manuscript_label: "lem:denominator-hecke-string"
---

\label{lem:denominator-hecke-string}
At a split spherical place \(w\nmid\ell\), if the normalized
Frobenius has eigenvalue \(1\), the monic Hecke polynomial
has roots \(a_w(Nw)^i\) for \(0\le i<t_{\rm in}\).

## Proof

*Transcribed from the proof environment, sections/denominators.tex lines 199-214.*

The annihilating-polynomial condition of
Section~\ref{sec:fit-galois} gives the root \(a_w\), with
\(|a_w|^2=(Nw)^{r_{\rm in}}\).
On dividing the roots by \((Nw)^{(r_{\rm in}+t_{\rm in}-1)/2}\),
this root has absolute value \((Nw)^{-(t_{\rm in}-1)/2}\).
In the spherical unitary classification
\cite[Theorem~3.2]{TadicSpherical}, a segment is centered at
zero or shifted by a number strictly between \(0\) and \(1/2\)
in absolute value. Its absolute-value exponents are spaced
by one. A shifted segment contains no half-integer exponent.
The unshifted segment containing the displayed root therefore
also contains the exponent \((t_{\rm in}-1)/2\) and every
intermediate step, with the same unitary factor. Restoring
the scale gives all the stated roots.
