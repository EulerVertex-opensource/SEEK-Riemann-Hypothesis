---
type: lemma
title: "Decomposition of the conjugate lowest $K$-type into staircase and kernel weights"
status: draft
source:
  kind: note
depends_on: [grh_fits_params_aux_pair, grh_diagram_weight_apply, grh_two_mul_lowest_k_type, grh_rank_bounds_card_big_index, grh_m_even]
uses_definitions: [grh_data_2, grh_conj_hol_weight, grh_staircase_weight, grh_big_index, grh_signs_w, grh_untwisted_aux_pair, grh_kernel_weight, grh_data_w, grh_data_e, grh_row_index, grh_data_t, grh_data_k, grh_aux_pair, grh_hc_parameter, grh_aux_pair_kappa, grh_aux_pair_det_exp, grh_small_index]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.conjHolWeight_eq_add_kernelWeight"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "70-76"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md), $`j`$ a lift index ($`1\le j\le m`$), and $`\tau`$ an infinite place of the [CM field](../definitions/grh_data_e.md) $`E`$ attached to $`D`$. Write $`O_j`$ for the [untwisted auxiliary pair](../definitions/grh_untwisted_aux_pair.md) at $`j`$. With the datum's $`t`$ [↗](../definitions/grh_data_t.md) and $`k`$ [↗](../definitions/grh_data_k.md), set $`\mathrm{bigCharExp}(j)=j+\lfloor(t+k-1)/2\rfloor`$. Write $`k^+_{O_j}(\tau,\cdot)`$ for the [positive column-count function](../definitions/grh_aux_pair.md) of $`O_j`$ at $`\tau`$. The signed column family $`\delta_{+1}(k^+_{O_j}(\tau,\cdot))`$ is $`k^+_{O_j}(\tau,\cdot)`$ at sign $`+1`$ and the zero function at sign $`-1`$. Then the [conjugate holomorphic weight](../definitions/grh_conj_hol_weight.md) $`\Lambda_j(\tau)`$ decomposes as
```math
\Lambda_j(\tau) = \mathrm{staircaseWeight}\bigl(\mathrm{BigIndex}(j),\,\mathrm{signsW}(j),\,O_j.\mathrm{ord},\,\delta_{+1}(k^+_{O_j}(\tau,\cdot)),\,-(\mathrm{bigCharExp}(j) - w_j(\tau))\bigr) + \mathrm{kernelWeight}_j(\tau),
```
where $`\mathrm{staircaseWeight}`$ is the [staircase weight](../definitions/grh_staircase_weight.md), $`\mathrm{BigIndex}(j)`$ is the [enlarged index set](../definitions/grh_big_index.md), $`\mathrm{signsW}(j)`$ is the [sign function](../definitions/grh_signs_w.md) on $`W_j`$, $`w_j(\tau)`$ is the [stage weight](../definitions/grh_data_w.md), and $`\mathrm{kernelWeight}_j(\tau)`$ is the [kernel weight](../definitions/grh_kernel_weight.md) on $`V^\circ`$. The shift $`-(\mathrm{bigCharExp}(j)-w_j(\tau))`$ is taken in $`\mathbb Z`$.

## Proof

Fix $`\tau`$ and a row $`c`$ in the [row index set](../definitions/grh_row_index.md). Write $`N=r+t=6r`$, $`w=w_j(\tau)`$, $`\ell=-l_W(\tau,\cdot)`$, $`\sigma=\varepsilon(c)`$, $`o=\mathrm{ord}_{O_j}(c)`$, and $`r_\pm=\#\{a:\varepsilon(a)=\pm1\}`$. Write $`k^\pm(h)`$ for the two column counts of $`O_j`$ at $`\tau`$. The trivial twist has weight zero, so [parameter compatibility](../assets/grh_fits_params_aux_pair.md) applies at the given lift index $`j`$. The [auxiliary pair](../definitions/grh_aux_pair.md) has weight $`-w`$. Since $`N`$ is even, matching $`c`$ to position $`p`$ of the doubled parameter $`q`$ on $`V`$ gives
```math
\ell(c)=2w-X(p),\qquad X(p)=q(p)-2r_-+r,\qquad \sigma X(p)>N-r.
```

Number the positions from $`0`$ to $`N-1`$. By the [doubled parameter formula](../definitions/grh_hc_parameter.md), $`q(p)=2\lambda_p+N-1-2p`$, where $`\lambda_p`$ is the determinant exponent plus the diagram weight at $`p`$. The [diagram weight formula](grh_diagram_weight_apply.md) expresses the latter as a tail sum of nonnegative multiplicities, so $`\lambda_p`$ is nonincreasing and $`X(p)`$ strictly decreasing. Every row must match since the alternative $`|\ell(c)-2w|< r-N`$ is impossible. Every position with $`|X(p)|\ge N-r`$ must likewise match, and injectivity of the two parameters makes these matches unique. Thus the positive rows occupy the first $`r_+`$ positions and the negative rows the last $`r_-`$. In particular, $`\ell`$ increases with matched position. By the order condition, $`o`$ counts same-sign rows with smaller $`\ell`$ for $`\sigma=1`$ and larger $`\ell`$ for $`\sigma=-1`$. Hence $`p=o`$ or $`p=N-1-o`$, respectively.

For $`\ell`$, the number of smaller entries minus the number of larger entries is $`A=\sigma(2o-r+1)`$ among all rows and $`C=\sigma(2o-r_\sigma+1)`$ among rows of sign $`\sigma`$. Indeed, every positive row precedes every negative row. Compatibility gives the gap and parity hypotheses of the [formula for twice the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type, so $`2\Lambda_j(\tau)(c)=\ell(c)+A-2C`$. Substituting $`\ell(c)=2w-q(p)+2r_--r`$ and the two values of $`p`$ gives
```math
\Lambda_j(\tau)(c)=w-N/2+N\mathbf 1_{\{\sigma=-1\}}-\lambda_p.
```

By the [mixed column formula](../definitions/grh_aux_pair_kappa.md), the multiplicity at height $`h`$ in the diagram is $`k^+(h)+k^-(N-h)`$ for $`0< h< N`$. Reflecting the negative terms in the diagram sum by $`h\mapsto N-h`$ and adding the [determinant exponent](../definitions/grh_aux_pair_det_exp.md) $`-\sum_{0< h< N}k^-(h)`$ gives
```math
\lambda_p=\sum_{p< h< N}k^+(h)-\sum_{N-1-p< h< N}k^-(h).
```
Compatibility gives $`k^\pm(h)=0`$ for $`h>r_\pm`$. For a positive row, $`p=o< r_+`$ and $`N-1-p\ge r_-`$, so the negative sum vanishes. For a negative row, $`p=N-1-o\ge r_+`$, so the positive sum vanishes. Thus $`\lambda_p=\sigma\sum_{o< h< N}k^\sigma(h)`$.

For this admissible datum and lift index, the [rank and cardinality bounds](grh_rank_bounds_card_big_index.md) give $`B=|\mathrm{BigIndex}(j)|=r+9m+1`$, $`t=5r`$, and $`r+1=k+m`$ with $`k>100m+9`$. In particular $`t-9m-1>r`$, so the [index set](../definitions/grh_small_index.md) of $`V^\circ`$ has size $`S=r+(t-9m-1-r)=t-9m-1`$. Both $`B`$ and $`S`$ exceed $`r`$, and $`B+S=N`$. On a positive row only the first staircase contributes columns, and on a negative row only the kernel staircase does. Extending its sum from $`o< h< B`$ or $`o< h< S`$ to $`o< h< N`$ adds only zero terms by the support bounds. The two vacuum contributions from the cardinalities sum to $`N\mathbf 1_{\{\sigma=-1\}}`$. Finally, $`t+k-1=N-m`$ and [the lift count is even](grh_m_even.md), so the shifts add to
```math
w-j-\left\lfloor\frac{t+k-1}{2}\right\rfloor+j-\left\lfloor\frac m2\right\rfloor=w-\frac N2.
```
The sum of the staircases therefore equals $`\Lambda_j(\tau)(c)`$ at every row.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L70-L76)

```lean
@[local simp↓] lemma conjHolWeight_eq_add_kernelWeight τ : conjHolWeight j τ = staircaseWeight
  (BigIndex j) (D.signsW j) (untwistedAuxPair j).ord (Pi.single 1 ((untwistedAuxPair j).colsPlus τ))
  (-(bigCharExp j + -D.w j τ)) + kernelWeight j τ := by
  ext c; erw [conjHolWeight, eq_comm,
    (D.fitsParams_auxPair .one j).exists_isJointHarmonic.choose_spec.2.2]
  cases Int.units_eq_one_or (D.signsW j c) <;> simp [*, -Fintype.card_sum, auxPair] <;>
    rw [Finset.sum_subset (s₂ := .Ioo ((untwistedAuxPair j).ord c) (6 * D.r))] <;> grind
```
