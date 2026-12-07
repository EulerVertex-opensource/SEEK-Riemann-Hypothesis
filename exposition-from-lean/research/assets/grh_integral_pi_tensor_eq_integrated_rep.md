---
type: lemma
title: "Integration of Fock tensor products over the archimedean unitary group"
status: draft
source:
  kind: note
depends_on: [grh_weil_model_complete_schwartz_bruhat, grh_compact_dual_haar_measure, grh_norm_apply_le]
uses_definitions: [grh_is_unitary_rep_2, grh_real_inner, grh_fock_space, grh_g_inf_2, grh_pi_tensor_2, grh_haar_u, grh_model_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_piTensor_eq_integratedRep"
  module: "Lib.Weil.Lift.Edge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Edge.lean"
  lines: "61-71"
  statement_hash: "721c35e70e67"
  proof_hash: "54cedd44697d"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and write $`W`$ for its finite set of infinite places. Let $`n`$ be a finite nonempty index set and $`\iota`$ a finite index set, with sign functions $`s:n\to\mathbb Z^\times`$ and $`\eta:\iota\to\mathbb Z^\times`$. Put $`J=\mathrm{diag}(s)`$ and $`G=\{g\in\mathrm{GL}_n(\mathbb C)\mid g^*Jg=J\}`$. Equip $`G`$ with the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu=\mu_J`$, which serves as its volume measure, and equip $`G_\infty(E,s)=G^W`$ with the product measure $`\mu^W`$.

Write $`H=\mathcal F_\eta`$ for the Gaussian reproducing [Fock space](../definitions/grh_fock_space.md) on $`\mathbb C^\iota`$, with its $`L^1`$ norm. Let $`H_W=\mathcal F_{\eta\circ\mathrm{pr}_2}`$ be the corresponding model on $`\mathbb C^{W\times\iota}`$. The [continuous multilinear product map](../definitions/grh_pi_tensor_2.md) $`H^W\to H_W`$, $`(h_w)_{w\in W}\mapsto\bigotimes_w h_w`$, sends $`(h_w)_{w\in W}`$ to the function $`z\mapsto\prod_{w\in W}h_w(z_w)`$, where $`z_w=(z_{w,i})_{i\in\iota}`$.

Let $`\pi_w:G\to\mathcal L_{\mathbb C}(H,H)`$ be a family of monoid homomorphisms, and let $`A\in\mathbb N`$. Assume that for every $`w\in W`$, $`\pi_w`$ is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ with growth exponent $`A`$, where $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ is the [Fock inner product](../definitions/grh_real_inner.md). This means that $`g\mapsto\pi_w(g)u`$ is continuous for every $`u\in H`$, that the bounded sesquilinear form $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ is invariant under $`\pi_w`$, Hermitian, and positive definite, and that there is a real constant $`c_w`$ with $`\|\pi_w(g)\|\le c_w\|g\|_{2\to2}^{A}`$ for every $`g\in G`$. Here $`\|g\|_{2\to2}`$ is the operator norm of the underlying complex matrix on Euclidean space.

Let $`k:W\to(G\to\mathbb C)`$ be such that each $`k_w`$ is continuous and each function $`g\mapsto k_w(g)\|g\|_{2\to2}^{A}`$ is integrable with respect to $`\mu`$. For every family $`v:W\to H`$, every complex Banach space $`X`$, and every continuous complex-linear map $`T:H_W\to X`$, define

```math
F(x)=T\!\left(\bigotimes_{w\in W}k_w(x_w)\,\pi_w(x_w)v_w\right),\qquad x\in G^W.
```

Then $`F`$ is Bochner integrable with respect to $`\mu^W`$, and

```math
\int_{G^W}F(x)\,d\mu^W(x)
=T\!\left(\bigotimes_{w\in W}\pi_w(k_w)v_w\right).
```

Here $`\pi_w(k_w)`$ is the integrated representation, the strong integral of $`g\mapsto k_w(g)\pi_w(g)`$. Under the stated hypotheses it acts on each vector $`u\in H`$ by the Bochner integral of $`g\mapsto k_w(g)\pi_w(g)u`$.

## Proof

Both $`H=\mathcal F_\eta`$ and $`H_W=\mathcal F_{\eta\circ\mathrm{pr}_2}`$ are vacuum models on the second-countable topological abelian groups $`\mathbb C^\iota`$ and $`\mathbb C^{W\times\iota}`$ equipped with their Borel $`\sigma`$-algebras, respective Heisenberg structures, scaled Lebesgue measures, and Gaussian vacua. By [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), both $`H`$ and $`H_W`$ are complete for their $`L^1`$ norms, so they are complex Banach spaces. Since $`J=\mathrm{diag}(s)`$ is a Hermitian involution, the measure $`\mu=\mu_J`$ on $`G`$ is $`\sigma`$-finite by [Cayley-chart facts for the compact-dual Haar measure, part 6](grh_compact_dual_haar_measure.md).

Fix $`w\in W`$ and $`u\in H`$. By continuity of $`k_w`$ and strong continuity of $`\pi_w`$, the map $`g\mapsto k_w(g)\pi_w(g)u`$ is continuous on the second-countable space $`G\subseteq M_n(\mathbb C)`$, hence strongly measurable. Because $`n`$ is nonempty, every $`g\in G\subseteq\mathrm{GL}_n(\mathbb C)`$ is nonzero, so $`\|g\|_{2\to2}>0`$; in particular the growth constant $`c_w`$ satisfies $`c_w\ge0`$, and

```math
\|k_w(g)\pi_w(g)u\|\le |k_w(g)|\,\|\pi_w(g)\|\,\|u\|\le c_w\|u\|\,\bigl|k_w(g)\|g\|_{2\to2}^{A}\bigr|.
```

Since $`g\mapsto k_w(g)\|g\|_{2\to2}^{A}`$ is $`\mu`$-integrable, the orbit $`g\mapsto k_w(g)\pi_w(g)u`$ is Bochner integrable with respect to $`\mu`$ in the Banach space $`H`$. In particular, this holds for $`u=v_w`$, and $`\pi_w(k_w)v_w=\int_G k_w(g)\pi_w(g)v_w\,d\mu(g)`$ in $`H`$.

Define $`\Phi(x)=\bigotimes_{w\in W}k_w(x_w)\pi_w(x_w)v_w\in H_W`$ for $`x\in G^W`$. Since each factor $`x\mapsto k_w(x_w)\pi_w(x_w)v_w`$ is continuous and $`\bigotimes:H^W\to H_W`$ is continuous, $`\Phi`$ is continuous on the second-countable finite product $`G^W`$, hence strongly measurable. Let $`C`$ be the operator norm of the continuous multilinear map $`\bigotimes`$; then

```math
\|\Phi(x)\|\le C\prod_{w\in W}\|k_w(x_w)\pi_w(x_w)v_w\|.
```

Each factor $`g\mapsto\|k_w(g)\pi_w(g)v_w\|`$ is $`\mu`$-integrable, $`\mu`$ is $`\sigma`$-finite, and $`W`$ is finite, so the product on the right is $`\mu^W`$-integrable; hence $`\Phi`$ is Bochner integrable with respect to $`\mu^W`$ in the Banach space $`H_W`$. Since $`T:H_W\to X`$ is a continuous complex-linear map between Banach spaces, $`F=T\circ\Phi`$ is Bochner integrable with respect to $`\mu^W`$ and

```math
\int_{G^W}F(x)\,d\mu^W(x)=T\!\left(\int_{G^W}\Phi(x)\,d\mu^W(x)\right).
```

It remains to show that $`\int_{G^W}\Phi(x)\,d\mu^W(x)=\bigotimes_{w\in W}\pi_w(k_w)v_w`$ in $`H_W`$. Because elements of the Fock space $`H_W`$ are functions on $`\mathbb C^{W\times\iota}`$, they are determined by their values at every $`z\in\mathbb C^{W\times\iota}`$. Fix $`z\in\mathbb C^{W\times\iota}`$ with place components $`z_w\in\mathbb C^\iota`$. By the [pointwise evaluation bound](grh_norm_apply_le.md), [point evaluation](../definitions/grh_model_eval.md) $`\mathrm{ev}_z:H_W\to\mathbb C`$ is a continuous complex-linear functional on the Banach space $`H_W`$, and likewise each $`\mathrm{ev}_{z_w}:H\to\mathbb C`$ is a continuous complex-linear functional on the Banach space $`H`$. Commuting $`\mathrm{ev}_z`$ with the $`H_W`$-valued Bochner integral of $`\Phi`$ gives

```math
\left(\int_{G^W}\Phi(x)\,d\mu^W(x)\right)(z)
=\int_{G^W}\Phi(x)(z)\,d\mu^W(x)
=\int_{G^W}\prod_{w\in W}\bigl(k_w(x_w)\pi_w(x_w)v_w\bigr)(z_w)\,d\mu^W(x).
```

For each $`w\in W`$, commuting $`\mathrm{ev}_{z_w}`$ with the $`H`$-valued Bochner integral $`\pi_w(k_w)v_w=\int_G k_w(g)\pi_w(g)v_w\,d\mu(g)`$ shows that $`g\mapsto\bigl(k_w(g)\pi_w(g)v_w\bigr)(z_w)`$ is $`\mu`$-integrable and

```math
\bigl(\pi_w(k_w)v_w\bigr)(z_w)=\int_G\bigl(k_w(g)\pi_w(g)v_w\bigr)(z_w)\,d\mu(g).
```

By Fubini's theorem for the finite product of the $`\sigma`$-finite measure $`\mu`$ on $`G^W`$,

```math
\int_{G^W}\prod_{w\in W}\bigl(k_w(x_w)\pi_w(x_w)v_w\bigr)(z_w)\,d\mu^W(x)
=\prod_{w\in W}\int_G\bigl(k_w(g)\pi_w(g)v_w\bigr)(z_w)\,d\mu(g)
=\prod_{w\in W}\bigl(\pi_w(k_w)v_w\bigr)(z_w)
=\left(\bigotimes_{w\in W}\pi_w(k_w)v_w\right)(z).
```

Since $`z`$ was arbitrary, $`\int_{G^W}\Phi(x)\,d\mu^W(x)=\bigotimes_{w\in W}\pi_w(k_w)v_w`$, and applying $`T`$ completes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Edge.lean#L61-L71)

```lean
lemma integral_piTensor_eq_integratedRep {A} (hu : ∀ w, IsUnitaryRep A (π w) realInner) (k : _ →
  _ → ℂ) (a : ∀ w, Continuous (k w)) (hk : ∀ w, Integrable fun g ↦ k w g * ‖g.1.1‖ ^ A) (v : _ →
  fockSpace η) {X} [NormedAddCommGroup X] [NormedSpace ℂ X] [CompleteSpace X] (T : _ →L[ℂ] X) :
  let F (x : GInf E s) := T (piTensor fun w ↦ k w (x w) • π w (x w) (v w))
  Integrable F ∧ ∫ x, F x = T (piTensor fun w ↦
    integratedRep (π w) (k w) (v w)) := have := (hu · |>.1)
  (fun I ↦ ⟨T.integrable_comp I, T.integral_comp_comm I ▸ congrArg T (ext fun z ↦
    ((modelEval z).integral_comp_comm I).symm.trans (congr(∏ w, $(map_integratedRep (hu w) (hk w)
                  (modelEval _) _)) ▸ integral_fintype_prod_eq_prod _ :))⟩) (.mono' (.const_mul
                  (.fintype_prod fun w ↦ (integrable_smul_rep (hu w) (hk w) _).norm) _)
    (Continuous.aestronglyMeasurable (by fun_prop)) (.of_forall fun _ ↦ piTensor.le_opNorm _))
```
