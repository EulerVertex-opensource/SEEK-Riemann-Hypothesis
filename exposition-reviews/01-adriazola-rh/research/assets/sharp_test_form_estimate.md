---
type: proposition
title: "Sharp test form for the rank-one lift"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.3, eq. (11.7), pp. 46-47"
depends_on: [valuation_attainment_witness, single_indicator_scalar]
uses_definitions: [admissible_datum, datum_spaces_and_maps, main_height, hypothesis_c_f_rank_one_values]
tags: [part2_determinant, section11_lower_determinant]
---
Under input F there is a common nonzero scalar $c_0$ with $|\sigma c_0|\le e^{B_0}$ such that for every allowed twist and identification there is a test form $\Xi$ with

$$
|\langle\Xi,\phi_\vartheta\rangle|_\iota
\ge |c_0 R_{q_2}(\vartheta)|_\iota \ell^{-s_\ell},
\qquad 2\sum_{\ell\in F}s_\ell\log\ell\le S_{\Sigma} . \tag{11.7}
$$
Moreover $2s_\ell=\sum_\tau\sum_{e\ge1}g_\tau(\ell^e)$ with $g_\tau(v)=(1-\chi_K(v))(\kappa_\tau/v-\kappa_{-v\tau})_+$, so the prime-sum inequality is an exact regrouping.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (the source names the sharp test-form, attainment and kernel-pairing theorems of the Lean development as the external inputs):

The prime-sum inequality is just regrouping by prime powers.
In fact put

$$
g_\tau(v)=(1-\chi_K(v))
(\kappa_\tau/v-\kappa_{-v\tau})_+ .
$$
The notation $-v\tau$ uses the place of the class of $-v$ if
prime to the cyclotomic conductor and the identity place otherwise.
The weight is at least $a/x_1$, so $g_\tau(v)$ vanishes for
$v\ge x_1$; all terms are nonnegative. To get the local formula, compare the coefficient of each positive
exponent $e$ with the defining sum for the local gain.
At a split prime $1-\chi_K(\ell)^e=0$. At an inert prime this
coefficient is $2$ for odd $e$ and zero for even $e$, and the
local uniformizer weight is $1$. At the ramified prime the
coefficient is $1$ for every $e$, and the local uniformizer
weight is $1/2$. Thus
$2s_\ell=\sum_\tau\sum_{e\ge1}g_\tau(\ell^e)$.
Since $\Lambda(\ell^e)=\log\ell$ and the von Mangoldt
function vanishes at non-prime-powers, summing this equality over
the primes gives exactly $S_{\Sigma}$, and restriction to a finite set
only decreases it. Thus the prime-sum regrouping consumes no error.

Here $q_2$ is an empty-row ramified pair of rank four with the fixed
chosen-level tame character. To specify the origin of the sharper
Taylor input:
the rank $2z$ indices split into blocks of sizes $12,4,4,2z-20$.
The first block gives a Taylor coefficient of weight
$l_\tau\in[\kappa_\tau,\kappa_\tau+x^{42}]$ at a finite indicator
datum; the next carries $q_2$, and the last two carry empty rows
with tame characters whose product is the character selected by
class averaging. The sharp Taylor coefficient is scaled by
$T=M^{12f}c_{\rm vac}\prod_\tau
\mathrm{lossProduct}(l_\tau)^2$ with
$|\sigma T|\le e^{fmb/k}$. Its local valuation upper bound before
scaling is $s_\ell+2\sum_\tau v_\ell(\mathrm{lossProduct}(l_\tau))
-\sum_\tau v_\ell(l_\tau!)$ relative to the integral vacuum.
Multiplication by the factorials and division by $T$ removes both
loss terms, leaving $s_\ell$. The scaled coefficient is $C s(1)$
for a one-variable kernel $s$ on $U(1)$.

Appendix A.3 separates the valuation lower bounds
for all coefficients from the upper valuation bound supplied by
one coefficient. The latter direction is needed here.

Class averaging can be made explicit. The rank-one definite
class space is a finite abelian quotient $C$ of the group of finite adelic
points modulo rational points and the chosen level. There
are no stabilizers. Translate the chosen representatives by the
inverse of the representative of the identity class, so that
this representative becomes $1$. The map taking the finite component of a norm-one adele to its
rank-one matrix sends rational points into the rational subgroup,
and integral ideles reducing to $1$ at the chosen places into the
level. Pulling a character of $C$ back along this map therefore
gives a weight-zero tame character with possible conductor only at
the chosen places. At a finite rank-one group element its value is
the original character, since this map composed with the rank-one
adelic determinant is the identity. For a character $\chi$ form the
normalized mean $A_\chi=|C|^{-1}\sum_{g\in C}
\chi(g)s(g_{\rm rep})$. Character orthogonality gives
$\sum_\chi A_\chi=s(1)$; the ultrametric inequality therefore
gives a character with $|A_\chi|_\iota\ge|s(1)|_\iota$.
Call this mean $A_s$.
For the other blocks let $W_\psi$ be the product of the two flat
integral algebraic parts with characters multiplying to the selected
character. The geometric mean $I$ of all such products can be
taken independent of the selected character because each
factorization runs over the entire finite character group. By
multiplicativity some factorization has $|W_\psi|_\iota\ge|I|_\iota$.
All conjugates of $I$ have norm at most $e^{2x^{34}}$ by the
corresponding flat bounds. The kernel pairing identity is

$$
T I_{q_2} W_\psi(C A_s)
= N_0^2\langle\Xi,\phi_\vartheta\rangle/R_{q_2}(\vartheta).
$$
Taking norms, using $|N_0|_\iota\le1$, proves (11.7)
with $c_0=T I_{q_2} I$; its archimedean bound is
$e^{fmb/k+3x^{34}}\le e^{B_0}$.
The Taylor sharpness bound, existence of the block test form with
the displayed identity, and the flat integral algebraic estimates
are the substantive inputs of this argument (input F below).

The precise external result here is the
sharp test-form theorem.
For fixed main pair and rank-four companion, it chooses one nonzero $c_0$
before the prime, the identification and the allowed twist. In its proof
the degrees are prescribed by the negative weights and the fixed shift.
The attainment theorem
supplies the coefficient data; the geometric mean $I$ used for $c_0$
is also fixed before local specialization. The indicator, averaging
character and factorization yielding $W_\psi$ may depend on the
specialization. The
integral kernel-pairing theorem
realizes these choices on the required test form. This order of choice
permits the same $c_0$ and twist at two identifications.
