---
type: lemma
title: "Projection of a finite Heisenberg translate of a fixed vector"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_comm, grh_fin_heis_op_proj_on, grh_map_proj_on, grh_mem_std_lattice_iff_psi0]
uses_definitions: [grh_proj_on, grh_fin_heis_op, grh_weil_data, grh_space_2, grh_std_lattice_2, grh_lattice_measure, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn_finHeisOp"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "149-152"
  statement_hash: "676dcdb23332"
  proof_hash: "fe60adf3bc6a"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ whose transported Gram matrix $`x^*Jx`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at each finite place, with $`J`$ embedded in the adeles. Write $`\mathcal S(V)`$ for its complex adelic Heisenberg model and $`\varrho_f(y)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) at $`y`$ on this model.

Let $`S\subseteq\Sigma_f`$ be a set of finite places of $`E`$, put $`D=S\cup\overline S`$, the conjugation closure of $`S`$, and let $`e_D`$ be the finite adele with component $`1`$ at the places in $`D`$ and $`0`$ elsewhere. Let $`P^S_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong average of $`\varrho_f(e_Dz)`$ over the standard lattice $`\widehat{\mathcal O}_E^{\,n}`$ with Haar measure normalized to give that lattice mass one. Let $`f\in\mathcal S(V)`$ and suppose $`P^S_Vf=f`$. Then for every $`y\in\mathbb A_{E,f}^{\,n}`$,
```math
P^S_V(\varrho_f(y)f)=\mathbf 1_{\Lambda_D}(y)\,\varrho_f(y)f,
```
where $`\mathbf 1_{\Lambda_D}`$ is the indicator of the integral box $`\Lambda_D`$: it is complex-valued and equals $`1`$ precisely when every coordinate of $`y`$ is integral at every place in $`D`$, and equals $`0`$ otherwise.

## Proof

Let $`M=\widehat{\mathcal O}_E^{\,n}`$ be the [standard lattice](../definitions/grh_std_lattice_2.md) and $`\mu_f`$ be the [additive Haar measure](../definitions/grh_lattice_measure.md) on $`\mathbb A_{E,f}^{\,n}`$ normalized by $`\mu_f(M)=1`$. For every $`z\in M`$, since $`P^S_Vf=f`$, [lattice-translation invariance](grh_fin_heis_op_proj_on.md) of $`P^S_V`$ gives $`\varrho_f(e_Dz)f=\varrho_f(e_Dz)(P^S_Vf)=P^S_Vf=f`$. Applying the [commutation relation](grh_fin_heis_op_comm.md) with the [additive character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$ and substituting $`\varrho_f(e_Dz)f=f`$ then gives

```math
\varrho_f(e_Dz)\bigl(\varrho_f(y)f\bigr)
=\psi_0\!\left(\sum_{i\in n}\overline{y_i}\,(e_Dz)_i\right)\varrho_f(y)\bigl(\varrho_f(e_Dz)f\bigr)
=\psi_0\!\left(\sum_{i\in n}\overline{(e_Dy)_i}\,z_i\right)\varrho_f(y)f,
```

where the last equality uses $`\overline{e_D}=e_D`$, which holds because $`D=S\cup\overline S`$ is closed under conjugation. Applying the [Bochner-integral formula](grh_map_proj_on.md) for $`P^S_V`$ to the identity continuous $`\mathbb C`$-linear map on $`\mathcal S(V)`$ and pulling the constant vector $`\varrho_f(y)f`$ out of the integral yields

```math
P^S_V\bigl(\varrho_f(y)f\bigr)
=\left(\int_M \psi_0\!\left(\sum_{i\in n}\overline{(e_Dy)_i}\,z_i\right)d\mu_f(z)\right)\varrho_f(y)f.
```

Because $`M`$ is an open subgroup of $`\mathbb A_{E,f}^{\,n}`$ with $`\mu_f(M)=1`$ and $`z\mapsto\psi_0\bigl(\sum_{i\in n}\overline{(e_Dy)_i}\,z_i\bigr)`$ is a continuous additive character $`\mathbb A_{E,f}^{\,n}\to\mathbb C^\times`$, Haar character orthogonality on $`M`$ shows that the integral equals $`\mu_f(M)=1`$ if $`\psi_0\bigl(\sum_{i\in n}\overline{(e_Dy)_i}\,z_i\bigr)=1`$ for all $`z\in M`$, and equals $`0`$ otherwise (if the character takes a value $`\neq 1`$ at some $`m\in M`$, translating $`z\mapsto m+z`$ multiplies the integral by that value and forces it to vanish).

For every $`z\in M`$, CM conjugation gives $`\sum_{i\in n}\overline{(e_Dy)_i}\,z_i=\overline{\sum_{i\in n}\overline{z_i}\,(e_Dy)_i}`$. Moreover, $`\psi_0(u)=\psi_f(\iota(j)\alpha\bar\alpha\,u)`$ satisfies $`\psi_0(\bar u)=\psi_0(-u)=\psi_0(u)^{-1}`$ for all $`u\in\mathbb A_{E,f}`$: indeed, $`\psi_f(\bar w)=\psi_f(w)`$ (since CM conjugation preserves $`\widehat{\mathcal O}_E`$ and $`\mathrm{Tr}_{E/\mathbb Q}`$), while $`\bar j=-j`$ and $`\overline{\alpha\bar\alpha}=\alpha\bar\alpha`$ imply $`\overline{\iota(j)\alpha\bar\alpha\,(-u)}=\iota(j)\alpha\bar\alpha\,\bar u`$. Hence $`\psi_0\bigl(\sum_{i\in n}\overline{(e_Dy)_i}\,z_i\bigr)=1`$ for all $`z\in M`$ if and only if $`\psi_0\bigl(\sum_{i\in n}\overline{z_i}\,(e_Dy)_i\bigr)=1`$ for all $`z\in M`$. By [self-duality of the standard finite adelic lattice](grh_mem_std_lattice_iff_psi0.md) applied to $`e_Dy\in\mathbb A_{E,f}^{\,n}`$, this holds if and only if $`e_Dy\in M`$. Since $`e_D`$ has component $`1`$ at every place in $`D`$ and $`0`$ elsewhere, $`e_Dy\in\widehat{\mathcal O}_E^{\,n}`$ holds precisely when every coordinate of $`y`$ is integral at every place in $`D`$, that is, $`y\in\Lambda_D`$. Therefore the scalar integral equals $`\mathbf 1_{\Lambda_D}(y)`$, giving the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L149-L152)

```lean
lemma projOn_finHeisOp y : V.projOn S (V.finHeisOp y f) =
  boxIndicator n S.conjClosure y • V.finHeisOp y f := by
  erw [boxIndicator, ← integral_psi₀_stdLattice, ← integral_smul_const, ← h]
  exact V.map_projOn 1 (by simp +contextual [finHeisOp_comm, finHeisOp_projOn])
```
