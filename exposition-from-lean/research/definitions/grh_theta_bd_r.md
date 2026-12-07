---
type: definition
title: "The theta map from the de Rham period ring to the p-adic complex numbers"
status: draft
depends_on: [grh_bd_r_plus_2, grh_theta_equiv, lib_amax_bmax, lib_ainf_cyclotomic_elements, lib_bdr_plus, grh_theta_b_plus]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaBdR"
  module: "Lib.PadicHodge.PeriodRings.BdRPlus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/BdRPlus.lean"
  lines: "90-90"
  statement_hash: "e76a88670d5b"
  proof_hash: "2586a952bc5e"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number. Write $`B^+=A_{\max}[1/p]`$ (the [ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B^+`$), let $`\bar\xi`$ be the image of the chosen [element](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) $`\xi`$ of $`A_{\inf}`$ in $`B^+`$, and set $`I=(\bar\xi)`$. The ring $`B_{\mathrm{dR}}^+`$ is the $`I`$-adic [completion](grh_bd_r_plus_2.md) of $`B^+`$. Write $`\pi_1`$ for the projection from this completion to $`B^+/I`$, the component modulo $`I^1`$. Let $`\bar\theta\colon B^+/I\xrightarrow{\sim}\mathbb C_p`$ be the $`\mathbb Q_p`$-algebra [isomorphism](grh_theta_equiv.md) induced by the surjective map $`\theta_{B^+}`$, [Fontaine’s map](grh_theta_b_plus.md) on $`B^+`$, whose kernel is $`I`$. Thus $`\bar\theta(b+I)=\theta_{B^+}(b)`$ for $`b\in B^+`$.

We write $`\theta_{\mathrm{dR}}\colon B_{\mathrm{dR}}^+\to\mathbb C_p`$ for the $`\mathbb Q_p`$-algebra homomorphism

```math
\theta_{\mathrm{dR}}(x)=\bar\theta\bigl(\pi_1(x)\bigr)\qquad(x\in B_{\mathrm{dR}}^+).
```

The projection $`\pi_1`$ is the ring homomorphism to the first stage of the completion, and it is compatible with the structure maps from $`\mathbb Q_p`$ to $`B_{\mathrm{dR}}^+`$ and to $`B^+/I`$. The composite therefore preserves $`0`$, $`1`$, addition, multiplication, and the structure map from $`\mathbb Q_p`$.


## Relation to the standard definition

Under the identification of the $`\iota(\xi)`$-adic completion of $`B^+`$ with the ring $`B_{\mathrm{dR}}^+`$ of [The ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$ and its map $`\theta`$ to $`\mathbb C_p`$, induced by $`A_{\inf}[1/p]\to B^+`$, the map $`\theta_{\mathrm{dR}}`$ is the map $`\theta\colon B_{\mathrm{dR}}^+\to\mathbb C_p`$ defined there. Both are the projection to the first stage of the completion followed by the isomorphism with $`\mathbb C_p`$ induced by Fontaine's map, and $`\theta_{B^+}`$ extends Fontaine's map on $`A_{\inf}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/BdRPlus.lean#L90-L90)

```lean
/-- The ring homomorphism θ from B_dR^+ to C_p: projection to B^+/ξB^+ followed by the
isomorphism of that quotient with C_p. -/
def thetaBdR : BdRPlus →ₐ[ℚ_[p]] ℂ_[p] := .comp thetaEquiv ⟨(AdicCompletion.evalOneₐ _).1, by tauto⟩
```
