---
type: definition
title: "Auxiliary finite places with Frobenius elements in an open normal subgroup"
status: draft
depends_on: []
uses_definitions: [grh_closure_place, grh_fin_place, grh_inertia_group, grh_is_frob_2, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitPlaces"
  module: "Lib.ClassField.GreenbergWiles.SelmerBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerBasic.lean"
  lines: "94-109"
  statement_hash: "4505ef6a2016"
  proof_hash: "99a99237b7c9"
---

## Statement

Fix an algebraic closure $`\Omega`$ of $`\mathbb Q`$ and a number field $`K`$ with a chosen embedding into $`\Omega`$. Let $`G`$ be a compact, totally disconnected topological group acting on $`\Omega`$ by field automorphisms as the Galois group of $`\Omega/K`$, with open stabilizer for every element of $`\Omega`$. Fix $`m,N\in\mathbb N`$ with $`m\ne 0`$, a subset $`I\subseteq G`$, an open normal subgroup $`U\le G`$, and an arbitrary index set $`\iota`$.

Write $`\Sigma_f(E)`$ for the set of finite places of a number field $`E`$, that is, the nonzero prime ideals of the ring of integers $`\mathcal O_E`$. For a finite place $`w`$, write $`q_w=|\mathcal O_E/w|`$. An element $`A\in\mathrm{Spv}(\Omega)`$ is a valuation subring of $`\Omega`$, with the trivial valuation ring $`\Omega`$ included. Write $`\lvert\cdot\rvert_A`$ for its multiplicatively written valuation. For $`w\in\Sigma_f(K)`$, we say that $`A`$ lies over $`w`$ if for every $`a\in\mathcal O_K`$, one has $`\lvert a\rvert_A<1`$ if and only if $`a\in w`$, using the chosen embedding to evaluate $`\lvert a\rvert_A`$. An element $`\sigma\in G`$ is a $`q`$-Frobenius at $`A`$ if it stabilizes $`A`$ and $`\lvert\sigma x-x^q\rvert_A<1`$ for every $`x\in A`$. The inertia group $`I_A`$ consists of the elements of $`G`$ that stabilize $`A`$ and satisfy $`\lvert\sigma x-x\rvert_A<1`$ for every $`x\in A`$.

We write $`\mathrm{Split}_\iota(m,N,I,U)`$ for the set of splitting data with these parameters. A splitting datum $`\mathcal S\in\mathrm{Split}_\iota(m,N,I,U)`$ consists of a map $`v_{\mathcal S}\colon\iota\to\Sigma_f(K)`$, written $`i\mapsto v_i`$, a map assigning a valuation subring $`A_i\in\mathrm{Spv}(\Omega)`$ to each $`i\in\iota`$, and a map $`\varphi\colon\iota\to G`$, written $`i\mapsto\varphi_i`$. It is required that the following hold.

- For every $`g\in U`$, the value of the mod-$`m`$ cyclotomic character $`\bar\chi_m:G\to(\mathbb Z/m\mathbb Z)^\times`$ at $`g`$ is $`1`$, so $`g`$ fixes every $`m`$-th root of unity in $`\Omega`$.
- One has $`m\mid N`$.
- The map $`i\mapsto v_i`$ is injective.
- For every $`i\in\iota`$, the image of $`N`$ in $`\mathcal O_K`$ lies outside the ideal $`v_i`$.
- For every $`i\in\iota`$, the valuation subring $`A_i`$ lies over $`v_i`$.
- For every $`i\in\iota`$, the element $`\varphi_i`$ is a $`q_{v_i}`$-Frobenius at $`A_i`$, and $`\varphi_i\in U`$.
- For every $`g\in G`$,

  $`\displaystyle g\in I\quad\Longleftrightarrow\quad \exists w\in\Sigma_f(K),\quad N\notin w\ \land\ w\notin \{v_i:i\in\iota\}\ \land\ \bigl(\exists A\text{ a valuation subring of }\Omega,\ A\text{ lies over }w\ \land\ g\in I_A\bigr).`$

- For every $`w\in\Sigma_f(K)`$ and every valuation subring $`A`$ of $`\Omega`$, if $`N\notin w`$ and $`A`$ lies over $`w`$, then $`I_A\le U`$.
- For every intermediate field $`F`$ of $`\Omega/K`$ that is a number field, if $`F\subseteq\Omega^U`$, where $`\Omega^U`$ is the field of elements fixed by $`U`$, then

  $`\displaystyle F^\times \;\vee\; (\mathbb A_{F,f}^{\mathrm{int},S_F})^\times =\mathbb A_{F,f}^{\times},\qquad S_F=\{w\in\Sigma_f(F):N\in w\}.`$

  Here $`\mathbb A_{F,f}^{\times}`$ is the group of finite ideles of $`F`$, $`F^\times`$ stands for its image under the diagonal map, which gives the principal finite ideles, and $`(\mathbb A_{F,f}^{\mathrm{int},S_F})^\times`$ is the subgroup of finite ideles whose component at every $`w\notin S_F`$ belongs to $`\mathcal O_{F_w}^{\times}`$, where $`F_w`$ is the completion at $`w`$. The symbol $`\vee`$ denotes the join of subgroups, and in each ideal membership condition $`N`$ denotes its image in the relevant ring of integers.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerBasic.lean#L94-L109)

```lean
/-- Auxiliary primes: distinct v_i ∤ N with places and Frobenii in U; m ∣ N; U fixes μ_m and
contains all inertia off N; I is the inertia off N and the v_i; primes above N generate the
class groups of number fields in Ω^U over K. -/
structure SplitPlaces (ι : Type) where
  cyc_eq_one : ∀ g ∈ U, cycCharMod Ω m g = 1
  dvd_level : m ∣ N
  v : ι → FinPlace K
  v_injective : v.Injective
  level_notMem i : ↑N ∉ (v i).1
  valRing : ι → ClosurePlace
  isPlaceOver i : IsPlaceOver (valRing i) (v i)
  φ : ι → G
  isFrob i : IsFrob (valRing i) (v i).q (φ i) ∧ φ i ∈ U
  mem_inertia_iff g : g ∈ I ↔ ∃ w, ↑N ∉ w.1 ∧ w ∉ range v ∧ ∃ B : ClosurePlace, IsPlaceOver B w ∧
    g ∈ inertiaGroup G B
  inertiaGroup_le {v : FinPlace K} {B : ClosurePlace} : ↑N ∉ v.1 → IsPlaceOver B v →
    inertiaGroup G B ≤ U
  principal_sup_idelesUnitOff (F : IntermediateField K Ω) [NumberField F] : F ≤ fixedFieldOf U.1.1 →
    principalIdele (K := F).range ⊔ idelesUnitOff {w | ↑N ∈ w.1} = ⊤
```
