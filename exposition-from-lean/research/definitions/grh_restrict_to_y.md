---
type: definition
title: "Normalized restriction of algebraic forms from $X_m$ to $Y_m$"
status: draft
depends_on: [grh_data_pi, grh_branch_exp, grh_branching, grh_border_u, grh_alg_form, grh_block_scalar, grh_init_index, grh_row_index, grh_data_kappa, grh_kept_columns, grh_last_entry, grh_last_index_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.restrictToY"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "93-101"
  statement_hash: "6027e2ee8163"
  proof_hash: "4c70a9331877"
uses_definitions: []
---

## Statement

For any parameter record $`P`$ and admissible data $`D\in\mathrm{Data}(P)`$, let $`m`$ be the number of theta lifts of $`D`$ and $`E`$ the CM field attached to $`D`$. Let $`X=X_m=\mathrm{Fin}(\max(n_m-1,0))\sqcup\{*\}`$, where $`n_m`$ is the rank at stage $`m`$ and $`\mathrm{Fin}(\max(n_m-1,0))`$ is the set of [initial basis indices](grh_init_index.md). Let $`Y=Y_m`$, obtained by taking the set $`I_Y`$ of [row indices](grh_row_index.md) and adjoining $`m`$ successive disjoint copies of $`\mathrm{Fin}(t)`$, where $`t`$ is the natural number $`5r`$ of $`D`$. Here $`\mathrm{Fin}(q)=\{0,\ldots,q-1\}`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$ and $`\Phi_\tau:E\hookrightarrow\mathbb C`$ for the chosen embedding over $`K`$ inducing $`\tau`$.

Let $`\kappa_X(\tau,h)=\kappa_\tau(h)`$ be the [number of columns of height](grh_data_kappa.md) $`h`$ at $`\tau`$, let $`\kappa'(h)`$ be the [number of columns that retain height](grh_kept_columns.md) $`h`$ under branching, and use the same [determinant exponent](grh_last_entry.md) $`e_m`$ on both sides. The target column multiplicities are

```math
\kappa_Y(\tau,h)=c_Y(\tau,h)=\kappa'(h)+\max\{\kappa_X(\tau,h+1)-\kappa'(h+1),0\}.
```

For a finite row set $`Z`$ and column multiplicities $`\lambda`$, write $`W(Z,\lambda)`$ for the complex coordinate space indexed by families of chosen standard tableaux, one at each infinite place, with row labels in $`Z`$, column heights $`h<|Z|`$, and multiplicities $`\lambda(\tau,h)`$. The space $`\mathcal A^{\mathrm{sm}}_{\lambda,e}(Z)`$ of [algebraic forms](grh_alg_form.md) consists of functions $`f:U(\mathbf 1_Z)(\mathbb A_{E,f})\to W(Z,\lambda)`$ with open right stabilizer $`\mathrm{Stab}_R(f)`$ and satisfying

```math
f(\gamma_f g)=\rho_{Z,\lambda,e}(\gamma)f(g)
\qquad\bigl(\gamma\in U(\mathbf 1_Z)(E),\ g\in U(\mathbf 1_Z)(\mathbb A_{E,f})\bigr).
```

Here $`U(\mathbf 1_Z)`$ is the unitary group for the identity matrix $`\mathbf 1_Z`$, $`\mathbb A_{E,f}`$ is the ring of finite adeles, and $`\gamma_f`$ is the finite adelic image of $`\gamma`$. The action $`\rho_{Z,\lambda,e}(\gamma)`$ is the Weyl matrix evaluated on the tuple $`(\Phi_\tau(\bar\gamma))_\tau`$, where the CM involution and the embeddings act entrywise. This matrix is the Schur matrix multiplied by the product of the determinants to the exponents $`e(\tau)`$.

Let $`A^{\mathrm{br}}`$ be the chosen integer [branching matrix](grh_branching.md) of $`D`$, with its entries viewed in $`\mathbb C`$. It acts by left multiplication on coordinate column vectors, with rows indexed by the tableaux families for $`(Y,\kappa_Y)`$ and columns by those for $`(X,\kappa_X)`$. For $`u\in U(\mathbf 1_Y)(\mathbb A_{E,f})`$, let $`\mathrm{diag}(u,1)\in U(\mathbf 1_X)(\mathbb A_{E,f})`$ be its image under the [block-diagonal embedding](grh_border_u.md): the block-diagonal matrix with blocks $`u`$ and $`1`$, reindexed along the bijection $`Y\sqcup\{*\}\simeq X`$ given by the [fixed bijection](grh_last_index_equiv.md) $`Y_m\simeq\{0,\ldots,n_m-2\}`$ and the identity on $`\{*\}`$. Let $`\pi\in\mathcal O_E`$ be the [chosen element](grh_data_pi.md) satisfying $`\pi\bar\pi=N`$, where $`N`$ is the chosen prime level of $`D`$, and put

```math
e^{\mathrm{br}}_\tau=e_m(\tau)+\sum_{1\le j<|X|}\max\{\kappa_X(\tau,j)-\kappa'(j),0\},
```

the [branching exponent](grh_branch_exp.md) at $`\tau`$. The sum is viewed as an integer. The complex-linear map

```math
\mathrm{Res}^{X_m}_{Y_m}:\mathcal A^{\mathrm{sm}}_{\kappa_X,e_m}(X)\longrightarrow\mathcal A^{\mathrm{sm}}_{\kappa_Y,e_m}(Y)
```

is defined for each $`f`$ in its source and each $`u\in U(\mathbf 1_Y)(\mathbb A_{E,f})`$ by

```math
\bigl(\mathrm{Res}^{X_m}_{Y_m}f\bigr)(u)=\left(\prod_{\tau\in V_E^\infty}\Phi_\tau(\bar\pi)^{-e^{\mathrm{br}}_\tau}\right)A^{\mathrm{br}}\,f(\mathrm{diag}(u,1)).
```

The powers are integer powers. Their bases are nonzero because $`N`$ is prime and $`\pi\bar\pi=N`$. That the image is an algebraic form uses continuity of the reindexed block embedding, so the preimage of $`\mathrm{Stab}_R(f)`$ is an open subgroup fixing the output on the right. For rational equivariance, [adjoining a one-dimensional identity block commutes with the finite adelic embedding](../assets/grh_block_emb_fin.md): the block embedding of the finite adelic image is the finite adelic image of the rational block matrix. The branching identity with last block $`1`$ then gives $`A^{\mathrm{br}}\rho_{X,\kappa_X,e_m}(\mathrm{diag}(\gamma,1))=\rho_{Y,\kappa_Y,e_m}(\gamma)A^{\mathrm{br}}`$, with the same reindexing understood.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L93-L101)

```lean
/-- The restriction of algebraic forms from X_m to Y_m: restrict to points diag(h,1), apply the
branching matrix, and multiply by ∏_τ τ(π̄)^{−n_τ}. -/
def restrictToY := (∏ τ, Φ τ (star ↑D.π) ^ (-D.branchExp τ)) •
  ((D.branching.1.map (↑)).mulVecLin.compLeft _ ∘ₗ .funLeft ℂ _ D.borderU).restrict (p :=
  AlgForm ..) (q := AlgForm ..) (id fun ψ ↦ .imp (((rightStab ψ).comap
  D.borderU).isOpen_mono (fun _ ↦ (by simp [· _])) <| ·.preimage ((U.isClosedEmbedding_mat
  isUnit_one).continuous_iff.2 (.matrix_reindex (by simp [U.sum]; fun_prop) ..))) fun k _ _ ↦ by
  simp [stdSpace_weightRep_apply]
  erw [block_embFin, k, stdSpace_weightRep_apply, mulVec_mulVec, D.branching.2.1 _ _ 1,
    Finset.prod_eq_one, one_smul] <;>
    simp [← ext_iff, PolyRep.blockScalar])
```
