---
type: proposition
title: "Proposition L10 (the shape of (III.80) at a signal prime)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §4, Proposition L10, (III.129)–(III.131), pp. 108–109"
depends_on: [shifted_positive_parts_l7, digit_losses_l8_with_hypotheses, orbit_sum_loss_l9]
uses_definitions: [prime_classes_and_gain_formulas, linkg_top_level_inequality]
tags: [part-iii, prime-sum]
---

# Proposition L10 (the shape of (III.80) at a signal prime)

Let $p\le X''$ be of class `signal`, let the weights be $\ge1$, and let $\mathrm{gain}(j,p)$ be given by the gain formulas with $0\le\mathrm{ka}_j\le\mathrm{Sc}$. Then $\mathrm{Srv}(p)=\emptyset$ and for $1\le j\le m$

$$
\mathrm{gain}(j,p)\ge\sum_{t\in\mathcal T}\Big(V(j,t,p)-4\mathrm{Sc}\Big(1+\frac2p\Big)\mathrm{odd}_p(a_t)\Big)-C_1fN_m^2\log_p(2a)-C_2|\mathcal T|(\log_p(2a))^2,
$$

$0\le\mathrm{gain}(j,p)\le\frac43\sum_ta_t/p\le4|\mathcal T|a/p$, and summing over $j$ gives (III.80) at the places above $p$ with $\tau(w)=0$, $\mathcal T_w=\mathcal T$ and $\mathrm{lo}'(p)=2\mathrm{Sc}(1+\frac2p)(\log_p(2a)+1)$, $\mathrm{fl}'(p)=C_1fN_m^2\log_p(2a)+C_2|\mathcal T|(\log_p(2a))^2$ in place of $\mathrm{lo}_G,\mathrm{fl}_G$. If $C\ge\frac{20}3$, $C\ge2C_1$, $C\ge2C_2$, $a\ge2$, $\eta\ge0$, $p\le2a$, then (III.80) itself holds at the places above $p$.

## Proof

Transcribed from the source:

*Proof.* Served orbits exist only for `inertClass` primes, so $\mathrm{Srv}(p)=\emptyset$ and $\mathrm{gain}(j,p)=\sum_{\mathcal Q}\max(\mathrm{gain}^{\rm plain}(j,\mathcal Q),0)\ge\sum_{\mathcal Q}\mathrm{gain}^{\rm plain}(j,\mathcal Q)$. For a `signal` prime and odd $i$, $\mathrm{cell}(p,t,i)$ lies in row $1$, so $\mathrm{Ex}(p,t)$ is empty. Apply Lemma L7 with $A=a_t$, $c=4\,\mathrm{Sc}$, $\psi_i=\mathrm{wt}_j(\mathrm{cell}(p,t,i))$ and $c_i=\mathrm{ka}_j$, sum over $t\in\mathcal T(\mathcal Q)$ and over the orbits $\mathcal Q$, and use Lemma L9. Since the weights are $\ge1$, the sum on the right of (III.127) is $V(j,t,p)$. This gives (III.129). For the upper bound, $\mathrm{wt}_j-\mathrm{ka}_j+4\,\mathrm{Sc}\ge0$, so each inner sum in (III.123) is at most $\sum_{i\ \mathrm{odd}}a_t/p^i=a_tp/(p^2-1)\le\frac43a_t/p$, and $a_t\le2a$, $\frac83\le4$. For (III.130): $\tau(w)=0$ when $\mathrm{Srv}(p)=\emptyset$ (the definition of `tauP`), and $\mathrm{odd}_p(a_t)\le\frac12(\log_p(2a)+1)$ because $1\le a_t\le2a$. For the last assertion, a `signal` prime is odd, so $1+\frac2p\le\frac53$; and $p\le2a$, so $\log_p(2a)+1\le2\log_p(2a)$. Hence $\mathrm{lo}'(p)\le\frac{20}3\mathrm{Sc}\log_p(2a)\le C(\mathrm{Sc}+k+\eta)\log_p(2a)=\mathrm{lo}_G(p)$, since $\mathrm{Sc},k,\eta\ge0$ and the terms $\mathrm{pr}$, $\mathrm{or}$ of (III.79) vanish at a `signal` prime. For $a\ge2$, $\log_p(2a)\le2\log_pa$. So $C_1fN_m^2\log_p(2a)\le2C_1fN_m^2\log_pa$, and $C_2|\mathcal T|(\log_p(2a))^2\le4C_2|\mathcal T|(\log_pa)^2\le2C_2f(\log_pa)^2$ because $|\mathcal T|\le n=f/2$. 
