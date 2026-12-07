---
type: definition
title: "The $p$-adic Weyl gauge on the finite adelic unitary group"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_weyl_rep, grh_weyl_index, grh_std_tableau, grh_schur_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGauge"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "81-82"
  statement_hash: "ee12ec2f932a"
  proof_hash: "28138da108aa"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, let $`V_E^\infty`$ be its set of infinite places, and fix a complex embedding $`\Phi_\tau:E\hookrightarrow\mathbb C`$ inducing each place $`\tau`$. Let $`n`$ be a finite index set and fix functions $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$. Let $`p`$ be a prime and fix a unital ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$, where $`\mathbb C_p`$ is the completion of an algebraic closure of $`\mathbb Q_p`$ with its $`p`$-adic absolute value $`|\cdot|_p`$.

Write $`I_{n,\kappa}`$ for the [Weyl index set](grh_weyl_index.md), the finite set of families choosing, at each $`\tau`$, a filling in the fixed [set of chosen standard tableaux](grh_std_tableau.md) $`\mathcal T^{\mathrm{std}}(n,|n|,\kappa(\tau))`$ for row set $`n`$, height bound $`|n|`$, and multiplicities $`\kappa(\tau)`$. A filling assigns an $`h`$-tuple of elements of $`n`$ to each of the $`\kappa(\tau)(h)`$ columns of height $`h`$, for $`0\le h<|n|`$.

Let $`g\in G_f(E,n)=\{u\in\mathrm{GL}_n(\mathbb A_{E,f}):u^*u=1\}`$, the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`u^*`$ is conjugate transpose for the involution on the finite adeles induced by CM conjugation. Let $`\xi:I_{n,\kappa}\to\mathbb C`$. For each $`\tau`$, let $`\sigma_\tau=\iota_p\circ\overline\Phi_\tau`$ be the weight embedding, $`\sigma_\tau(x)=\iota_p(\Phi_\tau(\overline{x}))`$, where $`\overline{x}`$ denotes CM conjugation. The associated finite place $`w_\tau`$ is given by the prime ideal $`\{a\in\mathcal O_E:|\sigma_\tau(a)|_p<1\}`$. Form $`A_\tau\in\mathrm{GL}_n(\mathbb C_p)`$ by taking the $`w_\tau`$ component of the inverse matrix $`g^{-1}`$ and applying to every entry the chosen continuous extension $`E_{w_\tau}\to\mathbb C_p`$ of $`\sigma_\tau`$, that is, the extension $`\hat\sigma_\tau`$ of $`\sigma_\tau`$ to the finite adeles.

Let $`S_\kappa(A)`$ be the [Schur matrix](grh_schur_2.md) of the family $`A=(A_\tau)_\tau`$, with rows and columns indexed by $`I_{n,\kappa}`$. The [Weyl representation](grh_weyl_rep.md) matrix and the real-valued gauge $`\lVert\xi\rVert_{\iota_p,g}`$ are defined by

```math
\rho_{\kappa,e}(A)=\left(\prod_{\tau\in V_E^\infty}\det(A_\tau)^{e(\tau)}\right) S_\kappa(A),
```

```math
\lVert\xi\rVert_{\iota_p,g}=\max_{i\in I_{n,\kappa}}\left|\sum_{j\in I_{n,\kappa}} \rho_{\kappa,e}(A)_{ij}\,\iota_p(\xi(j))\right|_p.
```

The weights $`\kappa,e`$ are fixed and omitted from the notation. The determinant powers are integer powers of units. The maximum denotes the supremum norm of the resulting vector, with value $`0`$ when $`I_{n,\kappa}`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L81-L82)

```lean
/-- The gauge of ξ at g: the largest p-adic absolute value of a coordinate of g⁻¹·ι(ξ), where
g⁻¹ acts in weight (κ, e), at τ through its component at the prime induced by x ↦
ι(Φ_τ(x̄)). -/
def weylGauge (g : Gf E n) ξ := ‖weylRep κ e (fun τ ↦
  .map (adeleExtension (weightEmbedding ιₚ τ)) g⁻¹.1) *ᵥ ιₚ ∘ ξ‖
```
