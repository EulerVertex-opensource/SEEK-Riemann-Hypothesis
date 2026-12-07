---
type: lemma
title: "Parameter compatibility for the auxiliary pair"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound, grh_card_row_index, grh_card_v, grh_hc_parameter_eq_of_steps, grh_varsigma_strict_anti, grh_diagram_weight_apply, grh_is_hc_param_param_v, grh_param_w_lt_iff, grh_card_filter_basis_number, grh_card_neg_signs_w, grh_has_gap, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_gap_param_w, grh_has_gap_neg, grh_reindex_equiv]
uses_definitions: [grh_lift_index, grh_aux_pair, grh_param_w, grh_data_t, grh_data_w, grh_signs_w, grh_pos_rank, grh_row_parameter, grh_hc_parameter, grh_basis_number, grh_pair_sign, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_fits_params, grh_row_index, grh_param_v, grh_formalization_conventions, grh_parameters_c, grh_data_h2, grh_data_k, grh_hc_param_has_gap, grh_space_w]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.fitsParams_auxPair"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "58-71"
  statement_hash: "73c099d8014a"
  proof_hash: "0ff71638c626"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be an admissible datum for these parameters, let $`\vartheta\in \mathrm{Tame}(D)`$, and let $`j\in\mathbb N`$ satisfy $`1\le j\le m_D`$. Put $`O=O_D(\vartheta,j)`$ and $`\ell=l_W`$. Then $`O`$ satisfies the parameter compatibility conditions for $`\ell`$.

More explicitly, write $`r=r_D`$, $`t=t_{\mathrm{aux},D}`$, $`n=r+t`$, and let $`I_W=I_{Y_0}`$ and $`I_V=I_W\sqcup\{0,\ldots,t-1\}`$ be the index sets of the two spaces. Write $`\epsilon(c)=\varepsilon_O(c)`$ for $`c\in I_W`$, $`r_\pm=\#\{c\in I_W:\epsilon(c)=\pm1\}`$, and, at each infinite place $`\tau`$ of $`E_D`$, put $`q_\tau=l_V(\tau,\cdot)`$, $`e_\tau=\mathrm{wt}_O(\tau)`$, and $`\ell_\tau=l_W(\tau,\cdot)`$. The correspondence field requires that, for every such $`\tau`$, the doubled parameters $`q_\tau`$ with all signs positive and $`-\ell_\tau`$ with signs $`\epsilon`$ both have gap $`500(n+r)^3`$. A doubled parameter $`f`$ on a signed index set of size $`d`$ has gap $`g`$ if it is injective, each $`f(i)+d-1`$ is even, and $`|f(i)-f(i')|\ge 2g`$ for indices of opposite sign. The centered parameters in this correspondence are

```math
X_\tau(x)=q_\tau(x)-2r_-+r,\qquad Y_\tau(c)=-\ell_\tau(c)-2\bigl(n-\lfloor n/2\rfloor-e_\tau\bigr)+n.
```

A pair $`(x,c)\in I_V\times I_W`$ is matched if $`X_\tau(x)=-Y_\tau(c)`$ and $`\epsilon(c)X_\tau(x)>|n-r|`$. At each $`\tau`$, every $`x`$ has a matched $`c`$ or satisfies $`|X_\tau(x)|<n-r`$, and every $`c`$ has a matched $`x`$ or satisfies $`|Y_\tau(c)|<r-n`$. The other fields require, for every $`\tau`$ and $`c\in I_W`$,

```math
\mathrm{ord}_{O,\mathrm{src}}(c)=\#\{c'\in I_W:\epsilon(c')=\epsilon(c),\ \epsilon(c)\ell_\tau(c)<\epsilon(c)\ell_\tau(c')\},
```

and, for every $`\tau`$ and $`i\in\mathbb N`$, require $`k^+_O(\tau,i)=0`$ if $`r_+<i`$ and $`k^-_O(\tau,i)=0`$ if $`r_-<i`$.

## Proof

Set $`m=m_D`$, $`k=(r+1)\mathbin{\dot{-}}m`$, $`a=(k+j)\mathbin{\dot{-}}1`$, and $`h_2=r^8`$, where $`\mathbin{\dot{-}}`$ denotes truncated natural-number subtraction ([Definitions A.353](../definitions/grh_data_k.md) and [A.355](../definitions/grh_data_h2.md)). By admissibility ([Definition A.373](../definitions/grh_data_2.md)), $`s\ge22`$ and $`s\le32L`$, where $`L=L_X=\log x^{(D)}`$. Thus $`L\ge11/16`$. The size bounds give $`m\le2\exp(L/2)\le\exp(5L)\le r`$, since $`\exp(9L/2)\ge1+9L/2>2`$. We also have $`r\ge\exp(55/16)>10`$, since $`1+55/16+(55/16)^2/2>10`$. Hence $`k=r+1-m`$, $`a=r-m+j`$, and $`1\le a\le r`$. Since $`r`$ is a power of $`3`$ and $`t=5r`$ ([Definition A.354](../definitions/grh_data_t.md)), both are odd and $`n`$ is even. Put $`H=\lfloor t/2\rfloor`$. Then $`t=2H+1`$ and $`h_2=r^8>t/2\ge H`$. The datum gap is $`h_D=2h_2`$ (“Gap of the admissible data”).

The bounds in “logarithmic bounds for the scales of an admissible datum” give upper exponents $`5L+3`$ for $`r`$ and $`5L+8`$ for $`t`$, and lower exponent $`40L`$ for $`h_D`$. By “arithmetic rules and constants for logarithmic bounds”, applying the sum rule twice to $`r+t+r`$ gives upper exponent $`5L+10`$. Cubing and multiplying by $`500`$ gives upper exponent $`3(5L+10)+500=15L+530`$. By admissibility ([Definition A.373](../definitions/grh_data_2.md)), $`L\ge100\log L_B\ge10^{14}c(P)`$. The definition of $`c(P)`$ (“The parameter constant from the jet-conjugate generator theorem”) gives $`c(P)\ge1`$, since its summands are nonnegative and one of them is $`2d_P+6`$. Thus $`15L+530<40L`$. [Lemma A.343](grh_le_of_has_log_bound.md) gives $`g:=500(n+r)^3\le h_D`$.

Fix an infinite place $`\tau`$. Write $`S(i)=l^{\mathrm{row}}(\tau,i)`$ for the row parameter (“Row parameter at an infinite place”), $`w=w^{\mathrm{stage}}(j,\tau)`$ ([Definition A.360](../definitions/grh_data_w.md)), and $`b(c)=\beta_{D,\mathrm{row}}(c)`$ for the basis numbering (“A chosen numbering of the basis indices of $`Y_0`$”). The function $`S`$ is strictly decreasing by “Strict decrease of the row parameter at every infinite place”. By [Definition A.443](../definitions/grh_aux_pair.md), the sign of $`c`$ is positive for $`b(c)<a`$ and negative for $`b(c)\ge a`$. Since $`b`$ is a bijection onto $`\{0,\ldots,r-1\}`$, we have $`r_+=a`$ and $`r_-=r-a`$. At $`i=a-1,a`$, the second branch of the row parameter uses weight indices $`j,j+1`$, respectively, because $`a=k+j-1`$ and $`j\ge1`$. Since $`w^{\mathrm{stage}}(j+1,\tau)=w+2h_2`$, we obtain

```math
S(a-1)=h_2-w,\qquad S(a)=-h_2-w.
```

Put $`B=H-w`$, $`C=-w-H`$, and $`[z]_+=\max(z,0)`$. Then $`S(a-1)>B\ge C>S(a)`$. The column counts $`F(i)=k^+_O(\tau,i)`$ and $`G(i)=k^-_O(\tau,i)`$ satisfy the formulas of [Definition A.443](../definitions/grh_aux_pair.md)

```math
\begin{aligned}
F(i)&=\bigl[S(i\mathbin{\dot{-}}1)-\max(S(i),B)-1\bigr]_+,\\
G(i)&=\bigl[\min(S((r\mathbin{\dot{-}}i)\mathbin{\dot{-}}1),C)-S(r\mathbin{\dot{-}}i)-1\bigr]_+.
\end{aligned}
```

If $`i>a`$, then $`S(i\mathbin{\dot{-}}1)\le S(a)<B`$, so $`F(i)=0`$. If $`i>r-a`$, then $`r\mathbin{\dot{-}}i<a`$ because $`a\ge1`$. Therefore $`S(r\mathbin{\dot{-}}i)\ge S(a-1)>C`$, so $`G(i)=0`$. This proves both column bounds.

Use the fixed enumeration of $`I_V`$, whose size is $`n`$ by “Cardinality of the disjoint union of row and auxiliary indices”, and write $`q(p)`$ for the entry of $`q_\tau`$ at position $`p`$. Its column multiplicities are $`\kappa(i)=F(i)+G(n\mathbin{\dot{-}}i)`$ and its determinant exponent is $`d_\tau=-\sum_{1\le i<n}G(i)`$. The definition in “Doubled Harish–Chandra parameter on $`V`$” gives

```math
q(p)=2\left(d_\tau+\sum_{p<i<n}\kappa(i)\right)+n-1-2p.
```

We claim that for $`0\le p<n`$,

```math
q(p)=A(p):=
\begin{cases}
r+2(S(p)+w-a),&p<a,\\
r+2(H-p),&a\le p<a+t,\\
r+2(S(p-t)+w-a),&a+t\le p<n.
\end{cases}
```

At $`p=a`$, all $`F(i)`$ in the sum vanish. Replacing $`i`$ by $`n-i`$ gives $`\sum_{1\le i<n-a}G(i)=\sum_{1\le i<n}G(i)`$ because $`G(i)=0`$ for $`i>r-a`$ and $`r-a<n-a`$. This sum cancels $`d_\tau`$, giving $`q(a)=n-1-2a=r+2(H-a)=A(a)`$.

For $`1\le i<n`$, the following cases give $`A(i-1)-A(i)=2(\kappa(i)+1)`$. Whenever $`i<a+t`$, we have $`n-i>r-a`$, so $`G(n-i)=0`$.
- If $`i<a`$, then $`S(i)>B`$, and strict decrease of the integer values gives $`F(i)=S(i-1)-S(i)-1`$. The first branch gives step $`2(S(i-1)-S(i))`$.
- If $`i=a`$, then $`F(a)=S(a-1)-B-1`$, and the step into the middle branch is $`2(S(a-1)-B)`$.
- If $`a<i<a+t`$, both column contributions vanish, and the step is $`2`$.
- If $`i=a+t<n`$, then $`F(i)=0`$ and $`G(n-i)=C-S(a)-1`$. The step into the last branch is $`2(C-S(a))`$, using $`t=2H+1`$.
- If $`a+t<i<n`$, then $`S(i-t-1)\le S(a)<C`$, so $`F(i)=0`$ and $`G(n-i)=S(i-t-1)-S(i-t)-1`$. The last branch gives step $`2(S(i-t-1)-S(i-t))`$.

Subtracting the two successive formulas for $`q`$ gives $`q(i-1)-q(i)=2(\kappa(i)+1)`$ for $`1\le i<n`$, since only the term $`\kappa(i)`$ leaves the sum. Thus

```math
q(i-1)-A(i-1)=q(i)-A(i)\qquad(1\le i<n).
```

So $`q-A`$ is constant on $`\{0,\ldots,n-1\}`$. The index $`a`$ is in this set because $`1\le a\le r<n`$, and $`q(a)=A(a)`$, so $`q(p)=A(p)`$ for every $`0\le p<n`$. When $`a=r`$, the last branch is empty and every adjacent pair still falls in one of the preceding cases.

For the correspondence field, the recurrence with $`\kappa(i)\ge0`$ makes $`q(p)`$ strictly decreasing in $`p`$, so $`q_\tau`$ is injective under the fixed enumeration. The formula for $`q(p)`$ gives $`q(p)+n-1`$ even. Because the signs on $`I_V`$ are all positive, there are no opposite-sign pairs to check, so $`q_\tau`$ has gap $`g`$ in the sense of [Definition A.577](../definitions/grh_hc_param_has_gap.md). On $`I_W`$, the signs of $`O`$ are those of $`W_j`$ ([Definition A.430](../definitions/grh_space_w.md)), so $`\ell_\tau`$ has gap $`h_D`$ by “the weight gap for the lift-space signs”. Negation preserves injectivity, parity, and all absolute differences, as in “Negation preserves the Harish-Chandra gap condition”. Every opposite-sign separation of $`-\ell_\tau`$ is therefore at least $`2h_D\ge2g`$, giving gap $`g`$ for $`-\ell_\tau`$.

Since $`e_\tau=-w`$ by [Definition A.443](../definitions/grh_aux_pair.md), $`n`$ is even, $`r_-=r-a`$, and $`\ell_\tau(c)=2S(b(c))`$ by [Definition A.314](../definitions/grh_param_w.md), the centered parameters are

```math
X_\tau(x)=q(p)-r+2a,\qquad Y_\tau(c)=-2(S(b(c))+w),
```

where $`p`$ is the position of $`x`$. For $`c`$ with $`b(c)<a`$ choose $`p=b(c)`$, and for $`b(c)\ge a`$ choose $`p=b(c)+t`$. The first and last branches give $`X_\tau(x)=2(S(b(c))+w)=-Y_\tau(c)`$. In the first case $`S(b(c))+w\ge h_2`$, and in the second $`S(b(c))+w\le-h_2`$. Thus in both cases $`\epsilon(c)X_\tau(x)\ge2h_2>t=|n-r|`$, so every $`c`$ has a match. Conversely, every position $`p<a`$ or $`p\ge a+t`$ is obtained by this construction from the unique $`c`$ with $`b(c)=p`$ or $`b(c)=p-t`$, respectively. For $`a\le p<a+t`$, we have $`X_\tau(x)=2(H-(p-a))`$, so $`|X_\tau(x)|\le2H=t-1<n-r`$. This proves the matching alternatives.

Finally, when $`b(c)<a`$, the signed strict comparison among indices of the same sign selects precisely the positions $`0,\ldots,b(c)-1`$, by “The doubled row parameter reverses the order of the basis numbering”. The count is $`b(c)`$. When $`b(c)\ge a`$, the sign is negative and the comparison selects positions $`b(c)+1,\ldots,r-1`$. The count is $`r-1-b(c)`$. These are the two prescribed values of $`\mathrm{ord}_{O,\mathrm{src}}(c)`$ in [Definition A.443](../definitions/grh_aux_pair.md). Since $`\tau`$ was arbitrary, all four conditions follow.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L58-L71)

```lean
/-- For 1 ≤ j ≤ m the real types match: the auxiliary pair (W_j, V_j) satisfies `AuxPair.FitsParams`
for the doubled parameter `Data.paramW` on W_j. -/
lemma Data.fitsParams_auxPair ϑ (j : D.LiftIndex) : (D.auxPair ϑ j).FitsParams D.paramW := by
  have := D.card_V; let a := D.posRank j; let u p := ite (p < a) 0 D.t
  have L τ x : (D.auxPair ϑ j).paramV τ x = _ := hcParameter_eq_of_steps τ (fun p ↦
    D.r + 2 * ite (u p ≤ p - a) (D.rowParameter τ (p - u p) + D.w j τ - a) (D.t / 2 - p))
    (fun p ↦ by clear x; grind [D.varsigma_strictAnti τ (p - u p).lt_add_one]) (q :=
    a) (by grind) (by rw [hcParameter, diagramWeight_apply, sum_subset_zero_on_sdiff,
    sum_Ico_reflect ((D.auxPair ϑ j).colsMinus τ) 1 this.le.step] <;> grind) _ (by lia)
  refine ⟨fun τ ↦ ⟨(AuxPair.isHCParam_paramV _).hasGap .., (hasGap_paramW ..).neg.mono
    (this ▸ D.le_of_hasLogBound), ?_, fun c ↦ .inl ⟨(Fintype.equivFin _).symm ⟨D.basisNumber c + u
    (D.basisNumber c), ?_⟩, ?_⟩⟩, by intros; dsimp [auxPair, signsW]; split <;> simp [paramW_lt_iff,
    tsub_tsub] <;> rw [card_filter_basisNumber] <;>
    first | rw [tsub_zero] | grind, ?_, ?_⟩ <;> simp [↓L, auxPair, ↓card_rowIndex, pairSign,
    IsMatchedPair, reindex_equiv D.basisNumber.symm, Fin.exists_iff, paramW, signsW,
    apply_ite] <;> grind [D.card_filter_basisNumber 0 a, card_neg_signsW]
```
