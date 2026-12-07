---
type: definition
title: "Mean operator of a smooth representation over a compact subgroup"
status: draft
depends_on: [grh_class_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "compactMean"
  module: "Lib.General.Groups.CompactMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CompactMean.lean"
  lines: "39-41"
  statement_hash: "2eb9b553def9"
  proof_hash: "bd09ea49db07"
---

## Statement

Let $`G`$ be a topological group, $`V`$ a complex vector space, $`\rho\colon G\to\mathrm{End}_{\mathbb C}(V)`$ a representation, and $`H\le G`$ a subgroup that is compact in the subspace topology. Assume $`\rho`$ is smooth, meaning that for each $`x\in V`$, some neighborhood of $`1`$ in $`G`$ consists of elements fixing $`x`$.

We write $`e_H`$ for the complex-linear endomorphism of $`V`$ defined as follows (the representation $`\rho`$ is implicit). For $`x\in V`$, set $`D=H\times H`$, define $`f_x\colon D\to V`$ by $`f_x(a,b)=\rho(a^{-1}b)x`$, and let

```math
S_x=\{s\in D\mid f_x(ds)=f_x(d)\text{ for every }d\in D\}.
```

The value $`e_Hx`$ is the [class integral](grh_class_integral.md) $`\int_{\{1\}\backslash D}f_x\,dg_D`$ of $`f_x`$, with trivial left subgroup and full right subgroup $`D`$. Explicitly, using the rational scalar action on $`V`$ obtained by restriction from $`\mathbb C`$, it is

```math
e_Hx=[D:S_x]^{-1}\cdot\sum_{dS_x\in D/S_x} f_x(d).
```

Here the inverse is taken in $`\mathbb Q`$. The class sum uses a chosen representative of each coset $`dS_x`$. The right invariance defining $`S_x`$ makes the value independent of the representative, and the trivial left subgroup makes each class stabilizer have cardinality one. The index is finite. Indeed, the stabilizer in $`H`$ of any vector is open by smoothness, so the orbit $`Hx`$ is finite by compactness. The subgroup $`N\le H`$ fixing every vector in $`Hx`$ is therefore open, and $`N\times N\le S_x`$ since $`f_x(au,bv)=\rho(u^{-1})\rho(a^{-1}b)\rho(v)x=f_x(a,b)`$ for $`u,v\in N`$.

The endomorphism consists of the map $`x\mapsto e_Hx`$ together with additivity and complex scalar compatibility. Additivity is the identity $`e_H(x+y)=e_Hx+e_Hy`$, obtained from pointwise addition of the orbit functions and additivity of the class integral. Scalar compatibility is the identity $`e_H(cx)=c\,e_Hx`$ for every $`c\in\mathbb C`$ and $`x\in V`$, obtained by applying the compatibility of class integrals with right translates and additive maps to the additive map $`v\mapsto cv`$ with translation element $`1\in D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CompactMean.lean#L39-L41)

```lean
/-- For a smooth representation ρ and a compact subgroup H, the mean of ρ over H: it sends x to
the mean of ρ(a⁻¹b)x over (a, b) in H × H. -/
@[irreducible] def compactMean : End ℂ V := ⟨⟨(classIntegral ⊥ ⊤ fun p : H × H ↦ ρ (p.1⁻¹ * p.2) ·),
  by simp [↓← classIntegral_add, Pi.add_def]⟩,
  fun c _ ↦ map_classIntegral (DistribSMul.toAddMonoidHom V c) 1⟩
```
