---
type: definition
title: "Integral frame associated with an adapted splitting"
status: draft
depends_on: [grh_reads_at_2, grh_splitting, grh_is_base_adapted, grh_integral_frame, grh_is_ortho_integral, grh_std_form_2, grh_space_2, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "adaptedFrame"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "112-119"
  statement_hash: "7ed4c0f4fc20"
  proof_hash: "5d806471ca56"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n',r'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, and let $`W`$ and $`W'`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$. Write their Gram matrices and invertible adelic frames as $`(J,x)`$ and $`(J',x')`$. Write $`J_{s,\mathbb A}`$ and $`J_{s',\mathbb A}`$ for the [standard adelic forms](grh_std_form_2.md), with infinite components $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ and finite components the respective identity matrices. Thus $`x^\dagger\widetilde Jx=J_{s,\mathbb A}`$ and $`(x')^\dagger\widetilde{J'}x'=J_{s',\mathbb A}`$, where a tilde denotes entrywise diagonal embedding into the adeles and $`\dagger`$ denotes conjugate transpose for the CM involution.

Let $`F`$ be a [semilocal field](grh_semilocal_field.md) with distinguished subring $`O`$. Let $`S`$ be a set of finite places of $`E`$ and $`\pi:\mathbb A_{E,f}\to F`$ a ring homomorphism. Assume that $`\pi`$ [reads the components](grh_reads_at_2.md) at $`S`$. This means that $`S`$ is disjoint from its conjugate and that, for every finite adele $`a`$, $`\pi(a)\in O`$ if and only if $`e_Sa\in\widehat{\mathcal O}_E`$, where $`e_S`$ is $`1`$ on $`S`$ and $`0`$ elsewhere and $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. It also means that $`\pi`$ is continuous and has a continuous additive section $`\sigma:F\to\mathbb A_{E,f}`$ satisfying $`\pi(\sigma(y))=y`$ for all $`y\in F`$ and $`\sigma(\pi(a))=e_Sa`$ for all $`a\in\mathbb A_{E,f}`$.

Let $`A\in\mathrm{Spl}_{r'}(W',W)`$ be a [splitting](grh_splitting.md) of $`W'`$ over $`W`$ indexed by $`r'`$. Its matrices are $`k,\ell\in\mathrm{Mat}_{n',r'}(E)`$ and $`i\in\mathrm{Mat}_{n',n}(E)`$, with

```math
k^\dagger J'k=\ell^\dagger J'\ell=0,\qquad \ell^\dagger J'k=1_{r'},\qquad i^\dagger J'i=J,\qquad i^\dagger J'k=i^\dagger J'\ell=0,\qquad |n'|=|n|+2|r'|.
```

Write its adelic frame matrices in standard coordinates as

```math
k_{\mathbb A}=(x')^{-1}\widetilde k,\qquad \iota=(x')^{-1}\widetilde i\,x,\qquad \ell_{\mathbb A}=(x')^{-1}\widetilde\ell.
```

Assume $`A`$ is [base-adapted](grh_is_base_adapted.md). In other words, the matrix $`M=[\ell_{\mathbb A}\mid k_{\mathbb A}\mid\iota]`$, with columns indexed by $`(r'\sqcup r')\sqcup n`$, is [orthonormal at infinity and integral](grh_is_ortho_integral.md): it satisfies $`M_w^\dagger M_w=1`$ at every infinite place $`w`$, and every entry of its finite component belongs to $`\widehat{\mathcal O}_E`$.

For an adelic matrix $`B`$, let $`T(B)`$ be the matrix over $`F`$ obtained by taking the finite component of each entry and applying $`\pi`$. We write $`\mathrm{fr}^\pi_A\in\mathrm{Fr}_O(n';n,r')`$ for the [integral frame](grh_integral_frame.md) with the six matrices

```math
\begin{aligned}
K&=T(k_{\mathbb A}), & I&=T(\iota), & L&=T(\ell_{\mathbb A}),\\
K'&=T(\ell_{\mathbb A}^\dagger J_{s',\mathbb A}), & I'&=T(J_{s,\mathbb A}\,\iota^\dagger J_{s',\mathbb A}), & L'&=T(k_{\mathbb A}^\dagger J_{s',\mathbb A}).
\end{aligned}
```

The blocks $`K,L`$ have row and column index sets $`(n',r')`$, and $`I`$ has index sets $`(n',n)`$. The row blocks $`K',L'`$ have index sets $`(r',n')`$, and $`I'`$ has index sets $`(n,n')`$. Put $`D=r'\sqcup(n\sqcup r')`$. The defining property of an integral frame requires that the concatenated matrices $`P=[K\mid I\mid L]\in\mathrm{Mat}_{n',D}(F)`$ and $`Q=\begin{bmatrix}K'\\ I'\\ L'\end{bmatrix}\in\mathrm{Mat}_{D,n'}(F)`$ both have all entries in $`O`$ and satisfy

```math
PQ=1_{n'},\qquad QP=1_D.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L112-L119)

```lean
/-- For an adapted splitting A, the images under π of the finite parts of the adelic frame (k,
ι, l) and its dual frame, as mutually inverse integral matrices over F. -/
noncomputable def adaptedFrame (h : ReadsAt S π) (A : W'.Splitting W r') [k : IsBaseAdapted A] :
  IntegralFrame F n' n r' := by
  constructor
  simp +arith [↓mul_eq_one_comm_of_card_eq _ n', A.card_eq, ← add_assoc]
  use ?_, ?_, by simpa [map_add, -RingHom.coe_comp] using
    congr((π.comp (.snd ..)).mapMatrix $A.sum_frame_mul_coord_eq_one)
  repeat cases k; simp_all [IsOrthoIntegral, IsIntMatrix, h.2, mul_mem, kCoord, iCoord, lCoord,
    star_mem_Ô, stdForm]
```
