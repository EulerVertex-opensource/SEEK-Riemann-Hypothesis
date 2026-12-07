---
type: lemma
title: "Stability of standard data under finite Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_fin_heis_op, grh_norm_map_psi0]
uses_definitions: [grh_space_2, grh_integral_after, grh_standard_data, grh_fin_heis_op, grh_parameters_2, grh_int_vacuum, grh_vacuum_scale, grh_trace_one_adele, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.finHeisOp_mem_standardData"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "31-36"
  statement_hash: "91613c209567"
  proof_hash: "f8ec8d99e479"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) of natural numbers with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, write $`K=\mathbb Q(i\sqrt d)`$ and $`E`$ for the cyclotomic extension of $`K`$ of order $`N_1(s)`$, with its prescribed CM type and Weil data. Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with an adelic point](../definitions/grh_space_2.md) for $`(E,n,\varepsilon)`$. Write $`\mathcal S(V)`$ for its complex Heisenberg model and $`\varrho_f(y)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) on $`\mathcal S(V)`$ indexed by $`y\in\mathbb A_{E,f}^n`$.

Let $`p\in\mathbb N`$ be prime and fix a $`p`$-adic place $`\iota_p:\mathbb C\to\mathbb C_p`$, a unital ring homomorphism. Let $`\mathcal O_{\iota_p}=\{a\in\mathbb C:|\iota_p(a)|_p\le 1\}`$ be its valuation subring. For $`\delta\in\mathcal O_K`$, let $`S_p`$ be the set of finite places $`w`$ of $`E`$ with $`p\in\mathfrak p_w`$, and let

```math
\mathcal X_{\delta,S_p}=\{y\in\mathbb A_{E,f}^n:(\delta y_i)_w\in\mathcal O_{E_w}\text{ for every }i\in n\text{ and every finite place }w\text{ of }E\text{ with }p\in\mathfrak p_w\}
```

be the [group of vectors integral after scaling](../definitions/grh_integral_after.md), where $`\mathfrak p_w`$ is the prime ideal corresponding to $`w`$ and $`\delta`$ acts through $`K\to E\to\mathbb A_{E,f}`$. With the [scaled vacuum](../definitions/grh_int_vacuum.md) $`\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|n|}\varphi^\circ_V`$, where $`c_{\mathrm{vac}}`$ is the [vacuum scaling factor](../definitions/grh_vacuum_scale.md) at $`s`$ and $`\varphi^\circ_V`$ is the vacuum vector, the [standard-data module](../definitions/grh_standard_data.md) is

```math
\mathcal S^{\mathrm{std}}_\delta(V)=\mathrm{span}_{\mathcal O_{\iota_p}}\{\varrho_f(y)\theta^{\mathrm{vac}}_V:y\in \mathcal X_{\delta,S_p}\}\subseteq\mathcal S(V).
```

For every $`\delta\in\mathcal O_K`$, $`f\in\mathcal S(V)`$, and $`x\in\mathbb A_{E,f}^n`$, if $`x\in \mathcal X_{\delta,S_p}`$ and $`f\in \mathcal S^{\mathrm{std}}_\delta(V)`$, then $`\varrho_f(x) f\in \mathcal S^{\mathrm{std}}_\delta(V)`$.

## Proof

Fix $`x\in \mathcal X_{\delta,S_p}`$. For each $`y\in \mathcal X_{\delta,S_p}`$, we have $`x+y\in \mathcal X_{\delta,S_p}`$. Indeed, at each relevant place $`w`$ and for each coordinate $`i`$, the component $`(\delta(x_i+y_i))_w`$ is the sum of $`(\delta x_i)_w`$ and $`(\delta y_i)_w`$, both of which lie in the local valuation ring $`\mathcal O_{E_w}`$. This is the additive closure of $`\mathcal X_{\delta,S_p}`$.

Let $`\tau_{\mathcal W}\in\mathbb A_{E,f}`$ be the [finite adele of the trace-one element](../definitions/grh_trace_one_adele.md) $`(1-j^{-1})/2`$ for the Weil datum $`j`$, and let $`\psi_0`$ be the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md). Write bars for the CM involution on finite adeles. The [composition law for finite Heisenberg operators](grh_fin_heis_op_fin_heis_op.md), applied to the scaled vacuum, gives

```math
\varrho_f(x)(\varrho_f(y)\theta^{\mathrm{vac}}_V)=\psi_0\!\left(\overline{\tau_{\mathcal W}}\sum_{i\in n}\overline{y_i}x_i\right)\varrho_f(x+y)\theta^{\mathrm{vac}}_V.
```

For every $`z\in\mathbb A_{E,f}`$, the [unit norm of multiplicative images](grh_norm_map_psi0.md) of $`\psi_0`$, applied to the multiplicative map underlying $`\iota_p`$, gives $`|\iota_p(\psi_0(z))|_p=1`$. Thus the scalar in the composition law lies in $`\mathcal O_{\iota_p}`$. Since $`x+y\in \mathcal X_{\delta,S_p}`$, the vector $`\varrho_f(x+y)\theta^{\mathrm{vac}}_V`$ is a generator of $`\mathcal S^{\mathrm{std}}_\delta(V)`$. Its multiple by that scalar also belongs to $`\mathcal S^{\mathrm{std}}_\delta(V)`$.

By the definition of the span, any $`f\in \mathcal S^{\mathrm{std}}_\delta(V)`$ is a finite sum $`\sum_{k=1}^m a_k \varrho_f(y_k)\theta^{\mathrm{vac}}_V`$ with $`a_k\in \mathcal O_{\iota_p}`$ and $`y_k\in \mathcal X_{\delta,S_p}`$, allowing the empty sum. The complex linearity of $`\varrho_f(x)`$ gives $`\varrho_f(x)f=\sum_{k=1}^m a_k \varrho_f(x)(\varrho_f(y_k)\theta^{\mathrm{vac}}_V)`$. Each summand belongs to $`\mathcal S^{\mathrm{std}}_\delta(V)`$ by the generator calculation and closure under $`\mathcal O_{\iota_p}`$-scalar multiplication. Closure under finite sums, including zero, yields $`\varrho_f(x)f\in \mathcal S^{\mathrm{std}}_\delta(V)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L31-L36)

```lean
/-- The module `Parameters.standardData` of standard data for V and δ at a p-adic place is stable
under the operators `Space.finHeisOp` x, for finite adelic vectors x with δx integral at every place
above p. -/
lemma finHeisOp_mem_standardData {P s n} [Fintype n] {ε} {V : Space (E P s) n ε} {p : ℕ} [q :
  Fact p.Prime] [PadicPlace p] {δ f x} (h : x ∈ integralAfter δ (↑p ∈ ·.1)) : f ∈ standardData V δ →
  V.finHeisOp x f ∈ standardData V δ := by
  apply span_induction <;> simp_all [add_mem, smul_mem, finHeisOp_finHeisOp]
  use fun _ k ↦
    smul_mem _ (⟨_, (norm_map_psi₀ ..).le⟩ : embValRing) (subset_span ⟨_, add_mem h k, rfl⟩)
```
