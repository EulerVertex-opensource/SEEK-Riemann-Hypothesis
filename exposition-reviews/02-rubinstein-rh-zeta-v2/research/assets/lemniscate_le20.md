---
type: proposition
title: "Proposition Le20"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le20, p. 242–243"
depends_on: [lemniscate_le4_taylor_coefficients, lemniscate_le12_kappa_congruences, lemniscate_le18_divisibility_at_inert_primes]
uses_definitions: [lemniscate_sine_def, lemniscate_taylor_coefficients_a_n]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le20

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $p\equiv1\bmod4$.*

1.  *If $4k+1=p\,(4k'+1)$ then $\kappa_k\equiv\alpha_p\,\kappa_{k'}\pmod p$, where $\alpha_p=\kappa_{(p-1)/4}$ is prime to $p$. So the coefficient of $t^{p^j}$ in $\mathrm{arcsl}(t)$ has the valuation exactly $-j$, for every $j\ge0$.*

2.  *$p$ does not divide $A_p$. In contrast, an inert prime $p$ divides $A_n$ for every $n\ge p$.*

## Proof

Transcribed from the source:

*Proof.* (i) Here $k=pk'+\frac{p-1}4$ and $2k=p\cdot2k'+\frac{p-1}2$, with $\frac{p-1}4$ and $\frac{p-1}2$ less than $p$. By Lucas's congruence (C3) $\binom{2k}{k}\equiv\binom{2k'}{k'}\binom{(p-1)/2}{(p-1)/4}\pmod p$, and $4^k=(4^p)^{k'}4^{(p-1)/4}\equiv4^{k'}4^{(p-1)/4}$. The binomial coefficient $\binom{(p-1)/2}{(p-1)/4}$ is prime to $p$. By induction $\kappa_{(p^j-1)/4}\equiv\alpha_p^{\,j}$, and the coefficient is $\kappa_{(p^j-1)/4}/p^j$. (ii) Let $\mathrm{arcsl}(t)=\sum l_mt^m$ and $\mathrm{sl}(z)=\sum a_nz^n$. From $\mathrm{arcsl}(\mathrm{sl}(z))=z$, for $n\ge2$,
$$
a_n=-\sum_{m=2}^{n}l_m\cdot\big(\text{the coefficient of $z^n$ in }\mathrm{sl}(z)^m\big). \tag{III.423}
$$
 For $m<p$ the number $l_m$ lies in $\mathbb Z_{(p)}$. So $a_n\in\mathbb Z_{(p)}$ for $n<p$, by induction, and for $n=p$ all terms with $m<p$ lie in $\mathbb Z_{(p)}$, while the term $m=p$ is $l_p$, of valuation $-1$ by (i). So $v_p(a_p)=-1$ and $v_p(A_p)=v_p(p!)-1=0$. The statement on inert primes is (III.420). 
