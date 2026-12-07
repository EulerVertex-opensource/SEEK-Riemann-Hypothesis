---
type: lemma
title: "Simultaneous separation of finitely many Hecke eigensystems"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_hecke_algebra, grh_space_2, grh_eigen_part, grh_hecke_operator, grh_a, grh_data_chosen, grh_data_e, grh_fin_place, grh_hecke_split, grh_is_split_off_level, grh_principal_forms, grh_row_index, grh_std_form_2, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.exists_hecke_proj_eigenPart"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "162-167"
  statement_hash: "eb9256264217"
  proof_hash: "8db7753ada4a"
---

## Statement

Let $`P`$ be the [parameter datum](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Write $`E_D`$ for its [CM field](../definitions/grh_data_e.md) and put $`I=\Sigma_f(E_D)\times\mathbb N`$, where the [set of finite places](../definitions/grh_fin_place.md) $`\Sigma_f(E_D)`$ is the height-one spectrum of the ring of integers of $`E_D`$. Write $`A=\mathcal H_D`$ for the [Hecke algebra away from the chosen places](../definitions/grh_data_hecke_algebra.md). Its elements are families of complex-linear endomorphisms of the space $`\mathcal F_D(V)`$ of [principal-level forms](../definitions/grh_principal_forms.md), simultaneously induced by one group-algebra element supported on the subgroup trivial at the [chosen places](../definitions/grh_data_chosen.md). For $`x=(w,j)\in I`$, write $`T_x=T_{w,j}\in A`$ for the corresponding [Hecke operator](../definitions/grh_hecke_operator.md). It is the specified [split Hecke operator](../definitions/grh_hecke_split.md) when $`w`$ is [split and off the level](../definitions/grh_is_split_off_level.md), meaning that $`w`$ is split and neither $`w`$ nor its conjugate is chosen. Otherwise it is zero.

Let $`I_{Y_0}`$ be the [finite basis index set](../definitions/grh_row_index.md) of the initial row Hermitian space of $`D`$. For $`s:I_{Y_0}\to\mathbb Z^\times`$, an [adelic Gram point](../definitions/grh_space_2.md) $`V`$ for the standard form over $`E_D`$ with index set $`I_{Y_0}`$ and sign vector $`s`$, and $`d:I\to\mathbb C`$, define the [simultaneous Hecke eigenspace](../definitions/grh_eigen_part.md) by
```math
E_d(V)=\{y\in\mathcal F_D(V): T_x(V)y=d(x)y\text{ for every }x\in I\}.
```
Here $`V`$ consists of a matrix $`J`$ over $`E_D`$ and an invertible matrix $`u`$ over the [adelic ring](../definitions/grh_a.md) $`\mathbb A_{E_D}`$ satisfying $`u^*J_{\mathbb A_{E_D}}u=J_{s,\mathbb A_{E_D}}`$, where $`J_{\mathbb A_{E_D}}`$ is the [entrywise adelic image](../definitions/grh_to_adele_2.md) of $`J`$ and $`J_{s,\mathbb A_{E_D}}`$ is the [standard adelic form](../definitions/grh_std_form_2.md).

For every function $`q:I\to\mathbb C`$ and every finite subset $`F\subseteq (I\to\mathbb C)`$, there exists $`b\in A`$ such that, for every $`d\in\{q\}\cup F`$, every $`s:I_{Y_0}\to\mathbb Z^\times`$, every adelic Gram point $`V`$ for the standard form over $`E_D`$ with index set $`I_{Y_0}`$ and sign vector $`s`$, and every $`y\in E_d(V)`$,
```math
b(V)y=\begin{cases}y,&d=q,\\0,&d\ne q\end{cases}
```
The functions $`q`$ and the members of $`F`$ are arbitrary; their joint eigenspaces need not be nonzero.

## Proof

Fix $`q`$. We induct on the finite set $`F`$. When $`F=\varnothing`$, take the identity element $`b=1\in A`$. The only required system is $`q`$, and the identity acts as required on every $`E_q(V)`$.

Suppose $`b\in A`$ has the required property for $`F`$, and consider adjoining a function $`e:I\to\mathbb C`$. If $`e=q`$, the same $`b`$ suffices. Otherwise, function extensionality implies that there is $`x\in I`$ with $`e(x)\ne q(x)`$. Set $`\delta=e(x)-q(x)\ne0`$ and define
```math
b'=b-\delta^{-1}\bigl(bT_x-q(x)b\bigr).
```
All operations occur in the complex subalgebra $`A`$, so $`b'\in A`$. Multiplication of its endomorphisms is composition, with $`bT_x`$ acting by first applying $`T_x`$ and then $`b`$.

For any $`s,V,d`$ and $`y\in E_d(V)`$, the definition of $`E_d(V)`$ gives $`T_x(V)y=d(x)y`$. Complex linearity of $`b(V)`$ therefore yields
```math
\begin{aligned}
b'(V)y
&=b(V)y-\delta^{-1}\bigl(b(V)(T_x(V)y)-q(x)b(V)y\bigr)\\
&=\bigl(1-\delta^{-1}(d(x)-q(x))\bigr)b(V)y.
\end{aligned}
```
If $`d=q`$, the scalar factor is $`1`$, and the induction hypothesis gives $`b'(V)y=y`$. If $`d\in F`$ and $`d\ne q`$, the induction hypothesis gives $`b(V)y=0`$, hence $`b'(V)y=0`$. Finally, if $`d=e`$, the scalar factor is $`1-\delta^{-1}\delta=0`$, so $`b'(V)y=0`$, without requiring any information about $`b`$ on $`E_e(V)`$. These cases cover $`\{q\}\cup F\cup\{e\}`$.

The construction uses only $`b`$, $`e`$, $`q`$, and $`x`$, independently of $`s`$, $`V`$, and $`y`$. It therefore supplies the same element for all the spaces simultaneously, completing the induction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L162-L167)

```lean
lemma Data.exists_hecke_proj_eigenPart q (F : Finset _) : ∃ b : D.heckeAlgebra, ∀ d ∈ insert q F,
  ∀ {s} {V : Space _ _ s}, ∀ y ∈ D.eigenPart V d, b.1 V y = if d = q then y else 0 := F.induction
  ⟨1, by simp⟩ fun e F _ ⟨b, h⟩ ↦ (forall_imp_iff_exists_imp.1 (@funext _ _ e q)).elim fun x m ↦
  ⟨b - (e x - q x)⁻¹ • (b * D.heckeOperator x - q x • b), fun d k _ _ y l ↦ by
    by_cases n : d ∈ insert q F <;> simp +contextual [by simpa [eigenPart] using l, h d, *]
    clear * - k n m; simp_all [← sub_smul]⟩
```
