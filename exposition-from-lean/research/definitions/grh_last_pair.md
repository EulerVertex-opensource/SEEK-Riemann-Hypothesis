---
type: definition
title: "Arrow-pair data for a string of length one"
status: draft
depends_on: [grh_arrow_pair_2, grh_weil_data, grh_flip_sum, grh_hyp_sum, grh_std_space_2, grh_stacked_t, grh_string_map]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lastPair"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "249-256"
  statement_hash: "5e69f07bb5b8"
  proof_hash: "851eaffd7644"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota'',X,X',X_0`$ be finite index sets. Take sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ on the three respective sets $`\iota,\iota',\iota''`$, with values in $`\mathbb Z^\times=\{\pm1\}`$, and spaces $`V,V',V''`$ with these indices and signs. A space here carries a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is the sign diagonal at each infinite place and the identity at the finite adeles.

For $`s,s',s''\in\mathbb N`$ and $`N,p\in E`$, take gradings $`Y,Y',Y''`$ of $`V,V',V''`$ with common parameter $`N`$, ordinary index sets $`X,X',X_0`$, and string lengths $`s,s',s''`$, respectively. Write $`e_Y,e_{Y'},e_{Y''}`$ for their grading bijections, so, for example, $`e_Y\colon X\sqcup\{0,\dots,s-1\}\to\iota`$. A grading has the identity Gram block on its ordinary indices and an orthogonal string block. In a string of length $`r`$, positions $`u,v`$ pair to zero unless $`u+v=r-1`$, in which case they pair to $`1`$ if $`u\ne v`$ and to $`-N`$ if $`u=v`$. The grading includes $`N\ne0`$, $`\bar N=N`$, and a constant $`c`$ with $`c\ne0`$ and $`\bar c=c`$. Its grade function is zero on the ordinary indices and equals $`r-1-2u`$ in $`\mathbb Z`$ at string position $`u`$.

The inputs also include the conjunction $`H`$ that $`s`$ is odd, $`s'=s-1`$, $`s''=s'-1`$, and $`c_{Y'}=c_Y`$, followed by the hypothesis that $`|\iota|+|\iota''|`$ is even, the equality $`p\bar p=N`$, and the equality $`s=1`$. Subtraction in the length conditions is truncated natural-number subtraction. These conditions give $`s'=s''=0`$ and $`p\ne0`$.

Set $`X''=X_0\sqcup\{*\}`$ and $`q=\varnothing`$. We write $`\mathsf A^{\mathrm{last}}_p`$ for the following [arrow pair](grh_arrow_pair_2.md) for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$. Its ambient space is the [flipped orthogonal sum](grh_flip_sum.md) $`W=V^-\oplus V''`$, with index set $`I=\iota\sqcup\iota''`$ and weight function $`w`$ given by the grade functions of $`Y`$ and $`Y''`$ on the two summands. Its model space is $`M=\mathbb H_q\oplus(I_X^-\oplus I_{X''})`$, the [sum with a hyperbolic space](grh_hyp_sum.md) of the flipped sum of the [standard spaces](grh_std_space_2.md) $`I_X`$ and $`I_{X''}`$. The model index set is $`B=(q\sqcup q)\sqcup(X\sqcup X'')`$. The hyperbolic block has rank zero, and the other Gram blocks of $`M`$ are $`-I_X`$ and $`I_{X''}`$.

The weight-zero identification $`Z_{\mathsf A}`$ uses the injection $`j\colon B\to I`$ given by

```math
\begin{aligned}
j(x)&=e_Y(x)\in\iota &&(x\in X),\\
j(t)&=e_{Y''}(t)\in\iota'' &&(t\in X_0\subset X''),\\
j(b_*)&=e_Y(0)\in\iota, & b_*&=*\in X''.
\end{aligned}
```

Here $`X`$ and $`X''`$ are the two summands of $`X\sqcup X''\subset B`$, and $`\iota,\iota''`$ are the two summands of $`I`$. The empty summand $`q\sqcup q`$ is handled by the unique map out of it. For each $`a\in I`$ and $`b\in B`$, the inclusion matrix $`L\in E^{I\times B}`$ is

```math
L_{ab}=\begin{cases}
p^{-1} & a=j(b),\ b=b_*,\\
1 & a=j(b),\ b\ne b_*,\\
0 & a\ne j(b).
\end{cases}
```

Thus the added column is the sole string vector of $`Y`$, scaled by $`p^{-1}`$ in the $`V^-`$ summand. The other required properties of $`Z_{\mathsf A}`$ assert that $`a\in\mathrm{range}(j)`$ exactly when $`w(a)=0`$, that $`L_{ab}=0`$ whenever $`w(a)\ne0`$, that $`L^\dagger J_W L=J_M`$, and that $`J_W(a,a')\ne0`$ implies $`w(a)+w(a')=0`$. Here $`\dagger`$ is conjugate transpose. In this case $`w`$ is identically zero and $`j`$ is onto $`I`$.

The required string condition and evenness of $`|\iota|+|\iota''|`$ are the supplied conjunction $`H`$ and the supplied evenness hypothesis. For a finite set $`A`$, write $`G(A)`$ for the adelic unitary group with all signs $`+1`$ on $`A`$. The embedding of the residual group is the block-diagonal homomorphism $`e_{\mathsf A}\colon G(X_0)\to G(X'')`$ sending $`k`$ to the block diagonal element $`\mathrm{diag}(k,1)`$ on $`X_0\sqcup\{*\}`$. The required determinant condition $`\det(e_{\mathsf A}(k))=\det k`$ holds for every $`k\in G(X_0)`$.

Write $`\eta\colon E\to\mathbb A_E`$ for the specified diagonal map to the adeles, also applied entrywise to matrices. Write $`R_Y(g)`$ and $`R_{Y''}(k)`$ for the rational-coordinate adelic matrices of $`i_Y(g)`$ and $`i_{Y''}(k)`$, where $`i_Y`$ and $`i_{Y''}`$ are the embeddings of the definite factors of the gradings. These act on the ordinary indices and fix the string vectors. The required intertwining property asserts, for every $`g\in G(X)`$ and $`k\in G(X_0)`$,

```math
\mathrm{diag}(R_Y(g),R_{Y''}(k))\,\eta(L)
=\eta(L)\,\mathrm{diag}(I_{q\sqcup q},g^-,e_{\mathsf A}(k)).
```

On the right, the blocks are adelic matrices on the model index set $`B`$, and $`g^-`$ is the same adelic matrix as $`g`$ viewed in the group with opposite signs. The grade-one injection $`\gamma_{\mathsf A}`$ is the unique embedding of $`q=\varnothing`$ into $`\{\ell\in\iota':\mathrm{gr}_{Y'}(\ell)=1\}`$. Finally, the required entry identity for the stacked string map asserts that for every $`b\in B`$ and $`\ell\in\iota'`$, the entry $`(\mathbf T_{Y,Y',Y''})_{j(b),\ell}`$ equals zero, since its defining right-hand side is a sum over $`q`$. Here the [stacked string map](grh_stacked_t.md) $`\mathbf T_{Y,Y',Y''}`$ is obtained by stacking $`\eta(J_V^{-1})T^\dagger\eta(J_{V'})`$ above $`T'`$, where $`T=\mathsf T_{Y,Y'}`$ and $`T'=\mathsf T_{Y',Y''}`$ are the [string maps](grh_string_map.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L249-L256)

```lean
/-- The pair data for s = 1 and Y'' without string, N = pp̄: no plane is removed, and z/p is
adjoined to X₀ as last basis vector of X''. -/
def lastPair (e : p * star p = N) (h : s = 1) : ArrowPair (X₀ ⊕ Unit) Empty Y Y' Y'' := let j :=
    isEmptyElim ⊕ᵥ (Sum.inl ∘ Y.indexEquiv ∘ .inl ⊕ᵥ (.inr ∘ Y''.indexEquiv ∘ .inl ⊕ᵥ fun _ ↦
    .inl (Y.indexEquiv (.inr ⟨0, h.ge⟩))))
  by use ⟨⟨j, ?_⟩, ?_, of fun a b ↦ ite (a = j b) (ite (b = .inr (.inr (.inr ()))) p⁻¹ 1) 0, ?_, ?_,
    ?_⟩, H, H', .comp (G.blockEmb (e := .refl _) Sum.elim_one_one.symm) (.inl ..), ?_, ?_,
    .ofIsEmpty <;> simp [j, ↓reindex_equiv Y.indexEquiv, ↓reindex_equiv Y'.indexEquiv,
    Y.2, ↓reindex_equiv Y''.indexEquiv, ↓Y.formAdjoint_apply Y', Y''.2, apply_ite star,
    univ_eq_empty] <;> grind [Y.3]
```
