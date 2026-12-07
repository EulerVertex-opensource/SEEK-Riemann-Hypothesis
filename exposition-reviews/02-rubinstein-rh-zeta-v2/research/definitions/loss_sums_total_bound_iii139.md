---
type: definition
definition_kind: assumption
title: "Assumption (the eleven loss sums and their total bound (III.139))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §5, 'The other terms, and the total', (III.139), p. 113"
depends_on: [glued_lattice_data, weighted_prime_sum_and_main_term, linkg_top_level_inequality]
tags: [part-iii, prime-sum, assumption, quoted]
---

# Assumption (the eleven loss sums and their total bound (III.139))

Here $\mathcal T$ is the set of labels (the set $T$ of Part II), $P_{u,t,j}$ and $b=\exp(x^\varepsilon)$ are as in the definition of the weighted prime sums, and $G_{\rm top}$, $\lambda_w$, $e_w$, $\mathrm{io}(w)$ as in the glued-lattice data. Taken from the source (Lean `stLoss7`, `joint_discriminant_eventually`), not proved: with $C=\max(C_{\rm G},0)$, where $C_{\rm G}$ is the constant $C$ of (III.78) in the top-level inequality `LinkG_at`, and $C'=1$, for large $x$,

$$
\sum_{t\in\mathcal T}\sum_{j=1}^mP_{u,t,j}-G_{\rm top}\le(3C+13)|\mathcal T|mb,\qquad\sum_w\lambda_we_w\mathrm{io}(w)\le C'|\mathcal T|mb .
$$

The source notes Proposition L11 and Lemmas L12–L14 split the sum and bound some terms, and Theorem III.3.2 gives (III.136), but these alone do not give (III.139).
