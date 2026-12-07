---
type: lemma
title: "The action on the Hom space preserves rational points"
status: draft
source:
  kind: note
depends_on: [grh_mem_gamma_iff_range, grh_on_hom_eq]
uses_definitions: [grh_space_gamma, grh_space_hom, grh_std_form_2, grh_g_mat, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.onHom_mem_Gamma"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "149-151"
  statement_hash: "10c1af644ac3"
  proof_hash: "f5706db65ec7"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`\iota:E\to\mathbb A_E`$ be the resulting diagonal embedding into its adeles. Let $`n,n'`$ be finite index sets and $`s:n\to\mathbb Z^\times`$, $`s':n'\to\mathbb Z^\times`$ be sign vectors. Write $`J_{r,\mathbb A}`$ for the [standard adelic form](../definitions/grh_std_form_2.md), the adelic matrix that is $`\mathrm{diag}(r)`$ at every infinite place and the identity at the finite places. The group $`G(E,r)`$ is the product of the complex unitary groups of $`\mathrm{diag}(r)`$ at the infinite places and the unitary group of the identity form over the finite adeles. As in the [definition of the underlying adelic matrix](../definitions/grh_g_mat.md), write $`k\in G(E,r)`$ also for its adelic matrix.

Let $`S=(J_S,x_S)`$ and $`T=(J_T,x_T)`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ and $`s'`$, respectively. Thus their Gram matrices are over $`E`$, their frames are invertible adelic matrices, and they satisfy $`x_S^*\iota(J_S)x_S=J_{s,\mathbb A}`$ and $`x_T^*\iota(J_T)x_T=J_{s',\mathbb A}`$, where $`\iota`$ acts entrywise and $`*`$ is conjugate transpose. For such a space $`V=(J_V,x_V)`$, let $`\Gamma_V`$ be the [image of the rational unitary group](../definitions/grh_space_gamma.md) $`U(J_V)(E)`$ under $`\gamma\mapsto x_V^{-1}\iota(\gamma)x_V`$, viewed in the corresponding adelic unitary group.

The [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(S,T)`$ has index set $`n'\times n`$, signs $`(i,j)\mapsto s'(i)s(j)`$, Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, and frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$. For every $`g\in G(E,s)`$ and $`h\in G(E,s')`$, if $`g\in\Gamma_S`$ and $`h\in\Gamma_T`$, then $`\rho_{\mathrm{Hom}}(g,h)\in\Gamma_{\mathrm{Hom}(S,T)}`$, where the action on the Hom space $`\rho_{\mathrm{Hom}}(g,h)`$ acts on adelic matrices indexed by $`n'\times n`$ by $`Z\mapsto h Z g^{-1}`$.

## Proof

Since $`E`$ is a CM number field, $`n`$ and $`n'`$ are finite index sets with sign vectors $`s`$ and $`s'`$, and $`(g,h)\in G(E,s)\times G(E,s')`$, the [component formula for the Hom action](grh_on_hom_eq.md) shows that $`k=\rho_{\mathrm{Hom}}(g,h)`$ lies in the ambient group $`G(E,s'\otimes s)`$ with components $`h_w\otimes(g_w^{-1})^{\mathsf T}`$ at each infinite place $`w`$ and $`h_f\otimes(g_f^{-1})^{\mathsf T}`$ at the finite adeles, where $`g=((g_w)_w,g_f)`$ and $`h=((h_w)_w,h_f)`$. By the [definition of the underlying adelic matrix](../definitions/grh_g_mat.md), the adelic matrix of $`k`$ has these entries at each place; since the projections from $`\mathbb A_E`$ to $`\mathbb C`$ and $`\mathbb A_{E,f}`$ are ring homomorphisms, $`k`$ has adelic matrix $`h\otimes(g^{-1})^{\mathsf T}`$, and hence its inverse $`k^{-1}\in G(E,s'\otimes s)`$ has adelic matrix $`(h\otimes(g^{-1})^{\mathsf T})^{-1}=h^{-1}\otimes g^{\mathsf T}`$ (over the commutative ring $`\mathbb A_E`$, $`(h\otimes(g^{-1})^{\mathsf T})(h^{-1}\otimes g^{\mathsf T})=(hh^{-1})\otimes(gg^{-1})^{\mathsf T}=I_{n'\times n}`$ and likewise in reverse order).

Since $`\Gamma_T`$ is a subgroup of $`G(E,s')`$, $`h\in\Gamma_T`$ implies $`h^{-1}\in\Gamma_T`$. Applying the [entrywise rationality criterion](grh_mem_gamma_iff_range.md) to $`g\in\Gamma_S`$ in $`S`$ and $`h^{-1}\in\Gamma_T`$ in $`T`$ shows that $`A=x_Sgx_S^{-1}`$ and $`B=x_Th^{-1}x_T^{-1}`$ have all entries in $`\iota(E)`$. By the definition of the [Hom space](../definitions/grh_space_hom.md), $`\mathrm{Hom}(S,T)`$ has frame $`X=x_T\otimes(x_S^{-1})^{\mathsf T}`$ and inverse frame $`X^{-1}=x_T^{-1}\otimes x_S^{\mathsf T}`$. The mixed-product rule for Kronecker products together with $`(x_Sgx_S^{-1})^{\mathsf T}=(x_S^{-1})^{\mathsf T}g^{\mathsf T}x_S^{\mathsf T}`$ gives

```math
Xk^{-1}X^{-1}
=\bigl(x_T\otimes(x_S^{-1})^{\mathsf T}\bigr)\bigl(h^{-1}\otimes g^{\mathsf T}\bigr)\bigl(x_T^{-1}\otimes x_S^{\mathsf T}\bigr)
=(x_Th^{-1}x_T^{-1})\otimes\bigl((x_S^{-1})^{\mathsf T}g^{\mathsf T}x_S^{\mathsf T}\bigr)
=B\otimes A^{\mathsf T}.
```

Every entry of $`B\otimes A^{\mathsf T}`$ is a product of an entry of $`B`$ and an entry of $`A`$, hence lies in $`\iota(E)`$ because $`\iota`$ is a ring homomorphism. Since $`k^{-1}\in G(E,s'\otimes s)`$, the [entrywise rationality criterion](grh_mem_gamma_iff_range.md) applied to $`k^{-1}`$ in $`\mathrm{Hom}(S,T)`$ yields $`k^{-1}\in\Gamma_{\mathrm{Hom}(S,T)}`$. Because $`\Gamma_{\mathrm{Hom}(S,T)}`$ is a subgroup, $`k\in\Gamma_{\mathrm{Hom}(S,T)}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L149-L151)

```lean
lemma G.onHom_mem_Gamma {h} : g ∈ S.Γ → h ∈ T.Γ → onHom (g, h) ∈ (S.hom T).Γ := by
  rw [← inv_mem_iff]
  simp_all [↓mem_Γ_iff_range, Space.hom, mul_assoc, mul_mem]
```
