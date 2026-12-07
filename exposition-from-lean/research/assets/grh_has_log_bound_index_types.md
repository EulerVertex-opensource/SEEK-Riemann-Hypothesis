---
type: lemma
title: "Logarithmic bounds for the different, root discriminant, level prime, and row count"
status: draft
source:
  kind: note
depends_on: [grh_rel_different_gen_ne_zero, grh_is_primitive_root_zeta, grh_expand_tower_deg_cyclotomic, grh_has_log_bound_scales, grh_root_discr_pos, grh_log_n_mem_window, grh_log_level_target_mem_icc, grh_has_log_bound_rules, grh_le_of_has_log_bound, grh_card_row_index, grh_is_primitive_root_zeta_int, grh_star_zeta, grh_different_eq_span_rel_different_gen_mul, grh_star_sqrt_neg_d_in_e, grh_exists_is_jet_conjugate_generator, grh_abs_discr_eq_root_discr_pow]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_x_2, grh_data_b, grh_data_e, grh_data_phi, grh_data_f, grh_big_omega, grh_chowla_selberg_const, grh_data_n_2, grh_row_index, grh_rel_different_gen, grh_tower_deg, grh_parameters_c, grh_sqrt_neg_d_in_e, grh_zeta_int]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "Data.hasLogBound_varpi"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "19-277"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Let $`s,m,r`$ be the tower exponent, number of lifts and rank of $`D`$. Write $`\xi=\log x`$ and $`\beta=\log b`$ for its [first](../definitions/grh_data_x_2.md) and [weight](../definitions/grh_data_b.md) scales in logarithmic coordinates. Let $`E`$ be its [number field](../definitions/grh_data_e.md), $`\Phi`$ its [infinite places](../definitions/grh_data_phi.md), and $`f`$ their [number](../definitions/grh_data_f.md). Let $`\varpi_E=\varepsilon\,\delta_{E/K}\sqrt{-d}\in\mathcal O_E`$ be the chosen purely imaginary generator of the different of $`E`$ over $`\mathbb Q`$, where $`\delta_{E/K}`$ is the [relative different generator](../definitions/grh_rel_different_gen.md), $`\sqrt{-d}\in\mathcal O_E`$ [↗](../definitions/grh_sqrt_neg_d_in_e.md) is the distinguished square root of $`-d`$ in $`\mathcal O_E`$, and $`\varepsilon\in\mathcal O_E`$ is a chosen element satisfying $`\bar\varepsilon\varepsilon=1`$ and $`\overline{\varepsilon\,\delta_{E/K}}=\varepsilon\,\delta_{E/K}`$ under CM conjugation (whose existence is proved in part 1). The notation $`[a,b]_u`$ selects $`a`$ for an upper bound and $`b`$ for a lower bound.

1. For each $`v\in\Phi`$, the real number $`|\varpi_E|_v`$ has exponent $`[12,10]_u\,\xi`$.

2. The root discriminant $`\mathrm{rd}_E`$ has exponent $`[12,10]_u\,\xi`$.

3. The [period factor](../definitions/grh_big_omega.md) $`\Omega=e^{C_d}\,2\pi/\mathrm{rd}_E`$, with $`C_d`$ the [Chowla–Selberg constant](../definitions/grh_chowla_selberg_const.md) at the parameter $`d`$, has exponent $`[0,-13\xi]_u`$.

4. For the [chosen level prime](../definitions/grh_data_n_2.md) $`N`$, the real number $`\log N`$ has exponent $`\xi/2+\log\beta+[32,0]_u`$.

5. The prime $`N`$ itself has lower exponent $`101\beta`$.

6. Any exponent $`\ell`$ bounding $`r`$ in direction $`u`$ bounds the cardinality of the [row index set](../definitions/grh_row_index.md) of $`D`$ in the same direction.

## Proof

1. Let $`T`$ be the [tower degree](../definitions/grh_tower_deg.md), $`N_1=N_0T`$, $`\zeta\in\mathcal O_E`$ the [chosen primitive](../definitions/grh_zeta_int.md) $`N_1`$-th root of unity (which is [primitive](grh_is_primitive_root_zeta_int.md) in $`\mathcal O_E`$), $`\delta=\delta_{E/K}=\Phi'_{N_1}(\zeta)`$ the [relative different generator](../definitions/grh_rel_different_gen.md), and $`q=\deg\Phi_{N_1}=\varphi(N_1)`$. We first verify the existence of a phase $`\varepsilon\in\mathcal O_E`$ with $`\bar\varepsilon\varepsilon=1`$ and $`\overline{\varepsilon\delta}=\varepsilon\delta`$, and deduce $`|\varpi_E|_v=\sqrt d\,|\delta|_v`$. Since $`18480\mid N_0`$ and $`N_0\mid 2(d+1)`$ with $`d>0`$, we have $`4\mid N_1`$ and $`N_1>2`$. Because $`\zeta^{N_1}=1`$, every integer power of $`\zeta`$ lies in $`\mathcal O_E^\times`$, and $`i_E=\zeta^{N_1/4}\in\mathcal O_E`$ is a primitive fourth root of unity, so $`i_E^2=-1`$ and $`\overline{i_E}=i_E^{-1}=-i_E`$ using [CM conjugation](grh_star_zeta.md) on $`\zeta`$ ($`\bar\zeta=\zeta^{-1}`$). Since $`N_1>2`$, inversion $`\eta\mapsto\eta^{-1}`$ partitions the $`q`$ complex primitive $`N_1`$-th roots of unity into $`q/2`$ disjoint inverse pairs, so $`q`$ is even and $`\prod_\eta\eta=1`$. Hence $`\Phi_{N_1}(X)=\prod_\eta(X-\eta)`$ satisfies the reciprocity identity

   $`\displaystyle X^q\Phi_{N_1}(X^{-1})=\prod_\eta(1-\eta X)=\prod_\eta(-\eta)(X-\eta^{-1})=\Phi_{N_1}(X),`$

   so its integer coefficients $`\Phi_{N_1}(X)=\sum_{k=0}^q a_k X^k`$ satisfy $`a_{q-k}=a_k`$. Since $`\Phi_{N_1}(\zeta)=0`$, substituting $`j=q-k`$ gives

   $`\displaystyle \zeta^{q-2}\Phi'_{N_1}(\zeta^{-1})=\sum_{k=1}^q k a_k\zeta^{q-1-k}=\sum_{j=0}^q(q-j)a_j\zeta^{j-1}=q\zeta^{-1}\Phi_{N_1}(\zeta)-\Phi'_{N_1}(\zeta)=-\Phi'_{N_1}(\zeta),`$

   whence $`\bar\delta=\Phi'_{N_1}(\bar\zeta)=\Phi'_{N_1}(\zeta^{-1})=-\zeta^{2-q}\delta`$. Setting $`\varepsilon_0=i_E\zeta^{1-q/2}\in\mathcal O_E^\times`$ gives $`\overline{\varepsilon_0}=-i_E\zeta^{q/2-1}`$, so $`\overline{\varepsilon_0}\varepsilon_0=-i_E^2=1`$ and $`\overline{\varepsilon_0\delta}=(-i_E\zeta^{q/2-1})(-\zeta^{2-q}\delta)=\varepsilon_0\delta`$. Thus such an $`\varepsilon\in\mathcal O_E`$ exists. For the chosen $`\varepsilon`$, the identity $`\bar\varepsilon\varepsilon=1`$ makes $`\varepsilon\in\mathcal O_E^\times`$, so $`\varpi_E=\varepsilon\delta\sqrt{-d}`$ generates $`(\delta\sqrt{-d})=\mathfrak D_{E/\mathbb Q}`$ by [the absolute different generator identity](grh_different_eq_span_rel_different_gen_mul.md), and $`\overline{\varpi_E}=\overline{\varepsilon\delta}\,\overline{\sqrt{-d}}=-\varpi_E`$ by [conjugation](grh_star_sqrt_neg_d_in_e.md) of $`\sqrt{-d}`$.

   Let $`\tau_v\colon E\hookrightarrow\mathbb C`$ be an embedding representing $`v`$. Because $`E`$ is a CM field, $`\tau_v`$ intertwines CM conjugation with complex conjugation on $`\mathbb C`$, so $`|\varepsilon|_v^2=|\tau_v(\varepsilon)|^2=\tau_v(\bar\varepsilon\varepsilon)=1`$, hence $`|\varepsilon|_v=1`$. Since $`(\sqrt{-d})^2=-d`$ in $`\mathcal O_E`$, we have $`|\sqrt{-d}|_v=\sqrt d`$, and therefore $`|\varpi_E|_v=|\varepsilon|_v\,|\delta|_v\,|\sqrt{-d}|_v=\sqrt d\,|\delta|_v`$. Moreover, $`\delta`$ is [nonzero](grh_rel_different_gen_ne_zero.md), so $`|\varpi_E|_v>0`$. Write $`z=\tau_v(\zeta)`$; by injectivity of $`\tau_v`$ and [primitivity](grh_is_primitive_root_zeta.md) of $`\zeta`$, $`z`$ is a primitive $`N_1`$-th root of unity in $`\mathbb C`$, so $`|z|=1`$ and $`z^T`$ is a primitive $`N_0`$-th root of unity. The [cyclotomic expansion](grh_expand_tower_deg_cyclotomic.md) gives $`\Phi_{N_1}(Z)=\Phi_{N_0}(Z^T)`$ in $`\mathbb C[Z]`$. Differentiating at $`z`$ and using $`|z|=1`$ yields $`|\varpi_E|_v=T\sqrt d\,|\Phi'_{N_0}(z^T)|`$, with $`|\Phi'_{N_0}(z^T)|>0`$. In the [parameter constant](../definitions/grh_parameters_c.md) $`c`$, all summands are nonnegative (the first term is a natural number by [the jet-conjugate generator theorem](grh_exists_is_jet_conjugate_generator.md)). Since $`d\ge2`$ is prime, $`0\le\log\sqrt d\le d<2d+6`$, and $`|\log|\Phi'_{N_0}(z^T)||`$ is one term of the nonnegative sum over primitive $`N_0`$-th roots of unity in $`c`$. Thus

   $`\displaystyle \left|\log\bigl(\sqrt d\,|\Phi'_{N_0}(z^T)|\bigr)\right|\le\log\sqrt d+\left|\log|\Phi'_{N_0}(z^T)|\right|\le c.`$

   The [tower bounds](grh_has_log_bound_scales.md) (part 10) put $`\log T`$ between $`11\xi`$ and $`11\xi+(\log\beta)/5`$. Since $`c\ge2d+6>0`$, the scale inequalities $`10^{12}c\le\log\beta`$ and $`100\log\beta\le\xi`$ imply $`\log\beta>0`$, $`\xi>0`$, and $`c+(\log\beta)/5\le\xi`$, hence $`10\xi\le\log|\varpi_E|_v\le12\xi`$. Since $`|\varpi_E|_v>0`$, exponentiating gives $`e^{10\xi}\le|\varpi_E|_v\le e^{12\xi}`$, proving both cases.

2. By part 1, $`\mathfrak D_{E/\mathbb Q}=(\varpi_E)`$ in $`\mathcal O_E`$. The absolute ideal norm of $`\mathfrak D_{E/\mathbb Q}`$ is the absolute discriminant $`|d_E|`$, and the absolute norm of the principal ideal $`(\varpi_E)`$ equals $`|\mathrm{N}_{E/\mathbb Q}(\varpi_E)|`$. Since $`E`$ is totally complex (it contains the imaginary quadratic field $`K=\mathbb Q(i\sqrt d)`$), its $`2f=[E:\mathbb Q]`$ complex embeddings occur in $`f`$ conjugate pairs, one pair for each $`v\in\Phi`$. Together with [the discriminant-root-discriminant identity](grh_abs_discr_eq_root_discr_pow.md), this gives

   $`\displaystyle \left(\prod_{v\in\Phi}|\varpi_E|_v\right)^2=\prod_{v\in\Phi}|\varpi_E|_v^2=\bigl|\mathrm{N}_{E/\mathbb Q}(\varpi_E)\bigr|=|d_E|=\bigl(\mathrm{rd}_E^f\bigr)^2.`$

   Both $`\prod_{v\in\Phi}|\varpi_E|_v`$ and $`\mathrm{rd}_E^f`$ are positive (the latter by [positivity of the root discriminant](grh_root_discr_pos.md)), so taking nonnegative square roots gives $`\prod_{v\in\Phi}|\varpi_E|_v=\mathrm{rd}_E^f`$. Multiplying the positive inequalities $`e^{10\xi}\le|\varpi_E|_v\le e^{12\xi}`$ of part 1 over the $`f`$ places gives $`e^{10f\xi}\le\mathrm{rd}_E^f\le e^{12f\xi}`$. Because $`2f=[E:\mathbb Q]\ge 2`$, we have $`f>0`$; taking the $`f`$-th root is order preserving on positive reals, so $`e^{10\xi}\le\mathrm{rd}_E\le e^{12\xi}`$, which gives both cases since $`\mathrm{rd}_E>0`$.

3. Use the defining product $`\Omega=e^{C_d}\,2\pi/\mathrm{rd}_E`$, which is positive since $`\mathrm{rd}_E>0`$. Part 2 bounds $`\log\mathrm{rd}_E`$ between $`10\xi`$ and $`12\xi`$. Since all summands in the definition of $`c`$ are nonnegative (as noted in part 1), $`|C_d|\le c`$ and $`c\ge 2d+6\ge 10`$. The scale inequalities $`10^{12}c\le\log\beta`$ and $`100\log\beta\le\xi`$ therefore give $`\xi\ge 10^{14}c>0`$ and $`0<\log(2\pi)<2< c`$, hence $`c+\log(2\pi)\le\xi`$ and $`c\le\xi`$. It follows that

   $`\displaystyle -13\xi\le -c-12\xi\le C_d+\log(2\pi)-\log\mathrm{rd}_E\le c+\log(2\pi)-10\xi\le -9\xi\le 0.`$

   Since $`\Omega>0`$, exponentiating gives $`e^{-13\xi}\le\Omega\le 1=e^0`$, establishing both claims.

4. By the [window](grh_log_n_mem_window.md) for $`\log N`$ and the [target interval](grh_log_level_target_mem_icc.md), writing $`\lambda`$ for the logarithmic level target of $`D`$, we have $`m\beta\le\lambda\le\log N\le\lambda+\sqrt\beta\le 29m\beta+\sqrt\beta`$. Since $`\log\beta>0`$ (from part 1) we have $`\beta>1`$, so $`\sqrt\beta<\beta`$, and by the [scale bounds](grh_has_log_bound_scales.md) (parts 1 and 4), $`m\ge e^{\xi/2}>1`$ (since $`\xi>0`$), giving $`\sqrt\beta\le m\beta`$ and hence $`m\beta\le\log N\le 30m\beta`$. By the same [scale bounds](grh_has_log_bound_scales.md), $`m`$ has lower exponent $`\xi/2`$ and upper exponent $`\xi/2+2`$, while $`\beta`$ has exponent $`\log\beta`$ in either direction. The [product and numeral rules](grh_has_log_bound_rules.md) (parts 2 and 5) give lower exponent $`\xi/2+\log\beta`$ for $`m\beta`$ and upper exponent $`30+(\xi/2+2)+\log\beta=\xi/2+\log\beta+32`$ for $`30m\beta`$. Thus $`0< e^{\xi/2+\log\beta}\le m\beta\le\log N\le 30m\beta\le e^{\xi/2+\log\beta+32}`$, which gives both the lower bound and the upper bound $`|\log N|=\log N\le e^{\xi/2+\log\beta+32}`$.

5. By the [numeral and product rules](grh_has_log_bound_rules.md) (parts 2 and 5) and the [scale bounds](grh_has_log_bound_scales.md) (part 1), $`101\beta`$ has upper exponent $`101+\log\beta`$, while $`\log N`$ has lower exponent $`\xi/2+\log\beta`$ by part 4. As noted in part 3, admissibility gives $`\xi\ge 10^{14}c\ge 10^{15}`$, so $`101<\xi/2`$ and hence $`101+\log\beta<\xi/2+\log\beta`$. By [comparison](grh_le_of_has_log_bound.md), $`101\beta\le\log N`$. Since the [chosen level prime](../definitions/grh_data_n_2.md) $`N`$ is prime, $`N>0`$, so exponentiating gives $`e^{101\beta}\le N`$.

6. The [row cardinality identity](grh_card_row_index.md) identifies the cardinality with $`r`$. Substitute in the assumed bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L19-L27)

```lean
instance hasLogBound_varpi (v : D.Φ) (u) :
  D.HasLogBound u (v (P.ϖ D.s)) (ite u 12 10 * D.logX) := by
  obtain ⟨hz, e⟩ := isPrimitiveRoot_zeta.map_of_injective v.embedding.injective,
    v.pos_iff.2 (P.relDifferentGen_ne_zero _)
  simp [↓infinitePlace_apply_varpi, ← v.norm_embedding_eq, ← eval_map_apply,
    ← expand_towerDeg_cyclotomic, ← derivative_map,
    derivative_expand, hz.norm'_eq_one out, pos, -norm_pos_iff] at *
  exact Real.exp_log e ▸ .of_mem_Icc (a := by grind [Data, c, single_le_sum,
            (mem_primitiveRoots one_le).2 (hz.pow one_le (mul_comm ..))])
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L30-L33)

```lean
instance hasLogBound_rootDisc (u) : D.HasLogBound u D.rootDisc (ite u 12 10 * D.logX) := have :=
    (D.hasLogBound_varpi · u |>.1); ⟨by split <;> apply le_of_pow_le_pow_left₀ (ne D.f) <;> simp_all
    [↓pow_abs, ↓← prod_varpi_eq_rootDiscr_pow, abs_prod,
    ← Finset.card_univ, ← prod_const, prod_le_prod₀, Real.exp_pos, rootDiscr_pos, le_of_lt]⟩
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L128-L129)

```lean
instance {u} : D.HasLogBound u (P.bigOmega D.s) (ite u 0 (-13 * D.logX)) :=
  bigOmega.eq_1 .. ▸ .of_mem_Icc (a := by grind [Data, c, sum_nonneg])
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L164-L165)

```lean
instance {u} : D.HasLogBound u (.log D.N) (D.logX / 2 + D.logB.log + ite u 32 0) :=
  .of_mem_Icc _ _ D.log_N_mem_Icc
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L169-L170)

```lean
instance : D.HasLogLower D.N (101 * D.logB) :=
  ⟨(Real.le_log_iff_exp_le (HasLogBound.pos D)).1 D.le_of_hasLogBound⟩
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L276-L277)

```lean
instance {u l} [D.HasLogBound u D.r l] : D.HasLogBound u (Fintype.card D.RowIndex) l :=
  D.card_rowIndex ▸ ‹_›
```
