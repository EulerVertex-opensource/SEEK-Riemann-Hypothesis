---
type: lemma
title: "Adelic mass near a quadric reduces to the places of T"
status: draft
source:
  kind: note
depends_on: [lib_integral_finite_adeles_compact_open, lib_fubini_tonelli]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_integral_place, grh_integral_place_r, grh_ideal_zeta, grh_volud4]
tags: [lean, adelic-mass, draft-proof-at-import]
formal:
  system: lean4
  decl: "IntegralPlace.mass_near_quadric_off_places_le"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "330-365"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md), and let $`\kappa`$ be a finite index set with $`k=|\kappa|`$. Write $`\mathbb A_{E,f}`$ for the finite adeles with the Haar measure giving $`\widehat{\mathcal O}_E`$ the [volume](../definitions/grh_volud4.md) $`\mathrm{vol}_{\widehat{\mathcal O}}(E)=2^{r_2}/\sqrt{|D_E|}`$ (product measure on $`\mathbb A_{E,f}^\kappa`$), $`\psi_f`$ for the standard additive character of $`\mathbb A_{E,f}`$, and $`\mathbb A^+=\{z:\bar z=z\}`$ with the Haar measure for which $`\{z\in\mathbb A^+:\psi_f(zx)=1\ \forall x\in\widehat{\mathcal O}_E\}`$ has measure $`1`$. For $`s\in\mathbb A_{E,f}`$ put $`C_s=\{z\in\mathbb A^+:\psi_f(szx)=1\text{ for all }x\in\widehat{\mathcal O}_E\}`$.

Let $`T`$ be a finite set of finite places of $`E`$ stable under conjugation, $`A=\prod_{w\in T}E_w`$ with an [integral place structure](../definitions/grh_integral_place.md) $`P`$, with [distinguished subring](../definitions/grh_integral_place_r.md) $`R`$, skew unit $`\delta`$ and Haar measure $`\mathrm{vol}_{A^-}`$ on the skew elements $`A^-`$, and Haar measure $`\mathrm{vol}_A`$ (product measure on $`A^\kappa`$). Let $`a\mapsto a_T`$ be the evaluation $`\mathbb A_{E,f}\to A`$ at the places of $`T`$, let $`\hat a\in\mathbb A_{E,f}`$ be the extension by zero of $`a\in A`$, and let $`\mathbb A_{E,f}^{\mathrm{int},T}`$ be the ring of finite adeles integral at every place outside $`T`$.

Let $`s,m,\beta\in\mathbb A_{E,f}`$ with $`sm=1`$, $`\bar\beta=\beta`$ and $`\mathrm{vol}(C_s)<\infty`$, and let $`\mu\in\mathbb N`$ with $`\zeta_{\widehat{\mathcal O}_E}(\mu)\le 2`$ (the [ideal zeta sum](../definitions/grh_ideal_zeta.md)) and $`2(\mu+1)\le k`$. Then there is $`v\in[0,\infty)`$ such that

```math
\mathrm{vol}(C_s)\,\Bigl(\mathrm{vol}_{A^-}\{\Gamma\in A^-:\ m_T\,\delta^{-1}\Gamma\in R\}\cdot v\Bigr)\le\zeta_{\widehat{\mathcal O}_E}(\mu)\,\mathrm{vol}_{\widehat{\mathcal O}}(E)^{k},
```

and for every $`a\in A`$ and every measurable $`f\colon A^\kappa\to[0,\infty]`$,

```math
\int_{\{x\in\mathbb A_{E,f}^\kappa:\ m(x^{\mathrm H}x-(\beta+\hat a))\in\widehat{\mathcal O}_E\}}\mathbf 1\bigl[x\in(\mathbb A_{E,f}^{\mathrm{int},T})^\kappa\bigr]\,f(x_T)\,dx
=v\int_{\{y\in A^\kappa:\ m_T(y^{\mathrm H}y-(\beta_T+a))\in R\}}f(y)\,dy .
```

## Proof

Put $`O=\widehat{\mathcal O}_E`$, $`V=\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ and $`k=|\kappa|`$. We have $`0< V<\infty`$. The subring $`O`$ is compact, open and conjugation invariant, by the [compact-open description of the integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md). All product integration below uses [Fubini's theorem](../library/folland_real_analysis/assets/lib_fubini_tonelli.md) for bounded functions on compact domains. The corresponding product identity for nonnegative extended-valued functions follows first for rectangle indicators, then for nonnegative simple functions, and finally by monotone convergence; we use that identity below as well.

We first establish the lattice and measure normalizations needed when $`s`$ is an arbitrary finite adele. The identity $`sm=1`$ says that $`s`$ is a unit with inverse $`m`$. In particular every component of $`s`$ is nonzero; outside finitely many places both $`s`$ and $`m`$ are integral, so $`s`$ is a local integral unit there. Thus $`sO`$ is a compact open fractional ideal. This also rules out the zero scalar. No assertion that $`s`$ is a natural scalar is needed.

Let $`F=E^+`$, and identify the fixed subring $`Z=\mathbb A_{E,f}^+`$ with $`\mathbb A_{F,f}`$. Write $`O_F=O\cap Z`$. The Weil datum supplies

```math
t=\frac{1-j^{-1}}2\in O,\qquad t+\bar t=1.
\qquad\text{(1)}
```

Here $`j\ne0`$ follows from its positive imaginary part, and integrality is one of the stated Weil conditions. We use $`t`$ for this particular algebraic integer; it need not equal the local place structure's chosen trace-one element. The additive trace map is $`\mathrm{Tr}(u)=u+\bar u`$. Equation (1) implies $`\mathrm{Tr}(O)=O_F`$: the inclusion into $`O_F`$ is immediate and $`r=\mathrm{Tr}(tr)`$ for $`r\in O_F`$ proves surjectivity.

Let $`\lambda`$ be Haar measure on $`Z`$ normalized by $`\lambda(O_F)=1`$, and write $`\nu`$ for the measure on $`Z`$ in the statement. The relevant character pairing on two copies of $`Z`$ is

```math
B(z,r)=\psi_f(zr/2)=\psi_{F,f}(zr).
\qquad\text{(2)}
```

The second equality follows from the local trace formula: $`\mathrm{Tr}_{E/F}(zr/2)=zr`$. Also, for every $`u\in\mathbb A_{E,f}`$ and $`z\in Z`$,

```math
\psi_f(zu)=B(z,u+\bar u).
\qquad\text{(3)}
```

These are equalities of traces before applying the characters and remain valid at primes above $`2`$.

For a compact open fractional $`O_F`$-ideal $`J\subset Z`$, set

```math
J^\perp=\{z\in Z:B(z,r)=1\text{ for all }r\in J\}.
```

The measures just chosen satisfy

```math
\nu(J^\perp)\lambda(J)=1.
\qquad\text{(4)}
```

For completeness, this identity can be checked one place at a time, without a Fourier inversion theorem. At a finite place $`v`$ of $`F`$ write $`O_v`$ for its integers, $`q_v`$ for its residue cardinality and $`\pi_v`$ for a uniformizer. The annihilator $`D_v`$ of $`O_v`$ for the local pairing (2) is a fractional ideal: it is an $`O_v`$-submodule; continuity gives a neighborhood contained in it; and the nontrivial local trace character prevents it from being all of $`F_v`$. Thus $`D_v=\pi_v^{c_v}O_v`$ for an integer $`c_v`$. The annihilator of $`\pi_v^{a_v}O_v`$ is $`\pi_v^{-a_v}D_v`$. Normalize the parameter measure by $`\nu_v(D_v)=1`$ and the argument measure by $`\lambda_v(O_v)=1`$. Multiplication by $`\pi_v`$ scales either additive Haar measure by $`q_v^{-1}`$, as follows from the $`q_v`$ cosets of $`\pi_vO_v`$ in $`O_v`$. Consequently these two volumes are $`q_v^{a_v}`$ and $`q_v^{-a_v}`$. Multiplying gives (4). Only finitely many exponents $`a_v`$ are nonzero. The restricted product parameter measure has the prescribed normalization: by (3) and $`\mathrm{Tr}(O)=O_F`$, the set $`C_1`$ is precisely $`O_F^\perp=\prod_vD_v`$, of measure $`1`$. Haar uniqueness therefore identifies this product parameter measure with $`\nu`$.

Apply this discussion to

```math
J=\mathrm{Tr}(sO),\qquad L=sO\cap Z.
\qquad\text{(5)}
```

Both are compact open fractional $`O_F`$-ideals. Indeed, placewise $`sO`$ is a full lattice in the quadratic field or split quadratic algebra over $`F_v`$; its trace image and intersection with $`F_v`$ are nonzero compact open $`O_v`$-submodules, hence fractional ideals. Away from finitely many places they equal $`O_v`$, by (1). Moreover

```math
L\subset J,
\qquad r\in L\Longrightarrow r=\mathrm{Tr}(tr)\in\mathrm{Tr}(sO).
\qquad\text{(6)}
```

The last implication uses $`t\in O`$ and $`r\in sO`$. Equation (3) identifies the set $`C_s`$ in the statement exactly with $`J^\perp`$. In particular all its local factors are compact and have strictly positive finite measure.

Let $`S`$ be the set of places of $`F`$ below $`T`$. Because $`T`$ is conjugation stable, it consists of all the places above $`S`$. A subscript $`T`$ below means the factors over $`S`$, and $`U`$ means all the complementary factors. Characters on either set of factors are evaluated by extension by zero to the other factors. Thus $`Z=Z_T\times Z_U`$, $`J=J_T\times J_U`$, $`L=L_T\times L_U`$ and

```math
\mathrm{vol}(C_s)
=\frac1{\lambda_T(J_T)\lambda_U(J_U)}.
\qquad\text{(7)}
```

The restrictions of $`\lambda`$ give $`O_{F,T}`$ and $`O_{F,U}`$ volume $`1`$; the corresponding parameter measures give their annihilators volume $`1`$.

We check explicitly that the distinguished ring $`R`$ is the product of the local integer rings, even if its abstract semilocal description is used. For a coordinate idempotent $`a`$ of $`A`$, put $`b=1-a`$. The valuation-pair axiom supplies an idempotent $`e\in R`$ such that $`Ra+Rb\subset Rg`$, where $`g=a-e(a-b)`$. Since $`1=a+b\in Ra+Rb`$, every coordinate of $`g`$ is nonzero. On the support of $`a`$, this forces $`e=0`$, and on its complement it forces $`e=1`$; hence $`e=b`$. Thus $`a,b\in R`$, so $`R=\prod_{w\in T}R_w`$ for compact open subrings $`R_w\subset E_w`$. The same axiom in one coordinate says that for each nonzero $`x\in E_w`$, either $`x\in R_w`$ or $`x^{-1}\in R_w`$: apply it to $`x`$ and $`1`$, and note that an idempotent in a field is $`0`$ or $`1`$. Thus $`R_w`$ is a valuation ring.

Compactness implies $`R_w\subset\mathcal O_w`$, since the powers of any element of absolute value greater than $`1`$ would be unbounded. On the other hand, closedness and the identity element imply $`\mathbb Z_p\subset R_w`$ for $`w\mid p`$, and every element of $`\mathcal O_w`$ is integral over $`\mathbb Z_p`$. A valuation ring is integrally closed: if $`x`$ were integral but outside it, $`y=x^{-1}`$ would belong to the ring as a nonunit, while multiplying a monic equation of degree $`n`$ for $`x`$ by $`y^n`$ would give $`1\in yR_w`$, a contradiction. Consequently $`\mathcal O_w\subset R_w`$, proving $`R=\prod_{w\in T}\mathcal O_w`$. The argument is vacuous for empty $`T`$. By the [integral place](../definitions/grh_integral_place.md) axioms, the additive Haar volume of this same $`R`$ is $`1`$, and $`\delta,\delta^{-1}\in R`$. Multiplication by $`\delta`$ identifies $`Z_T=A^+`$ with $`A^-`$. It carries $`O_{F,T}=R\cap A^+`$ onto $`R\cap A^-`$: both inclusions follow from $`\delta,\delta^{-1}\in R`$, and skewness follows from $`\bar\delta=-\delta`$. Therefore the pushforward of $`\lambda_T`$ is exactly $`\mathrm{vol}_{A^-}`$, since both give $`R\cap A^-`$ measure $`1`$. In particular, let $`K`$ denote the set in the volume factor of the first inequality. Then

```math
\begin{aligned}
K&=\{\Gamma\in A^-:m_T\delta^{-1}\Gamma\in R\},\\
\mathrm{vol}_{A^-}(K)
&=\lambda_T\{r\in Z_T:r\in s_TR\}
=\lambda_T(L_T)
\le\lambda_T(J_T).
\end{aligned}
\qquad\text{(8)}
```

This proves the required fixed/skew normalization directly and does not impose a compatibility condition on the local additive character of $`P`$.

We next obtain the Gaussian estimate we shall need. We give the argument directly, adapting the proof of [Integrated hermitian Gauss sums are bounded by an ideal zeta value](./grh_lintegral_gauss_sum_le_ideal_zeta.md). Let $`P_O`$ be additive Haar probability on $`O^\kappa`$, and define

```math
Q(w)=\sum_{i\in\kappa}\bar w_iw_i,
\qquad g(z)=\int_{O^\kappa}\psi_f(zQ(w)/2)\,dP_O(w)
\quad(z\in Z).
```

For $`z\in Z`$, let

```math
I_z=\{u\in O:\psi_f(zux)=1\text{ for every }x\in O\},
\qquad q_z=|O/I_z|.
```

This is an ideal of finite index. To see finiteness, choose a nonzero integer $`N`$ with $`Nz\in O`$. Since $`\psi_f`$ is trivial on $`O`$, we have $`NO\subset I_z`$. The subgroup $`NO`$ is open and compact, so has finite index in $`O`$. In particular $`q_z\ge1`$, and Haar probability gives $`I_z`$ measure $`q_z^{-1}`$.

Translate one integration variable by $`u`$ in the product expression for $`|g(z)|^2`$. Expanding $`Q(v+u)-Q(v)`$ and using (3) for its cross term yields

```math
|g(z)|^2
=\int_{O^\kappa}\int_{O^\kappa}
\psi_f(zQ(u)/2)
\psi_f\!\left(z\sum_i\bar v_i u_i\right)
\,dP_O(v)\,dP_O(u).
```

For fixed $`u`$, the inner character integral is $`1`$ when every $`u_i\in I_z`$ and $`0`$ otherwise. Indeed translating a nontrivial character integral by a point where its value differs from $`1`$ forces that integral to vanish; conjugation maps $`O`$ onto itself. Thus

```math
|g(z)|\le q_z^{-k/2}.
\qquad\text{(9)}
```

For a finite-index ideal $`I\subset O`$ with $`q_I=|O/I|`$, the set of parameters with $`I_z=I`$ has measure at most $`q_I`$. Here is the complete counting argument. Such a parameter defines a character $`x\mapsto\psi_f(zx)`$ of $`O/I`$. Two parameters define the same character precisely when they differ by $`C_1`$. A finite abelian group with $`q_I`$ elements has at most $`q_I`$ characters: their value vectors are pairwise orthogonal nonzero vectors in the space of all complex functions on that group, and orthogonality follows by translating a finite character sum. Also $`I_{z+c}=I_z`$ for $`c\in C_1`$. Consequently the stratum $`\{z:I_z=I\}`$ is a union of at most $`q_I`$ cosets of $`C_1`$, each of measure $`1`$; it is measurable and has measure at most $`q_I`$.

There are only countably many finite-index ideals: each contributes the strictly positive term $`q_I^{-\mu}`$ to the finite sum $`\zeta_O(\mu)\le2`$, and a summable family of strictly positive numbers has countable support. The strata therefore form a countable measurable partition of $`Z`$. The function $`g`$ is measurable (indeed continuous), by dominated convergence on its compact integration domain. Using (9), $`k\ge2(\mu+1)`$, and $`q_I\ge1`$ gives

```math
\int_Z|g(z)|\,d\nu(z)
\le\sum_I q_I^{1-k/2}
\le\sum_I q_I^{-\mu}
=\zeta_O(\mu).
\qquad\text{(10)}
```

Thus both the dimension requirement and the stated zeta hypothesis have been used explicitly; no local density or Euler product estimate is being left as an extra premise.

Split $`O^\kappa=R^\kappa\times O_U^\kappa`$, give both factors Haar probability, and write $`g_T,g_U`$ for the corresponding Gaussian integrals. Fubini and the factorization of the finite additive character give $`g(z)=g_T(z_T)g_U(z_U)`$. Let $`D_T=O_{F,T}^\perp`$, whose parameter measure is $`1`$. For $`z_T\in D_T`$ and $`y\in R^\kappa`$, $`Q(y)\in O_{F,T}`$, so (2) gives $`\psi_f(z_TQ(y)/2)=1`$ and $`g_T(z_T)=1`$. Restricting (10) to $`D_T\times Z_U`$, and using nonnegative product integration, now proves

```math
\int_{Z_U}|g_U(z)|\,d\nu_U(z)\le\zeta_O(\mu).
\qquad\text{(11)}
```

Define the measurable outside event and its probability by

```math
B_U=\{u\in O_U^\kappa:m_U(Q(u)-\beta_U)\in O_U\},
\qquad p=P_U(B_U)\in[0,1].
\qquad\text{(12)}
```

Here $`P_U`$ is Haar probability on $`O_U^\kappa`$. Since $`\beta`$ and $`Q(u)`$ are fixed under conjugation, the event in (12) is exactly $`Q(u)-\beta_U\in L_U`$. By (6) this implies $`Q(u)-\beta_U\in J_U`$. Put $`C_U=J_U^\perp`$, so $`\nu_U(C_U)=\lambda_U(J_U)^{-1}`$. Character orthogonality on this compact group gives, for $`r\in Z_U`$,

```math
\mathbf1_{J_U}(r)
=\lambda_U(J_U)\int_{C_U}B(z,r)\,d\nu_U(z).
\qquad\text{(13)}
```

To justify the exact support in (13), the annihilator of $`J_U^\perp`$ is $`J_U`$: locally this is the same uniformizer computation used in (4), applied twice. A nontrivial character has integral zero by translation, while a trivial one integrates to the volume of $`C_U`$. All integrands in applying (13) are bounded on compact domains, so Fubini applies. Taking absolute values after this application and then using (11), we obtain

```math
\begin{aligned}
p
&\le P_U\{u:Q(u)-\beta_U\in J_U\}\\
&=\lambda_U(J_U)
\left|\int_{C_U}\psi_f(-z\beta_U/2)g_U(z)\,d\nu_U(z)\right|\\
&\le\lambda_U(J_U)\int_{C_U}|g_U(z)|\,d\nu_U(z)
\le\lambda_U(J_U)\zeta_O(\mu).
\end{aligned}
\qquad\text{(14)}
```

The absolute value on the second line changes nothing, because (13) identifies that integral, after multiplying by the positive factor, with a nonnegative probability.

Finally put

```math
v=V^k p.
\qquad\text{(15)}
```

This is a finite nonnegative real, bounded by $`V^k`$, and depends only on the fixed data $`s,m,\beta,T`$ and $`\kappa`$. Equations (7), (8), and (14) give

```math
\begin{aligned}
\mathrm{vol}(C_s)\,\mathrm{vol}_{A^-}(K)\,v
&=V^kp\,\frac{\lambda_T(L_T)}{\lambda_T(J_T)\lambda_U(J_U)}\\
&\le V^k\,\frac{p}{\lambda_U(J_U)}
\le\zeta_O(\mu)V^k,
\end{aligned}
```

with division only by strictly positive finite lattice volumes. This is the stated estimate with exactly its three measure constants.

It remains to prove the integral identity for every $`a`$ and $`f`$. Set $`D=(\mathbb A_{E,f}^{\mathrm{int},T})^\kappa`$. Evaluation at $`T`$ and restriction to its complement identify $`D`$ with $`A^\kappa\times O_U^\kappa`$ as a locally compact additive group. The ambient Haar measure restricted to this open subgroup becomes

```math
V^k\,dy\,dP_U(u).
\qquad\text{(16)}
```

Indeed both measures are Haar measures on this group, and on the compact open subgroup $`O^\kappa=R^\kappa\times O_U^\kappa`$ the first has mass $`V^k`$, whereas $`dy\,dP_U`$ has mass $`1`$. Haar uniqueness proves (16), including the normalizing constant.

For any $`a\in A`$, the extension $`\hat a`$ is zero off $`T`$. The domain condition in the left-hand integral of the statement, restricted to $`D`$, therefore separates exactly into $`u\in B_U`$ and

```math
y\in B_T(a):=\{y\in A^\kappa:m_T(Q(y)-(\beta_T+a))\in R\}.
```

Both sets are measurable as preimages of compact open subrings under continuous maps. Under the product identification, $`x_T=y`$. The indicator in the stated integral first restricts integration to the open subgroup $`D`$. Hence (16) and nonnegative product integration give, for every measurable $`f:A^\kappa\to[0,\infty]`$,

```math
\begin{aligned}
\int_{\{x:m(Q(x)-(\beta+\hat a))\in O\}}
\mathbf1_D(x)f(x_T)\,dx
&=V^k\int_{O_U^\kappa}\int_{A^\kappa}
\mathbf1_{B_U}(u)\mathbf1_{B_T(a)}(y)f(y)\,dy\,dP_U(u)\\
&=V^kp\int_{B_T(a)}f(y)\,dy
=v\int_{B_T(a)}f(y)\,dy.
\end{aligned}
```

This calculation is in $`[0,\infty]`$ throughout. It requires no integrability of $`f`$ and includes $`f=\infty`$ on measurable sets, with the usual convention $`0\cdot\infty=0`$. In particular the same $`v`$ works simultaneously for every $`a`$ and every such $`f`$.

If $`T=\varnothing`$, the local rings $`A`$, $`A^+`$ and $`A^-`$ are singleton groups with normalized Haar mass $`1`$. The products over $`S`$ in (7)--(8) are empty products equal to $`1`$, $`D_T`$ is a singleton of mass $`1`$, and (16) is the normalization of Haar probability on $`O^\kappa`$. Thus every step, including the identity for arbitrary extended-valued $`f`$, remains valid. This completes the proof.

## Formalization

```lean
lemma IntegralPlace.mass_near_quadric_off_places_le {E} [Field E] [CMType E] [WeilData E] {m β :
  𝔸f E} [n : Fact (volume (SetLike.coe (codifferent E s)) < ∞)] (u : s * m = 1) (hβ : star β =
  β) {T} [Finset.StarStable T] [P : IntegralPlace (LocProd T)] (hμ : idealZeta (Ô E) μ ≤ 2)
  (hd : 2 * (μ + 1) ≤ card κ) : ∃ v ≠ ∞, volume (SetLike.coe (codifferent E s)) *
  (P.skewMeasure {Γ | evalPlaces T m * (skewUnit⁻¹.1 * Γ) ∈ R} * v) ≤ idealZeta (Ô E) μ * volÔ E ^
  card κ ∧ ∀ a f, Measurable f → ∫⁻ x in {x | m * (star x ⬝ᵥ x - (β + adeleOfLocal T a)) ∈ Ô E},
  (intVectors (integralOff T) κ).carrier.indicator (f <| evalPlaces T ∘ ·) x =
  v * ∫⁻ y in {y | evalPlaces T m * (star y ⬝ᵥ y - (evalPlaces T β + a)) ∈ R}, f y
```
