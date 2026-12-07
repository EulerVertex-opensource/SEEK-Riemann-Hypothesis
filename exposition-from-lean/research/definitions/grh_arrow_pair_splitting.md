---
type: definition
title: "The Hermitian Hom-space splitting attached to a pair of consecutive lifts"
status: draft
depends_on: [grh_hom_zero_part, grh_remove_planes, grh_weil_data, grh_arrow_pair_2, grh_std_space_2, grh_flip_space, grh_hyp_space, grh_grade_zero_part_splitting, grh_hom_target]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ArrowPair.splitting"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "164-164"
  statement_hash: "20ef72257527"
  proof_hash: "fe5af55b8d37"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota'',X,X',X'',X_0,q`$ be finite index sets. Take sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ on $`\iota,\iota',\iota''`$, respectively, with values in $`\mathbb Z^\times=\{\pm1\}`$, and spaces $`V,V',V''`$ on these signed index sets. Here a space carries a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is the sign diagonal at every infinite place and the identity at the finite places. Take $`s,s',s''\in\mathbb N`$, a common $`N\in E`$, and gradings $`Y`$ of $`V`$ by $`(X,s)`$, $`Y'`$ of $`V'`$ by $`(X',s')`$, and $`Y''`$ of $`V''`$ by $`(X_0,s'')`$, all with parameter $`N`$. Fix an [arrow pair](grh_arrow_pair_2.md) $`\mathsf A`$ for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$.

Write $`I_A`$ for the [standard definite space](grh_std_space_2.md) on $`A`$, with identity Gram matrix and identity adelic frame. Write $`U^-`$ for the [opposite space](grh_flip_space.md), with negated Gram matrix and signs and the prescribed adelic frame. Put $`B=I_X^-\perp I_{X''}`$ and let $`\mathbb H_q`$ be the [hyperbolic space](grh_hyp_space.md) on $`q\sqcup q`$, with off-diagonal identity Gram blocks, zero diagonal blocks, and signs $`+1`$ on the first copy and $`-1`$ on the second. Use the ordered orthogonal sums in

```math
W=\mathrm{Hom}(V',V^-\perp V''),\qquad M=\mathrm{Hom}(I_{X'},\mathbb H_q\perp B),\qquad W_0=\mathrm{Hom}(I_{X'},B).
```

The Hermitian Hom-space has coordinates ordered by target index and then source index. Its Gram matrix is $`J_T\otimes(J_S^{-1})^{\mathsf T}`$ for $`\mathrm{Hom}(S,T)`$, its adelic frame is $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, and its signs are the products of the target and source signs.

Set $`\Lambda=(\iota\sqcup\iota'')\times\iota'`$ and $`\Lambda_0=(X\sqcup X'')\times X'`$. For $`(a,b)\in \Lambda`$, let $`d(a,b)`$ be the grade of $`a`$ under $`Y`$ or $`Y''`$, according to its summand, minus the grade of $`b`$ under $`Y'`$. Each grading gives grade $`0`$ to its base indices and grade $`r-1-2j`$ in $`\mathbb Z`$ to position $`j\in\{0,\ldots,r-1\}`$ of its length-$`r`$ string. Define

```math
P=\{(a,b)\in \Lambda:d(a,b)>0\},\qquad Q=P\sqcup(q\times X').
```

For an index inclusion, use the matrix whose columns are the corresponding standard basis vectors. Let $`E_P`$ be this matrix for $`P\hookrightarrow \Lambda`$, and let $`E_{X'}`$ be this matrix for the inclusion of $`X'`$ into $`\iota'`$ given by the base summand of the grading bijection of $`Y'`$. Write $`Z_{\mathsf A}=(j_Z,A_Z)`$ for the weight-zero identification of $`\mathsf A`$. The degree-zero inclusion of $`M`$ into $`W`$ given by the [degree-zero Hom space](grh_hom_zero_part.md) $`\mathrm{Hom}(Y',Z_{\mathsf A})`$ is the matrix $`A=A_Z\otimes E_{X'}`$. The first splitting, the [splitting over the weight-zero part](grh_grade_zero_part_splitting.md) $`\Sigma_Z`$ for $`Z=\mathrm{Hom}(Y',Z_{\mathsf A})`$, has components $`(E_P,J_W^{-1}E_P,A)`$ in the order $`(k,l,i)`$.

In the target block order $`(q,q,X\sqcup X'')`$ of $`\mathbb H_q\perp B`$, let $`K_q,L_q,C_B`$ be the coordinate inclusion matrices of the second, first, and third blocks, respectively. These are the components of the [tautological splitting](grh_remove_planes.md) $`s^{\mathrm{taut}}_{q,B}`$ in the order $`(k,l,i)`$. Its [induced splitting on Hom](grh_hom_target.md) $`\mathrm{Hom}(I_{X'},s^{\mathrm{taut}}_{q,B})`$ of $`M`$ over $`W_0`$ has components $`(K_q\otimes 1_{X'},L_q\otimes 1_{X'},C_B\otimes 1_{X'})`$, where $`1_{X'}`$ is the identity matrix on $`X'`$. The $`k`$ component uses the transpose of the source Gram matrix, which here is $`1_{X'}`$.

We write $`\Sigma_{\mathsf A}`$ for the composition of these two splittings in that order. With brackets denoting horizontal concatenation of column blocks, its components are

```math
k=[E_P\mid A(K_q\otimes 1_{X'})],\qquad l=[J_W^{-1}E_P\mid A(L_q\otimes 1_{X'})],\qquad i=A(C_B\otimes 1_{X'}).
```

Thus $`k,l`$ are $`\Lambda\times Q`$ matrices over $`E`$, and $`i`$ is a $`\Lambda\times \Lambda_0`$ matrix over $`E`$. The splitting requires the following identities, with $`*`$ denoting conjugate transpose and $`1_Q`$ the identity on $`Q`$.

```math
k^*J_Wk=0,\qquad l^*J_Wl=0,\qquad l^*J_Wk=1_Q,\qquad i^*J_Wi=J_{W_0},\qquad i^*J_Wk=0,\qquad i^*J_Wl=0,\qquad |\Lambda|=|\Lambda_0|+2|Q|.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L164-L164)

```lean
/-- The splitting of Hom(V', V⁻ ⊕ V'') that removes first the maps of nonzero degree, then the
maps into the hyperbolic planes, leaving Hom(X', X⁻ ⊕ X''). -/
def ArrowPair.splitting := D.homZeroPart.splitting.comp ((removePlanes q _).homTarget _)
```
