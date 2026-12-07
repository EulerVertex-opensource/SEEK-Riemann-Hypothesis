---
type: lemma
title: "Unimodularity from finite covolume"
status: draft
source:
  kind: note
depends_on: [lib_lattice_forces_unimodular, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_subgroup_qms, grh_orbit_measure]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "isMulRightInvariant_of_finite_covolume"
  module: "Lib.Adelic.QuotientMeasure.Unimodular"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/Unimodular.lean"
  lines: "179-183"
  statement_hash: "5abdc30ccbfb"
  proof_hash: "01eab3615f0e"
---

## Statement

Let $`G`$ be a locally compact, second-countable Hausdorff topological group equipped with its Borel measurable structure. Let $`\mu`$ be a left Haar measure on $`G`$, and let $`\Gamma\leq G`$ have discrete induced topology. Write $`\nu`$ for counting measure on $`\Gamma`$. The [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) $`\beta_\Gamma\mu`$ is the measure on $`G`$ with density $`\beta`$ with respect to $`\mu`$, where $`\beta\colon G\to[0,\infty]`$ is the cutoff chosen in the definition of the [orbit measure](../definitions/grh_orbit_measure.md). Thus $`\beta`$ is measurable and $`\int_\Gamma\beta(\gamma x)\,d\nu(\gamma)=1`$ for every $`x\in G`$. If $`\beta_\Gamma\mu`$ is finite, then $`\mu`$ is right invariant. Equivalently, $`(R_g)_*\mu=\mu`$ for every $`g\in G`$, where $`R_g(x)=xg`$.

## Proof

The cited result assumes a finite right-invariant measure on $`\Gamma\backslash G`$. Here finite covolume means that the total mass of $`q=\beta_\Gamma\mu`$ is finite, and the conclusion is right invariance of the given $`\mu`$. We argue directly with the cutoff measure.

As $`\Gamma`$ is discrete in the second-countable group $`G`$, it is countable; each singleton $`\{\gamma\}\subseteq\Gamma`$ is relatively open, hence measurable in the subspace Borel structure, so every subset of $`\Gamma`$ is measurable and counting measure $`\nu`$ on $`\Gamma`$ is $`\sigma`$-finite and inversion invariant. Because $`G`$ is locally compact and second-countable, it is $`\sigma`$-compact, so the left Haar measure $`\mu`$ is $`\sigma`$-finite, left invariant, and satisfies $`\mu(G)>0`$ (as $`G`$ is nonempty and open). By part 3 of [cutoffs for discrete subgroups](grh_adelic_cutoff_finite_volume_level.md), a cutoff exists for the left-multiplication action of $`\Gamma`$ on $`G`$ with respect to $`\nu`$, so the chosen function $`\beta\colon G\to[0,\infty]`$ in the definition of the [orbit measure](../definitions/grh_orbit_measure.md) is Borel measurable and satisfies $`\int_\Gamma\beta(\gamma x)\,d\nu(\gamma)=1`$ for every $`x\in G`$. By hypothesis, $`q=\beta_\Gamma\mu`$ is a finite (hence $`\sigma`$-finite) measure on $`G`$.

We first show that the action map $`\Phi\colon G\times\Gamma\to G`$, $`\Phi(x,\gamma)=\gamma x`$, pushes $`q\times\nu`$ forward to $`\mu`$. For every Borel set $`E\subseteq G`$, the preimage $`\Phi^{-1}(E)=\bigcup_{\gamma\in\Gamma}(\gamma^{-1}E\times\{\gamma\})`$ is a countable union of measurable rectangles (as left translation by $`\gamma`$ is a homeomorphism), so $`\Phi`$ is jointly measurable; by the same argument, $`(y,\gamma)\mapsto\gamma^{-1}y`$ is jointly measurable. Applying Tonelli's theorem to $`q\times\nu`$, then substituting $`y=\gamma x`$ by left invariance of $`\mu`$, and then applying Tonelli's theorem to $`\mu\times\nu`$, we obtain

```math
(\Phi_*(q\times\nu))(E)
=\int_\Gamma q(\gamma^{-1}E)\,d\nu(\gamma)
=\int_\Gamma\left(\int_{\gamma^{-1}E}\beta(x)\,d\mu(x)\right)d\nu(\gamma)
=\int_\Gamma\left(\int_E\beta(\gamma^{-1}y)\,d\mu(y)\right)d\nu(\gamma)
=\int_E\left(\int_\Gamma\beta(\gamma^{-1}y)\,d\nu(\gamma)\right)d\mu(y).
```

By inversion invariance of $`\nu`$ (substituting $`\gamma\mapsto\gamma^{-1}`$) and the cutoff identity, $`\int_\Gamma\beta(\gamma^{-1}y)\,d\nu(\gamma)=\int_\Gamma\beta(\gamma y)\,d\nu(\gamma)=1`$ for every $`y\in G`$, so $`(\Phi_*(q\times\nu))(E)=\int_E 1\,d\mu(y)=\mu(E)`$. Thus $`\Phi_*(q\times\nu)=\mu`$. In particular, $`q(G)>0`$: if $`q(G)=0`$, then $`q=0`$ and hence $`\mu=\Phi_*(q\times\nu)=0`$, contradicting $`\mu(G)>0`$.

Now fix $`g\in G`$ and put $`\mu'=(R_g)_*\mu`$. Since $`R_g`$ is a homeomorphism commuting with left translations, $`\mu'`$ is again a left Haar measure on $`G`$, so by uniqueness of left Haar measure $`\mu'=c\,\mu`$ for some $`c\in(0,\infty)`$. Because $`R_g`$ is continuous (hence Borel measurable) and pushes $`\mu`$ forward to $`\mu'`$, the composition $`\Psi=R_g\circ\Phi\colon G\times\Gamma\to G`$ is measurable and satisfies $`\Psi_*(q\times\nu)=(R_g)_*(\Phi_*(q\times\nu))=\mu'`$. Moreover, $`\Psi(x,\gamma)=(\gamma x)g=\gamma(xg)=\gamma R_g(x)`$ by associativity. We compute $`\int_G\beta(y)\,d\mu'(y)`$ (the total mass of $`\beta_\Gamma\mu'`$, since $`\beta`$ depends only on $`\nu`$ and the action) in two ways. On the one hand, since $`\mu'=c\,\mu`$,

```math
\int_G\beta(y)\,d\mu'(y)=c\int_G\beta(y)\,d\mu(y)=c\,q(G).
```

On the other hand, by change of variables for the pushforward measure $`\mu'=\Psi_*(q\times\nu)`$, Tonelli's theorem for $`q\times\nu`$, and the cutoff identity evaluated at $`R_g(x)`$,

```math
\int_G\beta(y)\,d\mu'(y)
=\int_{G\times\Gamma}\beta(\Psi(x,\gamma))\,d(q\times\nu)(x,\gamma)
=\int_G\left(\int_\Gamma\beta(\gamma R_g(x))\,d\nu(\gamma)\right)dq(x)
=\int_G 1\,dq(x)
=q(G).
```

Comparing the two expressions gives $`c\,q(G)=q(G)`$. Since $`0< q(G)<\infty`$, we conclude that $`c=1`$, that is, $`(R_g)_*\mu=\mu`$. As $`g\in G`$ was arbitrary, $`\mu`$ is right invariant.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/Unimodular.lean#L179-L183)

```lean
/-- A group with a lattice is unimodular: if Γ is discrete in the locally compact second
countable Hausdorff group G and Γ\G has finite volume for the left Haar measure μ, then μ is
right invariant. -/
lemma isMulRightInvariant_of_finite_covolume (_ : IsFiniteMeasure (Γ.qms μ)) :
    IsMulRightInvariant μ := ⟨(have := map_right_mul_eq_modularCharacterFun_smul μ ·
  have := (identDistrib_orbitMeasure_comp (.id (@count Γ _)) ⟨by fun_prop,
    this⟩ (by simp [mul_assoc]) (by simp) measurable_one).symm.lintegral_eq
  by simp_all [← coe_nnreal_smul, ne, ENNReal.mul_eq_right, -withDensity_apply])⟩
```
