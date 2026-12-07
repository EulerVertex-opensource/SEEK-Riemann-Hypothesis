---
type: lemma
title: "Unit norm of multiplicative images of the finite adelic character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_lattice_psi0, grh_parameters_2, grh_parameters_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.norm_map_psi₀"
  module: "New.Curve.FrameSections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/FrameSections.lean"
  lines: "79-81"
  statement_hash: "1a0386db4331"
  proof_hash: "51a6b0796d0c"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$ and let $`E=E(P,s)`$ be the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`\mathbb Q(i\sqrt d)`$ of order $`N_1(P,s)`$. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles. Let $`R`$ be a normed field and let $`F`$ be a family of maps $`\mathbb C\to R`$, each element of $`F`$ determining its map injectively, such that every map in $`F`$ preserves multiplication and $`1`$. Then for every $`\varphi\in F`$ and every $`z\in\mathbb A_{E,f}`$,

```math
\bigl\|\varphi(\psi_0(z))\bigr\|=1,
```

where $`\psi_0`$ is the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md) fixed on $`E`$ by the parameters. Explicitly, $`\psi_0(z)`$ is the value of the standard finite adelic additive character $`\psi_f`$ at $`j\alpha\overline{\alpha}z`$, viewed in $`\mathbb C`$, with $`j`$ embedded diagonally in the finite adeles and the bar denoting the adelic involution.

## Proof

Fix $`\varphi\in F`$ and $`z\in\mathbb A_{E,f}`$. Apply the finite order of the values of $`\psi_f`$ to the finite adele $`j\alpha\overline{\alpha}z`$. By the definition of $`\psi_0`$, this gives a positive integer $`m`$ such that $`\psi_0(z)^m=1`$ in $`\mathbb C`$. Since $`\varphi`$ preserves multiplication and $`1`$, it preserves powers, so

```math
\varphi(\psi_0(z))^m=\varphi(\psi_0(z)^m)=\varphi(1)=1.
```

The norm on $`R`$ is multiplicative and sends $`1`$ to $`1`$. Taking norms therefore gives $`\|\varphi(\psi_0(z))\|^m=1`$. The norm is a nonnegative real number, and the $`m`$th power is strictly increasing on the nonnegative reals for $`m>0`$. Since $`1^m=1`$, the norm equals $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/FrameSections.lean#L79-L81)

```lean
@[simp] lemma Parameters.norm_map_psi₀ {F R} [NormedField R] [FunLike F ℂ R] [MonoidHomClass F ℂ R]
  (ι : F) z : ‖ι (stdLattice.psi₀ (P.E s) z)‖ = 1 :=
  ((ι : _ →* R).isOfFinOrder (isOfFinOrder_ψf _)).norm_eq_one
```
