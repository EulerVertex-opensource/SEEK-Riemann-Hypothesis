---
type: lemma
title: "Divisibility criterion for the first de Rham filtration step after inverse Frobenius"
status: draft
source:
  kind: note
depends_on: [grh_algebra_map_mem_hodge_fil_one_iff, grh_frob_e_dvd_iff]
uses_definitions: [grh_hodge_fil, grh_kummer_chart, grh_chart_s, grh_chart_e, grh_frob_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.phiInvToBdR_mem_hodgeFil_one_iff"
  module: "Lib.PadicHodge.WachKisin.DeRhamValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/DeRhamValues.lean"
  lines: "49-50"
  statement_hash: "0bb25682160c"
  proof_hash: "5ccf472e1068"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for $`\Gamma`$. Write $`c`$ for its underlying chart, $`S\subseteq A_{\inf}`$ for the [image](../definitions/grh_chart_s.md) of its power-series map, and $`E\in S`$ for its [distinguished element](../definitions/grh_chart_e.md). Let $`\varphi`$ be the Witt-vector Frobenius on $`A_{\inf}=W(\mathcal O_C^\flat)`$, also written $`\varphi`$ for its restriction to $`S`$, and let $`\varphi^a(E)\in S`$ be the [Frobenius iterate](../definitions/grh_frob_e.md) of $`E`$. Write $`\iota:A_{\inf}\to B_{\mathrm{dR}}`$ for the structure map, $`\varphi^{-a}\colon A_{\inf}\to B_{\mathrm{dR}}`$ for the inverse Frobenius followed by $`\iota`$, and $`t`$ for Fontaine’s period. Then for every $`a\in\mathbb N`$ and every $`r\in A_{\inf}`$,

```math
\varphi^{-a}(r)\in \mathrm{Fil}^1 B_{\mathrm{dR}}=tB_{\mathrm{dR}}^+
\quad\Longleftrightarrow\quad
\varphi^a(E)\mid r\quad\text{in }A_{\inf},
```

where $`\mathrm{Fil}^1 B_{\mathrm{dR}}`$ is the first step of the [de Rham filtration](../definitions/grh_hodge_fil.md) and $`\varphi^a(E)`$ is viewed in $`A_{\inf}`$ via the inclusion of $`S`$.

## Proof

An element of $`B_{\mathrm{dR}}^+`$ lies in $`\mathrm{Fil}^1 B_{\mathrm{dR}}=tB_{\mathrm{dR}}^+`$ exactly when Fontaine's map $`\theta`$, extended to $`B_{\mathrm{dR}}^+`$, vanishes on it, so $`\varphi^{-a}(r)\in\mathrm{Fil}^1 B_{\mathrm{dR}}`$ if and only if $`\theta(\varphi^{-a}(r))=0`$. Since the original Fontaine map on the Witt-vector ring has kernel $`EA_{\inf}`$ and $`\varphi^a`$ is an automorphism of $`A_{\inf}`$, the kernel of $`\theta\circ\varphi^{-a}`$ is $`\varphi^a(E)A_{\inf}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/DeRhamValues.lean#L49-L50)

```lean
/-- For r in A_inf, the image of φ^{−a}(r) in B_dR lies in tB_dR^+ if and only if φ^a(E) divides
r in A_inf. -/
lemma phiInvToBdR_mem_hodgeFil_one_iff : phiInvToBdR a r ∈ hodgeFil 1 ↔ ↑(k.frobE a) ∣ r :=
  algebraMap_mem_hodgeFil_one_iff.trans (by simp [frobE_dvd_iff, ← thetaPhiInv_phi_pow a])
```
