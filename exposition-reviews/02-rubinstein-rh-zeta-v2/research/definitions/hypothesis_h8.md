---
type: definition
title: "Definition (Hypothesis (H8) (the mean-slope inequality))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11 §4, Hypothesis (H8), p. 205–206"
depends_on: [mean_inequality_objects]
tags: [part-iii, assembly, hypothesis, quoted]
---

# Definition (Hypothesis (H8) (the mean-slope inequality))

One of the numbered Hypotheses to which §III.11 reduces (M) and the Riemann hypothesis; not proved in the paper (its status is given in the table of §III.11 §1 and in the text after it). Transcribed from the source:

*There are real numbers $\eta_u,\mathsf e_u\ge0$ with $(\eta_u+4\sqrt{\mathsf e_u})\,x^{C_H}\le6$ such that for every $\mathsf R>0$ with $s_u-\mu^{\min}_{\rm CC}\le\mathsf R$,*
$$
\mu_{\rm CC}\ \ge\ s_u-\log|\mathsf W_u|-\frac1{1-\delta_{\rm p}}
\Big(4\,\mathrm{sp}_u\log\Big(1+\frac{\mathsf R}{\mathrm{sp}_u}\Big)+(\eta_u+4\sqrt{\mathsf e_u})\,\mathsf R\Big). \tag{III.330}
$$
 *Status.* This is (III.241) with (III.240). It follows from Proposition M4 and the following three statements, by taking $K=L_0$, $\Lambda_{\mathsf w}=\Lambda^{\rm gl}_{\mathsf w}$, $Q=\mathcal R^\vee$, $\delta_*=\delta_{\rm p}$, so that $s=s_u$ and $\mathrm{sp}=\mathrm{sp}_u$:

1.  (H6)(i); it is the hypothesis $\beta_{\mathsf w}(\Lambda_{\mathsf w})\subset Q$ of Proposition M4;

2.  $\mathrm{ht}(\beta_{\mathsf w})\le h_{\mathsf w}$ whenever $\beta_{\mathsf w}\ne0$ (this is what "$h$ is an upper bound for the height of the pairing map" means in Part II, §6.7). This is not an extra assumption of the source: it is part (a) of Theorem III.7.1 of §III.7, where the map is called $\Phi$ and $h_{\mathsf w}$ is $\mathcal H-\langle\log\varkappa\rangle$. So it has the status of (H1): it is proved there from the inputs (S1)--(S8), (W1), (W2), (G), given the same identification of the map and of the norms;

3.  the rank bound of Proposition M4 with $\eta_*=5x^{-C_H}+4\alpha_{\rm ram}+4\sqrt{e_0}$, which is the conclusion (III.236) of Corollary T2 with $\alpha'=\alpha_*$. (A $K$-subspace $V^\circ_{\mathsf w}$ of $U_{\mathsf w}$ gives the complex subspace $\mathcal U_{\mathsf w}$ of $\mathcal M_{\mathsf w}$ with the same basis, the codimension of $\sum\beta_{\mathsf w}(V^\circ_{\mathsf w})$ over $L_0$ is the complex codimension of $\sum\beta_{\mathsf w}(\mathcal U_{\mathsf w})$, and (III.235) holds because $d_{\mathsf w}=\dim\mathcal M_{\mathsf w}\le\dim\mathcal C_{\mathsf w}$. In §III.8 the letter $d_{\mathsf w}$ is $\dim\mathcal C_{\mathsf w}$ and our $d_{\mathsf w}$ is $d^{\rm ram}_{\mathsf w}$.)

Indeed (III.316) is then (III.330) without the term $\log|\mathsf W_u|$, which is $\ge0$ by (H0)(g), and with $\eta_*$ in place of $\eta_u+4\sqrt{\mathsf e_u}$; and for the values $\eta_u=5x^{-C_H}+3\sqrt{\alpha_{\rm ram}}$, $\mathsf e_u=2e_0$ of (III.239), $\eta_*\le\eta_u+4\sqrt{\mathsf e_u}$ as soon as $\alpha_{\rm ram}\le\frac9{16}$. The bound $(\eta_u+4\sqrt{\mathsf e_u})x^{C_H}\le6$ is (III.240). Corollary T2 is proved in §III.8 from the statements (S) with (III.218), (I), (P) and the side conditions (III.234), which are quoted. It requires $C_H>0$, and $x^{-C_H}\le\frac14$ (the third condition of (III.234)). So the derivation of (H8) needs $C_H>0$; Theorem M itself holds for $C_H\ge0$. Proposition M4 also needs $\mathsf W_u\ne\emptyset$ and $d_{\mathsf w}\ge1$, which are (H0)(g) and (H11). *One map, three sections.* Proposition M4 needs one map $\beta_{\mathsf w}$ for which (8a), (8b) and (8c) hold at once. But (8a) comes from §III.6, for the pairing $\langle\ ,\ \rangle_\alpha$ there; (8b) from §III.7, for the map $\Phi$ there; and (8c) from §III.8, for the pairing $\mathfrak B^{\rm alg}_{\mathsf w}$ there. That the three are the map $\beta_{\mathsf w}$ of (III.302) is Comment (e) to O25 and the dictionary of §III.10, §7. It is a further assumption: §III.8, §2 records that the identification of $\mathfrak B^{\rm alg}_{\mathsf w}$ with $\langle\ ,\ \rangle_\alpha$ was not checked in the source, and Comment (e) says the same. The conditions of Corollary T2 are not derived from (H0)--(H11); they are further named statements. In sum, (H8) is proved here from named statements: (S), (I), (P), (III.218), (III.234) with $\alpha_{\rm ram}\le\frac9{16}$, (III.240), $C_H>0$, (Val), the inputs of Theorem III.7.1, the identification of the three maps (Comment (e) to O25; not checked in the source), and (C6), which is cited.


The source does not go through Corollary T2 and Proposition M4; it proves (III.330) from a theorem on lattices of its own (§9, Remark (4)). When (III.330) is taken from the source in that way, it comes with three further conditions: $\mathsf e_u\le\frac14$, $\alpha_{\rm ram}\le\frac14$ and $x^{-C_H}\le\frac1{20}$ (§III.8, after (III.239)). They are not needed in the proofs of this section and are not part of (H8).
