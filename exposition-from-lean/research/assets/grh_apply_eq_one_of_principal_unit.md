---
type: lemma
title: "Triviality of Iwahori eigencharacters on principal units"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_norm_abs_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsIwahoriEigen.apply_eq_one_of_principal_unit"
  module: "Lib.GaloisRep.LocalGlobal.EigencharCompatibility"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/EigencharCompatibility.lean"
  lines: "20-24"
  statement_hash: "f61dc6473589"
  proof_hash: "7f4445bce4ac"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set, put $`N=|n|`$, and write $`I=\{0,\ldots,N-1\}`$ with its usual order. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$, where $`\bar w`$ is its conjugate under the CM involution. Put $`F=E_w`$ and write $`v`$ for its multiplicative valuation, with $`v(0)=0`$ and $`v(1)=1`$. Write $`|\cdot|_F:F^\times\to\mathbb C^\times`$ for the [normalized absolute-value character](../definitions/grh_norm_abs_char.md), given by $`|x|_F=q^{-\mathrm{ord}_w(x)}`$ for residue-field cardinality $`q`$.

Let $`\kappa`$ be a weight of $`E`$, consisting of a function $`\mathbb N\to\mathbb N`$ of column multiplicities and an integer determinant exponent at each infinite place. Let $`(\xi_i:F^\times\to\mathbb C^\times)_{i\in I}`$ be a family of multiplicative characters, and let $`f`$ be an algebraic modular form of weight $`\kappa`$ on the standard definite unitary space with Gram matrix and adelic point both equal to the identity. Let $`\rho`$ be the action of $`\mathrm{GL}_I(F)`$ on these forms by right translation through the split-place embedding, using the chosen numbering of $`n`$. Write $`I_1`$ for the pro-$`p`$ Iwahori subgroup and $`M_{I_1}`$ for its normalized averaging operator. For $`t\in(F^\times)^I`$, define

```math
\chi_\xi(t)=\prod_{i\in I}\xi_i(t_i)|t_i|_F^{N-1-i}.
```

Suppose $`f`$ is nonzero and fixed by $`I_1`$, and that for every $`t\in(F^\times)^I`$ for which $`i\mapsto v(t_i)`$ is nondecreasing,

```math
M_{I_1}\bigl(\rho(\mathrm{diag}(t))f\bigr)=\chi_\xi(t)f.
```

Then for every $`y\in F^\times`$ with $`v(y-1)<1`$,

```math
\bigl(|y|_F,(\xi_i(y))_{i\in I}\bigr)=\bigl(1,(1)_{i\in I}\bigr)
\quad\text{in }\mathbb C^\times\times(\mathbb C^\times)^I.
```

## Proof

Let $`y\in F^\times`$ with $`v(y-1)<1`$. Then $`v(y)=1`$ by the ultrametric inequality, so $`|y|_F=1`$. For each $`i\in I`$, let $`t\in(F^\times)^I`$ have entry $`y`$ at $`i`$ and $`1`$ elsewhere; all its entries have valuation $`1`$, so the hypothesis applies, and $`\mathrm{diag}(t)\in I_1`$ because its diagonal entries are congruent to $`1`$ modulo the maximal ideal. Since $`f`$ is fixed by $`I_1`$, we get $`M_{I_1}(\rho(\mathrm{diag}(t))f)=f`$, hence $`\chi_\xi(t)f=f`$, and as $`f\ne0`$ this gives $`1=\chi_\xi(t)=\xi_i(y)|y|_F^{N-1-i}=\xi_i(y)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/EigencharCompatibility.lean#L20-L24)

```lean
lemma IsIwahoriEigen.apply_eq_one_of_principal_unit {y} (h : v (y.1 - 1) < 1) :
  normAbsChar.prod (.pi ξ) y = 1 := by
  simpa [-Units.ext_iff, normAbsChar, dominantTorus, Monotone, apply_ite, H.2, (smul_left_injective
    ℂ H.1).eq_iff' (one_smul ..), by simpa using v.map_one_add_of_lt h] using fun i a ↦ (H.2.2
    (Pi.mulSingle i y) a).symm.trans (compactMean_apply (diagGL_mem_proIwahori.2 (by aesop)) _)
```
