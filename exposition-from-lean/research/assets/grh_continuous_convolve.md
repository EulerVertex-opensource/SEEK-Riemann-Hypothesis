---
type: lemma
title: "Convolution of a bounded function with an integrable kernel is continuous"
status: draft
source:
  kind: note
depends_on: [lib_haar_measure_uniqueness]
uses_definitions: [grh_is_bounded_measurable]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsBoundedMeasurable.continuous_convolve"
  module: "Lib.DiscreteSeries.CuspKernel.BesselSchurBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/BesselSchurBound.lean"
  lines: "70-73"
---

## Statement

Let $`G`$ be a topological group that is locally compact and Polish, equipped with its Borel $`\sigma`$-algebra and a measure $`dg`$ that is a left Haar measure and is also right invariant. Let $`E`$ be a complex Hilbert space. Let $`F\colon G\to E`$ be [boundedly strongly measurable](../definitions/grh_is_bounded_measurable.md), and let $`x\colon G\to\mathbb C`$ be integrable for $`dg`$. Then the convolution

```math
(F*x)(y)=\int_G x(a^{-1})\,F(ya)\,da\qquad(y\in G)
```

is a continuous function $`G\to E`$. The integral is a Bochner integral, with value $`0`$ when the integrand is not integrable.

## Proof

Write $`\mu`$ for the measure $`dg`$, $`L^1=L^1(G,\mu;\mathbb C)`$, and $`\|\cdot\|_1`$ for its norm. For a function $`f`$ on $`G`$ and $`y\in G`$, put $`\check f(a)=f(a^{-1})`$ and $`(\lambda_yf)(b)=f(y^{-1}b)`$. Since $`G`$ is Polish it is Hausdorff and second countable. Being also locally compact, it is $`\sigma`$-compact. Group multiplication and inversion are continuous, hence Borel measurable.

**Step 1 (inversion invariance).** Every Borel measure on a second countable locally compact Hausdorff space that is finite on compact sets is regular (Rudin, *Real and Complex Analysis*, Thm. 2.18). So $`\mu`$ is a Radon measure. Define $`\tilde\mu(A)=\mu(A^{-1})`$ for Borel $`A`$, the image of $`\mu`$ under the homeomorphism $`a\mapsto a^{-1}`$. It is finite on compact sets, since $`K^{-1}`$ is compact, and positive on nonempty open sets, since $`U^{-1}`$ is open. By the same theorem it is regular. It is left invariant, because the right invariance of $`\mu`$ gives

```math
\tilde\mu(zA)=\mu(A^{-1}z^{-1})=\mu(A^{-1})=\tilde\mu(A)\qquad(z\in G).
```

So $`\tilde\mu`$ is a nonzero left invariant Radon measure. By [uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), $`\tilde\mu=c\mu`$ for some $`c>0`$. Pick a compact neighbourhood $`K`$ of $`1`$. Then $`L=K\cup K^{-1}`$ is compact, symmetric ($`L^{-1}=L`$), and contains a nonempty open set, so $`0<\mu(L)<\infty`$. From $`\tilde\mu(L)=\mu(L)`$ we get $`c=1`$. Hence $`\mu`$ is invariant under inversion. Consequently $`\check x`$ is a.e. strongly measurable (composition of an a.e. strongly measurable function with a measure-preserving measurable map) and $`\int|\check x|\,d\mu=\int|x|\,d\mu<\infty`$, so $`\check x\in L^1`$.

**Step 2 (continuity of left translation in $`L^1`$).** Let $`f\in L^1`$. For each $`y`$, the map $`b\mapsto y^{-1}b`$ is a measurable bijection with measurable inverse that preserves $`\mu`$ (left invariance). So $`\lambda_yf`$ is a.e. strongly measurable, and $`\|\lambda_yf\|_1=\|f\|_1`$. Functions that agree a.e. have translates that agree a.e., so $`\lambda_y`$ is a well-defined linear isometry of $`L^1`$. Moreover $`\lambda_y\lambda_z=\lambda_{yz}`$. We show that $`y\mapsto\lambda_yf`$ is continuous $`G\to L^1`$.

*Reduction to $`y\to1`$.* For $`y,y_0\in G`$ we have $`\|\lambda_yf-\lambda_{y_0}f\|_1=\|\lambda_{y_0}(\lambda_{y_0^{-1}y}f-f)\|_1=\|\lambda_{y_0^{-1}y}f-f\|_1`$. Since $`y\mapsto y_0^{-1}y`$ is continuous and sends $`y_0`$ to $`1`$, it suffices to show $`\|\lambda_gf-f\|_1\to0`$ as $`g\to1`$.

*Reduction to $`C_c(G)`$.* $`\mu`$ is a Radon measure on a locally compact Hausdorff space, so $`C_c(G)`$ is dense in $`L^1`$ (Rudin, *Real and Complex Analysis*, Thm. 3.14). Let $`\varepsilon>0`$ and choose $`\varphi\in C_c(G)`$ with $`\|f-\varphi\|_1<\varepsilon`$. Then

```math
\|\lambda_gf-f\|_1\le\|\lambda_g(f-\varphi)\|_1+\|\lambda_g\varphi-\varphi\|_1+\|\varphi-f\|_1<2\varepsilon+\|\lambda_g\varphi-\varphi\|_1 .
```

*The case $`\varphi\in C_c(G)`$.* Let $`S`$ be the (compact) support of $`\varphi`$ and $`V`$ a compact neighbourhood of $`1`$. Then $`VS\cup S`$ is compact, being the union of $`S`$ with the image of the compact set $`V\times S`$ under multiplication. So $`M=\mu(VS\cup S)<\infty`$. For $`g\in V`$, the function $`\lambda_g\varphi-\varphi`$ vanishes outside $`gS\cup S\subseteq VS\cup S`$. A compactly supported continuous function on a topological group is uniformly continuous, in the sense that $`\sup_b|\varphi(g^{-1}b)-\varphi(b)|\to0`$ as $`g\to1`$ (Folland, *A Course in Abstract Harmonic Analysis*, Prop. 2.6). So there is a neighbourhood $`U\subseteq V`$ of $`1`$ with $`\sup_b|\varphi(g^{-1}b)-\varphi(b)|<\varepsilon/(M+1)`$ for $`g\in U`$. For such $`g`$,

```math
\|\lambda_g\varphi-\varphi\|_1\le\frac{\varepsilon}{M+1}\,\mu(VS\cup S)<\varepsilon .
```

Hence $`\|\lambda_gf-f\|_1<3\varepsilon`$ for $`g\in U`$, which proves the claim.

**Step 3 (the pairing).** By the definition of [bounded strong measurability](../definitions/grh_is_bounded_measurable.md), $`F`$ is strongly measurable and there is $`C\in\mathbb R`$ with $`\|F(b)\|\le C`$ for all $`b`$. Since $`G`$ is nonempty, $`C\ge0`$. For $`f\in L^1`$ (any representative), the function $`b\mapsto f(b)F(b)`$ is a.e. strongly measurable, as a product of an a.e. strongly measurable scalar function and a strongly measurable vector function. Also $`\int\|f(b)F(b)\|\,db\le C\|f\|_1<\infty`$. So the Bochner integral

```math
B(f)=\int_G f(b)\,F(b)\,db\in E
```

exists, because $`E`$ is complete. Representatives that agree a.e. give integrands that agree a.e., hence the same integral, so $`B`$ is well defined on $`L^1`$. It is linear by linearity of the Bochner integral, and $`\|B(f)\|\le\int\|f(b)F(b)\|\,db\le C\|f\|_1`$. So $`B\colon L^1\to E`$ is a bounded, hence continuous, linear map.

**Step 4 (identification with the convolution).** Fix $`y\in G`$. By Step 1, $`\check x\in L^1`$. By definition,

```math
B(\lambda_y\check x)=\int_G\check x(y^{-1}b)\,F(b)\,db=\int_G x(b^{-1}y)\,F(b)\,db .
```

The map $`a\mapsto ya`$ is a measurable bijection of $`G`$ with measurable inverse $`b\mapsto y^{-1}b`$, and it preserves $`\mu`$ by left invariance. Hence $`\int_G h(ya)\,da=\int_G h(b)\,db`$ for every function $`h\colon G\to E`$, as Bochner integrals. Indeed $`h\circ(a\mapsto ya)`$ is integrable if and only if $`h`$ is, and then the integrals agree; otherwise both sides are $`0`$. With $`h(b)=x(b^{-1}y)F(b)`$ we get $`h(ya)=x(a^{-1}y^{-1}y)F(ya)=x(a^{-1})F(ya)`$. Therefore

```math
B(\lambda_y\check x)=\int_G x(a^{-1})\,F(ya)\,da=(F*x)(y).
```

**Step 5 (conclusion).** By Step 4, $`F*x=B\circ\Lambda`$, where $`\Lambda\colon G\to L^1`$, $`\Lambda(y)=\lambda_y\check x`$. Here $`\Lambda`$ is continuous by Step 2 (applied to $`f=\check x\in L^1`$), and $`B`$ is continuous by Step 3. Hence $`F*x\colon G\to E`$ is continuous. $`\blacksquare`$

## Formalization

```lean
lemma continuous_convolve : Continuous (convolve F x) := (by fun_prop : Continuous fun y ↦
    ((lsmul ℂ ℂ).lpPairing ..) (DomMulAct.mk y⁻¹ • hx.comp_inv.toL1) hF.memLp_top.toLp).congr
  fun y ↦ by erw [lpPairing_eq_integral, integral_congr_ae ((AEEqFun.coeFn_mk
  ..).smul hF.memLp_top.coeFn_toLp), ← integral_mul_left_eq_self _ y]; simp
```

Here `hF : IsBoundedMeasurable F` and `hx : Integrable x` are section variables, and `convolve F x y = ∫ a, x a⁻¹ • F (y * a)`.
