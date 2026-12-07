---
type: lemma
title: "Size bound for entries of a scaled dual column"
status: draft
source:
  kind: note
depends_on: [grh_det_mem_of_size, grh_unitri_group_dual_row, grh_mem_of_size_mono]
uses_definitions: [grh_e_star, grh_shape_n, grh_bessel_index, grh_split_gram, grh_size_2, grh_has_mat_size, grh_weyl_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.minor_mul_dual_mem_ofSize"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "133-146"
  statement_hash: "ba76b8b87847"
  proof_hash: "09a77f07affe"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$. Write $`I`$ for the [Bessel index set](../definitions/grh_bessel_index.md), the disjoint union of the first indices $`e_b`$ for $`0\le b<\varrho`$, the middle indices $`\kappa\sqcup\{z\}`$, and the [dual indices](../definitions/grh_e_star.md) $`e_b^*`$ for $`0\le b<\varrho`$. Let $`T`$ be an $`A`$-matrix on the middle index set. Its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ on $`I`$ has middle block $`T`$, identity blocks pairing the first and dual indices, and zeros elsewhere. Put $`G=\{x\in\mathrm{GL}_I(A):x^*J_Tx=J_T\}`$, where $`x^*`$ denotes conjugate transpose.

Let $`S`$ be a [size](../definitions/grh_size_2.md) for $`T`$, with sets $`B_m\subseteq A`$ for $`m\in\mathbb N`$. Each $`B_m`$ contains $`0`$ and $`1`$, and membership is preserved in both directions by negation and by involution. Products of elements of $`B_m`$ and $`B_{m'}`$ lie in $`B_{m+m'}`$. A sum of at most $`|I|+1`$ elements of $`B_m`$ lies in $`B_{m+1}`$. Every entry of $`J_T`$ and of its matrix inverse, taken to be $`0`$ when $`J_T`$ is not invertible, belongs to $`B_1`$. A matrix has [size](../definitions/grh_has_mat_size.md) $`m`$ if every entry lies in $`B_m`$.

For an index $`u\in I`$, define its level $`\ell(u)`$ by $`\ell(e_b)=b`$, $`\ell(e_b^*)=2\varrho-b`$, and $`\ell(u)=\varrho`$ on the middle indices. Define its floor $`f(u)`$ by $`f(e_b)=f(e_b^*)=b`$, $`f(z)=\varrho`$, and $`f(u)=n`$ for $`u\in\kappa`$. For $`j\in\mathbb N`$, let $`Q_j\subseteq G`$ be the subgroup of matrices $`x`$ with $`x_{uv}=\delta_{uv}`$ whenever $`\ell(v)\le\ell(u)`$ and either $`\max(f(v),\ell(v))< j`$ or $`n< j`$. For $`p:\mathbb N\to A^\times`$, let the [Weyl element](../definitions/grh_weyl_elem.md) $`w_j(p)\in G`$ send $`e_b`$ to $`p(b)e_b^*`$ and $`e_b^*`$ to $`\overline{p(b)}^{-1}e_b`$ for $`b< j`$ and $`b<\varrho`$, and fix the other basis vectors. Here units and inverses of units act through their underlying scalars in $`A`$.

Fix $`j\in\mathbb N`$, $`s,g\in G`$, $`a\in\{0,\ldots,\varrho-1\}`$, $`p:\mathbb N\to A^\times`$, and $`K\subseteq G`$. Suppose every element of $`K`$ has size $`1`$, $`j\le\varrho`$, there exists $`\eta\in Q_j`$ with $`\eta(w_j(p)^{-1}g)\in K`$, and $`s\in Q_j`$ with $`sg\in K`$. Assume that $`J_T`$ is Hermitian and invertible and that $`a< j`$. Then for every $`i\in I`$,

```math
\left(\prod_{b=0}^{a}p(b)\right)s_{i,e_a^*}\in B_{9n},
```

where the product of units is viewed as a scalar in $`A`$.

## Proof

Choose $`\eta\in Q_j`$ with $`Y=\eta(w_j(p)^{-1}g)\in K`$, and set $`X=sg`$. Both $`X`$ and $`Y`$ have size $`1`$. For two $`I`$-indexed matrices of sizes $`u`$ and $`v`$, each entry of their product is a sum of $`|I|`$ terms in $`B_{u+v}`$ by the multiplication axiom. The sum axiom of the [size](../definitions/grh_size_2.md) puts this entry in $`B_{u+v+1}`$. Since $`B_1`$ is stable under involution, $`Y^*`$ has size $`1`$. From $`Y^*J_TY=J_T`$ and the invertibility of $`J_T`$ we get $`Y^{-1}=J_T^{-1}(Y^*J_T)`$. Both $`J_T`$ and $`J_T^{-1}`$ have size $`1`$, so the product bound gives $`Y^*J_T`$ size $`3`$ and $`Y^{-1}`$ size $`5`$. Applying it to $`X`$ and $`Y^{-1}`$ gives $`M=XY^{-1}`$ size $`1+5+1=7`$. Cancelling $`g`$ gives $`M=s w_j(p)\eta^{-1}`$.

Set $`k=a+1`$, so $`k\le j\le\varrho`$. Fix $`i\in I`$. For $`b,d\in\{0,\ldots,a\}`$, let $`r_b=e_b^*`$ when $`b< a`$ and $`r_a=i`$. Form the $`k\times k`$ matrix $`Z`$ with entries $`Z_{bd}=M_{r_b,e_d}`$. Its entries lie in $`B_7`$, hence the [size bound for the determinant of a matrix of size](grh_det_mem_of_size.md) $`7`$ gives $`\det Z\in B_{8k}`$. This applies to the matrix indexed by $`\{0,\ldots,k-1\}`$ even when $`i`$ repeats one of the selected row indices.

Because $`Q_j`$ is a subgroup, $`\eta^{-1}\in Q_j`$. For $`0\le d\le a`$, the column $`e_d`$ has floor and level $`d< j`$. The defining condition of $`Q_j`$ therefore gives $`(\eta^{-1})_{u,e_d}=\delta_{u,e_d}`$ whenever $`\ell(u)\ge d`$. The only indices of level less than $`d`$ are the first indices $`e_m`$ with $`m< d`$. Thus the column $`e_d`$ of $`\eta^{-1}`$ is supported on $`e_0,\ldots,e_d`$, and its entry at $`e_d`$ is $`1`$. In particular the matrix $`C`$ with entries $`C_{md}=(\eta^{-1})_{e_m,e_d}`$ for $`0\le m,d\le a`$ is upper triangular with diagonal $`1`$, so $`\det C=1`$.

For $`0\le m\le a`$, the Weyl element sends $`e_m`$ to $`p(m)e_m^*`$ because $`m< j\le\varrho`$. If $`L_{bm}=s_{r_b,e_m^*}`$ and $`P=\mathrm{diag}(p(0),\ldots,p(a))`$, the support of the columns of $`\eta^{-1}`$ just established gives

```math
 Z_{bd}=\sum_{m=0}^a s_{r_b,e_m^*}\,p(m)\,C_{md}=(LPC)_{bd}.
```

For each $`b< a`$ and $`m\ge b`$, the description of [the row of an element](grh_unitri_group_dual_row.md) of $`Q_j`$ at $`e_b^*`$ applies to $`s`$ at $`e_b^*`$ since $`b< j`$ and the column $`e_m^*`$ differs from every $`e_c^*`$ with $`c< b`$. It gives $`L_{bm}=\delta_{bm}`$. Hence $`L`$ is lower triangular. Its first $`a`$ diagonal entries are $`1`$ and its last is $`s_{i,e_a^*}`$. The triangular determinant formula and determinant multiplicativity over the commutative ring $`A`$ now give

```math
\det Z=\det L\,\det P\,\det C=\left(\prod_{b=0}^{a}p(b)\right)s_{i,e_a^*}.
```

Finally $`8k\le 8\varrho\le 9(\varrho+1)=9n`$, so [monotonicity of membership in size sets](grh_mem_of_size_mono.md) gives $`\det Z\in B_{9n}`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L133-L146)

```lean
/-- Let K consist of elements of size 1, j ≤ ϱ, s ∈ Q_j, sg ∈ K, and let Q_j w_p⁻¹g meet K. For
a ≤ j, every entry of the column D_a·s e*_a, D_a = p₁⋯p_a, has size 9(ϱ+1). -/
lemma minor_mul_dual_mem_ofSize [IsHermUnit T.splitGram]
    (ha : a < j) i : (∏ b ∈ .range (a + 1), p b).1 * s.1.1 i (eStar a) ∈
    S.ofSize (9 * 𝔰.n) := h'.rec fun η ⟨r, h'⟩ ↦ mem_ofSize_mono (by
  have y m d l := inv_mem r m (inl (.castLE a.2 d)) ⟨l, by simp [ha]⟩
  convert det_mem_ofSize _ a.2 fun b d ↦ (o h.2).mul (o h').inv (ite (b = .last _) i
    (eStar (b.castLE a.2))) (inl (d.castLE a.2))
  simp [-coe_units_inv]
  erw [← mul_assoc, det_eq_of_eq_mul_det_one _ (det_eq_one_of_unitriangular fun _ ↦
    (y _ · · |>.trans (by simp))) (ext fun b d ↦ .symm (sum_of_injective _
    (inl_injective.comp (castLE_injective a.2)) _ _ (fun m _ ↦ by dsimp; erw [y] <;> revert m <;>
    simp [Fin.exists_iff] <;> grind) fun _ ↦ rfl)), det_of_isLowerTriangular _ fun b
    d ↦ by simp [mul_apply, *]; grind [unitriGroup_dual_row, one_apply_ne]]
  simp +contextual [prod_univ_castSucc, prod_range, unitriGroup_dual_row h.1, ha.le, mul_apply, *]
  ac_rfl)
```
