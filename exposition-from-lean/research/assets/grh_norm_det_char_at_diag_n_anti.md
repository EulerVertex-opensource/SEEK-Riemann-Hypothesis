---
type: lemma
title: "The N-adic norm of the determinant character is nonincreasing in the weight"
status: draft
source:
  kind: note
depends_on: [grh_norm_p_eq_inv]
uses_definitions: [grh_det_char_at, grh_is_split_level_diag_n, grh_local_char_2, grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.norm_detCharAt_diagN_anti"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "451-455"
  statement_hash: "6d37b33941ca"
  proof_hash: "dc8171da176c"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`I`$ and $`J`$ be finite index sets, let $`P`$ and $`S`$ be finite sets of finite places of $`E`$, and let $`N`$ be a prime natural number. Assume that $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md). Thus, writing $`\bar w`$ for the conjugate of $`w`$, for every $`w\in P`$ we have $`\bar w\notin P`$, the residue field at $`w`$ has cardinality $`N`$, and the normalized additive valuation of $`N`$ in $`E_w`$ is $`1`$. For every finite place $`w`$, its prime ideal contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

For a finite index set $`A`$, let $`\mathrm{diag}(1_A,N_S)`$ be the invertible [diagonal matrix](../definitions/grh_is_split_level_diag_n.md) over $`\prod_{w\in P}E_w`$ indexed by $`A\sqcup\{*\}`$. At $`w\in S\cap P`$ it is diagonal with entry $`N`$ at $`*`$ and entry $`1`$ at every index in $`A`$. At $`w\in P\setminus S`$ it is the identity. Let $`\iota\colon\mathbb C\to\mathbb C_N`$ be a unital ring homomorphism into the field of $`N`$-adic complex numbers, let $`\chi`$ be a unitary Hecke character of $`E`$, and let $`k,k'\in\mathbb N`$ with $`k\le k'`$. Write $`\chi_w`$ for the restriction of $`\chi`$ to ideles supported at $`w`$. For an invertible matrix $`g=(g_w)_{w\in P}`$ and $`r\in\mathbb N`$, the [norm-twisted determinant character](../definitions/grh_det_char_at.md) is

```math
(\chi\lvert\cdot\rvert^{-r/2})_P(\det g)=\prod_{w\in P}\chi_w(\det g_w)\bigl(\sqrt{|\det g_w|_w}\bigr)^{-r}\in\mathbb C^\times,
```

where $`|\cdot|_w`$ is the local norm and the square root is the positive real square root. Then, viewing the character values as complex numbers,

```math
\bigl|\iota\bigl((\chi\lvert\cdot\rvert^{-k'/2})_P(\det\mathrm{diag}(1_I,N_S))\bigr)\bigr|_N
\le \bigl|\iota\bigl((\chi\lvert\cdot\rvert^{-k/2})_P(\det\mathrm{diag}(1_J,N_S))\bigr)\bigr|_N.
```

## Proof

For each $`w\in P`$, the determinant of the diagonal matrix $`\mathrm{diag}(1_A,N_S)_w`$ is the product of its diagonal entries. It equals $`d_w=N`$ in $`E_w`$ if $`w\in S`$, and $`d_w=1`$ otherwise, for every finite $`A`$. This computation also holds for $`A=\varnothing`$, when the matrix has just the distinguished entry. Each $`d_w`$ is nonzero since $`N`$ is prime and $`E_w`$ has characteristic zero. Thus the determinant is a unit in the product of the local fields. On these units, the [local character](../definitions/grh_local_char_2.md) $`\chi_{P,-r}`$ evaluates as the product of the local character and square-root norm factors, with $`\chi_w(x)=\chi_f([x]_w)`$ obtained from the finite part $`\chi_f`$ by composition with the embedding of local units as finite ideles $`x\mapsto[x]_w`$. Composing with the determinant and using exponent $`-r`$ gives the displayed formula for $`(\chi\lvert\cdot\rvert^{-r/2})_P\circ\det`$.

For $`w\in P\cap S`$, the formula for the norm of a nonzero element of a finite-place completion gives $`|d_w|_w=q_w^{-1}=N^{-1}`$. Indeed, the split-level conditions say that the logarithm of the multiplicative valuation of $`N`$ is $`-1`$ and that $`q_w=N`$. At the other places of $`P`$, $`|d_w|_w=1`$. Set $`b_w=(\sqrt{|d_w|_w})^{-1}\in\mathbb R_{>0}`$ and view it in $`\mathbb C`$. Then $`b_w^2=N`$ for $`w\in P\cap S`$ and $`b_w^2=1`$ for $`w\in P\setminus S`$. The unital ring map $`\iota`$ preserves squares and images of natural numbers. By multiplicativity of the $`N`$-adic norm and the value $`\|N\|=N^{-1}`$ of the norm of the prime in an $`N`$-adic normed field,

```math
|\iota(b_w)|_N^2=|\iota(b_w^2)|_N=
\begin{cases}
N^{-1},&w\in P\cap S,\\
1,&w\in P\setminus S.
\end{cases}
```

It follows that $`0\le |\iota(b_w)|_N\le 1`$. Since $`k'-k`$ is a nonnegative integer, multiplying $`|\iota(b_w)|_N^k`$ by $`|\iota(b_w)|_N^{k'-k}`$ can only decrease it. The other factor, $`|\iota(\chi_w(d_w))|_N`$, is nonnegative and is the same for both weights and index sets. Applying $`\iota`$ to the formula for $`(\chi\lvert\cdot\rvert^{-r/2})_P\circ\det`$ and taking norms gives

```math
\bigl|\iota\bigl((\chi\lvert\cdot\rvert^{-r/2})_P(\det\mathrm{diag}(1_A,N_S))\bigr)\bigr|_N
=\prod_{w\in P}|\iota(\chi_w(d_w))|_N\,|\iota(b_w)|_N^r.
```

Multiplying the factorwise inequalities for $`r=k'`$ and $`r=k`$ proves the claim, with empty products equal to $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L451-L455)

```lean
/-- Let P satisfy `IsSplitLevel`, ι : ℂ → ℂ_N be a ring map, k ≤ k′. At g = diag(1, …, 1, N) on S
(of any ranks), the N-adic size of ι(∏_{w∈P} χ_w(det g)·|det g|_w^(−k/2)) does not increase
from k to k′. -/
lemma norm_detCharAt_diagN_anti {ι : ℂ →+* ℂ_[N]} {χ k k'} (e : k ≤ k') :
    ‖ι (detCharAt χ k' (h.diagN n S))‖ ≤ ‖ι (detCharAt χ k (h.diagN n' S))‖ := by
  simp [diagN]; simp [-prod_mul_distrib, localChar]; gcongr; simp
  rw [← one_le_sq_iff₀ (by simp), ← norm_pow, ← map_pow]; norm_cast
  split <;> simp [norm_locField_eq_q_zpow, h.2, h.3, norm_p_eq_inv, NeZero.one_le]
```
