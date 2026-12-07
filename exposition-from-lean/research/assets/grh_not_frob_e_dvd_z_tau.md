---
type: lemma
title: "No Frobenius iterate of the chart element E divides zτ"
status: draft
source:
  kind: note
depends_on: [grh_frob_e_dvd_iff]
uses_definitions: [grh_z_tau, grh_kummer_chart, lib_ainf_cyclotomic_elements, grh_frob_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.not_frobE_dvd_zTau"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "173-174"
  statement_hash: "2c74db2da6ef"
  proof_hash: "5b36778e2ae4"
---

## Statement

Let $`p\in\mathbb N`$ be prime. Let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$ for the ring of $`p`$-typical Witt vectors of the tilt of the ring of integers $`\mathcal O_C`$ of $`C_p`$. In the underlying chart, let $`S\subseteq A_{\inf}`$ be the image of the chart's power series map, let $`z\in S`$ be the image of $`X`$, and let $`E\in S`$ be the image of the chart series $`X^eA(X)+p`$, where $`A(X)`$ is the chart's unit series. Put $`\tau=[\varepsilon^{1/p}]-1`$ [↗](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), where the brackets denote the Teichmüller lift of the chosen cyclotomic tilt element, and put $`\delta=\tau z\in A_{\inf}`$, the [Kummer chart element](../definitions/grh_z_tau.md) $`\tau z`$. If $`\varphi|_S`$ denotes the restriction of Frobenius to $`S`$, then for every $`a\in\mathbb N`$, the image of the [Frobenius iterate](../definitions/grh_frob_e.md) $`\varphi^a(E)=(\varphi|_S)^a(E)`$ in $`A_{\inf}`$ does not divide $`\delta`$ in $`A_{\inf}`$.

## Proof

Let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be Fontaine's homomorphism and $`\varphi`$ the Frobenius automorphism of $`A_{\inf}`$ (whose restriction to $`S`$ is $`\varphi|_S`$). Write $`c=(f,\alpha,A(X),\varpi^\flat,e)`$ for the underlying chart of $`k`$, so that $`z=\alpha(X)=[\varpi^\flat]`$ and $`E=\alpha(X^eA(X)+p)`$. Since $`\varphi`$ acts on Teichmüller lifts by $`[x]\mapsto [x^p]=[x]^p`$, we have $`\varphi^a(z)=z^{p^a}`$, which is divisible by $`z`$ in $`A_{\inf}`$ because $`p^a\ge 1`$. Similarly, $`\varphi^a(\tau)=[\varepsilon^{1/p}]^{p^a}-1`$ is divisible by $`\tau=[\varepsilon^{1/p}]-1`$ in $`A_{\inf}`$, so $`\delta=\tau z`$ divides $`\varphi^a(\delta)`$ in $`A_{\inf}`$. Suppose for contradiction that the image of $`\varphi^a(E)`$ in $`A_{\inf}`$ divides $`\delta`$; then by transitivity it divides $`\varphi^a(\delta)`$. Applying [divisibility by the Frobenius iterate of a chart element](grh_frob_e_dvd_iff.md) to the underlying chart $`c`$ at index $`a`$, this implies
```math
\theta\bigl(\varphi^{-a}(\varphi^a(\delta))\bigr)=\theta(\delta)=\theta(\tau)\theta(z)=0
```
in the integral domain $`\mathcal O_C\subseteq C_p`$. However, $`\theta(\tau)=(\varepsilon^{1/p})^\sharp-1\ne 0`$ because $`(\varepsilon^{1/p})^\sharp`$ is a primitive $`p`$-th root of unity in $`\mathcal O_C`$ (so $`(\varepsilon^{1/p})^\sharp\ne 1`$). Moreover, at index $`0`$, $`E=\varphi^0(E)`$ divides $`E`$ in $`A_{\inf}`$, so [divisibility by the Frobenius iterate of a chart element](grh_frob_e_dvd_iff.md) gives $`\theta(E)=0`$, whence
```math
\theta(z)^e\theta(\alpha(A(X)))+p=0,
```
and thus $`\theta(z)^e\theta(\alpha(A(X)))=-p`$ in $`\mathcal O_C`$. Since $`A(X)`$ is a unit in $`W(\mathbb F_{p^f})[[X]]`$, $`\theta(\alpha(A(X)))`$ is a unit in $`\mathcal O_C`$, whereas $`-p`$ is not a unit in $`\mathcal O_C`$ (its $`p`$-adic norm in $`C_p`$ is $`p^{-1}<1`$); hence $`e>0`$. Since $`p\ne 0`$ in $`\mathcal O_C\subseteq C_p`$, the equality $`\theta(z)^e\theta(\alpha(A(X)))=-p`$ with $`e>0`$ forces $`\theta(z)\ne 0`$, contradicting $`\theta(\tau)\theta(z)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L173-L174)

```lean
/-- For a Kummer chart and a ≥ 0, the element δ = zτ of A_inf is prime to φ^a(E), that is, not
divisible by it. -/
lemma not_frobE_dvd_zTau a : ¬↑(k.frobE a) ∣ k.zTau :=
  (·.trans (zTau_dvd_phi_pow_smul a)).mt (by simp)
```
