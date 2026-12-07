---
type: lemma
title: "Lemma L14 (the three small sums)"
status: deprecated
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.6 §5, Lemma L14, (III.136)–(III.138), pp. 111–112"
depends_on: [random_column_set_t_with_section_hypotheses, one_prime_bound_l12, unserved_label_bad_orbit_l13]
uses_definitions: [served_primes_classification, good_orbit_pattern]
tags: [part-iii, prime-sum]
---

# Lemma L14 (the three small sums)

Let $\Xi_1$ be the `inertClass` primes $p<X'$ with $n_p\ge x^{\varepsilon/4}$.

(i) With $L_b,C_b,x_0,L_2$ as in Theorem III.3.2, $L_2\le L_b$, $x\ge x_0$, $\mathcal T$ the set $T$ of that theorem for $\Xi_1$: if $x^{2\varepsilon/3}\ge16C_b$ and $\sum_{p<X'}\frac{\log p}p\le2x^{\varepsilon/3}$, then $\sum_{p\in\Xi_1}\frac{\log p}p\#\{t\in\mathcal T:\text{orbit of }t\text{ not good}\}\le|\mathcal T|x^{-2+\varepsilon}$.

(ii) Hence the labels not served cost at most $\frac83ma'|\mathcal T|x^{-2+\varepsilon}$, $a'=\max_ta_t$.

(iii) For $\theta>0$ and $\mathrm{Sig}\ge0$ on a finite set $\Xi_{\rm c}$: $2\sum_{\mathrm{Sig}(p)>\theta}\frac{\log p}p\le(\frac2\theta+4)\sum_{p\in\Xi_{\rm c}}\frac{\log p}p\mathrm{Sig}(p)$; if the middle sum is $\le x^{-9}$, the second class costs at most $\frac83ma'|\mathcal T|x^{-9}$.

## Proof

(i) Theorem III.3.2 and $\delta_1n\le2|\mathcal T|$; (ii) Lemmas L12, L13; (iii) $[\mathrm{Sig}>\theta]\le\mathrm{Sig}/\theta$ (source). The hypothesis of (iii) comes, in the source, from clause (5) of `LinkG_at` and the size bounds $m\le x^{1/2+\varepsilon/100}$, $|\mathcal T|\le2x^{2+9\varepsilon}$, $x\ge10^5$ (III.138).
