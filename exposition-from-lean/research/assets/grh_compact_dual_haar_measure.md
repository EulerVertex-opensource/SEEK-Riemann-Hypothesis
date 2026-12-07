---
type: lemma
title: "Cayley-chart facts for the compact-dual Haar measure"
status: draft
source:
  kind: note
depends_on: [grh_is_haar_measure_haar_u]
uses_definitions: [grh_skew_of_real, grh_cayley_denom, grh_cayley_chart, grh_haar_u, grh_sphere_density]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "measureSpaceU"
  module: "Lib.DiscreteSeries.Haar.CompactDualMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/CompactDualMeasure.lean"
  lines: "50-183"
---

## Statement

**Setting.** Let $`I`$ be a finite set of size $`d`$. For $`y\in M_I(\mathbb R)`$, let $`S(y)`$ be its [skew-Hermitian coordinate matrix](../definitions/grh_skew_of_real.md), and for $`J\in M_I(\mathbb C)`$ put $`D_J(y)=1-\tfrac12J^{-1}S(y)`$, the [Cayley denominator](../definitions/grh_cayley_denom.md). A singular matrix has inverse zero in these formulas. For a Hermitian involution $`J`$ (so $`J^*=J`$ and $`J^2=1`$), write $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$ and $`C_J(y)=2D_J(y)^{-1}-1`$ for its [Cayley chart](../definitions/grh_cayley_chart.md). In particular $`C_J(y)=-1`$ on the singular locus. Write $`V_j=\prod_{0\le i< j}\frac{2\pi^{i+1}}{i!}`$.

1. For a Hermitian involution $`J`$, the designated volume on $`U(J)`$ is the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_J`$. Explicitly, on $`\Omega_J=\{y:\det D_J(y)\ne0\}`$, weight real matrix Lebesgue measure by $`\bigl(|\det J|\,|\det D_J(y)|^2\bigr)^{-d}/V_d`$ and push it forward by $`C_J`$.
2. For every $`j\in\mathbb N`$, $`V_j>0`$.
3. For every real matrix $`y`$, $`\det D_1(y)\ne0`$.
4. For a Hermitian involution $`J`$, the full map $`C_J:M_I(\mathbb R)\to U(J)`$ is Borel measurable.
5. For every fixed complex matrix $`J`$, the map $`y\mapsto D_J(y)`$ is continuous.
6. For a Hermitian involution $`J`$, $`\mu_J`$ is $`\sigma`$-finite.

The left Haar property of this designated volume, including finiteness on compact sets and positivity on nonempty open sets, is proved in [The Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md).

## Proof

1. The choice of volume assigns precisely $`\mu_J`$ to $`U(J)`$. Since $`J^2=1`$ gives $`|\det J|=1`$ and $`\det D_J(y)\ne0`$ on $`\Omega_J`$, while $`V_d>0`$ by part 2, the density in the definition of $`\mu_J`$ agrees on $`\Omega_J`$ with the strictly positive finite quantity $`\bigl(|\det J|\,|\det D_J(y)|^2\bigr)^{-d}/V_d`$. Pulling the weighted Lebesgue measure back along the inclusion $`\Omega_J\hookrightarrow M_I(\mathbb R)`$ restricts it to $`\Omega_J`$, and pushing forward by $`C_J`$ yields the stated formula.
2. Each factor is the [sphere density](../definitions/grh_sphere_density.md) in dimension $`i+1`$ evaluated at $`1`$. The displayed factors are strictly positive, and the empty product equals one.
3. From the defining entry formula for $`S(y)`$, on the diagonal $`\overline{S(y)_{aa}}=\overline{iy_{aa}}=-iy_{aa}=-S(y)_{aa}`$, and for $`a\ne b`$, $`\overline{S(y)_{ba}}=\bigl((1-i)y_{ba}-(1+i)y_{ab}\bigr)/\sqrt2=-S(y)_{ab}`$; hence $`S(y)^*=-S(y)`$. Since $`1^{-1}=1`$, we obtain $`D_1(y)+D_1(y)^*=\bigl(1-\tfrac12 S(y)\bigr)+\bigl(1+\tfrac12 S(y)\bigr)=2\cdot 1`$, which is positive definite. If $`D_1(y)v=0`$ for some $`v\in\mathbb C^I`$, then $`2\|v\|^2=v^*\bigl(D_1(y)+D_1(y)^*\bigr)v=v^*D_1(y)v+(D_1(y)v)^*v=0`$, so $`v=0`$. Thus $`D_1(y)`$ is invertible and $`\det D_1(y)\ne0`$.
4. For every $`g\in U(J)`$, the relation $`g^*Jg=J`$ with $`J^2=1`$ yields $`g^{-1}=Jg^*J`$, which is continuous in the entries of $`g`$. Thus the subspace topology on $`U(J)`$ inherited from $`\mathrm{GL}_I(\mathbb C)`$ agrees with that inherited from $`M_I(\mathbb C)`$, and its Borel $`\sigma`$-algebra is induced by the matrix inclusion $`U(J)\hookrightarrow M_I(\mathbb C)`$. On $`M_I(\mathbb C)`$, the total matrix inverse is $`A^{-1}=(\det A)^{-1}\mathrm{adj}(A)`$ with the convention $`0^{-1}=0`$ (which vanishes when $`\det A=0`$). The entries of $`\mathrm{adj}(A)`$ and $`\det A`$ are polynomials in the entries of $`A`$, hence continuous, while the total reciprocal $`z\mapsto z^{-1}`$ on $`\mathbb C`$ is continuous on the open set $`\mathbb C\setminus\{0\}`$ and constant on $`\{0\}`$, hence Borel measurable. Composing with the continuous map $`y\mapsto D_J(y)`$ from part 5 and forming $`2D_J(y)^{-1}-1`$ yields a Borel measurable map $`M_I(\mathbb R)\to M_I(\mathbb C)`$ taking values in $`U(J)`$; hence $`C_J\colon M_I(\mathbb R)\to U(J)`$ is Borel measurable on the whole domain.
5. The map $`S\colon M_I(\mathbb R)\to M_I(\mathbb C)`$ is real-linear on a finite-dimensional real vector space, hence continuous. Left multiplication by the fixed matrix $`J^{-1}`$ (which is $`0`$ when $`J`$ is singular), scalar multiplication by $`\tfrac12`$, and subtraction from $`1`$ are continuous on $`M_I(\mathbb C)`$, so $`y\mapsto D_J(y)=1-\tfrac12 J^{-1}S(y)`$ is continuous.
6. By part 5 and continuity of the determinant, $`\Omega_J=\{y\in M_I(\mathbb R):\det D_J(y)\ne0\}`$ is open (hence Borel) in $`M_I(\mathbb R)`$. Since $`J^2=1`$ gives $`|\det J|=1`$ and $`V_d>0`$ by part 2, the density $`w_J(y)=\bigl(|\det J|\,|\det D_J(y)|^2\bigr)^{-d}/V_d`$ is continuous (hence Borel measurable), strictly positive, and finite everywhere on $`\Omega_J`$. Let $`\nu`$ be the restriction of $`w_J\,d\lambda`$ to $`\Omega_J`$, where $`\lambda`$ is product Lebesgue measure on $`M_I(\mathbb R)`$. For integers $`m,k\ge1`$, put $`K_m=\{y\in M_I(\mathbb R):|y_{ab}|\le m\text{ for all }a,b\in I\}`$ and $`E_{m,k}=\{y\in\Omega_J\cap K_m:w_J(y)\le k\}`$. Each $`K_m`$ is compact with $`\lambda(K_m)=(2m)^{d^2}<\infty`$, so each $`E_{m,k}`$ is a Borel subset of $`\Omega_J`$ with $`\nu(E_{m,k})=\int_{E_{m,k}}w_J\,d\lambda\le k\,\lambda(K_m)<\infty`$, and $`\bigcup_{m,k\ge1}E_{m,k}=\Omega_J`$ because $`I`$ is finite and $`w_J`$ is finite on $`\Omega_J`$.

   We next show that $`C_J|_{\Omega_J}\colon\Omega_J\to U(J)`$ is injective. For $`y\in\Omega_J`$, set $`g=C_J(y)=2D_J(y)^{-1}-1`$. Then $`g+1=2D_J(y)^{-1}`$ is invertible with inverse $`(g+1)^{-1}=\tfrac12 D_J(y)`$, so $`1-2(g+1)^{-1}=1-D_J(y)=\tfrac12 J^{-1}S(y)`$. Multiplying on the left by $`2J`$ (using $`JJ^{-1}=1`$ since $`J^2=1`$) recovers $`S(y)=2J\bigl(1-2(g+1)^{-1}\bigr)`$. From the defining entry formula for $`S(y)`$, every entry of $`y`$ is recovered from $`S(y)`$: on the diagonal, $`S(y)_{aa}=i y_{aa}`$ gives $`y_{aa}=\mathrm{Im}S(y)_{aa}`$; off the diagonal ($`a\ne b`$), $`S(y)_{ab}=\bigl((1+i)y_{ab}-(1-i)y_{ba}\bigr)/\sqrt2=\bigl((y_{ab}-y_{ba})+i(y_{ab}+y_{ba})\bigr)/\sqrt2`$, so $`y_{ab}=\bigl(\mathrm{Re}S(y)_{ab}+\mathrm{Im}S(y)_{ab}\bigr)/\sqrt2`$. Thus $`y`$ is uniquely determined by $`C_J(y)`$, proving injectivity on $`\Omega_J`$.

   Because $`\Omega_J`$ is open in the Polish space $`M_I(\mathbb R)\cong\mathbb R^{d^2}`$, it is a standard Borel space. Likewise, since $`J`$ is invertible, any $`g\in M_I(\mathbb C)`$ satisfying $`g^*Jg=J`$ is automatically invertible (with $`g^{-1}=Jg^*J`$), so $`U(J)=\{g\in M_I(\mathbb C):g^*Jg=J\}`$ is a closed subspace of the Polish space $`M_I(\mathbb C)\cong\mathbb C^{d^2}`$ (and, as in part 4, its subspace topology agrees with that inherited from $`\mathrm{GL}_I(\mathbb C)`$); hence $`U(J)`$ is Polish and standard Borel. The restriction $`C_J|_{\Omega_J}\colon\Omega_J\to U(J)`$ is Borel measurable by part 4 and injective, so by the Lusin–Souslin theorem it maps every Borel subset of $`\Omega_J`$ to a Borel subset of $`U(J)`$. In particular, each $`F_{m,k}:=C_J(E_{m,k})`$ ($`m,k\ge1`$) and $`C_J(\Omega_J)`$, hence also $`F_\infty:=U(J)\setminus C_J(\Omega_J)`$, are Borel subsets of $`U(J)`$. By injectivity of $`C_J|_{\Omega_J}`$, we have $`(C_J|_{\Omega_J})^{-1}(F_{m,k})=E_{m,k}`$, so by the pushforward definition in part 1, $`\mu_J(F_{m,k})=\nu(E_{m,k})<\infty`$; similarly $`(C_J|_{\Omega_J})^{-1}(F_\infty)=\emptyset`$, so $`\mu_J(F_\infty)=\nu(\emptyset)=0<\infty`$. Since $`\bigcup_{m,k\ge1}F_{m,k}=C_J(\Omega_J)`$, the countable family $`\{F_{m,k}:m,k\ge1\}\cup\{F_\infty\}`$ covers $`U(J)`$ by Borel sets of finite $`\mu_J`$-measure, proving that $`\mu_J`$ is $`\sigma`$-finite.

## Formalization

[Parts 1–3, lines 50–55](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L50-L55)

```lean
instance measureSpaceU : MeasureSpace (U J) := ⟨haarU J⟩

@[simp] lemma volU_pos j : 0 < volU j := by delta volU; positivity

@[simp] lemma det_cayleyDenom_one_ne_zero : (cayleyDenom 1 y).det ≠ 0 :=
  IsAccretive.det_ne_zero (by norm_num [IsAccretive, PosDef.ofNat])
```

[Parts 4–5, lines 64–68](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L64-L68)

```lean
@[fun_prop] lemma measurable_cayleyChart : Measurable (cayleyChart J) := by
  simp [measurable_comap_iff, Matrix.inv_def, val_cayleyChart_coe]; fun_prop

omit [IsHermInvolution J] in
@[fun_prop] lemma continuous_cayleyDenom : Continuous (cayleyDenom J) := by fun_prop [cayleyDenom]
```

[Part 6, local σ-finiteness proof inside the Haar instance, lines 182–183](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L182-L183)

```lean
  have : SigmaFinite (haarU J) := by apply_rules [(measurePreserving_subtype_coe
    _).sigmaFinite, measurableEmbedding_cayleyChart.sigmaFinite_map]; measurability
```
