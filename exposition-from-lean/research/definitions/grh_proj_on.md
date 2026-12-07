---
type: definition
title: "Finite-place averaging operator"
status: draft
depends_on: [grh_lattice_measure, grh_std_lattice_2, grh_fin_heis_op, lib_standard_additive_character_adeles, grh_weil_data, grh_space_2, grh_is_vacuum_model, grh_adelic_heis, grh_fin_vec_2, grh_semichar, grh_trace_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "144-145"
  statement_hash: "d56db8d76584"
  proof_hash: "668c285a63b2"
uses_definitions: [grh_fin_place]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$ a sign function. Fix a [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ for $`E`$, $`n`$ and $`s`$. Its data are a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$, subject to the condition that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$. Write $`\mathcal S(V)`$ for the complex Banach space given by the [vacuum model](grh_is_vacuum_model.md) of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, with its $`L^1`$ norm.

For any subset $`S`$ of the set $`\Sigma_f`$ of finite places of $`E`$, put $`T=S\cup\{w:\bar w\in S\}=S\cup\bar S`$, the conjugation closure of $`S`$. Let $`e_T\in\mathbb A_{E,f}`$ be the idempotent whose component is $`1`$ at places in $`T`$ and $`0`$ elsewhere. Multiplication by $`e_T`$ acts on each coordinate of a finite adelic vector. Let $`L=\widehat{\mathcal O}_E^{\,n}\subseteq\mathbb A_{E,f}^{\,n}`$ be the [standard lattice](grh_std_lattice_2.md) of vectors integral at every finite place. Write $`\mu_L=\mu_f|_L`$, where $`\mu_f`$ is the [additive Haar measure](grh_lattice_measure.md) on $`\mathbb A_{E,f}^{\,n}`$ normalized by $`\mu_f(L)=1`$.

For $`z\in\mathbb A_{E,f}^{\,n}`$, the [finite Heisenberg operator](grh_fin_heis_op.md) $`F_V(z)=\varrho_f(z)`$ is $`\mathrm{sc}(z)\,\varrho_V(\lambda_f(z))`$. The [vector](grh_fin_vec_2.md) $`\lambda_f(z)`$ has zero infinite component and finite component $`\alpha z`$, where $`\alpha`$ is the finite idele from the Weil data. The scalar is the [semicharacter](grh_semichar.md) $`\mathrm{sc}(z)=\psi_f\!\left(\frac{c_0j\alpha\bar\alpha}{2}\sum_{i\in n}\overline{z_i}z_i\right)`$, using the [finite additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) $`\psi_f`$ and the [trace-one element](grh_trace_one.md) $`c_0=\tau_{\mathcal W}`$. The Heisenberg operator $`\varrho_V(u)`$ sends $`c`$ to the function $`a\mapsto\beta(u,a)c(a-u)`$, with $`\beta`$ the bicharacter of $`\mathsf H_{\mathbb A,s}`$.

We write $`P^S_V`$ for the finite-place averaging operator, the continuous complex-linear endomorphism of $`\mathcal S(V)`$ defined as the strong integral

```math
P^S_V=\int_{\mathbb A_{E,f}^{\,n}}F_V(e_T\,\cdot\,)\,d\mu_L .
```

Precisely, the strong integral applies a chosen section $`\sigma`$ of the map $`\pi`$ sending a continuous complex-linear operator to its underlying function (so $`\pi(\sigma(F))=F`$ for every $`F`$ in the image of $`\pi`$), evaluated at

```math
c\longmapsto\int_{\mathbb A_{E,f}^{\,n}} F_V(e_Ty)c\,d\mu_L(y).
```

Each vector-valued integral is a Bochner integral, with value zero for a nonintegrable integrand. If the displayed function underlies a continuous complex-linear operator, $`P^S_V`$ is that unique operator. Otherwise the chosen section supplies an unspecified continuous complex-linear endomorphism.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L144-L145)

```lean
/-- For a set S of finite places, the operator P^S on 𝒮(V): the mean over y in Ô^n of
`Space.finHeisOp` at the part of y above S ∪ S̄. -/
def projOn (S : Set (FinPlace E)) := strongIntegral ((latticeMeasure E n).restrict (stdLattice E n))
  fun y ↦ V.finHeisOp (idem S.conjClosure • y)
```
