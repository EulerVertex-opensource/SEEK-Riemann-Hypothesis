---
type: definition
title: "A prime-degree Galois base-change step"
status: draft
depends_on: [grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsStep"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "60-66"
  statement_hash: "f54db9e8bbd4"
  proof_hash: "d811ea641264"
---

## Statement

Let $`E`$ be a CM number field, let $`E'`$ be a field equipped with an $`E`$-algebra structure, and let $`\mu\colon (\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a multiplicative homomorphism, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. We say that $`(E',\mu)`$ is a step over $`E`$ if the following conditions hold.

- $`E`$ is [stably unramified](grh_stably_unram.md) in the sense that it contains a primitive $`5040`$th root of unity.
- $`E'`$ is a CM number field, the extension $`E'/E`$ is Galois, and its degree $`[E':E]`$ is prime.
- The kernel of $`\mu`$ is open in the group $`(\mathbb A_{E,f})^\times`$ of finite ideles of $`E`$.
- For every $`x\in E^\times`$, one has $`\mu(x_f)=1`$, where $`x\mapsto x_f`$ is the diagonal map from $`E^\times`$ into the finite ideles of $`E`$.
- For every $`z\in(\mathbb A_{E,f})^\times`$, with $`\overline z`$ denoting its CM conjugate, one has

  $`\displaystyle \mu(z\overline z)=1 \quad\Longleftrightarrow\quad \exists x\in E^\times\;\exists y\in(\mathbb A_{E',f})^\times, \qquad z=x_f\,\mathrm{N}_{\mathbb A_{E'}/\mathbb A_E}(y).`$

  Here $`\mathrm{N}_{\mathbb A_{E'}/\mathbb A_E}`$ is the map on units induced by the algebra norm from $`\mathbb A_{E',f}`$ to $`\mathbb A_{E,f}`$.
- There exists $`c\in\mathcal O_{E'}`$, the ring of integers of $`E'`$, such that $`\mathrm{Tr}_{E'/E}(c)=1`$ in $`E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L60-L66)

```lean
/-- A step: E stably unramified, E' CM and Galois of prime degree over E with an integer of
trace 1, μ of open kernel, trivial on E^×, with μ(zz̄) = 1 iff z ∈ E^×·Nm(finite ideles of
E'). -/
class IsStep extends StablyUnram E, NumberField E', IsCMField E', IsGalois E E',
    Fact (Module.finrank E E').Prime where
  isOpen_ker : μ.ker.IsOpen
  apply_principal x : μ (principalIdele x) = 1
  apply_norm_eq_one_iff z : μ (z * star z) = 1 ↔ ∃ x y, z =
    principalIdele x * .map (adeleNorm E E') y
  exists_trace_eq_one : ∃ c : 𝓞 E', Algebra.trace E E' c = 1
```
