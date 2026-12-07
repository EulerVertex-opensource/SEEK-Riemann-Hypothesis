---
type: definition
title: "Definition (Hypothesis O19: the maps of the chain)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Hypothesis O19, p. 182"
depends_on: [theta_series_pair_of_lattices, hypothesis_o12_spaces_lattices, hypothesis_o24_weights]
tags: [part-iii, objects, hypothesis, quoted]
---

# Definition (Hypothesis O19: the maps of the chain)

Assumed in the paper, taken from the Lean development (not proved). Transcribed from the source:

*The condition (III.296)*, stated in Lemma O18 of the source and recalled here: for Hermitian spaces $\mathsf X=\mathsf X_j$, $\mathsf X'=\mathsf X_{j+1}$ and unitary representations $\rho=\rho_j$, $\rho'=\rho_{j+1}$ of $U_\infty(\mathsf X_j)$, $U_\infty(\mathsf X_{j+1})$ on $W_\rho$, $W_{\rho'}$ (here: of highest weights $\lambda^{(j)}$, $\lambda^{(j+1)}$ from O24(b)), $\mathbf P$ is a polynomial in the matrix entries of $\lambda=(\lambda_\tau)_\tau$, $\lambda_\tau\in\mathrm{Hom}(\mathsf X_\tau,\mathsf X'_\tau)$, with values linear maps $W_\rho\to W_{\rho'}$, such that

$$
\mathbf P\big((\gamma'_\tau\lambda_\tau\gamma_\tau^{-1})_\tau\big)=\rho'(\gamma')\,\mathbf P(\lambda)\,\rho(\gamma)^{-1}\qquad(\gamma\in U_\infty,\ \gamma'\in U'_\infty).
$$

$\mathbf P(\partial)$ acts entrywise, and the variable $z$ is that of Definition O16 for $\mathsf X=\mathsf X_j$, $\mathsf X'=\mathsf X_{j+1}$.

*For each word $\mathsf w$ and each $0\le j<m$ there are, for every $L\in\mathrm{Cl}_j(\mathsf w)$ and $L'\in\mathrm{Cl}_{j+1}(\mathsf w)$, an entire function $F_{L,L'}$ of the variable $z$ of Definition O16 $(fN_jN_{j+1}$ complex variables$)$ and a number $\epsilon(L,L')$ of absolute value $1$, and there is a polynomial $\mathbf P_j$ satisfying (III.296) for the representations of the weights of O24(b) at the stages $j$ and $j+1$, such that*
$$
\mathbf K_j(L,L')=\mathbf P_j(\partial)F_{L,L'}(0), \tag{III.298}
$$
 *and such that (III.291) defines a linear map $K_j:V_j\to V_{j+1}$.*

*Remark (the relation to (III.293); not part of the Hypothesis).* In the classical picture $F_{L,L'}$ is the theta series of (III.293) after a normalisation by periods $\Omega_\tau>0$, namely $F_{L,L'}(z)=\Theta_{L,L'}\big((\Omega_\tau^{-1/2}z_\tau)_\tau\big)/\Theta_{L,L'}(0)$, and then $K_j$ is a map (III.297) up to the unit scalars and a normalisation; its equivariance is Lemmas O17(c) and O18. The source does not define its maps by the formula (III.293). It specifies them by a record of abstract data (§9, rows 18 and 20), with statements that tie these data to theta functions on abelian varieties with complex multiplication by $E$, of which (III.293) is the classical expression. We did not verify this tie. Also, the source normalises by linear maps applied before and after the kernel, not by one constant. Three properties of the kernels are used later; O20 and O21 state the first two.
