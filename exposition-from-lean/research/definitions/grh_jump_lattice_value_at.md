---
type: definition
title: "Inverse Frobenius precomposition of a jump-lattice functional"
status: draft
depends_on: [grh_functional, grh_ambient, lib_bdr, grh_semilinear_act]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.valueAt"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "301-302"
  statement_hash: "ccd6aca39eca"
  proof_hash: "3e513c7277fd"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, coefficient data $`O`$ for $`k`$, and a jump lattice $`L`$ over $`O`$. Write $`T`$ for the underlying lattice of $`L`$, viewed as a $`\mathbb Z_p`$-module, and let $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$ be the [ambient module](grh_ambient.md). Here $`W`$ denotes $`p`$-typical Witt vectors, $`A_{\inf}=W(\mathcal O^\flat)`$ acts on $`M`$ through the first factor, and $`B_{\mathrm{dR}}`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md) is [the de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md).

For each $`a\in\mathbb N`$ and each [functional](grh_functional.md) $`\mu\colon M\to B_{\mathrm{dR}}`$, that is, each $`A_{\inf}`$-linear map, we write $`\mu\circ\varphi^{-a}`$ for the additive map

```math
(\mu\circ\varphi^{-a})(x)=\mu\bigl(\varphi^{-a}\cdot x\bigr)\qquad(x\in M).
```

Here $`\varphi^{-a}`$ denotes the action of $`(-a,1_\Gamma)`$ in $`\mathbb Z\times\Gamma`$ under the [Frobenius–Galois semilinear action](grh_semilinear_act.md). On a pure tensor it sends $`w\otimes t`$ to $`\varphi^{-a}(w)\otimes t`$, where $`\varphi`$ on Witt vectors is Frobenius. The additive structure comes from composing this additive action with $`\mu`$. The scalar law for the resulting semilinear map is

```math
(\mu\circ\varphi^{-a})(rx)
=\sigma_a(r)\,(\mu\circ\varphi^{-a})(x)
\qquad(r\in A_{\inf},\ x\in M),
\qquad \sigma_a(r)=\iota\bigl(\varphi^{-a}(r)\bigr),
```

where $`\iota\colon A_{\inf}\to B_{\mathrm{dR}}`$ is the structure map, so that $`\sigma_a`$ is the inverse Frobenius followed by the de Rham structure map. This law follows from $`\varphi^{-a}\cdot(rx)=\varphi^{-a}(r)(\varphi^{-a}\cdot x)`$ and the $`A_{\inf}`$-linearity of $`\mu`$. For $`a=0`$ the action is the identity and the underlying map is $`\mu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L301-L302)

```lean
/-- For an A_inf-linear μ: W(C^♭) ⊗ L → B_dR, the map μ ∘ φ^{−a}, semilinear along
`Lift.phiInvToBdR` a: A_inf → B_dR, which is φ^{−a} followed by the structure map. -/
def valueAt (μ : L.Functional) : L.Ambient →ₛₗ[phiInvToBdR a] BdR :=
  ⟨μ.1.comp (semilinearAct (φ ^ a)⁻¹).1, by simp [phiInvToBdR, smul_def']⟩
```
