---
type: lemma
title: "Natural powers of the Frobenius element act by iterated Frobenius"
status: draft
source:
  kind: note
depends_on: [grh_frob_group_phi_smul]
uses_definitions: [lib_ainf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.FrobGroup.phi_pow_smul"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "96-97"
  statement_hash: "9026fa6b2503"
  proof_hash: "865fa1f74a31"
---

## Statement

Let $`p`$ be a prime natural number and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`A_{\inf}=W(\mathcal O^\flat)`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) be the ring of $`p`$-typical Witt vectors of the tilt $`\mathcal O^\flat`$ of the ring of integers of $`\mathbb C_p`$. Let $`(\varphi^1,1_\Gamma)`$ be the Frobenius element of the Frobenius group $`\varphi^{\mathbb Z}\times\Gamma`$, so that its $`n`$-th power is $`(\varphi^n,1_\Gamma)`$. The action of this group on $`A_{\inf}`$ is induced from the action on $`\mathcal O^\flat`$ in which $`(\varphi^k,\gamma)`$ acts by $`k`$ iterations of the Frobenius automorphism composed with the action of $`j(\gamma)`$, using inverse iterations for $`k<0`$. Let $`\varphi\colon A_{\inf}\to A_{\inf}`$ be the Frobenius endomorphism, given by the action of $`(\varphi^1,1_{G_p})`$ in $`\varphi^{\mathbb N}\times G_p`$. For every $`n\in\mathbb N`$ and every $`x\in A_{\inf}`$,
```math
(\varphi^n,1_\Gamma)\cdot x=\varphi^{\circ n}(x),
```
where $`\varphi^{\circ 0}`$ is the identity map.

## Proof

Induction on $`n`$: the case $`n=0`$ is the identity, and $`(\varphi^{n+1},1_\Gamma)=(\varphi^1,1_\Gamma)(\varphi^n,1_\Gamma)`$ with $`(\varphi^1,1_\Gamma)`$ acting as $`\varphi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L96-L97)

```lean
lemma FrobGroup.phi_pow_smul n (x : Ainf) : φ ^ n • x =
  frobEnd^[n] x := by simp [← funext frobGroup_phi_smul]
```
