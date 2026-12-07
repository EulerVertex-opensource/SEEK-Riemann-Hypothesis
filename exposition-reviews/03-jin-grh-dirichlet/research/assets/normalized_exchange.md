---
type: theorem
title: "Normalized exchange"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange.tex, lines 239-269 (\\label{thm:comparison-normalized-exchange})"
depends_on: ["text_the_equal_rank_period_and_the_exchange_constant", "text_the_equal_rank_period_and_the_exchange_constant_3"]
uses_definitions: ["def_angular_character_upsilon", "def_residue_characters_and_lift_characters"]
tags: ["grh-manuscript", "sec-comparison-exchange"]
manuscript_label: "thm:comparison-normalized-exchange"
---

\label{thm:comparison-normalized-exchange}
Let \(W,V,U\) be rational sign forms of ranks \(N,a,b\), with
\(N=a+b\), \(a=b+2d\), \(d\ge0\), and use the adapted
unimodular finite frames. Suppose the negative index \(q\)
of \(W\) is the sum of those of \(V\) and \(U\), and
\(N\ge2q+2\). Let \(\nu\) have weight at least \(N/2-q\)
and tame support equal to the nonempty set \(S\) underlying
\(\mathfrak m\).
Set \(\alpha=\nu^{-1}\upsilon_1^{N/2}\).
For every fixed rapid real datum \(v\) on
\(\operatorname{Hom}(U,W)\), there exist a rapid real datum \(x\)
on \(\operatorname{Hom}(W,V)\) and
a positive real \(C\), both independent of the tame character
and modulus for the prescribed weights, with
\begin{equation}\label{eq:comparison-normalized-global-exchange}
\begin{split}
\int_{[U(V)]}\mathcal K^{W,V}_{\alpha,1}[\Phi,x](g,h)\,dh
&= c_{\nu,\mathfrak m}
\int_{[U(U)]}\mathcal K^{U,W}_{\alpha,\alpha}
[\Psi,v](h,g)\,dh,\\
|c_{\nu,\mathfrak m}|^2&=C\Pi_S(\nu,d).
\end{split}
\end{equation}
The functions \(\Phi,\Psi\) are partners for the tame
character of \(\nu\), extended by zero from the integral
matrices at \(S\). The finite part of the Weil vector is the
vacuum away from the indicated test. In particular, the
integrals in \eqref{eq:comparison-normalized-global-exchange}
are quotient integrals in the measures of
Section~\ref{sec:hermitian-spaces}.

## Proof

*Transcribed from the proof environment, sections/comparison-exchange.tex lines 271-277.*

Take \(W_0=W\) in \eqref{eq:exchange-implicit-constant}.
The parameter \(k=N/2-q\) is positive and the required
weight condition is \(\mu_\tau\ge k\).
The fixed positive value of \(R_\nu\) in
Section~\ref{sec:exchange-equal-rank} gives \(C=R_\nu/D_0\).
