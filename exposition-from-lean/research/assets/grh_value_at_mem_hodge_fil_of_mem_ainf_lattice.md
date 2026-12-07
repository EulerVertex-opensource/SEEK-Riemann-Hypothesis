---
type: lemma
title: "Hodge filtration bound for inverse Frobenius evaluation on a letter component"
status: draft
source:
  kind: note
depends_on: [grh_mem_letter_part_iff_letter_proj, grh_phi_pow_smul_mem_letter_part_iff, grh_smul_mem_ainf_lattice]
uses_definitions: [grh_forms_of_type, grh_step_back, grh_ainf_lattice, grh_letter_part, grh_jump_lattice_value_at, grh_hodge_fil, grh_letter_proj, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.valueAt_mem_hodgeFil_of_mem_ainfLattice"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "130-134"
  statement_hash: "4daea0a90f80"
  proof_hash: "646a3d7a526a"
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`\iota\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for this data. Let $`O`$ be a [coefficient datum](../definitions/grh_kummer_chart_coeffs.md) for $`k`$, with underlying coefficient ring also denoted by $`O`$ and distinguished root $`\zeta`$. Let $`L`$ be a [jump lattice](../definitions/grh_jump_lattice.md) over $`O`$, with underlying finite free $`O`$-module $`T`$ and representation $`\rho`$. Put $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, with $`A_{\inf}=W(\mathcal O^\flat)`$ acting through the left factor, and let $`A_{\inf}\otimes_{\mathbb Z_p}T=\mathrm{span}_{A_{\inf}}\{1\otimes v\mid v\in T\}`$ be the $`A_{\inf}`$-lattice of $`L`$ [↗](../definitions/grh_ainf_lattice.md). Write $`\Gamma'`$ for the subgroup of the chart and $`t`$ for Fontaine's period, so that $`\mathrm{Fil}^n B_{\mathrm{dR}}=t^nB_{\mathrm{dR}}^+`$ for every $`n\in\mathbb Z`$.

The letters of $`k`$ are the units of the subfield $`\mathbb F_{p^f}\subseteq\mathcal O^\flat`$, where $`f`$ is the degree parameter of $`k`$. For a letter $`b`$, let $`D_b`$ be multiplication by $`\zeta`$ on the $`T`$ factor followed by scalar multiplication by $`[b]^{-1}`$, where $`[b]`$ is the Teichmüller lift of $`b`$. Write $`M^{\zeta=[b]}=\ker(D_b-\mathrm{id}_M)`$ for the [letter eigensubmodule](../definitions/grh_letter_part.md) and $`\mathrm{pr}_b=q^{-1}\sum_{r=0}^{q-1}D_b^r`$ for the [letter projection](../definitions/grh_letter_proj.md), where $`q=p^f-1`$ and $`q^{-1}`$ is taken in $`\mathbb Z_p`$.

For every $`a\in\mathbb N`$, letter $`i`$, $`u\in\mathbb Z`$, $`A_{\inf}`$-linear map $`\mu\colon M\to B_{\mathrm{dR}}`$, and $`x\in M`$, let $`b=i^{p^{-a}}`$ be the letter [stepped back](../definitions/grh_step_back.md) $`a`$ times, obtained by applying the inverse of $`s\mapsto s^p`$ on the letters $`a`$ times. Assume that $`\mu`$ is of type $`(b,u)`$, that is, $`\mu\in\mathcal F_L(b,u)`$: $`\mu(1\otimes\rho(g)v)=\iota(g)\cdot\mu(1\otimes v)`$ for every $`v\in T`$ and $`g\in\Gamma'`$, and $`\mu(\mathrm{pr}_b(1\otimes v))\in t^{-u}B_{\mathrm{dR}}^+`$ for every $`v\in T`$. If $`x\in A_{\inf}\otimes_{\mathbb Z_p}T`$ and $`x\in M^{\zeta=[i]}`$, then

```math
(\mu\circ\varphi^{-a})(x)=\mu(\varphi^{-a}\cdot x)\in t^{-u}B_{\mathrm{dR}}^+,
```

where $`\varphi`$ is the action of the element $`(1,1_\Gamma)`$ of $`\mathbb Z\times\Gamma`$, acting by Witt Frobenius on the left factor and trivially on $`T`$.

## Proof

Set $`y=(\varphi^a)^{-1}\cdot x`$. The group action law gives $`\varphi^a\cdot y=x`$. Since $`x\in A_{\inf}\otimes_{\mathbb Z_p}T`$, [stability](grh_smul_mem_ainf_lattice.md) of the $`A_{\inf}`$-lattice under Frobenius and Galois action, applied to $`(\varphi^a)^{-1}`$, gives $`y\in A_{\inf}\otimes_{\mathbb Z_p}T`$. Since $`\varphi^a\cdot y=x\in M^{\zeta=[i]}`$, the forward implication of [Frobenius transport of the letter components](grh_phi_pow_smul_mem_letter_part_iff.md) gives $`y\in M^{\zeta=[b]}`$. Since [the letter part is the fixed submodule of the letter projection](grh_mem_letter_part_iff_letter_proj.md), this yields $`\mathrm{pr}_b(y)=y`$.

The map $`\mathrm{pr}_b`$ is $`W(C^\flat)`$-linear, hence $`A_{\inf}`$-linear by restriction of scalars. Thus $`\mu\circ\mathrm{pr}_b`$ is $`A_{\inf}`$-linear. The filtration step $`t^{-u}B_{\mathrm{dR}}^+`$ is a $`B_{\mathrm{dR}}^+`$-submodule of $`B_{\mathrm{dR}}`$. It is also an $`A_{\inf}`$-submodule because the structure map to $`B_{\mathrm{dR}}`$ factors through $`B_{\mathrm{dR}}^+`$. Consequently its preimage under $`\mu\circ\mathrm{pr}_b`$ is an $`A_{\inf}`$-submodule of $`M`$. The filtration condition in the definition of [forms of type](../definitions/grh_forms_of_type.md) $`(b,u)`$ puts every generator $`1\otimes v`$ in this preimage. Since a submodule containing a generating set contains its span, the preimage contains $`A_{\inf}\otimes_{\mathbb Z_p}T`$, so $`\mu(\mathrm{pr}_b(y))\in t^{-u}B_{\mathrm{dR}}^+`$.

Finally, $`\mathrm{pr}_b(y)=y`$, and the [inverse Frobenius twist](../definitions/grh_jump_lattice_value_at.md) $`\mu\circ\varphi^{-a}`$ is the composition of $`\mu`$ with the action of $`(\varphi^a)^{-1}`$. The membership just proved therefore gives $`(\mu\circ\varphi^{-a})(x)\in t^{-u}B_{\mathrm{dR}}^+`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L130-L134)

```lean
lemma valueAt_mem_hodgeFil_of_mem_ainfLattice (e : μ ∈ formsOfType (i.stepBack a) u) (hx :
  x ∈ ainfLattice) (hi : x ∈ letterPart i) :
  valueAt a μ x ∈ hodgeFil (-u) := congr(μ $(mem_letterPart_iff_letterProj.1
  (phi_pow_smul_mem_letterPart_iff.1 (by simpa)))).subst (mem_span.1 (smul_mem_ainfLattice _ hx)
  (((hodgeFil ..).restrictScalars _).comap (μ ∘ₗ L.letterProj _)) (fun _ ⟨k, h⟩ ↦ h ▸ e.2 k))
```
