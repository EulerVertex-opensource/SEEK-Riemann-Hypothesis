---
type: lemma
title: "Frobenius on Teichmüller lifts of inverse letters"
status: draft
source:
  kind: note
depends_on: [grh_phi_pow_smul]
uses_definitions: [grh_letter_teich, grh_letter_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.phi_pow_smul_letterTeich"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "65-67"
  statement_hash: "6e93532e3d6a"
  proof_hash: "cb9a2ef23de4"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$, with positive integer parameter $`f`$. Write $`\mathcal O^\flat`$ for the tilt of the ring of integers of $`\mathbb C_p`$ and $`A_{\inf}=W(\mathcal O^\flat)`$. Put $`\mathbb F_{p^f}=\{u\in\mathcal O^\flat:u^{p^f}=u\}`$. The letter group is $`\mathbb F_{p^f}^\times`$, and its Frobenius permutation is $`\sigma(i)=i^p`$. Write $`i\mapsto[i]`$ for the [Teichmüller lift](../definitions/grh_letter_teich.md) $`\mathbb F_{p^f}^\times\to S`$ into the chart ring $`S\subseteq A_{\inf}`$, and $`\iota\colon S\hookrightarrow A_{\inf}`$ for the inclusion. Let $`\varphi=(\varphi^1,1_\Gamma)`$ be the distinguished element of the [Frobenius group](../definitions/grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$. On $`A_{\inf}`$ this element acts by the Witt-vector Frobenius induced by $`x\mapsto x^p`$ on $`\mathcal O^\flat`$. For every $`\ell\in\mathbb N`$ and every $`i\in\mathbb F_{p^f}^\times`$, the following equality holds in $`A_{\inf}`$:

```math
\varphi^\ell\cdot\iota\bigl([i^{-1}]\bigr)
=\iota\bigl([(\sigma^\ell(i))^{-1}]\bigr).
```

## Proof

By naturality of the Teichmüller lift, $`\iota([a])`$ is the Teichmüller lift in $`A_{\inf}`$ of the image of $`a`$ in $`\mathcal O^\flat`$, and $`\varphi`$, being the Witt-vector map induced by $`x\mapsto x^p`$, sends $`[x]`$ to $`[x^p]`$. Hence $`\varphi^\ell\cdot\iota([i^{-1}])=\iota([(i^{-1})^{p^\ell}])=\iota([(\sigma^\ell(i))^{-1}])`$, since $`\sigma^\ell(i)=i^{p^\ell}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L65-L67)

```lean
lemma phi_pow_smul_letterTeich : φ ^ l • (letterTeich i⁻¹).1 =
  letterTeich ((letterFrob ^ l) i)⁻¹ := by erw [phi_pow_smul, k.letterFrob.coe_pow,
  pow_iterate, map_pow, k.S.coe_pow, Subtype.coe_mk, map_teichmuller]; simp
```
