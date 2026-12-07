---
type: definition
title: "Cutoff-weighted measure for the adelic unitary quotient"
status: draft
depends_on: [grh_space_2, grh_space_gamma, grh_std_form_2, grh_haar_u, grh_is_cutoff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.quotMeasure"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "40-40"
  statement_hash: "8b07a2df86f9"
  proof_hash: "c2b91c6fbde1"
uses_definitions: [grh_subgroup_qms, grh_formalization_conventions]
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times=\{-1,1\}`$ be a sign vector. Write $`D_s=\mathrm{diag}(s)`$ and let $`J_{\mathbb A}`$ denote the matrix obtained from $`J`$ by applying the adelic embedding entrywise. This embedding uses $`\Phi_w`$ at each infinite place and the canonical embedding into the finite adeles at the finite part.

Let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$, with matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$ and point $`x\in\mathrm{GL}_n(\mathbb A_E)`$, subject to the condition
```math
x^*J_{\mathbb A}x=J_{s,\mathbb A},
```
where the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`D_s`$ at every infinite place and the identity matrix at the finite part, and $`*`$ denotes conjugate transpose for the relevant involution.

For a matrix $`H`$ over a ring $`R`$ with involution, write $`U(H;R)=\{g\in\mathrm{GL}_n(R):g^*Hg=H\}`$. Put
```math
G=\left(\prod_{w\mid\infty}U(D_s;\mathbb C)\right)\times U(I_n;\mathbb A_{E,f}),
\qquad
\Gamma_V=\{x^{-1}\gamma_{\mathbb A}x:\gamma\in U(J;E)\}\subseteq G.
```
The group $`\Gamma_V`$ is the [image of the rational unitary group](grh_space_gamma.md) in $`G`$. Let $`\mu_G`$ be the product Haar measure given by the [Cayley-chart measure](grh_haar_u.md) $`\mu_{D_s}`$ on each infinite factor and by the Haar measure giving mass one to the stabilizer $`K_f`$ of the standard integral lattice at the finite part. Equip $`\Gamma_V`$ with counting measure and let it act on $`G`$ by left multiplication.

Define $`\mu_V=\beta_{\Gamma_V}\mu_G`$ to be the [cutoff-weighted measure for this subgroup action](grh_subgroup_qms.md) on $`G`$. Here $`\beta\colon G\to[0,\infty]`$ denotes the very function selected in that definition by applying item 21 of the [total-function conventions](grh_formalization_conventions.md) to the [cutoff predicate](grh_is_cutoff.md). Thus, for every measurable $`A\subseteq G`$, its measure is given by the lower Lebesgue integral
```math
\mu_V(A)=\int_A^{-}\beta(g)\,d\mu_G(g).
```
This measure on $`G`$ is used to integrate $`\Gamma_V`$-invariant functions for the left quotient $`\Gamma_V\backslash G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L40-L40)

```lean
/-- The measure on G that computes integrals over the quotient Γ\G for the space V: Haar measure
weighted by a chosen cutoff for counting measure on Γ. -/
abbrev Space.quotMeasure (V : Space E n s) := V.Γ.qms
```
