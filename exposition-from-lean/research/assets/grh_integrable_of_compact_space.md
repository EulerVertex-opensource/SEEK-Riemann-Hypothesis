---
type: lemma
title: "Continuous functions on a compact space are integrable for measures finite on compact sets"
status: draft
source:
  kind: note
  location: "Appendix A, item A.16 of the paper"
depends_on: [grh_has_compact_support_integrable]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "integrable_of_compactSpace"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "80-81"
---

## Statement

**Setting.** Let $`X`$ be a topological space with a $`\sigma`$-algebra such that every open set is measurable. Let $`\nu`$ be a measure on $`X`$ that is finite on compact sets, so $`\nu(K)<\infty`$ for every compact $`K\subseteq X`$. Let $`E`$ be a normed abelian group. The function $`f`$ in this lemma is $`f : X\to E`$. Neither a Hausdorff nor a second-countability hypothesis is assumed.

**Statement.** Assume that $`X`$ is a compact space and that $`f:X\to E`$ is continuous. Then $`f`$ is integrable with respect to $`\nu`$:

```math
\forall\, f : X \to E,\ \ \mathrm{continuous}(f)\ \Longrightarrow\ \mathrm{integrable}(f,\nu).
```

Here $`\mathrm{integrable}(f,\nu)`$ means $`f`$ is $`\nu`$-a.e. strongly measurable and has finite integral (with $`\int^{-}`$ denoting the lower Lebesgue integral of $`[0,\infty]`$-valued functions):

```math
\int^{-} \|f(x)\|_e \, d\nu(x) < \infty .
```

Here $`\|\cdot\|_e`$ denotes the extended nonnegative norm $`y\mapsto\|y\|\in[0,\infty]`$ on $`E`$.

## Proof

**Step 1: $`f`$ has compact support.** $`\mathrm{has\,compact\,support}(f)`$ means that the support $`\mathrm{supp} f=\overline{\{x: f(x)\neq 0\}}`$ is compact. The set $`\mathrm{supp} f`$ is closed in $`X`$. Since $`X`$ is compact as a subset of itself, a closed subset of $`X`$ is compact. Thus every function on a compact space has compact support. Hence

```math
\mathrm{has\,compact\,support}(f).
```

**Step 2: apply the compact-support lemma.** The local lemma “continuous compactly supported functions are integrable for measures finite on compacts” has the form

```math
\mathrm{has\,compact\,support}(f)\ \wedge\ \mathrm{continuous}(f)\ \Longrightarrow\ \mathrm{integrable}(f,\nu).
```

Every continuous function with compact support is integrable with respect to $`\nu`$ under the stated hypotheses. The local lemma, applied to the compact support from Step 1 and the continuity hypothesis, gives $`\mathrm{integrable}(f,\nu)`$. The ambient hypotheses of that lemma (measurability of every open set in $`X`$, finiteness of $`\nu`$ on compact sets, and the normed abelian group structure on $`E`$) hold by the stated assumptions, so the lemma applies.

**Step 3: direct check of the cited fact (self-contained).** This confirms the lemma used in Step 2 under the present hypotheses. If $`X=\emptyset`$, then $`f`$ is trivially integrable. Otherwise:

1. *Finite measure.* The whole space $`X`$ is compact, so $`\nu(X)<\infty`$ by finiteness on compacts.
2. *Bounded.* $`x\mapsto\|f(x)\|`$ is a continuous real function on the nonempty compact space $`X`$, so it is bounded by some $`M\ge 0`$. Therefore

   $`\displaystyle \int^{-}\|f\|_e\,d\nu\ \le\ \int^{-} M\,d\nu\ =\ M\,\nu(X)\ <\ \infty ,`$

   so $`f`$ has finite integral.
3. *Strong measurability.* The image $`f(X)`$ is compact in the metric space $`E`$, hence separable. For every open $`U\subseteq E`$, $`f^{-1}(U)`$ is open in $`X`$, hence measurable since every open set is measurable. So $`f`$ is measurable for the Borel $`\sigma`$-algebra of $`E`$ and takes values in a separable subset. Choose a sequence $`(d_k)_{k\ge 0}`$ dense in $`f(X)`$. The standard approximation by simple functions $`f_n`$, each $`f_n(x)`$ the first of $`d_0,\dots,d_n`$ nearest to $`f(x)`$, uses measurable level sets and satisfies $`f_n\to f`$ pointwise. Hence $`f`$ is strongly measurable, and in particular a.e. strongly measurable.

The two parts together give $`\mathrm{integrable}(f,\nu)`$. $`\blacksquare`$

The proof in the formalization also uses the following results.

- [Continuous compactly supported functions are integrable for measures finite on compacts](grh_has_compact_support_integrable.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L80-L81)

```lean
lemma integrable_of_compactSpace [CompactSpace X] (c : Continuous f := by
  fun_prop (disch := simp)) : Integrable f ν := HasCompactSupport.integrable (.of_compactSpace _) c
```
