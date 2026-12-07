---
type: lemma
title: "Finite stage cuts with covering multiplicities dividing powers of the level norm"
status: draft
source:
  kind: note
depends_on: [grh_filling_fits, grh_column_level_zero_eq_comap, grh_level_of_le_kf, grh_kf_le_local_level, grh_exists_cut_cover_multiplicity_dvd, grh_spans_lattice_grading_y, grh_pi_idele_spec, grh_level_norm_mem_and_not_mem_of_mem_q, grh_mem_level_of, grh_gap_has_near_lines_of_unfold_stage_ne_zero, grh_gap_exists_mem_bessel_fin, grh_level_y_le_chosen_level, grh_mem_kf_iff, grh_mem_std_principal_level_iff, grh_rat_coord_matrix_incl_x, grh_snd_mem_bessel_fin, grh_gram_x_fin]
uses_definitions: [grh_grading_y, grh_column_level, grh_level_y, grh_local_level, grh_chosen_level, grh_ramified_columns, grh_unfold_stage, grh_cover_multiplicity, lib_unitary_group_hermitian_adelic, grh_component_on, grh_parameters_2, grh_data_2, grh_signs_y, grh_space_y, grh_bessel_fin, grh_incl_x_fin, grh_data_tame_char, grh_column, grh_filling, grh_incl_h_fin, grh_column_coords, grh_pi_idele, grh_idele_a, grh_lattice_scale, grh_stably_unram, grh_is_level_2, grh_kf, grh_rat_bessel, grh_filling_h]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_stage_cut"
  module: "New.Seesaw.SeesawTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/SeesawTheorem.lean"
  lines: "39-75"
  statement_hash: "03a106bfe835"
  proof_hash: "991dc6f8c2a0"
---

## Statement

Let $`P`$ be any [parameter record](../definitions/grh_parameters_2.md) and $`D`$ any [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`k\in\mathbb N`$ satisfy $`k\le 2\varrho+1`$, where $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$ and $`m`$ is the number of theta lifts of $`D`$. Let $`E`$ be the CM field of $`D`$, and let $`X_j`$ and $`I_j`$ be the finite basis index sets at stage $`j`$, with $`I_j`$ the index set of $`Y_j`$. Set $`G_j=G_f(E,I_j)`$, the finite adelic unitary group of the identity form on $`I_j`$. Let $`K_{f,j}=K_f(E,I_j)`$ be its standard lattice stabilizer, and let $`G_{\infty,j}`$ be the product over the infinite places of $`E`$ of the complex unitary group for the diagonal form with signs $`\epsilon_{Y_j}`$ (the [signs on the basis indices](../definitions/grh_signs_y.md) of $`Y_j`$). Use the [chosen grading](../definitions/grh_grading_y.md) $`\mathcal Y=\mathcal Y_k`$ of the [chosen space](../definitions/grh_space_y.md) $`Y_k`$, with summand $`X_k`$, parameter $`N`$ (the chosen level prime of $`D`$) viewed in $`E`$, and string length $`2\varrho+1-k`$. Write $`B_{\mathcal Y,f}`$ for its [finite Bessel subgroup](../definitions/grh_bessel_fin.md) and $`i_{\mathcal Y,f}:G_f(E,X_k)\to G_k`$ for the [inclusion on the finite adelic groups](../definitions/grh_incl_x_fin.md). Write $`K_{\mathrm{chosen}}\le G_0`$ for the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md), the subgroup of $`K_{f,0}`$ whose reductions at the chosen places over $`g_0,g_1`$ are the identity.

There exists an open subgroup $`A\le K_{f,k}`$ such that $`K^{\mathrm{col}}_k\subseteq i_{\mathcal Y,f}^{-1}(A)`$, where $`K^{\mathrm{col}}_k`$ is the [column congruence subgroup](../definitions/grh_column_level.md), and the following holds. For every [tame character](../definitions/grh_data_tame_char.md) $`\vartheta`$ of $`D`$ with place set $`Q`$, put $`n=\prod_{w\in Q}\mathrm Nw\in\mathbb N`$, where $`\mathrm Nw=|\mathcal O_E/w|`$ and the empty product is $`1`$. Let $`J=K^Y_{\vartheta,k}`$ be the [congruence level](../definitions/grh_level_y.md), the subgroup of $`K_{f,k}`$ with identity reduction at the chosen places over $`g_0,g_1`$ and at the places in $`Q`$. There exists a finite subset $`T\subseteq G_k/J`$, where $`[x]=xJ`$, with these properties.

1. For every $`p\in B_{\mathcal Y,f}\cap A`$ and every $`t\in G_k/J`$, one has $`t\in T`$ if and only if $`pt\in T`$ under the left action.
2. For every $`x\in G_k`$ with $`[x]\in T`$, its local component $`x_w`$ belongs to $`\mathrm{GL}_{I_k}(\mathcal O_{E_w})`$ at every finite place $`w`$ whose prime ideal does not contain the image of $`n`$ in $`\mathcal O_E`$. If $`k=0`$, then also $`x\in K_{\mathrm{chosen}}`$.
3. For every $`x\in G_k`$, suppose that $`[x]\in T`$, or that there exist a column $`\phi`$ in the [space of level-invariant columns](../definitions/grh_column.md) $`\mathcal C_D`$ belonging to the [ramified column subspace](../definitions/grh_ramified_columns.md) $`\mathcal C_{\mathrm{ram}}`$, families $`\xi\in\prod_{j\in\mathbb N}G_{\infty,j}`$ and $`y\in\prod_{j\in\mathbb N}G_j`$, and $`g\in G_{\infty,k}`$ such that

   $`\displaystyle F^{\mathrm{unf}}_{k,\mathcal Y}(g,x)\ne 0 \quad\text{and}\quad y_0\in K_{\mathrm{chosen}},`$

   where $`F^{\mathrm{unf}}_{k,\mathcal Y}`$ is the [unfolded function](../definitions/grh_unfold_stage.md) for $`\vartheta,\phi,\xi,y`$. Here the stage function uses $`k\le 2\varrho+2`$ induced by the given stage bound. Then there exists $`j\in\mathbb N`$ such that $`\mathrm{mult}_{B_{\mathcal Y,f},A}(T,[x])\mid n^j`$, where $`\mathrm{mult}`$ is the [cover multiplicity](../definitions/grh_cover_multiplicity.md). The multiplicity counts the cosets $`r(B_{\mathcal Y,f}\cap A)`$ with $`r\in B_{\mathcal Y,f}`$ and $`[x]\in rT`$, with value zero if this set of cosets is infinite.

## Proof

For fixed $`\vartheta`$ write $`W(x)`$ for the existential condition in property 3. Let $`U`$ be the subgroup of $`G_k`$ of elements integral at each finite place whose prime ideal does not contain $`n`$, intersected with $`K_{\mathrm{chosen}}`$ when $`k=0`$. Here local integrality means membership in $`K_w=\mathrm{GL}_{I_k}(\mathcal O_{E_w})`$. The group $`J`$ is a level, since its defining reductions are indexed by a finite family of places.

Apply [the existence of a finite stable coset set with covering multiplicities dividing powers](grh_exists_cut_cover_multiplicity_dvd.md) of $`q`$ in the following form. Given levels $`J\le A`$, a subgroup $`U`$ containing $`A`$, and a compact set $`C\subseteq G_k`$, it gives the three properties of $`T`$ if every $`x\in C`$ lies in $`U`$ and has an exponent $`e\in\mathbb N`$ satisfying

```math
(xux^{-1})^{n^e}\in A\qquad\text{for every }u\in J,
```

and every $`x`$ satisfying $`W(x)`$ admits $`r\in B_{\mathcal Y,f}`$ with $`rx\in C`$. The second conclusion of that lemma gives membership in $`U`$ for every representative of a coset in $`T`$.

If $`k=0`$, take $`A=K_{\mathrm{chosen}}`$, a level because the family of chosen places is finite. To verify the column-level inclusion, let $`a\in K^{\mathrm{col}}_0`$ and let $`\mathrm{filling}(D)`$ be the [filling datum](../definitions/grh_filling.md) of $`D`$. By [the description of the stage-zero column level as a pullback](grh_column_level_zero_eq_comap.md), the image $`h(a)`$ of $`a`$ under the [finite adelic inclusion of the unitary group](../definitions/grh_incl_h_fin.md) of $`X_0`$ in the lattice basis lies in the principal congruence level of the filling datum. By [the stage-zero fitting datum](grh_filling_fits.md) and the definition of the finite frame change $`\mathrm{fr}_f`$, we have $`\mathrm{fr}_f(t)=h(\eta)^{-1}(B^{\mathrm{lat}})^{-1}x_f(Y_0)tx_f(Y_0)^{-1}B^{\mathrm{lat}}h(\eta)`$ with $`\eta`$ central in $`G_f(E,X_0)`$; for $`t=i_{\mathcal Y,f}(a)`$, the conjugate $`x_f(Y_0)tx_f(Y_0)^{-1}`$ is the block-diagonal embedding of $`a`$, whose conjugate by $`B^{\mathrm{lat}}`$ is $`h(a)`$, so $`\mathrm{fr}_f`$ carries $`i_{\mathcal Y,f}(a)`$ to $`h(\eta)^{-1}h(a)h(\eta)=h(a)`$. By the [principal-level criterion for the finite frame change](grh_mem_std_principal_level_iff.md) for this fitting datum, $`i_{\mathcal Y,f}(a)`$ belongs to the standard principal level $`K^{\mathrm{std}}_{\mathrm{filling}(D)}`$, which is $`K_{\mathrm{chosen}}`$ in these coordinates. Both are the identity-reduction level at the chosen places of the filling data.

For every $`\vartheta`$ we have $`J\le A`$ by [the inclusion of the level](grh_level_y_le_chosen_level.md) for $`Y_j`$ in the chosen level and $`A\le U`$ because $`A\le K_{f,0}`$, hence its elements are integral at every finite place. Take $`C=A`$, which is compact because an open subgroup of the standard compact level is compact. Conjugation by any $`x\in C`$ sends $`J`$ into $`A`$, so $`e=0`$ works. If $`W(x)`$ holds, the defining zero-stage equation for the unfolded function identifies its nonzero value at $`(g,x)`$ with the Poincaré series of the [Bessel coordinates](../definitions/grh_column_coords.md) $`\mathrm{coord}_D(\phi)`$ over the rational Bessel subgroup. Since the series is nonzero at $`(g,x)`$, some class $`d`$, Bessel coordinate $`i`$, and element $`\gamma`$ of the [rational Bessel subgroup](../definitions/grh_rat_bessel.md) give a nonzero cut Bessel function at $`\gamma(g,x)`$. Write $`a_d`$ for the chosen representative of $`d`$, $`h_d=h(a_d)`$ for its [image in the lattice basis](../definitions/grh_filling_h.md), and $`\eta`$ for the twist of the [stage-zero fitting datum](grh_filling_fits.md). The support condition of this term gives
```math
b\gamma_f x\in K^{\mathrm{std}}_{\mathrm{filling}(D)}=C,\qquad
b=\mathrm{fr}_f^{-1}\bigl(h_d^{-1}h(\eta)\bigr).
```
Since $`a_d,\eta\in G_f(E,X_0)`$ and $`h`$ is a homomorphism, the frame compatibility above gives $`b=i_{\mathcal Y,f}(a_d^{-1}\eta)`$. Apply the [rational-coordinate block formula](grh_rat_coord_matrix_incl_x.md) to the definite adelic element $`(1,a_d^{-1}\eta)`$. Its image under the definite-factor inclusion acts only on $`X_0`$ and fixes every string vector, so it satisfies the Bessel entry conditions. The element $`\gamma`$ also belongs to the adelic Bessel subgroup by its rational Bessel membership. The [finite-component lemma](grh_snd_mem_bessel_fin.md) therefore puts both $`b`$ and $`\gamma_f`$ in $`B_{\mathcal Y,f}`$. Their product $`r=b\gamma_f`$ is the required multiplier. The cut lemma now gives $`T`$.

Suppose $`k>0`$. Take $`A=K_{f,k}`$, which is a level, independent of $`\vartheta`$. Write $`s=2\varrho+1-k`$, $`\Sigma=\{0,\ldots,s-1\}`$ (empty for $`s=0`$), $`\sigma_k\colon X_k\sqcup\Sigma\xrightarrow{\sim}I_k`$ for the index bijection of $`\mathcal Y`$, and $`x_f=x_f(Y_k)`$ for the finite adelic frame of $`Y_k`$. Let $`e`$ be the distinguished last index of $`X_k`$, and let $`\pi\in\mathbb A_{E,f}^\times`$ be the [principal finite idele](../definitions/grh_pi_idele.md) of the chosen algebraic integer $`\pi`$.

To verify $`K^{\mathrm{col}}_k\subseteq i_{\mathcal Y,f}^{-1}(A)`$, fix $`a\in K^{\mathrm{col}}_k`$ and set $`h=i_{\mathcal Y,f}(a)\in G_k`$. Because $`K^{\mathrm{col}}_k`$ is a subgroup of $`G_f(E,X_k)`$, both $`a`$ and $`a^{-1}`$ belong to $`\mathrm{GL}_{X_k}(\widehat{\mathcal O}_E)`$ and satisfy the last-row congruence modulo $`\widehat{\mathcal O}_E\pi`$:

```math
a_{e,j}-\delta_{e,j}\in\widehat{\mathcal O}_E\pi
\qquad\text{and}\qquad
(a^{-1})_{e,j}-\delta_{e,j}\in\widehat{\mathcal O}_E\pi
\qquad(j\in X_k).
```

Since $`a\in G_f(E,X_k)`$ is unitary for the identity form, $`a^{-1}=a^*`$, so $`(a^{-1})_{e,i}=\overline{a_{i,e}}`$. Applying CM conjugation (which preserves $`\widehat{\mathcal O}_E`$) to $`(a^{-1})_{e,i}-\delta_{e,i}\in\widehat{\mathcal O}_E\pi`$ gives the last-column congruence

```math
a_{i,e}-\delta_{i,e}\in\widehat{\mathcal O}_E\bar\pi\qquad(i\in X_k).
```

In particular, both $`\pi^{-1}(a_{e,e}-1)`$ and $`\bar\pi^{-1}(a_{e,e}-1)`$ lie in $`\widehat{\mathcal O}_E`$. By [the split squarefree property of the principal finite idele](grh_pi_idele_spec.md), $`\pi\bar\pi=N`$ in $`\mathbb A_{E,f}`$, and at every finite place $`w`$ we have $`v_w(\pi_w)=1`$ unless $`w\in\mathcal P_\pi`$, in which case $`\bar w\notin\mathcal P_\pi`$ and hence $`v_w(\bar\pi_w)=v_{\bar w}(\pi_{\bar w})=1`$ (as CM conjugation induces an isometric isomorphism $`E_{\bar w}\xrightarrow{\sim}E_w`$). Thus at every finite place $`w`$, at least one of $`\pi_w`$ and $`\bar\pi_w`$ has valuation $`1`$, so

```math
v_w\bigl((\pi\bar\pi)^{-1}(a_{e,e}-1)\bigr)=
\begin{cases}
v_w\bigl(\pi^{-1}(a_{e,e}-1)\bigr)\le 1 & \text{if }v_w(\bar\pi_w)=1,\\
v_w\bigl(\bar\pi^{-1}(a_{e,e}-1)\bigr)\le 1 & \text{if }v_w(\pi_w)=1.
\end{cases}
```

Hence $`(\pi\bar\pi)^{-1}(a_{e,e}-1)=N^{-1}(a_{e,e}-1)\in\widehat{\mathcal O}_E`$.

Now let $`D_{\mathcal Y}(a)`$ be $`\mathrm{diag}(a,I_s)`$ reindexed by $`\sigma_k`$, so $`h=x_f^{-1}D_{\mathcal Y}(a)x_f`$ by definition of $`i_{\mathcal Y,f}`$. By [the finite adelic Gram identity](grh_gram_x_fin.md), $`x_f^*J_fx_f=I_{I_k}`$, where $`J_f`$ is the Gram matrix $`J_{\sigma_k,N}`$ of $`Y_k`$ embedded in $`\mathbb A_{E,f}`$; thus $`x_f^{-1}=x_f^*J_f`$. Since $`J_{\sigma_k,N}`$ has identity block $`I_{X_k}`$ on $`X_k`$ and zero mixed blocks, and $`D_{\mathcal Y}(a)-I_{I_k}`$ is $`\mathrm{diag}(a-I_{X_k},0)`$ reindexed by $`\sigma_k`$, we have $`J_f(D_{\mathcal Y}(a)-I_{I_k})=D_{\mathcal Y}(a)-I_{I_k}`$, and therefore

```math
h-I_{I_k}=x_f^{-1}\bigl(D_{\mathcal Y}(a)-I_{I_k}\bigr)x_f=x_f^*\bigl(D_{\mathcal Y}(a)-I_{I_k}\bigr)x_f.
```

By [the grading](grh_spans_lattice_grading_y.md) of $`Y_k`$ spans the lattice of its finite adelic frame, $`x_f=B_kK`$ for some $`K\in\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$, where $`B_k`$ in $`\sigma_k`$-reindexed coordinates is block lower triangular with upper-left $`X_k\times X_k`$ block $`D_k`$ equal to $`I_{X_k}`$ if $`s`$ is even, and $`\mathrm{diag}(1,\ldots,1,\bar\pi^{-1})`$ (with $`\bar\pi^{-1}`$ at $`e`$) if $`s`$ is odd. Because $`D_{\mathcal Y}(a)-I_{I_k}`$ vanishes outside the $`X_k\times X_k`$ block, the lower blocks of $`B_k`$ drop out of the product: in $`\sigma_k`$-reindexed coordinates,

```math
B_k^*\bigl(D_{\mathcal Y}(a)-I_{I_k}\bigr)B_k=\mathrm{diag}\!\bigl(D_k^*(a-I_{X_k})D_k,\,0\bigr).
```

If $`s`$ is even, $`D_k^*(a-I_{X_k})D_k=a-I_{X_k}`$ has entries in $`\widehat{\mathcal O}_E`$ because $`a\in\mathrm{GL}_{X_k}(\widehat{\mathcal O}_E)`$. If $`s`$ is odd, $`D_k^*=\mathrm{diag}(1,\ldots,1,\pi^{-1})`$, so the $`(i,j)`$ entry of $`D_k^*(a-I_{X_k})D_k`$ is $`a_{i,j}-\delta_{i,j}`$ ($`i,j\ne e`$), $`\pi^{-1}a_{e,j}`$ ($`i=e,j\ne e`$), $`\bar\pi^{-1}a_{i,e}`$ ($`i\ne e,j=e`$), or $`(\pi\bar\pi)^{-1}(a_{e,e}-1)`$ ($`i=j=e`$), all of which lie in $`\widehat{\mathcal O}_E`$ by the congruences and divisibility proved above. Since $`K\in\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$ and CM conjugation preserves $`\widehat{\mathcal O}_E`$, both $`K`$ and $`K^*`$ have entries in $`\widehat{\mathcal O}_E`$, and hence $`h=K^*B_k^*(D_{\mathcal Y}(a)-I_{I_k})B_kK+I_{I_k}`$ has all entries in $`\widehat{\mathcal O}_E`$. Because $`h\in G_k`$ satisfies $`h^*h=I_{I_k}`$, its inverse $`h^{-1}=h^*`$ also has all entries in $`\widehat{\mathcal O}_E`$, so $`h\in G_k\cap\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)=K_{f,k}=A`$.

Fix $`\vartheta`$ from now on. We have $`J\le A`$ by [the inclusion of a level subgroup attached to finite places](grh_level_of_le_kf.md) in $`K_f`$, and $`A\le U`$ by [the inclusion of the maximal integral subgroup in every local-level subgroup](grh_kf_le_local_level.md).

Write $`Q^{\pm}=Q\cup\overline Q`$, where the bar denotes complex conjugation of places, and let $`-\mathrm{ord}_w`$ denote the logarithmic valuation at $`w`$, the negative of the normalized additive valuation. Order $`I_k`$ by the flag order $`o(\sigma_k(i))=4i+1`$ for $`i\in\Sigma`$ and $`o(\sigma_k(t))=2s`$ for $`t\in X_k`$, and call a matrix $`M`$ block triangular for $`o`$ if $`M_{j,l}=0`$ whenever $`o(l)< o(j)`$. An adapted basis for $`\mathcal Y`$ at $`d\in G_k`$ with string diagonal $`\beta\colon\Sigma\to\mathbb A_{E,f}^\times`$ is a matrix $`M\in\mathrm{GL}_{I_k}(\mathbb A_{E,f})`$ block triangular for $`o`$ such that $`M^{-1}x_fd\in\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$ and $`M_{\sigma_k(i),\sigma_k(i)}=\beta_i`$ for all $`i\in\Sigma`$. Every $`d\in G_k`$ admits an adapted basis: fixing a total order on $`I_k`$ refining $`o`$, at each finite place $`w`$ right multiplication by a matrix in $`\mathrm{GL}_{I_k}(\mathcal O_{E_w})`$ (column swaps and integral column operations from the bottom row up over the discrete valuation ring $`\mathcal O_{E_w}`$) makes $`(x_fd)_w`$ upper triangular, and taking the identity at the almost all places where $`(x_fd)_w\in\mathrm{GL}_{I_k}(\mathcal O_{E_w})`$ yields a block-triangular matrix $`M\in\mathrm{GL}_{I_k}(\mathbb A_{E,f})`$ with $`M^{-1}x_fd\in\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$ and string diagonal entries in $`\mathbb A_{E,f}^\times`$. Choose such an adapted basis at each $`d\in G_k`$, with string diagonal $`\beta_i(d)`$ for $`i\in\Sigma`$.

Block-triangular matrices for $`o`$ are closed under products and (by Cayley–Hamilton) inverses; because $`o(\sigma_k(i))=4i+1`$ is odd and distinct from $`o(p)`$ for every $`p\ne\sigma_k(i)`$ (the values on $`X_k`$ being even), diagonal entries at $`\sigma_k(i)`$ multiply under products and invert under inversion. Consequently, if $`(M,\beta)`$ and $`(M',\beta')`$ are adapted bases at $`d,d'\in G_k`$ and $`d_w=d'_w`$ at a finite place $`w`$, then $`(x_fd)_w=(x_fd')_w`$, so $`(M^{-1}M')_w=(M^{-1}x_fd)_w(M'^{-1}x_fd')_w^{-1}\in\mathrm{GL}_{I_k}(\mathcal O_{E_w})`$ is block triangular with diagonal entry $`(\beta_i^{-1}\beta'_i)_w`$ at $`\sigma_k(i)`$; integrality of $`(M^{-1}M')_w`$ and $`(M'^{-1}M)_w`$ therefore gives $`\mathrm{ord}_w(\beta_i)=\mathrm{ord}_w(\beta'_i)`$ for each $`i\in\Sigma`$.

Let $`\alpha_G`$ be the [Weil idele divided by the conjugate level generator](../definitions/grh_idele_a.md) and put $`b=\lfloor(\max(m-k,0)+1)/2\rfloor`$. Let $`L_{i,w}`$ be the reference value of the near-lines condition for $`\alpha_G,b`$. Explicitly, it is $`-\mathrm{ord}_w((\alpha_G/\overline{\alpha_G})^b c_i)`$, where $`c_i=1`$ for odd $`s`$, $`c_i=\alpha_G^{-1}`$ for even $`s`$ with $`2i< s`$, and $`c_i=\overline{\alpha_G}`$ for even $`s`$ with $`2i\ge s`$. Write $`u_k=(\alpha_G/\overline{\alpha_G})^b`$ for the [unitary lattice scale](../definitions/grh_lattice_scale.md). The graded lattice basis matrix $`B_k`$ from $`x_f=B_kK`$ above is itself an adapted basis at $`1\in G_k`$: it lies in $`\mathrm{GL}_{I_k}(\mathbb A_{E,f})`$ (being $`x_fK^{-1}`$), satisfies $`B_k^{-1}x_f\cdot 1=K\in\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$, is block triangular for $`o`$ (its sole possibly nonzero off-diagonal entry occurs when $`s`$ is odd, in row $`\sigma_k((s-1)/2)`$ and column $`\sigma_k(e)`$, where $`o(\sigma_k((s-1)/2))=2s-1<2s=o(\sigma_k(e))`$), and has diagonal entry $`u_kc_i=(\alpha_G/\overline{\alpha_G})^bc_i`$ at $`\sigma_k(i)`$. Comparing $`B_k`$ with the adapted basis chosen at $`1`$ gives $`-\mathrm{ord}_w(\beta_i(1))=-\mathrm{ord}_w(u_kc_i)=L_{i,w}`$ for all $`i,w`$.

Define the map $`\Phi:G_k\to\mathbb Z^{\Sigma\times Q^{\pm}}`$ by

```math
\Phi(d)_{i,w}=\mathrm{ord}_w(\beta_i(1))-\mathrm{ord}_w(\beta_i(d)).
```

Choose a map $`\sigma:\mathbb Z^{\Sigma\times Q^{\pm}}\to G_k`$ with $`\Phi(\sigma(v))=v`$ for each $`v`$ in the image of $`\Phi`$. Such a map chooses one preimage for each value in that image and can take the value $`1`$ elsewhere. Let $`g\mapsto g_Q`$ denote the [component cutoff](../definitions/grh_component_on.md) for $`Q`$. It preserves the components on $`Q^{\pm}`$ and replaces the others by the identity. Let $`F`$ be the finite set of arrays in $`\mathbb Z^{\Sigma\times Q^{\pm}}`$ with every entry in $`[-k,k]`$, and take

```math
C=\{\sigma(v)_Q:v\in F\}\,K_{f,k}.
```

This is compact as a finite union of translates of the compact subgroup $`K_{f,k}`$ (compactness of $`K_f`$). The array construction also applies to an empty indexing set, in which case there is one array.

Take $`x=dz\in C`$ with $`d=\sigma(v)_Q`$ and $`z\in K_{f,k}`$. At every $`w\in Q^{\pm}`$, [the level norm membership at tame places](grh_level_norm_mem_and_not_mem_of_mem_q.md) gives $`n\in w`$. Thus if $`n\notin w`$, then $`d_w=1`$ and $`x_w=z_w\in K_w`$. This proves $`x\in U`$.

For $`u\in J`$ and $`w\in Q`$, [membership in the level subgroup attached to a family of finite places](grh_mem_level_of.md) gives identity reduction of $`u_w`$ and $`u_w\in K_w`$. Hence $`u_w`$ lies in the local congruence subgroup $`K_w(\mathfrak p_w)`$ of matrices in $`K_w`$ congruent to $`I_{I_k}`$ modulo the maximal ideal $`\mathfrak p_w`$ of $`\mathcal O_{E_w}`$. By induction on $`e\ge 0`$, every $`g\in K_w(\mathfrak p_w^{e+1})`$ satisfies $`g^n\in K_w`$ and

```math
g^n-I_{I_k}=(g-I_{I_k})\sum_{r=0}^{n-1}g^r=(g-I_{I_k})\biggl(nI_{I_k}+\sum_{r=0}^{n-1}(g^r-I_{I_k})\biggr),
```

where $`n\in\mathfrak p_w`$ and each $`g^r-I_{I_k}`$ has entries in $`\mathfrak p_w`$, so $`g^n\in K_w(\mathfrak p_w^{e+2})`$; therefore $`u_w^{n^e}\in K_w(\mathfrak p_w^{e+1})`$ for all $`e\in\mathbb N`$. For each $`w\in Q`$, the preimage $`x_w^{-1}K_w x_w`$ of $`K_w`$ under conjugation by $`x_w`$ is an open neighborhood of the identity in $`\mathrm{GL}_{I_k}(E_w)`$, and the subgroups $`K_w(\mathfrak p_w^{e+1})`$ form a basis of open neighborhoods of the identity (equivalently, choosing $`e`$ so that $`\mathfrak p_w^{e+1}`$ cancels the denominators of $`x_w`$ and $`x_w^{-1}`$ ensures $`x_wK_w(\mathfrak p_w^{e+1})x_w^{-1}\subseteq K_w`$). Since $`Q`$ is finite, a single $`e\in\mathbb N`$ works for all $`w\in Q`$ and all $`u\in J`$.

For this $`e`$, the component at each $`w\in Q`$ of $`h=(xux^{-1})^{n^e}`$ equals $`x_w u_w^{n^e} x_w^{-1}\in K_w`$. At a conjugate place $`\bar w`$ ($`w\in Q`$), since $`h\in G_k`$ satisfies $`h^*h=I_{I_k}`$, the matrices $`h_{\bar w}`$ and $`(h^{-1})_{\bar w}`$ are the conjugate transposes of $`(h^{-1})_w`$ and $`h_w`$ transported along the isometric isomorphism $`E_w\xrightarrow{\sim}E_{\bar w}`$, so $`h_w\in K_w`$ implies $`h_{\bar w}\in K_{\bar w}`$. At $`w\notin Q^{\pm}`$, we have $`x_w=z_w\in K_w`$ and $`u_w\in K_w`$, so conjugation and taking the power also leave $`h_w`$ in $`K_w`$. By [the place-by-place test for membership](grh_mem_kf_iff.md) in $`K_f`$, $`h\in A`$. This proves the required power condition on $`C`$.

Finally let $`x\in G_k`$ satisfy $`W(x)`$. With its witnesses, the [near-lines property of points where the unfolded function is nonzero](grh_gap_has_near_lines_of_unfold_stage_ne_zero.md) gives an adapted basis at $`x`$ with string diagonal $`\gamma_i`$ satisfying

```math
|-\mathrm{ord}_w(\gamma_i)-L_{i,w}|\le k\quad (w\in Q^{\pm}),
\qquad
-\mathrm{ord}_w(\gamma_i)=L_{i,w}\quad(w\notin Q^{\pm}).
```

Comparison with the chosen basis at $`x`$ gives $`\mathrm{ord}_w(\gamma_i)=\mathrm{ord}_w(\beta_i(x))`$ everywhere. In particular $`v=\Phi(x)`$ belongs to $`F`$. Set $`d=\sigma(v)_Q`$. At a place in $`Q^{\pm}`$, its component equals that of $`\sigma(v)`$, so the adapted-basis comparison and $`\Phi(\sigma(v))=\Phi(x)`$ give $`\mathrm{ord}_w(\beta_i(d))=\mathrm{ord}_w(\gamma_i)`$. At a place outside $`Q^{\pm}`$ its component is the identity, so the same comparison gives $`-\mathrm{ord}_w(\beta_i(d))=-\mathrm{ord}_w(\beta_i(1))=L_{i,w}=-\mathrm{ord}_w(\gamma_i)`$.

These equalities in particular hold for the indices $`i\le i^{\mathrm{rev}}`$, where $`i^{\mathrm{rev}}`$ is reversal in the string. The field $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Thus the [Bessel comparison of adapted bases with equal string valuations](grh_gap_exists_mem_bessel_fin.md), applied to the bases at $`x`$ and $`d`$ in that order, gives $`z\in K_{f,k}`$ with $`r=dzx^{-1}\in B_{\mathcal Y,f}`$. Then $`rx=dz\in C`$. All hypotheses of the cut lemma now hold, so its finite set $`T`$ satisfies the required stability, integrality, and divisibility.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/SeesawTheorem.lean#L39-L75)

```lean
/-- Some compact open A ⊇ K_k gives each ϑ, n = ∏_Q Nv, a finite (A ∩ B_k)-stable set T of cosets of
𝒥_k = `Data.levelY` ϑ k, integral away from n (in K(g) if k = 0), whose multiplicity
`coverMultiplicity` divides a power
of n on T and where a stage-k function of a ramified column, y₀ ∈ K(g), is non-zero.
Here K_k = `Data.columnLevel` k, B_k = `Grading.besselFin`, K(g) = `Data.chosenLevel`.

Unfolded periods as finite sums with controlled denominators. -/
lemma exists_stage_cut k hk : let Y := gradingY k hk; ∃ A, IsLevel A ∧ D.columnLevel k ≤ A.comap
    Y.inclXFin ∧ ∀ ϑ, ∃ T : Finset (_ ⧸ levelY ϑ k), (∀ p : Y.besselFin, ↑p ∈ A → ∀ t, t ∈ T ↔ p • t
    ∈ T) ∧ (∀ ⦃x⦄, ⟦x⟧ ∈ T → x ∈ localLevel _ {w | ↑ϑ.levelNorm ∉ w.1} ∧ (k = 0 → x ∈ chosenLevel))
    ∧ ∀ x, (⟦x⟧ ∈ T ∨ ∃ φ ∈ D.ramifiedColumns, ∃ ξ y g, unfoldStage ϑ φ ξ y k hk.step Y (g, x) ≠ 0 ∧
    y 0 ∈ chosenLevel) → ∃ j, coverMultiplicity Y.besselFin A T ⟦x⟧ ∣ ϑ.levelNorm ^ j := by
  intro Y; simp_rw [← Subgroup.mem_iInf, ← Subgroup.mem_inf]
  obtain rfl | e := eq_or_ne k 0
  · exact ⟨D.chosenLevel, inferInstance, fun a h ↦ D.filling_fits.mem_stdPrincipalLevel_iff.2
      (D.filling_fits.finiteEquiv_inclX (1, a) ▸ D.columnLevel_zero_eq_comap.le h), fun ϑ
      ↦ have b := (by simp [levelOf_le_Kf.trans Kf_le_localLevel]); exists_cut_coverMultiplicity_dvd
        (levelY_le_chosenLevel ..) IsLevel.isCompact
      b (fun x a ↦ ⟨b a, 0, fun u b ↦ by simp_all [mul_mem, levelY_le_chosenLevel _ _ b]⟩) fun x ⟨_,
        _, _, _, _, e, _⟩ ↦ (D.filling_fits.exists_besselFin_mul_mem_of_ne_zero _ e :)⟩
  choose b β hb using Y.exists_isAdaptedAt
  have l {x y b β w} (h : Y.IsAdaptedAt y b β) (e : x.atPlace w = y.atPlace w) :=
    (hb x).ideleLogVal_eq h (by simpa)
  let Φ Q d i (w : ↥(star '' Q ∪ Q)) := ideleLogVal (β d i) w.1 - ideleLogVal (β 1 i) w.1
  have ⟨_, _, f, n⟩ :=
    Y.hasNearLines_zero (D.spansLattice_gradingY ..) le_rfl (x := 1) (Q := ∅) ⟨1, by simp⟩
  refine ⟨Kf .., inferInstance, fun _ ↦ (Y.inclXFin_mem_Kf (D.spansLattice_gradingY ..)
    D.piIdele_spec ·.2), fun ϑ ↦ exists_cut_coverMultiplicity_dvd levelOf_le_Kf (((Set.finite_Icc
    (-↑k) ↑k).image (componentOn _ ϑ.Q ∘ invFun (Φ ϑ.Q))).isCompact.mul isCompact_Kf) (by simp [e,
    Kf_le_localLevel]) (fun x ⟨_, ⟨y, _, rfl⟩, z, hz, d⟩ ↦ ⟨⟨fun w o ↦ by simp [← d,
    mem_Kf_iff.1 hz, not_or.1 (o <| D.levelNorm_mem_and_notMem_of_mem_Q ϑ · |>.1)],
    by simp [e]⟩, (ϑ.Q.eventually_all.2 fun w o ↦ (eventually_localCongruence_subset (((isOpen_Kw
    w).preimage (continuous_conj (x.atPlace w))).mem_nhds (by simp))).mono fun n H u (hu :
    u ∈ levelY ϑ k) ↦ H (pow_pow_mem_localCongruence (D.levelNorm_mem_and_notMem_of_mem_Q ϑ
    (.inl o)).1 (mem_localCongruence_zero.2 ⟨mem_Kf_iff.1 (levelOf_le_Kf hu) w,
    congrFun (mem_levelOf.1 hu).2 (.inr ⟨w, o⟩)⟩) n)).exists.imp fun n H u hu ↦ mem_Kf_iff.2 fun w ↦
    by_contra fun a ↦ a ?_⟩) fun x ⟨_, r, _, _, _, b, a⟩ ↦ (hasNearLines_of_unfoldStage_ne_zero ϑ _
    _ ⟨_, r⟩ a _ _ _ b).elim fun _ ⟨_, g, o⟩ ↦ by clear * - o n l g f hb; exact
    (g.exists_mem_besselFin (hb _) (by grind [l g, atPlace_componentOn, by
    simpa [funext_iff] using invFun_eq (f := Φ ϑ.Q) ⟨x, rfl⟩])).elim fun z a ↦ ⟨_,
    a.2, _, ⟨Φ _ x, by simp [Pi.le_def]; grind, rfl⟩, z, a.1, eq_mul_of_mul_inv_eq rfl⟩⟩
  simp [mem_Kf_iff.1 hz, ← d, mem_supportedOn.1 componentOn_mem_supportedOn w
    (a <| by simpa using H w · u hu) (a <| atPlace_star_mem_iff.1 <| by simpa using H _ · u hu),
    mul_mem, pow_mem (mem_Kf_iff.1 (levelOf_le_Kf hu) _)]
```
