---
type: proposition
title: "Loss at the original row (part 3)"
status: draft
source:
  kind: "original"
  location: "sections/denominators.tex, lines 103-175 (running text of the manuscript)"
depends_on: ["graph_of_the_relations"]
uses_definitions: ["conv_ell_adic_normalization"]
tags: ["grh-manuscript", "sec-denominators"]
---

The assertions established in this passage of the running text (`sections/denominators.tex, lines 103-175 (running text of the manuscript)`, under the heading “Loss at the original row (part 3)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

If \(S_v\) is the space of the restrictions of tested row
cocycles, pairing with the quotient of \(A_v^\dagger\)
by the reduction of \(H_v\) now yields
\begin{equation}\label{eq:local-loss}
\length_O(S_v/(S_v\cap A_v))
\le \length_O\bigl(Z_f(T^\dagger)/H_v\bigr).
\end{equation}
Indeed, the left quotient injects into the character dual of that
finite quotient of \(A_v^\dagger\), whose order divides the
index of \(H_v\) in \(Z_f(T^\dagger)\).
The cup with roots of unity can be computed either in the
finite module or in \(\overline{E}_v^\times\), by the Kummer
sequence and Hilbert 90. This is the length estimate in the
row coordinates themselves.

## Proof

*Transcribed verbatim: sections/denominators.tex, lines 103-175 (running text of the manuscript).*

Let \(A_v(T)\) be the reduction of \(Z_f(T)\) modulo \(a\).
It is also the space cut out by the reductions of the finite-support
linear relations on \(Z_f(T)\). Indeed \(Z_f(T)\) is saturated among
\(T\)-valued functions, since the finite condition is rational.
It has finite rational dimension by Bloch--Kato. Evaluations at
finitely many coordinates embed it in a finite free \(O\)-module,
so it is finite free. The reductions of a basis are independent
by saturation, hence a finite coordinate minor of that basis is
a unit. The coordinates of this minor recover the coefficients of
any linear combination. Expressing all the other coordinates by
these coefficients gives the asserted relations before and after
reduction.

There is a finite local length estimate with no change of lattice.
Let \(\mathcal C_v\) be the class of lattices with the column
period, weight and inertial-polynomial bounds at \(v\). It contains
the column matrix summands and the block \(T\). It is closed under
finite sums and sublattices of these sums: each period splitting
is checked on the rational representations, the Hodge--Tate
jumps of a subrepresentation are among the original jumps,
and the inertial annihilating polynomials restrict. Let
\(H_v\subset Z_f(T^\dagger)\) consist of the cocycles whose reduced
cups with the finite cocycles in this class vanish. For each
power \(a\) of \(\ell\) the test uses every pairing
\(p\colon Y\otimes T^\dagger\to O(1)\) for which \(a^{-1}dp\)
is integral and crystalline.
To get such a pairing from Lemma~\ref{lem:graph}, lift
\(Y\to T/aT\) to an \(O\)-linear map \(p_0\colon Y\to T\), and set
\(p(y,t')=t'(p_0(y))\). Then \(a^{-1}dp\) is integral by
equivariance modulo \(a\), and it is a rational coboundary.
The reduction of every tested row cocycle therefore pairs to zero
with the reduction of \(H_v\).

To identify the annihilator, put \(q=|T/aT|\) and
\(d_v=[E_v:\Q_\ell]\). Composing the \(O(1)\)-valued pairing with
a generator of \(\operatorname{Hom}_{\Z_\ell}(O,\Z_\ell)\) over \(O\)
identifies the two finite coefficient modules as Tate duals.
The generator exists because the inverse different is a fractional
ideal in a discrete valuation ring. The rational finite classes
are exact annihilators and have dimensions
\(\dim H^0+\dim D_{\mathrm{dR}}/F^0\)
\cite[Proposition~3.8 and Corollary~3.8.4]{BlochKato}.
Their integral cups vanish since \(H^2(E_v,\Z_\ell(1))\) is
torsion-free. Adding the ranks of the coboundaries to the two
dimension formulas gives \( (2+d_v)\operatorname{rank}_{\Z_\ell}T\).
It follows by saturation that
\[
|A_v(T)|\,|A_v(T^\dagger)|=q^{2+d_v}
=|Z^1(E_v,T/aT)|\,|B^1(E_v,T^\dagger/aT^\dagger)|.
\]
The second equality is the local Euler characteristic
and Tate duality \cite[Chapter~I, Corollary~2.3 and Theorem~2.8]{MilneADT}.
In fact \(|Z^1(E_v,T/aT)|=q^{1+d_v}|H^0(E_v,T^\dagger/aT^\dagger)|\).
Both finite subgroups \(A_v\) contain their coboundaries, so this
order identity and the perfect pairing on \(H^1\) identify
\(A_v(T)\) as the annihilator of \(A_v(T^\dagger)\) on cocycles.

If \(S_v\) is the space of the restrictions of tested row
cocycles, pairing with the quotient of \(A_v^\dagger\)
by the reduction of \(H_v\) now yields
\begin{equation}\label{eq:local-loss}
\length_O(S_v/(S_v\cap A_v))
\le \length_O\bigl(Z_f(T^\dagger)/H_v\bigr).
\end{equation}
Indeed, the left quotient injects into the character dual of that
finite quotient of \(A_v^\dagger\), whose order divides the
index of \(H_v\) in \(Z_f(T^\dagger)\).
The cup with roots of unity can be computed either in the
finite module or in \(\overline{E}_v^\times\), by the Kummer
sequence and Hilbert 90. This is the length estimate in the
row coordinates themselves.
