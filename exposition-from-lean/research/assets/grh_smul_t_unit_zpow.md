---
type: lemma
title: "Galois action on integer powers of Fontaine’s period"
status: draft
source:
  kind: note
depends_on: [lib_t_galois_frobenius_action]
uses_definitions: [grh_t_unit_2, grh_t_period]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "smul_tUnit_zpow"
  module: "Lib.PadicHodge.TateSen.DeRhamFiltration"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/TateSen/DeRhamFiltration.lean"
  lines: "55-56"
  statement_hash: "9fb811e11404"
  proof_hash: "e3f3522b6f56"
---

## Statement

Let $`p`$ be a prime natural number, let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\chi_{\mathrm{cyc}}:G_p\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character. Let $`t\in B_{\mathrm{dR}}^\times`$ be the [unit](../definitions/grh_t_unit_2.md) given by the image of [Fontaine's period](../definitions/grh_t_period.md) in the fraction field $`B_{\mathrm{dR}}`$ of $`B_{\mathrm{dR}}^+`$. Write $`\iota:\mathbb Z_p\to B_{\mathrm{dR}}`$ for the structure map. For every $`g\in G_p`$ and every $`k\in\mathbb Z`$, the following equality holds in $`B_{\mathrm{dR}}`$:

```math
g\bigl(t^k\bigr)=\iota\bigl(\chi_{\mathrm{cyc}}(g)^k\bigr)\,t^k.
```

Both integer powers are taken in their respective unit groups, and then viewed as elements of $`\mathbb Z_p`$ and $`B_{\mathrm{dR}}`$.

## Proof

By [Galois and Frobenius action on Fontaine's element t](../library/fontaine_corps_periodes_padiques/assets/lib_t_galois_frobenius_action.md), extended from $`t`$ to its integer powers. The cited Galois law $`g(t)=\chi_{\mathrm{cyc}}(g)\,t`$ is part of the defining properties of the chosen [Fontaine period](../definitions/grh_t_period.md) $`t_A\in A_{\max}`$, and it holds for its image $`t`$ in $`B_{\mathrm{dR}}`$ because the canonical maps $`A_{\max}\to B^+\to B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ are $`G_p`$-equivariant homomorphisms of $`\mathbb Z_p`$-algebras.

Each $`g\in G_p`$ acts on the field $`B_{\mathrm{dR}}`$ by a ring automorphism fixing $`\iota(\mathbb Z_p)`$. Hence for $`k\ge0`$,
```math
g\bigl(t^k\bigr)=g(t)^k=\bigl(\iota(\chi_{\mathrm{cyc}}(g))\,t\bigr)^k=\iota\bigl(\chi_{\mathrm{cyc}}(g)^k\bigr)\,t^k.
```
For $`k<0`$, apply $`g`$ to $`t^{k}t^{-k}=1`$: since $`g(t^{-k})=\iota(\chi_{\mathrm{cyc}}(g)^{-k})\,t^{-k}`$ by the case just shown and $`\chi_{\mathrm{cyc}}(g)\in\mathbb Z_p^\times`$, we get $`g(t^k)=g(t^{-k})^{-1}=\iota(\chi_{\mathrm{cyc}}(g)^{k})\,t^{k}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/TateSen/DeRhamFiltration.lean#L55-L56)

```lean
lemma smul_tUnit_zpow g (k : ℤ) : g • ↑(tUnit ^ k) = (cyclotomicGp g ^ k).1 • (tUnit ^ k).1 := by
  cases k <;> cases exists_tPeriod.choose_spec <;> simp_all [tPeriod] <;> ring!
```
