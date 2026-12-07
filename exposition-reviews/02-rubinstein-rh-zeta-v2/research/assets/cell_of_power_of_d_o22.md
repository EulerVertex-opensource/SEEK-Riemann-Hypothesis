---
type: lemma
title: "Lemma O22 (the cell of a power of $d$)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Lemma O22, p. 172"
depends_on: [cm_field_e_structure, splitting_of_primes_in_e, cell_of_prime_power_o5]
uses_definitions: [cm_type_places_cells, cm_field_e, prime_power_table, cm_field_number_field_facts]
tags: [part-iii, objects]
---

# Lemma O22 (the cell of a power of $d$)

Transcribed from the source:

*Let $E'=\mathbb Q(\zeta_N+\zeta_N^{-1},\sqrt{-q})$, so that $E=E'(\sqrt{-d})$ and $E'$ is the fixed field of $I_d=\{1,([1],1,-1)\}\subset G$.*

1.  *The prime $d$ is unramified in $E'$, and every prime of $\mathfrak o_{E'}$ above $d$ is the square of a prime of $\mathfrak o_E$: $d$ is ramified in $E$ with all $e_i=2$.*

2.  *The elements of $G$ whose restriction to $E'$ is the $i$th power of the Frobenius of $d$ in $E'$ are the two elements $([d^i],\chi_q(d^i),\pm1)$. Exactly one of them, namely $\sigma_{d,i}=([d^i],\chi_q(d^i),-1)$, carries $\Phi$ outside $\Phi$. For $\tau\in\Phi$ with the cell $(v,s)$ and every $i\ge1$, odd or even, the place $\tau\circ c\circ\sigma_{d,i}$ lies in $\Phi$ and has the cell (III.281) with $p=d$.*

## Proof

Transcribed from the source:

*Proof.* (a) $E'\subset\mathbb Q(\zeta_{Nq})$ by Lemma O2, and $d\nmid Nq$; so $d$ is unramified in $E'$ by (C1) and (C2). In $\mathfrak o_E$ we have $d\,\mathfrak o_E=(\sqrt{-d}\,\mathfrak o_E)^2$, so every $e_i$ is even, and $e_i\le[E:E']=2$ by (C2). (b) As in Lemma O3, with $Nq$ in place of $Q$, the Frobenius of $d$ in $E'$ is the image $([d],\chi_q(d))$ of $d$ in $H\times\{\pm1\}$, the Galois group of $E'$. The elements of $G$ above its $i$th power differ by $I_d$. The one with $\varepsilon_d=-1$ sends $\sqrt{-d}$ to $-\sqrt{-d}$. The rest is the proof of Lemma O5. 
