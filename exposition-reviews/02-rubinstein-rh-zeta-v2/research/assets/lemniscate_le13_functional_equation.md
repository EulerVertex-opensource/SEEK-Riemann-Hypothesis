---
type: theorem
title: "Theorem Le13 (the functional equation)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Theorem Le13, p. 236–237"
depends_on: [lemniscate_le12_kappa_congruences, lemniscate_le4_taylor_coefficients]
uses_definitions: [lemniscate_sine_def]
tags: [part-iii, lemniscate, illustration]
---

# Theorem Le13 (the functional equation)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $p\equiv3\bmod4$ and $q=p^2$. Then*
$$
\mathrm{arcsl}(t)+\frac1p\,\mathrm{arcsl}\big(t^{q}\big)\ \in\ \mathbb Z_{(p)}[[t]] . \tag{III.406}
$$
 *The series $\mathrm{arcsl}(t)-\frac1p\,\mathrm{arcsl}(t^{q})$ does not have coefficients in $\mathbb Z_{(p)}$.*

## Proof

Transcribed from the source:

*Proof.* By Lemma Le4 (iii) the coefficient of $t^m$ in (III.406) is $0$ unless $m=4k+1$. Let $a=v_p(m)$. If $a=0$ the coefficient is $\kappa_k/m\in\mathbb Z_{(p)}$. If $a=1$ it is $\kappa_k/m$, and $v_p(\kappa_k)\ge1$ by Theorem Le12 (i). If $a\ge2$ and $m=q(4k'+1)$, it is
$$
\frac{\kappa_k}{m}+\frac1p\cdot\frac{\kappa_{k'}}{m/q}=\frac{\kappa_k+p\,\kappa_{k'}}{m}, \tag{III.407}
$$
 which lies in $\mathbb Z_{(p)}$ by (III.401). With the other sign the coefficient of $t^q$ is $(\kappa_{(q-1)/4}-p)/q$, and $\kappa_{(q-1)/4}-p\equiv-2p\pmod{p^2}$. 
