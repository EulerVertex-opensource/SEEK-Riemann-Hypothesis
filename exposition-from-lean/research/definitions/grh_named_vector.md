---
type: definition
title: "The vector obtained by applying a finite adelic naming operator to the vacuum"
status: draft
depends_on: [grh_reads_at_2, grh_space_hom, grh_vec_to_mat, grh_vac_elem, grh_weil_data, grh_semilocal_field, grh_name, grh_heisenberg_comb, grh_schrodinger_comb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "namedVector"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "81-81"
  statement_hash: "d8ea4b9b9a04"
  proof_hash: "a8abfc3d11b7"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ and $`n'`$ be finite index sets, with sign functions $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$. Let $`F`$ be a [semilocal field](grh_semilocal_field.md) with distinguished subring $`O_F`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Fix a set $`A`$ of finite places and a ring homomorphism $`\pi:\mathbb A_{E,f}\to F`$.

Let $`S`$ and $`T`$ be pointed Hermitian spaces of signs $`s`$ and $`s'`$, respectively. Each consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*J_{\mathbb A}x`$ is the diagonal matrix of its signs at every infinite place and the identity at every finite place. Here $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$ and $`*`$ denotes conjugate transpose. Put $`V=\mathrm{Hom}(S,T)`$, the [Hermitian Hom space](grh_space_hom.md). It is indexed by $`n'\times n`$, with sign $`s'(i)s(j)`$ at $`(i,j)`$, Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, and adelic frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$.

Let $`\Psi:\mathrm{Mat}_{n'\times n}(F)\to\mathbb C`$ be any function, and assume that $`\pi`$ [reads the components](grh_reads_at_2.md) at $`A`$. This means that $`A\cap\overline A=\varnothing`$, that $`\pi(a)\in O_F`$ if and only if $`e_Aa\in\widehat{\mathcal O}_E`$ for every $`a\in\mathbb A_{E,f}`$, and that $`\pi`$ is continuous and admits a continuous additive section $`\sigma:F\to\mathbb A_{E,f}`$ satisfying $`\pi(\sigma(b))=b`$ for all $`b\in F`$ and $`\sigma(\pi(a))=e_Aa`$ for all $`a\in\mathbb A_{E,f}`$. The idempotent $`e_A`$ has component $`1`$ at places in $`A`$ and $`0`$ elsewhere.

For $`y:n'\times n\to\mathbb A_{E,f}`$, form the matrix whose $`(i,j)`$ entry is $`\pi(y(i,j))`$ and define $`g(y)=\Psi((\pi(y(i,j)))_{i\in n',\,j\in n})`$. We write $`\varphi_\Psi`$ for the named vector

```math
\varphi_\Psi
=\bigl(\mathcal N_A(g)\bigr)(\varphi^\circ_V)
\;\in\;\mathcal S(V).
```

Here $`\mathcal S(V)`$ is the adelic Heisenberg model for the signs of $`V`$, and $`\varphi^\circ_V`$ is its [vacuum element](grh_vac_elem.md), the Gaussian times twisted lattice indicator, viewed as a vector in that model. The hypothesis that $`\pi`$ reads the components at $`A`$ does not enter the formula. The [naming map](grh_name.md) $`\mathcal N_A`$ for $`V`$ sends $`g`$ to the continuous complex-linear endomorphism $`C^{\mathrm{H}}_{V,A}(R_A g)`$ given by the [Heisenberg combination map](grh_heisenberg_comb.md), where $`R_A`$ is the fixed chosen linear generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_A`$. The map $`C^{\mathrm{Sch}}_A`$ sends finitely supported coefficient families on finite adelic vectors to the corresponding finite linear combinations of Schrödinger translates of the indicator of vectors integral at $`A`$. The identity $`C^{\mathrm{Sch}}_A R_A C^{\mathrm{Sch}}_A=C^{\mathrm{Sch}}_A`$ makes $`R_A g`$ a coefficient family representing $`g`$ whenever $`g`$ lies in the image of $`C^{\mathrm{Sch}}_A`$. The same chosen-map formula defines the vector for every $`\Psi`$, including when $`g`$ lies outside that image.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L81-L81)

```lean
/-- The vector of 𝒮(Hom(S,T)) named, in the model at the places A, by the function x ↦ Ψ(πx) of
finite adelic matrices, applied to the vacuum. -/
abbrev namedVector (_ : ReadsAt A π) := (S.hom T).name A (Ψ <| vecToMat · |>.map π) (vacElem _)
```
