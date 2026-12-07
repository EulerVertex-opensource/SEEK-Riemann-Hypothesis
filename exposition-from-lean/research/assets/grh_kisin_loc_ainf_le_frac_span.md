---
type: lemma
title: "The localized Kisin module is contained in the fraction span"
status: draft
source:
  kind: note
depends_on: [grh_kisin_ainf_le_frac_span, grh_p_not_dvd_frob_e]
uses_definitions: [grh_kisin_loc_ainf, grh_frac_span, grh_ainf_lattice, grh_kisin_ainf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.kisinLocAinf_le_fracSpan"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "163-164"
  statement_hash: "7b4cb1076b10"
  proof_hash: "5cb568d255fd"
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Let $`O`$ be coefficient data for $`k`$ and $`L`$ a jump lattice over $`O`$. Write $`T`$ for the underlying $`\mathbb Z_p`$-module of $`L`$. Set $`A_{\inf}=W(\mathcal O_C^\flat)`$ and $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$, where $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$ and $`A_{\inf}`$ acts on the first tensor factor. Let $`N=A_{\inf}\otimes_{\mathbb Z_p}T`$ be the $`A_{\inf}`$-span [↗](../definitions/grh_ainf_lattice.md) of the tensors $`1\otimes t`$ for $`t\in T`$, and write $`M=\mathfrak M_{\inf}(L)`$ for the [Kisin submodule](../definitions/grh_kisin_ainf.md) of $`V`$.

For every $`x\in V`$, if there are $`r\in\mathbb N`$ and $`a_1,\ldots,a_r\in\mathbb N`$ such that
```math
\left(\prod_{j=1}^{r}\varphi^{a_j}(E)\right)x\in M,
```
then there is a nonzero divisor $`d\in A_{\inf}`$ with $`dx\in N`$. Here $`E`$ is the chart element, each $`\varphi^a(E)`$ is viewed in $`A_{\inf}`$, and the empty product is $`1`$. Equivalently, $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)\subseteq(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ as $`A_{\inf}`$-submodules of $`V`$, where $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ is the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) and $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ the [saturation](../definitions/grh_frac_span.md) of the $`A_{\inf}`$-span.

## Proof

The inclusion $`\mathcal O_C^\flat\hookrightarrow C^\flat`$ induces an injective ring map $`A_{\inf}\to W(C^\flat)`$ because the induced map applies the inclusion to each Witt coordinate. Since $`W(C^\flat)`$ is a domain, $`A_{\inf}`$ is a domain as well. Because $`p`$ is prime, $`\Gamma\to G_p`$ has open image, and $`k`$ is a Kummer chart for $`\Gamma`$, the [non-divisibility of Frobenius iterates](grh_p_not_dvd_frob_e.md) of $`E`$ by $`p`$ shows that $`p\nmid\varphi^a(E)`$ in $`A_{\inf}`$ for every $`a\in\mathbb N`$, including $`a=0`$. As $`p`$ divides $`0`$ in $`A_{\inf}`$, each $`\varphi^a(E)`$ is nonzero in $`A_{\inf}`$ and therefore a nonzero divisor in the domain $`A_{\inf}`$.

Let $`s=\prod_{j=1}^{r}\varphi^{a_j}(E)`$ and suppose $`sx\in M`$. The element $`s`$ is a nonzero divisor, including when $`r=0`$. The inclusion of [the Kisin module in the nonzero-divisor saturation of the lattice span](grh_kisin_ainf_le_frac_span.md) gives $`sx\in(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$. This saturation is the saturation of $`N`$ by the nonzero divisors of $`A_{\inf}`$, so there is a nonzero divisor $`b\in A_{\inf}`$ with $`b(sx)\in N`$. Put $`d=bs`$. A product of nonzero divisors is a nonzero divisor, and associativity of the scalar action gives $`dx=b(sx)\in N`$. Thus $`x\in(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L163-L164)

```lean
lemma kisinLocAinf_le_fracSpan : L.kisinLocAinf ≤ L.fracSpan := fun _ ↦
  (saturateBy_induction · kisinAinf_le_fracSpan fun _ _ ↦ mem_saturateBy_of_smul dvd_rfl (by simp))
```
