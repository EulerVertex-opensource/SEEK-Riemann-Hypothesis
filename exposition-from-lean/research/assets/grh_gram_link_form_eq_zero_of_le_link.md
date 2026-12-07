---
type: lemma
title: "Vanishing of the mixed Gram matrix for column spans contained in the same link"
status: draft
source:
  kind: note
depends_on: [grh_mem_link_iff_orthogonal]
uses_definitions: [grh_link_2, grh_link_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.gram_linkForm_eq_zero_of_le_link"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "110-113"
  statement_hash: "c1372bdea701"
  proof_hash: "eb53f54f5e41"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum for $`E`$ and $`\mathfrak{s}`$. Put $`M=\kappa\sqcup\{z\}`$ and $`I=M\sqcup M`$, where $`z`$ indexes the added middle coordinate. Let $`T`$ be the diagonal matrix over $`E`$ with entry $`1`$ on each coordinate of $`\kappa`$ and entry $`-N`$ on the $`z`$ coordinate, where $`N`$ is the prime of $`S`$. Put $`B=T\oplus(-T)=\mathrm{diag}(T,-T)`$, the [Gram matrix of the difference of the two middle forms](../definitions/grh_link_form.md). Fix $`\gamma\in G_S(E)`$, the unitary group over $`E`$ for the form with $`\rho`$ hyperbolic pairs and middle Gram matrix $`T`$. Its [link](../definitions/grh_link_2.md) $`L=\mathrm{link}_T(\gamma)\subseteq E^I`$ is the image of $`(X+\gamma X)^\perp`$ under the map taking $`y`$ to the pair of middle coordinates of $`y`$ and $`\gamma^{-1}y`$, where $`X`$ is the span of the first vector in each hyperbolic pair and orthogonality is taken in the full Hermitian space.

Let $`\sigma`$ and $`\tau`$ be finite index sets, and let $`v\in E^{I\times\tau}`$ and $`u\in E^{I\times\sigma}`$. If the column spans satisfy $`\mathrm{im}v\subseteq L`$ and $`\mathrm{im}u\subseteq L`$, then

```math
v^{\mathrm H}Bu=0\qquad\text{in }E^{\tau\times\sigma},
```

where $`\mathrm H`$ denotes conjugate transpose for the CM involution of $`E`$.

## Proof

Fix $`i\in\tau`$ and $`j\in\sigma`$, and write $`q=v_{\bullet i}`$ and $`p=u_{\bullet j}`$. The $`i`$th coordinate vector of $`E^\tau`$ has value $`1`$ at $`i`$ and $`0`$ elsewhere, so multiplication by $`v`$ sends it to $`q`$. Likewise, multiplication by $`u`$ sends the $`j`$th coordinate vector of $`E^\sigma`$ to $`p`$. Since the column span is the image of the corresponding matrix–vector map, the two inclusions give $`q\in L`$ and $`p\in L`$.

The forward implication of [the fact that the link equals its orthogonal complement](grh_mem_link_iff_orthogonal.md), applied to $`p\in L`$ and then to $`q\in L`$, gives $`\sum_{a\in I}\overline{q_a}(Bp)_a=0`$. By the definitions of conjugate transpose and matrix multiplication, and by distributivity for finite sums,

```math
\bigl((v^{\mathrm H}B)u\bigr)_{ij}
=\sum_{b\in I}\left(\sum_{a\in I}\overline{v_{ai}}B_{ab}\right)u_{bj}
=\sum_{a\in I}\overline{q_a}\left(\sum_{b\in I}B_{ab}p_b\right)
=\sum_{a\in I}\overline{q_a}(Bp)_a
=0.
```

Thus every entry vanishes, which proves the matrix identity. If either column index set is empty, the same entrywise argument is vacuous.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L110-L113)

```lean
lemma gram_linkForm_eq_zero_of_le_link [Fintype σ] [Fintype τ]
    {u : Matrix _ σ E} (h : colSpan v ≤ link γ) (h' : colSpan u ≤
  link γ) : vᴴ * S.linkForm * u = 0 := by
  simp; ext; apply mem_link_iff_orthogonal.1 <;> solve_by_elim [Exists.intro, mulVec_single_one]
```
