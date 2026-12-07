---
type: definition
definition_kind: assumption
title: "Assumption (the comparison inequality LinkN_at)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.9 §2, 'The inequality of the source', (III.257)–(III.258), pp. 153–154"
depends_on: [sha_groups_and_lengths, cm_field_e]
tags: [part-iii, galois-cohomology, assumption, quoted]
---

# Assumption (the comparison inequality LinkN_at)

*Parameters* (as in §III.9 and Proposition G2 of the source): $0<\varepsilon<\frac1{52}$, a scale $x>1$, $b=\exp(x^\varepsilon)$; $f=2n\ge1$ the number of weight places and $m\ge1$ the number of maps of the chain of theta lifts; $N_c\ge0$ the number of §III.4; $t\ge1$ the number of twists of the construction (at most $x^{400}$); $C$ a real constant and $d_j\ge0$ real numbers of the source. The lengths $h_{\ell,e}$ are those of $\mathrm{Sha}_\ell(E,e)$ for the field $E$ of the construction. For a prime $w$ of $K$, $e(w)$ is its ramification index over $\mathbb Q$ and $N(w)$ its norm; the inner index $e$ in $\sum_{1\le e<t}$ is the twist, a different letter. At each prime $w$ of $K$ the construction chooses a character twist $\mu_w$ (Part II, §6.8); $w$ is *twisted* if $\mu_w$ is not the base twist $\mu_0$.

The construction has a coefficient field $K$ and for each map $j=1,\dots,m$ of the chain and prime $w$ of $K$ a rational $\eta_j(w)\ge0$ (Lean `etaJ`). A prime $w$ is *twisted* if the twist chosen at $w$ is not the base one. Put $H_j=\sum_{w\ \mathrm{twisted}}\frac{\log N(w)}{[K:\mathbb Q]}e(w)\eta_j(w)$. The quoted inequality (Lean `LinkN_at`): if $\sum_\ell\log\ell\sum_{1\le e<t}h_{\ell,e}$ converges, then

$$
H_j\le d_j\Big(C\big(fmbx^{2\varepsilon}+(\log x)^2N_c\big)+\sum_\ell\log\ell\sum_{1\le e<t}h_{\ell,e}\Big).
$$

The paper notes it is not established that `etaJ` of the record is the lattice-length number `etaW` of the family at twisted primes (the declarations once cited for this are not used by the final theorem).
