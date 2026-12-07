---
type: lemma
title: "The real vacuum projection fixes the adelic vacuum"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_vac_elem_smul_vac_elem, grh_proj_on_vac_elem, grh_data_inner_vac_elem_vac_elem]
uses_definitions: [grh_proj_real, grh_vac_elem, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projReal_vacElem"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "139-140"
  statement_hash: "1dacbf3e13a6"
  proof_hash: "7cb1bd3f1cef"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$, both indexed by $`n`$, such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and $`x^*`$ is the conjugate transpose. Write $`\varphi^\circ_V\in\mathcal S(V)`$ for the adelic [vacuum](../definitions/grh_vac_elem.md) and $`P^\infty_V\colon\mathcal S(V)\to\mathcal S(V)`$ for the [real vacuum projection](../definitions/grh_proj_real.md), obtained by integrating the archimedean Heisenberg action against the Fock vacuum Gaussian. Then
```math
P^\infty_V(\varphi^\circ_V)=\varphi^\circ_V.
```

## Proof

By the [factorization of the adelic vacuum projection](./grh_data_inner_vac_elem_smul_vac_elem.md), $`P^\infty_V P_V^{\Sigma_f}f=\langle\varphi^\circ_V,f\rangle_V\,\varphi^\circ_V`$, where $`P_V^{\Sigma_f}`$ is the averaging operator over all finite places. Take $`f=\varphi^\circ_V`$. Since $`(E,\mathcal W_E,n,s,V)`$ satisfies the ambient hypotheses and $`\Sigma_f`$ is a set of finite places of $`E`$, [the projection](grh_proj_on_vac_elem.md) $`P^S`$ fixes the vacuum vector applies with $`S=\Sigma_f`$ to give $`P_V^{\Sigma_f}\varphi^\circ_V=\varphi^\circ_V`$. Under the same ambient data $`(E,\mathcal W_E,n,s,V)`$, [normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md) gives $`\langle\varphi^\circ_V,\varphi^\circ_V\rangle_V=1`$. Substituting both identities into the factorization yields $`P^\infty_V(\varphi^\circ_V)=P^\infty_V(P_V^{\Sigma_f}\varphi^\circ_V)=\langle\varphi^\circ_V,\varphi^\circ_V\rangle_V\,\varphi^\circ_V=\varphi^\circ_V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L139-L140)

```lean
@[simp] lemma projReal_vacElem : V.projReal V.vacElem = V.vacElem := by simpa using
  (V.dataInner_vacElem_smul_vacElem V.vacElem).symm
```
