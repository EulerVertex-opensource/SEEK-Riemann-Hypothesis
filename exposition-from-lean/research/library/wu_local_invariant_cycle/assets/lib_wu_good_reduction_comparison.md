---
type: theorem
title: "Wu specialization has the crystalline comparison normalization in good reduction"
status: draft
source:
  kind: paper
  paper_id: wu_local_invariant_cycle
  location: "Semistable construction §3.1.1-3.1.2, (3.1), (3.7)-(3.8) and C_st isomorphism c_st, pp. 6-8 (PDF pp. 6-8); smooth case mentioned only in §1.2, p. 2 (checked 2026-12-01)"
depends_on: ["lib_wu_full_rigid_crystalline_specialization"]
uses_definitions: ["lib_wu_specialization_base"]
tags: [published_premise, batch13_source_registration]
---

## Statement

Assume additionally that $`X/R`$ is smooth proper, and write $`X_s`$ for its special fibre. Under the rational rigid–crystalline identification, [Wu's](lib_wu_full_rigid_crystalline_specialization.md) $`\mathrm{sp}^{\prime}_X`$ is the crystalline comparison identification

```math
H^i_{\mathrm{cris}}(X_s/W(k))[1/p]\simeq D_{\mathrm{cris},K}(H^i_{\mathrm{et}}(X_{\bar K},\mathbb Q_p)).
```

The associated multiplication map after tensoring with $`B_{\mathrm{cris}}`$ is an isomorphism, compatible with Frobenius and Galois. This is the smooth special case of the displayed construction, not an application of the slope-range theorem.

## Proof

For a smooth special fibre the strata complex in Proposition 3.1 has only its first term. Thus (3.7)–(3.8) identify rigid cohomology with Hyodo–Kato cohomology and have zero monodromy. Compose with the $`C_{\mathrm{st}}`$ comparison displayed immediately after (3.8) and take $`N=0`$; this is the $`B_{\mathrm{cris}}`$ comparison and its invariant identification. Wu states only the semistable construction (§3.1, p. 6); the smooth case is mentioned without proof in §1.2, p. 2. The last step, that the $`C_{\mathrm{st}}`$ comparison at $`N=0`$ is the crystalline comparison isomorphism in good reduction, is a standard compatibility (Fontaine–Messing, Faltings, Tsuji) that Wu does not state; its location in those sources has not been checked.

## Source scope

Own-word extraction from the cited location; source-faithfulness and approval remain pending.

Corrected in place (citation check round 9, 2026-12-01; tools/citation-check/NODE_ISSUES.md): the statement is unchanged; the proof now says that Wu states only the semistable construction and that the good-reduction step is a standard compatibility whose location in the cited sources has not been checked, so this node remains partial.
