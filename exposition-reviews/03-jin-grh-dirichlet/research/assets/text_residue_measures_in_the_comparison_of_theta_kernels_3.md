---
type: proposition
title: "Residue measures in the comparison of theta kernels (part 3)"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange.tex, lines 88-135 (running text of the manuscript)"
depends_on: ["complementary_blocks_over_residue_ring"]
uses_definitions: ["def_class_sum_products_and_integral_lattice"]
tags: ["grh-manuscript", "sec-comparison-exchange"]
---

The assertions established in this passage of the running text (`sections/comparison-exchange.tex, lines 88-135 (running text of the manuscript)`, under the heading “Residue measures in the comparison of theta kernels (part 3)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/comparison-exchange.tex, lines 88-135 (running text of the manuscript).*

Let \(H_0=\mathrm{GL}_b(R_0)\). If
\(\Psi(Y)=\chi^{-1}(\det Y_1)f(\bar Y_2)\), define
\[
\Psi^\flat(Y)=\sum_{k\in H_0}\chi(\det\widetilde k)
\Psi(Y\widetilde k).
\]
The lifts \(\widetilde k\in\mathrm{GL}_b(R)\) exist by lifting
over each local factor and taking the identity at factors not
seen by \(R_0\). The lifts disappear from the character and the
remaining formula is
\(\chi^{-1}(\det Y_1)\sum_{k\in H_0} f(\bar Y_2 k)\).
If \(Y_1\) is invertible, the sum is unchanged on replacing
\(\bar Y_2\) by \(-\overline{Y_2Y_1^{-1}}\).
Consequently the partner of \(\Psi^\flat\) is the function in
Lemma~\ref{lem:exchange-finite-partners} with \(f\) replaced by
\(Z\mapsto\sum_{k\in H_0}f(Zk)\). In the theta integral, the
change from \(\Psi\) to each summand of \(\Psi^\flat\) is right
translation by the integral finite lift of
\(\operatorname{diag}(\widetilde k,1)\), with the inverse determinant
character from the Weil action. Under the class sum for the full
stabilizer of the square factor the terms are equal. Thus an
identity established for this pair and then applied to the
unaveraged test \(\Psi\) carries the factor
\(|\mathrm{GL}_b(R_0)|^{-1}\).

The same finite relation can be written as a kernel. For \(X=x(k)\) and \(Y=y(k)\), put
\[
\mathcal K_\chi(X,Y)=\frac{\chi(\det k)}{|\mathrm{GL}_b(R)|},
\]
and put \(\mathcal K_\chi(X,Y)=0\) when there is no such \(k\).
If \(k'\) gives the same two blocks, \(k^{-1}k'\) has the form
\(\left(\begin{smallmatrix}1&C\\0&1\end{smallmatrix}\right)\).
In particular the determinant in \(\mathcal K_\chi\) is well defined.
For fixed \(X=x(k)\), the possible \(Y\)'s are the bases
\(y(k)h\) of \(\ker X\), with \(h\in\mathrm{GL}_b(R)\).
The determinant of the corresponding \(k\) is multiplied by
\(\det h\). Thus if \(\Psi(Yh)=\chi^{-1}(\det h)\Psi(Y)\),
\begin{equation}\label{eq:comparison-graph-sum}
\sum_Y \mathcal K_\chi(x(k),Y)\Psi(Y)=\chi(\det k)\Psi(y(k)).
\end{equation}
This equality also holds for square blocks of size zero, with
\(\mathrm{GL}_0(R)\) assigned order one. If \(R\) is replaced
by the product of its local quotients, all the support conditions
and the graph sum factor over that product. In particular they
apply over the squared marked modulus as well as over its
square-free quotient.
