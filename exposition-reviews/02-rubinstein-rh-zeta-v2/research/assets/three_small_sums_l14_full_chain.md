---
type: lemma
title: "Lemma L14 (the three small sums)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §5, Lemma L14, (III.136)–(III.138), p. 112"
depends_on: [random_column_set_t_with_section_hypotheses, one_prime_bound_l12, unserved_label_bad_orbit_l13]
uses_definitions: [served_primes_classification, good_orbit_pattern]
tags: [part-iii, prime-sum]
---

# Lemma L14 (the three small sums)

Transcribed from the source:

*Let $\Xi_1$ be the set of `inertClass` primes $p<X'$ with $n_p\ge x^{\varepsilon/4}$.*

1.  *Let $L_b$, $C_b$, $x_0$ and $L_2$ be as in Theorem III.3.2, with $L_2\le L_b$, and let $x\ge x_0$. Let $\mathcal T$ be the set $T$ of that theorem, for the set of primes $\Xi_1$. If $x^{2\varepsilon/3}\ge16C_b$ and $\sum_{p<X'}\frac{\log p}p\le2x^{\varepsilon/3}$, then*
    $$
    \sum_{p\in\Xi_1}\frac{\log p}p\,\#\{t\in\mathcal T:\text{ the orbit of $t$ under $h_p$ is not good}\}
    \ \le\ |\mathcal T|\,x^{-2+\varepsilon}. \tag{III.136}
    $$

2.  *Hence the labels not served cost at most* $\sum_{p\ \mathrm{served}}2\log p\sum_j\sum_{t\notin\mathcal T_p}V(j,t,p)\le\frac83\,m\,a'\,|\mathcal T|\,x^{-2+\varepsilon}$, *where $a'=\max_ta_t$.*

3.  *Let $\theta>0$ and $\mathrm{Sig}(p)\ge0$ on a finite set $\Xi_{\rm c}$ of primes. Then*
    $$
    2\!\!\sum_{p\in\Xi_{\rm c},\ \mathrm{Sig}(p)>\theta}\frac{\log p}p\ \le\
    \sum_{p\in\Xi_{\rm c}}\frac{\log p}p\Big(2\cdot[\mathrm{Sig}(p)>\theta]+4\,\mathrm{Sig}(p)\Big)
    \ \le\ \Big(\frac2\theta+4\Big)\sum_{p\in\Xi_{\rm c}}\frac{\log p}p\,\mathrm{Sig}(p). \tag{III.137}
    $$
     *Here $[\,\cdot\,]$ is $1$ if the condition holds and $0$ otherwise. Hence, if the middle sum is at most $x^{-9}$, the primes of the second class cost at most* $\frac83\,m\,a'\,|\mathcal T|\,x^{-9}$.

## Proof

Transcribed from the source:

*Proof.* (i) Theorem III.3.2 bounds the left side by $4C_bx^{-2}\delta_1n\cdot2x^{\varepsilon/3}$, and $\delta_1n\le2|\mathcal T|$. So it is at most $16C_bx^{-2+\varepsilon/3}|\mathcal T|\le x^{-2+\varepsilon}|\mathcal T|$. (ii) By Lemma L12 each $V$ is at most $\frac43a'/p$; by Lemma L13 the labels counted are those of (III.136). (iii) The first inequality is clear. For the second, $[\mathrm{Sig}(p)>\theta]\le\mathrm{Sig}(p)/\theta$. The cost of the second class is, by Lemma L12, at most $\frac83ma'|\mathcal T|\sum_{\mathrm{second}}\frac{\log p}p$. 
