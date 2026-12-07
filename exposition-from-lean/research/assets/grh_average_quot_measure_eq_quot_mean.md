---
type: lemma
title: "The average of a continuous periodic function equals its quotient Haar mean"
status: draft
source:
  kind: note
depends_on: [lib_quotient_integral_formula]
uses_definitions: [grh_quot_mean, grh_subgroup_qms]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "average_quotMeasure_eq_quotMean"
  module: "Lib.General.Analysis.FundamentalDomain"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/FundamentalDomain.lean"
  lines: "98-106"
  statement_hash: "4c1867d06e0e"
  proof_hash: "659bc14e73f6"
---

## Statement

Let $`B`$ be a locally compact Polish abelian topological group equipped with its Borel $`\sigma`$-algebra. Let $`B_0\le B`$ be a subgroup with the discrete subspace topology such that $`Q=B/B_0`$ is compact, and equip $`Q`$ with its Borel $`\sigma`$-algebra. Let $`F\colon B\to\mathbb C`$ and let $`\mu`$ be an additive Haar measure on $`B`$. Assume that the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) $`\eta=\beta_{B_0}\mu`$ on $`B`$ is finite. If $`F`$ is continuous and $`B_0`$-periodic, that is, $`F`$ is continuous and $`F(\gamma+x)=F(x)`$ for every $`\gamma\in B_0`$ and every $`x\in B`$, then
```math
\frac{1}{\eta(B)}\int_B F(x)\,d\eta(x)=\int_{B/B_0}F(\tilde q)\,dq,
```
where the right-hand side is the [Haar mean over chosen coset representatives](../definitions/grh_quot_mean.md): $`\tilde q\in B`$ is a fixed representative of $`q`$, and the integral is against the additive Haar probability measure $`\lambda`$ on $`Q`$. The reciprocal on the left uses the convention $`0^{-1}=0`$.

## Proof

We apply the [quotient integral formula](../library/deitmar_harmonic_analysis/assets/lib_quotient_integral_formula.md) to $`G=B`$ and $`H=B_0`$. Since $`B`$ is Polish, it is Hausdorff and second-countable. Both $`B`$ and $`B_0`$ are abelian, hence unimodular, and $`B_0`$ is a discrete subgroup of a Hausdorff topological group, hence closed; thus $`Q=B/B_0`$ is a compact Hausdorff abelian group. We give $`B_0`$ counting measure $`\#_{B_0}`$, which is a Haar measure on the discrete group $`B_0`$. The formula provides a nonzero $`B`$-invariant Radon measure $`d\dot x`$ on $`Q`$, that is, a Haar measure on the compact group $`Q`$, such that for every $`f\in L^1(B,\mu)`$ the sum $`\sum_{\gamma\in B_0}f(x+\gamma)`$ converges absolutely for almost every $`x+B_0\in Q`$ and satisfies $`\int_Bf\,d\mu=\int_Q\sum_{\gamma\in B_0}f(x+\gamma)\,d\dot x`$. Since $`Q`$ is compact and $`d\dot x`$ is a nonzero Radon measure, $`0<\dot x(Q)<\infty`$, and by uniqueness of Haar measure up to a positive scalar the additive Haar probability measure on $`Q`$ is $`\lambda=\dot x/\dot x(Q)`$.

Next we verify that a cutoff exists for the translation action of $`B_0`$ on $`B`$ with counting measure, so that the function $`\beta\colon B\to[0,\infty]`$ selected in the definition of the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) $`\eta=\beta\mu`$ is Borel measurable and satisfies $`\sum_{\gamma\in B_0}\beta(x+\gamma)=1`$ for every $`x\in B`$. Because $`B_0`$ has the discrete subspace topology, there is an open neighborhood $`V`$ of $`0`$ in $`B`$ with $`V\cap B_0=\{0\}`$. By continuity of $`(x,y)\mapsto x-y`$ at $`(0,0)`$, there is an open neighborhood $`U`$ of $`0`$ in $`B`$ with $`U-U\subseteq V`$, so $`(U-U)\cap B_0=\{0\}`$. Consequently each translate $`U+y`$ meets any coset $`x+B_0`$ in at most one point: if $`z_1,z_2\in(U+y)\cap(x+B_0)`$, then $`z_1-z_2\in(U-U)\cap B_0=\{0\}`$, so $`z_1=z_2`$. Because $`B`$ is second-countable (hence Lindelöf), the open cover $`\{U+y:y\in B\}`$ admits a countable subcover $`\{U+x_j\}_{j\ge 1}`$ (repeating a term if a finite subcover exists). Define

```math
D=\bigcup_{j\ge 1}\Bigl((U+x_j)\setminus\bigcup_{1\le i< j}(B_0+U+x_i)\Bigr).
```

For each $`i`$, $`B_0+U+x_i=\bigcup_{\gamma\in B_0}(\gamma+U+x_i)`$ is a union of open sets, hence open in $`B`$; thus each term in the union defining $`D`$ is the difference of two open sets, and $`D`$ is a Borel subset of $`B`$. For any $`x\in B`$, let $`j_0\ge 1`$ be the least index such that $`(x+B_0)\cap(U+x_{j_0})\ne\emptyset`$, and let $`y`$ be the unique point in this intersection. By minimality of $`j_0`$, $`y\notin B_0+U+x_i`$ for all $`i< j_0`$, so $`y\in D`$. Conversely, if $`y'\in(x+B_0)\cap D`$, then $`y'\in(U+x_j)\setminus\bigcup_{1\le i< j}(B_0+U+x_i)`$ for some $`j\ge 1`$; minimality of $`j_0`$ gives $`j\ge j_0`$, while $`y'\in y+B_0\subseteq B_0+U+x_{j_0}`$ forbids $`j_0< j`$, so $`j=j_0`$ and hence $`y'=y`$. Therefore $`D`$ meets every coset $`x+B_0`$ in a unique point, so its indicator $`\mathbf{1}_D\colon B\to[0,\infty]`$ is Borel measurable and satisfies $`\int_{B_0}\mathbf{1}_D(\gamma+x)\,d\#_{B_0}(\gamma)=\sum_{\gamma\in B_0}\mathbf{1}_D(x+\gamma)=1`$ for every $`x\in B`$. Thus a cutoff exists, and the chosen $`\beta`$ satisfies the cutoff property; in particular, since $`\beta\ge 0`$ and $`0\in B_0`$, we have $`0\le\beta(x)\le\sum_{\gamma\in B_0}\beta(x+\gamma)=1`$ for every $`x\in B`$, so $`\beta`$ is finite-valued.

The function $`F`$ is continuous and $`B_0`$-periodic, so it is constant on cosets and descends to a function $`\bar F\colon Q\to\mathbb C`$, $`\bar F(q)=F(\tilde q)`$, independent of the choice of representatives $`\tilde q`$. Since $`\bar F(x+B_0)=F(x)`$ is continuous on $`B`$, the definition of the quotient topology implies that $`\bar F`$ is continuous on the compact space $`Q`$. In particular, $`\bar F`$ and $`F`$ are bounded, and $`\bar F`$ is $`\lambda`$-integrable. Because $`\eta=\beta\mu`$ is finite and $`\beta\ge 0`$, we have $`\int_B\beta\,d\mu=\eta(B)<\infty`$, so $`\beta\in L^1(B,\mu)`$. Since $`F`$ is continuous and bounded, $`F\beta\in L^1(B,\mu)`$ and $`F\in L^1(B,\eta)`$ with $`\int_B F\,d\eta=\int_B F\beta\,d\mu`$. For every $`x\in B`$, commutativity of $`B`$ and $`B_0`$-periodicity of $`F`$ give $`\sum_{\gamma\in B_0}|F(x+\gamma)\beta(x+\gamma)|=|F(x)|\sum_{\gamma\in B_0}\beta(x+\gamma)=|F(x)|<\infty`$, so the counting-measure integral over $`B_0`$ converges absolutely and equals

```math
\sum_{\gamma\in B_0}F(x+\gamma)\beta(x+\gamma)=F(x)\sum_{\gamma\in B_0}\beta(x+\gamma)=F(x)=F(\widetilde{x+B_0}).
```

Applying the quotient integral formula to $`F\beta\in L^1(B,\mu)`$ and to $`\beta\in L^1(B,\mu)`$ (taking $`F=1`$) gives $`\int_BF\,d\eta=\int_BF\beta\,d\mu=\int_QF(\tilde q)\,d\dot x(q)`$ and $`\eta(B)=\int_B\beta\,d\mu=\int_Q 1\,d\dot x(q)=\dot x(Q)`$. In particular $`0<\eta(B)<\infty`$, so $`\eta(B)\ne0`$ and the convention $`0^{-1}=0`$ plays no role. Dividing gives $`\eta(B)^{-1}\int_BF\,d\eta=\int_QF(\tilde q)\,d\lambda(q)`$, which is the [Haar mean over the chosen representatives](../definitions/grh_quot_mean.md). The cited result differs in normalization only: it integrates over all of $`B`$ against $`\mu`$ and puts a non-normalized invariant measure on $`Q`$. The cutoff $`\beta`$ reduces our integral to that form, and dividing by $`\eta(B)=\dot x(Q)`$ removes the dependence on the normalization of $`d\dot x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/FundamentalDomain.lean#L98-L106)

```lean
/-- For B₀ discrete and cocompact in B, μ a Haar measure with `qms` B₀ μ finite, and F
continuous and B₀-periodic, the average of F against `qms` B₀ μ is the mean of F over B
modulo B₀. -/
lemma average_quotMeasure_eq_quotMean (hF : IsContPeriodic B₀ F) : ⨍ x, F x ∂B₀.qms μ =
  quotMean B₀ F := by
  have m := continuous_mk (N := B₀).measurable
  have := IsAddLeftInvariant.mk (forall_mk.2 fun a ↦ .trans (map_map (by fun_prop) m)
    (identDistrib_addOrbitMeasure_comp (.id (@count B₀ _)) (measurePreserving_add_left μ a)
    (add_left_comm a ·) (by simp) m).map_eq)
  rw [average_eq, ← funext hF.apply_out_mk, ← integral_map (by fun_prop)
    hF.continuous_out.aestronglyMeasurable, addHaarMeasure_unique (Measure.map ..) ⊤]
  simp [quotMean, ← real_def, m, measureReal_univ_ne_zero, -withDensity_apply]
```
