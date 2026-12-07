---
type: lemma
title: "Hodge–Tate jumps along semilinear maps with linearly independent coordinate vectors"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_hodge_tate_frame, grh_mem_span_same_weight, grh_jump_eq_zero_iff]
uses_definitions: [grh_the_prime, grh_over_gp, grh_is_pot_crys, grh_jump, grh_hodge_tate_maps]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_jump_of_linearIndependent"
  module: "Lib.PadicHodge.Crystalline.Jumps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Jumps.lean"
  lines: "162-166"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), write $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p`$ of open image. For every finite free module $`S`$ over a commutative ring $`R`$, one $`R`$-basis $`\beta_S=(\beta_{S,m})_{0\le m<\mathrm{rank}_RS}`$ of $`S`$, indexed by $`\{0,\ldots,\mathrm{rank}_RS-1\}`$, is fixed once and for all; write $`c_{S,m}\colon S\to R`$ for its coordinate functionals.

Let $`R`$ be a commutative integral domain which is a $`\mathbb Z_p`$-algebra algebraic over $`\mathbb Z_p`$ (every element of $`R`$ is a root of a nonzero polynomial with coefficients in $`\mathbb Z_p`$). Let $`R'`$ be a commutative $`\mathbb Z_p`$-algebra, $`T'`$ an $`R'`$-module and $`\sigma`$ an $`R'`$-linear representation of $`\Gamma`$ on $`T'`$. Fix a $`\mathbb Z_p`$-algebra homomorphism $`\gamma'\colon R'\to\mathbb C_p`$, a ring homomorphism $`\varphi\colon R'\to R`$ and an integer $`u`$.

Let $`\iota`$ be an arbitrary index set. For each $`i\in\iota`$ let:

- $`S_i`$ be a finite free $`R`$-module carrying a $`\mathbb Z_p`$-module structure compatible with the scalar tower $`\mathbb Z_p\to R`$, and $`n_i=\mathrm{rank}_RS_i`$;
- $`\tau_i`$ be an $`R`$-linear representation of $`\Gamma`$ on $`S_i`$ that is [potentially crystalline](../definitions/grh_is_pot_crys.md);
- $`\delta_i\colon R\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism with $`\delta_i\circ\varphi=\gamma'`$;
- $`f_i\colon T'\to S_i`$ be a $`\varphi`$-semilinear map (additive, with $`f_i(rx)=\varphi(r)f_i(x)`$ for $`r\in R'`$, $`x\in T'`$) such that there is a neighbourhood $`U_i`$ of $`1`$ in $`G_p`$ with $`f_i(\sigma(g)x)=\tau_i(g)f_i(x)`$ for every $`g\in\Gamma`$ with $`j(g)\in U_i`$ and every $`x\in T'`$.

Let $`(e_a)_{a\in A}`$ be an $`R'`$-basis of $`T'`$ indexed by a finite set $`A`$. Put $`\Lambda=\{(i,m):i\in\iota,\ 0\le m< n_i\}`$ and assume that the vectors $`v_a\in\mathbb C_p^{\Lambda}`$ ($`a\in A`$) given by

```math
v_a(i,m)=\delta_i\bigl(c_{S_i,m}(f_i(e_a))\bigr)
```

are linearly independent over $`\mathbb C_p`$.

If the [jump multiplicity](../definitions/grh_jump.md) $`\mathrm{jump}(\sigma,\gamma',u)`$ is nonzero, then there is $`i\in\iota`$ with $`\mathrm{jump}(\tau_i,\delta_i,u)\ne0`$.

## Proof

We use [Hodge–Tate frames for potentially crystalline representations](grh_exists_is_hodge_tate_frame.md), [the same-weight span lemma](grh_mem_span_same_weight.md), and [the jump vanishing criterion](grh_jump_eq_zero_iff.md).

Put $`C=\mathbb C_p`$ and $`E=\overline{\mathbb Q}_p\subset C`$. Let $`V`$ be the $`C`$-vector space of all $`\gamma'`$-semilinear maps $`T'\to C`$, with pointwise operations. Evaluation gives a $`C`$-linear isomorphism

```math
\mathrm{ev}:V\longrightarrow C^A,\qquad F\longmapsto(F(e_a))_{a\in A}.
```

Indeed, writing an element of $`T'`$ uniquely as $`x=\sum_{a\in A}r_ae_a`$, a prescribed tuple $`z=(z_a)\in C^A`$ defines the unique such map by $`F_z(x)=\sum_{a\in A}\gamma'(r_a)z_a`$. This formula proves additivity, semilinearity, and the asserted inverse, without any field assumption on $`R'`$.

For $`(i,m)\in\Lambda`$, define

```math
h_{i,m}(x)=\delta_i\bigl(c_{S_i,m}(f_i(x))\bigr),\qquad
r_{i,m}=\mathrm{ev}(h_{i,m})\in C^A.
```

These maps lie in $`V`$: for $`s\in R'`$ their scalar rule is

```math
h_{i,m}(sx)=\delta_i(\varphi(s))h_{i,m}(x)
=\gamma'(s)h_{i,m}(x).
```

They are additive because their three constituent maps are additive. Let $`W=\mathrm{span}_C\{r_{i,m}:(i,m)\in\Lambda\}`$. We claim $`W=C^A`$. If $`W`$ were proper, finite dimensionality of $`C^A`$ would give a nonzero linear functional $`\ell:C^A\to C`$ vanishing on $`W`$: extend a basis of $`W`$ to a basis of $`C^A`$, set $`\ell`$ equal to $`1`$ on one added basis vector and $`0`$ on all the others. For the standard unit vectors $`\epsilon_a`$ of $`C^A`$, set $`t_a=\ell(\epsilon_a)`$. Then $`\ell(z)=\sum_{a\in A}t_az_a`$, and for every $`(i,m)\in\Lambda`$,

```math
0=\ell(r_{i,m})=\sum_{a\in A}t_a\delta_i\bigl(c_{S_i,m}(f_i(e_a))\bigr)
=\left(\sum_{a\in A}t_av_a\right)(i,m).
```

Thus $`\sum_a t_av_a=0`$ in the full product $`C^\Lambda`$. The assumed linear independence gives $`t_a=0`$ for every $`a`$, contradicting $`\ell\ne0`$. This proves the claim and therefore

```math
V=\mathrm{span}_C\{h_{i,m}:(i,m)\in\Lambda\}.
```

For each $`i`$, let $`D_i`$ be the $`C`$-vector space of $`\delta_i`$-semilinear maps $`S_i\to C`$. Apply [the Hodge–Tate frame existence result](grh_exists_is_hodge_tate_frame.md) with the fixed basis $`\beta_{S_i}`$. Its hypotheses hold because $`R`$ is the given commutative algebraic $`\mathbb Z_p`$-algebra, $`S_i`$ is finite free with its compatible $`\mathbb Z_p`$-module structure, $`\tau_i`$ is potentially crystalline, and $`\delta_i`$ is a $`\mathbb Z_p`$-algebra homomorphism. We obtain a $`C`$-basis $`(b_{i,t})_{0\le t< n_i}`$ of $`D_i`$ and integers $`k_{i,t}`$ such that

```math
b_{i,t}\in\mathrm{HT}_{k_{i,t}}(\tau_i,\delta_i).
```

Define $`q_{i,t}=b_{i,t}\circ f_i`$. Composition with $`f_i`$ is a $`C`$-linear map $`D_i\to V`$: additivity is immediate, and for $`s\in R'`$,

```math
(b\circ f_i)(sx)=b(\varphi(s)f_i(x))
=\delta_i(\varphi(s))b(f_i(x))=\gamma'(s)(b\circ f_i)(x).
```

In particular, this uses precisely the assumed composition relation; no assertion that $`\varphi`$ itself preserves the $`\mathbb Z_p`$-algebra structures is needed. The map $`d_{i,m}:S_i\to C`$ given by $`d_{i,m}(y)=\delta_i(c_{S_i,m}(y))`$ lies in $`D_i`$, so it has a finite expansion $`d_{i,m}=\sum_{t< n_i}\alpha_{i,m,t}b_{i,t}`$ with $`\alpha_{i,m,t}\in C`$. Pulling back gives $`h_{i,m}=\sum_{t< n_i}\alpha_{i,m,t}q_{i,t}`$. Consequently,

```math
V=\mathrm{span}_C\{q_{i,t}:i\in\iota,\ 0\le t< n_i\}.
```

We next check their weights from the definition. Write $`\chi:\Gamma\to\mathbb Z_p^\times`$ for the cyclotomic character composed with $`j`$. Fix $`i,t`$ and $`x\in T'`$. The Hodge–Tate condition for $`b_{i,t}`$ at the single vector $`f_i(x)`$ holds on a neighborhood $`U_{i,t,x}`$ of $`1`$ in $`G_p`$. On $`U_i\cap U_{i,t,x}`$ the assumed equivariance of $`f_i`$ and that condition give

```math
\begin{aligned}
q_{i,t}(\sigma(g)x)
&=b_{i,t}(\tau_i(g)f_i(x))\\
&=\chi(g)^{-k_{i,t}}\,j(g)\bigl(b_{i,t}(f_i(x))\bigr)\\
&=\chi(g)^{-k_{i,t}}\,j(g)(q_{i,t}(x)).
\end{aligned}
```

The intersection is still a neighborhood of $`1`$ and may depend on $`i,t,x`$, as permitted by the definition. Thus $`q_{i,t}\in\mathrm{HT}_{k_{i,t}}(\sigma,\gamma')`$. The power of $`\chi(g)`$ is the same $`\mathbb Z_p`$ scalar, viewed in $`C`$, in the source and target identities.

Now assume $`\mathrm{jump}(\sigma,\gamma',u)\ne0`$. Since $`T'`$ has the finite basis $`(e_a)_{a\in A}`$, it is finitely generated over $`R'`$. The [jump vanishing criterion](grh_jump_eq_zero_iff.md) therefore supplies a nonzero map $`\psi\in\mathrm{HT}_u(\sigma,\gamma')`$. By the spanning result, $`\psi`$ lies in the $`C`$-span of the family $`q_{i,t}`$. Apply [the same-weight span lemma](grh_mem_span_same_weight.md) with coefficient algebra $`R'`$, representation $`\sigma`$, semilinearity map $`\gamma'`$, index set $`\Lambda`$, and weight function $`(i,t)\mapsto k_{i,t}`$. Its finite-generation hypothesis is the one just checked, and the preceding identity checks every family's weight. It follows that

```math
\psi\in\mathrm{span}_E\{q_{i,t}:i\in\iota,\ 0\le t< n_i,\ k_{i,t}=u\}.
```

If $`\mathrm{jump}(\tau_i,\delta_i,u)=0`$ for every $`i`$, apply the jump vanishing criterion to each finite free $`S_i`$. Whenever $`k_{i,t}=u`$, it gives $`b_{i,t}=0`$, hence $`q_{i,t}=0`$. The displayed $`E`$-span would then be the zero subspace, forcing $`\psi=0`$, a contradiction. Thus some $`i`$ has $`\mathrm{jump}(\tau_i,\delta_i,u)\ne0`$, as asserted.

All spans here are algebraic spans, so each expression uses only finitely many indices even when $`\iota`$ is infinite. No common neighborhood over an infinite family was taken. If $`A`$ is empty, $`T'=0`$ and $`V=0`$, and the jump vanishing criterion makes the assumed nonzero target jump impossible. If $`\Lambda`$ is empty, row spanning still applies and forces $`C^A=0`$, reducing to that same case. An individual $`n_i=0`$ contributes empty bases and no maps. These cases require no additional nonemptiness or positive-rank hypothesis.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Jumps.lean#L162-L166)

```lean
variable [IsDomain R] [Fintype κ] {S : ι → _} [∀ i, AddCommGroup (S i)] [∀ i, Module R (S i)] [∀ i,
  Module ℤ_[p] (S i)] [∀ i, IsScalarTower ℤ_[p] R (S i)] [∀ i, Free R (S i)] [∀ i, Module.Finite R
  (S i)] {τ : ∀ i, Representation R Γ (S i)} (h : ∀ i, IsPotCrys (τ i)) (e : Basis κ R' T')
  {δ : ι → R →ₐ[ℤ_[p]] ℂ_[p]} [∀ i, RingHomCompTriple φ (toRingHom (δ i)) γ'] (f : ∀ i, T' →ₛₗ[φ] S
  i) (hf : ∀ i, ∀ᶠ g in nearOne Γ, ∀ x, f i (σ g x) = τ i g (f i x)) (hi : LinearIndependent
  ℂ_[p] fun a (l : Σ i, Fin (finrank R (S i))) ↦ δ l.1 ((finBasis ..).coord l.2 (f _ (e a))))

-- with [Algebra.IsAlgebraic ℤ_[p] R] from an earlier `variable`
lemma exists_jump_of_linearIndependent : jump σ γ' u ≠ 0 → ∃ i, jump (τ i) (δ i) u ≠ 0 := by
  choose _ _ _ _ b hb _ using (h · |>.exists_isHodgeTateFrame (finBasis ..) _); have := of_basis e
  contrapose; simpa [jump_eq_zero_iff] using fun z _ m ↦ (span_eq_bot.2 (by aesop)).le
    ((mem_span_same_weight · m (top_le_span_pullback e f hi b ⟨⟩)) (pull _ (hf _) ⟨_,
    hb _ ·.2⟩ |>.2))
```
