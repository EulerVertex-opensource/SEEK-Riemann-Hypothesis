---
type: definition
title: "The equal-rank theta integral ratio"
status: draft
depends_on: [grh_l_value_prod_int, grh_theta_large, grh_std_col_datum, grh_split_tame_char_chi, grh_weil_data, grh_space_2, grh_split_tame_char, grh_pair_theta, grh_space_quot_measure, grh_aut_char_l, grh_local_datum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "equalRankThetaRatio"
  module: "New.Exchange.LowRankIdentity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LowRankIdentity.lean"
  lines: "90-91"
  statement_hash: "8febaee027bc"
  proof_hash: "4669218bf6c4"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\tau_w`$ inducing each infinite place $`w`$, and equip $`E`$ with Weil data. These data require a primitive $`5040`$th root of unity in $`E`$ and include a splitting character $`\upsilon`$, an element $`j\in E`$, and a finite idele $`\alpha`$. The character $`\upsilon`$ is a continuous circle-valued idele class character satisfying $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. On ideles with integral-unit finite part it equals $`\prod_{w\mid\infty}x_w/|x_w|`$, and on the chosen local uniformizer idele at each conjugation-fixed finite place it equals $`-1`$. The element $`j`$ satisfies $`\bar j=-j`$, $`\mathrm{Im}\tau_w(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. The finite idele $`\alpha`$ satisfies the self-duality condition $`v_w((j\alpha\bar\alpha)_w)=\exp(\mathrm{mult}_w\mathfrak D_{E/\mathbb Q})`$ at each finite place, in the project's multiplicative valuation notation.

Let $`a`$ be a finite index set, $`t:a\to\{\pm1\}`$ a sign vector, and $`V`$ a Hermitian space with a chosen adelic point for $`(E,a,t)`$. Thus $`V`$ consists of a matrix $`J\in M_a(E)`$ and an adelic frame $`x\in\mathrm{GL}_a(\mathbb A_E)`$ with $`x^*Jx=\mathrm{diag}(t)`$ at each infinite place and $`x^*Jx=1`$ at the finite adeles, using the diagonal embedding of $`J`$. Put $`k=\lfloor |a|/2\rfloor`$.

Let $`\mu`$ be an integer-valued function on the infinite places, and let $`\mathfrak c`$ be split tame character data of weight $`\mu`$. Its fields give a continuous circle-valued character $`\nu`$ of the norm-one ideles trivial on rational norm-one points, a family of multiplicative residue-field characters $`\psi_w`$, and a nonempty finite set $`S`$ of finite places. They require $`\mu(w)>0`$ at every infinite place, $`\bar w\notin S`$ for every $`w\in S`$, and $`\psi_w\ne1`$ exactly when $`w\in S`$. The weight condition requires finite support for the nontrivial residue characters and gives $`\nu(u)=\prod_{w\mid\infty}u_w^{\mu(w)}\prod_{w\in S}\psi_w(u_w\bmod w)`$ whenever the finite part of $`u`$ is integral.

The input $`v`$ belongs to the archimedean vacuum model on $`\mathbb C^I`$, where $`I=\mathrm{Inf}(E)\times(a\times a)`$. Write $`D`$ for the diagonal matrix with entry $`t(i)t(j)`$ at $`(w,(i,j))`$, and use the measure $`dm=\pi^{-|I|}\,d\mathrm{Leb}`$ and the Gaussian $`e(z)=\exp(-\|z\|^2/2)`$. The model consists of the integrable functions $`v:\mathbb C^I\to\mathbb C`$ satisfying, for every $`z\in\mathbb C^I`$,

```math
v(z)=\int_{\mathbb C^I} v(y)\,\beta(y,z)\,e(z-y)\,dm(y),\qquad \beta(y,z)=\exp\bigl((z^*Dy-y^*Dz)/2\bigr).
```

Put $`F=\prod_{w\in S}E_w`$ and $`O=\prod_{w\in S}\mathcal O_{E_w}`$. On $`F^\times`$ define $`\chi(u)=\nu(u/\bar u)`$ by reading $`u`$ as an idele with components $`1`$ away from $`S`$, and extend $`\chi`$ by zero off $`F^\times`$. The finite datum on $`M_a(F)`$ is

```math
\Phi(Y)=\begin{cases}
\chi(\det Y)^{-1} & \text{if every entry of }Y\text{ lies in }O\text{ and }\det Y\in O^\times,\\
0 & \text{otherwise}.
\end{cases}
```

Let $`f`$ be the local datum for $`(V,V)`$ formed from $`v`$ and $`\Phi`$ ([Local datum in the adelic Weil model of a Hom space](grh_local_datum.md)): $`v`$ at infinity, and at the finite places the vector named by $`\Phi`$ read at the components at $`S`$. Its averaging and translates act at the places of $`S\cup\bar S`$, so at $`\bar S`$ it is coupled to the coordinates at $`S`$; it is the vacuum at every finite place outside $`S\cup\bar S`$. Set $`\eta=\nu^{-1}(\upsilon|_{U(1)})^k`$, where the restriction is to the norm-one ideles. Define $`\lambda(v)`$ to be the value at the identity of the theta integral for $`(V,V)`$, with $`\eta`$ in both character slots. Here $`\theta^{V,V}_{\eta,\eta}`$ is the theta kernel for the pair $`(V,V)`$ ([Definition A.261](grh_pair_theta.md)) with $`\eta`$ in both slots, $`G(E,t)=\prod_{w\mid\infty}U(\mathrm{diag}(t);\mathbb C)\times U(I_a;\mathbb A_{E,f})`$ is the framed adelic unitary group of $`V`$, and $`\mu_V`$ is the cutoff-weighted measure of [Definition A.155](grh_space_quot_measure.md) on $`G(E,t)`$: its Haar measure weighted by the cutoff for the rational subgroup $`\Gamma_V`$, which integrates $`\Gamma_V`$-invariant functions over $`\Gamma_V\backslash G(E,t)`$. Thus

```math
\lambda(v)=\int_{G(E,t)}\theta^{V,V}_{\eta,\eta}(f)(1,h)\,d\mu_V(h).
```

The integral has value zero by convention when its integrand is nonintegrable. For $`d\in\mathbb N`$, write

```math
P(d)=\left(\prod_{w\in S}q_w\right)^{d^2}\prod_{z=1}^{d}|L^S(z,\nu)|^2,
```

where $`q_w`$ is the residue-field cardinality and $`L^S(z,\nu)`$ is the partial Hecke $`L`$-function of $`\nu`$, whose Euler product omits the places of $`S\cup\bar S`$, while the residue-cardinality product runs over $`S`$ only. Thus $`P(d)`$ is the norm-weighted partial Hecke value product for $`(S,\nu,d)`$. The integer-indexed normalization is $`\Pi(m)=P(\max(m,0))/P(\max(-m,0))`$ for $`m\in\mathbb Z`$, with both indices read as natural numbers. Empty products are $`1`$, so $`P(0)=1`$ and $`\Pi(k)=P(k)`$. The definition returns the real number

```math
\mathcal R^{\mathrm{eq}}(V,\mathfrak c,v)=\frac{|\lambda(v)|^2}{\Pi(k)}.
```

Division by zero gives zero, so the ratio is $`0`$ when $`\Pi(k)=0`$.

The formal definition uses the following additional definitions.

- Theta integral with the same source-rank twist in both characters
- [Standard column datum of a matrix](grh_std_col_datum.md)
- Local multiplicative character attached to a split tame character

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LowRankIdentity.lean#L90-L91)

```lean
/-- The real number |λ(v)|²/Π(rk V/2), with λ(v) the value at 1 of the theta integral `thetaLarge`
for (V, V), real datum v, finite datum χ⁻¹∘det, and Π = `lValueProdInt`. -/
noncomputable def equalRankThetaRatio v := ‖thetaLarge V V 𝔠 v (stdColDatum 𝔠.χ 1) 1‖ ^ 2 /
  lValueProdInt 𝔠 (card a / 2)
```
