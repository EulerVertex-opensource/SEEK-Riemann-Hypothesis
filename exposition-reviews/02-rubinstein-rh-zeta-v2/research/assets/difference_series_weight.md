---
type: lemma
title: "Lemma 3 of III.5 (the differences Delta_i beta have weight 1/(l-1))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §3, Lemma 3, p. 89"
depends_on: [inverse_height_two_logarithm_weight, quantization_lemma]
uses_definitions: [hypothesis_b_integrality, p_adic_weight_classes, height_two_logarithm]
tags: [part-iii, divisibility, conditional]
---

# Lemma 3 of III.5 (the differences Delta_i beta have weight 1/(l-1))

Assume (B). Then $\Delta_1\beta,\Delta_2\beta\in\mathcal W(\rho,\frac1{\ell-1})$.

## Proof

Transcribed from the source:

*Proof.* Let $\Delta$ be one of them and $E=\exp(\Delta)\circ L$. By (B3) $\Delta$ has no constant term, so $E$ has constant term $1$. Since $L\circ g$ is the identity, $\exp(\Delta)-1=(E-1)\circ g$. By (B4), Lemma 1 and (W2), a monomial of degree $j\ge1$ of $E-1$ contributes a series in $\mathcal W(\rho,j\rho)\subset\mathcal W(\rho,\rho)$. So $\exp(\Delta)-1\in\mathcal W(\rho,\rho)$. Its coefficients lie in $K_0$, by (B1). By (B2), $\Delta$ and $\exp(\Delta)$ are unchanged when each variable at the site $s$ is multiplied by $\zeta^{\mathrm{lw}(s)}$. So a monomial $X^n$ with nonzero coefficient has $\sum n_x\mathrm{lw}(s_x)\equiv0$ modulo $\ell^d-1$, where $s_x$ is the site of the variable $x$. Now $\ell+1$ divides $\ell^d-1$, because $d$ is even, and $\mathrm{lw}(s)\equiv(-1)^s(-1)^s=1$ modulo $\ell+1$. Hence $\ell+1$ divides $|n|$. Lemma 2 gives $\exp(\Delta)-1\in\mathcal W(\rho,\frac1{\ell-1})$, and (W3) gives the same for $\Delta=\log(1+(\exp(\Delta)-1))$. 
