---
type: lemma
title: "Lemma M10 (the largest slope of the glued lattice)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Lemma M10, p. 206–207"
depends_on: [glued_lattice_theorem_l4, ideal_multiplication_slope_lemma_l2]
uses_definitions: [glued_lattice_data, lattices_with_norms_m2, slope_bound_inputs_iii118]
tags: [part-iii, assembly]
---

# Lemma M10 (the largest slope of the glued lattice; proved here from three statements of the source and the inclusion $\Lambda^{\rm div}_{\mathsf w}\subset\Lambda^{\rm src}_{\mathsf w}$ of O25(f))

Transcribed from the source:

*Fix a word $\mathsf w$; it is a member $\alpha$ in the language of §III.6, whose notation (§1--2 there) we use. Assume:*

1.  *the inclusion in (Lat): for every place $w$ of $L_0$ with $p_w\ne\mathrm{Lv}(\mathsf w)$ the number $\tau(w)\ge0$ is an integer and $(\Lambda^{\rm div}_{\mathsf w})_w\subset\mathfrak p_w^{e_w\tau(w)}(\Lambda^{\rm src}_{\mathsf w})_w$;*

2.  *$\tau(w)=0$ at the places $w$ with $p_w=\mathrm{Lv}(\mathsf w)$ (statement (b) of §III.6, §2);*

3.  $\mu_{\max}(\Lambda^{\rm src}_{\mathsf w})\le\mu_{\max}(\Lambda^0_{\mathsf w})$.

*Then*
$$
\mu_{\max}(\Lambda^{\rm gl}_{\mathsf w})\ \le\ \mu_{\max}(\Lambda^0_{\mathsf w})+G_{\rm top}+F_0-E_{\rm err}(\mathsf w). \tag{III.331}
$$
 *In particular (H6)(iii) holds, for every $c_6\ge0$.*


Here $\Lambda^{\rm div}_{\mathsf w}\subset\Lambda^{\rm src}_{\mathsf w}$ are the lattices of O25(f) in $U_{\mathsf w}$, with the norms of O25(f), and $\Lambda^{\rm gl}_{\mathsf w}=I_{\mathsf w}\Lambda^{\rm div}_{\mathsf w}$ as in (III.108). The numbers $\mathrm{sg}_{\mathsf w}(w)$ of (III.105) and $\tau(w)$ vanish outside a finite set of places. Statement (c) compares the source lattice with the first lattice of the chain, of which it is the preimage. It is a statement of the source (§9), a companion of the equality for the slopes that §III.6, §2(d) quotes. All three statements are assumed. The proof uses a fourth statement of the source: the inclusion $\Lambda^{\rm div}_{\mathsf w}\subset\Lambda^{\rm src}_{\mathsf w}$, at the places above the level. In this paper it is part of the data (O25(f); §III.6, §2), so it is already assumed. In the source it is a separate clause (§9). The lemma is the deduction. (It is numbered M10 because it was written after Corollary M9.)

## Proof

Transcribed from the source:

*Proof.* Two remarks on a lattice with norms $\Lambda$ in an $L_0$-vector space $V$ come first.

*(1) A sublattice.* Let $\Lambda'\subset\Lambda$ be a nonzero submodule. Every submodule of $\Lambda'$ is a submodule of $\Lambda$, with the same norms. So $\mu_{\max}(\Lambda')\le\mu_{\max}(\Lambda)$, by Definition M2. Next, for a nonzero subspace $V_1\subset V$ the module $\Lambda\cap V_1$ is a lattice in $V_1$, and every submodule $\Lambda_1\subset\Lambda$ with span $V_1$ lies in it. Then $\mathrm{covol}(\Lambda_1)=[\Lambda\cap V_1:\Lambda_1]\cdot\mathrm{covol}(\Lambda\cap V_1)\ge\mathrm{covol}(\Lambda\cap V_1)$, so $\mu(\Lambda_1)\le\mu(\Lambda\cap V_1)$. Hence $\mu_{\max}(\Lambda)$ is the maximum of $\mu(\Lambda\cap V_1)$ over the nonzero subspaces $V_1$.

*(2) Multiplication by an ideal.* Let $\nu_w$ be integers, zero for almost all places $w$, and $\mathfrak a=\prod_w\mathfrak p_w^{-\nu_w}$. Then
$$
\mu_{\max}(\mathfrak a\Lambda)=\mu_{\max}(\Lambda)+2\sum_w\lambda_w\nu_w . \tag{III.332}
$$
 Indeed $\mathfrak a\Lambda\cap V_1=\mathfrak a(\Lambda\cap V_1)$ for every subspace $V_1$: the right side is contained in the left; and $\mathfrak a^{-1}(\mathfrak a\Lambda\cap V_1)\subset\Lambda\cap V_1$, which gives the other inclusion after multiplication by $\mathfrak a$. By Lemma L2(ii) of §III.6, applied in $V_1$, $\mu(\mathfrak a(\Lambda\cap V_1))=\mu(\Lambda\cap V_1)+2\sum_w\lambda_w\nu_w$. Now take the maximum over $V_1$ and use the second half of (1) for $\Lambda$ and for $\mathfrak a\Lambda$.

*The inclusion.* Put $\mathfrak b=\prod_w\mathfrak p_w^{e_w\tau(w)}$, the product over all places; by (a) and (b) it is an ideal of the ring of integers, and by (b) the places above the level do not occur in it. We claim that $\Lambda^{\rm div}_{\mathsf w}\subset\mathfrak b\Lambda^{\rm src}_{\mathsf w}$. By Lemma L2(i), $(\mathfrak b\Lambda^{\rm src}_{\mathsf w})_w=\mathfrak p_w^{e_w\tau(w)}(\Lambda^{\rm src}_{\mathsf w})_w$ for every $w$. At a place with $p_w\ne\mathrm{Lv}(\mathsf w)$ this contains $(\Lambda^{\rm div}_{\mathsf w})_w$ by (a). At a place above the level the exponent is $0$, and $(\Lambda^{\rm div}_{\mathsf w})_w\subset(\Lambda^{\rm src}_{\mathsf w})_w$ because $\Lambda^{\rm div}_{\mathsf w}\subset\Lambda^{\rm src}_{\mathsf w}$. An element that lies in all localisations of a lattice lies in the lattice (proof of Lemma L2(i)). This proves the claim.

*Conclusion.* By (III.108) and the claim, $\Lambda^{\rm gl}_{\mathsf w}=I_{\mathsf w}\Lambda^{\rm div}_{\mathsf w}\subset I_{\mathsf w}\mathfrak b\,\Lambda^{\rm src}_{\mathsf w}$, and $I_{\mathsf w}\mathfrak b=\prod_w\mathfrak p_w^{-\nu_w}$ with $\nu_w=\lfloor e_w\,\mathrm{sg}_{\mathsf w}(w)\rfloor-e_w\tau(w)$. Use the first half of (1), then (2), then $\lfloor c\rfloor\le c$ for real $c$, $\lambda_w>0$, and the definition (III.100) of $\mathrm{sz}_w$:
$$
\mu_{\max}(\Lambda^{\rm gl}_{\mathsf w})\ \le\ \mu_{\max}(\Lambda^{\rm src}_{\mathsf w})+2\sum_w\lambda_w\nu_w
\ \le\ \mu_{\max}(\Lambda^{\rm src}_{\mathsf w})+\sum_w\mathrm{sz}_w\big(\mathrm{sg}_{\mathsf w}(w)-\tau(w)\big). \tag{III.333}
$$
 By (III.107) the last sum is $G_{\rm top}+F_0-E_{\rm err}(\mathsf w)$. Now use (c). 
