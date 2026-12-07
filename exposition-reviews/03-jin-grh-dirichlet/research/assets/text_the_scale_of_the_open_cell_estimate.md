---
type: proposition
title: "The scale of the open-cell estimate"
status: draft
source:
  kind: "original"
  location: "sections/sieve.tex, lines 1003-1090 (running text of the manuscript)"
depends_on: ["text_a_weighted_count_of_frequencies", "text_additive_summation_along_the_flag"]
uses_definitions: ["def_automorphic_data", "def_cyclotomic_field_and_place_sets", "def_haar_measures_on_unitary_groups", "def_level_prime_n", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-sieve"]
---

The assertions established in this passage of the running text (`sections/sieve.tex, lines 1003-1090 (running text of the manuscript)`, under the heading “The scale of the open-cell estimate”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/sieve.tex, lines 1003-1090 (running text of the manuscript).*

\subsection{The scale of the open-cell estimate}

Use the frame scales \(l_{v,i}=|\kappa_v|^{2(\varrho-i)}/N\),
\(0\le i\le\varrho\), and put \(n=\varrho+1=m/2\),
\(K_*=k-n^7\), and \(K_h=n^6\). Write
\[
c_{\rm b}=\frac{\prod_{a=1}^k(2\pi^a/(a-1)!)}
{\prod_{a=1}^r(2\pi^a/(a-1)!)}\pi^{(r-k)k}.
\]
For the local estimates with real majorants
\(c_{\rm b} b^{2000 n^9}\ell_{K_*}(|\xi_v|^{-1})\)
and finite majorant \(b^{n^9f}I(\xi_f)^{K_*/2}/D(\xi_f)^6\),
we compute the error in \eqref{eq:iterated-poisson}.
Here \(I\) is the inverse product of local absolute values
and \(D\) is the index of the ideal clearing the finite
denominators. For \(p=(p_a)_{a<i}\) the head weights in use
are the product over \(j<i\) of the real weights
\(\prod_v\ell_{K_h}(|L_{v,j}v(P_j)|^{-1})\) and the finite
weights \(I(P_j)^{K_h/2}\mathbf 1_{P_j\in\OO_E}\), where
\(P_j=\prod_{a\le j}p_a\) and \(L_{v,j}=\prod_{a\le j}l_{v,a}\).

Uniformly in \(v\), \(\log|v(\varpi)|=O(\log x)\).
In fact \(\Phi_{N_1}(z)=\Phi_{R_0}(z^{N_1/R_0})\)
for \(R_0=\operatorname{rad}(N_1)\), and the absolute
values of \(\Phi'_{R_0}\) at its roots are bounded above
and away from zero since \(R_0\) is fixed. Thus
\(\log|\kappa_v|=G+O(\log x)\). The choice of \(N\) gives
\(N^{-1}\le l_{v,i}\le b^{-m/2}\) for large \(x\), using
\(\overline w=(1+o(1))\log b\). In particular \(c_i\ge1\).
At the nonzero frequencies, the inverse absolute value
of the real coefficient of \(v(y)\) is
\(|\kappa_v|l_{v,i}/g\) in the Fourier sum and
\(l_{v,i}/g\) for the unequal pivots. Both are bounded by
\(X_v=|\kappa_v|^{m-1}/(gN)\le1\).
By \(\prod_v|v(\varpi)|=\operatorname{rd}_E^f\) and
\(g\ge b^{20}\),
\[
\sum_v\log X_v=f((m-1)G-\log N-\log g)
\le -mf\overline w-\tfrac{25}{2}f\log b.
\]
Also \(|\log X_v|=O(m\log b)\). Apply
\eqref{eq:weighted-frequency} with \(B_0=1\) and \(x_v=X_v\).
Both the frequency sum and the majorant at a single
unequal-pivot frequency are at most
\(c_{\rm b}^f b^{O(fn^9)}\prod_v X_v^{K_*}\).

The partial products \(P_j\) determine the tuple \(p\).
Dropping all relations between them bounds the head sum
\(H_i\) by a product of \(i\) frequency sums of exponent
\(K_h\). Use \eqref{eq:weighted-frequency} with
\(x_v=L_{v,j}^{-1}\) and \(B_0=\max_v L_{v,j}^{-1}\).
Since \(P_j\) is integral, its denominator index is one.
In each sum \(B_0\le N^i\le b^{30mi}\) gives \(B_0^{6f}\le b^{180fmi}\).
The remaining factors, including \(\prod_v L_{v,j}^{-K_h}\),
are bounded by \(b^{O(fmiK_h+f)}\). As \(i<n=m/2\) and \(K_h=n^6\),
the squared product over \(j<i\) gives \(H_i^2\le b^{O(fn^9)}\).
Since \(c_i\ge1\), take \(\Gamma=b^{O(fn^9)}\) in
\eqref{eq:iterated-poisson}.

For the discrete-series degree
\(d_v=\prod_{a<b}|\lambda_v(a)-\lambda_v(b)|
/\prod_{a=0}^{r-1}a!\) in the compact-dual measure,
the differences in the first \(k-1\) entries contribute
\(\prod_{a=0}^{k-2}a!\). These factorials cancel with
those in \(c_{\rm b}d_v\), leaving \(1/(k-1)!\) and
a nonpositive power of \(\pi\). The differences within
the \(m\) final entries are at most \(mh\), and the
\(m(k-1)\) differences between the two blocks are at most
\(w(v)+O(mh+N_1+k)\). Since \(w(v)\) exceeds every fixed
power of \(x\),
\[
\log(c_{\rm b}^f d_\infty)
\le m(k-1)f\overline w+o(fk\log b),
\qquad d_\infty=\prod_v d_v .
\]
Here the final block contributes \(O(fm^2\log x)\).
Replacing \(k\) by \(K_*\) in \(\prod_v X_v^k\) costs
\(O(fmn^7\log b)=o(fk\log b)\). The head and majorant
constants contribute \(O(fn^9\log b)=o(fk\log b)\).
Consequently the error factor in \eqref{eq:iterated-poisson},
after division by \(\prod_{a\le i}c_a\) and multiplication
by \(d_\infty\), is at most \(b^{-(25/2-o(1))fk}\).
For large \(x\) this is at most \(b^{-6kf-10}\).
The conclusion uses the local kernel bounds and the degree
formula in the stated measure.
