---
type: definition
title: "Filling data attached to admissible data"
status: draft
depends_on: [grh_filling_2, grh_pi_idele, grh_is_conj_apart, grh_data_chosen, grh_is_chosen, grh_data_2, grh_shape_k, grh_data_shape, grh_data_e, grh_data_x, grh_data_n_2, grh_log_level_target, grh_data_pi, grh_column_level, grh_level_of_2, grh_bessel_system, grh_filling_is_bessel, grh_param_w, grh_data_kappa, grh_row_parameter, grh_basis_number, grh_tops, grh_is_cut_pair, grh_has_schur_bound, grh_bessel_index, grh_has_band_limits, grh_schur_2, grh_frame_equiv_2, grh_ds_kernel, grh_ds_coeff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.filling"
  module: "New.Filling.FillingData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FillingData.lean"
  lines: "127-140"
  statement_hash: "f5c07619399a"
  proof_hash: "6bd2a76df4c3"
uses_definitions: []
---

## Statement

For every parameter record $`P`$ and every [admissible datum](grh_data_2.md) $`D`$ over $`P`$, we write $`\mathrm{filling}(D)`$ for the following [filling datum](grh_filling_2.md) over $`E`$ with shape $`\mathfrak s=\mathrm{shape}(D)`$, the [shape](grh_data_shape.md) of $`Y_0`$. Here $`E=E(P,s)`$ is the [field attached](grh_data_e.md) to $`D`$, namely $`E=K(\zeta)`$ for $`K=\mathbb Q(i\sqrt{d})`$ and the chosen primitive $`N_1`$-th root of unity $`\zeta`$, where $`N_1=N_1(P,s)`$. The CM type on $`E`$ is the fixed one that chooses, at each infinite place, the embedding lying over the fixed embedding of $`K`$. The shape has $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$ hyperbolic planes, the finite index set $`\kappa`$ of the middle summand $`X_0`$ (the [basis index set](grh_data_x.md) of $`X_0`$), and its last index as distinguished index. Explicitly, $`\kappa`$ is the disjoint union of a set with $`\max(k-1,0)`$ elements and a point $`*`$, with distinguished index $`*`$, and $`k=\max(r+1-m,0)`$. Write $`k=|\kappa|`$, $`n=\varrho+1`$, $`f=|V_E^\infty|`$, and $`\mathrm{rd}(E)`$ for the root discriminant of $`E`$.

Write $`\mathbb A_{E,f}`$ for the finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for their subring of elements integral at every finite place. A finite place $`w`$ corresponds to a nonzero prime ideal $`\mathfrak p_w\subset\mathcal O_E`$. Let $`q(w)`$ be its absolute norm, $`v_w`$ the multiplicative valuation at $`w`$, and $`\mathrm{red}_w\colon\widehat{\mathcal O}_E\to k_w`$ the map that takes the $`w`$-component and reduces it in the residue field $`k_w`$. A bar denotes CM conjugation on elements, adeles, or places.

The data of the filling are assigned as follows.

- The level is the [chosen prime](grh_data_n_2.md) $`N`$. It is the prime given by the admissible data in the logarithmic window at $`\lambda_N`$, the [logarithmic level target](grh_log_level_target.md), with $`N\equiv1\pmod{M_\omega^2}`$, where $`M_\omega=M_\omega(P,s)`$, and $`\log N\in[\lambda_N,\lambda_N+\sqrt{\log b}]`$. The level-prime function on $`\{0,1\}`$ is $`i\mapsto g_i`$, the level primes of $`D`$.
- The idele of the filling is $`\alpha=\pi\in\mathbb A_{E,f}^{\times}`$, the [principal finite idele](grh_pi_idele.md) of the algebraic integer $`\pi`$. Here $`\pi`$ is the [chosen algebraic integer](grh_data_pi.md) with $`\pi\bar\pi=N`$. <!-- lean-cleanup: notation clash -->
- The different generator is $`\varpi=\varpi(P,s)`$. For the $`N_1`$-th cyclotomic polynomial $`C`$, its formula is $`\varpi=uC'(\zeta)\sqrt{-d}`$ in $`\mathcal O_E`$. The factor $`u`$ is a chosen unit with $`\bar u u=1`$ such that $`uC'(\zeta)`$ is fixed by conjugation. The scale is $`b=\exp(\log b)\in\mathbb R`$.
- For each $`i\in\{0,1\}`$, the chosen set is $`\mathcal P_i=\{w\mid g_i\in\mathfrak p_w,\ \overline{\pi_G}\in\mathfrak p_w\}`$, with $`\pi_G`$ mapped from $`\mathcal O_K`$ into $`\mathcal O_E`$ before conjugation. Each set is equipped with its standard structure of a finite set.
- The column level is $`K_c=K^{\mathrm{col}}_0`$, the [column congruence subgroup](grh_column_level.md) at stage $`0`$. In the finite adelic unitary group $`G_f(E,\kappa)=\{a\in\mathrm{GL}_\kappa(\mathbb A_{E,f})\mid a^\dagger a=1\}`$, it is the intersection of $`K_{\mathrm{chosen}}`$ with the condition that the last row is congruent to the last row of the identity modulo $`\pi\widehat{\mathcal O}_E`$. Here $`a^\dagger`$ denotes conjugate transpose, and $`K_{\mathrm{chosen}}`$ is the [congruence level subgroup](grh_level_of_2.md) $`K`$ for the map $`(i,w)\mapsto w`$ on the disjoint union of the chosen sets, with the trivial subgroup as the prescribed reduction. The level condition certifies that $`K_c`$ is open and contained in $`G_f(E,\kappa)\cap\mathrm{GL}_\kappa(\widehat{\mathcal O}_E)`$. If $`\Gamma`$ is the image in $`G_f(E,\kappa)`$ of the rational points of the identity-form unitary group over $`E`$, the automorphism condition certifies $`\Gamma\cap aK_ca^{-1}=\{1\}`$ for every $`a\in G_f(E,\kappa)`$.
- For each infinite place $`v`$ of $`E`$, the Bessel system at $`v`$ is the particular witness $`B_v`$ chosen from the existence of the prescribed local Bessel system at $`v`$. It is a [Bessel system](grh_bessel_system.md) in $`\mathcal B(\mathfrak s,b,f)`$ and satisfies the [Bessel condition](grh_filling_is_bessel.md) for the doubled parameter $`\ell_v=l_W(v)`$ (the [doubled row parameter](grh_param_w.md)), the column multiplicities $`m_v=\kappa_v`$ (the [number of columns of each height](grh_data_kappa.md) at $`v`$), and the fixed [unitary sign frame](../assets/grh_exists_bessel_system.md) $`\mathcal F_{Y_0,D}`$ with [signs](grh_signs_y.md) $`\epsilon_{Y_0}`$. The doubled parameter at a basis index $`i`$ is $`2\,l^{\mathrm{row}}_v(\beta(i))`$, where $`l^{\mathrm{row}}_v`$ is the [row parameter](grh_row_parameter.md) and $`\beta`$ the [chosen numbering of the basis indices](grh_basis_number.md). In terms of the natural-number height $`j`$, the multiplicity $`m_v(j)`$ is $`a`$ when $`j=1`$ and $`v\in \mathrm{Tops}`$ (the [top infinite places](grh_tops.md)), and zero when $`j=1`$ and $`v\notin \mathrm{Tops}`$. For $`j\ne1`$ it is $`\max(w_1(v)-\lfloor(k+t+1)/2\rfloor,0)`$ if $`j=k`$, $`\max(h-(t+1),0)`$ if $`j>k`$ and $`t+1\mid j-k`$, and zero otherwise.

Each selected $`B_v`$ has a finite nonempty index set $`I`$, continuous full and cut functions $`W_{\rm full},W_{\rm cut}\colon G_1\to\mathbb C^I`$, a positive real degree $`\delta`$, and a unitary representation $`\mathrm{rep}\colon U(\kappa)\to U(I)`$. The group $`G_1`$ is the complex unitary group of the form with $`\varrho`$ hyperbolic planes, the identity on $`X_0`$, and Gram entry $`-1`$ on the extra middle vector $`z`$. The functions form a [cut pair](grh_is_cut_pair.md) with parameters $`b,f`$ and $`\mathrm{rep}`$. Every complex $`I\times I`$ matrix commuting with all $`\mathrm{rep}(g)`$ is scalar. The system certifies the [Schur bounds](grh_has_schur_bound.md) for $`W_{\rm full}`$ and $`\mathrm{rep}`$ at every real $`L\ge b^5`$, with factor $`\delta^{-1}|I|`$ in the extended nonnegative reals. It also certifies $`8\,|I_{\mathrm{Bessel}}|\le b`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](grh_bessel_index.md) of $`\mathfrak s`$, and stores a function $`J\colon\mathbb N\times(\mathbb N\to\mathbb C^\times)^2\to\mathbb C`$ such that $`b,W_{\rm cut},\delta,J`$ satisfy the [band limits](grh_has_band_limits.md).

For the Bessel condition, the degree is

```math
\delta=\frac{\displaystyle\prod_i\prod_{j:\,\ell_v(j)<\ell_v(i)}\frac{\ell_v(i)-\ell_v(j)}2}{\displaystyle\prod_{a=0}^{|I_{\mathrm{Bessel}}|-1}a!},
```

where $`i,j`$ range over the basis indices of $`G_1`$'s defining form. For the one-place Weyl index set $`V`$ of multiplicities $`m_v`$, there are mutually inverse complex matrices $`A`$ and $`A'`$ of sizes $`V\times I`$ and $`I\times V`$. For every $`g\in U(\kappa)`$ and $`y\in G_1`$ they satisfy

```math
A W_{\rm full}(\iota(g)y)=S_{m_v}(g^{\mathsf T})^{\mathsf T} A W_{\rm full}(y),
```

where $`\iota`$ acts as $`g`$ on $`X_0`$ and fixes the other basis vectors, and $`S_{m_v}`$ is the one-place instance of the [Schur matrix](grh_schur_2.md). If $`F`$ is the [group isomorphism attached to the sign frame](grh_frame_equiv_2.md) from $`G_1`$ to the unitary group of the diagonal sign form, then for every $`y\in G_1`$ and $`i\in I`$ the kernel condition is

```math
\int e_{\ell_v}(x)\, W_{\rm full}(yF^{-1}(x))_i\,d\mathrm{vol}(x)=W_{\rm full}(y)_i,
```

with integration over the unitary group of the diagonal sign form. The [discrete-series kernel](grh_ds_kernel.md) $`e_{\ell_v}`$ is the formal degree times the conjugate of the [discrete-series coefficient](grh_ds_coeff.md).

The remaining arithmetic conditions of the filling certify the following statements.

- $`N`$ is prime, $`\alpha\bar\alpha=N`$ in $`\mathbb A_{E,f}`$, and the underlying adele of $`\alpha`$ lies in $`\widehat{\mathcal O}_E`$. For every finite place $`w`$, either $`v_w(\alpha_w)=1`$, or both $`q(w)=N`$ and $`v_{\bar w}(\alpha_{\bar w})=1`$.
- For every $`i\in\{0,1\}`$, $`g_i`$ is prime, $`g_i\ne N`$, and $`b^{10}\le g_i\le b^{11}`$. Every $`w\in\mathcal P_i`$ satisfies $`q(w)=g_i`$. The map $`(i,w)\mapsto w`$ on $`\bigsqcup_i\mathcal P_i`$ is injective, and for all $`i,j\in\{0,1\}`$ and $`w\in\mathcal P_i`$, one has $`\bar w\notin\mathcal P_j`$. Each $`\mathcal P_i`$ has cardinality $`f`$.
- For every $`a\in\widehat{\mathcal O}_E`$, with divisibility taken in that ring,

  $`\displaystyle g_0g_1\mid a\quad\Longleftrightarrow\quad\forall(i,w)\in\bigsqcup_{i\in\{0,1\}}\mathcal P_i,\quad \mathrm{red}_w(a)=0\ \land\ \mathrm{red}_w(\bar a)=0.`$

- The different conditions certify $`\bar\varpi=-\varpi`$ and $`\mathfrak D_{\mathcal O_E/\mathbb Z}=(\varpi)`$ as ideals of $`\mathcal O_E`$.

The size conditions certify all of the following inequalities, with natural numbers viewed as real numbers in bounds involving $`b`$ or $`\mathrm{rd}(E)`$.

```math
\begin{gathered}
10^5\le\varrho,\qquad (2^{-1})^\varrho\le(b^{-1})^6,\qquad (\varrho+1)[E:\mathbb Q]\le2^{2\varrho},\\
1000(2\varrho+2)^9\le k,\qquad 1000(2\varrho+2)\le k,\qquad k\le f,\\
(200fk\mathrm{rd}(E))^{1000}\le b,\qquad f\le b/1000,\qquad k\le b,\qquad \mathrm{rd}(E)\le b,\\
\varrho+1\le b,\qquad 1000\le b,\qquad 1\le b,\\
b^{19}\le g_0g_1\le b^{23},\qquad 5\le N,\\
10^{10}n^4\le n^6,\qquad 3n^6+12\le n^7,\qquad n^7\le k.
\end{gathered}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingData.lean#L127-L140)

```lean
/-- The filling data `Filling` attached to the admissible data D: its level N with π̄, primes
g₀, g₁ with chosen places, ϖ, and Bessel systems chosen from `Data.exists_besselSystem`. -/
noncomputable def Data.filling := by refine' (Filling.mk (fintypeChosen := _) _ _ D.piIdele _ _ _ _
  D.classAut_columnLevel_eq_bot (D.exists_besselSystem · |>.choose) (mod_cast D.piIdele_spec.1.symm)
  D.N_prime (by grind [D.piIdele_spec.2, D.isSplitLevel_piPlaces.q_eq]) (coe_mem_Ô _) (⟨D.g_prime ·,
  D.nat_lt_of_hasLogBound.ne⟩) (D.g_mem · |>.1) (D.g_mem · |>.2)
  (@q_eq_g _ D · · ·.2) D.isConjApart_chosen.1 (IsChosen.not_star ·.1 ·.1) (fun r ↦ by
       refine .trans ?_ (.trans (forall_congr' fun i ↦ (dvd_iff_reduceAt_eq_zero
         (Parameters.intValuation_p · (Parameters.not_dvd_N₁_mul_d_of_modEq_one (D.g_modEq_one i)))
         r).trans ?_) Sigma.forall.symm) <;> simp
       use (by grw [← ·]; simp),
         And.elim (Nat.Coprime.cast (by grind [Nat.coprime_primes, Data])).mul_dvd
       use fun h a ⟨_, k⟩ ↦ ⟨h a k, h _ (by simpa)⟩, fun h w k ↦ by_cases (h w ⟨·, k⟩ |>.1) fun n ↦
         star_star w ▸ (h _ ⟨(D.isChosen_star_iff k).2 n, by simpa⟩).2) D.card_chosenPlace P.star_ϖ
  P.different_eq_span_varpi ..) <;> and_intros <;> (try rify [Shape.k, card_X₀,
  finrank_eq_two_mul_card_infinitePlace, inv_pow, pow_mul']) <;> use D.le_of_hasLogBound
```
