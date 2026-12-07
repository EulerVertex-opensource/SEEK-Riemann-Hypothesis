---
type: example
title: "Worked example: the objects of the construction for N = 16, q = 11, d = 1319 (illustration)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10 §8, box 'Illustration — not used in the proof', pp. 188–189"
uses_definitions: [cm_field_e, cm_type_places_cells, prime_power_table]
tags: [part-iii, objects, example, illustration, numerical]
---

# Worked example: the objects of the construction for N = 16, q = 11, d = 1319 (illustration)

Take $N=16$, $q=11$, $d=1319$ ($n=4$, $f=8$); these primes violate conditions of O23. Then $E=\mathbb Q(\zeta_{16}+\zeta_{16}^{-1},\sqrt{-11},\sqrt{-1319})$ has degree $16$, no real embedding, discriminant $2^{44}11^8\,1319^8$, and $\mathrm{rd}_E=2^{11/4}\sqrt{14509}=810.3100\ldots$. For the $76$ primes $3\le p\le400$, $p\ne11$, the factorisation of $p\mathfrak o_E$ computed by PARI agrees with Lemma O3. Lemmas O5 and O22 reproduce the table of §I.5 (rule compared for all four labels and all primes below $4000$ with $\chi_{1319}(p)=-1$ and exponents $1,3,5$: $3288$ agreements). With $(m,k,t_0)=(2,8,15)$ the definite ranks are $8,24,40$; a word has $6$ letters; the kernel of the first lift has $8\cdot8\cdot24=1536$ complex variables. For $q=3$, $d=23$ the class group of $E$ is cyclic of order $60$ (PARI, `bnfcertify`).

Computed by the source's scripts (`o1_field.gp`, `o1b_table.gp`, `o2_cells.py`, `o4_ranks.py`); not used in the proof.
