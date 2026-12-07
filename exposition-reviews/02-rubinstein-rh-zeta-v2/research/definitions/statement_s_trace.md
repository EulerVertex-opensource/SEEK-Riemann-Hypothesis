---
type: definition
definition_kind: assumption
title: "Assumption (Statement (S): bounds for the Gram blocks; the trace statement)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.8 §1, Statement (S), (III.217)–(III.221), p. 137"
depends_on: [word_family_record]
tags: [part-iii, rank, trace-formula, assumption, quoted]
---

# Assumption (Statement (S): bounds for the Gram blocks; the trace statement)

(Lean `LinkS_at`, `LinkS`, with $C_0=3$.) There is $x_0$ such that for every $x\ge x_0$ and every record at scale $x$ there are reals $\eta_0,\eta_1$ and $e_0\ge0$ with $\eta_0,\eta_1,\sqrt{e_0}\le\exp(-x^{\varepsilon/8})$ such that, if $C_0^{-1}\le d_{\mathsf w}\mathsf G^2/D_*\le C_0$ for every word, then

$$
\|K_{\mathsf w\mathsf w'}\|_{\rm HS}^2\le(1+\eta_0)\frac{d_{\mathsf w}d_{\mathsf w'}}{D_*}\ (\mathsf w\ne\mathsf w'),\qquad\|K_{\mathsf w\mathsf w}-1\|_{\rm HS}^2\le e_0d_{\mathsf w},\qquad D\le(1+\eta_1)D_* .
$$

In the source's proof $\eta_0=b^{-6}$, $e_0=2C_0/\mathsf G+2\exp(-kf\log k)$, $\eta_1=\exp(-crf\log r)$; it is proved for families with a further condition on level primes (`TuSize`). Not proved in the paper; behind it stand (R1)–(R3), (R5).
