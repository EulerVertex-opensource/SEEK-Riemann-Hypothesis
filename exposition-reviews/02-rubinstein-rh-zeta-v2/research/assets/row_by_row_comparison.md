---
type: proposition
title: "Row-by-row comparison of kernel degrees with the hook product (conditional)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'Row by row', (III.69)–(III.71), p. 81"
depends_on: [hook_product_gaussian_norm]
uses_definitions: [row_comparison_inputs]
tags: [part-iii, size, conditional]
---

# Row-by-row comparison of kernel degrees with the hook product (conditional)

Under (o), (a)–(e): $R_i\ge\nu_{i+1}$ for $1\le i<k$;

$$
\sum_{\text{all kernel rows}}h(\nu_i)-\log H(A_\rho^+)\le\begin{cases}(w+\Delta+B)L_a&\text{ordinary place},\\ h(a_{\mathfrak t})+(w+B)L_a&\text{distinguished place};\end{cases}
$$

and with $a_*=a_{\mathfrak t}$ at a distinguished place, $a_*=0$ otherwise,

$$
\Big|\sum_{\text{all kernel rows}}\nu_i-kw-a_*\Big|\le k(\varsigma+\Delta)+w+B .
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**Row by row: why only the first row survives.** *This passage is conditional: it is a deduction from inputs taken from the source, listed below.* It compares the terms $\sum_ih(\nu_i)$ of the block estimate with the hook product of the preceding paragraph, one row at a time. Fix a step $1\le j\le m$ of the chain (steps are numbered from 1 here, as in the source) and one weight place $\rho$. Let $k$ and $t$ be the parameters of the preceding paragraph, with $k\ge2$. The terms used are these.

- The *kernel degrees* are the column degrees of the polynomial of the kernel of this step in the block at this place. We assume, as input (o) from the source, that these are the degrees $\nu_i$ to which the block estimate is applied (one block for each weight place); in the Lean development this is the case: the degrees fed to the block estimate are identified with these numbers (`weights_rows`, `nu_eq_originRow`). We call them also the lengths of the kernel rows. There are at least $k$ of them.

- $A_\rho^+$ is the positive-signature diagram of the preceding paragraph, and $H(A_\rho^+)$ its hook product.

- The weight shift $w$ at this step, the weight parameters $u_1,\ldots,u_k$ of the domain at this place, and the parameters $v_1,\ldots,v_{k-1}$ of the positive-signature rows are as in the source (Lean: `origin_rewrite`, `origin_interlace`, with the formulas `originRow`, `originBig`). We do not define them here.

- A weight place is *ordinary* or *distinguished*, as in the source (Lean: the two cases `RowsOriginOff` and `RowsOriginTop`). At a distinguished place, which we denote by $\mathfrak t$, there are two integers $a_{\mathfrak t}\ge0$ and $b_{\mathfrak t}\ge0$; $a_{\mathfrak t}$ is the number $a_t$ of the inequality at the end of this section. The index $\mathfrak t$ is not the parameter $t$.

- $\Delta$ is the width of the weight interval (in the source, `Sw`).

- $B$ is a bound for the sum of the kernel degrees other than the first $k$.

- $L_a=\log(a\,\mathrm{rd}_E)$, with $a$ as in the inequality at the end of this section.

Put
$$
\varsigma=\frac{k+(2j-1)(t+1)}2,\quad W=w-\varsigma,\quad \delta=(j-1)t, \tag{III.66}
$$

 $$
 x_i=u_i-\frac{k+1-2i}{2},\quad y_i=v_i-\frac{k-2i}{2}. \tag{III.67}
 $$
  Assumed here, from the source:

1.  *The degree formulas.* $W\ge0$, the first $k$ kernel degrees are given by the formulas for $\nu_i$ below, and $k-1$ of the rows of $A_\rho^+$ have the lengths $R_i$ below:
    $$
    \nu_i=W+x_i\quad(1\le i\le k),\qquad
    R_i=W+y_i+\delta\quad(1\le i<k). \tag{III.68}
    $$
     There may be further rows on either side. (Lean: `nu_eq_originRow`, `aPlus_eq_originBig`.)

2.  *Strict interlacing.* $u_i>v_i>u_{i+1}$ for $i<k$.

3.  *Integrality and parity.* The degrees $\nu_i$ and $R_i$ are nonnegative integers; $k\ge2$ is even, $t\ge1$ is odd, and the weight $w$ is an integer. Then $\varsigma$, the $x_i$ and the $y_i$ are integers. (The argument below uses only that $x_i-y_i=\nu_i-R_i+\delta$ and $y_i-x_{i+1}=R_i-\delta-\nu_{i+1}$ are integers, and this follows from the integrality of $\nu_i$, $R_i$ and $\delta$.)

4.  *The endpoint bounds.* At an ordinary place, $x_1\le\Delta$ and $x_k\ge0$. At a distinguished place, $x_1=a_{\mathfrak t}$, $x_k=-b_{\mathfrak t}$, $y_{k-1}\ge0$ and $y_1\le\Delta$.

5.  *The extra degrees and the sizes.* The sum of the kernel degrees other than the first $k$ is at most $B$, and $B\le a\,\mathrm{rd}_E$; $w+\Delta\le a\,\mathrm{rd}_E$ at an ordinary place, and $w+a_{\mathfrak t}\le a\,\mathrm{rd}_E$ at a distinguished place. The size hypotheses of the source permit $B=m(t+1)\eta$, with $\eta$ the bound used there for the additional rows.

None of (a)--(e) is proved in these pages.

*The comparison of rows.* Strict interlacing and integrality give $x_i\ge y_i\ge x_{i+1}$, since both differences are integers greater than $-1/2$. Consequently
$$
R_i\ge\nu_{i+1}\quad(1\le i<k). \tag{III.69}
$$
 In particular every one of the first $k$ kernel rows except the first has its own row of at least the same length in $A_\rho^+$.

Recall that $h(v)=v\log v-v$ for $v>0$ and $h(0)=0$. For integers $d\ge0$ one has $h(d)\le\log(d!)$ by integration of $\log x$. The hooks along a row of length $R$ are at least $R,R-1,\ldots,1$. Hence $\log H(A_\rho^+)\ge\sum_{i<k}\log(R_i!)\ge\sum_{i=2}^k h(\nu_i)$. Each remaining kernel degree $d$ satisfies $h(d)\le d\,L_a$ (by (e), since $d\le B$), so
$$
\sum_{\text{all kernel rows}}h(\nu_i)-\log H(A_\rho^+)
\le h(\nu_1)+B\,L_a . \tag{III.70}
$$
 At an ordinary place $x_1\le\Delta$ and $w+\Delta\le a\,\mathrm{rd}_E$. Thus the right side is at most $(w+\Delta+B)L_a$. At a distinguished place $x_1=a_{\mathfrak t}$ and $w+a_{\mathfrak t}\le a\,\mathrm{rd}_E$. Integrating $h'(v)=\log v$ gives $h(a_{\mathfrak t}+W)\le h(a_{\mathfrak t})+W L_a$, also when $a_{\mathfrak t}=0$. The right side is therefore at most $h(a_{\mathfrak t})+(w+B)L_a$. This accounts for the one large factorial term left at each distinguished place.

*The degree that multiplies the period.* The same comparison explains the period term. At an ordinary place $0\le x_k\le x_1\le\Delta$. Here the lower bound $x_k\ge0$ is the hypothesis in (d); it does not follow from $\nu_k\ge0$, and the bound below fails without it. At a distinguished place the inner weights satisfy $0\le y_{k-1}\le y_1\le\Delta$, hence $0\le x_i\le\Delta$ for $1<i<k$; the last endpoint is $x_k=-b_{\mathfrak t}$ with $0\le b_{\mathfrak t}\le W$, since $\nu_k\ge0$. Write $a_*=a_{\mathfrak t}$ at a distinguished place and $a_*=0$ otherwise. Summing the row lengths gives
$$
\left|\sum_{\text{all kernel rows}}\nu_i-kw-a_*\right|
\le k(\varsigma+\Delta)+w+B . \tag{III.71}
$$
 Thus the degree that multiplies $-\log\Omega_E$ is $k\,w+a_{\mathfrak t}$ at a distinguished place, and $k\,w$ at an ordinary place, up to the displayed error. The part $k\,w$ cancels only through the comparison of periods, item (iii) of the list at the end of this section. Nothing here identifies the period of the block with the period in the covolume.

*What this proves, and what it assumes:* from (a)--(e) it proves that each of the first $k$ kernel rows after the first is matched by a row of $A_\rho^+$ of at least the same length, that the terms $\sum_ih(\nu_i)$ exceed $\log H(A_\rho^+)$ by at most $(w+\Delta+B)L_a$ at an ordinary place and $h(a_{\mathfrak t})+(w+B)L_a$ at a distinguished place, and that the total degree is $k\,w+a_*$ up to $k(\varsigma+\Delta)+w+B$; it assumes (o) and (a)--(e), which are statements about the weights of the construction taken from the source and not proved here.
