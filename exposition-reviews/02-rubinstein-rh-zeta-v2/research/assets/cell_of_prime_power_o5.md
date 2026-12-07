---
type: lemma
title: "Lemma O5 (the cell of a prime power)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Lemma O5, p. 171–172"
depends_on: [splitting_of_primes_in_e, cm_field_e_structure]
uses_definitions: [cm_type_places_cells, cm_field_e, prime_power_table]
tags: [part-iii, objects]
---

# Lemma O5 (the cell of a prime power)

Transcribed from the source:

*Let $p\nmid2qd$ be a prime with $\chi_d(p)=-1$ and let $i\ge1$ be odd. Let $\tau\in\Phi$ have the cell $(v,s)$. Then $\tau\circ\sigma_p^i\notin\Phi$, and its complex conjugate $\tau\circ c\circ\sigma_p^i$ lies in $\Phi$ and has the cell*
$$
\Big(v+\frac{1+\chi_q(p^i)}2\ \bmod2,\ \ s\cdot[p^i]\Big). \tag{III.281}
$$
 *In particular, from a place in row $0$ and column $t$ a signal prime ($\chi_q(p)=1$) leads to row $1$ and column $t[p^i]$, and a prime of inert class leads to row $0$ and column $t[p^i]$. If $\chi_d(p)=1$, then $\tau\circ\sigma_p^i\in\Phi$ for every $i$.*

## Proof

Transcribed from the source:

*Proof.* $\varepsilon_d(\sigma_p^i)=\chi_d(p)^i=-1$, so $\tau\circ\sigma_p^i$ sends $\sqrt{-d}$ to $-i\sqrt d$. Composing with $c$ restores the sign. By Lemma O2, $c\,\sigma_p^i=([p^i],-\chi_q(p^i),+1)$. If $\tau=\tau_{\rm b}\circ\sigma$, the new place is $\tau_{\rm b}\circ\sigma c\sigma_p^i$, with $\varepsilon_q=-\chi_q(p^i)(-1)^v$ and class $s[p^i]$. And $-\chi_q(p^i)=(-1)^{(1+\chi_q(p^i))/2}$. 
