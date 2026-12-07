---
type: lemma
title: "An Eichler transformation in the Bessel unipotent subgroup and its simple-root sum"
status: draft
source:
  kind: note
depends_on: [grh_frame_image_one_mul_vec, grh_mem_bessel_u]
uses_definitions: [grh_split_gram, grh_trace_one_2, grh_bessel_frame, grh_bessel_u, grh_simple_root_sum, grh_eichler_map, grh_frame_image, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_mem_besselU_eq_eichlerMap"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "165-175"
  statement_hash: "441bca051795"
  proof_hash: "4306c57c61e9"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`F=\{0,\ldots,\varrho-1\}`$, $`D=\{0,\ldots,\varrho\}`$, and $`M=\kappa\sqcup\{z\}`$. The full basis index set is $`B=F\sqcup M\sqcup F`$. Denote the indices in the first and last copies of $`F`$ by $`e_b`$ and $`e_b^*`$, respectively. The [Bessel frame](../definitions/grh_bessel_frame.md) indices are $`f_b=e_b`$ for $`b<\varrho`$ and $`f_\varrho=z`$. For $`p\in B`$, write $`E_p`$ for the corresponding standard basis vector.

Let $`A`$ be a commutative ring with involution $`c\mapsto\bar c`$, let $`T\in\mathrm{Mat}_{M\times M}(A)`$ and $`v\in A^B`$, and assume the [split Gram matrix](../definitions/grh_split_gram.md)

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix}
```

is a Hermitian unit, that is, Hermitian and invertible. Let $`\tau\in A`$ be the chosen [trace-one element](../definitions/grh_trace_one_2.md), so $`\tau+\bar\tau=1`$. Put $`h(w,y)=w^*J_Ty`$, where $`w^*`$ is the conjugate transpose. Write $`U(J_T)=\{u\in\mathrm{GL}_B(A):u^*J_Tu=J_T\}`$. Define [levels](../definitions/grh_fi_level.md) by $`\mathrm{lev}(e_b)=b`$, $`\mathrm{lev}(p)=\varrho`$ for $`p\in M`$, and $`\mathrm{lev}(e_b^*)=2\varrho-b`$. The [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ consists of the $`u\in U(J_T)`$ whose underlying matrix has entry $`\delta_{pq}`$ whenever $`\mathrm{lev}(q)\le\mathrm{lev}(p)`$. For $`u\in U(J_T)`$ write $`\sigma_T(u)=\sum_{b\in F}u_{f_b,f_{b+1}}`$ for the [simple-root sum](../definitions/grh_simple_root_sum.md).

For $`a\in D`$, $`j:D\to A`$, $`r\in A`$, and $`m:B\to A`$, suppose $`v^*J_T=m`$ as a row, $`j_b=0`$ for every $`b\in D`$ with $`b\ge a`$, and $`m(f_b)=0`$ for every $`b\in D`$ with $`b< a`$. Set $`x=r\sum_{b\in D}j_b E_{f_b}`$ and $`s=\tau h(v,v)`$. Then there exists $`u\in U(J_T)`$ with $`u\in\mathsf U`$ such that

```math
\sigma_T(u)=r\sum_{b\in F}j_b\,m(f_{b+1})
```

and the underlying matrix of $`u`$ is

```math
I_B+x(v^*J_T)-(v+s x)(x^*J_T).
```

## Proof

The [frame columns](../definitions/grh_frame_image.md) $`I_B[\ast,f]`$ of the identity are the vectors $`E_{f_b}`$ ([action of the identity on the frame columns](grh_frame_image_one_mul_vec.md)), so the stated $`x`$ is the vector used in the [Eichler matrix](../definitions/grh_eichler_map.md) $`\mathrm{Eich}_{J_T}`$. The support condition on $`j`$ gives $`x=r\sum_{b< a}j_b E_{e_b}`$ because $`a\le\varrho`$. The first block is totally isotropic by the upper-left zero block of $`J_T`$, so $`h(x,x)=0`$. Also $`h(v,E_{f_b})=m(f_b)`$ by the row identity, and hence

```math
h(v,x)=r\sum_{b< a}j_b m(f_b)=0.
```

Hermitian symmetry of the form gives $`\overline{h(v,v)}=h(v,v)`$. Thus $`s+\bar s=(\tau+\bar\tau)h(v,v)=h(v,v)`$. The Hermitian identity for $`J_T`$ and these three scalar identities are the hypotheses of the unitarity of the Eichler map. It yields $`u\in U(J_T)`$ with the displayed underlying matrix.

For $`p,q\in B`$, the correction to the identity entry is

```math
u_{pq}-\delta_{pq}=x_p m(q)-(v_p+s x_p)h(x,E_q).
```

Suppose $`\mathrm{lev}(q)\le\mathrm{lev}(p)`$. If $`x_p\ne0`$, then $`p=e_b`$ for some $`b< a`$, and the level inequality forces $`q=e_c`$ with $`c\le b< a`$. Thus $`m(q)=0`$, proving that the first term vanishes. By the split Gram matrix and the support of $`x`$, the value $`h(x,E_q)`$ can be nonzero only when $`q=e_b^*`$ for some $`b< a`$. In that case the level inequality forces $`p=e_c^*`$ with $`2\varrho-c\ge2\varrho-b`$, so $`c\le b< a`$. We have $`x_p=0`$ and, by the identity pairing of the first and last blocks,

```math
\overline{v_p}=h(v,E_{e_c})=m(f_c)=0.
```

The involution then gives $`v_p=0`$. This proves that the second term vanishes as well. The resulting entry identity is precisely [the entrywise membership criterion](grh_mem_bessel_u.md), so $`u\in\mathsf U`$.

For each $`b\in F`$, the indices $`f_b`$ and $`f_{b+1}`$ are distinct, and $`f_{b+1}`$ lies in the first or middle block. Consequently the identity entry is zero and $`h(x,E_{f_{b+1}})=0`$. The entry formula gives $`u_{f_b,f_{b+1}}=rj_b m(f_{b+1})`$. Summing over $`F`$ gives the claimed value of $`\sigma_T(u)`$. Equivalently, it is $`r`$ times the dot product of $`(m(f_b))_{b\in D}`$ with the vector on $`D`$ that has value zero at $`0`$ and value $`j_b`$ at $`b+1`$ for $`b\in F`$. For $`\varrho=0`$, the sum is empty and equals zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L165-L175)

```lean
/-- Let x = r∑_b j_b f_b with j_b = 0 for b ≥ a, and m = h(v, ·) vanish at f_b for b < a. The
Eichler map 1 + x h(v, ·) − (v + τh(v,v)x) h(x, ·) is an element u of 𝖴 with σ(u) = r∑_b j_b
m(f_{b+1}); f is the frame, σ = `simpleRootSum`, τ = `TraceOne.τ` has trace 1. -/
lemma exists_mem_besselU_eq_eichlerMap [h : IsHermUnit T.splitGram] [TraceOne A] a j r {m} (Z :
  star v ᵥ* T.splitGram = m) (l : ∀ b ≥ a, j b = 0) (H : ∀ b < a, m (𝔰.besselFrame b) = 0) :
  ∃ u ∈ T.besselU, simpleRootSum u = r * m ∘ 𝔰.besselFrame ⬝ᵥ cons 0 (init j) ∧ u.1.1 =
  eichlerMap T.splitGram (r • frameImage 1 *ᵥ j) v (TraceOne.τ * star v ⬝ᵥ T.splitGram *ᵥ v) := by
  refine (exists_unitary_eq_eichlerMap h.1 ?_ ?_ (by simp [star_form h.1, ← add_mul])).imp fun u e ↦
    ⟨?_, ?_, e⟩ <;> simp_all [← Z, eichlerMap, frameImage_one_mulVec, le_last, simpleRootSum,
    vecMulVec, FI.level, mem_besselU, init, splitGram, vecMul,
    entrywise, forall_fin_succ', sum_univ_succ, mul_sum]
  iterate 2 grind [sum_eq_zero, star_zero]
  congr with x
  cases h : x.succ using lastCases <;> simp <;> grind
```
