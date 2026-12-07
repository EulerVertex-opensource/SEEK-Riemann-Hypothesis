---
type: lemma
title: "Local entire factorization along the unit circle"
status: draft
source:
  kind: note
depends_on: [grh_weight_minors_eq_det_zpow_mul_prod]
uses_definitions: [grh_weight_minors, grh_lower_mask, grh_entry_mask, grh_is_k_dominant, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eventually_exists_torus_entire_factor"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "146-162"
  statement_hash: "1bcbf102b7d5"
  proof_hash: "d77d1728c90b"
---

## Statement

Let $`N`$ be a finite index set, let $`\varepsilon\colon N\to\mathbb Z^\times=\{-1,1\}`$, and let $`o,w\colon N\to\mathbb Z`$. Assume that $`o`$ is injective and that $`w_j\le w_i`$ whenever $`\varepsilon_i=\varepsilon_j`$ and $`o_i< o_j`$, that is, $`w`$ is $`K`$-dominant for $`o`$. Let $`P\subseteq M_N(\mathbb C)`$ be a neighborhood of the identity matrix $`I`$.

Write $`\mathfrak k_{\varepsilon,\mathbb C}`$ for the algebra of block-diagonal matrices $`x`$, with $`x_{ij}=0`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. For $`t\in\mathbb Z`$, put $`S_t=\{i\in N:w_i\ge t\}`$ and let $`m_w`$ be the [weight-minor function](../definitions/grh_weight_minors.md)

```math
m_w(x)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}\frac{\det x_{S_t,S_t}}{d_t(x)},\qquad d_t(x)=\begin{cases}\det x,&t\le 0,\\1,&t>0.\end{cases}
```

Here the empty principal minor is $`1`$, division uses item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and the finite product over $`\mathbb Z`$ multiplies the factors different from $`1`$ when there are finitely many and has value $`1`$ otherwise.

There is a neighborhood $`U`$ of $`I`$ such that for every $`x\in U\cap\mathfrak k_{\varepsilon,\mathbb C}`$ there exist an entire map $`A\colon\mathbb C\to M_N(\mathbb C)`$ and an invertible matrix $`b\in\mathfrak k_{\varepsilon,\mathbb C}`$ with $`b_{ij}=0`$ whenever $`o_j< o_i`$. They satisfy $`A(0)=I`$, $`A(s)\in P`$ for all $`s\in\mathbb C`$ with $`|s|\le 1`$, and

```math
m_w(x)=\prod_{i\in N} b_{ii}^{w_i}.
```

For every $`s\in\mathbb C`$ with $`|s|=1`$, set $`D(s)=\mathrm{diag}_{i\in N}(s^{o_i})`$. Then

```math
D(s)x=A(s)\bigl(D(s)b\bigr).
```

## Proof

Let $`\mathrm{pr}^{<}_{\varepsilon,o}`$ be the [lower mask](../definitions/grh_lower_mask.md), which keeps $`Z_{ij}`$ exactly when $`o_j< o_i`$ and $`\varepsilon_i=\varepsilon_j`$, and sets the other entries to zero. Write $`L=\mathrm{pr}^{<}_{\varepsilon,o}`$. On the full matrix space $`M_N(\mathbb C)`$, regarded as a real vector space, consider the polynomial map

```math
F(Z)=(I+LZ)(I+Z-LZ).
```

Both factors equal $`I`$ at $`Z=0`$. Since $`L`$ is real-linear, the product rule gives the strict derivative $`DF(0)[H]=LH+(H-LH)=H`$. The real inverse function theorem gives a local inverse $`\psi`$ with $`\psi(I)=0`$ and $`D\psi(I)=\mathrm{id}`$. In particular $`\psi`$ is continuous at $`I`$. Shrink its neighborhood so that each $`x`$ there is invertible. For such an $`x`$ put $`Z=\psi(x)`$. Then

```math
C=I+LZ,\qquad b=I+Z-LZ,\qquad x=F(Z)=Cb.
```

Both factors are invertible since $`\det C\det b=\det x\ne0`$. The mask makes $`C`$ block diagonal for the signs. If $`x`$ is also block diagonal, then $`C^{-1}`$ preserves each sign block and so does $`b=C^{-1}x`$. For $`o_j< o_i`$ with equal signs, $`(LZ)_{ij}=Z_{ij}`$ gives $`b_{ij}=0`$. For unequal signs the same entry vanishes by block diagonality. Thus $`b`$ is upper triangular for $`o`$.

For any $`Z\in M_N(\mathbb C)`$, define $`H(Z,s)`$ entrywise by

```math
H(Z,s)_{ij}=I_{ij}+s^{\max(o_i-o_j,0)}(\mathrm{pr}^{<}_{\varepsilon,o}Z)_{ij},
```

where the exponent is a natural number. For fixed $`Z`$, the entries are polynomials in $`s`$, so $`H(Z,\cdot)`$ is entire. Any nonzero masked entry has $`o_i-o_j>0`$. It follows that $`H(Z,0)=I`$ for every $`Z`$. Also $`H(0,s)=I`$ for every $`s`$, and $`H`$ is jointly continuous by the entry formula. Let $`K=\{s\in\mathbb C:|s|\le 1\}`$. Since $`K`$ is compact and $`P`$ is a neighborhood of $`H(0,s)=I`$ for every $`s\in K`$, the tube lemma for a compact slice gives a neighborhood of $`0`$ on which $`H(Z,s)\in P`$ holds simultaneously for all $`s\in K`$. By continuity of $`\psi`$ at $`I`$ and $`\psi(I)=0`$, we can intersect the chart neighborhood with a neighborhood on which $`\psi(x)`$ belongs to this neighborhood of $`0`$. For each $`x`$ in the resulting neighborhood that belongs to $`\mathfrak k_{\varepsilon,\mathbb C}`$, take $`A(s)=H(\psi(x),s)`$. This gives all the required analytic and disk conditions.

Fix an integer $`t`$ and take $`j\in S_t`$. If $`b_{kj}\ne0`$, then $`\varepsilon_k=\varepsilon_j`$ and $`o_k\le o_j`$. Equality gives $`k=j`$ by injectivity of $`o`$, and strict inequality gives $`w_k\ge w_j`$ by dominance. In either case $`w_k\ge w_j\ge t`$, so $`k\in S_t`$. Thus only indices in $`S_t`$ contribute to the matrix product on $`S_t\times S_t`$, giving

```math
(Cb)_{S_t,S_t}=C_{S_t,S_t}\,b_{S_t,S_t}.
```

In increasing order of $`o`$, the first factor is unit lower triangular and the second is upper triangular. Taking determinants gives $`\det x_{S_t,S_t}=\prod_{i\in S_t}b_{ii}`$. The same triangularity on all of $`N`$ gives $`\det x=\det b=\prod_{i\in N}b_{ii}\ne0`$, so every $`b_{ii}`$ is nonzero.

Choose integers $`a\le 0\le u`$ with $`a\le w_i\le u`$ for every $`i`$, which is possible since $`N`$ is finite. As $`\det x\ne0`$, the [finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md) gives

```math
m_w(x)=(\det x)^a\prod_{a< t\le u}\det x_{S_t,S_t}.
```

Each $`b_{ii}`$ contributes exponent $`a`$ from the determinant and one more for each integer $`t`$ with $`a< t\le w_i`$. Its total exponent is $`a+(w_i-a)=w_i`$, giving $`m_w(x)=\prod_{i\in N}b_{ii}^{w_i}`$. If $`N`$ is empty, every determinant and the diagonal product equal $`1`$.

Finally, if $`|s|=1`$, then $`s\ne 0`$ and $`D(s)`$ is invertible. Conjugation by $`D(s)`$ fixes $`I`$ and multiplies the $`(i,j)`$ entry of $`\mathrm{pr}^{<}_{\varepsilon,o}\psi(x)`$ by $`s^{o_i}s^{-o_j}=s^{o_i-o_j}`$. On the entries kept by $`\mathrm{pr}^{<}_{\varepsilon,o}`$, the difference $`o_i-o_j`$ is positive, so this integer power equals the natural-number power in $`H`$. All other entries of $`\mathrm{pr}^{<}_{\varepsilon,o}\psi(x)`$ vanish. Consequently $`D(s)CD(s)^{-1}=A(s)`$, and $`x=Cb`$ gives $`D(s)x=A(s)(D(s)b)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean#L146-L162)

```lean
/-- For o injective and P true near 1, each block diagonal x near 1 has diag(s^o)x =
A(s)diag(s^o)b on |s| = 1, with A entire, A(0) = 1, P(A(s)) on |s| ≤ 1, b block diagonal,
invertible, triangular for o, m_w(x) = ∏ b_ii^{w_i} for K-dominant w. -/
lemma eventually_exists_torus_entire_factor (hw : IsKDominant ε o w) (hP : P ∈ 𝓝 1) : ∀ᶠ x in 𝓝 1,
  x ∈ blockDiagAlg ε → ∃ A : ℂ → _, ∃ b ∈ blockDiagAlg ε, IsBorelMatrix o b ∧
  (∀ s, AnalyticAt ℂ A s) ∧ A 0 = 1 ∧ (∀ s ∈ closedBall 0 |1|, A s ∈ P) ∧ weightMinors w
  x = diagChar w b ∧ ∀ s : Circle, letI d := diagonal (s.1 ^ o ·); d * x = A s * (d * b) := by
  let A Z s := 1 + of fun i j ↦ s ^ (o i - o j).toNat * lowerMask ε o Z i j
  have ⟨ψ, ⟨d, z⟩, r⟩ :=
    exists_borel_chart ε o ((lowerMask ε o).restrictScalars ℝ) (hasStrictFDerivAt_sub_const (-1))
    (by simp; grind); filter_upwards [r, d.continuousAt ((isCompact_closedBall 0
    |1|).eventually_forall_mem A P fun s _ ↦ by convert hP; aesop)] with x r p hx
  have ⟨b, ⟨a, c⟩, e⟩ := r hx; refine ⟨_, _, c, b, Differentiable.analyticAt (differentiable_pi.2
    (by simp [A, differentiable_pi, -entryMask])), ext (by simp [A]; lia),
    p, ?_, ?_⟩ <;> nth_rw 1 [e]
  simpa [↓hw.weightMinors_oppBorel_mul ho b.2 a
    (by rw [IsBorelMatrix, det_eq_prod_diag_of_blockTriangular (neg_injective.comp ho)] <;> simp <;>
    bound)] using hw.weightMinors_mul_borel ho (IsHermInvolution.det_ne_zero 1) c b
  simp_intro s [← mul_assoc]; congr 1 with; simp [A, ← zpow_natCast]
  grind [zpow_sub₀, coe_ne_zero, zpow_ne_zero]
```
