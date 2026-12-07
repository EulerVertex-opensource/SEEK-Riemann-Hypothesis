---
type: lemma
title: "Haar measure preservation under two-sided matrix multiplication"
status: draft
source:
  kind: note
depends_on: [lib_haar_measure_uniqueness]
uses_definitions: [grh_haar_u, grh_cayley_chart, grh_cayley_density]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "measurePreserving_haarU"
  module: "Lib.DiscreteSeries.Haar.CompactDualMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/CompactDualMeasure.lean"
  lines: "173-177"
  statement_hash: "12cd6795dabf"
  proof_hash: "05bf39833ab7"
---

## Statement

Let $`n`$ be a finite index set, and let $`J,J'\in M_n(\mathbb C)`$ be Hermitian involutions, so $`K^*=K`$ and $`K^2=I`$ for $`K=J,J'`$. For each such $`K`$, put $`U(K)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Kg=K\}`$ and equip it with the [compact-dual measure](../definitions/grh_haar_u.md) $`\mu_K`$.

Let $`a,b\in\mathrm{GL}_n(\mathbb C)`$, let $`\varepsilon\in\mathbb R^\times`$, and let $`\phi:U(J)\to U(J')`$ be a bijection. Assume that $`b^*(\varepsilon J)b=J'`$ and that $`\phi(g)=agb`$ for every $`g\in U(J)`$. Then $`\phi`$ is measurable and $`\phi_*\mu_J=\mu_{J'}`$.

## Proof

Put $`d=|n|`$ and $`m=d^2`$. The map $`\mathrm{sk}`$ is a real-linear bijection from $`M_n(\mathbb R)`$ onto the space $`\mathfrak h`$ of skew-Hermitian matrices, both of real dimension $`m`$. For a Hermitian involution $`K`$ we have $`(\det K)^2=1`$, so $`\lvert\det K\rvert=1`$. For $`g\in U(K)`$ the tangent space is $`T_gU(K)=g\,\mathfrak u(K)`$ with $`\mathfrak u(K)=\{X:X^*K+KX=0\}`$, and $`X\mapsto KX`$ maps $`\mathfrak u(K)`$ bijectively onto $`\mathfrak h`$. Hence

```math
\omega_K(g)\colon T_gU(K)\to M_n(\mathbb R),\qquad v\longmapsto\mathrm{sk}^{-1}\bigl(Kg^{-1}v\bigr),
```

is a real-linear isomorphism depending smoothly on $`g`$. Let $`\nu_K`$ be the measure on the Lie group $`U(K)`$ defined by the smooth positive density $`\lvert\det\omega_K\rvert`$: in a local parametrization $`p\mapsto\Phi(p)`$ from an open subset of $`\mathbb R^m`$ it has density $`\lvert\det(\omega_K(\Phi(p))\circ d\Phi_p)\rvert\,dp`$. It is $`\sigma`$-finite.

**Claim.** For $`X\in\mathrm{GL}_d(\mathbb C)`$, the real-linear map $`T_X(Y)=X^*YX`$ of $`\mathfrak h`$ has $`\det T_X=\lvert\det X\rvert^{2d}`$.

*Proof.* $`X\mapsto\det T_X`$ is a continuous homomorphism $`\mathrm{GL}_d(\mathbb C)\to\mathbb R^\times`$ with value $`1`$ at $`X=1`$, so it is positive since $`\mathrm{GL}_d(\mathbb C)`$ is connected. For unitary $`X`$, $`T_X`$ preserves the inner product $`\mathrm{tr}(Y^*Z)`$, so $`\det T_X=1`$. For $`X=\mathrm{diag}(x_1,\dots,x_d)`$ with $`x_i>0`$, $`T_X`$ multiplies the imaginary diagonal entry $`Y_{ii}`$ by $`x_i^2`$ and the complex entry $`Y_{ij}`$, $`i< j`$, by $`x_ix_j`$, so $`\det T_X=\prod_ix_i^2\prod_{i< j}x_i^2x_j^2=\prod_ix_i^{2d}`$. The polar decomposition gives the general case. $`\square`$

**Step 1: $`\mu_K=\mathrm{vol}U(d)^{-1}\,\nu_K`$ for $`K=J,J'`$.** Write $`B=B_K(y)`$ and $`S=\mathrm{sk}(y)`$. On $`\Omega_K`$ the [Cayley chart](../definitions/grh_cayley_chart.md) $`C=C_K(y)=2B^{-1}-1`$ satisfies $`C+1=2B^{-1}`$, so it maps $`\Omega_K`$ into the open set $`U^0_K=\{g\in U(K):\det(g+1)\ne0\}`$, with smooth inverse $`g\mapsto\mathrm{sk}^{-1}\bigl(2K(1-2(g+1)^{-1})\bigr)`$; thus $`C_K`$ is a diffeomorphism $`\Omega_K\to U^0_K`$. From $`dB=-\tfrac12K\mathrm{sk}(v)`$ we get $`dC_y(v)=B^{-1}K\mathrm{sk}(v)B^{-1}`$. Since $`C^{-1}=KC^*K`$ and $`B^*K+KB=(K+\tfrac12S)+(K-\tfrac12S)=2K`$, i.e. $`(2-B^*)K=KB`$,

```math
KC^{-1}dC_y(v)=(2B^{-*}-1)KB^{-1}K\mathrm{sk}(v)B^{-1}=B^{-*}\mathrm{sk}(v)B^{-1}.
```

By the Claim, $`\lvert\det(\omega_K(C(y))\circ dC_y)\rvert=\lvert\det B_K(y)\rvert^{-2d}=D_K(y)`$, the [Cayley density](../definitions/grh_cayley_density.md), using $`\lvert\det K\rvert=1`$. By the change of variables formula, the restriction of $`\nu_K`$ to $`U^0_K`$ is the push-forward under $`C_K`$ of $`D_K\,d\lambda`$ on $`\Omega_K`$. Since $`D_K>0`$ on $`\Omega_K`$, this push-forward is $`\mathrm{vol}U(d)\cdot\mu_K`$ by the [definition of the measure](../definitions/grh_haar_u.md). It remains to show that $`Z=U(K)\setminus U^0_K`$ is $`\nu_K`$-null. For $`s\in\mathbb T`$, the map $`g\mapsto sg`$ preserves $`U(K)`$ and $`\omega_K`$, since $`K(sg)^{-1}(sv)=Kg^{-1}v`$; so it preserves $`\nu_K`$. For each $`g`$, $`sg\in Z`$ only when $`-s^{-1}`$ is an eigenvalue of $`g`$, which happens for finitely many $`s`$. By Fubini's theorem on $`U(K)\times\mathbb T`$, $`\int_{\mathbb T}\nu_K(s^{-1}Z)\,ds=0`$, so $`\nu_K(Z)=\nu_K(s^{-1}Z)=0`$ for some $`s`$.

**Step 2: $`\phi_*\nu_J=\nu_{J'}`$.** The map $`\phi`$ is the restriction of a linear automorphism of the matrix space, with inverse $`g'\mapsto a^{-1}g'b^{-1}`$, so it is a diffeomorphism $`U(J)\to U(J')`$ and in particular measurable. From $`b^*(\varepsilon J)b=J'`$ we get $`J'b^{-1}=\varepsilon b^*J`$, hence for $`v\in T_gU(J)`$

```math
J'\phi(g)^{-1}d\phi_g(v)=J'b^{-1}g^{-1}a^{-1}avb=\varepsilon\,b^*\bigl(Jg^{-1}v\bigr)b .
```

So $`\omega_{J'}(\phi(g))\circ d\phi_g=\mathrm{sk}^{-1}\circ\varepsilon T_b\circ\mathrm{sk}\circ\omega_J(g)`$, and by the Claim $`\lvert\det(\varepsilon T_b)\rvert=\lvert\varepsilon\rvert^{d^2}\lvert\det b\rvert^{2d}=\bigl(\lvert\det J'\rvert/\lvert\det J\rvert\bigr)^d=1`$, as $`\det J'=\varepsilon^d\,\overline{\det b}\,\det b\,\det J`$. Thus $`\phi`$ carries the density of $`\nu_J`$ to that of $`\nu_{J'}`$, and $`\phi_*\nu_J=\nu_{J'}`$ by the change of variables formula. With Step 1, $`\phi_*\mu_J=\mu_{J'}`$.

Taking $`(a,b,\varepsilon)=(x,1,1)`$ and $`(1,x,1)`$ for $`x\in U(J)`$ shows that $`\mu_J`$ is invariant under left and right translations. As a nonzero Radon measure it is therefore a Haar measure of $`U(J)`$ in the sense of [Existence and uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md). The lemma adds that the normalization by $`\mathrm{vol}U(d)`$ is the same for $`J`$ and for every $`J'=\varepsilon b^*Jb`$, so the positive scalar relating $`\phi_*\mu_J`$ to $`\mu_{J'}`$ that the uniqueness theorem provides is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L173-L177)

```lean
/-- Let J, J' be hermitian involutions, a, b invertible, ε real nonzero, bᴴ(εJ)b = J'. A bijection
φ: U(J) → U(J') given by g ↦ agb carries the measure `haarU` of U(J) to that of U(J'). -/
lemma measurePreserving_haarU : MeasurePreserving φ := have c := .subtype_mk (by measurability)
  ⟨c, ext_of_lintegral _ fun f h ↦
    lintegral_map h c ▸ (lintegral_comp_le_haarU a b ε φ hb hφ f).antisymm (by
                  simpa using lintegral_comp_le_haarU a⁻¹ b⁻¹ ε⁻¹ φ.symm
                    (gram_inv_of_gram_eq (by aesop)) (by simp_all [↓reindex_equiv φ]) (f ∘ φ))⟩
```
