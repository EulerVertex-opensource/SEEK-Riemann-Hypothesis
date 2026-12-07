---
type: definition
title: "Definition (signed height predicate ht)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 11.1, eq. (11.2), p. 42"
depends_on: [m_fold_twist_and_integrality]
tags: [part2_determinant, section11_lower_determinant]
---
For a family $u=(u_\iota)$ of complex scalars, write
$\operatorname{ht}(u)\le C$ if there are a multiplier $q\ne0$,
a real $\alpha$ and numbers $h_\ell\ge0$ such that

$$
|\sigma q|\le e^\alpha,\qquad |qu_\iota|_\iota\le
\ell^{h_\ell},\qquad
\alpha+\sum_{\ell\in F}h_\ell\log\ell\le C. \tag{11.2}
$$

All automorphisms, identifications and finite prime sets are included.
This is a predicate, not a conventional nonnegative height function.

*Reading of the quantifiers (as used in the source's proofs of (11.3) and Theorem C):* $\iota$ ranges over the identifications $\mathbb C\simeq\overline{\mathbb Q}_\ell$ for all primes $\ell$ (with $|z|_\iota=|\iota z|_\ell$, $|\ell|_\ell=\ell^{-1}$, as in the definition of $m$-fold twists), $\sigma$ over $\operatorname{Aut}(\mathbb C)$, and $F$ over finite sets of primes. One multiplier $q\ne0$, one real $\alpha$ and one family $h_\ell\ge0$ are fixed first; the three inequalities are then required for every $\sigma$, every $\iota$ (with $\ell$ the residue prime of $\iota$) and every finite $F$.
