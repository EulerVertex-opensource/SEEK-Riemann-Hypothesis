---
type: proposition
title: "Proposition 5 of III.5 (one Taylor coefficient, with weights on the variables)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §4, Proposition 5, (III.90)–(III.92), p. 90"
depends_on: [beta_coefficient_bound, inverse_height_two_logarithm_weight]
uses_definitions: [hypothesis_b_integrality, p_adic_weight_classes, theta_kernel_shape_data]
tags: [part-iii, divisibility, conditional]
---

# Proposition 5 of III.5 (one Taylor coefficient, with weights on the variables)

Assume (B). Let $X_i$ ($i\in\iota$) be finitely many variables, and let each variable $Z_y$ of (III.81) be a linear form $Z_y=\sum_iM_{y,i}X_i$ with $v(M_{y,i})\ge0$, $\Theta$ as in (III.81) in the variables $X$, $\mathcal B=\sum_{q,c}\beta((Z_{s,q,c})_s)=\sum_n\mathcal B_nX^n$. Let $\kappa$ be a multi-index and $r_i\ge0$ with

$$
\ell^\alpha r_i+\ell^{\alpha'}r_j\ge1\quad\text{whenever }X_i^{\ell^\alpha}X_j^{\ell^{\alpha'}}\mid X^\kappa\text{ and }v(\mathcal B_{\ell^\alpha e_i+\ell^{\alpha'}e_j})<\tfrac1{\ell-1}-(\ell^\alpha+\ell^{\alpha'})\rho
$$

($i=j$ allowed). Then, with $\lambda(k)=\lfloor\log_\ell k\rfloor+1$, $\lambda(0)=0$,

$$
v(\kappa!\,\Theta_\kappa)\ge\sum_i\kappa_i(\gamma-r_i)-\sum_i\lambda(\kappa_i).
$$

*One variable* (a separate model). Take one variable $X$ and $\Theta=U(g(X))\exp(\mathcal B(X))$, where $v(\mathcal B_n)\ge\frac1{\ell-1}-n\rho$ for $n\notin S$ and $v(\mathcal B_n)\ge\frac1{\ell-1}-1-n\rho$ for $n\in S=\{\ell^\alpha+\ell^{\alpha'}:\alpha+\alpha'\text{ odd}\}$. Then $v(\kappa!\,\Theta_\kappa)\ge\kappa\gamma-\lambda(\kappa)$ if $\mathcal B$ has no terms in $S$, and $v(\kappa!\,\Theta_\kappa)\ge\kappa\rho-\lambda(\kappa)$ in general (III.92). (The second half of the proof applies with $r=\frac1{\ell+1}$, since the least element of $S$ is $\ell+1$ and $\gamma-\frac1{\ell+1}=\rho$.)

## Proof

Transcribed from the source:

*Proof.* First, $\mathcal B_n$ has valuation $\ge\frac1{\ell-1}-|n|\rho$ unless $n=\ell^\alpha e_i+\ell^{\alpha'} e_j$ for some $i,j,\alpha,\alpha'$ ($i=j$ allowed); and $\ge\frac1{\ell-1}-1-|n|\rho$ always. Indeed, by (III.89) and (W2) only the exceptional monomials $c\,X_s^{\ell^\alpha}X_{s'}^{\ell^{\alpha'}}$ of $\beta$ matter. For a linear form $Z=\sum_iM_iX_i$ one has $Z^{\ell^\alpha}=\sum_iM_i^{\ell^\alpha}X_i^{\ell^\alpha}+\ell R$, with $R$ a polynomial with coefficients of valuation $\ge0$. So all monomials of $Z^{\ell^\alpha}Z'^{\ell^{\alpha'}}$ other than the $X_i^{\ell^\alpha}X_j^{\ell^{\alpha'}}$ carry a factor $\ell$. Now put $r'_i=\rho+r_i$. For $n\le\kappa$ we get $v(\mathcal B_n)\ge\frac1{\ell-1}-n\cdot r'$: this is clear if $v(\mathcal B_n)\ge\frac1{\ell-1}-|n|\rho$, and otherwise $n=\ell^\alpha e_i+\ell^{\alpha'} e_j$ and $n\cdot r'=|n|\rho+\ell^\alpha r_i+\ell^{\alpha'} r_j\ge|n|\rho+1$ by (III.90). By (W3) and (W4) the coefficients of $X^n$ in $\exp(\pm\mathcal B)$, $n\le\kappa$, have valuation $\ge-n\cdot r'$. The factor $U(g(Z))$ lies in $\mathcal W(\rho,0)\subset\mathcal W(r',0)$ by Lemma 1 and (W2), (W1). By (W1), $v(\Theta_\kappa)\ge-\kappa\cdot r'$. Finally $v(k!)=(k-\sigma_\ell(k))/(\ell-1)\ge\frac k{\ell-1}-\lambda(k)$, and $\frac1{\ell-1}-\rho=\gamma$. 
