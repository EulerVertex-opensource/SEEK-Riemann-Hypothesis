---
type: lemma
title: "Scalar multiplication of kernel data scales the Weyl-gauge bound"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gauge_smul]
uses_definitions: [grh_raises, grh_weyl_gauge, grh_parameters_2, grh_kernel_2, grh_weyl_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Kernel.smul_mem_raises"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "106-108"
  statement_hash: "3d76baa3f8b2"
  proof_hash: "b000f688009b"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`s\in\mathbb N`$, and let $`E`$ be the cyclotomic extension of order $`N_1(s)`$ of the quadratic field of $`P`$. Write $`V_E^\infty`$ for the infinite places of $`E`$. Let $`n,n'`$ be finite index sets, let $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$, and let $`e,e_a:V_E^\infty\to\mathbb Z`$. For $`X=n,n'`$, write $`G_X`$ for the group of invertible $`X\times X`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, where $`*`$ is the conjugate transpose for the CM involution. Let $`K\le G_n`$, let $`p\in\mathbb N`$ be prime, and fix a unital ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$. Let $`S`$ be a complex vector space, let $`c\in\mathbb R`$, and fix an [abstract theta kernel](../definitions/grh_kernel_2.md) $`k`$ over $`E`$ with parameters $`(n,n',\kappa,e,e_a,K,S)`$. Write $`I_{X,\kappa}`$ for the [index set of families of chosen standard tableaux](../definitions/grh_weyl_index.md) and $`W_X=\mathbb C^{I_{X,\kappa}}`$. Denote the representation and the complex-linear map of $`k`$ by $`\omega`$ and $`J:S\to\mathrm{Hom}_{\mathbb C}(W_n,W_{n'})`$, respectively.

Write $`\lVert v\rVert^{w}_{\iota_p,u}`$ for the [Weyl gauge](../definitions/grh_weyl_gauge.md) of $`v\in W_X`$ at $`u\in G_X`$ in weight $`(\kappa,w)`$. It is the supremum norm of the coordinate vector obtained by applying $`\iota_p`$ to the coordinates of $`v`$ and then acting by the weight-$`(\kappa,w)`$ Weyl matrix of $`u^{-1}`$. At each infinite place $`\tau`$, the entries of $`u^{-1}`$ are mapped to $`\mathbb C_p`$ by the finite-adele extension of $`x\mapsto\iota_p(\Phi_\tau(\bar x))`$, where $`\Phi_\tau`$ is the chosen complex embedding inducing $`\tau`$. The supremum norm is zero on an empty coordinate set.

For every $`c'\in\mathbb R`$, $`\Phi\in S`$, $`d\in G_n`$, $`d'\in G_{n'}`$, and $`z\in\mathbb C`$, assume that for every $`g\in G_n`$, $`h\in G_{n'}`$, and $`\xi\in W_n`$,

```math
\lVert J(\omega(g,h)\Phi)\xi\rVert^{e_a}_{\iota_p,hd'}\le \max(c,0)\,\lVert\xi\rVert^{e}_{\iota_p,gd},
```

that is, $`\Phi\in S^{\le c}_k(d,d')`$ in the notation for [kernel data raising the gauge](../definitions/grh_raises.md). If $`\|\iota_p(z)\|_p c\le c'`$, then for every $`g\in G_n`$, $`h\in G_{n'}`$, and $`\xi\in W_n`$,

```math
\lVert J(\omega(g,h)(z\Phi))\xi\rVert^{e_a}_{\iota_p,hd'}\le \max(c',0)\,\lVert\xi\rVert^{e}_{\iota_p,gd},
```

that is, $`z\Phi\in S^{\le c'}_k(d,d')`$.

## Proof

Fix $`g\in G_n`$, $`h\in G_{n'}`$, and $`\xi\in W_n`$. The operator $`\omega(g,h)`$ is complex-linear, $`J`$ is complex-linear, and evaluation of a linear map at $`\xi`$ commutes with scalar multiplication. Thus

```math
J(\omega(g,h)(z\Phi))\xi=z\,J(\omega(g,h)\Phi)\xi.
```

Set $`\lambda=\|\iota_p(z)\|_p`$ and $`A=\lVert\xi\rVert^{e}_{\iota_p,gd}`$. Both are nonnegative, since $`A`$ is a norm by the definition of the Weyl gauge. By the [homogeneity of the Weyl gauge](grh_weyl_gauge_smul.md), the gauge of the displayed vector at $`hd'`$ is $`\lambda`$ times the gauge of $`J(\omega(g,h)\Phi)\xi`$. Multiplying the assumed bound for that gauge by $`\lambda\ge0`$ gives

```math
\lVert J(\omega(g,h)(z\Phi))\xi\rVert^{e_a}_{\iota_p,hd'}\le \lambda\max(c,0)\,A.
```

Multiplication by $`\lambda\ge0`$ preserves maxima, so $`\lambda\max(c,0)=\max(\lambda c,0)`$. The scalar hypothesis gives $`\max(\lambda c,0)\le\max(c',0)`$ by monotonicity of the maximum with zero. Multiplying this inequality by $`A\ge0`$ yields the desired bound for the arbitrary $`g,h,\xi`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L106-L108)

```lean
/-- If the kernel of the datum Φ multiplies the gauges at ι, read at d and d', by at most c
(`Kernel.raises`), then that of zΦ multiplies them by at most ‖ι(z)‖·c. -/
lemma _root_.Kernel.smul_mem_raises {c' Φ d d' z} (h : Φ ∈ k.raises d d' c) (H : ‖ιₚ z‖ * c ≤ c') :
    z • Φ ∈ k.raises d d' c' := by intro _ _ _; simp [weylGauge_smul]; grw [h ..,
  ← H] <;> simp [weylGauge, mul_max_of_nonneg, ← mul_assoc]
```
