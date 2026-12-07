---
type: example
title: "Example: a series beta satisfying (B) from a twist of the lemniscate curve"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5, box 'Illustration — not used in the proof', 'An example', p. 93"
depends_on: [lemniscate_le22_hypothesis_b_example]
uses_definitions: [hypothesis_b_integrality, twisted_lemniscate_series_beta]
tags: [part-iii, divisibility, illustration, lemniscate]
---

# Example: a series beta satisfying (B) from a twist of the lemniscate curve

Let $\ell\equiv3\bmod4$ and $E_c:Y^2=X^3-cX$ with $c\in\mathbb Z[i]$, $c^{(\ell^2-1)/4}\equiv-1\bmod\ell$ ($c=-i$ for $\ell=3,11,19$; $c=-1-i$ for $\ell=7$). Let $\sigma_c$ be its Weierstrass $\sigma$-function ($g_2=4c$, $g_3=0$), $t=-X/Y$, $m(z)=\log(\sigma_c(z)/t(z))$, $\tilde\beta(z,w)=m(z+w)-m(z)-m(w)$, and $\beta(X_0,X_1)$ the part of $\tilde\beta$ invariant under $(X_0,X_1)\mapsto(\zeta X_0,\zeta^{-\ell}X_1)$, with $K_0=\mathbb Q_\ell(i)$, $d=2$. Then (B1)–(B4) hold for $\beta$ in all degrees (proved in §III.12, Proposition Le22). The manuscript also reports computations, not checked here: equality in (III.89) at exceptional monomials up to degree $800$, and Theorem J checked in $1\,041\,934$ comparisons. The example is not used in the proof.

## Proof

The source gives the proof in §III.12: (B1)–(B4) for this $\beta$ are Proposition Le22.
