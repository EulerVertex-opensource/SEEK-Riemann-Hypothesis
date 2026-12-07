---
type: lemma
title: "The weight representation for the standard Hermitian space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_space_2, grh_weyl_rep, grh_place_embedding, grh_weyl_index, grh_weight_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdSpace_weightRep_apply"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "105-107"
  statement_hash: "dc5fccf0be50"
  proof_hash: "6ca68fc16180"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_\tau:E\hookrightarrow\mathbb C`$ inducing each infinite place $`\tau\in V_E^\infty`$. Let $`c_E`$ denote the CM involution of $`E`$. Let $`n`$ be a finite index set, and let $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$. Write $`I=I_{n,\kappa}`$ for the finite [index set](../definitions/grh_weyl_index.md) of families of chosen standard fillings, one at each $`\tau`$, with row set $`n`$, column heights below $`|n|`$, and column multiplicities $`\kappa(\tau)`$. Let $`\rho^{I_n}_{\kappa,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) of the [standard space](../definitions/grh_std_space_2.md) $`I_n`$ and let $`\rho_{\kappa,e}`$ denote the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), the determinant-twisted Schur matrix map on $`\prod_{\tau\in V_E^\infty}\mathrm{GL}_n(\mathbb C)`$.

For every $`\gamma\in U(I_n)(E)=\{g\in\mathrm{GL}_n(E):g^*g=I_n\}`$, where $`I_n`$ is the identity matrix and $`*`$ is conjugate transpose using $`c_E`$, and every $`v:I\to\mathbb C`$, define $`B_\tau\in\mathrm{GL}_n(\mathbb C)`$ by applying the ring homomorphism $`\Phi_\tau\circ c_E`$ entrywise to $`\gamma`$. Then

```math
\rho^{I_n}_{\kappa,e}(\gamma)(v)=\rho_{\kappa,e}\bigl((B_\tau)_{\tau\in V_E^\infty}\bigr)v,
```

where the right-hand side uses ordinary matrix multiplication on the column vector $`v`$.

## Proof

By definition, $`\gamma`$ acts through $`\overline\rho_{\kappa,e}`$ on the archimedean components $`a_\tau`$ of its rational embedding, that is, by the matrix $`\rho_{\kappa,e}\bigl((\overline{a_\tau})_\tau\bigr)`$. For the standard space, $`a_\tau`$ is $`\Phi_\tau`$ applied entrywise to $`\gamma`$, and $`\overline{\Phi_\tau(\gamma_{ij})}=\Phi_\tau(c_E(\gamma_{ij}))`$ because complex embeddings intertwine $`c_E`$ with complex conjugation, so $`\overline{a_\tau}=B_\tau`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L105-L107)

```lean
lemma stdSpace_weightRep_apply : (stdSpace E n).weightRep κ e γ v =
  weylRep κ e (fun τ ↦ .map ((PlaceEmbedding.Φ τ).comp conj) γ) *ᵥ v :=
  congr(weylRep κ e $(by ext; simp [stdSpace_ratEmbed_apply, @starRingEnd_apply E]) *ᵥ v)
```
