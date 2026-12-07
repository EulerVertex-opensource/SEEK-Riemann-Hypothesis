---
type: proposition
title: "Proposition L15 (a model of the cancellation; its hypothesis (a) does not hold in the source)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §6, Proposition L15, pp. 113–114"
depends_on: [glued_lattice_theorem_l4, sublattice_slope_lemma_l1]
uses_definitions: [glued_lattice_data, normalized_period_omega_e, weighted_prime_sum_and_main_term, loss_sums_total_bound_iii139]
tags: [part-iii, model]
---

# Proposition L15 (a model of the cancellation; its hypothesis (a) does not hold in the source)

Fix a member $\alpha$ of a record with translate $u$. Assume Theorem L4(i), (iii), the first inequality of (III.139), and: (a) (model) the pairing gives an injective map $\mathrm{Per}_\alpha:U_\alpha\to\mathrm{Hom}_{L_0}(U',L_0)$, and $\dim U_\alpha=\dim U'$; the measures on $U_\alpha\otimes\mathbb R$ and on $\mathrm{Hom}_{L_0}(U',L_0)\otimes\mathbb R$ come from Euclidean norms that are orthogonal sums over the $n_0/2$ complex places of $L_0$; and $\mathrm{ht}_\alpha$ is the mean over these places of the logarithm of the square of the operator norm of $\mathrm{Per}_\alpha$ at the place; (b) (size) $\mu(\mathcal R^\vee)+\mathrm{ht}_\alpha-F_0\le\sum_t(m(a_t\log a_t-a_t-a_t\log\Omega_E)-a_t\log\mathrm{Lv}_\alpha)+E_{\rm size}$; (c) (level) $|E_{\rm err}(\alpha)-m\log(g_0g_1)\sum_ta_t|\le E_{\rm lev}$; (d) (count) $\log\mathrm{Lv}_\alpha\ge\sum_j(\langle\log\mathrm{wt}_j\rangle+\log(\mathrm{rd}_E/2)-\log\pi)+m\log(g_0g_1)-E_{\rm cnt}$; (e) $\mu(\Lambda^{\rm src}_\alpha)\ge-E_{\rm src}$. Then

$$
\sum_{t\in\mathcal T}\sum_{j=1}^m(P_{u,t,j}-M_{u,t,j})\le(3C+13)|\mathcal T|mb+\mathrm{Lo}(\alpha)+E_{\rm size}+E_{\rm lev}+E_{\rm cnt}\sum_ta_t+E_{\rm src} .
$$

**The source stresses that hypothesis (a) does not hold in the source**: there the source lattice has smaller rank than $\mathcal R$, there are many members, and only a mean inequality over members is available. The actual argument is Proposition M7 of §III.11.

## Proof

Transcribed from the source:

*Proof.* By Theorem L4 (i), $\mathrm{Per}_\alpha(\Lambda^{\rm gl}_\alpha)\subset\mathcal R^\vee$, and by (a) both are lattices of the same rank, say $\mathrm{rk}$, in $\mathrm{Hom}_{L_0}(U',L_0)$. At each complex place the space has real dimension $2\,\mathrm{rk}$, so the map multiplies volumes there by at most the operator norm to the power $2\,\mathrm{rk}$. Taking the product over the $n_0/2$ places, the covolume of $\mathrm{Per}_\alpha(\Lambda^{\rm gl}_\alpha)$ is at most $\exp(\frac12n_0\,\mathrm{rk}\,\mathrm{ht}_\alpha)$ times that of $\Lambda^{\rm gl}_\alpha$. With (III.101) this is $\mu(\Lambda^{\rm gl}_\alpha)\le\mu(\mathrm{Per}_\alpha(\Lambda^{\rm gl}_\alpha))+\mathrm{ht}_\alpha\le\mu(\mathcal R^\vee)+\mathrm{ht}_\alpha$: the first inequality of Part II, §6.8, in the squared normalisation, followed by Lemma L1. Now
$$
G_{\rm top}\le\mu(\Lambda^{\rm gl}_\alpha)-\mu(\Lambda^{\rm src}_\alpha)-F_0+E_{\rm err}(\alpha)+\mathrm{Lo}(\alpha)
\le\big(\mu(\mathcal R^\vee)+\mathrm{ht}_\alpha-F_0\big)+E_{\rm src}+E_{\rm err}(\alpha)+\mathrm{Lo}(\alpha) \tag{III.141}
$$
 by (III.112) and (e). The term $F_0$ has cancelled against the $F_0$ of (b). Insert (b), then (c) and (d): the terms $m\log(g_0g_1)\sum_ta_t$ cancel, and the coefficient of $a_t$ for the map $j$ is $\log a_t-1-\log\Omega_E-\langle\log\mathrm{wt}_j\rangle-\log(\mathrm{rd}_E/2)+\log\pi$, which is $\log a_t-1-\gamma+c_{\chi_d}-\langle\log\mathrm{wt}_j\rangle$ by (II.54) of Part II. So $G_{\rm top}\le\sum_{t,j}M_{u,t,j}+E_{\rm size}+E_{\rm lev}+E_{\rm cnt}\sum_ta_t+E_{\rm src}+\mathrm{Lo}(\alpha)$. Add the first inequality of (III.139). 
