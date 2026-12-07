---
type: lemma
title: "Size bound for partial products of Weyl parameters"
status: draft
source:
  kind: note
depends_on: [grh_unitri_group_dual_row, grh_minor_mul_dual_mem_of_size]
uses_definitions: [grh_shape_n, grh_e_star, grh_split_gram, grh_size_2, grh_weyl_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.minors_mem_ofSize"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "150-154"
  statement_hash: "5d4dff6285ec"
  proof_hash: "2134ea8f1a62"
---

## Statement

Let $`A`$ be a commutative ring with involution. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity blocks pairing the two hyperbolic index blocks, and put $`G=U(J_T)=\{x\in\mathrm{GL}(A):x^*J_Tx=J_T\}`$ on this split index set. Here $`x^*`$ denotes conjugate transpose.

Let $`j\in\mathbb N`$, $`s,g\in G`$, $`p\colon\mathbb N\to A^\times`$, let $`S`$ be a [size](../definitions/grh_size_2.md) for $`T`$ with size sets $`B_m\subseteq A`$, and let $`K\subseteq G`$. Write $`Q_j`$ for the subgroup of $`G`$ unitriangular on the first $`j`$ frame vectors and $`w_{j,p}=w_{T,j}(p)`$ for the [Weyl element](../definitions/grh_weyl_elem.md). On each hyperbolic pair with zero-based index $`a< j`$, the Weyl element sends $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`\overline{p(a)}^{-1}e_a`$, and it fixes the remaining basis vectors.

Suppose every matrix entry of every element of $`K`$ lies in $`B_1`$, that $`j\le\varrho`$, that there exists $`\eta\in Q_j`$ with $`\eta(w_{j,p}^{-1}g)\in K`$, and that $`s\in Q_j`$ and $`sg\in K`$. If $`J_T`$ is Hermitian and invertible, then for every $`\ell\in\mathbb N`$ with $`\ell\le j`$,

```math
\left(\prod_{a=0}^{\ell-1}p(a)\right)_A\in B_{9(\varrho+1)}.
```

The subscript $`A`$ denotes the underlying ring element of the product in $`A^\times`$. For $`\ell=0`$ the product is the unit $`1`$.

## Proof

Put $`N=9(\varrho+1)`$ and fix $`\ell\le j`$. If $`\ell=0`$, the underlying ring element of the empty product is $`1`$. The size axioms give $`1\in B_N`$.

If $`\ell>0`$, write $`\ell=a+1`$. Then $`a< j\le\varrho`$, so $`a\in\{0,\ldots,\varrho-1\}`$. Let $`e_a^*`$ be its [index](../definitions/grh_e_star.md) in the last block of the split basis. Apply the [size bound for entries of a scaled dual column](grh_minor_mul_dual_mem_of_size.md) with the hypotheses on $`K`$, $`j`$, $`\eta`$, $`s`$, $`g`$, and $`J_T`$, using $`a< j`$ and taking its row index to be $`e_a^*`$. This gives

```math
\left(\prod_{b=0}^{a}p(b)\right)_A s_{e_a^*,e_a^*}\in B_N.
```

By the description of [the row of an element](grh_unitri_group_dual_row.md) of $`Q_j`$ at $`e_a^*`$, the row of $`s`$ at $`e_a^*`$ agrees with the identity at every column distinct from $`e_b^*`$ for all $`b< a`$. The column $`e_a^*`$ meets this condition because the last-block index map is injective and $`b< a`$ implies $`b\ne a`$. Thus $`s_{e_a^*,e_a^*}=1`$. Substitution and $`a+1=\ell`$ give the required membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L150-L154)

```lean
/-- Let K consist of elements of size 1 and j ≤ ϱ. If sg ∈ K for an s in Q_j and Q_j w_p⁻¹g
meets K, then every product D_l = p₁⋯p_l, l ≤ j, has size 9(ϱ+1). -/
lemma minors_mem_ofSize [IsHermUnit T.splitGram] :
    ∀ l ≤ j, (∏ a ∈ .range l, p a).1 ∈ S.ofSize (9 * 𝔰.n) := by
  rintro (_ | l) e; simp; lift l to Fin 𝔰.ϱ using by lia
  simpa +contextual [unitriGroup_dual_row h.1 e] using
    minor_mul_dual_mem_ofSize o hj h' h e (eStar l)
```
