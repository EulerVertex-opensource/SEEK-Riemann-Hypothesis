---
type: lemma
title: "Finite sum decomposition with bounds for a jointly invariant theta-lift chain"
status: draft
source:
  kind: note
depends_on: [grh_sum_chain_mem_nsmul, grh_class_aut_eq_bot_of_le_chosen_level, grh_card_x, grh_n_mono, grh_level_of_le_kf, grh_principal_level_le_column_level, grh_pi_g_bar_ne_zero, grh_pi_mul_star, lib_integral_finite_adeles_compact_open]
uses_definitions: [grh_is_jointly_invariant, grh_data_lift_kernel, grh_column, grh_column_level, grh_tensor_chain_pure, grh_chain_comb, grh_parameters_2, grh_data_2, grh_weyl_index, grh_hom_x, grh_data_translations, grh_std_classes, grh_principal_level, grh_is_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_chain_eq_sum"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "302-312"
  statement_hash: "4ecd79594126"
  proof_hash: "6eb97e45f68c"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) over $`P`$, and let $`\vartheta`$ be a twist of $`D`$. Let $`E`$ be the CM field of $`D`$, let $`m`$ be its natural number $`m`$, and let $`X_j`$ be its basis index set at stage $`j\in\mathbb N`$. Write $`G_j=G_f(E,X_j)`$ for the finite adelic unitary group of the standard definite space on $`X_j`$, $`V_j=\mathbb C^{I_{X_j,\kappa}}`$ for its space of Weyl coordinate vectors, where $`I_{X_j,\kappa}`$ is the [set of families of chosen standard tableaux](../definitions/grh_weyl_index.md) and $`\kappa`$ is the column multiplicity function of $`D`$, and $`K^{\mathrm{col}}_j`$ for the [column level](../definitions/grh_column_level.md) at stage $`j`$. Let $`S_j`$ be the finite part of the Weil model for the [Hermitian space of maps](../definitions/grh_hom_x.md) $`\mathrm{Hom}(X_j,X_{j+1})`$ from the standard space on $`X_j`$ to that on $`X_{j+1}`$. This finite part is the complex span of the finite Heisenberg translates of the vacuum. Let $`k_j=\mathcal K^X_{\vartheta_{\mathrm{tame}},j}`$ be the [theta kernel for the lift from stage](../definitions/grh_data_lift_kernel.md) $`j`$ to stage $`j+1`$, where $`\vartheta_{\mathrm{tame}}`$ is the underlying tame character of $`\vartheta`$. Write $`\omega_j`$ and $`J_j`$ for its representation on $`S_j`$ and its jet map $`S_j\to\mathrm{Hom}_{\mathbb C}(V_j,V_{j+1})`$, respectively.

Let $`\mathcal X=\mathrm{Translations}`$ be the set of [families of finite adelic translation matrices](../definitions/grh_data_translations.md), the sequences of finite adelic matrices whose $`j`$th matrix has rows indexed by $`X_{j+1}`$ and columns indexed by $`X_j`$. Let $`\Psi:\mathcal X\to\mathbb C`$ have finite support $`F`$, and let $`\Phi_x=(\Phi_{x,j})_{j\in\mathbb N}`$ with $`\Phi_{x,j}\in S_j`$ for every $`x\in\mathcal X`$. Put $`S^{\otimes}_{<0}=\mathbb C`$ and $`S^{\otimes}_{< j+1}=S_j\otimes_{\mathbb C}S^{\otimes}_{< j}`$. For a sequence $`f=(f_j)`$ with $`f_j\in S_j`$, write $`f^{\otimes}_{<0}=1`$ and $`f^{\otimes}_{< j+1}=f_j\otimes f^{\otimes}_{< j}`$ for the [pure tensor](../definitions/grh_tensor_chain_pure.md). Set $`t_x=(\Phi_x)^{\otimes}_{< m}`$.

Assume joint invariance in the following sense. For every tuple $`a=(a_j)_{j\in\mathbb N}`$ with $`a_j\in K^{\mathrm{col}}_j`$ and $`a_j=1`$ for $`j\ge m`$, and every complex-linear map $`\beta:S^{\otimes}_{< m}\to V_m`$, one has

```math
\sum_{x\in F}\Psi(x)\,\beta\!\left(\bigl((\omega_j(a_j,a_{j+1})\Phi_{x,j})_{j\in\mathbb N}\bigr)^{\otimes}_{< m}\right)
=\sum_{x\in F}\Psi(x)\,\beta(t_x).
```

Let $`N_j:G_j\times V_j\to\mathbb R`$ be arbitrary functions and let $`r:\mathbb N\to\mathbb R`$ satisfy $`r(j)\ge0`$ for every $`j\in\mathbb N`$. Suppose that for every $`x\in F`$, every $`j< m`$, and every $`u\in G_j`$, $`h\in G_{j+1}`$, and $`v\in V_j`$,

```math
N_{j+1}\bigl(h,J_j(\omega_j(u,h)\Phi_{x,j})v\bigr)\le r(j)N_j(u,v).
```

Let $`\phi\in\mathcal C_D`$, the [space of level-invariant columns](../definitions/grh_column.md), be a stage-zero algebraic form of weight $`(\kappa,0)`$ fixed under right translation by $`K^{\mathrm{col}}_0`$, and let $`B\in\mathbb R`$. Assume $`N_0(u,\phi(u))\le B`$ for every $`u\in G_0`$. Write $`C_x`$ for the composite of the $`m`$ theta lifts given by the kernels $`k_j`$ and the data $`\Phi_{x,j}`$, applied in increasing stage order. Thus the [finite linear combination of theta-lift chains](../definitions/grh_chain_comb.md) is $`\Theta^{\Psi,\Phi}_{\vartheta_{\mathrm{tame}},m}=\sum_{x\in F}\Psi(x)C_x`$ as a linear map on stage-zero forms.

For every $`g\in G_m`$, there is a family of complex-linear maps $`\beta_i:S^{\otimes}_{< m}\to V_m`$ indexed by the natural numbers $`i< q`$, where

```math
q=\prod_{0\le j< m}\#\bigl(\Gamma_j\backslash G_j/K^{\mathrm{col}}_j\bigr)
```

and $`\Gamma_j`$ is the image of the rational points of the standard unitary group in $`G_j`$, so that $`\Gamma_j\backslash G_j/K^{\mathrm{col}}_j`$ is the set of double cosets at level $`K^{\mathrm{col}}_j`$. Here $`\#`$ is ordinary cardinality for a finite set and is zero for an infinite set. For every $`i< q`$ and every $`x\in F`$,

```math
N_m(g,\beta_i(t_x))\le\left(\prod_{0\le j< m}r(j)\right)B,
```

and

```math
\sum_{i< q}\sum_{x\in F}\Psi(x)\,\beta_i(t_x)
=\bigl(\Theta^{\Psi,\Phi}_{\vartheta_{\mathrm{tame}},m}\phi\bigr)(g).
```

Empty products are $`1`$ and empty sums are $`0`$.

## Proof

Fix $`g\in G_m`$. For every $`j\in\mathbb N`$, put $`R_j=(\prod_{0\le \ell< j}r(\ell))B`$, and let $`\mathcal P_j(u,v)`$ mean $`N_j(u,v)\le R_j`$. The initial bound gives $`\mathcal P_0(u,\phi(u))`$ for every $`u\in G_0`$, since $`R_0=B`$. For $`x\in F`$ and $`j< m`$, if $`\mathcal P_j(u,v)`$ holds, then for every $`h\in G_{j+1}`$,

```math
N_{j+1}\bigl(h,J_j(\omega_j(u,h)\Phi_{x,j})v\bigr)
\le r(j)N_j(u,v)\le r(j)R_j=R_{j+1}.
```

The middle inequality uses $`r(j)\ge0`$, and the last equality follows by adjoining the factor at stage $`j`$ to the product. This gives the propagation of $`\mathcal P_j`$ required by the result on [jointly invariant sums of theta-lift chains at free levels](grh_sum_chain_mem_nsmul.md).

Fix $`j`$. The intersection defining $`K^{\mathrm{col}}_j`$ lies in the chosen level, which is [contained in the standard integral stabilizer](grh_level_of_le_kf.md) because it is defined by identity reductions at the chosen places. Let $`a\in\mathcal O_E`$ be the conjugate of the image of $`\pi_G`$, and let $`\pi\in\mathcal O_E`$ be the element chosen for the prime level $`N`$. The [principal congruence subgroup](../definitions/grh_principal_level.md) $`K_j(a\pi)`$ on $`X_j`$ [lies in the column level](grh_principal_level_le_column_level.md). Indeed, $`a`$ belongs to every chosen prime ideal, so congruence to the identity modulo $`a\pi`$ gives identity reduction there, and $`\pi\mid a\pi`$ gives the required last-row congruence modulo $`\pi`$.

For this datum, [nonvanishing of the conjugate level element](grh_pi_g_bar_ne_zero.md) gives $`a\ne0`$, and the [identity](grh_pi_mul_star.md) $`\pi\overline\pi=N`$ gives $`\pi\ne0`$ since $`N`$ is prime. Thus $`a\pi\ne0`$. The integral finite adeles $`\widehat{\mathcal O}_E`$ are [open in the finite adeles of the number field](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md) $`E`$ by part 1, and multiplication by $`a\pi\in E^\times`$ is a homeomorphism, so $`a\pi\widehat{\mathcal O}_E`$ is open as well. For $`b\in G_j`$, membership in $`K_j(a\pi)`$ requires the entries of $`b`$ and $`b^{-1}`$ to be integral and the entries of $`b-I`$ to lie in $`a\pi\widehat{\mathcal O}_E`$. These are finitely many open conditions on continuous matrix entries. Hence $`K_j(a\pi)`$ is open in $`G_j`$, and so is $`K^{\mathrm{col}}_j`$, a union of its cosets. This proves that each $`K^{\mathrm{col}}_j`$ is a [level subgroup](../definitions/grh_is_level_2.md). For $`j< m`$, the [cardinality of the basis index set](grh_card_x.md) and the [monotonicity of the rank sequence](grh_n_mono.md) give $`|X_j|=n_j\le n_m\le 2n_m`$. Thus the [triviality of rational stabilizers below the chosen congruence level](grh_class_aut_eq_bot_of_le_chosen_level.md) gives $`\Gamma_j\cap uK^{\mathrm{col}}_ju^{-1}=\{1\}`$ for every $`u\in G_j`$ and every $`j< m`$. Also, membership in $`\mathcal C_D`$ gives exactly the stage-zero level condition on $`\phi`$ required by the same lemma.

Let $`A\subseteq V_m`$ be the image of the set of complex-linear maps $`\beta:S^{\otimes}_{< m}\to V_m`$ satisfying $`\mathcal P_m(g,\beta(t_x))`$ for every $`x\in F`$, under the map

```math
\beta\longmapsto\sum_{x\in F}\Psi(x)\,\beta(t_x).
```

Apply the result on [jointly invariant sums of theta-lift chains](grh_sum_chain_mem_nsmul.md) with the kernels $`k_j`$, the set $`F`$, the maps $`L_x=\Psi(x)\,\mathrm{id}_{V_m}`$, and the predicates $`\mathcal P_j`$. The joint invariance hypothesis is the one for these $`L_x`$. The output space $`V_m`$ has the required rational scalar action by restriction of its complex scalar action. The lemma's final condition asks that the weighted evaluation of each linear map satisfying the terminal predicate belong to $`A`$, which holds by the definition of $`A`$. The lemma therefore gives

```math
\sum_{x\in F}\Psi(x)(C_x\phi)(g)\in q\,A,
```

where $`q\,A`$ is the $`q`$-fold pointwise sum of $`A`$. By the description of a $`q`$-fold set sum, there are $`a_i\in A`$ for $`i< q`$ whose sum is this vector. This characterization includes $`q=0`$, when the set sum is $`\{0\}`$ and the family is empty. For each $`i`$, choose a linear map $`\beta_i`$ witnessing $`a_i\in A`$. Its terminal predicate is the desired bound, and it satisfies $`a_i=\sum_{x\in F}\Psi(x)\,\beta_i(t_x)`$. Substituting these expressions for the $`a_i`$ gives the double sum. By the definition of $`\Theta^{\Psi,\Phi}_{\vartheta_{\mathrm{tame}},m}`$ as a sum over the finite support of $`\Psi`$, the sum of the weighted chain evaluations is exactly $`(\Theta^{\Psi,\Phi}_{\vartheta_{\mathrm{tame}},m}\phi)(g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L302-L312)

```lean
/-- The chain is a plain sum. Let ∑Ψ(x)⊗Φ_x be jointly invariant, each kernel multiply sizes N_j
by at most r_j ≥ 0, N_0(φ) ≤ B. Then ∑Ψ(x)·chain(Φ_x)φ(g) = ∑_i∑_x Ψ(x)β_i(⊗Φ_x), β_i
linear, one per tuple of classes, N_m(β_i(⊗Φ_x)) ≤ B∏r_j. -/
lemma exists_chain_eq_sum {Φ} (H : IsJointlyInvariant (D.liftKernel ϑ) D.m Ψ.support (Ψ · • .id) Φ)
  (N : ∀ _, _ → _ → ℝ) {r} (hr : ∀ j, 0 ≤ r j) (hs : ∀ x ∈ Ψ.support, ∀ j < D.m, ∀ g h v,
  N _ h ((D.liftKernel ϑ j).jetMatrix ((D.liftKernel ϑ j).ω (g, h) (Φ x j)) v) ≤ r j * N j g v) {φ :
  D.Column} {B} (hB : ∀ g, N 0 g (φ.1.1 g) ≤ B) g : ∃ β : Fin (∏ j ∈ range D.m, .card (StdClasses
  (D.columnLevel j))) → _ →ₗ[ℂ] _, (∀ i, ∀ x ∈ Ψ.support, N _ g (β i (TensorChain.pure (Φ x) _)) ≤
  (range D.m).prod r * B) ∧ ∑ i, ∑ x ∈ Ψ.support, Ψ x • β i (TensorChain.pure (Φ x) D.m) =
  (chainComb ϑ Ψ Φ D.m φ).1 g := by simpa [Finsupp.sum, ↓Set.mem_nsmul_iff_sum,
  Set.image, Classical.skolem, forall_and, ← _root_.funext_iff] using!
  (H.sum_chain_mem_nsmul _ (fun j h ↦ D.classAut_eq_bot_of_le_chosenLevel
  inf_le_left (by grind [card_X, D.n_mono h.le])) φ.2 (fun j ↦ (N j · · ≤ (range j).prod r * B))
  (by intros; grw [hs, prod_range_succ_comm, mul_assoc] <;> bound) (by simpa) (Set.mapsTo_image ..))
```
