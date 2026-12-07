---
type: definition
title: "Determinant-twisted Weil representation on the Hom space"
status: draft
depends_on: [grh_pair_char, grh_space_hom, grh_weil_data, grh_std_form_2, grh_to_unitary, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_space_omega]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "296-297"
  statement_hash: "6f240766e6f4"
  proof_hash: "7f05d9626a33"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with specified [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets and let $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$ be sign functions. For any sign function $`t`$, let $`J_{t,\mathbb A}`$ be the [standard form](grh_std_form_2.md), the adelic matrix that is $`\mathrm{diag}(t)`$ at each infinite place and the identity at the finite adeles. Write $`G(E,t)`$ for the product of the corresponding complex unitary groups at the infinite places and the unitary group of the identity form over the finite adeles. Via the [identification](grh_to_unitary.md) $`G\xrightarrow{\sim}U(J_{t,\mathbb A})`$, its elements are adelic matrices preserving $`J_{t,\mathbb A}`$.

Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$ respectively. Each consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{t,\mathbb A}`$ for its sign function $`t`$, where $`J_{\mathbb A}`$ is obtained by applying the diagonal embedding entrywise. The pointed [Hom space](grh_space_hom.md) $`H=\mathrm{Hom}(S,T)`$ has index set $`n'\times n`$, signs $`t(i,j)=s'(i)s(j)`$, Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, and frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$. Write $`\mathcal S(H)`$ for its complex Banach space in the adelic Heisenberg vacuum model. It consists of integrable functions $`c`$ on the adelic matrix space satisfying
```math
c(X)=\int c(Y)\,\beta(Y,X)e(X-Y)\,d\mu(Y)
```
for every $`X`$, with the $`L^1(\mu)`$ norm. Here $`\beta`$ is the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,t}`$, $`e=\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](grh_vacuum_fn.md), and $`\mu=\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md) for this model. Let $`\omega_H`$ be the [adelic Weil representation](grh_space_omega.md) of $`G(E,t)`$ on $`\mathcal S(H)`$.

Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group $`\{z\in\mathbb A_E:z\overline z=1\}`$, each trivial on elements in the diagonal image of $`E`$. We write $`\omega_{a,b}`$ for the monoid homomorphism
```math
\omega_{a,b}:G(E,s)\times G(E,s')\longrightarrow\mathrm{End}^{\mathrm{cont}}_{\mathbb C}(\mathcal S(H))
```
defined by
```math
\omega_{a,b}(g,h)
=\bigl(a(\det h)\,b(\det g)^{-1}\bigr)\,\omega_H\!\left(\rho_{\mathrm{Hom}}(g,h)\right).
```
Here $`S`$ and $`T`$ are fixed. The determinants are taken in the adelic matrix realization and lie in the norm-one adelic group. The circle values in the scalar factor, which form the [determinant character](grh_pair_char.md) $`\chi_{a,b}(g,h)`$, are viewed as complex numbers. The element $`\rho_{\mathrm{Hom}}(g,h)\in G(E,t)`$ is represented by $`h\otimes(g^{-1})^{\mathsf T}`$, which acts on $`n'\times n`$ adelic matrices by $`X\mapsto hXg^{-1}`$. The target monoid consists of continuous complex-linear endomorphisms under composition. The identity pair maps to the identity operator, and the operator at a product $`pq`$ is the operator at $`p`$ composed with the operator at $`q`$. These laws follow from multiplicativity of the determinant character, of the action on the Hom space $`\rho_{\mathrm{Hom}}`$, and of $`\omega_H`$, together with $`(\lambda A)\circ(\nu B)=(\lambda\nu)(A\circ B)`$ for complex scalars $`\lambda,\nu`$ and complex-linear operators $`A,B`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L296-L297)

```lean
/-- The representation (g,h) ↦ a(det h) b(det g)⁻¹ ω(x ↦ hxg⁻¹) of the product of the two adelic
unitary groups on the data space of Hom(S,T). -/
def pairWeil := MonoidHom.mk ⟨fun p ↦ pairChar a b p • (S.hom T).ω (.onHom p), by simp⟩
    (by simp [← smul_mul_smul])
```
