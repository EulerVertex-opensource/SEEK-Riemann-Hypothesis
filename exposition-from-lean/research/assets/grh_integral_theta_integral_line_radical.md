---
type: lemma
title: "Constant term of the theta integral along an isotropic line"
status: draft
source:
  kind: note
depends_on: [grh_has_sum_const_term_at, grh_pair_theta_mul, grh_exists_mul_height_pow_le, grh_exists_has_fund_domain_to_adele, grh_continuous_pair_weil, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_is_target_bounded, grh_theta_integral, grh_line_radical, grh_radical_measure, grh_const_term_at, grh_pair_weil, grh_space_quot_measure, grh_cm_type_2, grh_weil_data, grh_splitting, grh_pair_theta, grh_theta_term, grh_space_height]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_thetaIntegral_lineRadical"
  module: "Lib.SiegelWeil.Tower.ConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/ConstantTerm.lean"
  lines: "64-70"
  statement_hash: "e6cdc84a95f3"
  proof_hash: "c14f6cf72ee0"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place inducing that place](../definitions/grh_cm_type_2.md), and equip it with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',r`$ be finite index sets with sign functions $`s,s',t`$, respectively. Take $`W\in\mathrm{Space}(E,n,s)`$, $`W'\in\mathrm{Space}(E,n',s')`$, and $`V\in\mathrm{Space}(E,r,t)`$. Each space $`S`$ has a Gram matrix $`J_S`$ over $`E`$ and an invertible adelic frame $`x_S`$ satisfying $`x_S^*J_Sx_S=\varepsilon_S`$ after entrywise diagonal embedding, where $`\varepsilon_S`$ is the diagonal sign form at each infinite place and the identity at the finite places. Let $`A\in\mathrm{Spl}_{\{\ast\}}(W',W)`$ be a rank-one [splitting](../definitions/grh_splitting.md) of $`W'`$ over $`W`$, indexed by the one-element set $`\{\ast\}`$, and let $`a,b`$ be continuous circle-valued characters of the norm-one adeles that are trivial on the rational norm-one elements.

Write $`G_S`$ for the adelic unitary group in the standard coordinates of $`S`$. Let $`\mu_V`$ be the [cutoff-weighted Haar measure](../definitions/grh_space_quot_measure.md) on $`G_V`$ used to integrate over the left quotient by the rational unitary subgroup $`\Gamma_V`$. Let $`Q=\mathrm{Mat}_{n\times1}(\mathbb A_E)\times\mathrm{Mat}_{1\times1}(\mathbb A_E)`$, and let $`\nu=\nu^{\mathrm{rad}}_n`$ be the [product measure for the constant term](../definitions/grh_radical_measure.md), the product on these two ambient matrix spaces of the additive quotient probability measures for their diagonally embedded rational matrices. For $`q=(c,z)\in Q`$, let $`\mathsf n_A(q)`$ be the [radical element](../definitions/grh_line_radical.md), the unipotent radical element of the stabilizer of the isotropic frame of $`A`$ at the standard coordinates $`(x_W^{-1}c,2z)`$, with $`2`$ embedded diagonally into the adeles.

For $`F\in\mathcal S(\mathrm{Hom}(W',V))`$, the formal Weil model, write $`\omega_{\alpha,\beta}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) and $`\theta^{W',V}_{\alpha,\beta}(F)(u,v)`$ for the [pair theta kernel](../definitions/grh_pair_theta.md), the theta functional applied to $`\omega_{\alpha,\beta}(u,v)F`$. Put

```math
I_{a,b}(F;u)=\int_{G_V}\theta^{W',V}_{a,b}(F)(u,v)\,d\mu_V(v),
```

the [theta integral](../definitions/grh_theta_integral.md) in the second unitary variable. For a rational column $`X\in\mathrm{Mat}_{r\times1}(E)`$, define $`\mathrm{CT}_A(X,F)`$ by

```math
\mathrm{CT}_A(X,F)=\begin{cases}
\displaystyle\int_{\mathrm{Mat}_{n\times1}(\mathbb A_E)}
 \theta^{A}_{1,1}(X;\mathsf n_A(y,0),1)\,d\nu_1(y),&X^*J_VX=0,\\
0,&X^*J_VX\ne0.
\end{cases}
```

Here $`\theta^A_{1,1}`$ is the [theta kernel term](../definitions/grh_theta_term.md) for $`A`$, the target $`V`$, trivial characters and the datum $`F`$, and $`\nu_1`$ is the first factor of $`\nu`$. It has mass one, so this integral is the mean in the [constant-term contribution](../definitions/grh_const_term_at.md) $`\mathrm{CT}_A`$. The last argument of the theta term is the identity of $`G_V`$. The isotropic branch includes the zero column. All integrals use the convention that the integral of a nonintegrable function is zero.

Given $`f\in\mathcal S(\mathrm{Hom}(W',V))`$, assume $`f`$ is [target-bounded](../definitions/grh_is_target_bounded.md). Thus there exist $`B\in\mathbb N`$ and $`C\in\mathbb R`$ such that for all norm-one automorphic characters $`\alpha,\beta`$ and all $`u\in G_{W'}`$, $`v\in G_V`$,

```math
|\theta^{W',V}_{\alpha,\beta}(f)(u,v)|\le C\,\mathrm{ht}_{W'}(u)^B,
```

where $`\mathrm{ht}_{W'}`$ is the [height](../definitions/grh_space_height.md), the reciprocal of the first minimum of the space moved by $`u`$, with that minimum capped at $`1`$. Then for every $`g\in G_{W'}`$,

```math
\int_Q I_{a,b}(f;\mathsf n_A(q)g)\,d\nu(q)
=
\int_{G_V}\left(\sum_{x:r\to E}\mathrm{CT}_A(X_x,\omega_{a,b}(g,h)f)\right)\,d\mu_V(h),
```

where $`X_x`$ is the singleton-indexed column with entries $`x(i)`$ and the sum is the unordered sum over all functions $`r\to E`$.

## Proof

Fix $`g\in G_{W'}`$ and choose $`B,C`$ from the boundedness hypothesis. Set $`K_g(q,h)=\theta^{W',V}_{a,b}(f)(\mathsf n_A(q)g,h)`$. Let $`\iota\colon E\to\mathbb A_E`$ be the diagonal embedding, applied entrywise to matrices, and write $`(k,l,i)`$ for the matrices of the [splitting](../definitions/grh_splitting.md) $`A`$ and $`j\in E`$ for the element of the [Weil datum](../definitions/grh_weil_data.md) satisfying $`\bar j=-j`$. In the notation of the [radical element](../definitions/grh_line_radical.md), put $`\tilde k=x_{W'}^{-1}\iota(k)`$, $`\tilde\imath=x_{W'}^{-1}\iota(i)x_W`$, $`L=\tilde k^*\varepsilon_{W'}`$, and $`R=\varepsilon_W\tilde\imath^*\varepsilon_{W'}`$, and for $`(X,Y)\in Q`$ let $`r_A(X,Y)\in G_{W'}`$ be the radical element at standard coordinates $`(X,Y)`$, represented by

```math
I_{n'}-\tilde\imath X L+\tilde k(X^*\varepsilon_W)R-\tilde k\Bigl[\iota(2^{-1})\bigl(\iota(j^{-1})(Y+Y^*)+X^*\varepsilon_W X\bigr)\Bigr]L,
```

so that $`\mathsf n_A(c,z)=r_A(x_W^{-1}c,\iota(2)z)`$. From the frame identities $`x_{W'}^*\iota(J_{W'})x_{W'}=\varepsilon_{W'}`$ and $`x_W^*\iota(J_W)x_W=\varepsilon_W`$ together with the orthogonality relations of $`A`$ and $`\varepsilon_W^2=I_n`$, one obtains $`L\tilde k=0`$, $`L\tilde\imath=0`$, $`R\tilde k=0`$, and $`R\tilde\imath=I_n`$. Expanding the product $`r_A(X,Y)r_A(X',Y')`$ using these relations leaves only the cross term $`-\tilde k(X^*\varepsilon_W X')L`$. Since $`\bar j=-j`$ and $`\varepsilon_W^*=\varepsilon_W`$, we have $`\iota(j^{-1})(\iota(j)X^*\varepsilon_W X'+(\iota(j)X^*\varepsilon_W X')^*)=X^*\varepsilon_W X'-(X')^*\varepsilon_W X`$, and combining this with $`(X+X')^*\varepsilon_W(X+X')`$ yields the multiplication rule

```math
r_A(X,Y)\,r_A(X',Y')=r_A\bigl(X+X',\,Y+\iota(j)\,X^*\varepsilon_W X'+Y'\bigr).
```

In particular, taking $`(X',Y')=(-X,-Y)`$ gives $`r_A(X,Y)^{-1}=r_A(-X,-Y)`$ because $`\iota(j)X^*\varepsilon_W X`$ is skew-Hermitian. Moreover, for rational matrices $`u\in\mathrm{Mat}_{n\times 1}(E)`$ and $`v\in\mathrm{Mat}_{1\times 1}(E)`$, conjugating $`r_A(x_W^{-1}\iota(u),\iota(v))`$ by $`x_{W'}`$ and using $`x_{W'}\tilde\imath x_W^{-1}=\iota(i)`$, $`x_{W'}\tilde k=\iota(k)`$, $`Lx_{W'}^{-1}=\iota(k^*J_{W'})`$, $`(x_W^{-1})^*(\varepsilon_W R)x_{W'}^{-1}=\iota(i^*J_{W'})`$, and $`(x_W^{-1})^*\varepsilon_W x_W^{-1}=\iota(J_W)`$ gives $`x_{W'}r_A(x_W^{-1}\iota(u),\iota(v))x_{W'}^{-1}=\iota(\gamma)`$ for the rational matrix

```math
\gamma=I_{n'}-iuk^*J_{W'}+ku^*i^*J_{W'}-k\Bigl[2^{-1}\bigl(j^{-1}(v+v^*)+u^*J_Wu\bigr)\Bigr]k^*J_{W'}.
```

Since $`r_A(x_W^{-1}\iota(u),\iota(v))\in G_{W'}`$ preserves $`\varepsilon_{W'}=x_{W'}^*\iota(J_{W'})x_{W'}`$ and $`\iota`$ is injective, $`\gamma`$ preserves $`J_{W'}`$ (with inverse obtained from $`(-u,-v)`$), so $`r_A(x_W^{-1}\iota(u),\iota(v))\in\Gamma_{W'}`$.

Because $`E`$ is a CM number field, it is totally complex. By [a volume-one fundamental domain for a totally complex number field in its adeles](grh_exists_has_fund_domain_to_adele.md), there is a compact set $`C_R\subseteq\mathbb A_E`$ containing a measurable set $`D_0`$ of volume $`1`$ such that every element of $`\mathbb A_E`$ has a unique translate by $`\iota(E)`$ in $`D_0`$. Taking entrywise products over $`n\times\{\ast\}`$ and $`\{\ast\}\times\{\ast\}`$ yields compact sets $`K_1=C_R^{n\times 1}\subseteq\mathrm{Mat}_{n\times 1}(\mathbb A_E)`$ and $`K_2=C_R^{1\times 1}\subseteq\mathrm{Mat}_{1\times 1}(\mathbb A_E)`$ containing measurable sets $`D_1=D_0^{n\times 1}`$ and $`D_2=D_0^{1\times 1}`$ of product volume $`1`$ such that every matrix in the ambient space has a unique rational translate in $`D_1\subseteq K_1`$ (respectively $`D_2\subseteq K_2`$). Since $`G_{W'}`$ carries the subspace topology induced by $`u\mapsto(u,u^{-1})`$ in the ambient adelic matrix spaces and both $`r_A(X,Y)`$ and $`r_A(X,Y)^{-1}=r_A(-X,-Y)`$ are polynomial in $`X,X^*,Y,Y^*`$ over the topological ring $`\mathbb A_E`$ with continuous involution, the map $`(X,Y)\mapsto r_A(X,Y)`$ is continuous. Composing with continuous left multiplication by $`x_W^{-1}`$, the image $`K=\{r_A(x_W^{-1}c',b'):(c',b')\in K_1\times K_2\}\subseteq G_{W'}`$ of the compact product $`K_1\times K_2`$ is compact. For any $`q=(c,z)\in Q`$, first choose $`u\in\mathrm{Mat}_{n\times 1}(E)`$ with $`\iota(u)+c\in K_1`$, and then choose $`v\in\mathrm{Mat}_{1\times 1}(E)`$ with $`\iota(v)+\iota(j)(x_W^{-1}\iota(u))^*\varepsilon_W(x_W^{-1}c)+\iota(2)z\in K_2`$. Putting $`\gamma_q=r_A(x_W^{-1}\iota(u),\iota(v))\in\Gamma_{W'}`$, the multiplication rule gives

```math
\gamma_q\mathsf n_A(q)=r_A\bigl(x_W^{-1}(\iota(u)+c),\,\iota(v)+\iota(j)(x_W^{-1}\iota(u))^*\varepsilon_W(x_W^{-1}c)+\iota(2)z\bigr)\in K.
```

Right multiplication by $`g`$ is continuous, so $`Kg`$ is compact. By associativity, $`\gamma_q(\mathsf n_A(q)g)\in Kg`$. Applying the [uniform bound for powers of the height on compact translates](grh_exists_mul_height_pow_le.md) to $`Kg`$, $`B`$, and $`C`$ gives a real constant $`D`$ such that for every $`q\in Q`$ and $`h\in G_V`$,

```math
|K_g(q,h)|\le C\,\mathrm{ht}_{W'}(\mathsf n_A(q)g)^B\le D.
```

The map $`q=(c,z)\mapsto \mathsf n_A(q)=r_A(x_W^{-1}c,\iota(2)z)`$ is continuous, since $`r_A`$ is continuous and multiplication by the fixed matrix $`x_W^{-1}`$ and by the fixed scalar $`\iota(2)`$ are continuous in the adelic matrix spaces. Right multiplication by $`g`$ is continuous on $`G_{W'}`$; by [joint continuity of the determinant-twisted Weil representation](grh_continuous_pair_weil.md), $`(u,h)\mapsto\omega_{a,b}(u,h)f`$ is continuous, and composing with the continuous linear theta functional in the definition of the [pair theta kernel](../definitions/grh_pair_theta.md) yields joint continuity of $`K_g`$ on $`Q\times G_V`$. The matrix spaces and unitary groups are second countable and carry their Borel measurable structures, so the Borel $`\sigma`$-algebra of $`Q\times G_V`$ coincides with the product of their Borel $`\sigma`$-algebras, and $`K_g`$ is strongly measurable for the product measure. For the first factor $`\nu_1=\beta_H\mu_1`$ of $`\nu`$ on $`M_1=\mathrm{Mat}_{n\times 1}(\mathbb A_E)`$, where $`H=\iota(\mathrm{Mat}_{n\times 1}(E))`$ and $`\mu_1`$ is the product Haar measure, every $`y\in M_1`$ has a unique $`m\in H`$ with $`m+y\in D_1`$. Since $`H`$ is countable, Tonelli's theorem, translation invariance of $`\mu_1`$, and the cutoff identity $`\sum_{m\in H}\beta_H(m+y)=1`$ give

```math
\nu_1(M_1)=\int_{M_1}\beta_H(y)\sum_{m\in H}\mathbf 1_{D_1}(m+y)\,d\mu_1(y)=\int_{D_1}\sum_{m\in H}\beta_H(w-m)\,d\mu_1(w)=\mu_1(D_1)=1.
```

The same calculation with $`D_2`$ shows that the second factor of $`\nu`$ has mass one, so the product measure $`\nu`$ has mass one. By part 5 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), the quotient measure $`\mu_V`$ is finite. Hence the product measure $`\nu\otimes\mu_V`$ is finite, and the uniform bound $`|K_g(q,h)|\le\max(D,0)`$ gives integrability of $`K_g`$ on $`Q\times G_V`$. By the definition of the [theta integral](../definitions/grh_theta_integral.md) and Fubini's theorem,

```math
\int_Q I_{a,b}(f;\mathsf n_A(q)g)\,d\nu(q)
=\int_{G_V}\left(\int_Q K_g(q,h)\,d\nu(q)\right)\,d\mu_V(h).
```

For each $`h`$, write $`F_h=\omega_{a,b}(g,h)f`$. The equality $`(\mathsf n_A(q)g,h)=(\mathsf n_A(q),1)(g,h)`$ in $`G_{W'}\times G_V`$ and [right translation of the theta kernel](grh_pair_theta_mul.md) give $`K_g(q,h)=\theta^{W',V}_{a,b}(F_h)(\mathsf n_A(q),1)`$. [The sum of the rational-vector contributions](grh_has_sum_const_term_at.md) applied to $`F_h`$ says that the family $`x\mapsto \mathrm{CT}_A(X_x,F_h)`$ has sum $`\int_Q\theta^{W',V}_{a,b}(F_h)(\mathsf n_A(q),1)\,d\nu(q)`$. This identifies the inner integral pointwise with the unordered sum in the statement. Substituting that identity into the integral over $`h`$ proves the formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/ConstantTerm.lean#L64-L70)

```lean
/-- If the theta kernel of f is `IsTargetBounded`, the constant term at g, along the isotropic line
of A, of its theta integral over [U(V)] is the integral over h of the sum over rational x of the
terms `constTermAt` of ω(g,h)f. -/
lemma integral_thetaIntegral_lineRadical {f} (h : IsTargetBounded _ V f) g : ∫ q,
  thetaIntegral _ V a b f (lineRadical A q * g) ∂radicalMeasure = ∫ h, ∑' x, constTermAt A
  (replicateCol _ x) (pairWeil _ V a b (g, h) f) ∂V.quotMeasure := h.elim fun _ ⟨_, h⟩ ↦ by
  choose _ k _ _ o e using exists_isCompact_rat_mul_radicalElt_mem A
  simpa [(hasSum_constTermAt A a b).tsum_eq, ← pairTheta_mul] using! integral_integral_swap
    (.of_bound (by fun_prop) _ (.of_forall fun _ ↦ (h ..).trans ((exists_mul_height_pow_le
    (k.image_auto (· * g)) _).choose_spec _ _ (o ..) ⟨_, e .., mul_assoc ..⟩)))
```
