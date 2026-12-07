---
type: lemma
title: "Completeness of the vacuum model and Schwartz–Bruhat functions at finite places"
status: draft
source:
  kind: note
depends_on: [grh_norm_apply_le, grh_integrable_mul_kernel, grh_reduction_surjective, grh_lift_fn_single, grh_is_open_integral_box]
uses_definitions: [grh_heisenberg_is_vacuum, grh_is_vacuum_model, grh_std_lattice_2, grh_is_schwartz_bruhat_2, grh_modulus_2, grh_modulus_places, grh_modulus_lift_fn, grh_modulus_reduction, grh_formalization_conventions, grh_coset_indicator_2]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "Heisenberg.instCompleteSpaceModel"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "162-169"
---

## Statement

**Setting.** For part 1, let $`W`$ be a second-countable topological abelian group with its Borel measurable structure, $`H`$ a Heisenberg structure with bicharacter $`\beta`$, $`\mu`$ a measure on $`W`$, and $`e`$ a [vacuum for these data](../definitions/grh_heisenberg_is_vacuum.md). Its [model](../definitions/grh_is_vacuum_model.md) consists of integrable functions $`v:W\to\mathbb C`$ satisfying the pointwise identity
```math
v(x)=\int_W v(y)\beta(y,x)e(x-y)\,d\mu(y)\qquad(x\in W).
```

For parts 2–6 let $`E`$ be a CM number field with a CM type, $`I`$ a finite set, and $`X=(\mathbb A_{E,f})^I`$. For any set $`S`$ of finite places, let $`P_S`$ keep the coordinates at $`S`$ and set all other local components to zero. Write $`L=\widehat{\mathcal O}_E^I`$ for the [standard lattice](../definitions/grh_std_lattice_2.md), $`L_S=P_S^{-1}(L)`$, and $`b_S=\mathbf1_{L_S}`$ with values in $`\mathbb C`$. A function $`F:X\to\mathbb C`$ is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`S`$ if $`F(P_Sx)=F(x)`$, $`F`$ is locally constant, and some compact set contains every $`P_Sx`$ for which $`F(x)\ne0`$.

1. The vacuum model is complete for the norm $`\|v\|_1=\int_W |v(y)|\,d\mu(y)`$.
2. The box indicator $`b_S`$ is Schwartz–Bruhat above $`S`$.
3. If $`F`$ is Schwartz–Bruhat above $`S`$, so is $`x\mapsto F(x+y)`$ for each $`y\in X`$.
4. If $`F`$ is Schwartz–Bruhat above $`S`$, so is $`x\mapsto F(gx)`$ for each $`g\in\mathrm{GL}_I(\mathbb A_{E,f})`$, acting by matrix times column vector.
5. For each finite idele $`t`$ and $`z\in X`$, the coset indicator $`x\mapsto b_S(t^{-1}(x-z))`$ is Schwartz–Bruhat above $`S`$.
6. Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md), a nonzero ideal of $`\mathcal O_E`$ prime to its conjugate, and let $`S`$ be its [set of prime divisors](../definitions/grh_modulus_places.md). For every function $`f:(\mathcal O_E/\mathfrak m)^I\to\mathbb C`$, its [lift](../definitions/grh_modulus_lift_fn.md) is Schwartz–Bruhat above $`S`$. Its value at $`x\in L_S`$ is $`f(\mathrm{red}_{\mathfrak m}(P_Sx))`$, with the [reduction](../definitions/grh_modulus_reduction.md) taken entrywise. Its value is zero outside $`L_S`$.

## Proof

1. We first derive the uniform kernel bound $`|\beta(y,x)e(x-y)|\le 1`$ for all $`x,y\in W`$. By the definition of a [vacuum](../definitions/grh_heisenberg_is_vacuum.md), $`e`$ is continuous, even, real-valued, and satisfies $`e(0)=1`$, while $`\beta`$ is continuous, multiplicative in each variable, and has $`|\beta|=1`$, with the twisted convolution identity

   $`\displaystyle \int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e(x-(z+y))\,d\mu(z)=e(y)e(x)\qquad(x,y\in W).`$

   For every $`z\in W`$, multiplicativity in the second argument gives $`\beta(z,0)=\beta(z,0+0)=\beta(z,0)^2`$, and since $`|\beta(z,0)|=1`$ we have $`\beta(z,0)\ne 0`$, hence $`\beta(z,0)=1`$. Setting $`x=y=0`$ in the twisted convolution identity and using $`\beta(z,0)=1`$, $`e(-z)=e(z)`$, $`\overline{e(z)}=e(z)`$ (so $`e(z)^2=e(z)\overline{e(z)}=|e(z)|^2`$), and $`e(0)=1`$ gives

   $`\displaystyle \int_W |e(z)|^2\,d\mu(z)=1.`$

   Since $`\mathbb R\hookrightarrow\mathbb C`$ preserves integrability and commutes with the Bochner integral, the real-valued function $`|e|^2`$ also has Bochner integral $`1\ne 0`$, which forces $`|e|^2`$ to be $`\mu`$-integrable by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Now fix $`a\in W`$ and evaluate the twisted convolution identity at $`x=y=a`$:

   $`\displaystyle \int_W e(z)\,\beta(z,a)\,\beta(z+a,a)\,e(a-(z+a))\,d\mu(z)=e(a)^2.`$

   The integrand $`g_a(z)=e(z)\,\beta(z,a)\,\beta(z+a,a)\,e(a-(z+a))`$ is continuous on $`W`$ (as $`e`$, $`\beta`$, and the group operations are continuous), hence Borel measurable and strongly measurable because $`\mathbb C`$ is second countable. Since $`a-(z+a)=-z`$, $`e(-z)=e(z)`$, and $`|\beta|=1`$, we have $`|g_a(z)|=|e(z)|^2`$ for all $`z\in W`$; as $`|e|^2`$ is $`\mu`$-integrable, so is $`g_a`$. By the triangle inequality for the Bochner integral,

   $`\displaystyle |e(a)|^2=|e(a)^2|=\left|\int_W g_a(z)\,d\mu(z)\right|\le\int_W |g_a(z)|\,d\mu(z)=\int_W |e(z)|^2\,d\mu(z)=1,`$

   so $`|e(a)|\le 1`$. Since $`|\beta(y,x)|=1`$, it follows that $`|\beta(y,x)e(x-y)|\le 1`$ for all $`x,y\in W`$.

   Now note that $`\|v\|_1=\int_W |v(y)|\,d\mu(y)`$ is a norm on the vacuum model, since $`|v(x)|\le\|v\|_1`$ for every $`x\in W`$ by the [pointwise evaluation bound](grh_norm_apply_le.md). To prove completeness, it suffices to show that every series $`\sum_{j=0}^\infty u_j`$ of model vectors with $`\sum_{j=0}^\infty\|u_j\|_1<\infty`$ converges in the vacuum model. By the [pointwise evaluation bound](grh_norm_apply_le.md), $`|u_j(x)|\le\|u_j\|_1`$ for every $`x\in W`$ and $`j\ge 0`$, so both $`v(x)=\sum_{j=0}^\infty u_j(x)`$ and $`M(x)=\sum_{j=0}^\infty |u_j(x)|`$ converge at every $`x\in W`$, with $`|v(x)|\le M(x)\le\sum_{j=0}^\infty\|u_j\|_1<\infty`$. Each $`u_j`$ is $`\mu`$-integrable and hence agrees with a Borel measurable function $`\tilde u_j\colon W\to\mathbb C`$ outside a $`\mu`$-null set $`N_j`$; outside the $`\mu`$-null set $`N=\bigcup_{j=0}^\infty N_j`$, $`v=\sum_{j=0}^\infty \tilde u_j`$ and $`M=\sum_{j=0}^\infty |\tilde u_j|`$ are pointwise limits of Borel measurable functions, so $`v`$ and $`M`$ are $`\mu`$-a.e. strongly measurable (as $`\mathbb C`$ is second countable). By the monotone convergence theorem,

   $`\displaystyle \int_W M(y)\,d\mu(y)=\sum_{j=0}^\infty \int_W |u_j(y)|\,d\mu(y)=\sum_{j=0}^\infty \|u_j\|_1<\infty,`$

   so $`M`$ is $`\mu`$-integrable, and since $`|v|\le M`$, $`v`$ is $`\mu`$-integrable. Fix $`x\in W`$ and set $`f_j(y)=u_j(y)\beta(y,x)e(x-y)`$. Each $`f_j`$ is $`\mu`$-integrable by [integrability of the reproducing integrand](grh_integrable_mul_kernel.md), and the kernel bound $`|\beta(y,x)e(x-y)|\le 1`$ gives $`|f_j(y)|\le |u_j(y)|`$. Thus the partial sums $`\sum_{j=0}^{m-1} f_j(y)`$ are dominated in modulus by the $`\mu`$-integrable function $`M(y)`$ and converge at every $`y\in W`$ to $`v(y)\beta(y,x)e(x-y)`$. By the dominated convergence theorem and the reproducing identity for each $`u_j`$,

   $`\displaystyle \int_W v(y)\beta(y,x)e(x-y)\,d\mu(y)=\lim_{m\to\infty}\sum_{j=0}^{m-1}\int_W u_j(y)\beta(y,x)e(x-y)\,d\mu(y)=\lim_{m\to\infty}\sum_{j=0}^{m-1} u_j(x)=v(x),`$

   so $`v`$ belongs to the vacuum model. Finally, for the partial sums $`S_m=\sum_{j=0}^{m-1} u_j`$, we have $`|v(y)-S_m(y)|=\bigl|\sum_{j=m}^\infty u_j(y)\bigr|\le \sum_{j=m}^\infty |u_j(y)|`$ at every $`y\in W`$, so the monotone convergence theorem yields

   $`\displaystyle \|v-S_m\|_1=\int_W |v(y)-S_m(y)|\,d\mu(y)\le \int_W \sum_{j=m}^\infty |u_j(y)|\,d\mu(y)=\sum_{j=m}^\infty \|u_j\|_1\longrightarrow 0\qquad(m\to\infty).`$

   Thus $`\sum_{j=0}^\infty u_j`$ converges to $`v`$ in the vacuum model, proving completeness.
2. Write $`e_S\in\mathbb A_{E,f}`$ for the idempotent finite adele with component $`1`$ at each place in $`S`$ and $`0`$ elsewhere, so that $`P_S(x)=e_S x`$ entrywise and $`P_S^2=P_S`$. Hence $`P_S x\in L_S`$ if and only if $`P_S(P_S x)\in L`$, which is equivalent to $`x\in L_S`$, so $`b_S(P_S x)=b_S(x)`$. In the restricted product topology on $`\mathbb A_{E,f}`$, the subring $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$ is open by definition and compact by Tychonoff's theorem (as each local ring of integers $`\mathcal O_w`$ is compact); since $`I`$ is finite, the product $`L=\widehat{\mathcal O}_E^I`$ is open and compact in $`X`$. Because $`\mathbb A_{E,f}`$ is a topological ring, $`P_S`$ is a continuous additive group homomorphism, so $`L_S=P_S^{-1}(L)`$ is an open additive subgroup of $`X`$. Its complement is a union of open cosets, so $`L_S`$ is also closed; therefore $`b_S=\mathbf 1_{L_S}`$ is constant on the open set $`L_S`$ and on the open set $`X\setminus L_S`$, hence locally constant. Finally, if $`b_S(x)\ne 0`$, then $`x\in L_S`$, so $`P_S x`$ lies in the compact set $`L`$.
3. More generally, let $`A,B`$ be $`I\times I`$ matrices over $`\mathbb A_{E,f}`$ with $`BA=1`$ (the identity matrix), let $`y\in X`$, and set $`G(x)=F(Ax+y)`$. Because $`P_S`$ is coordinatewise multiplication by the scalar $`e_S\in\mathbb A_{E,f}`$, it is $`\mathbb A_{E,f}`$-linear, commutes with $`A`$, and satisfies $`P_S^2=P_S`$. Using $`P_S`$-invariance of $`F`$, we obtain

   $`\displaystyle G(P_S x)=F(A(P_S x)+y)=F\bigl(P_S(A(P_S x)+y)\bigr)=F\bigl(P_S(Ax)+P_S y\bigr)=F\bigl(P_S(Ax+y)\bigr)=F(Ax+y)=G(x).`$

   Since $`I`$ is finite and $`\mathbb A_{E,f}`$ is a topological ring, the affine map $`x\mapsto Ax+y`$ is continuous on $`X`$, so local constancy of $`F`$ pulls back to local constancy of $`G`$. Finally, let $`C\subseteq X`$ be a compact set containing $`P_S u`$ whenever $`F(u)\ne 0`$. The continuous map $`z\mapsto B(z-P_S y)`$ sends $`C`$ to a compact set $`C'=B(C-P_S y)`$. Whenever $`G(x)=F(Ax+y)\ne 0`$, we have $`P_S(Ax+y)\in C`$; since $`P_S(Ax+y)=A(P_S x)+P_S y`$ and $`BA=1`$, it follows that $`P_S x=B\bigl(P_S(Ax+y)-P_S y\bigr)\in C'`$. Thus $`G`$ is Schwartz–Bruhat above $`S`$. Taking $`A=B=1`$ gives part 3.
4. Apply the affine substitution of part 3 with $`A=g`$, $`B=g^{-1}`$, and $`y=0`$.
5. By part 2, $`b_S`$ is Schwartz–Bruhat above $`S`$. Applying part 3 with translation $`-t^{-1}z`$ shows that $`u\mapsto b_S(u-t^{-1}z)`$ is Schwartz–Bruhat above $`S`$. Since $`t\in\mathbb A_{E,f}^\times`$ is a unit, the scalar matrix $`t^{-1}\cdot 1`$ (with inverse $`t\cdot 1`$) lies in $`\mathrm{GL}_I(\mathbb A_{E,f})`$. Precomposing with $`t^{-1}\cdot 1`$ via part 4 shows that $`x\mapsto b_S(t^{-1}x-t^{-1}z)=b_S(t^{-1}(x-z))`$ is Schwartz–Bruhat above $`S`$.
6. Write $`\tilde f`$ for the [lift](../definitions/grh_modulus_lift_fn.md) of $`f`$. Since $`P_S^2=P_S`$, we have $`P_S x\in L_S`$ if and only if $`x\in L_S`$, and when this holds $`\tilde f(P_S x)=f(\mathrm{red}_{\mathfrak m}(P_S^2 x))=f(\mathrm{red}_{\mathfrak m}(P_S x))=\tilde f(x)`$, while outside $`L_S`$ both sides are $`0`$; hence $`\tilde f`$ is $`P_S`$-invariant. Because $`\mathfrak m`$ is a nonzero ideal of $`\mathcal O_E`$, the quotient ring $`\mathcal O_E/\mathfrak m`$ is finite, and since $`I`$ is finite the set $`(\mathcal O_E/\mathfrak m)^I`$ is finite. Thus $`f=\sum_{r\in(\mathcal O_E/\mathfrak m)^I} f(r)\,\delta_r`$, where $`\delta_r`$ is the point indicator of $`r`$. By [surjectivity of reduction](grh_reduction_surjective.md) applied coordinatewise, each $`r\in(\mathcal O_E/\mathfrak m)^I`$ has an integral lift $`x_0\in\widehat{\mathcal O}_E^I`$ with $`\mathrm{red}_{\mathfrak m}(x_0)=r`$. Its [lifted point indicator is a coset indicator](grh_lift_fn_single.md) for the generator idele of $`\mathfrak m`$ and shift $`x_0`$, hence locally constant by part 5. Scaling a locally constant function preserves local constancy, and a finite sum of locally constant functions is locally constant (the zero function is constant on $`X`$, and the sum of two locally constant functions is constant on the intersection of their open neighborhoods of constancy). By $`\mathbb C`$-linearity of lifting, $`\tilde f=\sum_r f(r)\,\tilde\delta_r`$ is therefore locally constant. Finally, $`\tilde f(x)=0`$ outside $`L_S`$, so whenever $`\tilde f(x)\ne 0`$ we have $`x\in L_S`$ and thus $`P_S x`$ lies in the compact set $`L`$ from part 2.

## Formalization

[Part 1, lines 162–169](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L162-L169)

```lean
instance : CompleteSpace he.Model := NormedAddCommGroup.completeSpace_of_summable_imp_tendsto fun u
  h ↦ have hv := (Lp.coeFn_tsum (tsum_enorm_ne_top_iff_summable_norm.2 h)).trans ((ae_all_iff.2
    (u · |>.2.1.coeFn_toL1)).mono fun _ ↦ tsum_congr)
  have hi := .congr (by fun_prop) hv; ⟨⟨_, hi, by simp (maxDischargeDepth := 4) [← tsum_mul_right,
    (u _).2.symm, ← integral_tsum_of_summable_integral_norm, he.integrable_mul_kernel,
    h.of_norm_bounded,
    he.norm_eq, -Real.norm_eq_abs, he.norm_le_one]⟩, ((Topology.IsInducing.hasSum_iff ⟨rfl⟩
    ..).1 (Lp.ext (hv.trans hi.coeFn_toL1.symm) ▸ (Summable.of_norm ‹_›).hasSum)).tendsto_sum_nat⟩
```

[Part 2, lines 111–113](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L111-L113)

```lean
instance isSchwartzBruhat_boxIndicator : IsSchwartzBruhat S (boxIndicator n S) :=
  ⟨by simp [integralBox], (LocallyConstant.charFn _
  (isClopen ⟨_, isOpen_integralBox⟩)).2, _, isCompact_stdLattice, by simp [integralBox]⟩
```

[Parts 3–4, lines 121–125](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L121-L125)

```lean
instance comp_add y :
  IsSchwartzBruhat S (Ψ <| · + y) := by simpa using comp (A := diagonal 1) 1 (by simp) y

instance comp_mulVec (g : GL n _) :
  IsSchwartzBruhat S (Ψ <| g.1 *ᵥ ·) := by simpa using comp g.2 (by simp) 0
```

[Part 5, lines 167–168](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L167-L168)

```lean
instance (t) (z : n → _) : IsSchwartzBruhat S (cosetIndicator S t z ·) := by
  simpa [sub_eq_add_neg] using! (isSchwartzBruhat_boxIndicator.comp_add _).comp_mulVec (.scalar _ _)
```

[Part 6, lines 146–150](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L146-L150)

```lean
instance isSchwartzBruhat_liftFn : IsSchwartzBruhat 𝔪.places (𝔪.liftFn Ψ) := ⟨by simp [← mul_assoc,
  idem_mul_self, mem_Ô], pi_eq_sum_univ' Ψ ▸ (map_sum ..).substr (sum_induction _ _ .add (.const 0)
  (by simpa [𝔪.reduction_surjective.comp_left.forall, liftFn_single] using! fun _ ↦
  (IsSchwartzBruhat.locally_constant 𝔪.places).comp (_ * ·))),
  isSchwartzBruhat_boxIndicator (S := 𝔪.places).3.imp (by aesop)⟩
```
