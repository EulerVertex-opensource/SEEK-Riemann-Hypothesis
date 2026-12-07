---
type: lemma
title: "Finite products of complex sieve systems with a measured-ring sieve system"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_sieve_system, grh_unit_or_one, grh_wave]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "SieveSystem.pi"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "96-112"
  statement_hash: "27aca24ad439"
  proof_hash: "aa4bb9b13708"
---

## Statement

Let $`C`$ be a commutative ring equipped with a measure $`\mu`$, let $`U`$ be a topological space, and let $`\tau`$ be a finite set, possibly empty. Assume that $`\mu`$ is s-finite, meaning that it is a countable sum of finite measures. Fix $`n\in\mathbb N`$ and maps
```math
u:C\to U,\qquad \iota:U\to C,\qquad \psi:C\to\mathbb C,\qquad \beta:C\to\mathbb R,
```
```math
J:\mathbb N\to(\mathbb N\to U)\to(\mathbb N\to U)\to\mathbb C,\qquad
\Lambda:\mathbb N\to(\mathbb N\to U)\to\mathbb R,\qquad E\in\mathbb R.
```
Assume that $`(u,\iota,n,J,\psi,E,\Lambda,\beta)`$ is a [sieve system](../definitions/grh_sieve_system.md).

Precisely, for a measured commutative ring $`D`$, a topological space $`V`$, and data $`(a,b,n,L,\chi,F,M,\delta)`$ of these respective types, being a sieve system means the following six conditions. Sequence spaces have their product topology, and $`p[i\leftarrow v]`$ means replacement of the $`i`$th entry of $`p`$ by $`v`$.

1. $`\chi(0)=1`$.
2. For every $`i\in\mathbb N`$, every $`p,q:\mathbb N\to V`$, and every $`\xi\in D`$, if $`i\le n`$, then

   $`\displaystyle f(c)=\chi(\xi c)L_{i+1}\bigl(p[i\leftarrow a(c)],q[i\leftarrow a(c)]\bigr)`$

   is integrable. If $`\xi=0`$, its integral equals $`L_i(p,q)`$; if $`\xi`$ is a unit of $`D`$, then

   $`\displaystyle \left|\int_D f(c)\,dc\right|\le\delta(\xi)M_i(p)M_i(q).`$

3. For every finite index set $`\kappa`$, every family $`r:\kappa\to(\mathbb N\to V)`$, and every $`t\in V`$, if $`r_k(n)=t`$ for all $`k`$, then the complex matrix $`(L_{n+1}(r_k,r_l))_{k,l\in\kappa}`$ is positive semidefinite.
4. The function $`(p,q)\mapsto L_{n+1}(p,q)`$ is continuous.
5. For every $`p,q:\mathbb N\to V`$, $`|L_0(p,q)|\le F`$.
6. For every $`i\in\mathbb N`$ and $`p,q:\mathbb N\to V`$, if $`i< n`$ and $`\xi=b(p(i))-b(q(i))`$ is a unit, then

   $`\displaystyle |L_{i+1}(p,q)|\le\delta(\xi)M_{i+1}(p)M_{i+1}(q).`$

Write $`\mathbb C^\times`$ for the group of units of $`\mathbb C`$, with its usual topology. Let $`\mathrm{unit}:\mathbb C\to\mathbb C^\times`$ be the [unit lift](../definitions/grh_unit_or_one.md), sending a nonzero complex number to the corresponding unit and zero to the unit $`1`$. Let $`\mathrm{wave}`$ be the [wave function](../definitions/grh_wave.md)
```math
\mathrm{wave}(z)=\exp(z-\overline z).
```
Fix maps $`\iota':\mathbb C^\times\to\mathbb C`$ and $`\Lambda':\mathbb N\to(\mathbb N\to\mathbb C^\times)\to\mathbb R`$. For each $`v\in\tau`$, fix
```math
J'_v:\mathbb N\to(\mathbb N\to\mathbb C^\times)\to(\mathbb N\to\mathbb C^\times)\to\mathbb C,
\quad E'_v\in\mathbb R,\quad \gamma_v:\mathbb C\to\mathbb R.
```
Assume, for every $`v`$, that $`(\mathrm{unit},\iota',n,J'_v,\mathrm{wave},E'_v,\Lambda',\gamma_v)`$ is a sieve system on $`\mathbb C`$ with its standard volume measure.

Then there is a sieve system on
```math
D=\mathbb C^\tau\times C,\qquad V=(\mathbb C^\times)^\tau\times U,
```
using the finite product of complex volume measures and then its product with $`\mu`$, and the product topology on $`V`$, with the following data. For $`z:\tau\to\mathbb C`$, $`s:\tau\to\mathbb C^\times`$, $`c\in C`$, and $`t\in U`$, put
```math
\widetilde u(z,c)=((\mathrm{unit}(z_v))_{v\in\tau},u(c)),\qquad
\widetilde\iota(s,t)=((\iota'(s_v))_{v\in\tau},\iota(t)).
```
For $`p:\mathbb N\to V`$, write $`p(k)=(p'(k),p_C(k))`$ with $`p'(k)\in(\mathbb C^\times)^\tau`$ and $`p_C(k)\in U`$, and put $`p_v(k)=p'(k)_v`$; similarly for $`q`$. The remaining data are
```math
\widetilde J_i(p,q)=\left(\prod_{v\in\tau}J'_{v,i}(p_v,q_v)\right)J_i(p_C,q_C),
```
```math
\widetilde\psi(z,c)=\left(\prod_{v\in\tau}\mathrm{wave}(z_v)\right)\psi(c),\qquad
\widetilde E=\left(\prod_{v\in\tau}E'_v\right)E,
```
```math
\widetilde\Lambda_i(p)=\left(\prod_{v\in\tau}\Lambda'_i(p_v)\right)\Lambda_i(p_C),\qquad
\widetilde\beta(z,c)=\left(\prod_{v\in\tau}\gamma_v(z_v)\right)\beta(c).
```
All products indexed by $`\tau`$ are finite, with empty product equal to $`1`$. No sign assumptions on $`E,E'_v,\Lambda,\Lambda',\beta`$, or $`\gamma_v`$ are imposed beyond the sieve-system axioms.

## Proof

We check all six sieve-system conditions for the displayed data. First, $`\mathrm{wave}(0)=\exp(0)=1`$ and $`\psi(0)=1`$, so $`\widetilde\psi(0)=1`$.

For the integration condition, fix $`i\in\mathbb N`$, $`p,q:\mathbb N\to V`$, and $`\xi=(\eta,\zeta)\in\mathbb C^\tau\times C`$, and assume $`i\le n`$. For each $`v\in\tau`$, define
```math
f_v(z)=\mathrm{wave}(\eta_vz)J'_{v,i+1}\bigl(p_v[i\leftarrow \mathrm{unit}(z)],q_v[i\leftarrow \mathrm{unit}(z)]\bigr),
```
and define
```math
g(c)=\psi(\zeta c)J_{i+1}\bigl(p_C[i\leftarrow u(c)],q_C[i\leftarrow u(c)]\bigr).
```
The integration axiom of each given system makes $`f_v`$ and $`g`$ integrable. Projection of a sequence commutes with replacement of an entry. Multiplication in $`D`$ is coordinatewise. Consequently the integrand required for the new system is exactly
```math
F(z,c)=\left(\prod_{v\in\tau}f_v(z_v)\right)g(c).
```
Complex volume is sigma-finite. Thus a product of integrable functions in separate variables is integrable for the product measure: this gives integrability of the first factor on $`\mathbb C^\tau`$, and then integrability of $`F`$ on $`D`$. Fubini's theorem for such products yields
```math
\int_D F=\left(\prod_{v\in\tau}\int_{\mathbb C}f_v\right)\int_C g.
```
These identities use the stipulated product measures; the assumed s-finiteness of $`\mu`$ supplies the measured-ring product hypothesis.

If $`\xi=0`$, then every $`\eta_v=0`$ and $`\zeta=0`$. The zero-frequency identities in the constituent systems therefore give
```math
\int_D F=\left(\prod_{v\in\tau}J'_{v,i}(p_v,q_v)\right)J_i(p_C,q_C)=\widetilde J_i(p,q).
```
If $`\xi`$ is a unit, then, since units of a product ring are exactly the tuples of units, every $`\eta_v`$ is a unit in $`\mathbb C`$ and $`\zeta`$ is a unit in $`C`$. Put
```math
A_v=\gamma_v(\eta_v)\Lambda'_i(p_v)\Lambda'_i(q_v),\qquad
B=\beta(\zeta)\Lambda_i(p_C)\Lambda_i(q_C).
```
The constituent bounds imply $`|\int f_v|\le A_v`$ and $`|\int g|\le B`$. In particular every $`A_v`$ and $`B`$ is nonnegative, since it bounds a nonnegative absolute value. Multiplying these inequalities and using multiplicativity of the complex norm gives
```math
\left|\int_D F\right|\le\left(\prod_v A_v\right)B
=\widetilde\beta(\xi)\widetilde\Lambda_i(p)\widetilde\Lambda_i(q).
```
Thus no separate positivity hypothesis on the individual factors defining $`A_v`$ or $`B`$ is needed. This proves the entire integration condition.

For positivity, fix any finite index set $`\kappa`$, any family $`r:\kappa\to(\mathbb N\to V)`$, and $`t\in V`$ such that $`r_k(n)=t`$ for every $`k`$. Writing $`t=(t',t_C)`$ with $`t'\in(\mathbb C^\times)^\tau`$ and $`t_C\in U`$, projection gives $`r_{k,v}(n)=t'_v`$ and $`r_{k,C}(n)=t_C`$. Hence each matrix
```math
M_v=(J'_{v,n+1}(r_{k,v},r_{l,v}))_{k,l\in\kappa},\qquad
M_C=(J_{n+1}(r_{k,C},r_{l,C}))_{k,l\in\kappa}
```
is positive semidefinite by its constituent system. The desired matrix is the entrywise product of $`M_C`$ with all the $`M_v`$. The Schur product theorem preserves positive semidefiniteness under each such multiplication. Induction over the finite set $`\tau`$, starting with $`M_C`$, proves the claim, including when $`\tau`$ is empty.

For continuity, the maps $`p\mapsto p_v`$ and $`p\mapsto p_C`$ are continuous between the indicated product spaces: each of their coordinate functions is a coordinate projection. The terminal kernels of all constituent systems are continuous. Their compositions with these projections are therefore continuous, and their finite product is continuous. This is precisely continuity of $`(p,q)\mapsto\widetilde J_{n+1}(p,q)`$.

For the initial bound, fix $`p,q`$. The constituent bounds give
```math
|J'_{v,0}(p_v,q_v)|\le E'_v,\qquad |J_0(p_C,q_C)|\le E.
```
For these fixed sequences each right-hand side is nonnegative. Multiplication of the inequalities therefore gives
```math
|\widetilde J_0(p,q)|
=\left(\prod_v|J'_{v,0}(p_v,q_v)|\right)|J_0(p_C,q_C)|
\le\left(\prod_vE'_v\right)E=\widetilde E.
```

Finally, fix $`i< n`$ and $`p,q`$, and suppose that
```math
\xi=\widetilde\iota(p(i))-\widetilde\iota(q(i))
```
is a unit in $`D`$. Its components are
```math
\eta_v=\iota'(p_v(i))-\iota'(q_v(i)),\qquad
\zeta=\iota(p_C(i))-\iota(q_C(i)).
```
The product and function-space unit criteria make every $`\eta_v`$ and $`\zeta`$ a unit. Applying the off-diagonal axioms gives
```math
|J'_{v,i+1}(p_v,q_v)|\le\gamma_v(\eta_v)\Lambda'_{i+1}(p_v)\Lambda'_{i+1}(q_v),
```
```math
|J_{i+1}(p_C,q_C)|\le\beta(\zeta)\Lambda_{i+1}(p_C)\Lambda_{i+1}(q_C).
```
Each complete right-hand side is nonnegative because it bounds an absolute value. Multiplying these inequalities, using multiplicativity of the absolute value over finite products and rearranging the finite products, yields
```math
|\widetilde J_{i+1}(p,q)|\le\widetilde\beta(\xi)\widetilde\Lambda_{i+1}(p)\widetilde\Lambda_{i+1}(q).
```
This proves the final axiom and completes the construction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L96-L112)

```lean
lemma SieveSystem.pi (K : SieveSystem u ι n J ψ En Λ β) [SFinite (@volume C _)] {ι' Λ'} {J' En' γ :
  τ → _} (H : ∀ v, SieveSystem unitOrOne ι' n (J' v) wave (En' v) Λ' (γ v)) : SieveSystem (Prod.map
  (unitOrOne ∘ ·) u) (.map (ι' ∘ ·) ι) n (fun i p q ↦ (∏ v, J' v i ((·.1 v) ∘ p) ((·.1 v) ∘ q)) * J
  i ((·.2) ∘ p) ((·.2) ∘ q)) (fun x ↦ (∏ v, wave (x.1 v)) * ψ x.2) ((∏ v, En' v) * En)
  (fun i p ↦ (∏ v, Λ' i ((·.1 v) ∘ p)) * Λ i ((·.2) ∘ p)) fun x ↦ (∏ v, γ v (x.1 v)) * β x.2 := by
  use (by simp [K.1, wave]) <;> (try simp only [Pi.isUnit_iff, Prod.isUnit_iff, comp_update,
    ← prod_mul_distrib, mul_mul_mul_comm _ _ (∏ _, _), and_imp]) <;> intros
  choose A B C using (H · |>.step)
  choose a b c using K.step
  use .mul_prod (.fintype_prod (by tauto)) (a _ _ _ _ ‹_›), ?_, fun _ _ ↦ .trans ?_
    (norm_mul_le_of_le (by grw [← C, ← norm_prod] <;> tauto) (by tauto)) <;> simp +contextual [*,
    -integral_const_mul, ← B, ← b, ← integral_fintype_prod_eq_prod, ← integral_prod_mul] <;> tauto
  next t e => exact univ.induction (by simp [K.3, e]) (fun v _ _ ↦ by
    simpa [mul_assoc, *] using! ((H v).3 _ (t.1 v) (by simp [e])).hadamard)
  obtain _ := (H · |>.4), K.4; fun_prop
  solve_by_elim* (maxDepth := 40) [norm_mul_le_of_le, (norm_prod ..).trans_le, prod_le_prod₀,
    off_diagonal, norm_bot_le, norm_nonneg]
```
