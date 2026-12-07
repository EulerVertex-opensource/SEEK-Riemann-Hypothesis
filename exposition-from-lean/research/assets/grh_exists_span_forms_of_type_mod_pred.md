---
type: lemma
title: "The jump multiplicity bounds the number of generators modulo the preceding type"
status: draft
source:
  kind: note
depends_on: [grh_comp_letter_proj_mem_forms, grh_smul_t_unit_zpow, grh_mem_letter_part_iff_mul_zeta, grh_letter_proj_mem_letter_part, lib_ax_sen_tate, grh_algebra_map_mem_hodge_fil_one_iff, grh_in_class_is_pot_crys, grh_exists_is_hodge_tate_frame, grh_linear_independent_emb_coords, grh_mem_span_same_weight]
uses_definitions: [grh_jump_multiplicity, grh_forms_of_type, grh_theta_bd_r, grh_mul_zeta, grh_letter_teich, grh_in_class, grh_letter_proj, grh_hodge_tate_maps, grh_kummer_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.exists_span_formsOfType_mod_pred"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "157-181"
  statement_hash: "5b79a72a5f84"
  proof_hash: "b25fd0b8665d"
---

## Statement

Let $`p`$ be a prime, let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a group equipped with a homomorphism $`j:\Gamma\to G_p`$ of open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, with distinguished subgroup $`\Gamma'`$, positive integer parameter $`f`$, and letters $`i\in\mathbb F_{p^f}^{\times}`$ in the tilt. Write $`[i]\in A_{\inf}`$ [↗](../definitions/grh_letter_teich.md) for the Teichmüller lift of $`i`$. Let $`(O,\zeta)`$ be a coefficient object for $`k`$. Thus $`O`$ is a characteristic-zero discrete valuation ring with a specified $`\mathbb Z_p`$-algebra structure, finite and free over $`\mathbb Z_p`$, with finite quotients by nonzero ideals, and $`\zeta\in O`$ satisfies $`\zeta^{p^f-1}=1`$.

Let $`L`$ be a jump lattice for these coefficient data. Its underlying lattice is a finite free $`O`$-module $`T`$ with the compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear representation $`\rho`$ of $`\Gamma`$. It has finite sets of integers $`J(\gamma)`$ for each $`\mathbb Z_p`$-algebra map $`\gamma:O\to\mathbb C_p`$ and $`U(i)`$ for each letter $`i`$. The lattice [lies in the class](../definitions/grh_in_class.md) $`(F_{\Gamma'},\bot,J)`$, where $`F_{\Gamma'}`$ is the image of the top filter under the inclusion $`\Gamma'\hookrightarrow\Gamma`$ and $`\bot`$ is the identically false polynomial predicate. It also satisfies $`J(\gamma)\subseteq U(i)`$ whenever $`\gamma(\zeta)=\theta([i])`$, with Fontaine's $`\theta`$ viewed as taking values in $`\mathbb C_p`$.

Write $`\mathrm{pr}_i`$ for the [letter projection](../definitions/grh_letter_proj.md) on $`W(C^\flat)\otimes_{\mathbb Z_p}T`$. For $`v\in\mathbb Z`$, let $`\mathcal F_L(i,v)`$ [↗](../definitions/grh_forms_of_type.md) consist of the $`A_{\inf}`$-linear maps $`\mu:W(C^\flat)\otimes_{\mathbb Z_p}T\to B_{\mathrm{dR}}`$ satisfying, for every $`x\in T`$ and $`g\in\Gamma'`$,

```math
\mu(1\otimes\rho(g)x)=j(g)\mu(1\otimes x),
\qquad
\mu(\mathrm{pr}_i(1\otimes x))\in t^{-v}B_{\mathrm{dR}}^+,
```

where $`t`$ is Fontaine's period. For each $`\gamma:O\to\mathbb C_p`$ as above, let $`\dim\mathrm{HT}_u(\rho,\gamma)`$ be the $`\overline{\mathbb Q}_p`$-dimension, taken to be zero in infinite dimension, of the space $`\mathrm{HT}_u(\rho,\gamma)`$ [↗](../definitions/grh_hodge_tate_maps.md) of $`\gamma`$-semilinear maps $`h:T\to\mathbb C_p`$ such that for each $`x\in T`$ one has $`h(\rho(g)x)=\chi(g)^{-u}j(g)h(x)`$ for $`g`$ near the identity in the pullback along $`j`$ of the identity-neighborhood filter of $`G_p`$. Here $`\chi`$ is the cyclotomic character pulled back along $`j`$. Set

```math
m_L(i,u)=\sum_{\substack{\gamma:O\to\mathbb C_p\;{\mathbb Z_p}\text{-algebra}\\\gamma(\zeta)=\theta([i])}}\dim\mathrm{HT}_u(\rho,\gamma).
```

For every letter $`i`$ and every integer $`u`$, there exist a natural number $`r\le m_L(i,u)`$ and a family $`(\nu_m)_{0\le m< r}`$ in $`\mathcal F_L(i,u)`$ such that for every $`\mu\in\mathcal F_L(i,u)`$ there exists a family $`(c_m)_{0\le m< r}`$ in $`\overline{\mathbb Q}_p`$ with

```math
\mu-\sum_{m=0}^{r-1}c_m\nu_m\in\mathcal F_L(i,u-1).
```

Here the sum is zero when $`r=0`$, and scalar multiplication uses the given embedding of $`\overline{\mathbb Q}_p`$ into $`B_{\mathrm{dR}}`$.

## Proof

Fix $`i`$ and $`u`$, and write $`\theta_{\mathrm{dR}}:B_{\mathrm{dR}}^+\to\mathbb C_p`$ [↗](../definitions/grh_theta_bd_r.md) for Fontaine's map on $`B_{\mathrm{dR}}^+`$. For each $`\mu\in\mathcal F_L(i,u)`$ and $`x\in T`$, define $`a_\mu(x)\in B_{\mathrm{dR}}^+`$ by

```math
\mu(\mathrm{pr}_i(1\otimes x))=t^{-u}a_\mu(x).
```

Existence follows from the filtration condition, and uniqueness follows because $`B_{\mathrm{dR}}^+`$ embeds in $`B_{\mathrm{dR}}`$ and $`t`$ is invertible in $`B_{\mathrm{dR}}`$. The left side is $`\mathbb Z_p`$-linear in $`x`$ since the tensor map, projection, and functional are all $`\mathbb Z_p`$-linear. Cancelling $`t^{-u}`$ in its additivity and scalar identities shows that $`a_\mu`$ is also $`\mathbb Z_p`$-linear. Hence $`f_\mu=\theta_{\mathrm{dR}}\circ a_\mu`$ is a $`\mathbb Z_p`$-linear map $`T\to\mathbb C_p`$.

Since [precomposition](grh_comp_letter_proj_mem_forms.md) with $`\mathrm{pr}_i`$ preserves forms, for $`g\in\Gamma'`$ the value $`\mu(\mathrm{pr}_i(1\otimes\rho(g)x))`$ equals $`j(g)\mu(\mathrm{pr}_i(1\otimes x))`$. The [Galois action on powers](grh_smul_t_unit_zpow.md) of $`t`$ gives $`j(g)(t^{-u})=\chi(g)^{-u}t^{-u}`$. Cancelling $`t^{-u}`$ and using the Galois equivariance of $`\theta_{\mathrm{dR}}`$ therefore gives

```math
f_\mu(\rho(g)x)=\chi(g)^{-u}j(g)f_\mu(x)
\qquad(x\in T,\ g\in\Gamma').
```

Since the chart requires $`j^{-1}(V)\subseteq\Gamma'`$ for some neighborhood $`V`$ of $`1`$ in $`G_p`$, this identity holds near the identity along $`j`$ for each $`x`$. Thus $`f_\mu`$ belongs to the weight-$`u`$ Hodge–Tate map space for $`\rho`$ with scalars restricted to $`\mathbb Z_p`$ and with the structural map $`\mathbb Z_p\to\mathbb C_p`$.

Let $`Z=1\otimes(\zeta\cdot-)`$ on $`W(C^\flat)\otimes_{\mathbb Z_p}T`$. Since the letter projection commutes with the scalar extension of the equivariant endomorphism $`\zeta`$ of $`L`$ [↗](../definitions/grh_mul_zeta.md), $`\mathrm{pr}_i(1\otimes\zeta x)=Z\mathrm{pr}_i(1\otimes x)`$. Since $`\mathrm{pr}_i`$ [takes values in the letter part](grh_letter_proj_mem_letter_part.md) and [the letter part](grh_mem_letter_part_iff_mul_zeta.md) is the $`[i]`$-eigenspace of $`\zeta`$, the latter equals $`[i]\mathrm{pr}_i(1\otimes x)`$. Applying the $`A_{\inf}`$-linear map $`\mu`$, cancelling $`t^{-u}`$, and using that $`\theta_{\mathrm{dR}}`$ restricts to $`\theta`$ on $`A_{\inf}`$ gives

```math
f_\mu(\zeta x)=\theta([i])f_\mu(x).
```

Let $`W=\mathrm{Hom}_{\mathbb Z_p}(T,\mathbb C_p)`$ and let $`V\subseteq W`$ be the $`\mathbb C_p`$-span of the set of all $`f_\mu`$. Write $`d_O=\mathrm{rank}_{\mathbb Z_p}O`$ and $`d_T=\mathrm{rank}_OT`$. Choose a finite $`\mathbb Z_p`$-basis $`(r_s)_{s\in S}`$ of $`O`$ (so $`|S|=d_O`$), and let $`(\beta_m)_{0\le m< d_T}`$ be the fixed $`O`$-basis of $`T`$, with coordinate functionals $`\alpha_m:T\to O`$. Then $`(e_a)_{a\in A}=(r_s\beta_m)_{(s,m)\in S\times\{0,\ldots,d_T-1\}}`$ is a finite $`\mathbb Z_p`$-basis of $`T`$ of cardinality $`|A|=d_Od_T`$, and evaluation on $`(e_a)_{a\in A}`$ gives a $`\mathbb C_p`$-linear isomorphism $`\mathrm{Ev}:W\xrightarrow{\sim}\mathbb C_p^A`$, so $`\dim_{\mathbb C_p}W=d_Od_T`$.

Let $`H=\mathrm{Hom}_{\mathbb Z_p\text{-alg}}(O,\mathbb C_p)`$ and $`E=\mathrm{Frac}(O)`$. Since $`O`$ is a domain, $`1\ne 0`$ in $`O`$; writing $`1`$ in the $`\mathbb Z_p`$-basis $`(r_s)_{s\in S}`$ shows that $`\mathbb Z_p\to O`$ is injective, so it extends to $`\mathbb Q_p\hookrightarrow E`$. The $`\mathbb Q_p`$-span $`E_0=\sum_{s\in S}\mathbb Q_p r_s\subseteq E`$ contains $`O`$ and is closed under multiplication by $`O`$. For any nonzero $`y\in O`$, multiplication by $`y`$ is an injective $`\mathbb Q_p`$-linear endomorphism of the finite-dimensional space $`E_0`$, hence surjective, so $`y^{-1}\in E_0`$. Thus $`E_0`$ is a subfield of $`E`$ containing $`O`$, whence $`E_0=E`$ and $`[E:\mathbb Q_p]\le d_O`$. Clearing finitely many denominators in $`y^{-1}\in E_0`$ gives $`b\in\mathbb Z_p\setminus\{0\}`$ and $`z\in O`$ with $`yz=b\cdot 1_O`$. Applying any $`\gamma\in H`$ yields $`\gamma(y)\gamma(z)=b\cdot 1_{\mathbb C_p}\ne 0`$ (as $`\mathbb Z_p\hookrightarrow\mathbb C_p`$ is injective), so $`\gamma`$ is injective and extends uniquely to a $`\mathbb Q_p`$-embedding $`\tilde\gamma:E\hookrightarrow\mathbb C_p`$. Distinct elements of $`H`$ have distinct extensions $`\tilde\gamma`$, and distinct field homomorphisms $`E\to\mathbb C_p`$ are $`\mathbb C_p`$-linearly independent in $`\mathrm{Hom}_{\mathbb Q_p}(E,\mathbb C_p)`$ (a minimal-length nontrivial relation $`\sum_{n=1}^N\lambda_n\tilde\gamma_n=0`$ has $`N\ge 2`$; choosing $`y\in E`$ with $`\tilde\gamma_1(y)\ne\tilde\gamma_2(y)`$ and subtracting $`\tilde\gamma_1(y)`$ times the relation from its precomposition with multiplication by $`y`$ gives a shorter nontrivial relation). Hence $`H`$ is finite and $`|H|\le\dim_{\mathbb C_p}\mathrm{Hom}_{\mathbb Q_p}(E,\mathbb C_p)=[E:\mathbb Q_p]\le d_O`$.

Because $`O`$ is finite over $`\mathbb Z_p`$, every element of $`O`$ is integral and hence algebraic over $`\mathbb Z_p`$. By [potential crystallinity of a lattice in the prescribed class](grh_in_class_is_pot_crys.md), the class condition on $`L`$ implies that $`\rho`$ is potentially crystalline. For each $`\gamma\in H`$, apply [Hodge–Tate frames for potentially crystalline representations](grh_exists_is_hodge_tate_frame.md) to $`O`$, the $`O`$-basis $`(\beta_m)_{0\le m< d_T}`$ of $`T`$, $`\rho`$, and $`\gamma`$. This yields weights $`w_\gamma:\{0,\ldots,d_T-1\}\to\mathbb Z`$ and a $`\mathbb C_p`$-basis $`(h_{\gamma,m})_{0\le m< d_T}`$ of the space of $`\gamma`$-semilinear maps $`T\to\mathbb C_p`$ such that $`h_{\gamma,m}\in\mathrm{HT}_{w_\gamma(m)}(\rho,\gamma)`$ for every $`m`$ and $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)=\#\{0\le m< d_T:w_\gamma(m)=u\}`$. Set $`I=H\times\{0,\ldots,d_T-1\}`$. Since each $`\gamma\in H`$ is a $`\mathbb Z_p`$-algebra map, each $`h_{\gamma,m}`$ is $`\mathbb Z_p`$-linear (hence lies in $`W`$) and belongs to the weight-$`w_\gamma(m)`$ Hodge–Tate map space for $`\rho`$ over $`\mathbb Z_p`$.

Apply [linear independence of the embedded coordinates of a jointly injective family](grh_linear_independent_emb_coords.md) to the domain $`O`$ (algebraic over $`\mathbb Z_p`$ with $`\mathbb Z_p\hookrightarrow O`$), $`T`$ with its $`\mathbb Z_p`$-basis $`(e_a)_{a\in A}`$, and the single identity map $`\mathrm{id}_T:T\to T`$. The $`|A|`$ vectors $`v_a\in\mathbb C_p^I`$ ($`a\in A`$) defined by $`v_a(\gamma,m)=\gamma(\alpha_m(e_a))`$ are $`\mathbb C_p`$-linearly independent. Since $`A`$ and $`I`$ are finite, row rank equals column rank, so the columns of the $`A\times I`$ matrix $`(v_a(\gamma,m))`$ span $`\mathbb C_p^A`$. The $`(\gamma,m)`$-th column is $`\mathrm{Ev}(\gamma\circ\alpha_m)`$, and the $`\gamma`$-semilinear map $`\gamma\circ\alpha_m`$ lies in $`\mathrm{span}_{\mathbb C_p}\{h_{\gamma,0},\ldots,h_{\gamma,d_T-1}\}`$. Because $`\mathrm{Ev}`$ is an isomorphism, the indexed family $`(h_{\gamma,m})_{(\gamma,m)\in I}`$ spans $`W`$ over $`\mathbb C_p`$. Since $`|I|=|H|\,d_T\le d_Od_T=\dim_{\mathbb C_p}W`$, the surjective $`\mathbb C_p`$-linear map $`\mathbb C_p^I\to W`$ sending $`(\lambda_{\gamma,m})`$ to $`\sum_{(\gamma,m)\in I}\lambda_{\gamma,m}h_{\gamma,m}`$ is an isomorphism; thus $`(h_{\gamma,m})_{(\gamma,m)\in I}`$ is a $`\mathbb C_p`$-basis of $`W`$.

Now fix $`\mu\in\mathcal F_L(i,u)`$ and expand $`f_\mu=\sum_{(\gamma,m)\in I}\lambda_{\gamma,m}h_{\gamma,m}`$ with $`\lambda_{\gamma,m}\in\mathbb C_p`$. Since $`T`$ is finitely generated over $`\mathbb Z_p`$, each $`h_{\gamma,m}`$ lies in the weight-$`w_\gamma(m)`$ Hodge–Tate map space for $`\rho`$ over $`\mathbb Z_p`$, and $`f_\mu`$ lies in the weight-$`u`$ space as well as in the $`\mathbb C_p`$-span of the $`h_{\gamma,m}`$, [the same-weight span lemma](grh_mem_span_same_weight.md) gives $`f_\mu\in\mathrm{span}_{\overline{\mathbb Q}_p}\{h_{\gamma,m}:w_\gamma(m)=u\}\subseteq\mathrm{span}_{\mathbb C_p}\{h_{\gamma,m}:w_\gamma(m)=u\}`$. By uniqueness of coordinates in the $`\mathbb C_p`$-basis $`(h_{\gamma,m})`$, we have $`\lambda_{\gamma,m}=0`$ whenever $`w_\gamma(m)\ne u`$. Moreover, since each $`h_{\gamma,m}`$ is $`\gamma`$-semilinear, the eigenvalue identity $`f_\mu(\zeta x)=\theta([i])f_\mu(x)`$ gives, for every $`x\in T`$,

```math
\sum_{(\gamma,m)\in I}\lambda_{\gamma,m}\gamma(\zeta)\,h_{\gamma,m}(x)
=f_\mu(\zeta x)
=\theta([i])f_\mu(x)
=\sum_{(\gamma,m)\in I}\lambda_{\gamma,m}\theta([i])\,h_{\gamma,m}(x).
```

Comparing coordinates in the $`\mathbb C_p`$-basis $`(h_{\gamma,m})`$ of $`W`$ yields $`\lambda_{\gamma,m}\gamma(\zeta)=\lambda_{\gamma,m}\theta([i])`$ for all $`(\gamma,m)\in I`$, so $`\lambda_{\gamma,m}=0`$ whenever $`\gamma(\zeta)\ne\theta([i])`$. Hence every $`f_\mu`$, and therefore their $`\mathbb C_p`$-span $`V`$, lies in $`\mathrm{span}_{\mathbb C_p}\{h_{\gamma,m}:(\gamma,m)\in I,\ \gamma(\zeta)=\theta([i])\text{ and }w_\gamma(m)=u\}`$, which gives

```math
\dim_{\mathbb C_p}V
\le\#\{(\gamma,m)\in I:\gamma(\zeta)=\theta([i])\text{ and }w_\gamma(m)=u\}
=\sum_{\substack{\gamma\in H\\\gamma(\zeta)=\theta([i])}}\#\{0\le m< d_T:w_\gamma(m)=u\}
=\sum_{\substack{\gamma\in H\\\gamma(\zeta)=\theta([i])}}\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)
=m_L(i,u).
```

Choose a basis for $`V`$ from the spanning set, and choose one preimage $`\nu_m\in\mathcal F_L(i,u)`$ for each basis element. Write $`r=\dim_{\mathbb C_p}V`$ and index the basis $`(f_{\nu_m})`$ by $`\{0,\ldots,r-1\}`$. For a given $`\mu\in\mathcal F_L(i,u)`$ there are unique $`b_m\in\mathbb C_p`$ with $`f_\mu=\sum_m b_m f_{\nu_m}`$.

Fix $`g\in\Gamma'`$. Evaluate this expansion at $`\rho(g)x`$. Applying $`\chi(g)^{-u}j(g)`$ to the expansion at $`x`$ gives a second expression for the same value, since $`f_\mu`$ satisfies the transformation identity. Each $`f_{\nu_m}`$ satisfies it as well, so the second expression is $`\sum_m j(g)(b_m)f_{\nu_m}(\rho(g)x)`$. As $`\rho(g)`$ is bijective, the two expressions give equal linear combinations of the basis as maps on all of $`T`$. Uniqueness of coordinates yields $`j(g)(b_m)=b_m`$ for every $`m`$. By the [Kummer chart](../definitions/grh_kummer_chart.md) condition, choose a neighborhood $`N`$ of $`1`$ in $`G_p`$ with $`j^{-1}(N)\subseteq\Gamma'`$. Then $`N\cap j(\Gamma)\subseteq j(\Gamma')`$, and this intersection is a neighborhood of $`1`$ because $`j(\Gamma)`$ is open. Thus the subgroup $`j(\Gamma')`$ is open, hence closed. The open-subgroup clause of the [Ax–Sen–Tate theorem](../library/ax_zeros_polynomials/assets/lib_ax_sen_tate.md) gives $`\mathbb C_p^{j(\Gamma')}=\overline{\mathbb Q}_p^{j(\Gamma')}`$ inside $`\mathbb C_p`$, so each $`b_m`$ is the image of a coefficient $`c_m\in\overline{\mathbb Q}_p^{j(\Gamma')}`$.

Put $`\eta=\mu-\sum_m c_m\nu_m`$. This is $`A_{\inf}`$-linear, and it is $`\Gamma'`$-equivariant on $`1\otimes T`$ because each summand has that equivariance and each coefficient is fixed by $`j(\Gamma')`$, the Galois action on $`B_{\mathrm{dR}}`$ being compatible with the coefficient embedding of $`\overline{\mathbb Q}_p`$.

For $`x\in T`$, write $`\iota:\overline{\mathbb Q}_p\to B_{\mathrm{dR}}^+`$ for the coefficient embedding and put

```math
D(x)=a_\mu(x)-\sum_m\iota(c_m)a_{\nu_m}(x)\in B_{\mathrm{dR}}^+.
```

Since $`\theta_{\mathrm{dR}}`$ is compatible with the embeddings of $`\overline{\mathbb Q}_p`$, $`\theta_{\mathrm{dR}}(\iota(c_m))=b_m`$. The basis expansion then gives $`\theta_{\mathrm{dR}}(D(x))=0`$. By [the characterization](grh_algebra_map_mem_hodge_fil_one_iff.md) of $`\mathrm{Fil}^1`$ as the kernel of $`\theta_{\mathrm{dR}}`$, the image of $`D(x)`$ in $`B_{\mathrm{dR}}`$ lies in $`\mathrm{Fil}^1B_{\mathrm{dR}}`$. Using multiplicativity of the filtration with $`t^{-u}\in\mathrm{Fil}^{-u}B_{\mathrm{dR}}`$ gives

```math
\eta(\mathrm{pr}_i(1\otimes x))=t^{-u}D(x)\in\mathrm{Fil}^{1-u}B_{\mathrm{dR}}=\mathrm{Fil}^{-(u-1)}B_{\mathrm{dR}}.
```

Together with equivariance, this is precisely $`\eta\in\mathcal F_L(i,u-1)`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L157-L181)

```lean
/-- Let O be a domain and L potentially crystalline. The forms of type u at the letter i
(`Lift.KummerChart.JumpLattice.formsOfType`) are spanned over Q̄_p, modulo those of type u − 1, by
at most Σ jump_γ(u) of them, summed over the γ with γ(ζ) = θ(ω(i)).

Known result: Kisin modules: Galois action trivial modulo the variable, Hodge–Tate weights read
off. -/
lemma exists_span_formsOfType_mod_pred i u : ∃ r ≤ L.jumpMultiplicity i u, ∃ ν : Fin r →
  L.formsOfType i u, ∀ μ ∈ L.formsOfType i u, ∃ c :
  _ → PadicAlgCl p, μ - ∑ m, c m • (ν m).1 ∈ formsOfType i (u - 1) := by
  choose a ha using fun μ : L.formsOfType i u ↦ (mem_span_singleton.1 <| μ.2.2 ·)
  have A {μ t z y} h (e : thetaBdR y = z := by simp +zetaDelta [smul_def']) :=
    (congrArg _ ((smul_left_inj NeZero.out).1 ((ha μ t).trans h))).trans e
  let f μ : L.Carrier →ₛₗ[(ofId ℤ_[p] ℂ_[p] : ℤ_[p] →+* ℂ_[p])] _ := ⟨⟨thetaBdR ∘ a μ, fun _
    _ ↦ A (by simp [add_smul, ← ha]) (map_add ..)⟩, fun c t ↦ A (y := c • a μ t) (by simp [← ha])⟩
  have G μ t (g : k.Γ') : f μ (L.ρ g t) = (χ g ^ (-u)).1 • toGp g • f μ t :=
    A (by erw [comp_letterProj_mem_forms μ.2.1, ← ha, smul_distrib_smul, smul_tUnit_zpow, smul_comm,
    ← smul_assoc])
  choose _ ν hs' li using exists_fun_fin_finrank_span_eq ℂ_[p] (.range f)
  choose ν eν using ν
  refine ⟨_, L.inClass.isPotCrys.sum_jump_eq_jump_overZp.2 _ _ _ _ (forall_mem_range.2 fun μ ↦
    ⟨(nearOne_le <| G μ ·), fun t ↦ A (by erw [← mulZeta.wittMap_letterProj (.mk 1 t),
    mem_letterPart_iff_mulZeta.1 letterProj_mem_letterPart, μ.1.map_smul, ← ha, ← smul_assoc])⟩), ν,
    SetCoe.forall'.2 fun μ ↦ ?_⟩
  obtain ⟨c, hc⟩ := (mem_span_range_iff_exists_fun _).1 (hs'.ge (subset_span ⟨μ, rfl⟩))
  choose c' K e' using fun m ↦ (forall_smul_eq_iff_mem_localFieldOf k.Γ').1 fun g ↦
    (li.eq_coords_of_eq (g := toGp g • c) (LinearMap.ext ((L.ρ.apply_bijective g).2.forall.2 (by
    simpa [← hc, ← eν, G, smul_sum] using G μ · g))) m).symm
  use c', fun t g ↦ by simp_all [μ.2.1 t, (ν _).2.1 t, smul_sub, smul_sum, smul_def'], fun t ↦ by
    simpa [← ha, ↓← smul_def', sub_smul, sum_smul] using! mul_mem_hodgeFil (n := -u)
      (algebraMap_mem_hodgeFil_one_iff (y := a μ t - ∑ m,
      c' m • a _ t).2 (by simpa [← eν, e', smul_def'] using! congr($hc.symm t))) (subset_span rfl)
```
