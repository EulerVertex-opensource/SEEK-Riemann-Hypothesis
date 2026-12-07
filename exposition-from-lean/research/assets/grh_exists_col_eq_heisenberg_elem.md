---
type: lemma
title: "Normalized columns of a floor subgroup are Heisenberg translates"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply]
uses_definitions: [grh_floor_of, grh_e_star, grh_heisenberg_elem, grh_split_gram, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_col_eq_heisenbergElem"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "150-157"
  statement_hash: "4e970d9f5964"
  proof_hash: "e0bc6ccb7bcd"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$ and a chosen element $`\tau\in A`$ satisfying $`\tau+\bar\tau=1`$. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. The middle index set is $`M=\kappa\sqcup\{z\}`$, and the full index set is $`I=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$. Write $`E_i`$ for the standard basis vector at $`i\in I`$, and write $`e_{r+1}`$ and $`e^*_{r+1}`$ for the basis vectors at index $`r`$ in the first and last blocks, respectively. Their indices have floor $`r`$. The index $`z`$ has floor $`\rho`$, and the indices in $`\kappa`$ have floor $`\rho+1`$.

Let $`T`$ be an $`M\times M`$ matrix over $`A`$, and let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md). Thus $`J_T`$ has middle block $`T`$ and identity blocks pairing the first and last blocks, with all other blocks zero. Write $`h(x,y)=\bar x^{\mathsf T}J_Ty`$ and $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$. Fix $`a\in\{0,\ldots,\rho-1\}`$ and $`g\in U(J_T)`$, and assume $`J_T`$ is Hermitian and invertible. Let $`i\in I`$ and $`c\in A`$. Suppose $`g\in H_a`$, the subgroup of $`U(J_T)`$ fixing every $`E_j`$ with $`\mathrm{fl}(j)< a`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md). Suppose also that $`\mathrm{fl}(i)=a`$ and that the entry of $`g`$ in the row indexed by $`e^*_{a+1}`$ and column $`i`$, multiplied by $`c`$, is $`1`$.

Put $`I_{>a}=\{j\in I:a+1\le\mathrm{fl}(j)\}`$. Then there exist a function $`u:I_{>a}\to A`$ and a scalar $`\beta\in A`$ with $`\bar\beta=-\beta`$ such that

```math
g(cE_i)=\nu_a(u,\beta)e^*_{a+1}.
```

Here $`\nu_a(u,\beta)`$ is the [Heisenberg element](../definitions/grh_heisenberg_elem.md) at floor $`a`$ and acts by

```math
\nu_a(u,\beta)y=y+t v+\bigl((\beta-\tau h(v,v))t-h(v,y)\bigr)e_{a+1},
```

where $`v\in A^I`$ is the extension of $`u`$ by zero and $`t`$ is the coordinate of $`y`$ at the index of $`e^*_{a+1}`$.

## Proof

Put $`w=g(cE_i)`$, $`e=e_{a+1}`$ and $`f=e^*_{a+1}`$. For an index $`j`$ of floor below $`a`$, with opposite index $`j'`$ (also of floor below $`a`$, so $`gE_{j'}=E_{j'}`$), preservation of $`h`$ gives $`w_j=h(E_{j'},w)=h(E_{j'},cE_i)=0`$; hence $`w=f+v+de`$ for some $`d\in A`$, where $`v`$ is the extension by zero of the restriction $`u`$ of $`w`$ to $`I_{>a}`$. Since $`i`$ is a hyperbolic index, $`0=h(cE_i,cE_i)=h(w,w)=q+d+\bar d`$ with $`q=h(v,v)=\bar q`$, so $`\beta=d+\tau q`$ satisfies $`\bar\beta=-\beta`$ (using $`\tau+\bar\tau=1`$), and the displayed formula with $`y=f`$, $`t=1`$ and $`h(v,f)=0`$ gives $`\nu_a(u,\beta)f=f+v+de=w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L150-L157)

```lean
/-- Let g lie in H_a and x be e_{a+1} or e*_{a+1}. If c·gx has coordinate 1 at e*_{a+1}, then
c·gx = ν(v, β)e*_{a+1} for some Heisenberg element ν(v, β) of floor a. -/
lemma exists_col_eq_heisenbergElem i c (h : g ∈ GT a) (k : floorOf i = a) (e : g.1 (eStar a) i * c =
  1) : ∃ p, g *ᵥ Pi.single i c = (heisenbergElem (T := T) a p).1.1 *ᵥ Pi.single (eStar a) 1 := by
  obtain _ := (floorGroup_apply h · i),
    form_mulVec_mulVec g (Pi.single i c) (Pi.single i c); set w := g.1.1 *ᵥ _
  let ⟨v, d, f⟩ : ∃ v d, w =
    Pi.single (eStar a) 1 + inclMatrix A (@Subtype.val _ (a + 1 ≤ floorOf ·)) *ᵥ v +
    d • Pi.single (inl a) 1 := ⟨(w ·), w (inl a), by simp_all [w, funext_iff]; grind [floorOf]⟩
  use ⟨v, skewPart (star τ * d)⟩; simp_all; grind [oppositeIndex_spec]
```
