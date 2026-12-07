---
type: definition
title: "The Frobenius–Galois semilinear action on the ambient module of a jump lattice"
status: draft
depends_on: [grh_frob_group, grh_ambient, lib_ainf, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.semilinearAct"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "225-226"
  statement_hash: "3a1a35c94298"
  proof_hash: "d773428a96c0"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$ (applicable since $`p`$ is prime and $`j`$ has open image), a [coefficient datum](grh_kummer_chart_coeffs.md) $`O`$ for $`k`$, and a [jump lattice](grh_jump_lattice.md) $`L`$ over $`O`$. Write $`T`$ for the underlying finite free $`O`$-module of $`L`$ and $`\rho`$ for its $`O`$-linear $`\Gamma`$-representation, both viewed over $`\mathbb Z_p`$ by restriction of scalars (so $`T`$ is a $`\mathbb Z_p`$-module and each $`\rho(g)`$ is viewed as $`\mathbb Z_p`$-linear).

Let $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}(\mathcal O_{C_p}/p)`$, let $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$, and write $`W`$ for the $`p`$-typical Witt vector functor. Set $`A_{\inf}=W(\mathcal O^\flat)`$ and let $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$ be the [ambient module](grh_ambient.md) of $`L`$. The $`A_{\inf}`$-module structure on $`M`$ is multiplication on the first factor through $`A_{\inf}\to W(C^\flat)`$.

For each $`m=(\varphi^n,g)`$ in the [Frobenius group](grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$, let $`\sigma_m\colon A_{\inf}\to A_{\inf}`$ be the ring homomorphism $`a\mapsto\varphi^n(j(g)\cdot a)`$. Here $`j(g)`$ acts through the tilt and the Witt vector functor, and $`\varphi`$ is Witt vector Frobenius. Negative powers use the inverse Frobenius. We write $`x\mapsto m\cdot x`$ for the $`\sigma_m`$-semilinear map $`M\to M`$ attached to $`m`$, given on pure tensors by
```math
m\cdot(w\otimes t)=\varphi^n(j(g)\cdot w)\otimes\rho(g)t
\qquad(w\in W(C^\flat),\ t\in T),
```
where the action on $`W(C^\flat)`$ comes from extending the action on $`\mathcal O^\flat`$ to its fraction field and applying $`W`$. Its underlying function is the diagonal action $`x\mapsto m\cdot x`$, so it acts on finite sums of pure tensors by summing the displayed values. It is required to be additive, $`m\cdot(x+y)=m\cdot x+m\cdot y`$ for all $`x,y\in M`$, which holds because the action distributes over addition. It is required to be $`\sigma_m`$-semilinear, $`m\cdot(a\cdot x)=\sigma_m(a)\cdot(m\cdot x)`$ for all $`a\in A_{\inf}`$ and $`x\in M`$, which holds by the [semilinearity of the Frobenius–Galois action on the ambient tensor product](../assets/grh_frob_group_smul_smul.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L225-L226)

```lean
/-- The action of an element m of ℤ × Γ on W(C^♭) ⊗ L, as a map semilinear for the action of m
on A_inf. -/
@[simps] def semilinearAct (m : FrobGroup Γ) : L.Ambient →ₛₗ[MulSemiringAction.toRingHom _ Ainf m]
  L.Ambient := ⟨⟨_, smul_add m⟩, frobGroup_smul_smul m⟩
```
