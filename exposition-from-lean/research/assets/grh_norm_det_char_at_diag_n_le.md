---
type: lemma
title: "An upper bound for the p-adic norm of the determinant character on the split diagonal element"
status: draft
source:
  kind: note
depends_on: [grh_norm_det_char_at_diag_n_anti, grh_mu0_has_weight, grh_det_of_supported_on, grh_disjoint_star, grh_embed_gl_mem_supported_on, grh_det_snd, grh_adele_extension_map_diag_n, grh_w_le_two_mul_b, grh_gap_norm_padic_eq_prod, grh_local_char_det, grh_norm_p_eq_inv]
uses_definitions: [grh_det_char_at, grh_chain_char, grh_is_split_level_diag_n, grh_init_index, grh_data_n_2, grh_data_f, grh_data_b, grh_lift_char, grh_data_w, grh_lift_tame_part, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_is_split_level, grh_det_on_2, grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.norm_detCharAt_diagN_le"
  module: "New.Columns.TwistedHeckeType"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/TwistedHeckeType.lean"
  lines: "31-41"
  statement_hash: "e18b305f8907"
  proof_hash: "55e577ab103f"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), $`D`$ [admissible data](../definitions/grh_data_2.md) over $`P`$, and $`\vartheta`$ a [weight-zero tame character](../definitions/grh_data_tame_char.md) of $`D`$. Write $`E`$ for the CM field of $`D`$, $`N`$ for the [prime level](../definitions/grh_data_n_2.md), $`f`$ for the [number of infinite places](../definitions/grh_data_f.md) of $`E`$, and $`b=\exp(\log b)`$ for the [scale](../definitions/grh_data_b.md) of $`D`$. Fix a ring homomorphism $`\iota_N\colon\mathbb C\to\mathbb C_N`$. For each infinite place $`\tau`$, let $`v_\tau`$ be the finite place induced by $`\iota_N\circ\Phi_\tau`$, where $`\Phi_\tau`$ is the chosen CM embedding at $`\tau`$. Put $`A=\{\overline{v_\tau}:\tau\text{ an infinite place of }E\}`$. Assume $`A`$ is disjoint from its conjugate, each $`w\in A`$ has residue-field cardinality $`N`$ and uniformizer $`N`$, and a finite place divides $`N`$ exactly when it lies in $`A\cup\overline A`$. These are the conditions for $`(A,N)`$ to be a [split level](../definitions/grh_is_split_level.md).

Let $`i\in\mathbb N`$ satisfy $`i\le 2m`$, where $`m`$ is the number of theta lifts of $`D`$. For every $`k,j\in\mathbb N`$ and every finite set $`S`$ of finite places of $`E`$, form the [diagonal matrix](../definitions/grh_is_split_level_diag_n.md) $`d_{j,S}=\mathrm{diag}(1_{\mathrm{Fin}(n_j-1)},N_S)`$ over $`\prod_{w\in A}E_w`$ with index set $`\mathrm{Fin}(\max(n_j-1,0))\sqcup\{*\}`$, where $`n_j`$ is the rank of $`D`$ at stage $`j`$ and $`\mathrm{Fin}(n_j-1)`$ is the set of [initial basis indices](../definitions/grh_init_index.md). Its component at $`w`$ is diagonal, with all entries $`1`$ except the entry at $`*`$, which is $`N`$ if $`w\in S`$ and $`1`$ otherwise. Let $`\mu_i=\mu^0_i\vartheta^i`$ be the [chain character](../definitions/grh_chain_char.md), using the underlying character of $`\vartheta`$, and let $`\chi_i(x)=\mu_i(x/\overline x)`$ be its base change. For the [norm-twisted determinant character](../definitions/grh_det_char_at.md) $`(\chi_i\lvert\cdot\rvert^{-k/2})_A\circ\det`$, given on a tuple $`g=(g_w)_{w\in A}`$ by $`\prod_{w\in A}\chi_{i,w}(\det g_w)|\det g_w|_w^{-k/2}`$, one has

```math
\left\|\iota_N\!\left((\chi_i\lvert\cdot\rvert^{-k/2})_A(\det d_{j,S})\right)\right\|_N
\le (N\text{ viewed in }\mathbb R)^{2fb}.
```

## Proof

Since the $`N`$-adic [norm of the determinant character is nonincreasing in the weight](grh_norm_det_char_at_diag_n_anti.md), applied with $`0\le k`$ and the same matrix index set on both sides, the norm in the statement is bounded by its value at $`k=0`$. Put $`g=\iota_A(d_{j,S})`$ in the finite adelic unitary group, where $`\iota_A`$ is the split-level homomorphism. Because restriction to the split places recovers the original matrix, the restriction of $`g`$ to $`A`$ is $`d_{j,S}`$. Let $`a=\det_A(g)`$ be the [determinant idele supported](../definitions/grh_det_on_2.md) on $`A`$, whose finite components are $`\det g_w`$ on $`A`$ and $`1`$ elsewhere and whose infinite components are all $`1`$. By the definition of the determinant character and the [evaluation of the local character on a finite adelic determinant](grh_local_char_det.md) at exponent zero, the determinant character at $`k=0`$ takes the value $`\chi_i(a)=\mu_i(a/\overline a)`$.

The [support of the split-level embedding](grh_embed_gl_mem_supported_on.md) gives $`g\in G_{f,A}`$, the [subgroup of elements supported](../definitions/grh_supported_on.md) on $`A\cup\overline A`$, so its components outside $`A\cup\overline A`$ are the identity. Since $`A`$ is disjoint from its conjugate, the [determinant formula for elements supported on conjugate pairs](grh_det_of_supported_on.md) identifies $`a/\overline a`$ with the adelic unitary determinant $`u=\det(1,g)`$, where $`1`$ is the archimedean identity. The infinite components of $`u`$ are all $`1`$, and its finite component is $`\det g`$ by the [finite component of the adelic unitary determinant](grh_det_snd.md). The chain character is the [lift character](../definitions/grh_lift_char.md) with tame input $`\vartheta^i`$ at index $`i`$, so the weight property of the lift character gives its integral weight at $`\tau`$ as $`-w_i(\tau)`$, where $`w_i(\tau)\in\mathbb N`$ is the [weight](../definitions/grh_data_w.md) of $`D`$. The [formula](grh_gap_norm_padic_eq_prod.md) for the $`N`$-adic norm of a character of given weight, applied to $`u`$, gives

```math
\|\iota_N(\mu_i(u))\|_N
=\prod_{\tau\mid\infty}\|F_\tau(\det g)\|_N^{w_i(\tau)},
\qquad F_\tau=\widehat{\iota_N\circ\Phi_\tau},
```

where $`\hat\sigma`$ denotes the extension of an embedding $`\sigma`$ to the finite adeles.

Let $`F_\tau^c=\widehat{\iota_N\circ\Phi_\tau\circ c}`$, where $`c`$ is complex conjugation on $`E`$. The compatibility of adelic extensions with CM conjugation gives $`F_\tau(x)=F_\tau^c(\overline x)`$ for finite adeles $`x`$, using involutivity. Since $`g`$ is unitary, its inverse is its conjugate transpose, $`g^{-1}=g^*`$, and taking determinants gives $`\overline{\det g}=\det(g^{-1})`$. Determinants commute with the entrywise ring map. Consequently

```math
F_\tau(\det g)=\det\!\left((F_\tau^c(g))^{-1}\right).
```

By the [adelic extension of the split-level diagonal matrix](grh_adele_extension_map_diag_n.md), $`F_\tau^c(g)`$ is diagonal with all entries $`1`$ except possibly the single entry at $`*`$, which equals $`N`$ when $`\overline{v_\tau}\in S`$ and equals $`1`$ otherwise. The inverse determinant is therefore $`N^{-1}`$ in the first case and $`1`$ in the second. The norm normalization gives $`\|N\|_N=N^{-1}`$, so the corresponding factor in the product is $`N^{w_i(\tau)}`$ or $`1`$, respectively.

By the [upper bound](grh_w_le_two_mul_b.md) $`2b`$ for the weights and $`i\le 2m`$, the real value of $`w_i(\tau)`$ is at most $`2b`$ at each infinite place. Since $`N\ge 2`$ and $`b>0`$, both possible factors are at most $`N^{2b}`$. Multiplying over the $`f`$ infinite places, the norm at $`k=0`$ is at most $`(N^{2b})^f=N^{2fb}`$, which gives the bound for the original $`k`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/TwistedHeckeType.lean#L31-L41)

```lean
lemma Data.norm_detCharAt_diagN_le {i} (hi : i ≤ 2 * D.m) k j S : ‖ιₚ (detCharAt
  (D.chainChar ϑ i).baseChange k (l.diagN (D.InitIndex j) S))‖ ≤ D.N ^ (2 * D.f * D.b) := by
  grw [norm_detCharAt_diagN_anti (n' := InitIndex _ j) bot_le, ← atPlaces_embedGL (diagN ..)]
  simp [detCharAt, -atPlaces_embedGL]
  erw [D.hasWeight_liftChar.norm_padic_eq_prod ιₚ _ (unitary _).one_mem.2,
    ← G.det_of_supportedOn (s := 1) disjoint_star
    (embedGL_mem_supportedOn _), mul_right_comm, rpow_mul_natCast (by simp), ← Finset.prod_const]
  gcongr
  erw [G.det_snd, ← star_star (det _), adeleExtension_star, ← det_conjTranspose,
    ← U.inv_val_eq_conjTranspose, RingHom.map_det, congr($(adeleExtension_map_diagN ..)⁻¹.1.det)]
  split <;> grw [← D.w_le_two_mul_b hi τ] <;> simp [norm_p_eq_inv, NeZero.one_le, one_le_pow₀]
```
