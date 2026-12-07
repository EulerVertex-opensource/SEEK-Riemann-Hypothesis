---
type: lemma
title: "Preservation of standard data by the pair Weil action at points integral above p"
status: draft
source:
  kind: note
depends_on: [grh_norm_padic_det, grh_on_hom_fin, grh_omega_mem_standard_data]
uses_definitions: [grh_has_weight, grh_standard_data, grh_pair_weil, grh_std_space_2, grh_local_level, grh_parameters_2, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.pairWeil_mem_standardData"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "112-116"
  statement_hash: "a7bb6a082f27"
  proof_hash: "9f1e41dcdc90"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, set $`K=\mathbb Q(i\sqrt d)`$, and let $`E`$ be the cyclotomic extension of $`K`$ of order $`N_1(s)`$ with its specified CM type and Weil data. Let $`n,n'`$ be finite index sets, let $`I_n,I_{n'}`$ be the [standard definite Hermitian spaces](../definitions/grh_std_space_2.md) with identity Gram matrices and identity adelic frames, and put $`V=\mathrm{Hom}(I_n,I_{n'})`$ with its induced Hermitian form and adelic frame.

Let $`e,e_a`$ be integer-valued functions on the infinite places of $`E`$. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the diagonal norm-one elements of $`E`$. For each finite place $`w`$, let $`k_w`$ be its residue field and let $`\psi_w,\psi'_w`$ be complex-valued multiplicative characters of $`k_w`$. Let $`p`$ be a rational prime, fix a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, and write $`\mathcal O_\iota=\{z\in\mathbb C:|\iota_p(z)|_p\le1\}`$. For $`\delta\in\mathcal O_K`$, the [standard data](../definitions/grh_standard_data.md) $`\mathcal S^{\mathrm{std}}_\delta(V)`$ are the $`\mathcal O_\iota`$-span in the Weil model $`\mathcal S(V)`$ of the vectors $`\varrho_f(x)\theta^{\mathrm{vac}}_V`$, where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), $`\theta^{\mathrm{vac}}_V`$ is the scaled vacuum and $`x`$ ranges over the finite adelic $`n'\times n`$ matrices for which every entry of $`\delta x`$ is integral at every $`w\mid p`$.

Fix $`f\in\mathcal S(V)`$. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi`$, that $`b`$ has weight $`e_a`$ with tame residue characters $`\psi'`$, and that $`f\in\mathcal S^{\mathrm{std}}_\delta(V)`$. Here having a weight and tame part means that the residue characters are trivial at all but finitely many places and that, on every norm-one adele with integral finite part, the character value is the product of the archimedean coordinates raised to the prescribed weights and the residue characters evaluated on the corresponding reductions.

For every $`g\in G_f(E,n)`$ and $`h\in G_f(E,n')`$, assume that $`g_w\in\mathrm{GL}_n(\mathcal O_{E_w})`$ and $`h_w\in\mathrm{GL}_{n'}(\mathcal O_{E_w})`$ at every $`w\mid p`$. Here $`G_f(E,m)`$ is the finite adelic unitary group for the identity form on coordinates indexed by $`m`$. Then, for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ of $`(I_n,I_{n'})`$,

```math
\omega_{a,b}\bigl((1,g),(1,h)\bigr)f\in\mathcal S^{\mathrm{std}}_\delta(V).
```

## Proof

Write $`u=(1,g)`$ and $`v=(1,h)`$, with identity components at the infinite places. Let $`t=\rho_{\mathrm{Hom}}(u,v)`$ be the induced unitary element on $`V`$, given by the action on the Hom space. Its action on matrices is $`X\mapsto vXu^{-1}`$. Since [the Hom action sends finite inputs to a finite element](grh_on_hom_fin.md), $`t=(1,t_f)`$, where $`t_f`$ is its finite component. At each $`w\mid p`$, the hypotheses on $`g_w`$ and $`h_w`$ give $`(t_f)_w\in\mathrm{GL}_{n'\times n}(\mathcal O_{E_w})`$, where the general linear group is indexed by the set of pairs $`n'\times n`$. In matrix coordinates, this follows because the matrix of the action is $`h_w\otimes(g_w^{-1})^{\mathsf T}`$ and its inverse is $`h_w^{-1}\otimes g_w^{\mathsf T}`$. Both matrices have integral entries. Thus $`t_f`$ belongs to the subgroup $`K_p`$ integral above $`p`$ for the index set $`n'\times n`$. The [preservation of standard data by the Weil action of elements integral above](grh_omega_mem_standard_data.md) $`p`$, applied to $`V`$, $`t_f`$, and $`f`$, gives

```math
\omega_V(t)f\in\mathcal S^{\mathrm{std}}_\delta(V).
```

By the definition of $`\omega_{a,b}`$ and of its character, the vector in the conclusion is $`\lambda\,\omega_V(t)f`$, where

```math
\lambda=a(\det v)\,b(\det u)^{-1}.
```

Since $`v=(1,h)`$, its determinant is $`\det_f(h)`$, the determinant of a finite unitary element, with the standard signs. The same identification holds for $`u`$ and $`g`$. Apply the [unit](grh_norm_padic_det.md) $`p`$-adic norm of a weighted character on an integral finite determinant first to $`a`$ and $`h`$ using the weight and tame part $`(e,\psi)`$, and then to $`b`$ and $`g`$ using $`(e_a,\psi')`$. The local integrality hypotheses give

```math
|\iota_p(a(\det v))|_p=1,\qquad |\iota_p(b(\det u))|_p=1.
```

The character values lie on the unit circle and are nonzero. The ring homomorphism preserves products and inverses of nonzero elements, so multiplicativity of the $`p`$-adic norm gives $`|\iota_p(\lambda)|_p=1`$. Hence $`\lambda\in\mathcal O_\iota`$. The standard data form an $`\mathcal O_\iota`$-submodule, so scalar closure applied to $`\omega_V(t)f`$ gives $`\lambda\,\omega_V(t)f\in\mathcal S^{\mathrm{std}}_\delta(V)`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L112-L116)

```lean
/-- For characters a, b with given weights and tame parts, the action ω of a pair (g,h) of
finite points integral above p preserves the set Std_δ of data on Hom(I_n, I_{n'}) at ι. -/
lemma pairWeil_mem_standardData {δ f} (ha : a.HasWeight e ψ) (hb : b.HasWeight ea ψ') (hf :
  f ∈ standardData _ δ) {g h} (hg : g ∈ integralAbove n p) (hh : h ∈ integralAbove n' p) :
  pairWeil (stdSpace ..) (stdSpace ..) a b ((1, g), 1, h) f ∈ standardData _
  δ := (standardData ..).smul_mem ⟨_, show ‖_‖ ≤ 1 by simp [AutChar.HasWeight.norm_padic_det, *]⟩
  (G.onHom_fin g h ▸ omega_mem_standardData (by simp_all [localLevel]) hf)
```
