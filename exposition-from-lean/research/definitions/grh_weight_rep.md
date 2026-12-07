---
type: definition
title: "Weight representation of the rational unitary group"
status: draft
depends_on: [grh_space_2, grh_weyl_index, grh_conj_weyl_rep, grh_rat_embed, grh_std_form_2, grh_is_std_tableau_set, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.weightRep"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "66-67"
  statement_hash: "4f3d158cf7f4"
  proof_hash: "3dbcf7aae114"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\iota_\tau`$ inducing each infinite place $`\tau`$, and write $`\Phi`$ for its set of infinite places. Let $`n`$ be a finite index set, $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, $`e\colon\Phi\to\mathbb Z`$, and $`s\colon n\to\mathbb Z^\times`$. Let $`V=(J,x)`$ be a [space](grh_space_2.md): it consists of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and an invertible adelic matrix $`x`$ of the same size, and it is required that $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$, $`*`$ is conjugate transpose, and $`J_{s,\mathbb A}`$ is the [standard form](grh_std_form_2.md), equal to $`\mathrm{diag}(s)`$ at every infinite place and to the identity over the finite adeles.

Put $`I=I_{n,\kappa}`$, the [Weyl index set](grh_weyl_index.md). An element of $`I`$ is a family with one filling at each $`\tau\in\Phi`$, drawn from the finite set fixed by a choice function to be a [standard tableau set](grh_is_std_tableau_set.md) with row set $`n`$, rank $`|n|`$, and column multiplicities $`\kappa(\tau)`$. The coordinate space is $`\mathbb C^I`$, the space of all functions $`I\to\mathbb C`$.

We write $`\rho^{V}_{\kappa,e}`$ for the representation of weight $`(\kappa,e)`$ attached to $`V`$: it is a homomorphism from $`U(J)(E)=\{\gamma\in\mathrm{GL}_n(E)\mid\gamma^*J\gamma=J\}`$ to the multiplicative monoid of complex-linear endomorphisms of $`\mathbb C^I`$. It is the composite of the [rational embedding](grh_rat_embed.md) $`\gamma\mapsto x^{-1}\gamma_{\mathbb A}x`$, the projection $`\mathrm{pr}_\infty`$, and the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e}`$. Here $`\gamma_{\mathbb A}`$ is the entrywise adelic image of $`\gamma`$, and $`\mathrm{pr}_\infty`$ takes the family of infinite components. Writing $`x_\tau`$ for the component of $`x`$ at $`\tau`$, the action on $`v\in\mathbb C^I`$ is given for each $`i\in I`$ by

```math
\bigl(\rho^{V}_{\kappa,e}(\gamma)v\bigr)(i)
=\sum_{j\in I}
\left[\rho_{\kappa,e}\left(\left(\overline{x_\tau^{-1}\iota_\tau(\gamma)x_\tau}\right)_{\tau\in\Phi}\right)\right]_{ij}v(j).
```

Here $`\iota_\tau`$ acts entrywise on $`\gamma`$, and the overline is entrywise complex conjugation. Each component before conjugation lies in $`U(\mathrm{diag}(s))(\mathbb C)`$. The [Weyl matrix representation](grh_weyl_rep.md) $`\rho_{\kappa,e}`$ takes the resulting family of complex invertible matrices and returns the matrix acting on the coordinates indexed by $`I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L66-L67)

```lean
/-- The representation of the rational unitary group U(J)(E) on coordinate vectors of weight (κ,
e), through its components at the infinite places and `conjWeylRep`. -/
@[simps! -isSimp apply] def Space.weightRep (V : Space E n s) : Representation ℂ (U V.J) (WeylIndex
  n κ → ℂ) := (conjWeylRep κ e).comp ((MonoidHom.fst ..).comp V.ratEmbed)
```
