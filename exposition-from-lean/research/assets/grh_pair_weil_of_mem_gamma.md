---
type: lemma
title: "Pullback formula for the Weil representation at rational unitary points"
status: draft
source:
  kind: note
depends_on: [grh_space_theta_u3f1, grh_theta_omega_rat_embed, grh_on_hom_mem_gamma, grh_space_omega_u3f1]
uses_definitions: [grh_space_gamma, grh_pair_weil, grh_std_form_2, grh_g_mat, grh_space_2, grh_weil_data, grh_space_hom, grh_heis_rep, grh_pair_char, grh_space_omega]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_of_mem_Gamma"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "173-177"
  statement_hash: "3903e782d60b"
  proof_hash: "4226de61b0e8"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each of its infinite places, and write $`\mathbb A_E`$ for its adele ring. Let $`n,n'`$ be finite index sets and let $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$ be sign vectors. Write $`J_{s,\mathbb A}`$ for the [standard adelic form](../definitions/grh_std_form_2.md), with matrix $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. Write $`G(E,s)`$ for its adelic unitary group and, as in the [definition of the underlying adelic matrix](../definitions/grh_g_mat.md), write a group element $`q`$ also for its adelic matrix.

Let $`S=(J_S,X_S)`$ and $`T=(J_T,X_T)`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ and $`s'`$, respectively. Thus each space $`(J,X)`$ has a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`X`$ satisfying $`X^*J_{\mathbb A_E}X=J_{s,\mathbb A}`$ for its sign vector, where $`J_{\mathbb A_E}`$ is obtained by applying the diagonal embedding to the entries of $`J`$. Write $`\Gamma_S=X_S^{-1}U(J_S)(E)X_S`$ and $`\Gamma_T=X_T^{-1}U(J_T)(E)X_T`$ for the [embedded rational unitary subgroups](../definitions/grh_space_gamma.md).

Fix $`g\in G(E,s)`$ and continuous circle-valued characters $`a,b`$ of the norm-one adeles of $`E`$ that are trivial on the rational norm-one elements. Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ and fix $`h\in G(E,s')`$. Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), indexed by $`n'\times n`$. Let $`\omega_{a,b}`$ denote the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(S,T)`$ on the model $`\mathcal S(V)`$, and write $`\widetilde F(x)=\theta_V(\varrho_V(x)F)`$ for the pointwise evaluation of a model vector $`F`$, where $`\theta_V`$ is the [theta functional](../definitions/grh_space_theta.md) of $`V`$ and $`\varrho_V`$ is its [Heisenberg representation](../definitions/grh_heis_rep.md).

If $`g\in\Gamma_S`$ and $`h\in\Gamma_T`$, then for every $`f\in\mathcal S(V)`$ and every $`x:n'\times n\to\mathbb A_E`$,

```math
\widetilde{\omega_{a,b}(g,h)f}(x)
=\widetilde f\!\left(\bigl(h^{-1}\otimes g^{\mathsf T}\bigr)x\right).
```

Here $`\otimes`$ is the Kronecker product and the product with $`x`$ is matrix–vector multiplication. Under the identification of $`x`$ with an $`n'\times n`$ adelic matrix, the argument on the right is $`h^{-1}xg`$.

## Proof

By the definition of the rational subgroups, choose $`u\in U(J_S)(E)`$ and $`v\in U(J_T)(E)`$ whose images under the respective rational embeddings are $`g`$ and $`h`$. Since $`a`$ and $`b`$ are trivial on rational norm-one elements, their values at the determinants of these images of rational unitary elements are $`1`$, so $`a(\det h)=b(\det g)=1`$. The formula for the [determinant character](../definitions/grh_pair_char.md) $`\chi_{a,b}`$ therefore gives $`a(\det h)b(\det g)^{-1}=1`$. With $`k=\rho_{\mathrm{Hom}}(g,h)`$, for the action on the Hom space $`\rho_{\mathrm{Hom}}`$, the definition of $`\omega_{a,b}`$ now gives $`\omega_{a,b}(g,h)=\omega_V(k)`$, where $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md).

The rational embeddings are homomorphisms, so $`g^{-1}`$ and $`h^{-1}`$ are the images of $`u^{-1}`$ and $`v^{-1}`$. Since $`\rho_{\mathrm{Hom}}`$ is a homomorphism, $`k^{-1}=\rho_{\mathrm{Hom}}(g^{-1},h^{-1})`$. Since [the action on the Hom space preserves rational points](grh_on_hom_mem_gamma.md), applied to these two inverse elements, $`k^{-1}\in\Gamma_V`$. Thus $`k^{-1}`$ is the image of a rational unitary element of $`V`$, and the [invariance of the theta functional under rational unitary points](grh_theta_omega_rat_embed.md) gives $`\theta_V\circ\omega_V(k^{-1})=\theta_V`$.

Fix $`f\in\mathcal S(V)`$ and $`x:n'\times n\to\mathbb A_E`$. By the [adelic evaluation by the theta functional](grh_space_theta_u3f1.md) and the invariance just established,

```math
\widetilde{\omega_{a,b}(g,h)f}(x)
=\theta_V\!\left(\varrho_V(x)\omega_V(k)f\right)
=\theta_V\!\left(\omega_V(k^{-1})\varrho_V(x)\omega_V(k)f\right).
```

Since [the adelic Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md), the vector inside the last application of $`\theta_V`$ equals $`\varrho_V(k^{-1}x)\omega_V(k^{-1})\omega_V(k)f`$. The composition law for a monoid representation makes the product of Weil operators the identity, since $`k^{-1}k=1`$. Applying the [adelic evaluation by the theta functional](./grh_space_theta_u3f1.md) again gives $`\widetilde f(k^{-1}x)`$.

By the definitions of $`\rho_{\mathrm{Hom}}`$ and of the Kronecker product homomorphism, the matrix of $`\rho_{\mathrm{Hom}}(p,q)`$ is $`q\otimes(p^{-1})^{\mathsf T}`$. Substituting $`p=g^{-1}`$ and $`q=h^{-1}`$ yields $`k^{-1}=h^{-1}\otimes g^{\mathsf T}`$. The matrix-coordinate form follows from Kronecker multiplication and matrix vectorization, which identifies multiplication by $`A\otimes B^{\mathsf T}`$ on pair-indexed vectors with the map $`x\mapsto AxB`$ on matrices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L173-L177)

```lean
/-- For rational points g of U(S) and h of U(T), every f in 𝒮(Hom(S,T)) and every adelic matrix
x satisfy (ω_{a,b}(g,h)f)~(x) = f̃(h⁻¹xg). -/
lemma pairWeil_of_mem_Gamma {h} :
    g ∈ S.Γ → h ∈ T.Γ → ∀ f x, pairWeil S T a b (g, h) f x = f (h⁻¹.mat ⊗ₖ g.matᵀ *ᵥ x) := by
  rintro ⟨u, ⟨⟩⟩ ⟨v, ⟨⟩⟩ f x
  rw [← θ_ϱ, ← theta_omega_ratEmbed, (onHom_mem_Gamma S T ⟨u⁻¹, rfl⟩ ⟨v⁻¹, rfl⟩).choose_spec]
  simp [ω_ϱ, rep_apply_apply, ← map_mul]
```
