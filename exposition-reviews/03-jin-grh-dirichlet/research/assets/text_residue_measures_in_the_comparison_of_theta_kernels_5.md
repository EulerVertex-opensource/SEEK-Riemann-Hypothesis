---
type: proposition
title: "Residue measures in the comparison of theta kernels (part 5)"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange.tex, lines 177-202 (running text of the manuscript)"
depends_on: []
uses_definitions: []
tags: ["grh-manuscript", "sec-comparison-exchange"]
---

The assertions established in this passage of the running text (`sections/comparison-exchange.tex, lines 177-202 (running text of the manuscript)`, under the heading “Residue measures in the comparison of theta kernels (part 5)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/comparison-exchange.tex, lines 177-202 (running text of the manuscript).*

For the additive Fourier comparison over a residue field \(k\),
let \(\psi\) be nontrivial and let \(\chi\ne1\) on \(k^\times\).
The matrix Gauss sum in size \(b\) is
\[
\mathcal G(T)=\sum_{D\in M_b(k)}
\chi^{-1}(\det D)\psi(\tr(TD)).
\]
For singular \(T\), choose \(u\in\mathrm{GL}_b(k)\) that is
the identity on a complement of a line in \(\ker T\) and
scales that line by an element on which \(\chi\) is nontrivial.
Then \(Tu=T\), and changing \(D\) to \(uD\) multiplies the
sum by \(\chi^{-1}(\det u)\). This forces \(\mathcal G(T)=0\).
For invertible \(T\), the substitution \(D=T^{-1}D'\) gives
\(\mathcal G(T)=\chi(\det T)\mathcal G(1)\).
Parseval for the additive matrix group now gives
\[
|\mathrm{GL}_b(k)|\,|\mathcal G(1)|^2
= |k|^{b^2}|\mathrm{GL}_b(k)|.
\]
Thus the Fourier transform has exact support on the invertible
indices, and \(|\mathcal G(1)|^2=|k|^{b^2}\) in the unnormalized
sum. Over a product of residue fields the computation applies
to every factor, so a single singular factor makes the transform
zero.
