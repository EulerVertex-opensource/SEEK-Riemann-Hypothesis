---
type: definition
definition_kind: assumption
title: "Assumption (statements (a)–(d) giving the Lean slope bound (III.118))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §2, 'The Lean statement, and what it compares with', items (a)–(d), (III.118)–(III.119), pp. 103–104"
depends_on: [glued_lattice_data, hypothesis_o23_parameters, auxiliary_prime_pair]
tags: [part-iii, lattices, assumption, quoted]
---

# Assumption (statements (a)–(d) giving the Lean slope bound (III.118))

Taken from the source (Lean `adm26`, `HypLow2`, `places_at_of`, `NprimeMuR`, `MuTu`, `MuDGam`, `MuFG`, `MuRank`), not proved:

- (a) $\mathrm{rk}=(1-1/(\mathrm{Lv}_\alpha-1))^f\mathrm{rk}^*$, and $2f/\mathrm{Lv}_\alpha\le\frac12$;
- (b) $\tau(w)=0$ at the places above the level, and the level term of $\mathrm{Lo}(\alpha)$ is at most $C_{\rm pl}|\mathcal T|m(a/k+b')\log\mathrm{Lv}_\alpha$;
- (c) the rounding $2\sum_{p\in\mathrm{Rd}_\alpha}\log p\le C_{\rm pl}X''$ (via $\mathrm{sg}_\alpha(w)=0$ for $p_w>X''$ except at $\mathrm{Lv}_\alpha,g_0,g_1,d$ and divisors of a denominator $D_\alpha$, with $\log\mathrm{Lv}_\alpha\le C_{\rm lv}X''$, $\log D_\alpha\le C_{\rm den}X''$);
- (d) $\mu(\Lambda^{\rm src}_\alpha)=\mu_{0,\alpha}-f\log(\mathrm{Lv}_\alpha-1)/(\mathrm{Lv}_\alpha-2)$, $\sum_w\mathrm{sz}_w(\tau(w))\le b^2$, and $4fb^2/\mathrm{Lv}_\alpha+f\log(\mathrm{Lv}_\alpha-1)/(\mathrm{Lv}_\alpha-2)\le1$.

Here $\mu_{0,\alpha}$ is the slope of the first lattice of the chain and $C_{\rm pl}$ a constant of the source.

*Notation.* $\mathrm{rk}=\mathrm{rk}\,\Lambda^{\rm src}_\alpha$ and $\mathrm{rk}^*=\mathrm{rk}^*_\alpha$. $\mathrm{Rd}_\alpha$ is the set of primes $p_w$ with $e_w\mathrm{sg}_\alpha(w)\notin\mathbb Z$. The *level term* in (b) is $\sum_{w:\,p_w=\mathrm{Lv}_\alpha}\big(\frac2{\mathrm{rk}}\lambda_w\lg_w(\Lambda^{\rm src}_\alpha/\Lambda^{\rm div}_\alpha)-\mathrm{sz}_w(\tau(w))\big)$. $f=2n$, the label set $\mathcal T$, $a=xb$, $b=\exp(x^\varepsilon)$, $k$, $b'=a/X'$, $X''$ and the level primes $g_0,g_1$ are parameters of the construction (Hypothesis O23); $d$ is the auxiliary prime. $D_\alpha$ is an integer denominator of the member $\alpha$ given by the source, and $C_{\rm pl},C_{\rm lv},C_{\rm den}$ are constants of the source. The chain of member $\alpha$ is the chain of $m$ theta lifts of the construction; its *first lattice* is the lattice at stage $0$, whose preimage is $\Lambda^{\rm src}_\alpha$, and $\mu_{0,\alpha}$ is its slope.
