---
type: definition
title: "Definition (weight w at radii r for power series; rules (W1)–(W4))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §2, 'Weights', p. 87"
tags: [part-iii, divisibility, p-adic]
---

# Definition (weight w at radii r for power series; rules (W1)–(W4))

Let $\ell$ be a prime and $K$ a field of characteristic $0$ with a non-archimedean valuation $v$ whose restriction to $\mathbb Q$ is the $\ell$-adic valuation, normalised by $v(\ell)=1$. Power series have coefficients in $K$. For multi-indices $n=(n_i)$ and real $r=(r_i)$ with $r_i\ge0$ put $n\cdot r=\sum_in_ir_i$ and $|n|=\sum_in_i$; $w$ is a real number. A power series $f=\sum_nf_nX^n$ in finitely many variables has *weight $w$ at radii $r=(r_i)$*, written $f\in\mathcal W(r,w)$, if $v(f_n)\ge w-n\cdot r$ for all $n$ (Gauss norm on the polydisc $v(X_i)\ge r_i$ at most $\ell^{-w}$; Lean `WtGe`). Rules:

- (W1) $\mathcal W(r,w)\mathcal W(r,w')\subset\mathcal W(r,w+w')$; $r\le r'\Rightarrow\mathcal W(r,w)\subset\mathcal W(r',w)$.
- (W2) If $f\in\mathcal W(r,w)$ and the $a_i$ have no constant term with $a_i\in\mathcal W(r',r_i)$, then $f(a)\in\mathcal W(r',w)$.
- (W3) If $Y$ has no constant term and $Y\in\mathcal W(r,\frac1{\ell-1})$, then $\exp(Y)-1,\log(1+Y)\in\mathcal W(r,\frac1{\ell-1})$.
- (W4) The coefficient of $X^\kappa$ in $fh$, $\exp(Y)$, $\log(1+Y)$ depends only on coefficients of $X^n$, $n\le\kappa$, so (W1), (W3) hold for $n\le\kappa$.

The source proves (W3) from $v(k)\le v(k!)\le(k-1)/(\ell-1)$; the others are immediate from the ultrametric inequality. Throughout, $\gamma=\ell/(\ell^2-1)$, $\rho=1/(\ell^2-1)$.
