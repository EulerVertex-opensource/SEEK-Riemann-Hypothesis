---
type: lemma
title: "The zero-vector contribution to the theta constant term"
status: draft
source:
  kind: note
depends_on: [grh_gap_source_term_radical_elt, grh_exists_has_fund_domain_to_adele]
uses_definitions: [grh_const_term_at, grh_weil_data, grh_splitting, grh_theta_term, grh_line_radical, grh_subgroup_qms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "constTermAt_zero"
  module: "Lib.SiegelWeil.Tower.ConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/ConstantTerm.lean"
  lines: "47-47"
  statement_hash: "fcdb70375862"
  proof_hash: "c321f2e9afcf"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',r`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$, $`s':n'\to\{\pm1\}`$, and $`t:r\to\{\pm1\}`$. Let $`W,W',V`$ be pointed Hermitian spaces over $`E`$ with these respective index sets and signs. Here a pointed space has a rational Gram matrix $`J`$ and an invertible adelic frame $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places, with the corresponding sign function used for each space. Fix a one-dimensional [splitting](../definitions/grh_splitting.md) $`A\in\mathrm{Spl}_{\{\ast\}}(W',W)`$ of $`W'`$ over $`W`$, indexed by the one-element set $`\{\ast\}`$. Then for every $`f\in\mathcal S(\mathrm{Hom}(W',V))`$,

```math
\mathrm{CT}_A(0,f)=\theta_{\mathrm{Hom}(W,V)}\bigl(f[0]_{A,V}\bigr).
```

The zero on the left is the rational zero column in $`\mathrm{Mat}_{r\times\{\ast\}}(E)`$. The zero on the right is the adelic zero column in $`\mathrm{Mat}_{r\times\{\ast\}}(\mathbb A_E)`$. Here $`\mathrm{CT}_A`$ is the [contribution of a rational vector to the constant term along an isotropic line](../definitions/grh_const_term_at.md), $`\mathcal S`$ denotes the Banach Weil model, $`\theta`$ is its theta functional, and $`f\mapsto f[0]_{A,V}`$ is the mixed-model map along the source splitting from $`\mathcal S(\mathrm{Hom}(W',V))`$ to $`\mathcal S(\mathrm{Hom}(W,V))`$ at the indicated adelic column.

## Proof

The zero column satisfies $`0^*J_V0=0`$, so $`\mathrm{CT}_A`$ takes its averaging branch. Write $`B=\mathrm{Mat}_{n\times\{\ast\}}(\mathbb A_E)`$, let $`\iota\colon E\to\mathbb A_E`$ be the diagonal embedding (applied entrywise to matrices), and let $`\Lambda=\iota(\mathrm{Mat}_{n\times\{\ast\}}(E))\subset B`$ be the additive subgroup of rational columns. The average is taken against the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) $`\nu_\Lambda=\beta_\Lambda\mu_B`$ associated with $`\Lambda`$ and the default adelic matrix volume $`\mu_B`$, which is the entrywise product over $`n\times\{\ast\}`$ of the default adelic volume on $`\mathbb A_E`$.

To verify that $`\nu_\Lambda`$ is a probability measure, note that the CM number field $`E`$ is totally complex with the chosen complex embeddings inducing its infinite places, and the default adelic volume on $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ (where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ is the subring of integral finite adeles) is the product of Lebesgue measure on $`\mathbb C^{V_E^\infty}`$ and the finite adelic Haar measure normalized by $`\mathrm{vol}_f(\widehat{\mathcal O}_E)=2^{r_2(E)}/\sqrt{|\mathrm{disc}(E)|}`$, with $`r_2(E)=|V_E^\infty|`$ the number of complex places. By [a volume-one fundamental domain for a totally complex number field in its adeles](grh_exists_has_fund_domain_to_adele.md), there is a measurable set $`D\subseteq\mathbb A_E`$ of volume $`1`$ such that every $`a\in\mathbb A_E`$ admits a unique $`q\in E`$ with $`\iota(q)+a\in D`$. Set $`D_B=\prod_{(i,\ast)\in n\times\{\ast\}} D\subseteq B`$. Because $`n`$ is finite, $`D_B`$ is measurable in $`B`$ with product volume $`\mu_B(D_B)=1`$. Applying the unique-translate property entrywise, and noting that $`\iota`$ is injective because each complex embedding of $`E`$ is injective, every $`y\in B`$ admits a unique $`\lambda\in\Lambda`$ with $`\lambda+y\in D_B`$; equivalently, $`\sum_{\lambda\in\Lambda}\mathbf 1_{D_B}(\lambda+y)=1`$. In particular, $`\mathbf 1_{D_B}`$ is a measurable cutoff for the translation action of $`\Lambda`$ (with counting measure) on $`B`$. Because a cutoff exists, the chosen weight $`\beta_\Lambda\colon B\to[0,\infty]`$ defining $`\nu_\Lambda`$ is measurable and satisfies $`\sum_{\lambda\in\Lambda}\beta_\Lambda(\lambda+y)=1`$ for every $`y\in B`$. Moreover, $`\Lambda`$ is countable (since $`E`$ is a number field and $`n`$ is finite), and $`\mu_B`$ is translation-invariant (as a finite product of translation-invariant Haar measures on $`\mathbb A_E`$), with each translation $`y\mapsto\lambda+y`$ measurable. Applying Tonelli's theorem for countable sums of nonnegative measurable functions twice and substituting $`u=\lambda+y`$ in each term yields

```math
\nu_\Lambda(B)
=\int_B\left(\sum_{\lambda\in\Lambda}\mathbf 1_{D_B}(\lambda+y)\right)\beta_\Lambda(y)\,d\mu_B(y)
=\sum_{\lambda\in\Lambda}\int_B \mathbf 1_{D_B}(u)\,\beta_\Lambda(u-\lambda)\,d\mu_B(u)
=\int_{D_B}\left(\sum_{\lambda\in\Lambda}\beta_\Lambda(u-\lambda)\right)d\mu_B(u)
=\mu_B(D_B)=1,
```

where the last inner sum equals $`1`$ because $`\lambda\mapsto -\lambda`$ is a bijection of $`\Lambda`$ onto itself and $`\beta_\Lambda`$ is a cutoff. Hence $`\nu_\Lambda`$ is a probability measure on $`B`$: its total mass is finite and positive, with $`\nu_\Lambda(B)_{\mathbb R}=1`$.

For each $`y\in B`$, the integrand is the [theta kernel term](../definitions/grh_theta_term.md) $`\theta^A_{1,1}(0;\mathsf n_A(y,0),1)`$ for the target $`V`$, trivial characters and the vector $`f`$. Set $`c=x_W^{-1}y`$, where $`x_W`$ is the adelic frame of $`W`$. The definition of the [radical element](../definitions/grh_line_radical.md) $`\mathsf n_A(y,0)`$ identifies it with the unipotent radical element of the stabilizer of the isotropic frame at the standard coordinates $`(c,0)`$, since the second input is zero. In the theta term, the rational zero column maps entrywise to the adelic zero column, and multiplication by $`x_V^{-1}`$ leaves it zero. Thus the integrand is

```math
\theta_{\mathrm{Hom}(W,V)}\!\left(\bigl(\omega_{1,1}(\mathsf n_A(y,0),1)f\bigr)[0]_{A,V}\right),
```

where $`\omega_{1,1}`$ is the pair Weil representation with both characters trivial. Apply [the formula for the source term of a radical translate](grh_gap_source_term_radical_elt.md) with splitting $`A`$, target $`V`$, radical parameters $`(c,0)`$, and mixed-model column zero. The trace in the additive character vanishes because the column is zero. The Heisenberg translation parameter also vanishes because its matrix expression has that column as a factor. The additive character sends zero to one, and a Heisenberg representation acts as the identity at zero. The integrand therefore equals $`\theta_{\mathrm{Hom}(W,V)}(f[0]_{A,V})`$ for every $`y`$. This constant is integrable for the probability measure, and its average equals its value, which gives the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/ConstantTerm.lean#L47-L47)

```lean
lemma constTermAt_zero f : constTermAt A 0 f = θ _ (A.sourceTerm V 0 f) := by simp [constTermAt]
```
