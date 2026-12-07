---
type: lemma
title: "Dimension and shortness bounds for the ramifying operator"
status: draft
source:
  kind: note
depends_on: [grh_finrank_ker_one_sub_central_gen_le, grh_scalar_fin_central_gen_mem, lib_finite_class_number, grh_kf_le_local_level, grh_weyl_gauge_mul, grh_weyl_norm_sq_nonneg, grh_mem_kf, grh_level_of_le_kf, grh_pi_g_bar_ne_zero, grh_pi_mul_star, grh_principal_level_le_column_level]
uses_definitions: [grh_ramifying_op, grh_data_n_2, grh_column, grh_is_short, grh_central_rep, grh_central_gen, grh_parameters_2, grh_data_2, grh_column_level, grh_integral_forms_at, grh_kf, grh_chosen_level, grh_pi_g_bar, grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.ramifyingOp_finrank_comap_and_short"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "236-246"
  statement_hash: "3a1d858f9268"
  proof_hash: "3e0f8ea26982"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Write $`V=\mathcal C_D`$ for the [space of level-invariant columns](../definitions/grh_column.md), the complex vector space of algebraic forms on the standard definite unitary space indexed by the basis index set $`X_0`$ at stage $`0`$, of weight $`(\kappa,0)`$ and fixed under right translation by the [column congruence subgroup](../definitions/grh_column_level.md) $`K^{\mathrm{col}}_0`$, where $`\kappa`$ is the column-multiplicity datum of $`D`$. Let $`N`$ be the [chosen prime level](../definitions/grh_data_n_2.md). Let $`s`$ be a finite subset of the finite places of the CM field $`E`$ of $`D`$ dividing $`\pi`$, and let $`p`$ be a complex linear subspace of $`V`$.

For each $`w\in s`$, let $`z_w`$ be right translation on $`V`$ by the scalar matrix associated to the [chosen norm-one finite adele](../definitions/grh_central_gen.md) $`z_w^{\mathrm{ad}}`$. Let $`R_s=\prod_{w\in s}(I-z_w)`$ be the [ramifying operator](../definitions/grh_ramifying_op.md), with $`R_\varnothing=I`$. Then

```math
\dim_{\mathbb C} R_s^{-1}(p)\le \dim_{\mathbb C}p+|s|(N-1)^{-1}\dim_{\mathbb C}V,
```

where $`R_s^{-1}(p)=\{v\in V:R_sv\in p\}`$ and the inequality is taken in $`\mathbb R`$.

Moreover, for every $`B\in\mathbb R`$ and every $`\varphi\in V`$, if the underlying algebraic form of $`\varphi`$ is $`B`$-short [↗](../definitions/grh_is_short.md), then the underlying algebraic form of $`R_s\varphi`$ is $`4^{|s|}B`$-short. A form $`\psi`$ is $`B`$-short if, for every natural prime $`q`$, every $`q`$-adic place $`\iota:\mathbb C\to\mathbb C_q`$, and every $`g`$ in the finite adelic unitary group, the Weyl gauge of $`\psi(g)`$ at $`g`$ for $`\iota`$ is at most $`1`$. In addition, for every field automorphism $`\sigma`$ of $`\mathbb C`$ and every such $`g`$, the vector $`\xi=\sigma\circ\psi(g)`$ satisfies $`\mathrm{Re}(\xi^*G_{\mathrm{Weyl}}\xi)\le B`$, where $`G_{\mathrm{Weyl}}`$ is the Weyl Gram matrix.

## Proof

We first show that $`V`$ is finite-dimensional. Let $`E^+`$ be the maximal totally real subfield of the CM field $`E`$, and let $`U`$ be the standard definite unitary linear algebraic group over $`E^+`$ attached to the Hermitian form $`I_{X_0}`$ on $`E^{X_0}`$, so that for every $`E^+`$-algebra $`R`$ its group of $`R`$-points is $`U(R)=\{g\in\mathrm{GL}_{X_0}(E\otimes_{E^+}R)\mid g^*g=I_{X_0}\}`$, where $`g^*=\bar g^{\mathsf T}`$ uses CM conjugation on the first factor $`E`$. Under the identification $`E\otimes_{E^+}\mathbb A_{E^+,f}\cong\mathbb A_{E,f}`$, write $`G_f=G_f(E,X_0)=U(\mathbb A_{E^+,f})=\{g\in\mathrm{GL}_{X_0}(\mathbb A_{E,f})\mid g^*g=I_{X_0}\}`$ for its finite adelic points, write $`\Gamma=\{\gamma\in\mathrm{GL}_{X_0}(E)\mid \bar\gamma^{\mathsf T}\gamma=I_{X_0}\}=U(E^+)`$ for its group of $`E^+`$-rational points with diagonal embedding $`\iota_f\colon\Gamma\to G_f`$, and write $`K_0=K_f(E,X_0)\le G_f`$ for the [integral subgroup](../definitions/grh_kf.md). In $`\mathbb A_{E,f}`$, the subring $`\widehat{\mathcal O}_E=\prod_v\mathcal O_v`$ of everywhere integral finite adeles is compact (by Tychonoff's theorem, as a product of compact valuation rings) and open (by definition of the restricted product topology). By the [entrywise criterion for membership](grh_mem_kf.md) in $`K_0`$, an element $`g\in G_f`$ lies in $`K_0`$ if and only if every entry of $`g`$ belongs to $`\widehat{\mathcal O}_E`$. Since $`X_0`$ is finite, $`K_0`$ is open in $`G_f`$. Moreover, a square matrix $`g\in M_{X_0}(\mathbb A_{E,f})`$ over the commutative ring $`\mathbb A_{E,f}`$ satisfying $`g^*g=I_{X_0}`$ has $`\det(g^*)\det(g)=1`$ and is therefore invertible with $`g^{-1}=g^*`$. Hence $`G_f=\{g\in M_{X_0}(\mathbb A_{E,f})\mid g^*g=I_{X_0}\}`$ is closed in the Hausdorff space $`M_{X_0}(\mathbb A_{E,f})`$ (as $`g\mapsto g^*g`$ is continuous), and its subspace topology from $`\mathrm{GL}_{X_0}(\mathbb A_{E,f})`$ agrees with that from $`M_{X_0}(\mathbb A_{E,f})`$ because $`g\mapsto g^*`$ is continuous. Thus $`K_0=G_f\cap M_{X_0}(\widehat{\mathcal O}_E)`$ is a closed subset of the compact space $`M_{X_0}(\widehat{\mathcal O}_E)`$ and is therefore compact.

Next, we verify that $`K^{\mathrm{col}}_0`$ is an open compact subgroup of $`G_f`$. By definition of $`K^{\mathrm{col}}_0`$ and [containment of the chosen level](grh_level_of_le_kf.md) in $`K_0`$, we have $`K^{\mathrm{col}}_0\le K_{\mathrm{chosen}}\le K_0`$, where $`K_{\mathrm{chosen}}`$ is the [congruence subgroup at the chosen finite places](../definitions/grh_chosen_level.md). Let $`\overline{\pi_G}\in\mathcal O_E`$ be the [conjugate level element](../definitions/grh_pi_g_bar.md) and set $`\alpha=\overline{\pi_G}\,\pi\in\mathcal O_E`$. Since [the conjugate level element is nonzero](grh_pi_g_bar_ne_zero.md) and [the norm identity](grh_pi_mul_star.md) gives $`\pi\overline{\pi}=N\ne 0`$ (as $`N`$ is prime), we have $`\alpha\ne 0`$ in the integral domain $`\mathcal O_E`$. Hence $`\alpha`$ is invertible in $`E`$ and therefore a unit in $`\mathbb A_{E,f}`$, so multiplication by $`\alpha`$ is a homeomorphism of $`\mathbb A_{E,f}`$ (with inverse multiplication by $`\alpha^{-1}`$) and $`\alpha\widehat{\mathcal O}_E`$ is open in $`\mathbb A_{E,f}`$. Inside the open subgroup $`K_0`$, the [principal congruence subgroup](../definitions/grh_principal_level.md) $`K(\alpha)=\{g\in K_0:\forall i,j\in X_0,\ (g-I_{X_0})_{i,j}\in\alpha\widehat{\mathcal O}_E\}`$ is cut out by finitely many continuous entry conditions, so $`K(\alpha)`$ is open in $`G_f`$. By [containment of the principal level in the column level](grh_principal_level_le_column_level.md) at stage $`0`$, we have $`K(\alpha)\le K^{\mathrm{col}}_0`$. Hence $`K^{\mathrm{col}}_0`$ is a union of open cosets of $`K(\alpha)`$ and is open in $`G_f`$. Because every open subgroup of a topological group is also closed (its complement is a union of open cosets), $`K^{\mathrm{col}}_0`$ is a closed subset of the compact group $`K_0`$ and therefore compact.

For the linear algebraic group $`U`$ over $`E^+`$ and the open compact subgroup $`K^{\mathrm{col}}_0\le G_f=U(\mathbb A_{E^+,f})`$, [the finiteness condition](../library/borel_finiteness_properties/assets/lib_finite_class_number.md) on class numbers of linear algebraic groups implies that the double-coset space $`\iota_f(\Gamma)\backslash G_f/K^{\mathrm{col}}_0=U(E^+)\backslash U(\mathbb A_{E^+,f})/K^{\mathrm{col}}_0`$ is finite. Choose representatives $`g_1,\dots,g_m\in G_f`$ for these finitely many double cosets. Let $`W`$ be the coefficient space of the weight representation $`\rho_{\kappa,0}`$; since $`E`$ has finitely many infinite places and $`X_0`$ is finite, $`W`$ is indexed by a finite family of standard tableaux and is therefore a finite-dimensional complex vector space. Consider the $`\mathbb C`$-linear evaluation map $`\mathrm{ev}\colon V\to W^m`$, $`\varphi\mapsto(\varphi(g_1),\dots,\varphi(g_m))`$. If $`\varphi\in\ker(\mathrm{ev})`$ and $`g\in G_f`$ is arbitrary, write $`g=\iota_f(\gamma)g_r k`$ with $`\gamma\in\Gamma`$, $`1\le r\le m`$, and $`k\in K^{\mathrm{col}}_0`$. By right $`K^{\mathrm{col}}_0`$-invariance of $`\varphi\in V`$ and left $`\Gamma`$-equivariance of algebraic forms,

```math
\varphi(g)=\varphi(\iota_f(\gamma)g_r k)=\varphi(\iota_f(\gamma)g_r)=\rho_{\kappa,0}(\gamma)\varphi(g_r)=0.
```

Hence $`\varphi=0`$, so $`\mathrm{ev}`$ is injective and $`V`$ embeds into the finite-dimensional space $`W^m`$. Therefore $`V`$ is finite-dimensional.

For any finite place $`w`$ of $`E`$ dividing $`\pi`$, set $`A_w=I-z_w`$, and put $`c=(N-1)^{-1}\dim_{\mathbb C}V`$. For any subspace $`q\subseteq V`$, the restriction of $`A_w`$ to $`A_w^{-1}(q)`$ has image $`q\cap A_w(V)\subseteq q`$ and kernel $`\ker A_w`$ (since $`0\in q`$ implies $`\ker A_w\subseteq A_w^{-1}(q)`$). Since $`V`$ is finite-dimensional, rank–nullity and the [dimension bound for columns fixed by the central generator](grh_finrank_ker_one_sub_central_gen_le.md) therefore give

```math
\dim_{\mathbb C} A_w^{-1}(q)
=\dim_{\mathbb C}\ker A_w+\dim_{\mathbb C}(q\cap A_w(V))
\le c+\dim_{\mathbb C}q.
```

We prove both assertions by induction on $`s`$, keeping $`p`$ arbitrary. For the empty set, $`R_\varnothing=I`$, so its inverse image of $`p`$ is $`p`$ and the shortness bound is unchanged because $`4^0=1`$.

Suppose the assertions hold for $`s`$ and let $`w\notin s`$ be a place dividing $`\pi`$. The operators $`z_w`$ commute because they come from a [representation of the abelian group of norm-one finite adeles](../definitions/grh_central_rep.md). Thus the product defining the ramifying operator gives $`R_{s\cup\{w\}}=A_w\circ R_s`$. Its inverse image of $`p`$ is $`R_s^{-1}(A_w^{-1}(p))`$. The induction hypothesis applied to the subspace $`A_w^{-1}(p)`$, followed by the one-place estimate, gives

```math
\dim_{\mathbb C}R_{s\cup\{w\}}^{-1}(p)
\le \dim_{\mathbb C}A_w^{-1}(p)+|s|c
\le \dim_{\mathbb C}p+(|s|+1)c.
```

Now let $`B\in\mathbb R`$ and let $`\varphi\in V`$ have $`B`$-short underlying form. By induction, the underlying form of $`R_s\varphi`$ is $`4^{|s|}B`$-short. Since [the chosen central scalar lies in the integral subgroup supported at a place and its conjugate](grh_scalar_fin_central_gen_mem.md), the scalar matrix defining $`z_w`$ belongs to the integral subgroup $`K_w=K_0\cap G_{f,\{w\}}`$ supported at $`w`$ and its conjugate, and in particular lies in $`K_0`$. Write $`a`$ for this scalar matrix, $`\psi`$ for the underlying form of $`R_s\varphi`$, and $`C=4^{|s|}B`$. The underlying form of $`R_{s\cup\{w\}}\varphi=A_w R_s\varphi`$ takes the value $`\psi(g)-\psi(ga)`$ at $`g`$. Fix a natural prime $`q`$ and a $`q`$-adic place $`\iota\colon\mathbb C\to\mathbb C_q`$. Since $`a\in K_0`$, the [local-level inclusion](grh_kf_le_local_level.md) applied to the places above $`q`$ shows that $`a`$ is integral above $`q`$. By [right invariance of the Weyl gauge](grh_weyl_gauge_mul.md), for every $`g\in G_f`$ the gauge of $`\psi(ga)`$ at $`g`$ equals its gauge at $`ga`$, which is at most $`1`$ by $`C`$-shortness of $`\psi`$. Thus both $`\psi`$ and its right translate $`g\mapsto\psi(ga)`$ (the underlying algebraic form of $`z_w R_s\varphi`$) belong to the [valuation-ring submodule of integral forms](../definitions/grh_integral_forms_at.md) for the full space of algebraic forms at the identity. Since this is an $`\mathcal O_\iota`$-submodule, their difference belongs to it as well, giving the gauge bound for every such embedding.

For any field automorphism $`\sigma`$ of $`\mathbb C`$ and any $`g\in G_f`$, put $`x=\sigma\circ\psi(g)`$, $`y=\sigma\circ\psi(ga)`$, and $`Q(v)=\mathrm{Re}(v^*G_{\mathrm{Weyl}}v)`$. Since $`\sigma`$ is a ring automorphism, $`\sigma\circ(\psi(g)-\psi(ga))=x-y`$. Shortness of $`\psi`$ gives $`Q(x),Q(y)\le C`$. Expanding $`(x-y)^*G_{\mathrm{Weyl}}(x-y)+(x+y)^*G_{\mathrm{Weyl}}(x+y)=2x^*G_{\mathrm{Weyl}}x+2y^*G_{\mathrm{Weyl}}y`$ and taking real parts yields $`Q(x-y)=2Q(x)+2Q(y)-Q(x+y)`$. Since $`x+y`$ lies in the same Weyl coefficient space $`W`$, [nonnegativity of the squared Weyl norm](grh_weyl_norm_sq_nonneg.md) gives $`Q(x+y)\ge 0`$. Hence $`Q(x-y)\le 2C+2C=4C=4^{|s|+1}B=4^{|s\cup\{w\}|}B`$, completing the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L236-L246)

```lean
/-- Let T = ∏_{w∈s}(1 − z_w) (`Data.ramifyingOp`), s a set of primes dividing π. For a subspace p of
columns, dim T⁻¹p ≤ dim p + |s|·dim(columns)/(N − 1), and T makes B-short columns 4^{|s|}B-short. -/
lemma ramifyingOp_finrank_comap_and_short s p : finrank ℂ (Submodule.comap (D.ramifyingOp s) p) ≤
  finrank ℂ p + #s * (D.N - 1 : ℝ)⁻¹ *
  finrank ℂ D.Column ∧ ∀ B φ, IsShort B φ.1 → IsShort (4 ^ #s * B) (D.ramifyingOp s φ).1 := by
  induction' s using cons_induction with w s _ a generalizing p
  rw [(by simp [ramifyingOp] : D.ramifyingOp ∅ = 1)]; simp; rfl
  erw [card_cons, ramifyingOp, prod_cons, map_mul, map_sub, map_one, asAlgebraHom_of,
    p.comap_comp (D.ramifyingOp s)]
  use by grw [(a _).1, (by simpa [↓← finrank_eq_rank, ← Nat.cast_add] using
    (1 - D.centralRep (D.centralGen w)).lift_rank_comap_le :), Nat.cast_add,
    finrank_ker_one_sub_centralGen_le]; grind, by simpa [pow_succ', mul_assoc] using!
    ((a p).2 · · · |>.sub_translate (scalarFin_centralGen_mem ..).1)
```
