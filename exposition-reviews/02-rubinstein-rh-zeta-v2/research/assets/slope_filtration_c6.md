---
type: theorem
title: "The filtration by slopes (C6), Stuhler and Grayson (cited)"
status: draft
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.11, (C6), p. 200"
uses_definitions: [lattices_with_norms_m2]
tags: [part-iii, assembly, cited]
---

# The filtration by slopes (C6), Stuhler and Grayson (cited)

Cited in the source from Stuhler [Stu76] and Grayson [Gra84, §1], from memory (no theorem numbers). Transcribed from the source:

(cited: U. Stuhler [Stu76] for $K=\mathbb Q$; D. Grayson [Gra84, §1] for lattices over the integers of a number field; from memory: no local copy of either paper was consulted, so no theorem numbers are given). *Let $\Lambda$ be a lattice with norms of rank $r_1\ge1$.*

1.  *The slopes of the nonzero submodules of $\Lambda$ are bounded above and their maximum is attained; the minimum defining $\mu_{\min}(\Lambda)$ is attained.*

2.  *There are saturated submodules $0=\Lambda_0\subsetneq \Lambda_1\subsetneq\dots\subsetneq \Lambda_l=\Lambda$ such that the numbers $\mu_i=\mu(\Lambda_i/\Lambda_{i-1})$ satisfy $\mu_1>\mu_2>\dots>\mu_l$, and $\mu_{\max}(\Lambda/\Lambda_i)=\mu_{i+1}$ for $0\le i<l$. Moreover $\mu_l=\mu_{\min}(\Lambda)$.*

3.  *For a saturated submodule $\Lambda'$: $\deg \Lambda=\deg \Lambda'+\deg(\Lambda/\Lambda')$.*

A chain as in (ii) is unique (this too is in the papers cited); it is called *the filtration by slopes* of $\Lambda$. Uniqueness is not used below: any chain as in (ii) serves. Part (iii) is elementary: a $\mathbb Z$-basis of $\Lambda'$ extends to a $\mathbb Z$-basis of $\Lambda$ because $\Lambda/\Lambda'$ has no torsion, the volume of the fundamental parallelepiped is the volume of its base in $V'_{\mathbb R}$ times the volume of its projection to the orthogonal complement, and $\mathrm{cst}_K\cdot r_1$ is additive in $r_1$. In the example above the filtration is $0\subset\mathbb Z[i]e_1\subset \Lambda$, with $\mu_1=0$, $\mu_2=-2\log2$. The *slopes of $\Lambda$ with multiplicity* are the $r_1$ numbers $y_1\ge\dots\ge y_{r_1}$ in which $\mu_i$ occurs $\mathrm{rk}(\Lambda_i/\Lambda_{i-1})$ times. By (iii), $\sum_jy_j=\deg \Lambda$; and $y_j\ge\mu_{\min}(\Lambda)$ by (ii).

**Alternative to the Lean proof**

## Proof

Cited; not proved in the paper (part (iii) is elementary, as the source notes).
