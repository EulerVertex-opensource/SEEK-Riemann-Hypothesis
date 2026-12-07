---
type: lemma
title: "Divisibility of d by its negative square root in the ring of integers of the cyclotomic extension"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_sqrt_neg_d_in_e, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.sqrtNegDInE_dvd"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "285-286"
  statement_hash: "7493e4596a83"
  proof_hash: "7954f0972b1b"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, set $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E`$ be the cyclotomic extension of $`K`$ of order $`N_1=N_1(P,s)=N_0\cdot 3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md) of $`s`$. Let $`\sqrt{-d}\in\mathcal O_E`$ [↗](../definitions/grh_sqrt_neg_d_in_e.md) be the image of $`i\sqrt d\in\mathcal O_K`$ under the induced ring map $`\mathcal O_K\to\mathcal O_E`$. Then $`\sqrt{-d}\mid d`$ in $`\mathcal O_E`$, where $`d`$ is cast from $`\mathbb N`$ into $`\mathcal O_E`$.

## Proof

By the parameter hypotheses, $`d`$ is a prime congruent to $`7`$ modulo $`8`$, hence congruent to $`3`$ modulo $`4`$. Thus $`c_0=(1+i\sqrt d)/2`$ is an algebraic integer in $`K`$. The element $`u=2c_0-1`$ of $`\mathcal O_K`$ is $`i\sqrt d`$, and its square is $`u^2=-d`$ in $`\mathcal O_K`$. Write $`\varphi\colon\mathcal O_K\to\mathcal O_E`$ for the induced ring map, so that $`\sqrt{-d}=\varphi(u)`$ by definition. Since $`\varphi`$ preserves multiplication, negation, and natural-number casts, $`(\sqrt{-d})^2=\varphi(u^2)=\varphi(-d)=-d`$ in $`\mathcal O_E`$. Therefore $`\sqrt{-d}\,(-\sqrt{-d})=-(\sqrt{-d})^2=d`$, and $`-\sqrt{-d}\in\mathcal O_E`$ is the required divisibility witness.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L285-L286)

```lean
lemma sqrtNegDInE_dvd :
  P.sqrtNegDInE s ∣ P.d := by simpa using congr(P.sqrtNegDInE s ∣ $(sqrtNegDInt_sq P.d))
```
