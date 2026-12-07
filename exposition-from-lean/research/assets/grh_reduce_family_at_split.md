---
type: lemma
title: "Reduction of a split-place insertion along a family of finite places"
status: draft
source:
  kind: note
depends_on: [grh_reduce_at_eq_of_at_place]
uses_definitions: [grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "reduceFamily_atSplit"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "150-152"
  statement_hash: "c6130d0aa136"
  proof_hash: "56c3cef0d02f"
---

## Statement

Let $`N`$ be a finite matrix index set, $`I`$ any index set, and $`E`$ a CM number field. Let $`\mathbf w=(w_j)_{j\in I}`$, $`\mathbf w\colon I\to\Sigma_f`$, be an injective family of finite places of $`E`$, and assume $`\overline{w_a}\ne w_b`$ for every $`a,b\in I`$, where the bar denotes complex conjugation on finite places. For a finite place $`v`$, let $`E_v`$ be its completion, $`\mathcal O_v`$ its valuation ring, and $`k_v`$ its residue field. Write $`K_v=\mathrm{GL}_N(\mathcal O_v)`$ for the integral subgroup at $`v`$, as a subgroup of $`\mathrm{GL}_N(E_v)`$, and put $`K_0=G_f\cap\mathrm{GL}_N(\widehat{\mathcal O}_E)`$, where $`G_f`$ is the finite adelic unitary group for the identity form and $`\widehat{\mathcal O}_E=\prod_v\mathcal O_v`$ is the ring of integral finite adeles. Let $`\mathrm{red}_{\mathbf w}\colon K_0\to\prod_{j\in I}\mathrm{GL}_N(k_{w_j})`$ be the simultaneous reduction, and let $`\mathrm{red}_v\colon K_v\to\mathrm{GL}_N(k_v)`$ be the local reduction.

For a split place $`v`$, write $`\iota_v`$ for the split-place embedding sending $`g`$ to $`g^{(v)}\bigl((g^{-1})^{(v)}\bigr)^*`$, where $`g^{(v)}`$ has component $`g`$ at $`v`$ and identity at every other place, and $`*`$ is adelic conjugate transpose. Then for every $`i\in I`$ and every $`k\in K_{w_i}`$, the element $`\iota_{w_i}(k)`$ belongs to $`K_0`$ and satisfies, for every $`j\in I`$,

```math
\mathrm{red}_{\mathbf w}\bigl(\iota_{w_i}(k)\bigr)_j
=\begin{cases}\mathrm{red}_{w_i}(k), & j=i,\\ 1, & j\ne i,\end{cases}
```

that is, $`\mathrm{red}_{\mathbf w}(\iota_{w_i}(k))`$ is the tuple with entry $`\mathrm{red}_{w_i}(k)`$ at $`i`$ and the identity in every other factor.

## Proof

Put $`v=w_i`$, so $`\overline v\ne v`$. The element $`\iota_v(k)`$ is $`k`$ placed at $`v`$ times the conjugate transpose of $`k^{-1}`$ placed at $`\overline v`$; it is integral because $`k,k^{-1}\in\mathrm{GL}_N(\mathcal O_v)`$ and the involution carries $`\mathcal O_v`$ to $`\mathcal O_{\overline v}`$, and so is its inverse $`\iota_v(k^{-1})`$, hence $`\iota_v(k)\in K_0`$. Its component at $`v`$ is $`k`$, giving the $`i`$-th reduction $`\mathrm{red}_{w_i}(k)`$, and for $`j\ne i`$ its component at $`w_j`$ is the identity because $`w_j\ne v`$ and $`w_j\ne\overline v`$, so the $`j`$-th reduction is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L150-L152)

```lean
lemma reduceFamily_atSplit i (k : Kw n _) : reduceFamily w ⟨atSplit (h.2 i i) k, by simp⟩ =
    Pi.mulSingle i (reduceGL k) := eq_update_iff.2 ⟨reduceAt_eq_of_atPlace (atPlace_atSplit ..),
  fun _ e ↦ reduceAt_eq_one_of_atPlace (atPlace_atSplit_of_ne _ _ (h.1.ne e) (h.2 _ _))⟩
```
