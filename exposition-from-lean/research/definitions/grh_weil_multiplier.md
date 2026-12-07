---
type: definition
title: "The adelic Weil multiplier"
status: draft
depends_on: [grh_real_multiplier, grh_fin_multiplier, grh_weil_data, grh_saturating_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weilMultiplier"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "129-129"
  statement_hash: "ca663beec118"
  proof_hash: "f817d4d849bd"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a chosen complex embedding $`\Phi_\tau:E\hookrightarrow\mathbb C`$ inducing each infinite place $`\tau`$. Fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. This requires that $`E`$ contain a primitive $`5040`$th root of unity and includes an element $`j\in E`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_\tau(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. It also includes a finite idele $`\alpha`$ satisfying the local self-duality condition

```math
v_w\bigl((j\alpha\bar\alpha)_w\bigr)=\mathrm{exp}\bigl(\mathrm{mult}_w(\mathfrak D_{E/\mathbb Q})\bigr)
```

at every finite place $`w`$. Here $`v_w`$ is the multiplicative valuation, $`\mathrm{mult}_w`$ is the multiplicity at the prime of $`w`$ in the different, and $`\mathrm{exp}`$ is the map into the multiplicative value group. The Weil datum also includes a splitting character $`\upsilon`$, a continuous unit-circle-valued character of the ideles that is trivial on $`E^\times`$. It satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ and, when the finite component of $`x`$ belongs to $`\widehat{\mathcal O}_E^\times`$, it satisfies $`\upsilon(x)=\prod_\tau x_\tau/|x_\tau|`$. Its value at the local idele of the chosen uniformizer at $`w`$ is $`-1`$ whenever $`\bar w=w`$.

Let $`I`$ be a finite index set and let $`s:I\to\mathbb Z^\times=\{1,-1\}`$. Put $`J=\mathrm{diag}(s)`$ and $`I_-=\{i\in I:s(i)=-1\}`$. The domain of the multiplier is $`G_\infty(E,s)\times G_f(E,I)`$. An element $`g=((g_\tau)_\tau,g_f)`$ has one $`g_\tau\in\mathrm{GL}_I(\mathbb C)`$ with $`g_\tau^*Jg_\tau=J`$ at each infinite place $`\tau`$. The underlying matrix $`A`$ of $`g_f`$ belongs to $`\mathrm{GL}_I(\mathbb A_{E,f})`$ and satisfies $`A^*A=1`$. At infinity $`*`$ is conjugate transpose, and at finite adeles it is transpose followed by the involution induced by CM conjugation on $`E`$. Write $`d_\tau=(g_\tau)_{I_-,I_-}`$ for the principal block on the negative coordinates, with determinant $`1`$ when $`I_-`$ is empty.

For the finite factor, use the [chosen saturating matrix](grh_saturating_elem.md) $`u_A\in\mathrm{GL}_I(\mathbb A_{E,f})`$ of $`A`$, taking the underlying matrix of this choice. With $`S=M_I(\widehat{\mathcal O}_E)`$, the choice satisfies $`u_A\in S`$, $`Au_A\in S`$, and $`u_A^{-1}=L+MA`$ for some $`L,M\in S`$. Let $`a=(1,\det u_A)`$ be the idele obtained from the finite idele $`\det u_A`$ by giving it component $`1`$ at every infinite place. The idelic norm used in the formula is

```math
|x|_{\mathbb A_E}=\left(\prod_{\tau\mid\infty}|x_\tau|^2\right)\left(\prod_{w\text{ finite}}\|x_w\|_w\right),
```

where the finite product uses the local norms and omits factors equal to $`1`$, leaving only finitely many factors. We write $`\Delta_{\mathbb A}`$ for the adelic Weil multiplier, the complex-valued function defined by

```math
\Delta_{\mathbb A}(g)=\left(\prod_{\tau\mid\infty}\overline{\det d_\tau}\right)\upsilon(a)\left(\sqrt{|a|_{\mathbb A_E}}\right)^{-1}.
```

The square root is taken in $`\mathbb R`$ and then viewed in $`\mathbb C`$ before inversion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L129-L129)

```lean
/-- The multiplier Δ(g) = Δ_f(g_f) ∏_τ conj(det d_τ) for g in G, d_τ the block of g_τ on the
negative coordinates. -/
def weilMultiplier := (∏ w, realMultiplier (g.1 w)) * finMultiplier g.2
```
