---
type: lemma
title: "Lemma T3 (a finite model of the second moment; illustration)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.8 §3, box 'Illustration — not used in the proof', Lemma T3, (III.242)–(III.246), pp. 144–145"
tags: [part-iii, rank, illustration]
---

# Lemma T3 (a finite model of the second moment; illustration)

Transcribed from the source (§III.8 §3, setting and lemma):

**The setting.** Let $\mathcal I$ and $\mathcal I'$ be nonempty finite sets with positive weights $\omega$ and $\omega'$ (classes of lattices $L_i$ and $L'_{i'}$, with $\omega(i)=1/|\mathrm{Aut}\,L_i|$). For $i\in\mathcal I$ let $G_i$ be a finite group of order $1/\omega(i)$. For $i\in\mathcal I$, $i'\in\mathcal I'$ let $\mathrm{Rep}(i,i')$ be a finite set on which $G_i$ acts freely (the isometric embeddings $\rho:L_i\to L'_{i'}$, with $\sigma\in\mathrm{Aut}\,L_i$ acting by $\rho\mapsto\rho\sigma$). Let $A$ be a finite abelian group and $\mathrm{inv}:\mathrm{Rep}(i,i')\to A$ maps with $\mathrm{inv}(\rho\sigma)=\mathrm{inv}(\rho)$ for $\sigma\in G_i$. For a character $\chi$ of $A$ put
$$
\Theta_\chi(i,i')=\sum_{\rho\in\mathrm{Rep}(i,i')}\chi(\mathrm{inv}(\rho)),\qquad
(B_\chi f)(i')=\sum_{i\in\mathcal I}\omega(i)\,\Theta_\chi(i,i')\,f(i). \tag{III.242}
$$
 So $\Theta_1(i,i')$ is the number of representations of $L_i$ by $L'_{i'}$, and $\Theta_\chi$ is a representation number twisted by a character. The map $B_\chi$ goes from $L^2(\mathcal I,\omega)$ to $L^2(\mathcal I',\omega')$, where $\langle f,g\rangle=\sum_i\omega(i)\overline{f(i)}g(i)$, conjugate-linear in the first variable as everywhere in this section. An operator $Y$ on $L^2(\mathcal I,\omega)$ has a kernel, also written $Y$, with $(Yf)(i_1)=\sum_{i_2}\omega(i_2)Y(i_1,i_2)f(i_2)$; the kernel of the identity is $1/\omega(i_1)$ for $i_1=i_2$ and $0$ otherwise, and $\|Y\|_{\rm HS}^2=\sum_{i_1,i_2}\omega(i_1)\omega(i_2)|Y(i_1,i_2)|^2$. For $i_1,i_2\in\mathcal I$ put
 $$
 \mathcal N(i_1,i_2)=\sum_{i'\in\mathcal I'}\omega'(i')\,\#\big\{(\rho_1,\rho_2)\in\mathrm{Rep}(i_1,i')\times\mathrm{Rep}(i_2,i'):\ \mathrm{inv}(\rho_1)=\mathrm{inv}(\rho_2)\big\}, \tag{III.243}
 $$
  and let $\mathcal N^{\circ}(i_1,i_2)$ be the same sum restricted to the pairs that are *not* of the form $(\rho,\rho\sigma)$ with $i_1=i_2$ and $\sigma\in G_{i_1}$.

**Lemma T3.** *(a) The operator $\sum_\chi B_\chi^\dagger B_\chi$ on $L^2(\mathcal I,\omega)$, the sum being over all characters of $A$, has the kernel $|A|\,\mathcal N$.*

*(b) Assume that there is a number $\mathfrak m$ with*
$$
\sum_{i'\in\mathcal I'}\omega'(i')\,|\mathrm{Rep}(i,i')|=\mathfrak m\qquad\text{for every }i\in\mathcal I. \tag{III.244}
$$
 *Then $\sum_\chi B_\chi^\dagger B_\chi=|A|\,(\mathfrak m\cdot1+\mathfrak N^{\circ})$, where $\mathfrak N^{\circ}$ is the operator with kernel $\mathcal N^\circ\ge0$, and*
 $$
 \Big\|\sum_\chi B_\chi^\dagger B_\chi-|A|\,\mathfrak m\cdot1\Big\|_{\rm HS}^2=|A|^2\sum_{i_1,i_2\in\mathcal I}\omega(i_1)\omega(i_2)\,\mathcal N^{\circ}(i_1,i_2)^2 . \tag{III.245}
 $$
  *(c) Under (III.244) and $\mathfrak m>0$, the family of the adjoint maps $B_\chi^\dagger:L^2(\mathcal I',\omega')\to L^2(\mathcal I,\omega)$ satisfies the second-moment hypothesis of Part II, §6.9: with $Q=\sum_\chi B_\chi^\dagger B_\chi$,*
 $$
 \operatorname{tr}(Q^2)\le(1+\eta)\frac{(\operatorname{tr}Q)^2}{|\mathcal I|},\qquad
 \eta=\frac1{\mathfrak m^2|\mathcal I|}\sum_{i_1,i_2}\omega(i_1)\omega(i_2)\,\mathcal N^{\circ}(i_1,i_2)^2 . \tag{III.246}
 $$



## Proof

Transcribed from the source:

*Proof.* (a) The adjoint of $B_\chi$ is $(B_\chi^\dagger g)(i)=\sum_{i'}\omega'(i')\overline{\Theta_\chi(i,i')}g(i')$, as one sees by writing out $\langle B_\chi f,g\rangle=\langle f,B_\chi^\dagger g\rangle$. So $B_\chi^\dagger B_\chi$ has the kernel $\sum_{i'}\omega'(i')\overline{\Theta_\chi(i_1,i')}\Theta_\chi(i_2,i')$. Insert (III.242) and sum over $\chi$: by the orthogonality of the characters of $A$, $\sum_\chi\overline{\chi(\mathrm{inv}(\rho_1))}\chi(\mathrm{inv}(\rho_2))$ is $|A|$ if $\mathrm{inv}(\rho_1)=\mathrm{inv}(\rho_2)$ and $0$ otherwise. This gives $|A|\,\mathcal N(i_1,i_2)$.

(b) Let $i_1=i_2=i$. The pairs $(\rho,\rho\sigma)$ with $\rho\in\mathrm{Rep}(i,i')$ and $\sigma\in G_i$ are distinct for distinct $(\rho,\sigma)$, because the action is free; they satisfy $\mathrm{inv}(\rho)=\mathrm{inv}(\rho\sigma)$; and their number is $|\mathrm{Rep}(i,i')|/\omega(i)$. By (III.244) their contribution to $\mathcal N(i,i)$ is $\mathfrak m/\omega(i)$, which is the kernel of $\mathfrak m\cdot1$. The rest is $\mathcal N^\circ$, by definition, and $\mathcal N^\circ\ge0$ because it is a weighted count. (III.245) is the formula for the Hilbert--Schmidt norm of an operator with a kernel.

(c) For a Hermitian operator $Q$ on a space of dimension $\nu$ and any real $y$, $\operatorname{tr}(Q^2)-(\operatorname{tr}Q)^2/\nu=\|Q-\frac{\operatorname{tr}Q}\nu\|_{\rm HS}^2\le\|Q-y\|_{\rm HS}^2$. Take $\nu=|\mathcal I|$ and $y=|A|\,\mathfrak m$ and use (III.245). Also $\operatorname{tr}Q=|A|(\mathfrak m|\mathcal I|+\operatorname{tr}\mathfrak N^{\circ})\ge|A|\,\mathfrak m|\mathcal I|$, because $\operatorname{tr}\mathfrak N^{\circ}=\sum_i\omega(i)\mathcal N^\circ(i,i)\ge0$. Divide. 
