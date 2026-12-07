---
type: definition
title: "Definition (derived descent for a cover)"
status: draft
source:
  kind: paper
  paper_id: bhatt_mathew_arc_topology
  location: "Remark 1.4, §1.1, p. 3 (PDF p. 3); §1.2 opening paragraph, p. 3 (PDF p. 3); Definition 1.5, §1.2, p. 4 (PDF p. 4) (checked 2026-12-01)"
depends_on: ["lib_bm_valuation_cover"]
tags: [published_premise, batch13_source_registration]
---

## Statement

Let $`\mathrm{Sch}_{\mathrm{qcqs}}`$ be the category of quasi-compact quasi-separated schemes, and let $`\mathcal C`$ be an $`\infty`$-category in which the limits below exist. For a presheaf $`F\colon\mathrm{Sch}_{\mathrm{qcqs}}^{\mathrm{op}}\to\mathcal C`$ and a morphism $`Y\to X`$, write $`\mathrm{Tot}`$ for the $`\infty`$-categorical limit of the cosimplicial diagram obtained by applying $`F`$ to its Čech nerve. The functor $`F`$ satisfies descent for $`Y\to X`$ when $`F(X)\to\mathrm{Tot}(F(Y)\rightrightarrows F(Y\times_XY)\mathrel{\substack{\rightarrow\\\rightarrow\\\rightarrow}}\cdots)`$ is an equivalence. It satisfies arc-descent when it has the sheaf property for the [arc-topology](lib_bm_valuation_cover.md), including the condition that it carries finite disjoint unions to finite products.

## Source scope

Own-word extraction from the cited location; source-faithfulness and approval remain pending.
