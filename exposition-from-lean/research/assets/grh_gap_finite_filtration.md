---
type: lemma
title: "Finite-dimensionality of the filtration of a K-highest vector"
status: draft
source:
  kind: note
depends_on: [grh_e_mem_filtration, grh_gap_casimir_k_eq_smul, grh_casimir_k_eq_smul_of_mem_filtration, grh_inner_casimir]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_is_unitary_casimir_ge, grh_filtration, grh_word_weight_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.IsKHighest.finite_filtration"
  module: "Lib.DiscreteSeries.Rigidity.HighestVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/HighestVectors.lean"
  lines: "58-70"
---

## Statement

Let $`n`$ be a finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`g\in\mathbb R`$, and let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that [has gap](../definitions/grh_hc_param_has_gap.md) $`g`$. Let $`H`$ be a complex inner product space with a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\rho`$ that is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) by $`\mathrm{cas}(l)`$ for $`\varepsilon`$. Let $`x\in H`$ be a [K-highest weight vector](../definitions/grh_hc_param_is_k_highest.md) of integral weight $`\nu\colon n\to\mathbb Z`$ for $`l`$ with respect to $`\rho`$. Then every step $`M_s`$ ($`s\in\mathbb N`$) of the [filtration](../definitions/grh_filtration.md) associated with $`(\rho,\varepsilon,x)`$ is a finite-dimensional complex vector space.

## Proof

Write $`E_{ab}`$ for the matrix-unit actions. Recall that $`x`$ is $`K`$-highest of weight $`\nu`$ for $`l`$ when $`E_{aa}x=\nu_ax`$ for all $`a`$ and $`E_{ab}x=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$. Call a pair $`(a,b)`$ with $`\varepsilon_a=\varepsilon_b`$ *lowering* if $`l_a< l_b`$ and *raising* if $`l_b< l_a`$; since $`l`$ is injective, every pair of equal signs is diagonal, lowering or raising. A *lowering word* is a word $`w`$ all of whose letters are lowering pairs, and $`\rho(w)`$ denotes the product of the corresponding $`E_{ab}`$, as in the definition of the [word weight](../definitions/grh_word_weight_2.md). Since $`[e_{cc},e_{ab}]=(\delta_{ca}-\delta_{cb})e_{ab}`$, induction on the length gives $`E_{cc}\rho(w)x=(\nu+\mathrm{wt}(w))_c\,\rho(w)x`$ for every word $`w`$.

**Claim.** $`M_0`$ is the span $`T`$ of the vectors $`\rho(w)x`$ with $`w`$ a lowering word.

*Proof of the claim.* Clearly $`T\subseteq M_0`$, by the [invariance of the filtration under same-sign matrix units](grh_e_mem_filtration.md) and $`x\in M_0`$. For the converse it suffices to show that $`T`$ is invariant under every $`E_{cd}`$ with $`\varepsilon_c=\varepsilon_d`$, since $`x\in T`$. We show $`E_{cd}\rho(w)x\in T`$ by induction on the length of $`w`$, for all such $`(c,d)`$ at once. If $`(c,d)`$ is lowering this is clear, and if $`c=d`$ it follows from the weight formula. Let $`(c,d)`$ be raising. For the empty word $`E_{cd}x=0`$. If $`w=(a,b)w'`$, then

```math
E_{cd}E_{ab}\rho(w')x=E_{ab}\bigl(E_{cd}\rho(w')x\bigr)+\bigl(\delta_{da}E_{cb}-\delta_{bc}E_{ad}\bigr)\rho(w')x .
```

The first term lies in $`T`$ by induction, because $`T`$ is invariant under the lowering operator $`E_{ab}`$. If $`\varepsilon_c\ne\varepsilon_a`$, then $`\varepsilon_d=\varepsilon_c`$ and $`\varepsilon_b=\varepsilon_a`$ give $`d\ne a`$ and $`b\ne c`$, so both Kronecker deltas vanish. If $`\varepsilon_c=\varepsilon_a`$, all four indices have the same sign. The induction hypothesis on the shorter word $`w'`$ then puts both $`E_{cb}\rho(w')x`$ and $`E_{ad}\rho(w')x`$ in $`T`$, so their indicated linear combination lies in $`T`$. This proves the claim.

**Bounding the length.** Let $`w`$ be a lowering word of length $`r`$, put $`y=\rho(w)x`$ and $`\mu=\nu+\mathrm{wt}(w)`$. Each lowering letter $`(a,b)`$ changes $`\langle l,\cdot\rangle`$ by $`l_a-l_b\le-1`$, so

```math
r\le\langle l,\nu-\mu\rangle .
```

On the other hand $`y\in M_0`$, the [compact Casimir acts](grh_gap_casimir_k_eq_smul.md) on $`x`$ by $`C=\mathrm{cas}_{\mathfrak k,l}(\nu)`$, and so it [acts](grh_casimir_k_eq_smul_of_mem_filtration.md) by $`C`$ on all of $`M_0`$. By [the quadratic form of the Casimir operator of a relation](grh_inner_casimir.md) for the relation of equal signs, where all sign products are $`+1`$,

```math
C\|y\|^2=\langle y,\rho(\mathrm{Cas}_{\mathfrak k})y\rangle=\sum_{\varepsilon_a=\varepsilon_b}\|E_{ba}y\|^2\ge\sum_{a}\|E_{aa}y\|^2=\|\mu\|^2\|y\|^2 .
```

If $`y\ne0`$ this gives $`\|\mu\|^2\le C`$, and with $`-\langle l,\mu\rangle\le\frac12(\|l\|^2+\|\mu\|^2)`$ we get

```math
r\le\langle l,\nu\rangle+\tfrac12\bigl(\|l\|^2+C\bigr)=:R .
```

Thus $`M_0=T`$ is spanned by the vectors $`\rho(w)x`$ with $`w`$ a lowering word of length at most $`R`$, of which there are finitely many since $`n`$ is finite. Hence $`M_0`$ is finite-dimensional.

**Induction.** If $`M_s`$ is finite-dimensional, so is $`M_{s+1}=M_s+\sum_{a,b}E_{ab}(M_s)`$, a finite sum of images of $`M_s`$. Hence every $`M_s`$ is finite-dimensional.

## Formalization

```lean
lemma HCParam.IsKHighest.finite_filtration (h : IsUnitaryCasimirGe l ρ) s :
  Module.Finite ℂ (ρ.filtration ε x s) :=
```
