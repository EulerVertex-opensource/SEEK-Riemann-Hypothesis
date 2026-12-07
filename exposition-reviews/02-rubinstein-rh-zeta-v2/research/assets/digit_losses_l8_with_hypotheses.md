---
type: lemma
title: "Lemma L8 (three digit losses, one bound)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §4, Lemma L8, p. 108"
depends_on: [factorial_valuation_count_nonnegative_h]
tags: [part-iii, prime-sum]
---

# Lemma L8 (three digit losses, one bound)

Let $p$ be a prime and $\bar a\ge p$ an integer. Then $\mathrm{dig}_p(\bar a)\le\log_p\bar a+1\le2\log_p\bar a$, and:

1. (the loss of §III.5) the sum of $\mathrm{dig}_p$ over any $n_{\rm var}$ integers in $[0,\bar a]$ is at most $n_{\rm var}\,\mathrm{dig}_p(\bar a)$; in the last term of (III.83) the number $n_{\rm var}$ of variables is the number $n_{\rm st}$ of sites times the two numbers $N_0,N_1$ of §III.5;
2. (the loss $\Delta$ of (II.48) of Part II) if the index set there has $n_{\rm st}$ elements, its subset has $n_{\rm top}$ elements, the multiplicities there are $r_0,r_1$, and all the integers whose digits are counted are $\le\bar a$, then $\Delta\le n_{\rm st}\,(r_1+r_0r_1)\,\mathrm{dig}_p(\bar a)+n_{\rm top}\,\mathrm{dig}_p(\bar a)^2$;
3. (the loss of the Lean) if $N_0,N_1,r_0,r_1\le N_m$, both bounds are at most $2\,n_{\rm st}\,N_m^2\,\mathrm{dig}_p(\bar a)+n_{\rm top}\,\mathrm{dig}_p(\bar a)^2$. With $n_{\rm st}=n(\mathcal Q)$, $n_{\rm top}=|\mathcal T(\mathcal Q)|$ and $\bar a\le2a$ this is at most $\mathrm{dl}(\mathcal Q)$ of (III.124) with $C_1=4$, $C_2=4$.

## Proof

Transcribed from the source:

*Proof.* $\mathrm{dig}_p$ is increasing and $\mathrm{dig}_p(\bar a)=\lfloor\log_p\bar a\rfloor+1$. (i) and (ii) are term-by-term bounds; for (ii) recall that $\Delta$ is a sum over the index set of $r_1$ digit counts and $r_0r_1$ digit counts, plus a sum over the subset of squares of digit counts. (iii) $N_0N_1\le N_m^2$, $r_1+r_0r_1\le2N_m^2$ and $\mathrm{dig}_p(\bar a)\le2\log_p(2a)$. 
