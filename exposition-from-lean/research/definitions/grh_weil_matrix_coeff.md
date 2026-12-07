---
type: definition
title: "Matrix coefficient of the twisted Weil representation on the first unitary factor"
status: draft
depends_on: [grh_pair_weil, grh_weil_data, grh_std_form_2, grh_is_vacuum_model, grh_adelic_heis, grh_hom_signs, grh_space_omega, grh_data_inner, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weilMatrixCoeff"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "77-77"
  statement_hash: "a356c66eb589"
  proof_hash: "6a89098a8af7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`n`$ and $`m`$ be finite index sets with sign vectors $`s:n\to\{\pm1\}`$ and $`t:m\to\{\pm1\}`$. Take $`S`$ and $`T`$ to be pointed Hermitian spaces over $`E`$ of signs $`s`$ and $`t`$, respectively. For either space $`R`$, with index set $`I`$ and signs $`r`$, the data are a matrix $`J_R`$ over $`E`$ and an adelic frame $`x_R\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`x_R^*J_{R,\mathbb A}x_R=J_{r,\mathbb A}`$, the [standard adelic sign form](grh_std_form_2.md). Here $`J_{R,\mathbb A}`$ is the entrywise adelic image of $`J_R`$, and the standard form is $`\mathrm{diag}(r)`$ at every infinite place and the identity at the finite places.

Choose a continuous circle-valued character $`b`$ of the norm-one adelic group $`U(1)(\mathbb A_E)`$ that is trivial on elements coming from $`E`$. Put $`V=\mathrm{Hom}(S,T)`$, the pointed Hermitian space on $`m\times n`$ with signs $`(i,j)\mapsto t(i)s(j)`$, Gram matrix $`J_T\otimes J_S^{-\mathsf T}`$, and adelic frame $`x_T\otimes x_S^{-\mathsf T}`$. Let $`f`$ and $`f'`$ belong to $`\mathcal S(V)`$, the Banach space of integrable functions in the reproducing [vacuum model](grh_is_vacuum_model.md) of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,t\otimes s}`$ for the [product signs](grh_hom_signs.md) $`t\otimes s`$ on $`\mathbb A_E^{m\times n}`$, with its $`L^1`$ norm. The optional argument $`f'`$ defaults to $`f`$.

For $`g\in G(E,s)`$, we write $`c^b_{f,f'}(g)`$ for the complex-valued matrix coefficient defined by

```math
c^b_{f,f'}(g)
=\big\langle f',\omega_{1,b}(g,1)f\big\rangle_V
=\int_{\mathbb A_E^{m\times n}}\overline{f'(X)}\,\big[\omega_{1,b}(g,1)f\big](X)\,d\mu_{\mathbb A}(X).
```

Here $`\omega_{1,b}`$ is the [determinant-twisted Weil representation](grh_pair_weil.md) of $`S,T`$ with characters $`1`$ and $`b`$. The group $`G(E,s)`$ has one copy of $`U(\mathrm{diag}(s))`$ over $`\mathbb C`$ for each infinite place and the unitary group of the identity form over the finite adeles. The second component of $`(g,1)`$ is the identity in $`G(E,t)`$. The character $`1`$ is trivial, so the operator in the integral is $`b(\det g)^{-1}\,\omega_V(X\mapsto Xg^{-1})`$, where $`\omega_V`$ is the [adelic Weil representation in the vacuum model](grh_space_omega.md) and the argument denotes the induced unitary transformation in the standard adelic matrix coordinates. The pairing is the [inner product](grh_data_inner.md) on $`\mathcal S(V)`$, conjugate-linear in the first slot and linear in the second, with $`\mu_{\mathbb A}`$ the [vacuum Haar measure](grh_vacuum_measure.md) of the reproducing model.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L77-L77)

```lean
/-- The matrix coefficient g ↦ ⟨f′, ω(g, 1)f⟩ on the adelic unitary group of S, for ω = `pairWeil`
with characters 1 and b; by default f′ = f. -/
abbrev weilMatrixCoeff f (f' := f) g := dataInner _ f' (pairWeil S T 1 b (g, 1) f)
```
