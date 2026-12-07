---
type: lemma
title: "Distribution identity for the prime-power sum"
status: draft
source:
  kind: "original"
  location: "sections/opening.tex, lines 142-148 (\\label{lem:distribution})"
depends_on: ["primes_dividing_n1_split_in_k"]
uses_definitions: ["def_common_subtraction_and_r", "def_comparison_scales", "def_cyclotomic_field_and_place_sets", "def_mean_and_constant_c_q", "def_modulus_prime_and_quadratic_character", "def_nominal_order_and_labels", "def_prime_power_sum_p", "def_prime_power_weights", "def_smoothed_remainder"]
tags: ["grh-manuscript", "sec-opening"]
manuscript_label: "lem:distribution"
---

\label{lem:distribution}
With the prime-power weights just defined, one has
\begin{equation}\label{eq:distribution}
\mathcal R=a\left\{|B|\bigl(R_{q_0}(x)-R_{q_0}(x_1)\bigr)
+|A|R_1(x_1)\right\}.
\end{equation}

## Proof

*Transcribed from the proof environment, sections/opening.tex lines 149-172.*

For each contributing \(n\), multiplication by \([-n]\) sends
\(A\) bijectively onto the residue class of \(-n\) above \(q_0\).
There are \(|B|\) choices of \(\tau\in A\) for which
\([-n]\tau\) belongs to \(B\) when \(n\equiv1\bmod q_0\), and
zero choices otherwise. For \(y=x,x_1\),
\((a/n-a/y)_+=a(1/n-1/y)\) if \(n\le y\), with zero
contribution if \(n>y\). The cut at \(a\) can be discarded for both
weights because \(x\le x_1\le b\le a\).
It follows that
\begin{align*}
a^{-1}\sum_{\tau\in A}P(a,\tau)
&= |A|\sum_{n\le x_1}\lambda_1(n)(1/n-1/x_1)\\
&\quad+|B|\sum_{n\le x}\lambda_{q_0}(n)(1/n-1/x)\\
&\quad-|B|\sum_{n\le x_1}\lambda_{q_0}(n)(1/n-1/x_1).
\end{align*}
The logarithmic and constant terms on the right are
\[
|A|(\log x_1+c_1)+
|B|\frac{\log x-\log x_1}{\varphi(q_0)}.
\]
They equal \(|A|P_*/a\), by the definition of \(w\) and
\(f=|A|\varphi(q_0)\).
