---
type: lemma
title: "The Kisin module lies in the nonzero-divisor saturation of the lattice span"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_kisin_ainf, grh_frac_span, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.kisinAinf_le_fracSpan"
  module: "Lib.PadicHodge.WachKisin.FrameTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/FrameTheorem.lean"
  lines: "41-42"
  statement_hash: "c4503f099679"
  proof_hash: "01b25b76a3a9"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for $`\Gamma`$, a [coefficient datum](../definitions/grh_kummer_chart_coeffs.md) $`O`$ for $`k`$, and a [jump lattice](../definitions/grh_jump_lattice.md) $`L`$ over $`O`$ for $`k`$. Write $`\Gamma'`$ for the distinguished subgroup of $`k`$, $`T`$ for the underlying lattice of $`L`$, and let $`\rho`$ be the representation on $`T`$.

Set $`A_{\inf}=W(\mathcal O_C^\flat)`$ and $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$, with $`W`$ denoting $`p`$-typical Witt vectors. The ambient module is $`W(C^\flat)\otimes_{\mathbb Z_p}T`$, with $`A_{\inf}`$ acting on the first tensor factor. Let $`A_{\inf}\otimes_{\mathbb Z_p}T\subseteq W(C^\flat)\otimes_{\mathbb Z_p}T`$ be the $`A_{\inf}`$-span of $`\{1\otimes y\mid y\in T\}`$. Write $`\tau=[\varepsilon^{1/p}]-1`$, with brackets denoting Teichmüller lift and $`\varepsilon^{1/p}`$ the chosen element of the tilt. Let $`\mathcal F_L`$ consist of the $`A_{\inf}`$-linear maps $`\mu\colon W(C^\flat)\otimes_{\mathbb Z_p}T\to B_{\mathrm{dR}}`$ such that $`\mu(1\otimes\rho(g)y)=j(g)\cdot\mu(1\otimes y)`$ for every $`y\in T`$ and $`g\in\Gamma'`$. Let $`\varphi`$ act on $`W(C^\flat)\otimes_{\mathbb Z_p}T`$ by Witt-vector Frobenius on the first factor and the identity on $`T`$. The [Kisin submodule](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$ and the [saturation](../definitions/grh_frac_span.md) $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ are the submodules

```math
\begin{aligned}
\mathfrak M_{\inf}(L)
&=\{x\in W(C^\flat)\otimes_{\mathbb Z_p}T\mid (\exists m\in\mathbb N,\ \tau^m\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T)\ \land\ (\forall n\in\mathbb N,\ \forall\mu\in\mathcal F_L,\ \mu(\varphi^{n+1}x)\in B_{\mathrm{dR}}^+)\},\\
(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}
&=\{x\in W(C^\flat)\otimes_{\mathbb Z_p}T\mid \exists a\in A_{\inf}\setminus\{0\},\ a\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T\}.
\end{aligned}
```

Here $`B_{\mathrm{dR}}^+`$ is viewed inside its fraction field $`B_{\mathrm{dR}}`$ and equals the zeroth filtration step. Then $`\mathfrak M_{\inf}(L)\subseteq(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$.

## Proof

For $`x\in\mathfrak M_{\inf}(L)`$ choose $`m`$ with $`\tau^m\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T`$. Since $`\tau\ne0`$ (its image under Fontaine's map $`\theta`$ is nonzero) and $`A_{\inf}`$ is a domain, $`\tau^m`$ is a nonzero element witnessing $`x\in(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/FrameTheorem.lean#L41-L42)

```lean
lemma kisinAinf_le_fracSpan : L.kisinAinf ≤ L.fracSpan := fun _ ⟨⟨_, ⟨_, rfl⟩, h⟩, _⟩ ↦
  ⟨_, by simp, h⟩
```
