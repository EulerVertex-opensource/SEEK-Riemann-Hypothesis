---
type: proposition
title: "Proposition L15 (a model of the cancellation; its hypothesis (a) does not hold in the source)"
status: deprecated
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.6 §6, Proposition L15, pp. 113–114"
depends_on: [glued_lattice_theorem_l4]
uses_definitions: [glued_lattice_data, normalized_period_omega_e, weighted_prime_sum_and_main_term, loss_sums_total_bound_iii139]
tags: [part-iii, model]
---

# Proposition L15 (a model of the cancellation; its hypothesis (a) does not hold in the source)

Fix a member $\alpha$ of a record with translate $u$. Assume Theorem L4(i), (iii), the first inequality of (III.139), and: (a) (model) the pairing gives an injective $\mathrm{Per}_\alpha:U_\alpha\to\mathrm{Hom}(U',L_0)$ with $\dim U_\alpha=\dim U'$, Euclidean measures, and $\mathrm{ht}_\alpha$ the mean log squared operator norm; (b) (size) $\mu(\mathcal R^\vee)+\mathrm{ht}_\alpha-F_0\le\sum_t(m(a_t\log a_t-a_t-a_t\log\Omega_E)-a_t\log\mathrm{Lv}_\alpha)+E_{\rm size}$; (c) (level) $|E_{\rm err}(\alpha)-m\log(g_0g_1)\sum_ta_t|\le E_{\rm lev}$; (d) (count) $\log\mathrm{Lv}_\alpha\ge\sum_j(\langle\log\mathrm{wt}_j\rangle+\log(\mathrm{rd}_E/2)-\log\pi)+m\log(g_0g_1)-E_{\rm cnt}$; (e) $\mu(\Lambda^{\rm src}_\alpha)\ge-E_{\rm src}$. Then

$$
\sum_{t\in\mathcal T}\sum_{j=1}^m(P_{u,t,j}-M_{u,t,j})\le(3C+13)|\mathcal T|mb+\mathrm{Lo}(\alpha)+E_{\rm size}+E_{\rm lev}+E_{\rm cnt}\sum_ta_t+E_{\rm src} .
$$

**The source stresses that hypothesis (a) does not hold in the source**: there the source lattice has smaller rank than $\mathcal R$, there are many members, and only a mean inequality over members is available. The actual argument is Proposition M7 of §III.11.

## Proof

Source, §III.6 §6: by Theorem L4(i) and (a), $\mu(\Lambda^{\rm gl}_\alpha)\le\mu(\mathcal R^\vee)+\mathrm{ht}_\alpha$ (volume comparison at the $n_0/2$ complex places and Lemma L1); with Theorem L4(iii), $G_{\rm top}\le(\mu(\mathcal R^\vee)+\mathrm{ht}_\alpha-F_0)+E_{\rm src}+E_{\rm err}(\alpha)+\mathrm{Lo}(\alpha)$ (III.141); then insert (b)–(d) and the first inequality of (III.139); the linear terms cancel as in Part II, §6.7.
