---
type: lemma
title: "Nondivisibility of $`p`$ by Frobenius iterates of the Kummer chart element"
status: draft
source:
  kind: note
depends_on: [grh_frob_e_dvd_iff]
uses_definitions: [grh_frob_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.not_frobE_dvd_p"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "151-151"
  statement_hash: "19e6d0510099"
  proof_hash: "4caef0d6f858"
---

## Statement

Let $`p`$ be a prime natural number. Let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for this data. Write $`S\subseteq A_{\inf}=W(\mathcal O^\flat)`$ for the image subalgebra of the underlying chart, where $`\mathcal O^\flat`$ is the tilt of the ring of integers $`\mathcal O_C`$ of $`C_p`$. Let $`E\in S`$ be the image of the chart's series $`X^e A(X)+p`$, with $`e`$ its exponent and $`A(X)`$ its unit series. Write $`\varphi|_S`$ for the restriction of Frobenius to $`S`$ and $`\iota:S\hookrightarrow A_{\inf}`$ for the inclusion. For every $`a\in\mathbb N`$, including $`a=0`$,
```math
\iota\bigl(\varphi^a(E)\bigr)\nmid p\cdot 1_{A_{\inf}}
```
in $`A_{\inf}`$, where $`\varphi^a(E)=(\varphi|_S)^a(E)`$ is the [Frobenius iterate of the chart element](../definitions/grh_frob_e.md).

## Proof

Applying [divisibility by the Frobenius iterate of a chart element](grh_frob_e_dvd_iff.md) to the underlying chart of $`k`$ (with prime $`p`$, image subalgebra $`S\subseteq A_{\inf}`$, and chart element $`E\in S`$), the exponent $`a\in\mathbb N`$, and the element $`p\cdot 1_{A_{\inf}}\in A_{\inf}`$, we have $`\iota(\varphi^a(E))\mid p\cdot1_{A_{\inf}}`$ in $`A_{\inf}`$ if and only if $`\theta(\varphi^{-a}(p\cdot1_{A_{\inf}}))=0`$ in $`\mathcal O_C`$, where $`\theta\colon A_{\inf}\to\mathcal O_C`$ is Fontaine's homomorphism and $`\varphi`$ is the Frobenius automorphism of $`A_{\inf}`$. Since $`\varphi`$ is a ring automorphism and $`\theta`$ is a ring homomorphism, $`\theta\circ\varphi^{-a}`$ is a ring homomorphism and hence sends $`p\cdot1_{A_{\inf}}`$ to $`p\cdot1_{\mathcal O_C}\in\mathcal O_C\subseteq\mathbb C_p`$. Because $`\mathbb C_p`$ is a field of characteristic zero and $`p`$ is prime (so $`p\ne0`$), $`p\cdot1_{\mathcal O_C}\ne0`$, and therefore $`\iota(\varphi^a(E))\nmid p\cdot1_{A_{\inf}}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L151-L151)

```lean
/-- For a Kummer chart and a ≥ 0, the element p of A_inf is prime to φ^a(E), that is, not
divisible by it. -/
lemma not_frobE_dvd_p a : ¬(k.frobE a).1 ∣ p := by simp
```
