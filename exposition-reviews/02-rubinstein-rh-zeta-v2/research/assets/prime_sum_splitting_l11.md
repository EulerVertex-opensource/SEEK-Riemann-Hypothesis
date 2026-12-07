---
type: proposition
title: "Proposition L11 (splitting the prime sum by classes of primes)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §5, Proposition L11, (III.132)–(III.134), p. 110"
depends_on: [prime_sum_by_single_primes_l6]
uses_definitions: [glued_lattice_data, prime_classes_and_gain_formulas, linkg_top_level_inequality]
tags: [part-iii, prime-sum]
---

# Proposition L11 (splitting the prime sum by classes of primes)

*Setting of §III.6 §5* (as in the definition of the prime classes and gain formulas): all weights are $\ge1$, so that $V_\infty=V$; and $\mathrm{gain}$, $\tau$ and $T_w$ depend only on $p_w$.

Let $\Xi$ be a finite set of primes of class `signal` or `inertClass` with $V(j,t,p)=0$ for $p\notin\Xi$ of these classes, and $\mathrm{gain}(j,w)=0$, $\tau(w)=0$ at every place with $p_w\notin\Xi$. With $\mathrm{def}(p)=\sum_j\sum_{t\in\mathcal T}V(j,t,p)-(\sum_j\mathrm{gain}(j,p)-\tau(p))$,

$$
\sum_{t\in\mathcal T}\sum_{j=1}^mP_{u,t,j}-G_{\rm top}=\sum_{p\in\Xi}2\log p\ \mathrm{def}(p)+\sum_{t\in\mathcal T}\sum_{j=1}^m\log d\sum_{i\ge1}\Big(\frac{a_t}{d^i}-\mathrm{wt}_j(\mathrm{cell}(d,t,i))\Big)_+ .
$$

If $\Xi_{\rm s}\subset\Xi$ are primes at which (III.80) holds with sets $\mathcal T_p$, and $\mathrm{gain}=\tau=0$ on $\Xi\setminus\Xi_{\rm s}$, then $\mathrm{def}(p)\le\sum_j\sum_{t\notin\mathcal T_p}V(j,t,p)+m|\mathcal T_p|\mathrm{lo}_G(p)+m\mathrm{fl}_G(p)$ for $p\in\Xi_{\rm s}$, and $\mathrm{def}(p)=\sum_j\sum_tV(j,t,p)$ otherwise.

## Proof

Transcribed from the source:

*Proof.* By (III.132) only the places above the primes of $\Xi$ contribute to $G_{\rm top}$, and by (III.100), $G_{\rm top}=\sum_{p\in\Xi}2\log p\,(\sum_j\mathrm{gain}(j,p)-\tau(p))$. With Lemma L6 and $V_\infty=V$ this is (III.133). For $p\in\Xi_{\rm s}$ split $\sum_{t\in\mathcal T}$ into $\mathcal T_p$ and its complement and insert (III.80). 
