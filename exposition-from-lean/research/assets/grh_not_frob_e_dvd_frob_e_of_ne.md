---
type: lemma
title: "Nondivisibility of distinct Frobenius iterates of a Kummer chart element"
status: draft
source:
  kind: note
depends_on: [grh_frob_e_dvd_phi_pow_tau, grh_frob_e_dvd_iff, grh_p_not_dvd_frob_e]
uses_definitions: [grh_eps_root]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.not_frobE_dvd_frobE_of_ne"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "159-161"
  statement_hash: "85688490960f"
  proof_hash: "b06258a063b3"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`k`$ be a Kummer chart for $`(\Gamma,j)`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$ for the ring of $`p`$-typical Witt vectors of the tilt of the ring of integers of $`\mathbb C_p`$. Let $`A(X)`$ be the unit formal power series of the underlying chart. Write $`E\in S`$ for the image of the chart’s series $`X^eA(X)+p`$ (where $`e`$ is the chart’s natural-number exponent) in its subalgebra $`S\subseteq A_{\inf}`$, and let $`\varphi`$ be the Frobenius of $`A_{\inf}`$, which restricts to $`S`$. For any $`a,b\in\mathbb N`$ with $`a\ne b`$, one has

```math
\varphi^a(E)\nmid\varphi^b(E)\qquad\text{in }A_{\inf}.
```

## Proof

For every $`n\in\mathbb N`$, applying the [divisibility criterion for Frobenius iterates of the chart element](grh_frob_e_dvd_iff.md) to the underlying chart of $`k`$ shows that $`\varphi^n(E)\mid r`$ in $`A_{\inf}`$ if and only if $`\theta(\varphi^{-n}(r))=0`$ in $`\mathcal O_C`$, so $`\varphi^n(E)`$ generates $`\ker(\theta\circ\varphi^{-n})`$. Moreover, $`\varphi^n(E)\ne 0`$ because $`p\nmid\varphi^n(E)`$ in $`A_{\inf}`$ by [nondivisibility of Frobenius iterates](grh_p_not_dvd_frob_e.md) by $`p`$ (applied to $`k`$, whereas $`p\mid 0`$), and $`\varphi^n(E)\nmid 1`$ (so $`\varphi^n(E)`$ is not a unit) because $`\theta(\varphi^{-n}(1))=1\ne 0`$ in $`\mathcal O_C`$. Since $`\theta\circ\varphi^{-n}`$ is a ring homomorphism into the integral domain $`\mathcal O_C`$, $`\varphi^n(E)\mid xy`$ implies $`\theta(\varphi^{-n}(x))\,\theta(\varphi^{-n}(y))=0`$, hence $`\theta(\varphi^{-n}(x))=0`$ or $`\theta(\varphi^{-n}(y))=0`$, so $`\varphi^n(E)\mid x`$ or $`\varphi^n(E)\mid y`$; thus each $`\varphi^n(E)`$ is a prime element of $`A_{\inf}`$. With $`\tau=[\varepsilon^{1/p}]-1`$, [divisibility of Frobenius iterates](grh_frob_e_dvd_phi_pow_tau.md) of $`\tau`$ (applied to $`k`$) gives $`\varphi^i(E)\mid\varphi^j(\tau)`$ in $`A_{\inf}`$ for $`i< j`$, whereas $`\varphi^j(E)\nmid\varphi^j(\tau)`$ because by the [divisibility criterion for Frobenius iterates of the chart element](grh_frob_e_dvd_iff.md) this would mean $`\theta(\varphi^{-j}(\varphi^j(\tau)))=\theta(\tau)=0`$, contradicting $`\theta(\tau)=(\varepsilon^{1/p})^\sharp-1\ne 0`$ since $`(\varepsilon^{1/p})^\sharp`$ is a primitive $`p`$-th root of unity in $`\mathcal O_C`$ for [the chosen cyclotomic element](../definitions/grh_eps_root.md) $`\varepsilon^{1/p}`$ (so $`(\varepsilon^{1/p})^\sharp\ne 1`$). If $`\varphi^a(E)\mid\varphi^b(E)`$ in $`A_{\inf}`$, then since $`a\ne b`$: for $`b< a`$ we get $`\varphi^a(E)\mid\varphi^b(E)\mid\varphi^a(\tau)`$, and for $`a< b`$ the two prime elements $`\varphi^a(E)`$ and $`\varphi^b(E)`$ of the domain $`A_{\inf}`$ are associated, so $`\varphi^b(E)\mid\varphi^a(E)\mid\varphi^b(\tau)`$; both contradict the diagonal nondivisibility above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L159-L161)

```lean
/-- For a Kummer chart and a ≠ b, the element φ^b(E) of A_inf is prime to φ^a(E), that is, not
divisible by it. -/
lemma not_frobE_dvd_frobE_of_ne (h : a ≠ b) : ¬(k.frobE a).1 ∣ k.frobE b := fun d ↦ by
  refine h.lt_or_gt.elim (?_ ∘ (Prime.associated_of_dvd ?_ ?_ d).dvd'.trans ∘ frobE_dvd_phi_pow_tau)
    (?_ ∘ d.trans ∘ frobE_dvd_phi_pow_tau) <;> simp [Prime, isUnit_iff_dvd_one]
```
