---
type: lemma
title: "Frobenius–Galois equivariance of the letter projectors"
status: draft
source:
  kind: note
depends_on: [grh_s_smul]
uses_definitions: [grh_frob_group, grh_letter_teich, grh_letter_proj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.smul_letterProj"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "58-60"
  statement_hash: "34400e776633"
  proof_hash: "ac50a3319879"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Write $`f`$ for the positive integer of the chart and $`q=p^f-1`$. The letters are the elements of the multiplicative group $`\mathbb F_{p^f}^\times`$ of the field with $`p^f`$ elements in $`\mathcal O^\flat`$. Write $`[i]`$ [↗](../definitions/grh_letter_teich.md) for the Teichmüller lift of a letter $`i`$, viewed in the chart ring $`S\subseteq A_{\inf}=W(\mathcal O^\flat)`$.

Let $`O`$ be coefficient data for $`k`$, with underlying ring $`R`$ and distinguished element $`\zeta\in R`$ satisfying $`\zeta^q=1`$, and let $`L`$ be a jump lattice over $`O`$ for $`k`$. Write $`T`$ for its underlying $`R`$-module and $`\rho`$ for its $`R`$-linear representation of $`\Gamma`$. Set $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, where $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$. On $`M`$, let $`Z`$ be the extension of multiplication by $`\zeta`$ on $`T`$, so that $`Z(w\otimes t)=w\otimes\zeta t`$. The [letter projector](../definitions/grh_letter_proj.md) $`\mathrm{pr}_i`$ is the endomorphism
```math
\mathrm{pr}_i=q^{-1}\sum_{r=0}^{q-1}\bigl([i^{-1}] Z\bigr)^r,
```
where the powers denote composition, the Teichmüller scalar acts on the first tensor factor, and $`q^{-1}`$ is taken in $`\mathbb Z_p`$.

Let $`i,i'`$ be letters and let $`m=(\varphi^d,g)\in\varphi^{\mathbb Z}\times\Gamma`$ be an element of [the Frobenius group](../definitions/grh_frob_group.md). Its action on the Witt rings is $`\varphi^d j(g)`$, and its diagonal action on $`M`$ sends $`w\otimes t`$ to $`(m\cdot w)\otimes\rho(g)t`$. If
```math
m\cdot[i^{-1}]=[(i')^{-1}]
```
in $`A_{\inf}`$, then for every $`x\in M`$,
```math
m\cdot\mathrm{pr}_i(x)=\mathrm{pr}_{i'}(m\cdot x).
```

## Proof

Both sides are additive in $`x`$, so it suffices to treat pure tensors. The action of $`m`$ fixes the scalar $`q^{-1}\in\mathbb Z_p`$, commutes with $`Z`$ because $`\rho(g)`$ is $`R`$-linear, and is semilinear along a ring automorphism sending $`[i^{-1}]`$ to $`[(i')^{-1}]`$; hence it carries each power $`([i^{-1}]Z)^r`$ to $`([(i')^{-1}]Z)^r`$, and therefore $`\mathrm{pr}_i`$ to $`\mathrm{pr}_{i'}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L58-L60)

```lean
lemma smul_letterProj {m : FrobGroup Γ} (h : m • (k.letterTeich i⁻¹).1 = k.letterTeich i'⁻¹) :
    ∀ x, m • L.letterProj i x = L.letterProj i' (m • x) :=
  diagTensor_induction (by simp_all [letterProj, smul_comm m, smul_sum, S_smul])
```
