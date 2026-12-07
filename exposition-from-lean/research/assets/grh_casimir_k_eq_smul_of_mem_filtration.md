---
type: lemma
title: "The compact Casimir acts by the same scalar on the zeroth filtration subspace"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filtration]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GlModule.casimirK_eq_smul_of_mem_filtration"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "89-91"
  statement_hash: "cf396cfc4709"
  proof_hash: "bfce1d79272e"
---

## Statement

Let $`n`$ be a finite index set and $`M`$ a complex vector space. Let $`\varepsilon\colon n\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{1,-1\}`$, and let $`\rho\colon\mathrm{Mat}_{n\times n}(\mathbb C)\to\mathrm{End}_{\mathbb C}(M)`$ be a complex-linear map preserving commutators, that is, a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`M`$. For $`a,b\in n`$, write $`E_{ab}`$ for the action under $`\rho`$ of the matrix unit in position $`(a,b)`$. Let $`\rho(\mathrm{Cas}_{\mathfrak k})`$ be the Casimir endomorphism for equal-sign index pairs,

```math
\rho(\mathrm{Cas}_{\mathfrak k})=\sum_{a\in n}\ \,\sum_{\substack{b\in n\\\varepsilon(a)=\varepsilon(b)}}E_{ab}\circ E_{ba}.
```

For $`x\in M`$, let $`M_0`$ be the zeroth term of the [filtration](../definitions/grh_filtration.md) $`(M_s)_{s\in\mathbb N}`$ of $`(\rho,\varepsilon,x)`$, namely the intersection of all complex linear subspaces of $`M`$ that contain $`x`$ and are invariant under every $`E_{ab}`$ with $`\varepsilon(a)=\varepsilon(b)`$. For all $`x,y\in M`$ and $`c\in\mathbb C`$, if $`y\in M_0`$, then $`\rho(\mathrm{Cas}_{\mathfrak k})x=cx`$ implies $`\rho(\mathrm{Cas}_{\mathfrak k})y=cy`$.

## Proof

The operator $`\rho(\mathrm{Cas}_{\mathfrak k})`$ commutes with every $`E_{ab}`$ with $`\varepsilon(a)=\varepsilon(b)`$, by a direct computation with the commutator relations of the matrix units (it is the Casimir element of the block subalgebra). Hence the eigenspace $`\ker(\rho(\mathrm{Cas}_{\mathfrak k})-c)`$ is a subspace invariant under these $`E_{ab}`$; it contains $`x`$, so it contains $`M_0`$ and in particular $`y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L89-L91)

```lean
lemma casimirK_eq_smul_of_mem_filtration (hy : y ∈ ρ.filtration ε x 0) : ρ.casimirK ε x = c • x →
  ρ.casimirK ε y = c • y := (mem_sInf.1 hy (LinearMap.eqLocus _ (c • 1))
  ⟨·, by simp_all [← End.mul_apply _, ← (commute_E_casimirK ..).eq]⟩)
```
