---
type: definition
title: "Universal pairing side from crystalline cocycles"
status: draft
depends_on: [grh_in_class, grh_pairing_side, grh_letter_jumps, grh_crys_cocycles, grh_jump, grh_letter_teich]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.universalSide"
  module: "New.Lift.ExponentTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentTheorems.lean"
  lines: "50-52"
  statement_hash: "692f393d359f"
  proof_hash: "fd50b5773408"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`O`$ be a characteristic-zero discrete valuation ring with a $`\mathbb Z_p`$-algebra structure, finite and free over $`\mathbb Z_p`$ and with finite quotients by nonzero ideals. Let $`L`$ be a finite free $`O`$-module with its compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear representation $`\rho`$ of $`\Gamma`$. Write $`E=\mathrm{Hom}_{\mathbb Z_p\text{-alg}}(O,\mathbb C_p)`$, and let $`U`$ assign a finite subset of $`\mathbb Z`$ to each $`g\in E`$.

Fix a Kummer chart $`k`$ for $`\Gamma`$, with subgroup $`\Gamma'`$, residue degree $`f`$ and finite set of letters $`I=\mathbb F_{p^f}^\times`$, where $`\mathbb F_{p^f}`$ is the field with $`p^f`$ elements in the tilt, and choose $`\zeta\in O`$ satisfying $`\zeta^{|I|}=1`$. Write $`P`$ for the principal filter of the underlying subset $`\Gamma'\subseteq\Gamma`$, equivalently the pushforward of the top filter on $`\Gamma'`$ along the inclusion. Let $`F`$ be a filter on $`\Gamma`$ with $`P\le F`$ in the order on filters, so every member of $`F`$ contains $`\Gamma'`$. Assume that $`L`$ [lies in the class](grh_in_class.md) $`(F,\bot,U)`$. This means that the periods in $`B\otimes_{\mathbb Z_p}L`$ fixed by $`F\vee \mathcal N_\Gamma`$-almost every element of $`\Gamma`$ span the tensor product over $`B`$, where $`B=B_{\mathrm{cris}}`$ in the project is Colmez’s $`B_{\max}`$ and $`\mathcal N_\Gamma=j^*\mathcal N(1)`$ is the pullback of the neighborhood filter of $`1\in G_p`$. It also means that for every $`g\in E`$ and $`u\in\mathbb Z`$, if the [jump multiplicity](grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,g)`$ is nonzero then $`u\in U(g)`$. Here the jump multiplicity is the dimension over $`\overline{\mathbb Q}_p`$ of the corresponding Hodge–Tate map space, with value zero in infinite dimension. The polynomial predicate $`\bot`$ is everywhere false, so its condition is vacuous.

We write $`S^{\mathrm{univ}}_L`$ for the universal [pairing side](grh_pairing_side.md). It has coefficient data $`(O,\zeta)`$ and the following data.

- Its underlying jump lattice is $`L`$ with representation $`\rho`$. Its embedding jump sets are $`J(g)=U(g)`$, and its letter jump sets are the [jump sets of the letters](grh_letter_jumps.md)

  $`\displaystyle U_i=\{0\}\cup\bigcup_{\substack{g\in E\\g(\zeta)=\theta([i])}}U(g)\qquad(i\in I).`$

  Here $`[i]`$ is the [Teichmüller lift](grh_letter_teich.md) in the chart ring, viewed in $`A_{\inf}`$, and the value of Fontaine’s $`\theta`$ is viewed in $`\mathbb C_p`$. The jump lattice lies in the class $`(P,\bot,U)`$. Indeed, $`\mathcal N_\Gamma\vee P\le \mathcal N_\Gamma\vee F`$, so every period fixed eventually for the latter filter is fixed eventually for the former. The embedding jump condition is inherited. The jump lattice also satisfies $`J(g)\subseteq U_i`$ for every $`g\in E`$ and $`i\in I`$ with $`g(\zeta)=\theta([i])`$, since $`U(g)`$ is one of the sets in the union.
- The auxiliary lattice $`C`$ is the $`O`$-module $`Z^1_f(L)`$ of [crystalline cocycles](grh_crys_cocycles.md) with trivial $`\Gamma`$-action. Its underlying submodule of the pointwise module of maps $`\Gamma\to L`$ is

  $`\displaystyle Z^1_f(L)=\{c\colon\Gamma\to L\mid \exists y\in B\otimes_{\mathbb Z_p}L\;\forall\gamma\in\Gamma,\quad 1\otimes c(\gamma)=\gamma\cdot y-y\}.`$

  The tensor action here sends $`b\otimes x`$ to $`j(\gamma)(b)\otimes\rho(\gamma)x`$. By [potential crystallinity of a lattice in the prescribed class](../assets/grh_in_class_is_pot_crys.md), $`L`$ is potentially crystalline. Since $`L`$ is finite free over $`\mathbb Z_p`$, finite generation of crystalline cocycles gives finite generation of $`Z^1_f(L)`$ over $`O`$. This module is torsion-free as a submodule of the pointwise module of maps into the free $`O`$-module $`L`$, hence free over the discrete valuation ring $`O`$.
- The $`O`$-linear map $`\alpha\colon C\to Z^1_f(L)`$ is the identity on the underlying module. The required property $`0\in U_i`$ holds for every $`i\in I`$, including when the union has no indexing maps.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentTheorems.lean#L50-L52)

```lean
/-- For L satisfying `Lift.InClass` F ⊥ U, with F containing only supersets of Γ': the side with
lattice L, jump sets `Lift.KummerChart.letterJumps` ζ U, C = Z_f(L) with trivial action, α the
identity. -/
noncomputable abbrev KummerChart.universalSide (h : InClass F ⊥ U L) : PairingSide ⟨O,
  ζ⟩ := have := crysCocycles.fg h.isPotCrys; ⟨⟨L, k.letterJumps ζ U, U, h.imp_left (.mono · (by
    gcongr)), by grind [letterJumps]⟩, ⟨crysCocycles L.ρ, 1⟩, .id, by simp [letterJumps]⟩
```
