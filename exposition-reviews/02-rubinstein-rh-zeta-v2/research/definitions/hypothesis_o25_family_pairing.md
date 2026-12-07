---
type: definition
title: "Definition (Hypothesis O25: the family and the pairing)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Hypothesis O25, p. 183–185"
depends_on: [hypothesis_o19_maps_of_chain, word_family_record, hypothesis_o20_algebraicity_integrality, algebraic_modular_forms_o14, glued_lattice_data]
tags: [part-iii, objects, hypothesis, quoted]
---

# Definition (Hypothesis O25: the family and the pairing)

Assumed in the paper, taken from the Lean development (not proved). Transcribed from the source:

*Fix $x$ and $u$, and the data of O23, O12, O24, O19, O20(a).*

1.  *Words. A word $\mathsf w\in\mathsf W_u$ has $k-2$ letters in $\{0,1\}$, and different words have different letters. At every place, consecutive $\psi_l$ differ by $4\Delta$, the numbers $\xi_0$ and $\xi_{k-1}$ do not depend on the word, and for $0\le l\le k-3$*
    $$
    \xi_{l+1}=\psi_l-\tfrac12-\Delta\cdot(\text{the }l\text{th letter of }\mathsf w). \tag{III.299}
    $$
     *Each word has its own level prime $\mathrm{Lv}(\mathsf w)$, lattices $\mathrm{Cl}_j(\mathsf w)$ and chain (III.291). The weights $w_{u,j}$, the sets $T$, $T_2$ and the orders $a_t$ do not depend on the word.*

2.  *The source space. There is a subspace $\mathcal C_{\mathsf w}\subset V_0(\mathsf w)$, and for each of the $f$ primes $\mathfrak p$ of $F$ above $\mathrm{Lv}(\mathsf w)$, with residue field $\mathbb F_{\mathfrak p}$ of $\mathrm{Lv}(\mathsf w)$ elements, a linear action of the group $\mathbb F_{\mathfrak p}^\times$ on $\mathcal C_{\mathsf w}$, written $\alpha\cdot\phi$. Put*
    $$
    \mathcal M_{\mathsf w}=\{\phi\in\mathcal C_{\mathsf w}:\ \textstyle\sum_{\alpha\in\mathbb F_{\mathfrak p}^\times}\alpha\cdot\phi=0
    \ \text{for all }\mathfrak p\mid\mathrm{Lv}(\mathsf w)\}. \tag{III.300}
    $$
     *Then $\dim\mathcal M_{\mathsf w}=\big(1-\frac1{\mathrm{Lv}(\mathsf w)-1}\big)^f\dim\mathcal C_{\mathsf w}$.*

3.  *The period. Let $\mathcal A$ be the space of forms on the classes of a genus of lattices in $\mathsf X'$ $(\cong\mathsf Y_m)$, of a weight determined by $\psi,\theta,w$. There is a linear map $\mathrm{res}:V_m(\mathsf w)\to\mathcal A$, and the *period* is the bilinear form*
    $$
    \mathrm{Per}_{\mathsf w}(\phi,\phi')=\Big\langle\ \mathrm{res}\big(K_{m-1}\cdots K_0\,\phi\big),\ \phi'\ \Big\rangle
    \qquad(\phi\in\mathcal M_{\mathsf w},\ \phi'\in\mathcal A), \tag{III.301}
    $$
     *the pairing being the finite sum of Definition O14, made bilinear as in (III.297).*

4.  *The target. There are a complex inner product space $\mathcal E_0$ of finite dimension $D_{\rm r}$, the same for all words, a linear map $\iota:\mathcal A\to\mathcal E_0$, and a subspace $\mathcal A_0\subset\mathcal A$. Let $\mathcal A_1$ be the orthogonal complement of $\mathcal A_0\cap\ker\iota$ in $\mathcal A_0$, so that $\iota$ is injective on $\mathcal A_1$, and for $y\in\mathcal E_0$ let $\mathrm{sec}(y)$ be the element of $\mathcal A_1$ whose image under $\iota$ is the orthogonal projection of $y$ to $\iota(\mathcal A_1)$.*

5.  *Rationality. Define the pairing of the word by*
    $$
    \mathfrak B_{\mathsf w}:\mathcal M_{\mathsf w}\times\mathcal E_0\to\mathbb C,\qquad
    \mathfrak B_{\mathsf w}(\phi,y)=\mathrm{Per}_{\mathsf w}\big(\phi,\mathrm{sec}(y)\big). \tag{III.302}
    $$
     *Let $L_0$ be the field of O20(a), with a fixed embedding in $\mathbb C$. There are $L_0$-vector spaces $U_{\mathsf w}\subset\mathcal M_{\mathsf w}$ and $U'\subset\mathcal E_0$, each spanned over $L_0$ by a basis of the complex space, such that $\mathfrak B_{\mathsf w}$ takes values in $L_0$ on $U_{\mathsf w}\times U'$.*

6.  *Lattices. $U'$ contains a lattice $\mathcal R$ over $\mathfrak o_{L_0}$, the same for all words, and $U_{\mathsf w}$ contains lattices $\Lambda^{\rm div}_{\mathsf w}\subset\Lambda^{\rm src}_{\mathsf w}$. For every embedding $v$ of $L_0$ in $\mathbb C$, the complex vector spaces with the same bases as $U_{\mathsf w}$ and $U'$, the coefficients being embedded by $v$, carry Hermitian inner products.*


*Comments.* (a) So *the words are the weights of rank $k$ that interlace one fixed weight $\psi$ of rank $k-1$*: $\xi_{l+1}$ lies between $\psi_{l+1}$ and $\psi_l$ (§III.8, §5). The prime sum $P_{u,t,j}$ of Part II, (II.14) depends only on $w_{u,j}$, $T$, $T_2$, $a_t$, hence not on the word. A word is the *member* $\alpha$ of §III.6. (b) These are the spaces $\mathcal C_{\mathsf w}$, $\mathcal M_{\mathsf w}$ of §III.8. The action rescales the linear form of the level structure at $\mathfrak p$; this description is read from the types of the source. The dimension formula is a statement of the source on which the final theorem depends (§9, row 24). By a statement that the source uses as a hypothesis, $\mathcal C_{\mathsf w}$ is all of $V_0(\mathsf w)$. (c) (III.301) is the "single period integral" of Part II, §6.2. Our reading of $\mathrm{res}$, which is not in the source: a lattice $L^\circ$ of $\mathsf X'$ gives the lattice $L^\circ\oplus\mathfrak o_Ey_0$ of $\mathsf X_m$, the form is evaluated there, and the value is projected to the weight of $\mathcal A$. The source gives the period as a composite of three linear maps. The variants of $\mathcal A$ with the twists of Part II, §6.8 are not needed here. (d) $\mathcal E_0$ is a space of forms on the unitary group of $\mathsf Y_0$, which is not compact; we give no classical description of it or of $\iota$. (e) The restriction of $\mathfrak B_{\mathsf w}$ to $U_{\mathsf w}\times U'$ is the pairing $\langle\ ,\ \rangle_\alpha$ of §III.6 and $\mathfrak B^{\rm alg}_{\mathsf w}$ of §III.8. That these two are the same pairing was not checked in the source (§III.8, §2); the derivation of the mean-slope inequality in §III.11 (Hypothesis (H8) there) assumes it. (f) $\Lambda^{\rm src}_{\mathsf w}$ is the *source lattice* of §III.6 (the preimage of the first lattice of the chain) and $\Lambda^{\rm div}_{\mathsf w}$ its sublattice defined there; the *glued lattice* $\Lambda^{\rm gl}_{\mathsf w}=I_{\mathsf w}\Lambda^{\rm div}_{\mathsf w}$ is defined in (III.108).


**Slopes over $L_0$.** For a lattice in $U_{\mathsf w}$ or $U'$ the slope $\mu$ is defined by (III.101), as in Definition O8 with $L_0$ in place of $E$: the covolume is taken for the Euclidean norm that is the sum, over the embeddings of $L_0$ up to conjugation, of the Hermitian norms of O25(f). We did not identify these norms with those of Definition O14. The *target lattice* of the pairing is
$$
\mathcal R^\vee=\{y^\vee:U'\to L_0\ \text{$L_0$-linear}:\ y^\vee(\mathcal R)\subset\mathfrak o_{L_0}\}, \tag{III.303}
$$
 a lattice in the space of the $L_0$-linear maps $U'\to L_0$, with the dual norms. The divisibility statement of §III.6 is that $\phi\mapsto\mathfrak B_{\mathsf w}(\phi,\cdot)$ maps $\Lambda^{\rm gl}_{\mathsf w}$ into $\mathcal R^\vee$. The slope $\mu(\mathcal R^\vee)$ is the number $\mu_{\rm CC}$ of Part II, §6.7.

**What is averaged.** For a word let $d_{\mathsf w}=\mathrm{rk}\,\Lambda^{\rm gl}_{\mathsf w}$ and let $h_{\mathsf w}$ be the bound for the height of $\mathfrak B_{\mathsf w}$ (the $h$ of Part II, §6.7; with its index it is not the Hermitian form). The *inner mean*, for one translate $u$, is the mean over the words weighted by the ranks:
$$
s_u=\frac{\sum_{\mathsf w\in\mathsf W_u}d_{\mathsf w}\,\big(\mu(\Lambda^{\rm gl}_{\mathsf w})-h_{\mathsf w}\big)}{\sum_{\mathsf w\in\mathsf W_u}d_{\mathsf w}} . \tag{III.304}
$$
 The slope inequality for many maps (Part II, §6.9--6.10; §III.8) compares $s_u$ with $\mu(\mathcal R^\vee)$. Given the Hypotheses of §III.11 it gives, for each $u$, an upper bound for $\sum_{t\in T}\sum_{j=1}^m(P_{u,t,j}-M_{u,t,j})$ (Proposition M7 there). The *outer mean* is the mean $\frac1n\sum_{u\in H}$ of these bounds over the $n$ translates; it is the left side of (M). Only the outer mean removes the dependence on the residue class modulo $N$ (§I.6(c)). The source sums the bounds over the translates of a subgroup, which for $\zeta$ is all of $H$ (§III.11, §2, item (5) and §9, Remark (5)).

*Notation.* $\Lambda^{\rm gl}_{\mathsf w}=I_{\mathsf w}\Lambda^{\rm div}_{\mathsf w}$ and $I_{\mathsf w}$ are the glued lattice and the ideal of (III.108) (glued-lattice data, with members $\alpha$ = words $\mathsf w$). The number $h_{\mathsf w}$ is a given real number of the record (the bound for the height of $\beta_{\mathsf w}$); in the source it is $\mathcal H-\langle\log\varkappa\rangle$ of Theorem III.7.1 formed for $\mathsf w$.
