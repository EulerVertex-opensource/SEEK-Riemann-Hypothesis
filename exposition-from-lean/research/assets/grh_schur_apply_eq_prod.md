---
type: lemma
title: "Factorization of Schur matrix entries over the places"
status: draft
source:
  kind: note
depends_on: [grh_schur_eq_of_expansion, grh_sum_schur_smul_nabla_basis]
uses_definitions: [grh_schur_2, grh_nabla_basis, grh_row_subst, grh_weyl_index_fam, grh_schur_det_exp, grh_det_pow_2, grh_fits_ranks, grh_tableau_poly, grh_row_pos]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_apply_eq_prod"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "174-177"
  statement_hash: "6ae87e2c425c"
  proof_hash: "10a6aed20ad2"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n_\tau`$ and $`n'_\tau`$ be finite row sets for each $`\tau\in\Phi`$. Let $`\kappa=(\kappa_\tau)_{\tau\in\Phi}`$, where $`\kappa_\tau\colon\mathbb N\to\mathbb N`$. Assume that for every $`\tau`$ one has $`|n_\tau|\le |n'_\tau|`$ and that $`\kappa_\tau(h)=0`$ for every $`h\in\mathbb N`$ with $`|n_\tau|< h<|n'_\tau|`$.

For every family $`z=(z_\tau)_{\tau\in\Phi}`$ of matrices over $`R`$ with rows indexed by $`n'_\tau`$ and columns by $`n_\tau`$, every $`i\in I_{n',\kappa}`$, and every $`j\in I_{n,\kappa}`$, the [Schur matrices](../definitions/grh_schur_2.md) satisfy

```math
\bigl(S_\kappa(z)\bigr)_{i,j}
=\prod_{\tau\in\Phi}\bigl(S_{\kappa_\tau}(z_\tau)\bigr)_{i_\tau,j_\tau}.
```

Here $`I_{n,\kappa}=\prod_\tau\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)`$ is the [index set of families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md): the product over $`\tau`$ of the chosen standard filling sets for row set $`n_\tau`$, heights $`0\le h<|n_\tau|`$, and $`\kappa_\tau(h)`$ columns of height $`h`$. The convention for $`n'`$ is the same with $`n'_\tau`$ in place of $`n_\tau`$. On the right, each Schur matrix $`S_{\kappa_\tau}(z_\tau)`$ is formed by taking the place set to be a singleton and using the indicated local data at its unique place, with the same [fixed numbering of rows](../definitions/grh_row_pos.md) $`\mathrm{num}_\tau`$ of $`n_\tau`$ (chosen once and for all for the finite set $`n_\tau`$) as in the global block at $`\tau`$. The empty product is $`1`$.

## Proof

Define the $`I_{n',\kappa}\times I_{n,\kappa}`$ matrix $`M`$ over $`R`$ by $`M_{i,j}=\prod_{\tau\in\Phi}\bigl(S_{\kappa_\tau}(z_\tau)\bigr)_{i_\tau,j_\tau}`$. By [identification of the Schur matrix from row expansions](grh_schur_eq_of_expansion.md), to prove $`S_\kappa(z)=M`$ (and hence equality of their $`(i,j)`$ entries) it suffices to show that for every $`i\in I_{n',\kappa}`$,

```math
\sum_{j\in I_{n,\kappa}} M_{i,j}\,b_j^{R,n,\kappa}\,\Delta_n^{e^{\mathrm{sch}}} = b_i^{R,n',\kappa}(zY)
```

in the global polynomial ring $`P_n=R\bigl[y_{(\sigma,a),c}:\sigma\in\Phi,\ a\in n_\sigma,\ c\in\mathbb N\bigr]`$, where $`P_{n'}=R\bigl[y'_{(\sigma,b),c}:\sigma\in\Phi,\ b\in n'_\sigma,\ c\in\mathbb N\bigr]`$ denotes the corresponding ring for $`n'`$.

Fix $`i\in I_{n',\kappa}`$ and $`\tau\in\Phi`$, and consider the singleton place set $`\{*\}`$ with row sets $`n_\tau`$ and $`n'_\tau`$, multiplicity function $`\kappa_\tau`$, and matrix $`z_\tau`$ at its unique place $`*`$. By the assumed [rank compatibility](../definitions/grh_fits_ranks.md) at $`\tau`$, we have $`|n_\tau|\le|n'_\tau|`$ and $`\kappa_\tau(h)=0`$ whenever $`|n_\tau|< h<|n'_\tau|`$, so the rank-compatibility hypothesis holds for this singleton datum, and its [Schur determinant exponent](../definitions/grh_schur_det_exp.md) at $`*`$ equals the global exponent $`e^{\mathrm{sch}}_\tau`$. Evaluation at $`*`$ identifies the one-place index set of families of chosen standard tableaux for $`(n_\tau,\kappa_\tau)`$ bijectively with $`\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)`$; for $`u\in\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)`$ write $`\tilde u`$ for the one-place family with value $`u`$, write $`\tilde\imath_\tau`$ analogously for $`i_\tau`$, and write $`\bigl(S_{\kappa_\tau}(z_\tau)\bigr)_{i_\tau,u}`$ for the $`(\tilde\imath_\tau,\tilde u)`$ entry of the one-place Schur matrix. Applying the [Schur matrix expansion of a basis polynomial after row substitution](grh_sum_schur_smul_nabla_basis.md) to this singleton datum and $`\tilde\imath_\tau`$, and reindexing the sum along $`u\mapsto\tilde u`$, gives in $`P_{n_\tau}^{\mathrm{loc}}=R\bigl[y^{\mathrm{loc}}_{(*,a),c}:a\in n_\tau,\ c\in\mathbb N\bigr]`$ the identity

```math
\sum_{u\in\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)} \bigl(S_{\kappa_\tau}(z_\tau)\bigr)_{i_\tau,u}\,\Delta_u^{\iota_*}\,\bigl(\det Y_\tau^{\mathrm{loc}}\bigr)^{e^{\mathrm{sch}}_\tau}
= \bigl(\Delta_{i_\tau}^{\iota'_*}\bigr)(z_\tau Y^{\mathrm{loc}}).
```

Here $`\Delta_u^{\iota_*}`$ is the [tableau polynomial](../definitions/grh_tableau_poly.md) of $`u`$ for the map $`\iota_*\colon a\mapsto(*,a)`$ (which equals the one-place [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) of $`\tilde u`$), $`\Delta_{i_\tau}^{\iota'_*}`$ is the analogous polynomial in $`P_{n'_\tau}^{\mathrm{loc}}=R\bigl[y^{\prime\,\mathrm{loc}}_{(*,b),c}:b\in n'_\tau,\ c\in\mathbb N\bigr]`$, the matrix $`Y_\tau^{\mathrm{loc}}=\bigl[y^{\mathrm{loc}}_{(*,\mathrm{num}_\tau^{-1}(r)),c}\bigr]_{0\le r,c<|n_\tau|}`$ uses the [fixed numbering](../definitions/grh_row_pos.md) $`\mathrm{num}_\tau`$ of $`n_\tau`$ (so $`(\det Y_\tau^{\mathrm{loc}})^{e^{\mathrm{sch}}_\tau}`$ is the one-place [block determinant power](../definitions/grh_det_pow_2.md)), and the right-hand side is the image of $`\Delta_{i_\tau}^{\iota'_*}`$ under the one-place [row substitution](../definitions/grh_row_subst.md) $`y^{\prime\,\mathrm{loc}}_{(*,b),c}\mapsto\sum_{a\in n_\tau}z_\tau(b,a)\,y^{\mathrm{loc}}_{(*,a),c}`$.

Transport this identity into $`P_n`$ via the variable-renaming $`R`$-algebra homomorphism $`\rho_\tau\colon P_{n_\tau}^{\mathrm{loc}}\to P_n`$ sending $`y^{\mathrm{loc}}_{(*,a),c}\mapsto y_{(\tau,a),c}`$, and let $`\rho'_\tau\colon P_{n'_\tau}^{\mathrm{loc}}\to P_{n'}`$ similarly send $`y^{\prime\,\mathrm{loc}}_{(*,b),c}\mapsto y'_{(\tau,b),c}`$. Write $`\iota_\tau\colon a\mapsto(\tau,a)`$ and $`\iota'_\tau\colon b\mapsto(\tau,b)`$ for the block inclusions. Because $`\rho_\tau`$ and $`\rho'_\tau`$ are ring homomorphisms, they preserve products, powers, and determinants: $`\rho_\tau(\Delta_u^{\iota_*})=\Delta_u^{\iota_\tau}`$ and $`\rho'_\tau(\Delta_{i_\tau}^{\iota'_*})=\Delta_{i_\tau}^{\iota'_\tau}`$. Moreover, because the singleton construction reuses the finite set $`n_\tau`$ and therefore the same [fixed numbering](../definitions/grh_row_pos.md) $`\mathrm{num}_\tau`$ as the global block at $`\tau`$, applying $`\rho_\tau`$ entrywise sends $`Y_\tau^{\mathrm{loc}}`$ to the global block matrix $`Y_\tau=\bigl[y_{(\tau,\mathrm{num}_\tau^{-1}(r)),c}\bigr]_{0\le r,c<|n_\tau|}`$, whence $`\rho_\tau\bigl((\det Y_\tau^{\mathrm{loc}})^{e^{\mathrm{sch}}_\tau}\bigr)=(\det Y_\tau)^{e^{\mathrm{sch}}_\tau}`$. On every generator $`y^{\prime\,\mathrm{loc}}_{(*,b),c}`$ of $`P_{n'_\tau}^{\mathrm{loc}}`$, the one-place row substitution followed by $`\rho_\tau`$ yields

```math
\rho_\tau\!\left(\sum_{a\in n_\tau} z_\tau(b,a)\,y^{\mathrm{loc}}_{(*,a),c}\right)
= \sum_{a\in n_\tau} z_\tau(b,a)\,y_{(\tau,a),c}
= \bigl(\rho'_\tau(y^{\prime\,\mathrm{loc}}_{(*,b),c})\bigr)(zY),
```

so this composite agrees with $`\rho'_\tau`$ followed by the global row substitution $`f\mapsto f(zY)`$ as $`R`$-algebra homomorphisms $`P_{n'_\tau}^{\mathrm{loc}}\to P_n`$. Applying $`\rho_\tau`$ to the local expansion thus yields

```math
\sum_{u\in\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)} \bigl(S_{\kappa_\tau}(z_\tau)\bigr)_{i_\tau,u}\,\Delta_u^{\iota_\tau}\,(\det Y_\tau)^{e^{\mathrm{sch}}_\tau}
= \bigl(\Delta_{i_\tau}^{\iota'_\tau}\bigr)(zY).
```

Multiplying these identities over all $`\tau\in\Phi`$, the right-hand side equals $`\bigl(\prod_{\tau\in\Phi}\Delta_{i_\tau}^{\iota'_\tau}\bigr)(zY)=b_i^{R,n',\kappa}(zY)`$ because the global row substitution is an $`R`$-algebra homomorphism and $`b_i^{R,n',\kappa}=\prod_{\tau\in\Phi}\Delta_{i_\tau}^{\iota'_\tau}`$ by definition of the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md). On the left-hand side, expanding the product over $`\tau\in\Phi`$ of sums over $`\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)`$ by distributivity gives a sum indexed by $`I_{n,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)`$ (including when $`\Phi=\varnothing`$, where empty products are $`1`$ and $`I_{n,\kappa}`$ is a singleton):

```math
\prod_{\tau\in\Phi}\sum_{u\in\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)} \bigl(S_{\kappa_\tau}(z_\tau)\bigr)_{i_\tau,u}\,\Delta_u^{\iota_\tau}\,(\det Y_\tau)^{e^{\mathrm{sch}}_\tau}
= \sum_{j\in I_{n,\kappa}} \left(\prod_{\tau\in\Phi}\bigl(S_{\kappa_\tau}(z_\tau)\bigr)_{i_\tau,j_\tau}\right)\!\left(\prod_{\tau\in\Phi}\Delta_{j_\tau}^{\iota_\tau}\right)\!\left(\prod_{\tau\in\Phi}(\det Y_\tau)^{e^{\mathrm{sch}}_\tau}\right).
```

By definition, the three factors in each summand are $`M_{i,j}`$, $`b_j^{R,n,\kappa}`$, and the global [product of powers of block determinants](../definitions/grh_det_pow_2.md) $`\Delta_n^{e^{\mathrm{sch}}}`$, respectively. Hence $`\sum_{j\in I_{n,\kappa}} M_{i,j}\,b_j^{R,n,\kappa}\,\Delta_n^{e^{\mathrm{sch}}}=b_i^{R,n',\kappa}(zY)`$ for every $`i\in I_{n',\kappa}`$, so [identification of the Schur matrix from row expansions](grh_schur_eq_of_expansion.md) gives $`S_\kappa(z)=M`$, and comparing $`(i,j)`$ entries completes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L174-L177)

```lean
/-- If the sizes fit κ (`FitsRanks`), the (i,j) entry of S_κ(z) is the product over places τ of
the (i_τ, j_τ) entries of the one-place Schur matrices S_{κ_τ}(z_τ). -/
lemma schur_apply_eq_prod j : schur κ z i j = ∏ τ, schur (fun () ↦ κ τ) (fun _ ↦ z τ) (fun _ ↦ i τ)
    fun _ ↦ j τ := congrFun₂ (schur_eq_of_expansion fun i ↦ by simpa [nablaBasis, rowSubst, -C_mul']
  using! (congr(∏ τ, rename (·.map (mk τ ·.2) id) $(((piUnique _).symm.sum_comp _).trans
                 (sum_schur_smul_nablaBasis (const Unit (h τ)) (fun _ ↦ z τ) fun _ ↦ i τ))))) ..
```
