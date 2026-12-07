---
type: proposition
title: "Proposition 5 of III.5 (one Taylor coefficient, with weights on the variables)"
status: deprecated
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.5 §4, Proposition 5, (III.90)–(III.92), p. 90"
depends_on: [beta_coefficient_bound, inverse_height_two_logarithm_weight]
uses_definitions: [hypothesis_b_integrality, p_adic_weight_classes, theta_kernel_shape_data]
tags: [part-iii, divisibility, conditional]
---

# Proposition 5 of III.5 (one Taylor coefficient, with weights on the variables)

Assume (B). Let $X_i$ ($i\in\iota$) be variables, $Z_y=\sum_iM_{y,i}X_i$ with $v(M_{y,i})\ge0$, $\Theta$ as in (III.81) in the variables $X$, $\mathcal B=\sum_{q,c}\beta((Z_{s,q,c})_s)=\sum_n\mathcal B_nX^n$. Let $\kappa$ be a multi-index and $r_i\ge0$ with

$$
\ell^\alpha r_i+\ell^{\alpha'}r_j\ge1\quad\text{whenever }X_i^{\ell^\alpha}X_j^{\ell^{\alpha'}}\mid X^\kappa\text{ and }v(\mathcal B_{\ell^\alpha e_i+\ell^{\alpha'}e_j})<\tfrac1{\ell-1}-(\ell^\alpha+\ell^{\alpha'})\rho
$$

($i=j$ allowed). Then, with $\lambda(k)=\lfloor\log_\ell k\rfloor+1$, $\lambda(0)=0$,

$$
v(\kappa!\,\Theta_\kappa)\ge\sum_i\kappa_i(\gamma-r_i)-\sum_i\lambda(\kappa_i).
$$

*One variable* (a separate model). Take one variable $X$ and $\Theta=U(g(X))\exp(\mathcal B(X))$, where $v(\mathcal B_n)\ge\frac1{\ell-1}-n\rho$ for $n\notin S$ and $v(\mathcal B_n)\ge\frac1{\ell-1}-1-n\rho$ for $n\in S=\{\ell^\alpha+\ell^{\alpha'}:\alpha+\alpha'\text{ odd}\}$. Then $v(\kappa!\,\Theta_\kappa)\ge\kappa\gamma-\lambda(\kappa)$ if $\mathcal B$ has no terms in $S$, and $v(\kappa!\,\Theta_\kappa)\ge\kappa\rho-\lambda(\kappa)$ in general (III.92). (The second half of the proof applies with $r=\frac1{\ell+1}$, since the least element of $S$ is $\ell+1$ and $\gamma-\frac1{\ell+1}=\rho$.)

## Proof

Source, §III.5: only exceptional monomials can lose; $Z^{\ell^\alpha}=\sum_iM_i^{\ell^\alpha}X_i^{\ell^\alpha}+\ell R$; with $r'_i=\rho+r_i$, $v(\mathcal B_n)\ge\frac1{\ell-1}-n\cdot r'$ for $n\le\kappa$; (W3), (W4) for $\exp(\pm\mathcal B)$, Lemma 1 and (W1), (W2) for $U(g(Z))$, then $v(k!)\ge\frac k{\ell-1}-\lambda(k)$. (Proved independently of the Lean route, which uses `lemma_R_log_loss`; Lean `LemmaR` is not used by the final theorem.)
