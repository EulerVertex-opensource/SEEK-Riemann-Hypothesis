---
type: definition
title: "Definition (hypothesis (B): integrality of the exponent series beta)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §3, Hypothesis (B), (B1)–(B4), (III.87), pp. 88–89"
depends_on: [p_adic_weight_classes, height_two_logarithm]
tags: [part-iii, divisibility, hypothesis, quoted]
---

# Definition (hypothesis (B): integrality of the exponent series beta)

Let $\ell$ be a prime, $d\ge2$ even (the length of a Frobenius orbit; elements of $\mathbb Z/d$ are *sites*). Let $K_0\subset K$ be a subfield with $v(K_0^\times)=\mathbb Z$, $\zeta\in K$ a primitive root of unity of order $\ell^d-1$, and $\mathrm{lw}(s)=(-1)^s\ell^s$ for $0\le s<d$. A series $\beta$ in variables $X_s$ ($s\in\mathbb Z/d$) satisfies (B) if:

- (B1) its coefficients lie in $K_0$;
- (B2) $\beta((\zeta^{\mathrm{lw}(s)}X_s)_s)=\beta(X)$;
- (B3) every monomial has degree $\ge1$ in the even-site variables, $\ge1$ in the odd-site variables, and total degree $\ge3$;
- (B4) for $\Delta_1\beta=\beta(x_{\rm ev}+y_{\rm ev},x_{\rm od})-\beta(x_{\rm ev},x_{\rm od})-\beta(y_{\rm ev},x_{\rm od})$ and $\Delta_2\beta=\beta(x_{\rm ev},x_{\rm od}+y_{\rm od})-\beta(x_{\rm ev},x_{\rm od})-\beta(x_{\rm ev},y_{\rm od})$, the series $\exp(\Delta_i\beta)\circ L$ has all coefficients of valuation $\ge0$, where $L$ is the height-two logarithm (III.85) for the doubled variables with $\pi(s)=s-2$.

(Lean: `BHyp`.) That the theta kernels of the construction have the form $U\cdot\exp(\pm\beta)$ with $\beta$ satisfying (B) is taken from the source (`Loc.AdmB`) and not proved; the paper proves (B) for one example (Proposition Le22, §III.12).
