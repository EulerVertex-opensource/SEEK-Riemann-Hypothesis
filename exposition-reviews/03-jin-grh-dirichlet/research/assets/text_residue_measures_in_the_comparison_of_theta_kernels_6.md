---
type: proposition
title: "Residue measures in the comparison of theta kernels (part 6)"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange.tex, lines 204-234 (running text of the manuscript)"
depends_on: []
uses_definitions: ["conv_measures_and_lift_normalization", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-comparison-exchange"]
---

The assertions established in this passage of the running text (`sections/comparison-exchange.tex, lines 204-234 (running text of the manuscript)`, under the heading “Residue measures in the comparison of theta kernels (part 6)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/comparison-exchange.tex, lines 204-234 (running text of the manuscript).*

The constant for a change by one hyperbolic plane involves the
following finite normalization. With \(k_w\) the residue field,
\(q_w=Nw\), \(\chi_w\) a nontrivial multiplicative character of
\(k_w^\times\), and \(\psi_w\) a nontrivial additive character
of \(k_w\), put
\[
g_w=q_w^{-1}\sum_{a\in k_w^\times}\chi_w(a)^{-1}\psi_w(a).
\]
The size-one case of the matrix Gauss sum above gives squared
modulus \(q_w\) for the unnormalized sum. With the original integer
lattice of volume one, each residue class has mass \(q_w^{-1}\),
so \(|g_w|^2=q_w^{-1}\). The product over \(S\) has squared
modulus \(\prod_{w\in S}q_w^{-1}\). At an
integer \(z\ge1\) the shift of the finite idelic argument to
valuation \(-1\) at one place of each split pair multiplies the
squared modulus of its norm power by \(\prod_{w\in S}q_w^{2z}\).
The finite Mellin factor accompanying a one-plane constant term
has squared magnitude, up to the fixed Haar and vacuum factors,
\[
\left(\prod_{w\in S}q_w\right)^{2z-1}|L^S(z,\nu)|^2
=\frac{\Pi_S(\nu,z)}{\Pi_S(\nu,z-1)}.
\]
For \(e\in\Z\), take \(z=e+1\) if \(e\ge0\), and \(z=-e\) if \(e<0\).
In either case the displayed quotient is
\(\Pi_S(\nu,e+1)/\Pi_S(\nu,e)\). The cone integral at infinity
and the determination of its real vector enter separately from
this finite calculation.

In the next three subsections the tame support \(S\) is nonempty.
