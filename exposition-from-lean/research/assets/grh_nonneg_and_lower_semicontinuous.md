---
type: lemma
title: "Nonnegativity and lower semicontinuity of sieve sums with a common coordinate"
status: draft
source:
  kind: note
depends_on: [grh_step_sum]
uses_definitions: [grh_sieve_system]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SieveSystem.nonneg_and_lowerSemicontinuous"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "125-139"
  statement_hash: "a18439fb2435"
  proof_hash: "95ff1e5032d0"
---

## Statement

Let $`C`$ be a commutative ring equipped with a measure space structure with measure $`\mu`$ and a first-countable topology. Let $`U`$ be a topological space and $`\tau`$ a finite index set. Give $`U^{\mathbb N}`$ the product topology. Fix maps $`u\colon C\to U`$ and $`\iota\colon U\to C`$, an integer $`n\in\mathbb N`$, kernels $`J_k\colon U^{\mathbb N}\times U^{\mathbb N}\to\mathbb C`$ for $`k\in\mathbb N`$, a function $`\psi\colon C\to\mathbb C`$, a number $`E_n\in\mathbb R`$, and functions $`\Lambda_k\colon U^{\mathbb N}\to\mathbb R`$ and $`\beta\colon C\to\mathbb R`$. Write $`a[k\leftarrow v]`$ for the sequence obtained by replacing the $`k`$th coordinate of $`a`$ by $`v`$.

Assume these data form a [sieve system](../definitions/grh_sieve_system.md) $`K`$. Its axioms are as follows.

1. $`\psi(0)=1`$.
2. For every $`k\in\mathbb N`$ with $`k\le n`$, every $`a,d\in U^{\mathbb N}`$, and every $`\xi\in C`$, the function

   $`\displaystyle f(z)=\psi(\xi z)J_{k+1}\bigl(a[k\leftarrow u(z)],d[k\leftarrow u(z)]\bigr)`$

   is integrable with respect to $`\mu`$. If $`\xi=0`$, then $`\int_C f\,d\mu=J_k(a,d)`$. If $`\xi`$ is a unit, then $`\lvert\int_C f\,d\mu\rvert\le\beta(\xi)\Lambda_k(a)\Lambda_k(d)`$.
3. For every finite index set $`\kappa`$, family $`(a_p)_{p\in\kappa}`$ in $`U^{\mathbb N}`$, and $`t\in U`$, if $`a_p(n)=t`$ for every $`p`$, then the matrix $`(J_{n+1}(a_p,a_q))_{p,q\in\kappa}`$ is positive semidefinite.
4. $`J_{n+1}`$ is jointly continuous.
5. For all $`a,d\in U^{\mathbb N}`$, $`|J_0(a,d)|\le E_n`$.
6. For every $`k\in\mathbb N`$ with $`k< n`$ and every $`a,d\in U^{\mathbb N}`$, if $`\xi=\iota(a(k))-\iota(d(k))`$ is a unit, then $`|J_{k+1}(a,d)|\le\beta(\xi)\Lambda_{k+1}(a)\Lambda_{k+1}(d)`$.

Fix $`i\in\mathbb N`$ with $`i\le n`$, a map $`b\colon C\to\tau\to U^{\mathbb N}`$, and a map $`c\colon C\to U`$ such that $`b(x,p)(i)=c(x)`$ for every $`x\in C`$ and $`p\in\tau`$. Define

```math
F(x)=\sum_{p\in\tau}\sum_{q\in\tau}J_{i+1}\bigl(b(x,p),b(x,q)\bigr).
```

Then $`F(x)`$ is real and nonnegative for every $`x\in C`$. Moreover, for every $`x\in C`$, if $`y\mapsto b(y,p)`$ is continuous at $`x`$ for every $`p\in\tau`$, then $`y\mapsto\max(\mathrm{Re}F(y),0)`$ is lower semicontinuous at $`x`$. Here $`\max(r,0)`$ is viewed in $`[0,\infty]`$.

## Proof

Induct downward from $`n`$ to $`i`$, proving the claim at each index for every family $`b`$ and common coordinate map $`c`$ at that index.

At $`i=n`$, fix $`y\in C`$ and let $`M_y=(J_{n+1}(b(y,p),b(y,q)))_{p,q\in\tau}`$. The common $`n`$th coordinate makes $`M_y`$ positive semidefinite by axiom 3. Evaluating its quadratic form on the all-ones vector gives

```math
\mathbf 1^*M_y\mathbf 1=\sum_{p\in\tau}\sum_{q\in\tau}J_{n+1}\bigl(b(y,p),b(y,q)\bigr)=F(y)\in[0,\infty).
```

This is the nonnegativity of the quadratic form of a positive semidefinite matrix at the all-ones vector, expanded entrywise. At a point $`x`$ where all maps $`y\mapsto b(y,p)`$ are continuous, joint continuity of $`J_{n+1}`$ makes every summand continuous at $`x`$, hence so is their finite sum. Taking the real part and applying the continuous map $`r\mapsto\max(r,0)`$ into $`[0,\infty]`$ preserves continuity at $`x`$, which implies lower semicontinuity there.

Now let $`k< n`$ and assume the claim at $`k+1`$. Take $`b,c`$ with common coordinate at $`k`$, and let $`F`$ denote the sum at $`k`$. For $`y,z\in C`$, put

```math
a_z(y,p)=b(y,p)[k+1\leftarrow u(z)],\qquad H(y,z)=\sum_{p\in\tau}\sum_{q\in\tau}J_{k+2}\bigl(a_z(y,p),a_z(y,q)\bigr).
```

For each fixed $`z`$, the family $`a_z`$ has common $`(k+1)`$st coordinate $`u(z)`$ at every $`y`$. The induction hypothesis therefore gives $`H(y,z)\in[0,\infty)`$ for all $`y,z`$. It also gives lower semicontinuity of $`y\mapsto\max(\mathrm{Re}H(y,z),0)`$ at each point where all maps $`y\mapsto b(y,p)`$ are continuous. Indeed, for fixed $`z`$, every coordinate of $`y\mapsto a_z(y,p)`$ is either a coordinate of $`y\mapsto b(y,p)`$ or the constant $`u(z)`$. This proves the required continuity into the product space.

For every $`y`$, apply [the integration identity for a finite sum of sieve kernels](grh_step_sum.md) at $`k+1\le n`$ to the family $`p\mapsto b(y,p)`$. It gives integrability of $`H(y,\cdot)`$ and the identity

```math
F(y)=\int_C H(y,z)\,d\mu(z).
```

The real part of this integral is the integral of the nonnegative real part, and the imaginary part is zero because the integrand has zero imaginary part. Thus $`F(y)`$ is real and nonnegative. With $`h_y(z)=\max(\mathrm{Re}H(y,z),0)`$ and $`G(y)=\max(\mathrm{Re}F(y),0)`$, the identity between the integral of a nonnegative integrable function and its Lebesgue integral in $`[0,\infty]`$ gives

```math
G(y)=\int_C h_y(z)\,d\mu(z),
```

where the integral on the right is the extended nonnegative Lebesgue integral. Each $`h_y`$ is almost everywhere measurable because $`H(y,\cdot)`$ is integrable and the real-part map and $`r\mapsto\max(r,0)`$ are continuous.

Fix a point $`x`$ where all maps $`y\mapsto b(y,p)`$ are continuous. For any sequence $`y_m\to x`$, the lower semicontinuity obtained from the induction hypothesis gives $`h_x(z)\le\liminf_m h_{y_m}(z)`$ for each $`z`$. Monotonicity of the extended integral and Fatou's lemma give

```math
G(x)\le\int_C\liminf_m h_{y_m}(z)\,d\mu(z)\le\liminf_m\int_C h_{y_m}(z)\,d\mu(z)=\liminf_m G(y_m).
```

To see that this proves lower semicontinuity at $`x`$, suppose it fails. There is then a threshold $`r< G(x)`$ such that every neighborhood of $`x`$ contains a point $`y`$ with $`G(y)\le r`$. First countability provides a decreasing countable neighborhood base at $`x`$. Choosing such a point from each successive neighborhood produces a sequence $`y_m\to x`$ with $`\liminf_m G(y_m)\le r`$, contradicting the inequality. This completes the downward induction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L125-L139)

```lean
/-- If finitely many sequences b_p(x) share their entry i ≤ n at each x, then F(x) = ∑_{p,q}
J_{i+1}(b_p(x), b_q(x)) is real and nonnegative, and lower semicontinuous wherever all b_p
are continuous. -/
lemma SieveSystem.nonneg_and_lowerSemicontinuous [TopologicalSpace C] [FirstCountableTopology C]
    (K : SieveSystem u ι n J ψ En Λ β) {i} (h : i ≤
  n) (b : C → τ → ℕ → U) {c : C → U}
  (e : ∀ x p, b x p i = c x) : let F x := ∑ p, ∑ q, J (i + 1) (b x p) (b x q); 0 ≤ F ∧ ∀ x, (∀ p,
    ContinuousAt (b · p) x) → LowerSemicontinuousAt (ENNReal.ofReal <| RCLike.re <| F ·) x := by
  induction' h using Nat.decreasingInduction with i hi ih generalizing b c
  choose N L using fun z ↦ ih _ (update_self _ _ <| b · ·)
  choose I e _ using (K.step_sum hi <| b ·)
  simp_rw [← e, ← integral_re (I _), lowerSemicontinuousAt_iff_le_liminf,
    ofReal_integral_eq_lintegral_ofReal (I _).re (.of_forall (N · _ |>.1))] at *
  use (integral_nonneg <| Function.swap N ·), fun x _ ↦ by
    grw [← lintegral_liminf_le' (I · |>.re.aemeasurable.ennreal_ofReal), L]; fun_prop
  use by simpa [entrywise] using! (e · |> K.3 _ _ |>.dotProduct_mulVec_nonneg 1),
    fun x _ ↦ ContinuousAt.lowerSemicontinuousAt (ENNReal.continuous_ofReal.continuousAt.comp
      (by cases K; fun_prop))
```
