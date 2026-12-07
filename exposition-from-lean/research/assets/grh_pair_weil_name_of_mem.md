---
type: lemma
title: "Equivariance of the mixed-model name operator under integral finite components"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_apply, grh_omega_name, grh_name_box_indicator, grh_omega_proj_on, grh_name_proj_on, grh_on_hom_snd, grh_on_hom_at_place_mem, grh_on_hom_snd_inv_mul_vec]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_pair_weil, grh_name, grh_mat_to_vec, grh_vec_to_mat, grh_weil_data, grh_space_2, grh_space_hom, grh_proj_on, grh_pair_char, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_name_of_mem"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "101-104"
  statement_hash: "43a9bf8d9eeb"
  proof_hash: "cd82ed2a2aab"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding at each infinite place. Let $`I`$ and $`J`$ be finite index sets with sign functions $`s:I\to\mathbb Z^\times`$ and $`s':J\to\mathbb Z^\times`$. Let $`A`$ be a set of finite places of $`E`$ with $`A\cap\overline A=\varnothing`$, where $`\overline A`$ is the conjugate set. Put $`X=(\mathbb A_{E,f})^{J\times I}`$. Let $`\Psi:X\to\mathbb C`$ be Schwartz–Bruhat above $`A`$. Explicitly, $`\Psi`$ is locally constant, $`\Psi(e_Ax)=\Psi(x)`$ for all $`x\in X`$, and there is a compact set $`C\subseteq X`$ containing $`e_Ax`$ whenever $`\Psi(x)\ne0`$. Here $`e_A`$ is the finite adelic idempotent with component $`1`$ at places in $`A`$ and $`0`$ elsewhere.

Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md), indexed by $`(I,s)`$ and $`(J,s')`$, respectively. Each consists of a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix becomes the diagonal sign matrix at every infinite place and the identity at the finite places. Write $`V=\mathrm{Hom}(S,T)`$ for the [Hom space](../definitions/grh_space_hom.md) and $`\mathcal S(V)`$ for its adelic Weil model. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the diagonally embedded norm-one elements of $`E`$. Let $`g\in G(E,s)`$ and $`h\in G(E,s')`$, where each $`G`$ is the product of the complex unitary groups of the corresponding diagonal sign form at the infinite places and the finite adelic unitary group of the identity form. Assume that their finite components satisfy $`g_f\in K_0(E,I)`$ and $`h_f\in K_0(E,J)`$. Here $`K_0(E,L)=G_f(E,L)\cap\mathrm{GL}_L(\widehat{\mathcal O}_E)`$ is the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), so the matrix and its inverse have integral entries at every finite place.

Let $`\omega_{a,b}`$ be the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`S,T`$, and let $`\mathcal N_A(\Phi)`$ be the operator on $`\mathcal S(V)`$ given by the [naming map](../definitions/grh_name.md) for a function $`\Phi:X\to\mathbb C`$. For every $`f\in\mathcal S(V)`$,

```math
\omega_{a,b}(g,h)\bigl(\mathcal N_A(\Psi)f\bigr)
= \mathcal N_A(\Psi')\bigl(\omega_{a,b}(g,h)f\bigr),
```

where, for every $`x\in X`$,

```math
\Psi'(x)=\Psi\!\left(\mathrm{vec}\!\left(h_f^{-1}\mathrm{vec}^{-1}(x)g_f\right)\right).
```

Here $`\mathrm{vec}^{-1}(x)`$ is the $`J\times I`$ [matrix](../definitions/grh_vec_to_mat.md) with entry $`x(i,j)`$ at row $`i`$, column $`j`$, and $`\mathrm{vec}`$ is the [inverse identification](../definitions/grh_mat_to_vec.md).

## Proof

Put $`q=\rho_{\mathrm{Hom}}(g,h)`$, the image under the action on the Hom space, let $`M`$ be the matrix of its finite component $`q_f`$ on $`X`$, and write $`\Omega=\omega_V(q)`$. At every finite place $`w`$, evaluation sends each of $`g_f,h_f`$ and its inverse to matrices over the local integers $`\mathcal O_w`$. The evaluated matrices and their evaluated inverses still multiply to the identity because evaluation is a ring homomorphism. Thus the evaluations of $`g_f`$ and $`h_f`$ belong to the respective local integral subgroups $`K_w`$. Since [the Hom action](grh_on_hom_at_place_mem.md) at $`w`$ preserves these local integral subgroups, the evaluation of $`q_f`$ also belongs to $`K_w`$ at every finite place.

Let $`\mathbf 1_{\Lambda_A}`$ be the complex-valued indicator of the integral box on $`A`$, consisting of the vectors in $`X`$ whose entries are integral at every place of $`A`$. Write $`P^A_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md). The local integrality of $`q_f`$ on $`A`$ gives, by invariance of the integral box under locally integral unitary matrices, that $`Mx`$ lies in this box exactly when $`x`$ does. Consequently $`\mathbf 1_{\Lambda_A}\circ M=\mathbf 1_{\Lambda_A}`$ as functions on $`X`$. Also, [commutation of the Weil action with the projection at integral places](grh_omega_proj_on.md) applies to $`q`$ by the same local integrality and yields $`\Omega P^A_V f=P^A_V\Omega f`$.

Since $`A`$ is conjugation-disjoint and $`\Psi`$ is Schwartz–Bruhat above $`A`$, the second identity of the [Weil action on mixed-model names](grh_omega_name.md) gives

```math
\Omega\bigl(\mathcal N_A(\Psi)f\bigr)
= \mathcal N_A(\Psi\circ M^{-1})\bigl(\Omega(\mathcal N_A(\mathbf 1_{\Lambda_A}\circ M)f)\bigr).
```

Replace $`\mathbf 1_{\Lambda_A}\circ M`$ by $`\mathbf 1_{\Lambda_A}`$. Conjugation-disjointness gives $`\mathcal N_A(\mathbf 1_{\Lambda_A})=P^A_V`$ because [the integral-box indicator names the projection](grh_name_box_indicator.md). Commuting $`\Omega`$ past $`P^A_V`$ and then using that [the name operator is unchanged by projecting its input](grh_name_proj_on.md), applied to the function $`\Psi\circ M^{-1}`$, gives

```math
\mathcal N_A(\Psi\circ M^{-1})\bigl(\Omega(P^A_V f)\bigr)
= \mathcal N_A(\Psi\circ M^{-1})\bigl(P^A_V\Omega f\bigr)
= \mathcal N_A(\Psi\circ M^{-1})(\Omega f).
```

The inverse finite action is given by the [inverse finite-adelic action on vectorized matrices](grh_on_hom_snd_inv_mul_vec.md). In the row–column identification it sends $`x`$ to $`\mathrm{vec}(h_f^{-1}\mathrm{vec}^{-1}(x)g_f)`$. Hence $`\Psi\circ M^{-1}=\Psi'`$ pointwise.

Finally, [evaluation of the twisted Weil representation](grh_pair_weil_apply.md) identifies $`\omega_{a,b}(g,h)`$ with $`c\Omega`$, where $`c=a(\det h)b(\det g)^{-1}`$ by the definition of the [determinant character](../definitions/grh_pair_char.md). The operator $`\mathcal N_A(\Psi')`$ is complex-linear, since the naming map takes values in complex-linear operators, so

```math
\omega_{a,b}(g,h)\bigl(\mathcal N_A(\Psi)f\bigr)
= c\,\mathcal N_A(\Psi')(\Omega f)
= \mathcal N_A(\Psi')\bigl(\omega_{a,b}(g,h)f\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L101-L104)

```lean
/-- Let A ∩ Ā = ∅, Ψ be Schwartz–Bruhat above A, and g, h adelic with finite parts g_f, h_f
integral at all finite places (in K₀). Then ω_{a,b}(g,h)(Ψ ⊗ f) = Ψ′ ⊗ ω_{a,b}(g,h)f, with
Ψ′(x) = Ψ(h_f⁻¹xg_f). -/
lemma pairWeil_name_of_mem (hg : g.2 ∈ Kf ..) (hh : h.2 ∈ Kf ..) f : pairWeil S T a b (g, h)
    (name _ A Ψ f) = name _ A (Ψ <| matToVec <| h.2⁻¹.1.1 * vecToMat · * g.2.1.1) (pairWeil S T a b
  (g, h) f) := by rw [pairWeil_apply, (omega_name ..).2, (funext _ : (boxIndicator _ _ <| _ *ᵥ ·) =
  _), name_boxIndicator, ω_projOn] <;> simp_all [name_projOn, mulVec_mem_integralBox, -onHom_snd]
```
