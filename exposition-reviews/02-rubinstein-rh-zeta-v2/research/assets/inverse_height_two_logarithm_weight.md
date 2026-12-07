---
type: lemma
title: "Lemma 1 of III.5 (inverse of the height-two logarithm)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §2, Lemma 1, (III.86), p. 88"
uses_definitions: [height_two_logarithm, p_adic_weight_classes]
tags: [part-iii, divisibility, formal-groups]
---

# Lemma 1 of III.5 (inverse of the height-two logarithm)

The inverse $g$ of the height-two logarithm exists, is unique, and satisfies $g_y\in\mathcal W(\rho,\rho)$:

$$
v(\text{coefficient of }X^n\text{ in }g_y)\ge-(|n|-1)\rho .
$$

## Proof

Transcribed from the source:

*Proof.* The equation is $g_y=X_y-\sum_{e\ge1}\ell^{-e}g_{\pi^e(y)}^{\,\ell^{2e}}$. It determines the coefficients by induction on $|n|$, since the terms with $e\ge1$ involve only coefficients of lower degree. The bound holds for $|n|=1$. Let $|n|\ge2$ and $r=\ell^{2e}$, $e\ge1$. The coefficient of $X^n$ in an $r$th power is a sum of products of $r$ coefficients, of degrees $|n_1|,\ldots,|n_r|\ge1$ with sum $|n|$. By induction such a product has valuation at least $-(|n|-r)\rho$. Division by $\ell^e$ costs $e$, and $e\le1+\ell^2+\cdots+\ell^{2(e-1)}=(r-1)\rho$. 
