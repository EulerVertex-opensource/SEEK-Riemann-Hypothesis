---
type: definition
title: "Definition (the objects and constants of the reduction of (M) for one translate)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11 §4, opening paragraphs, pp. 202–203"
depends_on: [hypothesis_o23_parameters, glued_lattice_data, lattices_with_norms_m2, normalized_period_omega_e, word_family_record, two_sides_of_m_m1]
tags: [part-iii, assembly]
---

# Definition (the objects and constants of the reduction of (M) for one translate)

Transcribed from the source:

Fix $\varepsilon$, a scale $x$, and a translate $u\in H$. The data of §III.10 for this $u$ are assumed given: the parameters (Hypothesis O23), the spaces and lattices (O12), the weights (O24), the maps of the chain (O19), and the family of words with its pairing (O25). Besides the parameters they provide the following objects; the first column of the table in §9 gives their names in the source.

- For each word $\mathsf w\in\mathsf W_u$: the glued lattice $\Lambda^{\rm gl}_{\mathsf w}$ of (III.108), in the $L_0$-vector space $U_{\mathsf w}$ of O25(e). It is a lattice with norms in the sense of Definition M2 for $K=L_0$, with the norms of O25(f), and its rank is $d_{\mathsf w}$. The linear map $\beta_{\mathsf w}:U_{\mathsf w}\to\mathrm{Hom}_{L_0}(U',L_0)$, $\beta_{\mathsf w}(\phi)=\mathfrak B_{\mathsf w}(\phi,\cdot)$, of (III.302). A real number $h_{\mathsf w}$. The level prime $\mathrm{Lv}(\mathsf w)$. The *first lattice of the chain* $\Lambda^0_{\mathsf w}$, a lattice with norms (it is the lattice of the forms at stage $0$; its slope is called $\mu_{0,\alpha}$ in (III.118)). And real numbers $E_{\rm err,j}(\mathsf w)$, $1\le j\le m$, with sum $E_{\rm err}(\mathsf w)$, as in (III.106).

- The target $\mathcal R^\vee$, a lattice with norms in $\mathrm{Hom}_{L_0}(U',L_0)$, of rank $D_{\rm r}$. Write $\mu_{\rm CC}=\mu(\mathcal R^\vee)$ and $\mu_{\rm CC}^{\min}=\mu_{\min}(\mathcal R^\vee)$.

- Real numbers $G_{\rm top}$, $F_0$ as in (III.106), and $I_u=\sum_w\lambda_w\,e_w\,\mathrm{io}(w)\ge0$, the sum over the places $w$ of $L_0$ of the numbers of §III.6.

- A real number $\delta_{\rm p}$, as in §III.8.

*The number $h_{\mathsf w}$.* The proofs of this section use only that $h_{\mathsf w}$ is a real number satisfying the Hypotheses. In the source it is one explicit number: in the notation of §III.7 it is $\mathcal H-\langle\log\varkappa\rangle$, the $h$ of Theorem III.7.1, formed for the word $\mathsf w$. The Hypotheses (H1), (H3), (H9) and the statement (8b) below all speak of this same number, and (H3) has content only for it.

Put $\ell_g=\log(g_0g_1)$, and let $\Omega_E>0$ be the number with $\log\Omega_E=\gamma+\log(2\pi/\mathrm{rd}_E)-c_{\chi_d}$, as in (II.54) of Part II. In this section $\Omega_E$ is this number and nothing else; that it is a period is part of the proof of (H1), in §III.7. Let $s_u$ and $\mathrm{sp}_u$ be the numbers (III.315) for $\Lambda_{\mathsf w}=\Lambda^{\rm gl}_{\mathsf w}$ and the given $h_{\mathsf w}$; so $s_u$ is the inner mean (III.304). Both are formed from means over the words with the weights $d_{\mathsf w}$. These means are defined because the set of words is not empty, by (H0)(g), and every $d_{\mathsf w}$ is positive, by (H11). Let $c_1,\dots,c_7\ge0$, $C_{\rm abs}\ge0$, $e_L\ge0$, $C_H\ge0$, $e_K\ge0$ be real numbers. They are the constants of the Hypotheses. In the source they do not depend on $x$, on $u$ or on the word.

*Explicitly* (from (III.315) of the source, Proposition M4, with $\Lambda_{\mathsf w}=\Lambda^{\rm gl}_{\mathsf w}$):

$$
s_u=\frac{\sum_{\mathsf w\in\mathsf W_u}d_{\mathsf w}\big(\mu(\Lambda^{\rm gl}_{\mathsf w})-h_{\mathsf w}\big)}{\sum_{\mathsf w}d_{\mathsf w}},\qquad
\mathrm{sp}_u=\max_{\mathsf w}\big(\mu_{\max}(\Lambda^{\rm gl}_{\mathsf w})-h_{\mathsf w}\big)-s_u\ \ (\ge0).
$$

*Correspondence of notation.* Here $d_{\mathsf w}$ is the rank of $\Lambda^{\rm gl}_{\mathsf w}$, which is $\dim\mathcal M_{\mathsf w}=d^{\rm ram}_{\mathsf w}$ in the record of words of §III.8 (where $d_{\mathsf w}$ denotes $\dim\mathcal C_{\mathsf w}$); the pairing $\mathfrak B_{\mathsf w}$ on $U_{\mathsf w}\times U'$ is the algebraic pairing $\mathfrak B^{\rm alg}_{\mathsf w}$ on $\mathcal M_{\mathsf w,\mathbb L}\times\mathcal E_{\mathbb L}$ of §III.8, under the identification of O25(e) ($\mathbb L=L_0$, $U_{\mathsf w}=\mathcal M_{\mathsf w,\mathbb L}$, $U'=\mathcal E_{\mathbb L}$).
