---
type: lemma
title: "The indicator idempotent of a set of finite places is an integral finite adele"
status: draft
source:
  kind: note
  location: "Appendix A, item A.101 of the paper"
depends_on: [grh_mem_ud4]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "idem_mem_Ô"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "37-37"
---

## Statement

Let $`E`$ be a number field, let $`\Sigma_f(E)`$ be its set of finite places, and let $`\mathbb{A}_f^E`$ be its ring of finite adeles. Let $`\widehat{\mathcal O}_E\subseteq \mathbb{A}_f^E`$ be the subring of finite adeles that are integral at every finite place. For every set $`S\subseteq \Sigma_f(E)`$, let $`\mathbf{1}_S\in\mathbb{A}_f^E`$ be the indicator finite adele of $`S`$ with

```math
(\mathbf{1}_S)_w=\begin{cases}1,& w\in S,\\ 0,& w\notin S\end{cases}.
```

Then

```math
\forall S\subseteq \Sigma_f(E),\quad \mathbf{1}_S\in \widehat{\mathcal O}_E .
```

## Proof

**Setup.** The adele $`\mathbf{1}_S`$ is defined by the family $`w\mapsto (\text{if } w\in S \text{ then } 1 \text{ else } 0)`$. It is a legitimate element of the restricted product $`\mathbb{A}_f^E`$ because each component lies in the local integers $`\mathcal O_w`$ (both $`0`$ and $`1`$ belong to $`\mathcal O_w`$). In particular $`(\mathbf{1}_S)_w=(\text{if } w\in S \text{ then } 1 \text{ else } 0)`$ is the coordinate formula for the indicator idempotent.

**Integrality criterion.** Use the characterization of $`\widehat{\mathcal O}_E`$ in the [local integrality criterion for finite adeles (Lemma A.87)](grh_mem_ud4.md), based on the membership criterion for an intersection of subrings. It says $`\widehat{\mathcal O}_E`$ is the intersection over all finite places $`w`$ of the subrings $`\{x : x_w\in\mathcal O_w\}`$, so for $`x\in\mathbb{A}_f^E`$,

```math
x\in\widehat{\mathcal O}_E\iff \forall w\in \Sigma_f(E),\ v_w(x_w)\le 1 ,
```

where $`v_w`$ is the normalized valuation on the completion $`E_w`$. Equivalently, $`x_w\in\mathcal O_w`$ for every $`w`$.

**Proof.** Fix a finite place $`w`$. Split into two cases.

1. If $`w\in S`$, then $`(\mathbf{1}_S)_w=1`$, and $`v_w(1)=1\le 1`$.
2. If $`w\notin S`$, then $`(\mathbf{1}_S)_w=0`$, and $`v_w(0)=0\le 1`$ in the value group with zero. Equivalently, $`0\in\mathcal O_w`$.

In both cases $`v_w((\mathbf{1}_S)_w)\le 1`$. Since $`w`$ was arbitrary, the criterion gives $`\mathbf{1}_S\in\widehat{\mathcal O}_E`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L37-L37)

```lean
@[simp] lemma idem_mem_Ô : idem S ∈ Ô E := by aesop_cat
```
