---
type: lemma
title: "Invariance of the link under left and right Bessel unipotent multiplication"
status: draft
source:
  kind: note
depends_on: [grh_apply_inr_of_mem_bessel_u, grh_isotropic_frame_pair_mul_vec_eq_zero_iff]
uses_definitions: [grh_link_2, grh_isotropic_frame_pair, grh_link_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.link_besselU_mul"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "51-55"
  statement_hash: "77197a9deb59"
  proof_hash: "9d735e94f8b3"
---

## Statement

Let $`F`$ be a commutative ring with involution, and let the shape consist of a natural number $`r`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$, where $`z`$ is the additional middle index, and let $`T`$ be an arbitrary $`M\times M`$ matrix over $`F`$. Put $`A=\{0,\ldots,r-1\}`$, with $`A=\varnothing`$ when $`r=0`$, and write $`I=A\sqcup M\sqcup A`$ for the full coordinate index set. Denote the indices in the first and last blocks by $`e_a`$ and $`e_a^*`$, respectively, for $`a\in A`$. Let $`J=J_T`$ be the split Gram matrix and $`G=U(J_T)`$ its unitary group,
```math
J=\begin{pmatrix}0&0&I_r\\0&T&0\\I_r&0&0\end{pmatrix},
\qquad G=\{g\in\mathrm{GL}_I(F):g^\dagger Jg=J\},
```
where $`g^\dagger`$ is the conjugate transpose. Let $`\mathsf U\le G`$ be the Bessel unipotent subgroup. Its elements are block upper triangular with identity diagonal blocks for the levels $`a`$ on $`e_a`$, $`r`$ on $`M`$, and $`2r-a`$ on $`e_a^*`$, ordered by increasing level.

Write $`p:F^I\to F^M`$ for the middle-coordinate projection and $`W=\{t\in F^I:t_{e_a^*}=0\text{ for every }a\in A\}`$. For $`g\in G`$, its [link](../definitions/grh_link_2.md) $`\mathrm{link}_T(g)`$ is the submodule of $`F^M\times F^M`$ given by
```math
\mathrm{link}_T(g)=\{(p(t),p(g^{-1}t)):t\in W,\ g^{-1}t\in W\}.
```
For every $`\gamma,u,u'\in G`$ such that $`u\in \mathsf U`$ and $`u'\in \mathsf U`$, one has
```math
\mathrm{link}_T(u^{-1}\gamma u')=\mathrm{link}_T(\gamma).
```

## Proof

The coordinate description of the link follows from its definition as the image of the kernel of $`(f_X\mid g f_X)^\dagger J`$, for the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md) $`(f_X\mid g f_X)`$, under the [link matrix](../definitions/grh_link_matrix.md) $`L_g`$. The [kernel criterion for the isotropic frame pair](grh_isotropic_frame_pair_mul_vec_eq_zero_iff.md) identifies membership in that kernel with the vanishing of every last-block coordinate of both $`t`$ and $`g^{-1}t`$. By the definition of $`L_g`$, the resulting image vector is the pair $`(p(t),p(g^{-1}t))`$.

Let $`h\in \mathsf U`$ and $`v\in W`$. For every row $`i`$ in the middle or last block and every column $`j`$ outside the last block, [the identity entries of Bessel unipotent elements outside the first row block and the last column block](grh_apply_inr_of_mem_bessel_u.md) give $`h_{ij}=\delta_{ij}`$, where $`\delta_{ij}`$ is $`1`$ if $`i=j`$ and $`0`$ otherwise. Every summand $`h_{ij}v_j`$ from a last-block column is zero because $`v\in W`$. Thus, for each such row $`i`$,
```math
(hv)_i=\sum_{j\in A\sqcup M}h_{ij}v_j
=\sum_{j\in A\sqcup M}\delta_{ij}v_j=v_i,
```
where the copy of $`A`$ in the sum is the first block. In the middle block the sum selects $`v_i`$, and in the last block both the sum and $`v_i`$ are zero. Hence $`hv\in W`$ and $`p(hv)=p(v)`$.

Now take $`a,b\in \mathsf U`$ and set $`\eta=a\gamma b^{-1}`$. If a pair in $`\mathrm{link}_T(\gamma)`$ is represented by $`t\in W`$ with $`\gamma^{-1}t\in W`$, set $`s=at`$. Matrix multiplication on column vectors gives
```math
\eta^{-1}s=(b\gamma^{-1}a^{-1})(at)=b(\gamma^{-1}t).
```
Applying the preceding coordinate calculation to $`a`$ acting on $`t`$ and to $`b`$ acting on $`\gamma^{-1}t`$ shows that $`s,\eta^{-1}s\in W`$ and that $`(p(s),p(\eta^{-1}s))=(p(t),p(\gamma^{-1}t))`$. The same pair therefore belongs to $`\mathrm{link}_T(\eta)`$, proving $`\mathrm{link}_T(\gamma)\subseteq\mathrm{link}_T(a\gamma b^{-1})`$.

Since $`\mathsf U`$ is a subgroup, $`u^{-1}`$ and $`(u')^{-1}`$ belong to $`\mathsf U`$. Taking $`a=u^{-1}`$ and $`b=(u')^{-1}`$ gives the inclusion from $`\mathrm{link}_T(\gamma)`$ into $`\mathrm{link}_T(u^{-1}\gamma u')`$. For the reverse inclusion, apply the same result to $`u^{-1}\gamma u'`$ with $`a=u`$ and $`b=u'`$. The group identity $`u(u^{-1}\gamma u')(u')^{-1}=\gamma`$ gives the desired equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L51-L55)

```lean
lemma Filling.link_besselU_mul (a : u ∈ besselU) (b : u' ∈ besselU) : link (u⁻¹ * γ * u') = link
  γ := have l {u w γ} : u ∈ _ → w ∈ _ → link γ ≤ link (u * γ * w⁻¹) := fun _ _ _ ↦
    .imp' (u *ᵥ ·) (by simp_all [apply_inr_of_mem_besselU, ← mulVec_mulVec, inv_mulVec_eq_vec rfl,
    mulVec_apply_eq_sum (Units.val _)])
  (l (inv_mem a) (inv_mem b)).antisymm' ((l a b).trans_eq (by group))
```
