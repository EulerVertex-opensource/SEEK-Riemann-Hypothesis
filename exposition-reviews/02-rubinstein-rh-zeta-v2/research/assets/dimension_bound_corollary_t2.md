---
type: theorem
title: "Corollary T2 (the dimension bound for the maps of the source)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.8 §2, Corollary T2, (III.234)–(III.236), pp. 140–141"
depends_on: [gram_block_lemma_t1]
uses_definitions: [word_family_record, statement_s_trace, statement_i_rank, statement_p_pairing]
tags: [part-iii, rank, conditional]
---

# Corollary T2 (the dimension bound for the maps of the source)

Assume (S) with its size condition, (I) with $\delta_{\rm p}<1$, and (P), for one record. Let $C_H>0$, $\varkappa=x^{-C_H}$, $\alpha_{\rm ram},\alpha'\ge0$, and complex subspaces $\mathcal U_{\mathsf w}\subset\mathcal M_{\mathsf w}$. Assume

$$
|\mathsf W|\ge C_0\mathsf G^2x^{C_H},\quad d_{\mathsf w}-d^{\rm ram}_{\mathsf w}\le\alpha_{\rm ram}d_{\mathsf w},\quad\varkappa\le\tfrac14,\quad\exp(-x^{\varepsilon/8})\le\varkappa/2,\qquad\sum_{\mathsf w}(d^{\rm ram}_{\mathsf w}-\dim\mathcal U_{\mathsf w})\le\alpha'\sum_{\mathsf w}d_{\mathsf w}.
$$

Let $\beta_{\mathsf w}:\mathcal M_{\mathsf w}\to\operatorname{Hom}_{\mathbb L}(\mathcal E_{\mathbb L},\mathbb L)\otimes\mathbb C\cong\mathcal E_0^\vee$ be the complexification of $\varphi\mapsto\mathfrak B^{\rm alg}_{\mathsf w}(\varphi,\cdot)$. Then $\sum_{\mathsf w}\beta_{\mathsf w}(\mathcal U_{\mathsf w})$ has codimension at most

$$
\frac{5x^{-C_H}+4(\alpha_{\rm ram}+\alpha')+4\sqrt{e_0}}{1-\delta_{\rm p}}D_{\rm r}
$$

in $\mathcal E_0^\vee$ (dimension $D_{\rm r}$).

## Proof

Transcribed from the source:

*Proof.* First, $c_0(\mathsf w)>0$ for every word, so that $B_{\mathsf w}$ is defined. Indeed $d_{\mathsf w}\ge1$ by the lower bound in (III.218), and $e_0<1$ by (III.217); if $c_0(\mathsf w)=0$, then $K_{\mathsf w\mathsf w}=0$ and (III.220) would read $d_{\mathsf w}\le e_0d_{\mathsf w}$. (This is `unfolding_constant_pos_of_diagonal` in the source.) By the lower bound in (III.218), $d_{\mathsf w}\ge D_*/(C_0\mathsf G^2)$, so $S\ge|\mathsf W|D_*/(C_0\mathsf G^2)\ge D_*/\varkappa$. With (III.217) and the last condition of (III.234), (III.225) holds; and $D\ge1$, because (III.220) with $e_0<1$ gives $B_{\mathsf w}\ne0$. (If $\eta_0<-1$, (III.219) forces $|\mathsf W|=1$, which the first condition of (III.234) excludes.) By the second condition of (III.234) and by (III.235), $\sum_{\mathsf w}(d_{\mathsf w}-\dim\mathcal U_{\mathsf w})\le(\alpha_{\rm ram}+\alpha')S$.

*The estimate in $\mathcal H$.* The space $\mathcal E=\mathsf s(\mathcal E_0)$ is a complex subspace of $\mathcal H$, because $c\,\mathsf s(F)=\mathsf s(\bar cF)$. Its dimension is $D_{\rm r}=(1-\delta_{\rm p})D$, because $\mathsf s$ is injective and maps a basis of $\mathcal E_0$ to a basis of $\mathcal E$. Let $\pi_{\mathcal E}$ be the orthogonal projection of $\mathcal H$ onto $\mathcal E$. Apply Lemma T1(d) with the subspaces $\Psi_{\mathsf w}\mathcal U_{\mathsf w}\subset\mathcal M_{\mathsf w}\subset\mathcal C_{\mathsf w}$, which have the dimensions of the $\mathcal U_{\mathsf w}$, with $\alpha_{\rm ram}+\alpha'$ in place of $\alpha$, and with $\delta_{\mathcal E}=\delta_{\rm p}$. Since $P_{\mathsf w}$ and $B_{\mathsf w}$ differ by a positive factor, the space $\mathcal Y=\sum_{\mathsf w}\pi_{\mathcal E} P_{\mathsf w}\Psi_{\mathsf w}\mathcal U_{\mathsf w}$ has codimension at most (III.236) in $\mathcal E$. This step uses only the subspace $\mathcal E$ of $\mathcal H$, and neither $\mathsf s$ nor the scalars of $\mathcal E_0$.

*The passage to the dual.* Let $\Lambda:\mathcal H\to\mathcal E_0^\vee$ send $h$ to the form
$$
\Lambda(h):\ F\longmapsto\langle\mathsf s\Psi F,\,h\rangle_{\mathcal H}\qquad(F\in\mathcal E_0). \tag{III.237}
$$
 The form $\Lambda(h)$ is $\mathbb C$-linear in $F$, by the computation after (III.223); so it lies in $\mathcal E_0^\vee$. The map $\Lambda$ is $\mathbb C$-linear in $h$. Its kernel is the set of $h$ orthogonal to $\mathsf s\Psi(\mathcal E_0)=\mathsf s(\mathcal E_0)=\mathcal E$, that is, $\mathcal E^\perp$. So $\Lambda=\Lambda\circ\pi_{\mathcal E}$, the restriction of $\Lambda$ to $\mathcal E$ is injective, and since $\dim\mathcal E=D_{\rm r}=\dim\mathcal E_0^\vee$ it maps $\mathcal E$ isomorphically onto $\mathcal E_0^\vee$. Hence $\Lambda$ maps $\mathcal H$ onto $\mathcal E_0^\vee$, and $\Lambda(\mathcal Y)$ has in $\mathcal E_0^\vee$ the codimension of $\mathcal Y$ in $\mathcal E$. By (III.223), the map $\varphi\mapsto\mathfrak B_{\mathsf w}(\varphi,\cdot)$ from $\mathcal M_{\mathsf w}$ to $\mathcal E_0^\vee$ is $\lambda_{\mathsf w}\,\Lambda P_{\mathsf w}\Psi_{\mathsf w}$, a $\mathbb C$-linear map. The image of $\mathcal U_{\mathsf w}$ under it is $\Lambda\pi_{\mathcal E} P_{\mathsf w}\Psi_{\mathsf w}\mathcal U_{\mathsf w}$, because $\lambda_{\mathsf w}\ne0$ and the image is a complex subspace. So the sum of these images is $\Lambda(\mathcal Y)$.

*The algebraic model.* The map $\mathcal E_{\mathbb L}\to\mathcal E_0$ is linear over $\mathbb L$ and maps an $\mathbb L$-basis to a $\mathbb C$-basis. So restriction of forms along it is a $\mathbb C$-linear isomorphism of $\mathcal E_0^\vee$ with $\operatorname{Hom}_{\mathbb L}(\mathcal E_{\mathbb L},\mathbb L)\otimes_{\mathbb L}\mathbb C$. Under it and under $\mathcal M_{\mathsf w,\mathbb L}\otimes_{\mathbb L}\mathbb C=\mathcal M_{\mathsf w}$, the map $\varphi\mapsto\mathfrak B_{\mathsf w}(\varphi,\cdot)$ is $\beta_{\mathsf w}$: both are $\mathbb C$-linear, and by (P1) they agree on the image of $\mathcal M_{\mathsf w,\mathbb L}$, which spans $\mathcal M_{\mathsf w}$. 
