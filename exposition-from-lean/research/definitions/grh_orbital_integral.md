---
type: definition
title: "Orbital integral of a frame class"
status: draft
depends_on: [grh_frame_class, grh_geometric_term, grh_space_quot_measure, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.orbitalIntegral"
  module: "Lib.LocalGL.TraceFormula.TraceComparison"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/TraceComparison.lean"
  lines: "66-67"
  statement_hash: "73174af4e48e"
  proof_hash: "eb7412fedd88"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times=\{-1,1\}`$ assign a sign to each index. Let $`V`$ consist of a matrix $`J\in\mathrm{Mat}_n(E)`$, an adelic frame $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and the Gram identity $`x^*Jx=J_{s,\mathbb A}`$, with $`J`$ mapped entrywise into the adeles. Here the [standard adelic sign form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, and $`^*`$ denotes conjugate transpose. Write $`x_{V,f}`$ for the finite component of $`x`$.

Let $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)`$, let $`G_f=U(1)(\mathbb A_{E,f})`$, and put $`G=G_\infty\times G_f`$. For a form matrix $`H`$ over a ring $`R`$ with involution, $`U(H)(R)`$ is the group of $`g\in\mathrm{GL}_n(R)`$ satisfying $`g^*Hg=H`$. Write $`\iota_V(\gamma)=x^{-1}\gamma x\in G`$ for the rational embedding of $`\gamma\in U(J)(E)`$, using the adelic image of $`\gamma`$. Let $`\Gamma_V=\iota_V(U(J)(E))`$ and let $`\mu_V`$ be the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G`$, given by Haar measure weighted by the chosen cutoff for the counting measure on $`\Gamma_V`$.

Take any function $`k\colon G_\infty\to\mathbb C`$, any subset $`\Omega\subseteq G_f`$, and any $`\mathrm{GL}_n(E)`$-orbit $`c`$ in

```math
\bigl(\mathrm{GL}_n(\mathbb A_{E,f})/G_f\bigr)\times\mathrm{GL}_n(E)\times\mathbb C.
```

The action sends $`(bG_f,y,z)`$ to $`(hbG_f,hyh^{-1},z)`$ for $`h\in\mathrm{GL}_n(E)`$, using the finite adelic image of $`h`$ in the first coordinate. The [frame class](grh_frame_class.md) $`[b,y]`$ is the orbit of $`(bG_f,y,0)`$. We write $`\mathrm{Orb}_V(c;k,\Omega)`$ for the complex-valued orbital integral, defined by

```math
\mathrm{Orb}_V(c;k,\Omega)
=\sum_{\substack{\gamma\in U(J)(E)\\ [x_{V,f},\gamma]=c}}^{\prime}
\int_G k\!\left((g^{-1}\iota_V(\gamma)g)_\infty\right)
\mathbf 1_\Omega\!\left((g^{-1}\iota_V(\gamma)g)_f\right)\,d\mu_V(g).
```

The integrand is the [geometric term](grh_geometric_term.md) $`(k\otimes\mathbf 1_\Omega)(g^{-1}\gamma g)`$. The indicator is $`1`$ on $`\Omega`$ and $`0`$ elsewhere. Each rational element in the indicated fiber contributes one term. An individual integral is zero if its integrand is nonintegrable with respect to $`\mu_V`$. The sum $`\sum'`$ is an unordered sum, taken to be zero for a nonsummable family and for an empty fiber.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/TraceComparison.lean#L66-L67)

```lean
/-- The orbital integral of a class c: the sum, over the γ in U(J)(E) with `frameClass` (x_f, γ) =
c, of the integral over Γ\G of the term `Space.geometricTerm` of γ. -/
def orbitalIntegral k Ω c := ∑' γ : (frameClass ⟨V.xFin, ·.1⟩) ⁻¹' {c}, ∫ x,
  V.geometricTerm k Ω γ.1 x ∂V.quotMeasure
```
