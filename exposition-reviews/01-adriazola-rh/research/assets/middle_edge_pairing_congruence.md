---
type: lemma
title: "Averaging congruence for the middle edge pairing"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.7, \"The middle edge pairing\", pp. 30-31"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_aloc_small_and_marked_primes]
tags: [part2_determinant, section9_short_forms]
---
Work over the characteristic-zero valuation ring at the marked prime. Write $w^2=p$, $\nu=2h$, $P_0=p^o$, $c_0=k^2o\nu$ (that is, $k^2\log_p q$), and fix an integer precision $c$, eventually $5\nu c_0$. Along the cyclic letters the polynomial has degree $a$ in each group of $k$ variables. Let $t=3kc$. In the large-degree range the Frobenius substitution in one generic matrix has degree at most $D_*=\nu ak(h+2)P_0^h$, with $D_*+k<q$. At each letter choose an integral functional $I_j$ on the generic matrix polynomial ring with three properties. It is invariant under conjugation by the Levi group of the two blocks. It kills monomials whose row degree across the boundary (degree in the first row of the second block minus degree in the last row of the first) exceeds $2tP_0^h$. For a polynomial of degree at most $D_*$ whose Levi conjugates have all those coefficients in an ideal $J$, it equals $p^{c_0}$ times evaluation at the identity modulo $J$.

With $A_{J_0}$ the operator contracting the letters in $J_0$ by $I_j$ and the others by $p^{c_0}$ times identity evaluation, every high-weight coefficient of every Levi translate of the fully contracted substitution vanishes modulo $w^c$, and

$$
\langle A_{\rm all}h,h'\rangle\equiv p^{\nu c_0}\langle h,h'\rangle
\pmod {w^c}.
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument. The source retains the integral trace lemma (the third property of $I_j$) and the weight estimate on the Frobenius substitution among the local inputs.

Here the scale $p^{c_0}$ comes from diagonal weights $p^{c_0}/\binom{d}{\alpha}$ in homogeneous degree $d\le D_*$. They are integral since there are $k^2$ entries and the base-$p$ carry formula bounds the multinomial valuation by $k^2\log_p q$ for $d<q$. On degree $d$ the functional is the trace on the tensor power $(O^k)^{\otimes d}$ of the weighted coefficient operator minus its trace on the submodule generated under the block Schur algebra by tensors of row degree above the threshold. The trace on the full tensor power is the scaled evaluation at the identity by multinomial counting. For a high-weight monomial the image lies in the high-weight submodule, so the two traces agree. Conjugation invariance follows by change of basis in both traces. The remaining assertion that the restricted trace lies in $J$ under the stated coefficient condition uses finite-field interpolation and spanning of the block Schur algebra under $D_*+k\le q$. We retain this integral trace lemma among the local inputs.

Contract the generic Frobenius substitution at letters in a subset $J_0$ using $I_j$, and at its remaining letters by $p^{c_0}$ times identity evaluation. Call the resulting operator $A_{J_0}$. At $J_0=\varnothing$ it equals $p^{\nu c_0}$ times the identity. When all letters except $j$ have been contracted, the weight estimate on the generic substitution says that for a coefficient surviving modulo $w^c$,

$$
\left|\frac{\text{row weight at }j}{P_0^h}-
\text{defect of the output monomial at }j+h\right|\le t.
$$
This estimate is the local Frobenius-factor input. Levi invariance at every other letter forces its two root weights to balance, hence only the free copy appears on the left. Output defect $>3t$ forces row weight $>2tP_0^h$. Thus after all letters are contracted, each such coefficient of every Levi translate vanishes modulo $w^c$.

To compare the pairings for $J_0$ and $J_0\cup\{j\}$, first pair the remaining one-matrix polynomial with an all-edges test vector $h'$. If a high-weight monomial survives in a Levi conjugate of the one-matrix coefficient, the same inequality forces defect $>t$. Its pairing with $h'$ is divisible by $w^c$: by transpose adjointness it equals the diagonal pairing weight times that coefficient in the transpose translate of $h'$, and the all-edges depth estimate gives the divisibility. Every high-weight coefficient of the paired polynomial therefore lies in $(w^c)$. The third defining property of $I_j$ shows that insertion of $j$ preserves this pairing modulo $w^c$. Telescoping gives *[the display that follows in the source is the one stated above]*
