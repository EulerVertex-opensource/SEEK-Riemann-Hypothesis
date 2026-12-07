---
type: theorem
title: "Strong duality for the flow linear program (cited from the source)"
status: draft
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.5 §5, 'Strong duality, cited', (III.97), pp. 91–92; Remark (2) after Theorem J, p. 93"
depends_on: [lp_weak_duality]
uses_definitions: [flow_linear_program]
tags: [part-iii, divisibility, linear-programming, quoted]
---

# Strong duality for the flow linear program (cited from the source)

For $\ell\ge3$ and $d$ even there is a dual $\sigma$ with $\sum_sD(s)(\gamma-\sigma(s))=F(D)$ and $\ell^i\sigma(s)+\sigma(s+i)\ge1$ for all odd $i\ge1$. For such $\sigma$, if $s+\alpha=s'+\alpha'$ with $\alpha+\alpha'$ odd, then $\ell^\alpha\sigma(s)+\ell^{\alpha'}\sigma(s')\ge1$.

## Proof

Cited from the Lean (`strongDuality`, of type `LemmaFa`), not proved in the paper. The source's Remark (2) observes it is the LP duality theorem plus two reductions: replacing $\sigma$ by $\min(\sigma,1)$, and reducing odd $i\ge d$ to $i'<d$. The consequence is $\ell^{\alpha'}$ times $\ell^{\alpha-\alpha'}\sigma(s)+\sigma(s+(\alpha-\alpha'))\ge1$ (or the symmetric case).
