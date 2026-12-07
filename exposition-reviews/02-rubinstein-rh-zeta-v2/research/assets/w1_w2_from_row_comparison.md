---
type: lemma
title: "(W1) and (W2) follow from the row-by-row comparison and three facts of the source"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §2, Remarks on the list (1), (III.165)–(III.166), p. 122"
depends_on: [row_by_row_comparison]
uses_definitions: [size_input_w1, size_input_w2, size_input_g, row_comparison_inputs]
tags: [part-iii, size, conditional]
---

# (W1) and (W2) follow from the row-by-row comparison and three facts of the source

Assume the inputs (o), (a)–(e) of "Row by row" (§III.4), the three facts taken from the source ($2\Delta\le C_1S_{\rm c}$ with $C_1+1\le C_0$; $B=m(t_0+1)\eta$; $N_m=k+m(t_0+1)$; Lean `constant_weight_sum_bound`, `constant_succ_le`, `blk`, `Nm_cast`), and (G). Then (W1) and (W2) hold (with $\mathfrak e_{j\tau}$, $\mathfrak d_{j\tau}$ defined by equality in their first halves; the term $[\tau\in T]kb'$ of (W2) is not needed).

## Proof

Transcribed from the source (the passage that gives the argument):

*Remarks on the list.* (1) *(W1) and (W2) follow from "Row by row".* In the source $\mathfrak e_{j\tau}$ and $\mathfrak d_{j\tau}$ are defined by equality in the first halves of (W1) and (W2) (Lean: `eEN`, `dN`). Fix $j$ and $\tau$ and write $w=w_{j\tau}$. From its inputs (o), (a)--(e) the paragraph "Row by row" of §III.4 derives
$$
\mathfrak e_{j\tau}\le(w+\Delta+B)\,L_a,\qquad|\mathfrak d_{j\tau}|\le k(\varsigma+\Delta)+w+B,
\qquad\varsigma=\frac{k+(2j-1)(t_0+1)}2 , \tag{III.165}
$$
 where $\Delta\ge0$ is the width of the weight interval and $B$ bounds the extra degrees. (At a distinguished place it gives $(w+B)L_a$ for the first.) Three facts are taken from the source (Lean: the fields `constant_weight_sum_bound`, `constant_succ_le`, `blk` of `NumFacts`, and `Nm_cast`): $2\Delta\le C_1S_{\rm c}$ for a constant $C_1$ with $C_1+1\le C_0$; $B=m(t_0+1)\eta$; and $N_m=k+m(t_0+1)$. So $\Delta\le C_0S_{\rm c}$, because $S_{\rm c}\ge0$, and $\varsigma\le N_m$, because $2j-1\le2m$. With $w\ge0$, $B\ge0$, $k\ge1$ and $C_0\ge1$ from (G),
 $$
 \begin{aligned}
 w+\Delta+B&\le w+C_0S_{\rm c}+B\le C_0\big(w+S_{\rm c}+N_m^2+m(t_0+1)\eta\big),\\
 k(\varsigma+\Delta)+w+B&\le kN_m+C_0kS_{\rm c}+w+B\le C_0\big(w+k(N_m+S_{\rm c})+m(t_0+1)\eta\big).
 \end{aligned}
 $$
  *(equations (III.166))* Multiply the first line by $L_a\ge0$. These are the bounds of (W1) and (W2); the term $[\tau\in T]\,k\,b'$ of (W2) is not needed. So (W1) and (W2) hold under the inputs (o), (a)--(e) of "Row by row" and the three facts. In the source this is `stepE_num`, used in `RecNums.ofNum`. The theorem below assumes (W1) and (W2) as stated.

(2) In the source $p_j=k+(2j-1-m)$ (Lean: `ClosedScale3.l3m`), so that $|p_j-k|\le m-1$.

(3) The condition $C_0\ge28$ stands in (S7) because the source has it there (Lean: the field `constant_ge_twenty_eight`). The proof uses it once, in Step 3, for $28\,\mathrm{la}\le C_0\,m\,\lambda_0$. It is not an extra condition: $2(16+C_T+C_\Pi)\le C_h$ of (S2) and $C_h\le C_0$ of (G) give $C_0\ge32$. Two other conditions are also used once each: $k+m\le N_m$ of (G) only through $m\le N_m$ in Step 2, and $C_0\le c_e$ only for the last display of the theorem.
