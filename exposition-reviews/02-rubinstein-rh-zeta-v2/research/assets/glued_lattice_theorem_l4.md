---
type: theorem
title: "Theorem L4 (the glued lattice)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §2, Theorem L4, (III.111)–(III.116), pp. 102–103"
depends_on: [pairing_integrality_lemma_l3, ideal_multiplication_slope_lemma_l2, sublattice_slope_lemma_l1, rank_drop_slope_lemma_l5]
uses_definitions: [glued_lattice_data, statement_val_divisibility, statement_lat_lattices, number_field_lattice_slope]
tags: [part-iii, lattices, conditional]
---

# Theorem L4 (the glued lattice)

Let $\alpha$ be a member, $\mathrm{rk}=\mathrm{rk}\Lambda^{\rm src}_\alpha$, $\mathrm{rk}^*=\mathrm{rk}^*_\alpha\ge\mathrm{rk}\ge1$.

(i) Assume (Val). Then $\langle y,y'\rangle_\alpha\in\mathfrak o$ for all $y\in\Lambda^{\rm gl}_\alpha$, $y'\in\mathcal R$: the pairing maps $\Lambda^{\rm gl}_\alpha$ into $\mathcal R^\vee$.

(ii) Unconditionally,

$$
\mu(\Lambda^{\rm gl}_\alpha)=\mu(\Lambda^{\rm src}_\alpha)+\sum_w2\lambda_w\lfloor e_w\mathrm{sg}_\alpha(w)\rfloor-\frac2{\mathrm{rk}}\sum_w\lambda_w\lg_w(\Lambda^{\rm src}_\alpha/\Lambda^{\rm div}_\alpha).
$$

(iii) Assume (Lat). With $\mathrm{Rd}_\alpha$ the primes $p_w$ with $e_w\mathrm{sg}_\alpha(w)\notin\mathbb Z$,

$$
\mu(\Lambda^{\rm gl}_\alpha)\ge\mu(\Lambda^{\rm src}_\alpha)+G_{\rm top}+F_0-E_{\rm err}(\alpha)-\mathrm{Lo}(\alpha),
$$

$$
\mathrm{Lo}(\alpha)=\sum_{p_w\ne\mathrm{Lv}_\alpha}\mathrm{sz}_w\Big(\frac{\mathrm{rk}^*\mathrm{io}(w)+(\mathrm{rk}^*-\mathrm{rk})\tau(w)}{\mathrm{rk}}\Big)+\sum_{p_w=\mathrm{Lv}_\alpha}\Big(\frac2{\mathrm{rk}}\lambda_w\lg_w(\Lambda^{\rm src}_\alpha/\Lambda^{\rm div}_\alpha)-\mathrm{sz}_w(\tau(w))\Big)+2\sum_{p\in\mathrm{Rd}_\alpha}\log p .
$$

## Proof

Transcribed from the source:

*Proof.* (i) This is Lemma L3 with $\Lambda=\Lambda^{\rm div}_\alpha$ and $z_w=\lfloor e_w\mathrm{sg}_\alpha(w)\rfloor$; the hypothesis (III.104) is (III.109).

(ii) Lemma L2 (ii) for the pair $(I_\alpha,\Lambda^{\rm div}_\alpha)$ gives $\mu(\Lambda^{\rm gl}_\alpha)=\mu(\Lambda^{\rm div}_\alpha)+\sum_w2\lambda_w\lfloor e_w\mathrm{sg}_\alpha(w)\rfloor$. Lemma L1 for $\Lambda^{\rm div}_\alpha\subset\Lambda^{\rm src}_\alpha$ gives $\mu(\Lambda^{\rm div}_\alpha)=\mu(\Lambda^{\rm src}_\alpha)-\frac2{\mathrm{rk}}\sum_w\lambda_w\lg_w(\Lambda^{\rm src}_\alpha/\Lambda^{\rm div}_\alpha)$.

(iii) We bound the two sums in (III.111). *The first sum.* Apply Lemma L2 (iii) with $\sigma_w=e_w\,\mathrm{sg}_\alpha(w)$ and $\mathrm{Rd}=\mathrm{Rd}_\alpha$. These numbers vanish outside a finite set of places, and $2\lambda_w\sigma_w=\mathrm{sz}_w(\mathrm{sg}_\alpha(w))$. So
$$
\sum_w2\lambda_w\big\lfloor e_w\,\mathrm{sg}_\alpha(w)\big\rfloor\ \ge\
\sum_w\mathrm{sz}_w\big(\mathrm{sg}_\alpha(w)\big)-2\sum_{p\in\mathrm{Rd}_\alpha}\log p . \tag{III.114}
$$
 *The second sum, at a place $w$ with $p_w\ne\mathrm{Lv}_\alpha$.* By (III.110) and Lemma L5 below (whose proof is one line and uses nothing of this theorem),
 $$
 \frac2{\mathrm{rk}}\,\lambda_w\,\lg_w\big(\Lambda^{\rm src}_\alpha/\Lambda^{\rm div}_\alpha\big)\ \le\
 \mathrm{sz}_w\big(\tau(w)\big)
 +\mathrm{sz}_w\Big(\frac{\mathrm{rk}^*\,\mathrm{io}(w)+(\mathrm{rk}^*-\mathrm{rk})\,\tau(w)}{\mathrm{rk}}\Big). \tag{III.115}
 $$
  *The second sum, at a place $w$ with $p_w=\mathrm{Lv}_\alpha$.* Here nothing is assumed. We write the term as $\mathrm{sz}_w(\tau(w))$ plus the difference $\frac2{\mathrm{rk}}\lambda_w\lg_w(\Lambda^{\rm src}_\alpha/\Lambda^{\rm div}_\alpha)-\mathrm{sz}_w(\tau(w))$. *Conclusion.* Insert (III.114), (III.115) and the last identity into (III.111). All sums are finite. The result is
 $$
 \mu(\Lambda^{\rm gl}_\alpha)\ \ge\ \mu(\Lambda^{\rm src}_\alpha)
 +\sum_w\mathrm{sz}_w\big(\mathrm{sg}_\alpha(w)-\tau(w)\big)-\mathrm{Lo}(\alpha), \tag{III.116}
 $$
  with $\mathrm{Lo}(\alpha)$ as in (III.113). By (III.107) this is (III.112). 
