---
type: lemma
title: "Scaling of quotient integrals under a surjective group homomorphism"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_subgroup_qms, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_integral_quotMeasure_push"
  module: "Lib.Adelic.QuotientMeasure.CocompactIntegrable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean"
  lines: "28-36"
  statement_hash: "2d5c038f6c78"
  proof_hash: "7e2d1b217b76"
---

## Statement

Let $`H`$ and $`G`$ be second-countable locally compact Hausdorff topological groups with their Borel σ-algebras. Let $`\nu`$ on $`H`$ and $`\mu`$ on $`G`$ be bi-invariant Haar measures. Let $`\Lambda\le H`$ and $`\Gamma\le G`$ be subgroups with discrete induced topologies, and let $`V`$ be a real normed vector space with its Borel σ-algebra. Suppose $`\pi:H\to G`$ is a continuous surjective group homomorphism with $`\pi(\Lambda)\subseteq\Gamma`$.

For a subgroup $`N`$ and ambient measure $`m`$ as above, write $`\beta_N m`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) on the ambient group obtained by weighting $`m`$ by a chosen measurable cutoff $`\beta_N`$ satisfying $`\sum_{n\in N}\beta_N(nx)=1`$ for every ambient point $`x`$. There exists $`c\in\mathbb R`$ such that every measurable $`F:G\to V`$ satisfying $`F(\gamma x)=F(x)`$ for every $`\gamma\in\Gamma`$ and $`x\in G`$ (that is, $`F`$ is left invariant under $`\Gamma`$) obeys

```math
\int_H F(\pi(r))\,d(\beta_\Lambda\nu)(r)
= c\cdot\int_G F(x)\,d(\beta_\Gamma\mu)(x).
```

The integrals are Bochner integrals with the convention that the integral is zero for nonintegrable functions and also when the target space $`V`$ is incomplete.

## Proof

Both subgroups are countable because they are discrete subspaces of second-countable spaces. Their counting measures are σ-finite and invariant under inversion. For $`(K,N)=(H,\Lambda)`$ or $`(G,\Gamma)`$, the discrete subgroup $`N`$ is closed in the Hausdorff group $`K`$. Its left action is proper: $`(n,x)\mapsto(nx,x)`$ is a homeomorphism onto the closed set $`\{(y,x):yx^{-1}\in N\}`$, with inverse $`(y,x)\mapsto(yx^{-1},x)`$. The action is continuous and jointly Borel measurable, and $`K`$ is $`\sigma`$-compact by local compactness and second countability. Counting measure on $`N`$ is nonzero, right invariant and finite on compact sets because compact subsets of $`N`$ are finite. Thus the [proper-action cutoff theorem and its discrete-subgroup specialization, parts 1 and 3](grh_adelic_cutoff_finite_volume_level.md), give a measurable cutoff $`\beta_N`$ with $`\sum_{n\in N}\beta_N(nx)=1`$ for every $`x\in K`$. The ambient Haar measures are σ-finite because the groups are second-countable and locally compact. In particular, $`\beta_\Lambda\nu`$ is s-finite, meaning a countable sum of finite measures. Indeed, partition $`H`$ into countably many sets of finite $`\nu`$-measure, and write the cutoff density as a sum of bounded nonnegative measurable functions by taking successive increments of its truncations at the nonnegative integers. On each piece of the partition, each increment gives a finite weighted measure. The sum of these measures is $`\beta_\Lambda\nu`$ by monotone convergence.

Let $`\kappa`$ be counting measure on $`\Gamma`$. Define $`U:H\times\Gamma\to G`$ by $`U(r,\delta)=\delta\pi(r)`$, and put $`\rho=U_*(\beta_\Lambda\nu\otimes\kappa)`$. The map $`U`$ is measurable by continuity of $`\pi`$ and multiplication. Products of s-finite measures and measurable pushforwards are s-finite, so $`\rho`$ is s-finite.

For a nonnegative extended-real-valued measurable function $`f`$ on $`G`$, set $`A_f(r)=\sum_{\delta\in\Gamma}f(\delta\pi(r))`$. This function is measurable by countability. For $`\lambda\in\Lambda`$, the inclusion $`\pi(\Lambda)\subseteq\Gamma`$ makes $`\delta\mapsto\delta\pi(\lambda)`$ a permutation of $`\Gamma`$. The homomorphism identity therefore gives

```math
A_f(\lambda r)=\sum_{\delta\in\Gamma}f(\delta\pi(\lambda)\pi(r))=A_f(r).
```

Fix $`g\in G`$ and choose $`b\in H`$ with $`\pi(b)=g`$. Write $`R_g(x)=xg`$. The pushforward formula and Tonelli's theorem give

```math
\int_G f\,d(R_g)_*\rho
=\int_H\sum_{\delta\in\Gamma}f(\delta\pi(r)g)\,d(\beta_\Lambda\nu)(r)
=\int_H A_f(rb)\,d(\beta_\Lambda\nu)(r).
```

By the definition of $`\beta_\Lambda\nu`$ and right invariance of $`\nu`$ under the change of variables $`s=rb`$ (so $`r=sb^{-1}`$),

```math
\int_H A_f(rb)\,d(\beta_\Lambda\nu)(r)
=\int_H A_f(rb)\,\beta_\Lambda(r)\,d\nu(r)
=\int_H A_f(s)\,\beta'(s)\,d\nu(s),
```

where $`\beta'(s)=\beta_\Lambda(sb^{-1})`$. The function $`\beta'\colon H\to[0,\infty]`$ is Borel measurable because right multiplication by $`b^{-1}`$ is continuous, and it is a $`\Lambda`$-cutoff because right multiplication commutes with the left action of $`\Lambda`$: for every $`s\in H`$,

```math
\sum_{\lambda\in\Lambda}\beta'(\lambda s)
=\sum_{\lambda\in\Lambda}\beta_\Lambda\bigl((\lambda s)b^{-1}\bigr)
=\sum_{\lambda\in\Lambda}\beta_\Lambda\bigl(\lambda(sb^{-1})\bigr)=1.
```

Reindexing by the bijection $`\lambda\mapsto\lambda^{-1}`$ of $`\Lambda`$ gives $`\sum_{\lambda\in\Lambda}\beta'(\lambda^{-1}t)=1`$ for every $`t\in H`$. Inserting $`1=\sum_{\lambda\in\Lambda}\beta_\Lambda(\lambda s)`$, applying Tonelli's theorem to the countable sum of nonnegative Borel functions, changing variables $`t=\lambda s`$ in each term by left invariance of $`\nu`$, using left $`\Lambda`$-invariance $`A_f(\lambda^{-1}t)=A_f(t)`$, and applying Tonelli's theorem again, we obtain

```math
\begin{aligned}
\int_H A_f(s)\,\beta'(s)\,d\nu(s)
&=\int_H \sum_{\lambda\in\Lambda} A_f(s)\,\beta'(s)\,\beta_\Lambda(\lambda s)\,d\nu(s)\\
&=\sum_{\lambda\in\Lambda}\int_H A_f(s)\,\beta'(s)\,\beta_\Lambda(\lambda s)\,d\nu(s)\\
&=\sum_{\lambda\in\Lambda}\int_H A_f(\lambda^{-1}t)\,\beta'(\lambda^{-1}t)\,\beta_\Lambda(t)\,d\nu(t)\\
&=\int_H A_f(t)\,\beta_\Lambda(t)\left(\sum_{\lambda\in\Lambda}\beta'(\lambda^{-1}t)\right)d\nu(t)\\
&=\int_H A_f(t)\,\beta_\Lambda(t)\,d\nu(t)
=\int_H A_f(t)\,d(\beta_\Lambda\nu)(t)
=\int_G f\,d\rho,
\end{aligned}
```

where the last equality follows from Tonelli's theorem and $`\rho=U_*(\beta_\Lambda\nu\otimes\kappa)`$. Testing with $`f=\mathbf{1}_E`$ for any Borel set $`E\subseteq G`$ yields $`((R_g)_*\rho)(E)=\rho(E)`$, so $`(R_g)_*\rho=\rho`$ for every $`g\in G`$.

To deduce that $`\rho=a\mu`$ for some $`a\in[0,\infty]`$, choose a compact neighborhood $`K\subseteq G`$ of the identity $`1\in G`$ and set $`C=K\cup K^{-1}`$. Since inversion is a homeomorphism and $`G`$ is Hausdorff, $`C`$ is a symmetric ($`C^{-1}=C`$) compact Borel neighborhood of $`1`$, so $`0<\mu(C)<\infty`$ because $`\mu`$ is a Haar measure. Define $`\varphi(w)=\mu(C)^{-1}\mathbf{1}_C(w)`$; then $`\varphi\colon G\to[0,\infty)`$ is Borel measurable, satisfies $`\varphi(w^{-1})=\varphi(w)`$ for all $`w\in G`$, and satisfies $`\int_G\varphi\,d\mu=1`$. Put $`a=\int_G\varphi(y)\,d\rho(y)\in[0,\infty]`$. For any Borel set $`E\subseteq G`$, multiplication and inversion are jointly Borel measurable on $`G\times G`$ by second countability, and both $`\mu`$ and $`\rho`$ are s-finite. Applying Tonelli's theorem in both orders to $`(x,y)\mapsto\varphi(y)\,\mathbf{1}_E(yx)`$ gives, on the one hand, by left invariance of $`\mu`$,

```math
\int_{G\times G}\varphi(y)\,\mathbf{1}_E(yx)\,d(\mu\otimes\rho)(x,y)
=\int_G\varphi(y)\left(\int_G\mathbf{1}_E(yx)\,d\mu(x)\right)d\rho(y)
=\int_G\varphi(y)\,\mu(E)\,d\rho(y)
=a\,\mu(E),
```

and on the other hand, by right invariance of $`\rho`$ under $`y\mapsto yx`$ (substituting $`z=yx`$, so $`y=zx^{-1}`$), Tonelli's theorem again, symmetry $`\varphi(zx^{-1})=\varphi(xz^{-1})`$, and right invariance of $`\mu`$,

```math
\begin{aligned}
\int_{G\times G}\varphi(y)\,\mathbf{1}_E(yx)\,d(\mu\otimes\rho)(x,y)
&=\int_G\left(\int_G\varphi(y)\,\mathbf{1}_E(yx)\,d\rho(y)\right)d\mu(x)\\
&=\int_G\left(\int_G\varphi(zx^{-1})\,\mathbf{1}_E(z)\,d\rho(z)\right)d\mu(x)\\
&=\int_G\mathbf{1}_E(z)\left(\int_G\varphi(zx^{-1})\,d\mu(x)\right)d\rho(z)\\
&=\int_G\mathbf{1}_E(z)\left(\int_G\varphi(xz^{-1})\,d\mu(x)\right)d\rho(z)
=\int_G\mathbf{1}_E(z)\,d\rho(z)
=\rho(E).
\end{aligned}
```

Hence $`\rho(E)=a\,\mu(E)`$ for every Borel set $`E\subseteq G`$, so $`\rho=a\mu`$.

Set $`c=a_{\mathbb R}\in\mathbb R`$ using item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), so $`c=a`$ when $`a<\infty`$ and $`c=0`$ when $`a=\infty`$. This scalar $`c`$ is chosen independently of $`F`$. Now fix a measurable left $`\Gamma`$-invariant function $`F\colon G\to V`$.

If $`V`$ is not complete, then by the incomplete-target branch of the Bochner integral convention stated above, both $`\int_H F(\pi(r))\,d(\beta_\Lambda\nu)(r)`$ and $`\int_G F(x)\,d(\beta_\Gamma\mu)(x)`$ are $`0`$, so the desired equality holds trivially ($`0=c\cdot 0`$). Assume therefore that $`V`$ is complete.

We first show that $`F`$ under $`\beta_\Gamma\rho`$ and $`F\circ\pi`$ under $`\beta_\Lambda\nu`$ have the same Borel distribution on $`V`$. Let $`B\subseteq V`$ be any Borel set. Because $`F`$ and $`\beta_\Gamma`$ are Borel measurable, $`x\mapsto\mathbf{1}_B(F(x))\,\beta_\Gamma(x)`$ is nonnegative and Borel measurable on $`G`$. By the definition of $`\beta_\Gamma\rho`$, the pushforward formula for $`\rho=U_*(\beta_\Lambda\nu\otimes\kappa)`$, Tonelli's theorem for the s-finite measures $`\beta_\Lambda\nu`$ and $`\kappa`$, left $`\Gamma`$-invariance of $`F`$ (which gives $`F(\delta\pi(r))=F(\pi(r))`$ for all $`\delta\in\Gamma`$), and the cutoff identity $`\sum_{\delta\in\Gamma}\beta_\Gamma(\delta\pi(r))=1`$,

```math
\begin{aligned}
(\beta_\Gamma\rho)\bigl(F^{-1}(B)\bigr)
&=\int_G \mathbf{1}_B(F(x))\,\beta_\Gamma(x)\,d\rho(x)\\
&=\int_{H\times\Gamma}\mathbf{1}_B\bigl(F(\delta\pi(r))\bigr)\,\beta_\Gamma\bigl(\delta\pi(r)\bigr)\,d(\beta_\Lambda\nu\otimes\kappa)(r,\delta)\\
&=\int_H \sum_{\delta\in\Gamma}\mathbf{1}_B\bigl(F(\delta\pi(r))\bigr)\,\beta_\Gamma\bigl(\delta\pi(r)\bigr)\,d(\beta_\Lambda\nu)(r)\\
&=\int_H \mathbf{1}_B\bigl(F(\pi(r))\bigr)\left(\sum_{\delta\in\Gamma}\beta_\Gamma\bigl(\delta\pi(r)\bigr)\right)d(\beta_\Lambda\nu)(r)\\
&=\int_H \mathbf{1}_B\bigl(F(\pi(r))\bigr)\,d(\beta_\Lambda\nu)(r)
=(\beta_\Lambda\nu)\bigl((F\circ\pi)^{-1}(B)\bigr).
\end{aligned}
```

Thus $`F`$ under $`\beta_\Gamma\rho`$ and $`F\circ\pi`$ under $`\beta_\Lambda\nu`$ induce the same Borel pushforward measure $`\lambda_F`$ on $`V`$. Since $`V`$ is complete and $`F`$ and $`F\circ\pi`$ are Borel measurable, a Borel measurable $`V`$-valued map is a.e. strongly measurable if and only if it maps a full-measure set into some closed separable subspace $`V_0\subseteq V`$. Because every closed subspace $`V_0`$ has Borel complement $`V\setminus V_0`$, we have $`(\beta_\Lambda\nu)((F\circ\pi)^{-1}(V\setminus V_0))=\lambda_F(V\setminus V_0)=(\beta_\Gamma\rho)(F^{-1}(V\setminus V_0))`$, so $`F\circ\pi`$ is $`(\beta_\Lambda\nu)`$-a.e. strongly measurable if and only if $`F`$ is $`(\beta_\Gamma\rho)`$-a.e. strongly measurable. Moreover, continuity of the norm gives

```math
\int_H\|F(\pi(r))\|\,d(\beta_\Lambda\nu)(r)
=\int_V\|v\|\,d\lambda_F(v)
=\int_G\|F(x)\|\,d(\beta_\Gamma\rho)(x).
```

Hence $`F\circ\pi`$ is $`(\beta_\Lambda\nu)`$-integrable if and only if $`F`$ is $`(\beta_\Gamma\rho)`$-integrable. If neither is integrable, both Bochner integrals vanish by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). If both are integrable, then the identity map on $`V`$ is $`\lambda_F`$-integrable and both Bochner integrals equal $`\int_V v\,d\lambda_F(v)`$ by the change-of-variables formula for pushforward measures (approximating $`\mathbf{1}_{V_0}\,\mathrm{id}_V`$ in $`L^1(\lambda_F;V)`$ by Borel simple functions). In either case,

```math
\int_H F(\pi(r))\,d(\beta_\Lambda\nu)(r)
=\int_G F(x)\,d(\beta_\Gamma\rho)(x).
```

The chosen cutoff $`\beta_\Gamma`$ depends only on the action of $`\Gamma`$ on $`G`$ and its counting measure, not on the ambient measure. Since $`\rho=a\mu`$, every Borel set $`E\subseteq G`$ satisfies

```math
(\beta_\Gamma\rho)(E)
=\int_E \beta_\Gamma(x)\,d(a\mu)(x)
=a\int_E \beta_\Gamma(x)\,d\mu(x)
=a\,(\beta_\Gamma\mu)(E),
```

where the second equality holds for every $`a\in[0,\infty]`$ (using $`0\cdot\infty=0`$: at $`a=\infty`$, both sides are $`0`$ if $`\beta_\Gamma=0`$ $`\mu`$-a.e. on $`E`$ and $`\infty`$ otherwise). Thus $`\beta_\Gamma\rho=a\,(\beta_\Gamma\mu)`$. Write $`\theta=\beta_\Gamma\mu`$. We verify that $`\int_G F\,d(a\theta)=c\cdot\int_G F\,d\theta`$ in all three cases. If $`a=0`$, then $`a\theta=0`$ and $`c=0`$, so both sides equal $`0`$. If $`0< a<\infty`$, then $`c=a>0`$; the measures $`a\theta`$ and $`\theta`$ have the same null sets and satisfy $`\int_G\|F\|\,d(a\theta)=a\int_G\|F\|\,d\theta`$, so $`F`$ is $`(a\theta)`$-integrable if and only if $`F`$ is $`\theta`$-integrable. If $`F`$ is not $`\theta`$-integrable, both Bochner integrals are $`0`$ by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), whereas if $`F`$ is $`\theta`$-integrable, scaling the measure scales the Bochner integral by $`a=c`$. Finally, if $`a=\infty`$, then $`c=0`$ by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), so the right-hand side is $`0`$. On the left-hand side, if $`F`$ is not $`(\infty\cdot\theta)`$-integrable, then $`\int_G F\,d(\infty\cdot\theta)=0`$ by item 16. If $`F`$ is $`(\infty\cdot\theta)`$-integrable, then $`\int_G\|F\|\,d(\infty\cdot\theta)<\infty`$, so for every integer $`n\ge 1`$,

```math
\frac{1}{n}\,(\infty\cdot\theta)\bigl(\{x\in G:\|F(x)\|\ge 1/n\}\bigr)\le\int_G\|F\|\,d(\infty\cdot\theta)<\infty.
```

Thus $`(\infty\cdot\theta)(\{x\in G:\|F(x)\|\ge 1/n\})`$ is finite and hence $`0`$ (as $`\infty\cdot\theta`$ takes values in $`\{0,\infty\}`$). Taking the countable union over $`n\ge 1`$ shows that $`F=0`$ almost everywhere with respect to $`\infty\cdot\theta`$, whence $`\int_G F\,d(\infty\cdot\theta)=0`$.

Combining these identities yields

```math
\int_H F(\pi(r))\,d(\beta_\Lambda\nu)(r)
=\int_G F(x)\,d(a\theta)(x)
=c\cdot\int_G F(x)\,d(\beta_\Gamma\mu)(x).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean#L28-L36)

```lean
/-- Let π : H → G be a continuous surjective homomorphism of locally compact groups with
bi-invariant Haar measures, Λ ⊂ H, Γ ⊂ G discrete, π(Λ) ⊂ Γ. Some real c gives ∫_{Λ\H} F∘π =
c ∫_{Γ\G} F for all measurable left Γ-invariant F. -/
lemma exists_integral_quotMeasure_push [μ.IsMulRightInvariant] [ν.IsMulRightInvariant] {π : H →* G}
    (hπ : Continuous π) (hs : Surjective π) (hΛ : Λ ≤ Γ.comap π) : ∃ c :
    ℝ, ∀ F, Measurable F → Γ.FixesLeft F → ∫ r, F (π r) ∂Λ.qms ν = (c • (Γ.qms μ)[F] : V) :=
    (exists_eq_smul_haar μ ⟨hs.forall.2 fun a ↦ ext_of_lintegral _ fun f _ ↦ by
    simp (disch := fun_prop) [lintegral_map, lintegral_prod, subgroup_smul_def]
    exact .trans (by grind) (identDistrib_orbitMeasure_mul_right a fun ⟨δ, h⟩ r ↦ .trans
      (by simp [map_mul]) (Equiv.tsum_eq (.mulRight ⟨_, hΛ h⟩) _)).lintegral_eq⟩).imp'
  (·.toReal) fun _ e F hF _ ↦ (identDistrib_orbitMeasure_of_unfold (.id (@count Γ _)) ⟨by fun_prop,
  e⟩ hF (by fun_prop) (by simpa)).integral_eq.symm.trans (by simp)
```
