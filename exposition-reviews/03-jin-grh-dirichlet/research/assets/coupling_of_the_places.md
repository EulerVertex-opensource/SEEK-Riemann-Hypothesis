---
type: lemma
title: "Coupling of the places"
status: draft
source:
  kind: "original"
  location: "sections/derivatives.tex, lines 352-381 (\\label{lem:coupling})"
depends_on: ["text_coupling_the_places"]
uses_definitions: ["def_cyclotomic_field_and_place_sets"]
tags: ["grh-manuscript", "sec-derivatives"]
manuscript_label: "lem:coupling"
---

\label{lem:coupling}
In \(R/(\pi)\), for \(j\) odd in the inert case and \(j\ge0\)
in the ramified case, one has
\begin{equation}\label{eq:frame-coupling}
\sum_a z_{v,a}^{p^j}z_{v',a}
=\beta^{p^j+1}M\,\mathbf 1_{v'=[-p^j]v}.
\end{equation}
Suppose \(S,\psi\in R[[X]]\) vanish at zero and satisfy
\[
S-S^{p^e}\equiv X,\qquad
\psi\equiv u_0X^2+u_1S^{p+1}+u_2S^{p+p^e}\pmod{\pi},
\]
where \(u_0=0\) and \(u_1\in R^\times\) in the inert case.
For finitely many indices \(c\) write
\(L_{a,c}(X)=\sum_v z_{v,a}X_{v,c}\) and
\(\Psi(X)=\sum_{a,c}\psi(L_{a,c}(X))\).
Let \(Z_{v,c}\) be power series over \(R\) with zero constant
term and \(B\ge1\). Suppose the relations
\begin{equation}\label{eq:null-couplings}
\sum_{v,c}Z_{v,c}^{p^j}Z_{[-p^j]v,c}=0
\end{equation}
hold modulo \(\pi\) and terms of degree \(>B\), for the
indicated exponents with \(p^j\le B\).
If \(v_p(\kappa)=1/(p-1)-\nu\), then
\(\exp(\kappa\Psi(Z))\) is integral through degree \(B\).
For inert \(p\) and unit \(\beta\), the reduction of
\(\partial_{X_{v',c}}\Psi\) modulo the maximal ideal of
\(R\) has nonzero coefficients precisely at
\(X_{v,c}^{p^j}\) for \(j\) odd and \(v'=[-p^j]v\).

## Proof

*Transcribed from the proof environment, sections/derivatives.tex lines 383-432.*

On \(\overline{v(u_a)}\), applying Frobenius \(j\) times
amounts modulo \(\pi\) to applying the embedding
\([-p^j]v\) to \(u_a\). On the cyclotomic generator
this is the identity \((\zeta^{-s})^{p^j}
=\zeta^{-sp^j}\) for the class \(s=v\).
On \(\OO_K\), Frobenius is conjugation modulo \(p\)
when \(p\) is inert, so its odd powers cancel the conjugation.
When \(p=d\), conjugation is already trivial modulo \(\pi\)
on \(\OO_K\), whose image is the prime field. The two
identities extend to \(\OO_K[\zeta]\) and to the denominators
\(N_1\), which are units. The frame pairing gives
\eqref{eq:frame-coupling}.

In the truncated ring of characteristic \(p\) the series of
positive order are nilpotent. With \(L=L_{a,c}(Z)\) one has
\(S(L)=\sum_{i\ge0}L^{p^{ei}}\) there, by iterating
\(S(L)-S(L)^{p^e}=L\). This sum is finite in the truncated
ring. By \eqref{eq:frame-coupling} and \eqref{eq:null-couplings},
\(\sum_{a,c}L_{a,c}(Z)^{p^j+1}=0\) for every indicated \(j\);
for larger \(j\) the terms have degree \(>B\).
In \(\sum_{a,c}S(L_{a,c}(Z))^{p+1}\), each term with
Frobenius exponents \(b,b'\) is a Frobenius power of
\(\sum_{a,c} L_{a,c}(Z)^{p^{|b-b'|}+1}\).
Here \(b-b'\) is odd if \(e=2\), because the two exponents
come from \(ei+1\) and \(ei'\). In the expression with
power \(p+p^e\) the two exponents are \(ei+1\) and
\(ei'+e\), with the same parity property. Both sums vanish.
When \(e=1\), the expression with power \(2\) vanishes by
the \(j=0\) relation; when \(e=2\) its coefficient \(u_0\)
is zero. Thus the coefficients of \(\Psi(Z)\) through
degree \(B\) belong to \(\pi R\). In degree at most \(B\)
the \(n\)-th exponential term has valuation at least
\(n/(p-1)-v_p(n!)\ge0\), since \(\kappa\pi\) has valuation
\(1/(p-1)\). Only finitely many terms contribute
to each degree.

In the inert case, differentiation after reduction to the
residue field kills \(u_2 S^{p+p^2}\), and \(S'=1\) follows
from \(S-S^{p^2}=X\). The derivative is consequently
\[
u_1\sum_a z_{v',a}S(L_{a,c}(X))^p
=u_1\sum_{\substack{j\ge1,\ j\ {\rm odd}\\v\in\Phi}}
\left(\sum_a z_{v',a}z_{v,a}^{p^j}\right)X_{v,c}^{p^j}.
\]
The monomials here are distinct. The coefficient for
\(v'=[-p^j]v\) is a unit by \eqref{eq:frame-coupling},
since \(\beta,u_1,M\) are units. All other coefficients
are zero.
