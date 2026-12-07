---
type: proposition
title: "The statement asmA_top compared with Lemma 6 of III.5 ((III.126))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §4, \"The statement asmA_top\", (III.126), p. 107"
depends_on: [top_radius_lemma]
uses_definitions: [p_adic_weight_classes]
tags: [part-iii, prime-sum]
---

# The statement asmA_top compared with Lemma 6 of III.5 ((III.126))

Let $s$ be a site, $\ell$ the prime, $\nu_1$, $\mathrm{cap}$, $\mathrm{top}$, $d_{\rm top}$ as in §III.5 §1, and $i$ odd integers. The Lean statement `asmA_top` is: for every site $s$ and every finite set of odd integers $i\ge1$ there is a real number $\omega\ge0$, with $\omega\ge\ell^{-d_{\rm top}(s)}$ if $d_{\rm top}(s)$ is finite, such that
$$
\mathrm{top}(s)+\nu_1(s)\,\omega+\sum_{i\ \text{in the set}}\mathrm{cap}(s+i)\,\big(1-\ell^i\omega\big)_+\ \le\ \nu_1(s)\,\frac{\ell}{\ell^2-1}
$$
(III.126). It relates to Lemma 6 of §III.5 as follows.

1. If $d_{\rm top}(s)$ is finite, take the set of all odd $i<d_{\rm top}(s)$. Then (III.126) is (III.94) of Lemma 6, with $A=\nu_1(s)$, $c_i=\mathrm{cap}(s+i)$ and $d_{\rm top}(s)$ as the odd bound $J$; here $\mathrm{top}(s)$ is the whole second line of (III.83), the right side of (III.94), and $\nu_1(s)\ell/(\ell^2-1)=\gamma A$. Both assert only that some $\omega$ exists; neither holds for every $\omega\ge\ell^{-d_{\rm top}(s)}$: for $\nu_1(s)=9$, $\ell=3$, $d_{\rm top}(s)=1$ one has $\mathrm{top}(s)=\frac38$, $\gamma A=\frac{27}8$, both hold with equality at $\omega=\frac13$ and both fail at $\omega=\frac38$. A larger set gives nothing more, because the terms with $i\ge d_{\rm top}(s)$ vanish when $\omega\ge\ell^{-d_{\rm top}(s)}$.
2. If $d_{\rm top}(s)=\infty$, the Lean statement is the remark after Lemma 6, except that the Lean allows any finite set of odd $i$, while the remark has the restriction $\ell^i\le\nu_1(s)$.
3. The Lean has $\ell$ any integer $\ge2$, and $\nu_1$, $\mathrm{cap}$ natural numbers.

## Proof

Transcribed from the source (the passage that gives the argument):

*The statement `asmA_top`.* The final theorem uses this statement for the top row (it is marked as used in the seventh run of the dependency computation). It was read and compared with Lemma 6 of §III.5. In this paragraph $s$ is a site, $\ell$ is the prime, and $\nu_1$, $\mathrm{cap}$, $\mathrm{top}$, $d_{\rm top}$ are as in §III.5, §1; $i$ is an odd integer. The Lean statement is: for every site $s$ and every finite set of odd integers $i\ge1$ there is a real number $\omega\ge0$, with $\omega\ge\ell^{-d_{\rm top}(s)}$ if $d_{\rm top}(s)$ is finite, such that
$$
\mathrm{top}(s)+\nu_1(s)\,\omega+\sum_{i\ \text{in the set}}\mathrm{cap}(s+i)\,\big(1-\ell^i\omega\big)_+
\ \le\ \nu_1(s)\,\frac{\ell}{\ell^2-1}. \tag{III.126}
$$
 It relates to Lemma 6 of §III.5 as follows.

1.  *If $d_{\rm top}(s)$ is finite*, take the set of all odd $i<d_{\rm top}(s)$. Then (III.126) is (III.94) of that lemma, with $A=\nu_1(s)$, $c_i=\mathrm{cap}(s+i)$ and with $d_{\rm top}(s)$ as the odd bound $J$ of the lemma: the same statement. Here $\mathrm{top}(s)$ is the whole of the second line of (III.83): the sum over odd $h<d_{\rm top}(s)$ and the sum of $\nu_1(s)/\ell^h$ over odd $h>d_{\rm top}(s)$ (the Lean development's `topTerm` has both). It is the right side of (III.94), and $\nu_1(s)\,\ell/(\ell^2-1)=\gamma A$, with $\gamma=\ell/(\ell^2-1)$ as in §III.5. So (III.126) is (III.94) with $\mathrm{top}(s)$ moved to the left. Both assert only that some $\omega$ exists; neither holds for every $\omega\ge\ell^{-d_{\rm top}(s)}$. For example, for $\nu_1(s)=9$, $\ell=3$, $d_{\rm top}(s)=1$ one has $\mathrm{top}(s)=\frac38$ and $\gamma A=\frac{27}8$; both hold with equality at $\omega=\frac13$ and both fail at $\omega=\frac38$. A larger set gives nothing more, because the terms with $i\ge d_{\rm top}(s)$ vanish when $\omega\ge\ell^{-d_{\rm top}(s)}$. The Lean proof takes the same radius as the proof of the lemma: $\omega=\ell^{-i_0}$, where $i_0$ is the least odd $i<d_{\rm top}(s)$ with $\mathrm{cap}(s+i)\ge\nu_1(s)/\ell^i$, and $i_0=d_{\rm top}(s)$ if there is none.

2.  *If $d_{\rm top}(s)=\infty$*, the Lean statement is not Lemma 6, which has a finite bound. It is the remark after Lemma 6. The Lean allows any finite set of odd $i$; the remark has the restriction $\ell^i\le\nu_1(s)$, and the Lean does not.

3.  The Lean has $\ell$ any integer $\ge2$, and $\nu_1$, $\mathrm{cap}$ natural numbers.

(Tested: $25600$ exact cases for (a), $30000$ for the radius; and $40000$ further exact cases in which the two inequalities were evaluated from the definitions at the radius of the lemma and at an arbitrary $\omega$, and agreed.)

*The statement `lemma_R_log_loss`.* The final theorem also uses this statement (seventh run). It is the bound for one Taylor coefficient on the route of the final theorem. Its comparison with Proposition 5 is in §III.5, in the paragraph on the declarations the final theorem depends on: Proposition 5 is the stronger of the two bounds for a coefficient. The formal statement (`LemmaRA`, in the file `GaussJetBounds/StatementG.lean`) is for a multi-index whose entries are all at most an integer $a\ge1$, and it assumes a test on the pure monomials below the multi-index. Its exponent has the explicit loss $|\iota|\,(\log_\ell a+1)$, where $\iota$ is the finite index set of the variables and $\ell$ is the prime. (In this sentence $a$ is the bound of the Lean statement.)

We now prove what is elementary: three comparisons of losses, and then an inequality of the shape of (III.80) at the `signal` primes.
