---
type: lemma
title: "The Frobenius generator acts as Frobenius on the Witt period ring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_ainf, grh_frob_group_phi]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.frobGroup_phi_smul"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "90-90"
  statement_hash: "8477f776d52c"
  proof_hash: "afd48d4db84b"
---

## Statement

Let $`p\in\mathbb N`$ be prime, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Write $`\mathcal O_C`$ for the ring of integers of $`\mathbb C_p`$, $`\mathcal O^\flat=\varprojlim_{u\mapsto u^p}\mathcal O_C/p\mathcal O_C`$, and $`A_{\inf}=W(\mathcal O^\flat)`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) for its ring of $`p`$-typical Witt vectors. Let $`(\varphi^1,1_\Gamma)`$ be the [distinguished Frobenius element](../definitions/grh_frob_group_phi.md) of the Frobenius group $`\varphi^{\mathbb Z}\times\Gamma`$. The action on $`A_{\inf}`$ is induced by the action on $`\mathcal O^\flat`$ in which $`(\varphi^n,\gamma)`$ acts by $`F^n\circ j(\gamma)`$, where $`F(u)=u^p`$ and $`j(\gamma)`$ acts through the tilt. Let $`\varphi`$ be the Frobenius endomorphism of $`A_{\inf}`$, given by $`(\varphi^1,1_{G_p})`$ in the analogous $`\varphi^{\mathbb N}\times G_p`$ action. Then for every $`x\in A_{\inf}`$,

```math
(\varphi^1,1_\Gamma)\cdot x=\varphi(x).
```

## Proof

Since $`j(1_\Gamma)=1_{G_p}`$, both $`(\varphi^1,1_\Gamma)`$ and $`\varphi`$ act on $`A_{\inf}`$ as the Witt-vector map induced by $`F`$ on $`\mathcal O^\flat`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L90-L90)

```lean
lemma frobGroup_phi_smul (x : Ainf) : FrobGroup.φ • x = frobEnd x := ext fun _ ↦ phi_smul_oFlat _
```
