---
type: proposition
title: "Taylor witness at small inert primes"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.6, \"Small inert primes\", pp. 65-66"
depends_on: [short_pairs_disjoint, inert_coupling_small_valuation, six_copy_witness_split_inert, integral_frame_with_unit_row, admissible_data_every_scale]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
Assume $p$ inert and $p\le k$, with the integral normalized frame and the unit leading coefficients in the inert coupling computation of Appendix A.3. Then, on the scales of Theorem 3.1 and for all sufficiently large $x$, every prescribed multidegree $\ell$ has a twelve-copy witness of valuation at most $S_p+\sum_\tau v(B_\tau)-V(\ell)$, uniformly in the small inert primes.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For each start take $j_\tau=\lfloor\ell_\tau/p^e\rfloor$ copies of its
pair; put $j_\tau=0$ elsewhere. Let $\nu'$ record the $p^ej_\tau$
degrees at each start, $\nu''$ the $j_\tau$ at its end. Their sum is
at most $\ell$: the start bound follows by rounding, while
$j_\tau\le 2b/p\le b\le\ell_{P^e\tau}$. Disjointness prevents
double charging. The uniqueness condition of the inert coupling
calculation holds: an odd competing exponent $a\le e$ with the
same endpoint and a selected start would itself be a short pair.
Thus six copies give a witness of valuation at most
$\gamma(|\nu'|+|\nu''|)-\sum j_\tau-V(\nu')-V(\nu'')$.
For the remaining six use (A.1) at
$\mu=\ell-\nu'-\nu''$. Multiplication in disjoint variable blocks
adds the valuations. The factorial correction at each place is at
most $3(1+\log_2(2b))$: in Legendre's digit-sum formula for the
multinomial coefficient each of its three positive digit-sum terms
divided by $p-1$ is at most the number of digits of $\ell_\tau\le2b$.

To pay for this correction put $w=a/x_1$,
$n_0=\lceil\ell_0/2\rceil$. At an inert prime
$\sum_{e\ge1,\ e\ {\rm odd}}p^{-e}=p/(p^2-1)=\gamma$, so

$$
\gamma\sum_\tau\kappa_\tau-S_p
=\sum_\tau\sum_{e\ {\rm odd},\,e>0}
\min(\kappa_\tau p^{-e},\kappa_{P^e\tau}).
$$
For $e<n_0$ all terms at a given place are at most $w$, except
possibly its unique short pair, whose contribution is at most
$j_\tau+1$. The remaining geometric tail is at most
$2b p^{-n_0}\le2b/(kp)$. For the last inequality use
$\ell_0>27s$, $2^s=m^{22}\ge x^{11}$, and $k\le 4x^5$,
so $p^{n_0-1}\ge k$ eventually. The total excess per place after
subtracting $j_\tau$, including the factorial correction, is at most

$$
\gamma x^{42}+3(1+\log_2(2b))+1+n_0 w+2b/(kp).
$$
The first four terms together are $o(b/(kp))$, uniformly for
$p\le k$: use $k^2=O(x^{10})$, $n_0=O(\log x)$, the
exponential growth of $x_1$ in $x^{\eta/6}$ and of $b$ in $x^\eta$.
The display is at most $\lfloor h/p\rfloor\le v(B_\tau)$ for all
sufficiently large $x$. This proves the twelve-copy bound
$S_p+\sum v(B_\tau)-V(\ell)$ uniformly in the small inert primes.
