---
type: lemma
title: "Size bound for a head entry, its inverse, and the corresponding dual column"
status: draft
source:
  kind: note
depends_on: [grh_minors_mem_of_size, grh_minor_mul_dual_mem_of_size, grh_mem_of_size_mono]
uses_definitions: [grh_is_head, grh_shape_n, grh_e_star, grh_split_gram, grh_bessel_index, grh_size_2, grh_weyl_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.head_entries_mem_ofSize"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "158-164"
  statement_hash: "e28a79214250"
  proof_hash: "3f0983b923d1"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite middle-block index set $`\kappa\sqcup\{z\}`$, and a distinguished element $`k_0\in\kappa`$. Let $`T`$ be an $`A`$-valued square matrix on the middle block. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity blocks pairing the two copies of $`\{0,\ldots,\varrho-1\}`$. Let $`I=I_{\mathrm{Bessel}}`$ be the full [basis index set](../definitions/grh_bessel_index.md) and $`G=U(J_T)=\{x\in\mathrm{GL}_I(A):x^*J_Tx=J_T\}`$, where $`x^*`$ denotes conjugate transpose.

Fix $`j\in\mathbb N`$, $`s,g\in G`$, $`a\in\{0,\ldots,\varrho-1\}`$, a function $`p\colon\mathbb N\to A^\times`$, a [size](../definitions/grh_size_2.md) $`S`$ for $`T`$, with size sets $`B_m`$, and a subset $`K\subseteq G`$. Let $`Q_j`$ be the subgroup of $`G`$ unitriangular on the first $`j`$ frame vectors and let $`w_p=w_{T,j}(p)`$ be the [Weyl element](../definitions/grh_weyl_elem.md). On the pairs indexed by $`b< j`$, the element $`w_p`$ sends $`e_b`$ to $`p(b)e_b^*`$ and $`e_b^*`$ to $`(\overline{p(b)})^{-1}e_b`$, and it fixes every other basis vector.

Suppose every matrix entry of every $`x\in K`$ lies in $`B_1`$, that $`j\le\varrho`$, that there exists $`\eta\in Q_j`$ with $`\eta(w_p^{-1}g)\in K`$, and that $`s\in Q_j`$ and $`sg\in K`$. Suppose also that $`J_T`$ is Hermitian and invertible, that $`p`$ is a [head](../definitions/grh_is_head.md) of length $`j`$ for $`S`$, and that $`a< j`$. The head condition means that for every $`\ell\in\mathbb N`$ with $`\ell\le j`$, the inverse of $`\prod_{b=0}^{\ell-1}p(b)`$, viewed in $`A`$, lies in $`B_1`$. The product at $`\ell=0`$ is $`1`$.

Then $`p(a)`$ and $`p(a)^{-1}`$, viewed in $`A`$, both lie in $`B_{10(\varrho+1)}`$, and $`s_{i,e_a^*}\in B_{10(\varrho+1)}`$ for every $`i\in I`$, where $`e_a^*`$ is the [index](../definitions/grh_e_star.md) of $`e_a^*`$ in the last block.

## Proof

Put $`n=\varrho+1`$ and $`D_\ell=\prod_{b=0}^{\ell-1}p(b)`$, taking the product in $`A^\times`$. In all size memberships and products with matrix entries, identify each unit with its image in $`A`$. Since $`a< j`$, both $`a`$ and $`a+1`$ are at most $`j`$. The head condition gives $`D_a^{-1},D_{a+1}^{-1}\in B_1`$. The [size bound for partial products of Weyl parameters](grh_minors_mem_of_size.md) at $`\ell=a`$ and $`\ell=a+1`$ gives $`D_a,D_{a+1}\in B_{9n}`$. The [size bound for entries of a scaled dual column](grh_minor_mul_dual_mem_of_size.md) at $`a`$ gives $`D_{a+1}s_{i,e_a^*}\in B_{9n}`$ for every $`i\in I`$. Both estimates apply with the stated hypotheses on $`K`$, $`j`$, $`s`$, $`g`$, and $`J_T`$.

By definition of the partial products, $`D_{a+1}=D_a p(a)`$. Multiplication by $`D_a^{-1}`$ yields the first identity below. Inverting this identity and multiplying on the right by $`D_a`$ yields the second. The third follows by associativity and $`D_{a+1}^{-1}D_{a+1}=1`$.

```math
\begin{aligned}
D_a^{-1}D_{a+1} &= p(a),\\
D_{a+1}^{-1}D_a &= p(a)^{-1},\\
D_{a+1}^{-1}\bigl(D_{a+1}s_{i,e_a^*}\bigr) &= s_{i,e_a^*}.
\end{aligned}
```

Each left-hand side is the product of an element of $`B_1`$ and an element of $`B_{9n}`$. The size multiplication axiom $`B_iB_j\subseteq B_{i+j}`$ therefore puts all three right-hand sides in $`B_{1+9n}`$. Finally, $`n=\varrho+1\ge 1`$, so $`1+9n\le 10n`$. By [monotonicity of membership in size sets](grh_mem_of_size_mono.md) each of these elements lies in $`B_{10n}`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L158-L164)

```lean
/-- Let K consist of elements of size 1, j ≤ ϱ, s ∈ Q_j, sg ∈ K, and let Q_j w_p⁻¹g meet K. If p
is a head, then p_a, p_a⁻¹ and the column s e*_a, a ≤ j, have size 10(ϱ+1). -/
lemma head_entries_mem_ofSize [IsHermUnit T.splitGram]
    (hp : S.IsHead j p) (ha : a < j) : let N := S.ofSize (10 * 𝔰.n)
  (p a).1 ∈ N ∧ (p a)⁻¹.1 ∈ N ∧ ∀ i, s.1.1 i (eStar a) ∈ N := by
  obtain _ := S.mul_mem_ofSize (hp _ ha.le) (minors_mem_ofSize o hj h' h _ ha),
    S.mul_mem_ofSize (hp _ ha) (minors_mem_ofSize o hj h' h _ ha.le),
    (S.mul_mem_ofSize (hp _ ha) <| minor_mul_dual_mem_ofSize o hj h' h ha ·)
  simp [prod_range_succ, mul_assoc, -Units.coe_prod] at *; grind [mem_ofSize_mono]
```
