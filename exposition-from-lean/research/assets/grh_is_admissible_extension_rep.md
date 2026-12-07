---
type: lemma
title: "Admissibility of extensions defined by crystalline cocycles"
status: draft
source:
  kind: note
depends_on: [grh_period_ring_actions, grh_is_unit_smul_of_dvd_mu, lib_ker_theta_generated_by_xi, lib_bdr_plus_complete_dvr]
uses_definitions: [lib_amax_bmax, grh_is_admissible_2, grh_crys_cocycles, grh_eps_root, grh_bd_r_plus_2, lib_bdr_plus, grh_theta_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isAdmissible_extensionRep"
  module: "Lib.PadicHodge.BlochKato.CocycleContinuity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/BlochKato/CocycleContinuity.lean"
  lines: "52-58"
  statement_hash: "4a03c4ebda71"
  proof_hash: "d91d80d66076"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`R`$ be a commutative $`\mathbb Z_p`$-algebra. Let $`T`$ be an $`R`$-module with a $`\mathbb Z_p`$-module structure compatible with the $`R`$-action, let $`C`$ be an $`R`$-module, and let $`\rho\colon\Gamma\to\mathrm{End}_R(T)`$ be a representation.

Write $`B=B_{\mathrm{cris}}`$ for the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), Colmez’s $`B_{\max}`$, and take all tensor products over $`\mathbb Z_p`$. For any such representation $`\sigma`$ on a module $`U`$, write $`g\cdot_\sigma v`$ for the diagonal action on $`B\otimes U`$, given on pure tensors by $`g\cdot_\sigma(b\otimes u)=j(g)(b)\otimes\sigma(g)u`$. Let $`Z^1_f(T)`$ be the $`R`$-submodule of [crystalline cocycles](../definitions/grh_crys_cocycles.md), the functions $`c\colon\Gamma\to T`$ for which there is a $`y\in B\otimes T`$ satisfying $`1\otimes c(g)=g\cdot_\rho y-y`$ for every $`g\in\Gamma`$.

Let $`a\colon C\to Z^1_f(T)`$ be $`R`$-linear. Assume $`T`$ is free over $`\mathbb Z_p`$ and that $`C`$ is equipped with a $`\mathbb Z_p`$-module structure compatible with its $`R`$-action. The extension representation $`\rho_a`$ on $`T\times C`$ is given by

```math
\rho_a(g)(t,x)=\bigl(\rho(g)t+a(x)(g),\,x\bigr).
```

For any filter $`F`$ on $`\Gamma`$, if the elements $`v\in B\otimes T`$ satisfying $`g\cdot_\rho v=v`$ for $`F`$-almost every $`g`$ span $`B\otimes T`$ over $`B`$, then the elements $`w\in B\otimes(T\times C)`$ satisfying $`g\cdot_{\rho_a}w=w`$ for $`F`$-almost every $`g`$ span $`B\otimes(T\times C)`$ over $`B`$, with the same filter $`F`$.

## Proof

First we verify that $`\rho_a`$ is an $`R`$-linear representation of $`\Gamma`$ on $`T\times C`$. By [parts 3 and 5 of Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md) and [the unit property for translates of divisors](grh_is_unit_smul_of_dvd_mu.md) of $`\mu`$ (applied to $`\mu\mid\mu`$), the action of $`\mathbb N\times G_p`$ on $`B^+`$ by unital ring endomorphisms sends the image of $`\mu`$ to an element whose image in $`B=B^+[1/\mu]`$ is a unit, so it localizes to an action on $`B`$; restricting via $`g\mapsto(0,g)`$ ([part 7](grh_period_ring_actions.md)) gives the $`G_p`$-action on $`B`$ by unital ring endomorphisms. These endomorphisms fix the image of $`\mathbb Z_p`$ because the action on $`A_{\inf}`$ fixes $`W(\mathbb F_p)=\mathbb Z_p`$ by Witt functoriality and the equivariant structure map $`A_{\inf}\to B^+`$ remains equivariant after localization. Hence on pure tensors $`b\otimes t\in B\otimes T`$,

```math
g\cdot_\rho\bigl(h\cdot_\rho(b\otimes t)\bigr)=j(g)\bigl(j(h)(b)\bigr)\otimes\rho(g)\bigl(\rho(h)t\bigr)=j(gh)(b)\otimes\rho(gh)t=(gh)\cdot_\rho(b\otimes t)
```

for all $`g,h\in\Gamma`$, so $`g\cdot_\rho(h\cdot_\rho v)=(gh)\cdot_\rho v`$ for all $`v\in B\otimes T`$ by $`\mathbb Z_p`$-linearity; likewise $`g\cdot_\rho(1\otimes t)=1\otimes\rho(g)t`$ since $`j(g)(1)=1`$. Now let $`c\in Z^1_f(T)`$ and pick $`y\in B\otimes T`$ with $`1\otimes c(k)=k\cdot_\rho y-y`$ for all $`k\in\Gamma`$. Then for all $`g,h\in\Gamma`$,

```math
1\otimes c(gh)=(gh)\cdot_\rho y-y=(g\cdot_\rho y-y)+g\cdot_\rho(h\cdot_\rho y-y)=1\otimes c(g)+g\cdot_\rho\bigl(1\otimes c(h)\bigr)=1\otimes\bigl(c(g)+\rho(g)c(h)\bigr).
```

By [part 6 of Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), $`B^+`$ is a $`\mathbb Q_p`$-algebra extending $`\mathbb Z_p\to B^+`$, so its localization $`B=B^+[1/\mu]`$ is a $`\mathbb Q_p`$-algebra compatibly with $`\mathbb Z_p\hookrightarrow\mathbb Q_p`$. For the [chosen cyclotomic element](../definitions/grh_eps_root.md) $`\varepsilon^{1/p}`$, put $`q=[\varepsilon^{1/p}]-1`$. The geometric sum $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$ satisfies $`\xi q=[\varepsilon]-1=\mu`$. Let $`B_{\mathrm{dR}}^+`$ be the $`(\xi)`$-adic [completion](../definitions/grh_bd_r_plus_2.md) of $`B^+`$, with $`\xi`$ taken via $`A_{\inf}\to B^+`$. The canonical map $`A_{\inf}[1/p]\to B^+=A_{\max}[1/p]`$ is defined since $`p`$ is invertible in $`B^+`$, and $`\theta`$ on $`B^+`$ extends Fontaine's map. Since $`\xi`$ [generates Fontaine's kernel](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) on $`A_{\inf}`$, it also generates that kernel after inverting $`p`$. The [comparison of the positive de Rham completions](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) therefore identifies the two $`(\xi)`$-adic completions via this canonical map, so their structure maps from $`A_{\inf}`$ agree. Their maps to $`\mathbb C_p`$ also agree under the comparison, since they are induced by projection modulo $`\xi`$ and the respective extensions of $`\theta`$, on the $`B^+`$ side via the [quotient isomorphism induced](../definitions/grh_theta_equiv.md) by $`\theta`$. It follows from the [discrete valuation ring theorem](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md) that the image of $`\xi`$ under $`A_{\inf}\to B^+\to B_{\mathrm{dR}}^+`$ is a uniformizer. The image of $`q`$ is a unit there because its residue under the same map is $`\theta(q)=(\varepsilon^{1/p})^\sharp-1=\zeta_p-1\ne0`$. Thus $`\mu`$ has nonzero image in $`B_{\mathrm{dR}}^+`$ and becomes invertible in its fraction field $`B_{\mathrm{dR}}`$. By localization the composite $`B^+\to B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ extends to a unital map $`B\to B_{\mathrm{dR}}`$, so $`1\ne0`$ in $`B`$. The unital map from the field $`\mathbb Q_p`$ to $`B`$ is therefore injective, as is its restriction to $`\mathbb Z_p`$. Since $`T`$ is free over $`\mathbb Z_p`$, choosing a $`\mathbb Z_p`$-basis of $`T`$ identifies $`T\cong\bigoplus_i\mathbb Z_p`$ and $`B\otimes T\cong\bigoplus_i B`$, under which $`t\mapsto 1\otimes t`$ acts coordinatewise as $`\mathbb Z_p\to B`$; hence $`t\mapsto 1\otimes t`$ is injective. The preceding tensor identity therefore yields the cocycle law $`c(gh)=c(g)+\rho(g)c(h)`$ for all $`g,h\in\Gamma`$. Taking $`g=h=1`$ and using $`\rho(1)=\mathrm{id}_T`$ gives $`c(1)=c(1)+c(1)`$, hence $`c(1)=0`$.

Now fix $`g,h\in\Gamma`$ and $`(t,x)\in T\times C`$. Since $`\rho(g)`$, $`a`$, the inclusion $`Z^1_f(T)\hookrightarrow(\Gamma\to T)`$, and evaluation at $`g`$ are $`R`$-linear (operations on $`\Gamma\to T`$ being pointwise), both coordinates of $`\rho_a(g)(t,x)=(\rho(g)t+a(x)(g),\,x)`$ are $`R`$-linear in $`(t,x)`$, so $`\rho_a(g)\in\mathrm{End}_R(T\times C)`$. Applying the cocycle identities to $`c=a(x)\in Z^1_f(T)`$ gives $`\rho_a(1)(t,x)=(\rho(1)t+a(x)(1),\,x)=(t,x)`$ and

```math
\rho_a(g)\bigl(\rho_a(h)(t,x)\bigr)=\bigl(\rho(g)\rho(h)t+\rho(g)(a(x)(h))+a(x)(g),\,x\bigr)=\bigl(\rho(gh)t+a(x)(gh),\,x\bigr)=\rho_a(gh)(t,x).
```

Thus $`\rho_a`$ is an $`R`$-linear representation of $`\Gamma`$ on $`T\times C`$. The product $`\mathbb Z_p`$-module structure on $`T\times C`$ is compatible with its product $`R`$-module structure because those on $`T`$ and $`C`$ are, so the diagonal action $`g\cdot_{\rho_a}`$ on $`B\otimes(T\times C)`$ is well-defined.

Let $`S`$ be the $`B`$-span of the elements of $`B\otimes(T\times C)`$ fixed by $`F`$-almost every $`g`$, and let $`I\colon B\otimes T\to B\otimes(T\times C)`$ be the $`B`$-linear base change of the $`\mathbb Z_p`$-linear inclusion $`\iota\colon t\mapsto(t,0)`$. Because $`a(0)=0`$, we have $`\rho_a(g)(t,0)=(\rho(g)t,0)`$, so $`\iota`$ is $`\Gamma`$-equivariant and hence $`g\cdot_{\rho_a}I(v)=I(g\cdot_\rho v)`$ for all $`g\in\Gamma`$ and $`v\in B\otimes T`$ (checking on pure tensors and extending by $`\mathbb Z_p`$-linearity). In particular, $`I`$ carries $`F`$-almost-fixed vectors to $`F`$-almost-fixed vectors, so $`B`$-linearity of $`I`$ and the hypothesis give $`I(B\otimes T)\subseteq S`$. For $`x\in C`$, choose $`y\in B\otimes T`$ with $`1\otimes a(x)(g)=g\cdot_\rho y-y`$ for all $`g\in\Gamma`$. For every $`g\in\Gamma`$,

```math
g\cdot_{\rho_a}\bigl(1\otimes(0,x)\bigr)=1\otimes\bigl(a(x)(g),x\bigr)=1\otimes(0,x)+I\bigl(1\otimes a(x)(g)\bigr),
```

while $`g\cdot_{\rho_a}I(y)=I(g\cdot_\rho y)=I(y)+I(1\otimes a(x)(g))`$. Subtracting shows that $`1\otimes(0,x)-I(y)`$ is fixed by every $`g\in\Gamma`$, hence by $`F`$-almost every $`g`$, so $`1\otimes(0,x)-I(y)\in S`$; since $`I(y)\in I(B\otimes T)\subseteq S`$, it follows that $`1\otimes(0,x)\in S`$. Consequently $`1\otimes(t,x)=I(1\otimes t)+1\otimes(0,x)\in S`$ for all $`(t,x)\in T\times C`$. Since $`S`$ is a $`B`$-submodule and the elements $`1\otimes(t,x)`$ span $`B\otimes(T\times C)`$ over $`B`$, we conclude that $`S=B\otimes(T\times C)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/BlochKato/CocycleContinuity.lean#L52-L58)

```lean
/-- If `IsAdmissible` holds for ρ and F, it holds, with the same F, for the extension of the
trivial module C by T defined by an R-linear family a of crystalline cocycles. -/
lemma isAdmissible_extensionRep [Module ℤ_[p] C] [IsScalarTower ℤ_[p] R C]
    {F} (h : IsAdmissible ρ F) : IsAdmissible (extensionRep a) F :=
  isAdmissible_of_one_tmul_mem_span fun (l, x) ↦ (a x).2.rec fun y e ↦
  (sub_mem_iff_left _ (h.baseChange_mem_span_fixedPeriods (f := inl ..) (by simp) (1 ⊗ₜ l + y))).1
  (subset_span (.of_forall fun g ↦ by rw [map_sub, tensorAction_periodTensorMap (R := R), map_add,
  ← add_eq_of_eq_sub (e g)] <;>
  simp [tensorAction, periodTensorMap, ← sub_sub, ← TensorProduct.tmul_sub]))
```
