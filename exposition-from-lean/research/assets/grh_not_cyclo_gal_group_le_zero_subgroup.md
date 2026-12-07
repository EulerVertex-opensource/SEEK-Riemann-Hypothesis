---
type: lemma
title: "Noncontainment of cyclotomic Galois subgroups in the zero subgroup of a cocycle"
status: draft
source:
  kind: note
depends_on: [grh_sah]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "not_cycloGalGroup_le_zeroSubgroup"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "204-206"
  statement_hash: "94de2740e3d9"
  proof_hash: "a25bfabf105c"
---

## Statement

Let $`\Omega`$ be a fixed algebraic closure of $`\mathbb Q`$ and put $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$ with its Krull topology. Let $`O`$ be a commutative ring, $`M`$ an $`O`$-module, $`\chi:G\to O^\times`$ a group homomorphism, and $`s\subseteq G`$. Let $`z:G\to M`$ be a locally constant map that vanishes on $`s`$ and satisfies $`z(uv)=z(u)+\chi(u)\cdot z(v)`$ for all $`u,v\in G`$, where units act through their images in $`O`$. Write $`\ker z=\{u\in G:z(u)=0\}`$ for its open zero subgroup. Let $`\gamma\in G`$ satisfy $`z(\gamma)=0`$ and suppose that $`(\chi(\gamma)-1)\cdot z`$ is nonzero as a function $`G\to M`$, with scalar multiplication taken pointwise. Then for every nonzero natural number $`f`$, the kernel $`\mathrm{Gal}(\Omega/\mathbb Q(\zeta_f))`$ of the cyclotomic character $`G\to(\mathbb Z/f\mathbb Z)^\times`$ is not contained in $`\ker z`$.

## Proof

Suppose $`\mathrm{Gal}(\Omega/\mathbb Q(\zeta_f))\subseteq\ker z`$. For every $`g\in G`$ the element $`(\gamma g)^{-1}(g\gamma)`$ lies in the kernel of the cyclotomic character modulo $`f`$, whose target is abelian, so $`z`$ vanishes on it, and Sah's lemma gives $`(\chi(\gamma)-1)\cdot z(g)=(\chi(g)-1)\cdot z(\gamma)=0`$. Thus $`(\chi(\gamma)-1)\cdot z=0`$, contrary to the hypothesis.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L204-L206)

```lean
lemma not_cycloGalGroup_le_zeroSubgroup γ (hγ : z γ = 0) (h : ((χ γ).1 - 1) • z ≠ 0) f [NeZero f] :
  ¬cycloGalGroup f ≤ zeroSubgroup hz :=
  fun H ↦ h (funext (by simpa [*] using sah hz.2.1 γ · (H (by simp [mul_right_comm]))))
```
