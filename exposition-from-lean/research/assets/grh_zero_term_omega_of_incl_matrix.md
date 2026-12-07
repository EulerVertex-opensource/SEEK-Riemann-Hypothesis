---
type: lemma
title: "Weil equivariance of the zero term along the positive-weight coordinate frame"
status: draft
source:
  kind: note
depends_on: [grh_k_adelic_mul_submatrix, grh_acts_on_frame_submatrix_rat_coord_matrix, grh_gap_zero_term_omega]
uses_definitions: [grh_weil_data, grh_rat_coord_matrix, grh_to_adele_2, grh_space_omega, grh_upsilon_u1, grh_rat_map, grh_space_2, grh_splitting, grh_splitting_zero_term, grh_k_adelic, grh_i_adelic, grh_chi_adelic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "zeroTerm_omega_of_inclMatrix"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "58-68"
  statement_hash: "4e0c00fb9b3e"
  proof_hash: "4d94ec9d1e50"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`\mathbb A=\mathbb A_E`$ be its adele ring. Let $`n,n_0`$ be finite index sets, let $`t:n\to\mathbb Z^\times`$ and $`t_0:n_0\to\mathbb Z^\times`$ be sign functions, and take $`g\in G(E,t)`$ and $`g_0\in G(E,t_0)`$. Here $`G(E,t)`$ is the product of the complex unitary groups for $`\mathrm{diag}(t)`$ at the infinite places and the unitary group for the identity form over the finite adeles. Take $`u\in U(1)(\mathbb A)=\{z\in\mathbb A:z\bar z=1\}`$. Let $`U`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`t`$ and $`t_0`$, respectively. For a space $`V`$ of signs $`s`$, its frame $`x_V`$ identifies its Gram matrix over $`E`$ with the standard adelic form, which is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. Write $`q`$ also for the standard adelic matrix of a group element $`q`$.

Let $`w:n\to\mathbb Z`$ and put $`P=\{a\in n:w(a)>0\}`$. Let $`D`$ be a [splitting](../definitions/grh_splitting.md) of $`U`$ over $`V_0`$ indexed by $`P`$, with isotropic frames $`k,l`$ paired by $`l^*J_Uk=I_P`$ and an isometric inclusion $`i:V_0\to U`$ orthogonal to both frames, with $`|n|=|n_0|+2|P|`$. Assume that the column of $`k`$ indexed by $`a\in P`$ is the standard basis vector $`e_a`$ in $`E^n`$.

Assume given a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and denote its splitting character restricted to $`U(1)(\mathbb A)`$ by $`\upsilon_{U(1)}`$ ([restriction to the norm-one ideles](../definitions/grh_upsilon_u1.md)), with values viewed in $`\mathbb C`$. Write $`Z_D:\mathcal S(U)\to\mathcal S(V_0)`$ for the [zero-term map](../definitions/grh_splitting_zero_term.md) along $`k`$, and $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) on the adelic Heisenberg model $`\mathcal S(V)`$. Set $`A=M_U(g)=x_Ugx_U^{-1}`$ and $`A_0=M_{V_0}(g_0)=x_{V_0}g_0x_{V_0}^{-1}`$, the [matrices in rational coordinates](../definitions/grh_rat_coord_matrix.md), and let $`i_{\mathbb A}`$ denote the entrywise diagonal image of the rational matrix $`i`$ in $`\mathbb A`$. For a rectangular matrix $`B`$, write $`\mathrm{Deg}_{\ge d}(v',v;B)`$ if $`B`$ has degree at least $`d`$ for the weights $`(v',v)`$, that is, if $`B_{ba}=0`$ for every row $`b`$ and column $`a`$ with $`v'(b)< v(a)+d`$. A weight written as $`0`$ is the zero function on the relevant index set.

For every $`C\in\mathrm{Mat}_{n\times n}(\mathbb A)`$ satisfying

```math
\begin{aligned}
&\mathrm{Deg}_{\ge 0}(0,w;A-C),\\
&\mathrm{Deg}_{\ge 1}(w,\min(0,w);C-I_n),\\
&\det C=u,\\
&\mathrm{Deg}_{\ge 1}(w,0;Ai_{\mathbb A}-i_{\mathbb A}A_0),
\end{aligned}
```

where the minimum is pointwise and the determinant equality is in $`\mathbb A`$, one has, for every $`f\in\mathcal S(U)`$,

```math
Z_D\bigl(\omega_U(g)f\bigr)
=\upsilon_{U(1)}(u)^{-1}\,\omega_{V_0}(g_0)\bigl(Z_D f\bigr).
```

## Proof

Put $`Q=n\setminus P`$ and let $`a=A_{P,P}`$. The first degree condition gives $`A_{bj}=C_{bj}`$ for every row $`b`$ and every column $`j\in P`$, since $`0< w(j)`$. For $`b\in Q`$ and $`j\in P`$, the second degree condition gives $`(C-I_n)_{bj}=0`$, since $`w(b)\le 0<\min(0,w(j))+1=1`$. The identity matrix has zero entries on this block. Thus $`C_{Q,P}=A_{Q,P}=0`$ and $`C_{P,P}=a`$. By the determinant of a two-block upper triangular matrix,

```math
\det C=\det a\,\det C_{Q,Q}.
```

For $`b,j\in Q`$ with $`w(b)\le w(j)`$, we have $`w(b)<\min(0,w(j))+1=w(j)+1`$. The second degree condition therefore gives $`(C_{Q,Q})_{bj}=\delta_{bj}`$. With level function $`b\mapsto-w(b)`$, this is the hypothesis of the determinant formula for block unitriangular matrices, so $`\det C_{Q,Q}=1`$. Hence $`\det a=u`$ as an adele. These determinant identities use the usual empty determinant $`1`$ when a block is empty.

Write $`x=x_U`$, $`x_0=x_{V_0}`$, let $`\tilde k=x^{-1}k_{\mathbb A}`$ be the [isotropic frame in standard adelic coordinates](../definitions/grh_k_adelic.md), let $`\tilde\iota^\vee`$ be the complement coordinate of the adelic splitting, and let $`\tilde\iota=x^{-1}i_{\mathbb A}x_0`$ be the [splitting inclusion in standard coordinates](../definitions/grh_i_adelic.md). Since the weights are integers, $`w(b)<1`$ is equivalent to $`b\in Q`$. The vanishing $`A_{Q,P}=0`$ and the coordinate-frame hypothesis give, by the [action of the positive-weight block on the isotropic frame](grh_acts_on_frame_submatrix_rat_coord_matrix.md),

```math
g\tilde k=\tilde ka.
```

To compute the action on the $`V_0`$ coordinate, put $`B=Ai_{\mathbb A}-i_{\mathbb A}A_0`$ and let $`B_P`$ be the restriction of $`B`$ to the rows in $`P`$, retaining all columns. The last degree condition says that $`B`$ vanishes in rows of weight less than $`1`$. By [multiplication by the adelic splitting matrix on positive-weight rows](grh_k_adelic_mul_submatrix.md), $`x^{-1}B=\tilde kB_P`$. Substituting the formulas for $`A`$ and $`A_0`$ yields

```math
g\tilde\iota-\tilde\iota g_0=x^{-1}Bx_0=\tilde kB_Px_0.
```

The coordinate identities of the splitting give $`\tilde\iota^\vee\tilde kX=0`$ and $`\tilde\iota^\vee\tilde\iota Y=Y`$ for conformable matrices $`X,Y`$. Multiplying the last displayed identity on the left by $`\tilde\iota^\vee`$ gives $`\tilde\iota^\vee g\tilde\iota=g_0`$.

Now let $`d\in\mathbb A^\times`$ be $`u`$ viewed as a unit. Its underlying adele is $`u`$, so $`\det a`$ equals the underlying adele of $`d`$. The frame action, the identity for the $`V_0`$ coordinate, and this determinant equality are the hypotheses of the [Weil equivariance of the zero term along a splitting](grh_gap_zero_term_omega.md). It gives

```math
Z_D\bigl(\omega_U(g)f\bigr)
=\chi_{\mathbb A}(d)^{-1}\,\omega_{V_0}(g_0)\bigl(Z_D f\bigr),
```

where $`\chi_{\mathbb A}`$ is the [normalized adelic splitting character](../definitions/grh_chi_adelic.md). On norm-one ideles, $`\chi_{\mathbb A}(d)=\upsilon_{U(1)}(u)`$ as complex numbers. This value lies on the unit circle, so its inverse is the ordinary complex reciprocal. Substitution gives the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L58-L68)

```lean
lemma zeroTerm_omega_of_inclMatrix [WeilData E]
    {C} (h : HasDegreeGe 0 wt 0 (U.ratCoordMatrix g - C)) (h' :
  HasDegreeGe wt (0 ⊓ wt) 1 (C - 1)) (hu : C.det = u.1) (e : HasDegreeGe wt 0 1
  (U.ratCoordMatrix g * D.i.map toAdele - D.i.map toAdele * V₀.ratCoordMatrix g₀)) f :
  D.zeroTerm (U.ω g f) = (upsilonU1.1 u).1⁻¹ • V₀.ω g₀ (D.zeroTerm f) := by
  rw [twoBlockTriangular_det₀ _ (0 < wt ·), mul_comm,
    det_eq_one_of_unitriangular (lev := (-wt ·.1))] at hu
  rcases kAdelic_mul_submatrix D hD _ e ▸ D.coord_mul_frame_mul.1 _, D.coord_mul_frame_mul (m := n₀)
  rw [D.zeroTerm_omega g₀ (V₀.x⁻¹.mul_left_inj.1 _) (actsOnFrame_submatrix_ratCoordMatrix D hD _)
    (Unitary.toUnits u)]
  all_goals simp_all [Space.ratMap, submatrix] <;> grind
```
