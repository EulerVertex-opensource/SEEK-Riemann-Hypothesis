---
type: project
schema_version: 2
# One entry per result the project must establish; the loop is ready when all are approved.
required_results:
  - id: grh_riemann_hypothesis
    role: main theorem (the Riemann hypothesis)
  - id: grh_riemann_zeta_eq_zero_re
    role: main theorem (zeros of the Riemann zeta function)
  - id: grh_l_function_ne_zero_of_half_lt_re
    role: main theorem (nonvanishing of Dirichlet L-functions for Re(s) > 1/2)
  - id: grh_l_function_eq_zero_re
    role: main theorem (GRH for Dirichlet L-functions)
  - id: grh_l_function_eq_zero_re_of_is_primitive
    role: main theorem (GRH for primitive Dirichlet L-functions)
---

# Project

## Main Problem

Give a complete, self-contained natural-language proof of the five final theorems of the Lean 4 formalization `grh-compact` (repository lsernau/grh-lean, commit `72fead102f663d5c7a407964a13dc0cf9d977207`): the Riemann hypothesis, the statement that every zero of the Riemann zeta function other than the trivial zeros and $`s=1`$ has real part $`\tfrac12`$, the nonvanishing of Dirichlet $`L`$-functions for $`\mathrm{Re}(s)>\tfrac12`$, and the statement that every zero of a Dirichlet $`L`$-function in the critical strip lies on the critical line, for all characters and for primitive ones.

## Scope and Assumptions

- The research nodes translate the Lean declarations on which these five theorems depend: starting from 6,600 declarations extracted from `grh-compact`, the five main theorems depend transitively on 4,491 nodes (2,544 results, 1,642 definitions, and 305 cited results from the literature), with 42,612 dependencies between them. Each translated node keeps a link to the pinned Lean source in its `## Formalization` section.
- The Lean proof is accepted as correct; the nodes are faithful translations, not new proofs.
- Results of Mathlib (commit `56a005855ea17e0b0958f73ec801ae140b0a1679`) are taken as known background for an expert reader: standard results are cited by their usual names and routine facts are used without comment. Standard results cited from the literature are collected under `research/library/` (345 nodes across 109 sources; 305 of them from 97 sources lie in the dependency closure of the five main theorems).
- Missing references from the initial source-text extraction were filled during completion and natural-language verification (including 371 `kb-fill` nodes for short Lean lemmas and auxiliary definitions named in the paper's dependency lists).

## Intended Contribution

A readable proof of the five theorems, written as ordinary mathematics, organised as a dependency graph of definitions and results that a mathematician can check node by node.

## Background

The Lean formalization proves GRH for Dirichlet $`L`$-functions and deduces the Riemann hypothesis. The guide `grh-compact/GUIDE.md` in the Lean repository describes the strategy; `main.pdf` and `main_guide.pdf` in this project folder are the full working draft and standalone reader's guide in paper format.
