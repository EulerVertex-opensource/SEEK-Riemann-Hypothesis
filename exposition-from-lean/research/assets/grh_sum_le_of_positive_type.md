---
type: lemma
title: "Energy bound for positive-type functions with prescribed frame stabilizers"
status: draft
source:
  kind: note
depends_on: [grh_energy_fixing_set_le, grh_card_mul_sum_det_le, grh_transpose_split_gram, grh_card_res_field_eq_level_prime, grh_mass_pos, grh_of_size_bounds, grh_incl_matrix_mul_vec_lin_injective, grh_mul_incl_matrix]
uses_definitions: [grh_weil_data, grh_amplitude_sum, grh_vector_fixer, grh_main_energy, grh_fixing_set, grh_frame_image, grh_lat_middle, grh_filling_is_admissible, grh_g_res, grh_filling_classes, grh_unip_covolume, grh_column_dim, grh_bessel_degree, grh_incl_matrix, grh_energy, grh_filling_2, grh_filling_g, grh_mass_2, grh_inv_transpose_gl, grh_res_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sum_le_of_positive_type"
  module: "New.Filling.Moments"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Moments.lean"
  lines: "226-257"
  statement_hash: "b05ab0279122"
  proof_hash: "6470abfc173e"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type. Let $`\mathfrak s`$ be a shape with $`\rho`$ hyperbolic pairs, finite middle index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$ that is admissible, and let $`V`$ be a complex inner product space. Assume $`E`$ is equipped with Weil data.

Put $`b=b_S`$, $`k=|\kappa|`$, $`n=\rho+1`$, and $`r=2\rho+k+1`$. For $`i\in\{0,1\}`$ let $`W_i=\mathcal P^{S}(i)`$, the set of chosen places above $`q_i=\mathbf{g}_S(i)`$, and let $`K_w`$ be the residue field at $`w`$. Write

```math
G=\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in W_i}\mathrm{GL}_r(K_w).
```

For $`w\in W_0`$, write $`s_w`$ for the $`(0,w)`$ component of $`s\in G`$. Let $`P_w:K_w^n\to K_w^r`$ be the coordinate inclusion for the ordered frame $`(e_1,\ldots,e_\rho,z)`$, and let $`J_w`$ be the split Gram matrix of $`T^{\mathrm{lat}}_S(K_w)`$. For $`D(w)=(\varepsilon_w,d_w)`$ with $`\varepsilon_w\in\{\mathrm{false},\mathrm{true}\}`$ and $`d_w\in K_w^n\setminus\{0\}`$, membership in $`\mathrm{Fixer}_S(w,D(w))`$ at level $`0`$ means that $`P_wd_w`$ is fixed by $`s_w`$ when $`\varepsilon_w=\mathrm{false}`$ and by $`J_w^{-1}s_w^{-\mathsf T}J_w`$ when $`\varepsilon_w=\mathrm{true}`$.

Let $`\mathcal A`$ be the full-side amplitude family $`A_{S,\mathrm{full},G_S(E)}`$ over the whole rational unitary group $`G_S(E)`$. Its entry $`\mathcal A(c,s,c')`$ is the unconditional sum over all rational terms over $`(c,s,c')`$, with value zero if the family is nonsummable. For $`\Omega\subseteq G`$ put

```math
\mathcal E(\Omega)=\sum_{c,c'\in \mathcal C_S}\sum_{s\in\Omega}\frac{\|\mathcal A(c,s,c')\|^2}{d_{\mathrm{unip},S}^{\,2}},\qquad d=d_{\mathrm{main}}=\frac{\bigl(\dim_{\mathrm{col}}(S)\bigr)^{\,2}}{(\deg S)\,\mathrm{mass}(E,r)}.
```

These real quotients use the convention that division by zero gives zero.

Let $`\Theta:G\to\mathbb R`$ satisfy $`\Theta(s)\ge0`$ for every $`s\in G`$. Let $`u:G\to V`$ satisfy $`\langle u(a),u(a')\rangle_{\mathbb C}=\Theta(a^{-1}a')`$ for all $`a,a'\in G`$, with the right-hand side viewed in $`\mathbb C`$. Let $`A`$ be a finite subset of $`W_0`$, and let $`D`$ assign a pair as above to every $`w\in W_0`$. Assume that for every subset $`\Omega\subseteq G`$,

```math
\sum_{s\in\Omega}\Theta(s)\le\mathcal E(\Omega).
```

Assume also that for every $`s\in G`$ with $`\Theta(s)\ne0`$ and every $`w\in A`$, one has $`s\in \mathrm{Fixer}_S(w,D(w))`$. Then

```math
\sum_{s\in G}\Theta(s)\le \left(1+\frac9{b^4}\right)d\left((b^{6k})^{-1}\right)^{|A|}.
```

## Proof

Since $`S`$ is an admissible filling of shape $`\mathfrak s=(\rho,\kappa,k_0)`$ over $`E`$, the sets $`W_i=\mathcal P^S(i)`$ of chosen places above $`q_i=\mathbf{g}_S(i)`$ are finite by [Definition A.625](../definitions/grh_fixing_set.md). By [Definitions A.613](../definitions/grh_filling_g.md) and [A.612](../definitions/grh_filling_2.md), both $`q_i`$ are prime and $`b^{10}\le q_i\le b^{11}`$. The residue field at a chosen place has order equal to the level prime, so $`|K_w|=q_i`$ for each $`i\in\{0,1\}`$ and $`w\in W_i`$. Each $`\mathrm{GL}_r(K_w)`$ is therefore finite, and so is their product $`G=\mathsf G_S`$ from [Definition A.623](../definitions/grh_g_res.md). Here $`I_{\mathrm{Bessel}}`$ is the Bessel basis index set of the shape and $`r`$ is the rank of the whole space associated with the shape, so $`r=|I_{\mathrm{Bessel}}|=2\rho+k+1`$. [Definition A.612](../definitions/grh_filling_2.md) and [Lemma A.664](grh_of_size_bounds.md) give $`b\ge1000`$, $`1000(2\rho+2)\le k`$, $`n=\rho+1\le b`$, $`\nu:=d_{\mathrm{unip},S}>0`$, and $`d_{\mathrm{main}}\ge0`$.

The quotient defining $`d`$ is

```math
d=d_{\mathrm{main}}=\frac{\bigl(\dim_{\mathrm{col}}(S)\bigr)^{\,2}}{(\deg S)\,\mathrm{mass}(E,r)},
```

with the convention in the statement that real division by zero gives zero. By [Definition A.657](../definitions/grh_column_dim.md), $`\dim_{\mathrm{col}}(S)=|\mathcal C_S|\,|I_{S,\mathrm{coord}}|`$ is the quantity $`C_S`$ in [Definition A.660](../definitions/grh_main_energy.md). The factors are the cardinalities of the double coset space of the standard unitary lattice class set and the set of Bessel coordinate tuples at the infinite places. By [Definition A.658](../definitions/grh_bessel_degree.md), $`\deg S=\prod_{v\in V^\infty(E)}\deg(S_{\mathrm{loc}}(v))`$ is $`D_S`$ in the same definition. By [Definition A.173](../definitions/grh_mass_2.md) and [Lemma A.174](grh_mass_pos.md), $`\mathrm{mass}(E,r)`$ is $`M_{E,r}`$. Thus $`d`$ equals the main energy $`d_{\mathrm{main}}(S)`$ of [Definition A.660](../definitions/grh_main_energy.md) with the same normalization.

Use induction on subsets $`A\subseteq W_0`$ ordered by strict reverse inclusion, generalizing over the complex inner product space $`V`$, the function $`\Theta`$, its Gram realization $`u`$, and the assignment $`D`$ on $`W_0`$. This order is well founded because $`|W_0\setminus A|`$ is a natural number and strictly decreases when $`A`$ is replaced by a strict superset in $`W_0`$. Write

```math
X=\sum_{s\in G}\Theta(s),\qquad C(B)=\left(1+\frac9{b^4}\right)d\left((b^{6k})^{-1}\right)^{|B|}
\quad(B\subseteq W_0).
```

Suppose for a contradiction that $`X>C(A)`$. Since $`\Theta\ge0`$, we have $`X\ge0`$, and we have already noted that $`b\ge1000`$.

For $`w\in W_0`$ and $`0\le\ell\le n`$, let $`\iota_\ell\colon\{0,\ldots,\ell-1\}\hookrightarrow\{0,\ldots,n-1\}`$ be the canonical embedding. By [Definition A.45](../definitions/grh_incl_matrix.md), $`j_\ell=\mathrm{incl\,matrix}_{K_w}(\iota_\ell)\colon K_w^\ell\to K_w^n`$ is the zero-padding inclusion matrix. Column selection by right matrix multiplication gives $`P_{w,\ell}:=P_wj_\ell`$, the $`r\times\ell`$ matrix of the first $`\ell`$ columns of $`P_w`$. Put $`\Delta_0(s,w)=1`$ and, for $`1\le\ell\le n`$, set

```math
\Delta_\ell(s,w)=\det(P_{w,\ell}^{\mathsf T}J_ws_wP_{w,\ell}).
```

Let $`f_0,\ldots,f_{n-1}`$ be the indices of the ordered frame $`(e_1,\ldots,e_\rho,z)`$ in [Definition A.625](../definitions/grh_fixing_set.md). Since $`P_w`$ is the coordinate inclusion for this frame, the $`(a,b)`$ entry of $`P_{w,\ell}^{\mathsf T}J_ws_wP_{w,\ell}`$ is $`(J_ws_w)_{f_a,f_b}`$ for $`0\le a,b<\ell`$. The matrix is the upper-left $`\ell\times\ell`$ block of $`Z_w(s)`$, so $`\Delta_\ell(s,w)=D_\ell(Z_w(s))`$ for $`0\le\ell\le n`$, including the order-zero convention. Also $`P_wd_w`$ is the vector $`u_w`$ of [Definition A.625](../definitions/grh_fixing_set.md) and the vector $`C_wd_w`$ given by the frame inclusion in [Definition A.624](../definitions/grh_vector_fixer.md). Thus $`\Omega_A:=\mathrm{fixing\,set}_S(A,D)`$ consists of those $`s\in G`$ that belong to $`\mathrm{Fixer}_S(w,D(w))`$ for every $`w\in A`$ and satisfy the following additional condition. Either $`A=W_0`$ or there is some $`w\in W_0`$ with $`\Delta_\ell(s,w)\ne0`$ for every $`0\le\ell\le n`$.

By [Definition A.642](../definitions/grh_energy.md), using the same real division convention and $`\nu>0`$ from [Lemma A.664](grh_of_size_bounds.md),

```math
\mathcal E(\Omega_A)
=\sum_{c,c'\in\mathcal C_S}\sum_{s\in\Omega_A}\frac{\|\mathcal A(c,s,c')\|^2}{\nu^2}
=\frac{1}{\nu^2}\sum_{c,c'\in\mathcal C_S}\sum_{s\in\Omega_A}\|\mathcal A(c,s,c')\|^2.
```

Apply [Lemma A.687](grh_energy_fixing_set_le.md) with $`\Sigma=A`$ and $`\mathcal D=d_{\mathrm{main}}=d`$. Since $`b>0`$, we have $`((b^{6k})^{-1})^{|A|}=b^{-6k|A|}`$. The energy domination hypothesis now gives

```math
\sum_{s\in\Omega_A}\Theta(s)\le\mathcal E(\Omega_A)
\le(1-b^{-4})(1+9b^{-4})d\,b^{-6k|A|}
=(1-b^{-4})C(A).
```

Since $`b\ge1000`$, we have $`b^4>1`$ and hence $`1-b^{-4}>0`$. Multiplying $`C(A)<X`$ by this positive factor gives

```math
\sum_{s\in\Omega_A}\Theta(s)\le(1-b^{-4})C(A)<(1-b^{-4})X.
```

If $`A=W_0`$, every $`s`$ with $`\Theta(s)\ne0`$ satisfies the stabilizer conditions on $`W_0`$ by hypothesis. The additional condition in [Definition A.625](../definitions/grh_fixing_set.md) holds because $`A=W_0`$, so $`s\in\Omega_A`$. Thus $`\Theta`$ is zero on the complement and $`\sum_{s\in G\setminus\Omega_A}\Theta(s)=0\le b^{-4}X`$.

Otherwise $`A\subsetneq W_0`$. Choose $`w\in W_0\setminus A`$. For every $`s\in G\setminus\Omega_A`$ with $`\Theta(s)\ne0`$, the support hypothesis gives all stabilizer conditions on $`A`$. By [Definition A.625](../definitions/grh_fixing_set.md), no place in $`W_0`$ can have all its leading minors nonzero. In particular, since $`\Delta_0(s,w)=1\ne0`$, some $`1\le\ell\le n`$ satisfies $`\Delta_\ell(s,w)=0`$. We bound the weight of each such vanishing set.

Fix $`1\le\ell\le n`$. Put $`q=|K_w|=q_0`$. The last equality uses [Definition A.613](../definitions/grh_filling_g.md) and the fact that the residue field at a chosen place has order equal to the level prime. Let $`\pi\colon G\to\mathrm{GL}_r(K_w)`$ be the coordinate projection $`s\mapsto s_w`$ of the product in [Definition A.623](../definitions/grh_g_res.md), and write $`P=P_w`$ and $`J=J_w`$. Define

```math
\begin{aligned}
F_{\mathrm{false}}&=P_{w,\ell},&
F_{\mathrm{true}}&=JP_{w,\ell},\\
U_{\mathrm{false}}(s)&=\pi(s),&
U_{\mathrm{true}}(s)&=\pi(s)^{-\mathsf T}.
\end{aligned}
```

Both $`U_\varepsilon`$ are group homomorphisms because $`\pi`$ is a group homomorphism and $`g\mapsto(g^{-1})^{\mathsf T}`$ is the inverse-transpose automorphism of the general linear group. For each $`\varepsilon\in\{\mathrm{false},\mathrm{true}\}`$ and each nonzero $`v\in K_w^\ell`$, set $`y=F_\varepsilon v\in K_w^r`$ and define

```math
\Theta_{\varepsilon,v}(s)=\mathbf 1_{\{U_\varepsilon(s)y=y\}}\Theta(s).
```

Then $`0\le\Theta_{\varepsilon,v}(s)\le\Theta(s)`$ for each $`s\in G`$. Thus $`\Theta_{\varepsilon,v}`$ is nonnegative and satisfies

```math
\sum_{s\in\Omega}\Theta_{\varepsilon,v}(s)\le\sum_{s\in\Omega}\Theta(s)\le\mathcal E(\Omega)
\qquad(\Omega\subseteq G).
```

For its Gram realization, take the finite orthogonal direct sum $`V'=\bigoplus_{z\in K_w^r}V`$ indexed by the finite set $`K_w^r`$. Define $`u_{\varepsilon,v}\colon G\to V'`$ by placing $`u(a)`$ in coordinate $`U_\varepsilon(a)y`$ and zero in every other coordinate. Since $`U_\varepsilon`$ is a group homomorphism,

```math
U_\varepsilon(a)y=U_\varepsilon(a')y
\quad\Longleftrightarrow\quad U_\varepsilon(a^{-1}a')y=y.
```

Hence for all $`a,a'\in G`$,

```math
\begin{aligned}
\langle u_{\varepsilon,v}(a),u_{\varepsilon,v}(a')\rangle_{\mathbb C}
&=\mathbf 1_{\{U_\varepsilon(a)y=U_\varepsilon(a')y\}}\langle u(a),u(a')\rangle_{\mathbb C}\\
&=\mathbf 1_{\{U_\varepsilon(a^{-1}a')y=y\}}\Theta(a^{-1}a')\\
&=\Theta_{\varepsilon,v}(a^{-1}a').
\end{aligned}
```

Define $`D'`$ on $`W_0`$ by $`D'(w)=(\varepsilon,j_\ell v)`$ and $`D'(u)=D(u)`$ for $`u\ne w`$. Since $`\iota_\ell`$ is injective and $`v\ne0`$, we have $`j_\ell v\in K_w^n\setminus\{0\}`$ by injectivity of matrix multiplication induced by an embedding. Also $`J`$ is invertible by [Definition A.624](../definitions/grh_vector_fixer.md). If $`\Theta_{\varepsilon,v}(s)\ne0`$, then $`\Theta(s)\ne0`$ and $`U_\varepsilon(s)y=y`$. For every $`u\in A`$ we have $`u\ne w`$, so $`s\in\mathrm{Fixer}_S(u,D(u))=\mathrm{Fixer}_S(u,D'(u))`$ by the support hypothesis. At $`w`$, if $`\varepsilon=\mathrm{false}`$, then

```math
s_wP(j_\ell v)=s_wP_{w,\ell}v=y=P(j_\ell v).
```

If $`\varepsilon=\mathrm{true}`$, then

```math
s_w^{-\mathsf T}JP(j_\ell v)=s_w^{-\mathsf T}JP_{w,\ell}v=y=JP(j_\ell v).
```

Multiplying this equality on the left by $`J^{-1}`$ gives $`J^{-1}s_w^{-\mathsf T}JP(j_\ell v)=P(j_\ell v)`$. Thus $`s\in\mathrm{Fixer}_S(u,D'(u))`$ for every $`u\in A\cup\{w\}`$. Apply the induction hypothesis to the strict superset $`A\cup\{w\}\subseteq W_0`$ with $`V'`$, $`\Theta_{\varepsilon,v}`$, $`u_{\varepsilon,v}`$, and $`D'`$. Using $`b^{6k}>0`$ and $`C(A)<X`$, we obtain

```math
\sum_{s\in G}\Theta_{\varepsilon,v}(s)\le C(A\cup\{w\})
=\frac{C(A)}{b^{6k}}<\frac{X}{b^{6k}}.
```

Thus $`Y=X/b^{6k}\ge0`$ bounds the stabilizer weight for both values of $`\varepsilon`$ and every nonzero $`v\in K_w^\ell`$. Apply the Fourier–Cauchy–Schwarz bound for the $`\Theta`$-mass of singular bilinear specialisations to the finite group $`G`$, the complex inner product space $`V`$, the finite field $`K_w`$ of order $`q`$, the original $`\Theta`$ and $`u`$, the homomorphism $`\pi`$, the two $`r\times\ell`$ matrices $`F_{\mathrm{true}}`$ and $`F_{\mathrm{false}}`$, and the common stabilizer bound $`Y`$. By symmetry of the split lattice Gram matrix, $`J^{\mathsf T}=J`$, so

```math
F_{\mathrm{true}}^{\mathsf T}\pi(s)F_{\mathrm{false}}
=(JP_{w,\ell})^{\mathsf T}s_wP_{w,\ell}
=P_{w,\ell}^{\mathsf T}Js_wP_{w,\ell}.
```

Its determinant is $`\Delta_\ell(s,w)`$. The bound therefore gives

```math
q\sum_{\substack{s\in G\\\Delta_\ell(s,w)=0}}\Theta(s)
\le 2X+q^\ell\sqrt{q^r}\,\frac{X}{b^{6k}}.
```

By [Definitions A.613](../definitions/grh_filling_g.md) and [A.612](../definitions/grh_filling_2.md), $`b^{10}\le q\le b^{11}`$ and $`1000(2\rho+2)\le k`$. Since $`\ell\le n=\rho+1`$ and $`r=2\rho+k+1`$,

```math
\begin{aligned}
11(2\ell+r)
&\le 11(2\rho+2+2\rho+k+1)=11k+44\rho+33\\
&\le 11k+22(2\rho+2)\le12k.
\end{aligned}
```

Using $`1<b^{10}\le q\le b^{11}`$, we get

```math
\bigl(q^\ell\sqrt{q^r}\bigr)^2
=q^{2\ell+r}\le(b^{11})^{2\ell+r}
=b^{11(2\ell+r)}\le b^{12k}=(b^{6k})^2.
```

Since $`q^\ell\sqrt{q^r}\ge0`$ and $`b^{6k}>0`$, this gives $`q^\ell\sqrt{q^r}\le b^{6k}`$. Using $`X\ge0`$ and $`q\ge b^{10}>0`$, we obtain

```math
q\sum_{\substack{s\in G\\\Delta_\ell(s,w)=0}}\Theta(s)\le3X,\qquad
\sum_{\substack{s\in G\\\Delta_\ell(s,w)=0}}\Theta(s)\le\frac{3X}{q}\le\frac{3X}{b^{10}}.
```

Every $`s\in G\setminus\Omega_A`$ of nonzero weight lies in $`\{s\in G\mid\Delta_\ell(s,w)=0\}`$ for some $`1\le\ell\le n`$. By nonnegativity, summing the bounds over these $`n`$ values of $`\ell`$ bounds the weight of $`G\setminus\Omega_A`$ by $`3nX/b^{10}`$. Since $`n\le b`$ and $`b\ge1000`$ by [Definition A.612](../definitions/grh_filling_2.md), we have $`3n\le3b\le b^6`$. Thus

```math
\sum_{s\in G\setminus\Omega_A}\Theta(s)\le b^{-4}X.
```

This holds in both cases $`A=W_0`$ and $`A\subsetneq W_0`$. Adding the strict bound on the weight of $`\Omega_A`$ gives

```math
X=\sum_{s\in\Omega_A}\Theta(s)+\sum_{s\in G\setminus\Omega_A}\Theta(s)
<(1-b^{-4})X+b^{-4}X=X,
```

a contradiction. Therefore $`\sum_{s\in G}\Theta(s)\le C(A)`$, completing the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Moments.lean#L226-L257)

```lean
/-- Let Θ ≥ 0 on 𝖦 have positive type, sum over each Ω at most the `Filling.energy` of all
terms over Ω, and vanish unless s
fixes given nonzero frame vectors modulo w or w̄ for all w ∈ A (chosen places above q₀). Then
∑Θ ≤ (1 + 9b⁻⁴)·𝖽·b^(−6|κ||A|).

Second moment of the Poincaré series with constant one. -/
lemma sum_le_of_positive_type [WeilData E] {Θ : _ → ℝ} (h0 : ∀ s, 0 ≤ Θ s) (u : _ → V) (hu :
  ∀ a b, ⟪u a, u b⟫_ℂ = Θ (a⁻¹ * b)) A (D : ∀ _, _) (hB : ∀ Ω, ∑ s with s ∈ Ω, Θ s ≤ energy
  (S.amplitudeSum .univ) Ω) (hA : ∀ s, Θ s ≠ 0 → ∀ w ∈ A, s ∈ S.vectorFixer (i := 0) w (D w)) :
  ∑ s, Θ s ≤ (1 + 9 / S.b ^ 4) * S.mainEnergy * (S.b ^ (6 * 𝔰.k))⁻¹ ^ #A := by
  induction' A using WellFoundedGT.induction with A ih generalizing V Θ D
  obtain ⟨hq, q, _⟩ := S.levelPrime_le 0, S.le_levelPrime 0, S.thousand_le_b, univ.sum_nonneg' h0,
    S.ϱ_le_k; by_contra! hK
  apply hK.not_ge
    (le_of_mul_le_mul_left (.trans _ (energy_fixingSet_le A D)) (by bound [@one_lt_pow₀ ℝ]))
  grw [← hB, one_sub_mul, sub_le_comm, ← sum_sdiff_eq_sub (by simp), ← sum_filter_ne_zero]
  obtain hw | ⟨w, hw⟩ := em' (Exists (· ∉ A))
  · rw [Finset.sum_eq_zero (by simp; grind [fixingSet])]; bound
  choose! L hL using fun s (e : s ∉ S.fixingSet A D) h ↦ by simpa using (e ⟨hA s h, .inr ⟨w, ·⟩⟩)
  grw [← Finset.sum_fiberwise _ L, sum_le_card_nsmul _ _ (3 * univ.sum Θ / S.b ^ 10)
    fun l _ ↦ let F b := frameImage (cond b (S.latMiddle (ResField w.1)).splitGram 1) *
      inclMatrix (ResField w.1) (Fin.castLE l.is_le)
    (le_div_iff₀' (by bound)).2 (.trans ?_ ((card_mul_sum_det_le (.mk' (· 0 w) (by simp)) F h0 hu
    (univ.sum Θ / S.b ^ (6 * 𝔰.k)) (by bound) fun b v hv ↦ by
    grw [sum_filter, ih _ (ssubset_insert hw) _ (fun a ↦
      basisFun _ ℂ (cond b invTransposeGL 1 (a 0 w) • F b *ᵥ v) ⊗ₜ[ℂ] u a) _
      (Function.update D w ⟨b, _, (map_ne_zero_iff _ (inclMatrix_mulVecLin_injective (Fin.castLEEmb
      l.is_le) _)).2 hv⟩) (.trans (by gcongr; bound) <| hB ·), ← hK] <;> simp
      [*, apply_ite ofReal, ite_nonneg, pow_succ, field, inner, smul_smul, ← eq_inv_smul_iff]
    · exact fun s h _ ↦ ⟨by cases b <;> simp [vectorFixer] <;> (repeat erw [mul_smul]) <;>
        simpa [F, ← mul_inclMatrix, ← mulVec_mulVec, inv_smul_eq_iff] using! h.symm, by grind⟩
    tauto).trans ?_))]
  · simp [field]; grw [← le_self_pow₀, ← k_le_b, ← S.ϱ_le_k] <;> push_cast <;> nlinarith
  · gcongr <;> simp [*, sum_nonneg', subset_iff, F, transpose_splitGram, mul_inclMatrix,
      ← inclMatrix.eq_1, card_eq_nat_card, ↓card_resField_eq_levelPrime]; bound
  grw [mul_div_left_comm, div_le_one_of_le₀]; linarith
  grw [← sq_le_sq₀, mul_pow, sq_sqrt, card_eq_nat_card, card_resField_eq_levelPrime, hq, hq]
  simp [← pow_mul, ← pow_add]; repeat bound [l.2]
```
