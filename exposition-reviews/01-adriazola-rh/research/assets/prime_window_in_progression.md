---
type: lemma
title: "Primes in a short logarithmic window in a progression"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 3, \"Two principal-level primes\", p. 7"
depends_on: []
uses_definitions: []
tags: [part1_analytic]
---
For a fixed $C>0$ and all sufficiently large $W$, if $1\le Q\le W^C$ and $W\le V\le W^C$, some prime $p\equiv1\bmod Q$ has $V\le\log p\le V+W$.

## Proof

The source presents this as a consequence of the classical Siegel–Walfisz theorem [MontgomeryVaughan, Corollary 11.21 and 11.19]:

To see this, put $Z=e^{V+W}$. Then $Q\le(\log Z)^C$,
so the weighted prime count
$\sum_{p\le Z,\ p\equiv1\,(Q)}\log p$ has main term $Z/\varphi(Q)$
and error $O_C(Z e^{-c_C\sqrt{\log Z}})$. The error is
$o(Z/\varphi(Q))$ uniformly. Removing primes below $e^V$ costs
at most $Ve^V=o(Z/\varphi(Q))$, as $V,Q$ are polynomial in $W$.
We use the prime-weighted Siegel--Walfisz estimate of Montgomery and Vaughan [MV, Corollary 11.21]. Corollary 11.19 gives the von Mangoldt form. The readable edition works with
$Q=(q_0d)^{2(s+6)}$. Real characters at these levels are induced from the fixed modulus $(q_0d)^2$. The zero-free region and Newman's contour
argument then give the restricted prime window.
The classical estimate used here allows ineffective thresholds.
