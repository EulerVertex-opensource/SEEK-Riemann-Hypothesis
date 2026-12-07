---
type: definition
title: "Definition (M1 (the two sides))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Definition M1, p. 197–199"
depends_on: [weighted_prime_sum_and_main_term]
tags: [part-iii, assembly]
---

# Definition (M1 (the two sides))

Transcribed from the source:

Fix $x$, the field $E$ and the parameters of §III.10 (Hypothesis O23). A *cell* is a pair $(v,s)$ with $v\in\{0,1\}$ and $s\in H$; there are $2n$ cells. For a translate $u\in H$ and a lift $1\le j\le m$ let $w_{u,j}(v,s)>0$ be the weight of the cell. For an odd prime power $p^i$ with $p\ne q$ and a label $t\in T$ put $\mathrm{cell}(p^i,t)=\big(\tfrac12(1+\chi_q(p^i)),\,t[p^i]\big)$. This is the cell (III.281) for $v=0$, $s=t$: by Lemma O5 for a prime $p\nmid2qd$ with $\chi_d(p)=-1$ and odd $i$, and by Lemma O22 for the powers of $d$. All other prime powers have the coefficient $1-\chi_d(p^i)=0$ in the sum below. For $t\in T$ and $1\le j\le m$,
$$
P_{u,t,j}=\sum_{\substack{p\ \mathrm{odd\ prime}\\ p\ne q}}\ \sum_{i\ge1}\big(1-\chi_d(p^i)\big)\log p\,
\Big(\frac{a_t}{p^i}-w_{u,j}\big(\mathrm{cell}(p^i,t)\big)\Big)_+ , \tag{III.305}
$$
 where $(\,\cdot\,)_+$ is the positive part, $\max(\,\cdot\,,0)$; and
 $$
 M_{u,t,j}=a_t\Big(\log a_t-1-\gamma+c_{\chi_d}-\langle\log w_{u,j}\rangle\Big),\qquad
 \langle\log w_{u,j}\rangle=\frac1{2n}\sum_{(v,s)}\log w_{u,j}(v,s), \tag{III.306}
 $$
  where $\gamma$ is Euler's constant and $c_{\chi_d}=\frac{L'}{L}(1,\chi_d)$. These are (II.14) and (II.16) of Part II. *Convention:* if $a_t=0$, then $a_t\log a_t$ means $0$; so $M_{u,t,j}=0$, and also $P_{u,t,j}=0$. (Hypothesis (H0)(c) below allows $a_t=0$. In the data of Hypothesis O23, $a_t\ge a>0$.) The sum (III.305) is finite: the term of $p^i$ vanishes when $p^i\ge a_t/w_{\min}$ for the smallest weight $w_{\min}$. Put
 $$
 P_u=\sum_{t\in T}\sum_{j=1}^mP_{u,t,j},\qquad M_u=\sum_{t\in T}\sum_{j=1}^mM_{u,t,j},\qquad
 A=\sum_{t\in T}a_t . \tag{III.307}
 $$


*Example.* For $q=11$, $d=1319$, $N=16$, $T=T_2=\{[1]\}$, $m=1$, $a=10000$ and the weights of Part II, §4.2 (one weight $10$, seven weights $0.05$), Part II, §4.2--4.3 computes $P_u=84701.0317$ and $M_u=84463.3942$ for $u=[1]$, and the four differences $P_u-M_u$ are $237.6375$, $-300.2570$, $-176.7314$, $229.1329$.

**The form of (M) that the end of the proof uses.** Put
$$
\mathfrak E=|T|\,a\,\Big(1+\frac{m^2}k\Big)+m\,(B_0+N_c),\qquad a=xb,\quad B_0=2n\,m\,b\,x^{\varepsilon},\quad
N_c=\frac{|T_2|\,k\,b\,x^{2\varepsilon}}{n^2}. \tag{III.308}
$$
 The statement is: *there are real numbers $C_{\rm abs},e_L\ge0$ and $\varepsilon_1>0$ such that for every $0<\varepsilon<\varepsilon_1$ and every admissible scale $x\ge x_0(\varepsilon)$ the data of §III.10 exist, with $\delta=|T_2|/n\ge x^{-\varepsilon}$ and $|T|\ge\frac12x^{-\varepsilon/8}n$, and for every translate $u\in H$*
 $$
 P_u-M_u\ \le\ x^{(C_{\rm abs}+e_L+3)\varepsilon}\ \mathfrak E . \tag{III.309}
 $$
  This is a statement for each translate. Theorem M proves (III.309) from the Hypotheses of §4. The numbers $C_{\rm abs}$ and $e_L$ are the exponents in (H1) and (H7); the source calls the first $e_D$. The two conditions on the densities are (H0)(h). Theorem M does not prove that the data exist, and it does not say which scales are admissible; that is the subject of Hypothesis (H12) in §7. The statement of the source contains further conditions on the sizes, among them $m\ge x^{1/2-\varepsilon}$ and $k\le n^2x^{1/2-\varepsilon}$. These two are not among (H0)--(H11), and Theorem M does not use them. They are part of (H12), clause (e). They are used after (M), in the passage to the bound for $G(x)$ (Part II, §3 and §5; Corollary M11), where the four errors must be at most $x^{1/2+O(\varepsilon)}$.

*How the end of the proof uses it.* Part II, §5 expresses $P_{u,t,j}-M_{u,t,j}$ as a sum, over the cells and over the characters of $E$, of the functions $G_\chi$ at the points $a_t/w$. The sum of these expressions over the translates $u$ removes the characters that are not trivial on $H$. The source sums (III.309) over the translates, and only the sum is used. So (III.309) is used through its mean over the translates, which is the form of Part II.

**Comparison with the display (M) of Part II, §4.3.** Part II states $\frac1n\sum_{u}\sum_{t,j}(P_{u,t,j}-M_{u,t,j})\le\mathcal E$ with $\mathcal E/B\le x^{C\varepsilon}(x/m+xm/k+m+k/n^2)$, $B=|T|mb\delta/2$. The two statements compare as follows.

1.  *Each translate.* The source proves (III.309) for every $u$. The mean over $u$ follows, with $\mathcal E=x^{(C_{\rm abs}+e_L+3)\varepsilon}\mathfrak E$ (Corollary M9). The display (M) of Part II is the mean.

2.  *The unnormalised error.* The bracket in the display after (M) in Part II, §4.3, with $h=|T|$, $h_2=|T_2|$ and the scale $a=xb$, is $\mathfrak E$: indeed $h_2kbx^{\varepsilon}/(n\cdot nx^{-\varepsilon})=N_c$. It is the bracket of the statement of the source that the final theorem uses (§9).

3.  *The constant.* After division by $B$, (III.309) gives $(P_u-M_u)/B\le8\,x^{(C_{\rm abs}+e_L+3+17/8)\varepsilon}(x/m+xm/k+m+k/n^2)$ (Theorem M). When $8\le x^{7\varepsilon/8}$, which follows from (III.348) below, this is (M) with $C=C_{\rm abs}+e_L+6$. The numbers $C_{\rm abs},e_L$ do not depend on $x$ or on $\varepsilon$. On the route of the final theorem $e_L=0$, so that $C=C_{\rm abs}+6$. The number $C_{\rm abs}$ is a free parameter $\ge0$ of the statements of the source that we read; the value with which the final theorem uses them was not determined (§9, Remark (2)). In (III.76) it is $2$, and then $C=8$.

4.  *The orders.* Part II has $|a_t/b-x|\le1$. The data of Hypothesis O23 have $a\le a_t\le a(1+1/(kx^{13}))$, which is stronger. The proof below uses only $0\le a_t\le2a$.

5.  *The translates that are used.* The source uses (III.309) for $u$ in the subgroup of $H$ generated by one element, which must contain $T_2$. In the setting of this paper the element is $[5]$. The group $H$ is cyclic of order $n$ and $[5]$ generates it, because the odd residues modulo $4n=2^{e+2}$ are the numbers $\pm5^i$; so the subgroup is all of $H$, and the mean is $\frac1n\sum_{u\in H}$, as in Part II. In the source this was confirmed for the data whose group is cyclic of order $2^e$: there the generator is the class of $5$ and the subgroup has index $1$. For the zeta function the statements of the source require index $1$ for every set of data that they admit, so the mean is over all of $H$ (§9, Remark (5)).
