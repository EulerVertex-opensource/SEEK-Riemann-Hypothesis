---
type: lemma
title: "The finite Heisenberg average is invariant under lattice translations supported on the conjugation closure"
status: draft
source:
  kind: note
depends_on: [grh_map_proj_on, grh_fin_heis_op_fin_heis_op, grh_forall_psi0_mul_eq_one_iff]
uses_definitions: [grh_std_lattice_2, grh_fin_heis_op, grh_proj_on, grh_weil_data, grh_space_2, grh_trace_one_adele, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finHeisOp_projOn"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "122-124"
  statement_hash: "9f976e178e2b"
  proof_hash: "ea6b9023f205"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`I`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Write $`\mathcal S(V)`$ for the complex Banach Heisenberg model attached to $`V`$.

Let $`S`$ be any set of finite places of $`E`$. Put $`C=S\cup\overline S=S\cup\{\bar w:w\in S\}`$ and let $`e_C`$ be the finite adele with component $`1`$ at each place in $`C`$ and $`0`$ elsewhere. It acts coordinatewise on finite adelic vectors. Let $`M=\widehat{\mathcal O}_E^I\subseteq\mathbb A_{E,f}^I`$ be the standard lattice, where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. For $`u\in\mathbb A_{E,f}^I`$ write $`T_u=\varrho_f(u)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md). Write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong average of $`T_{e_Cz}`$ over $`z\in M`$ with respect to additive Haar measure normalized by $`\mu(M)=1`$.

For every $`y\in\mathbb A_{E,f}^I`$ belonging to $`M`$ and every $`f\in\mathcal S(V)`$,
```math
T_{e_Cy}(P^S_Vf)=P^S_Vf.
```

## Proof

Fix $`z\in M`$. Because $`e_C`$ has component $`1`$ at places in $`C`$ and $`0`$ elsewhere, every finite-place component of $`e_C`$ is integral, so $`e_C\in\widehat{\mathcal O}_E`$. Since $`\widehat{\mathcal O}_E`$ is a subring of $`\mathbb A_{E,f}`$ and $`y,z\in M=\widehat{\mathcal O}_E^I`$, coordinatewise multiplication gives $`u=e_Cy\in M`$ and $`v=e_Cz\in M`$. Let $`c_0\in\mathbb A_{E,f}`$ be the [finite adele of the trace-one algebraic integer](../definitions/grh_trace_one_adele.md) $`(1-j^{-1})/2`$ from the [Weil data](../definitions/grh_weil_data.md), and let $`\psi_0\colon\mathbb A_{E,f}\to\mathbb C`$ be the [additive character attached to the Weil data](../definitions/grh_std_lattice_psi0.md). By the [composition law for finite adelic Heisenberg operators](grh_fin_heis_op_fin_heis_op.md),
```math
T_u(T_vf)=\psi_0\!\left(\overline{c_0}\sum_{i\in I}\overline{v_i}\,u_i\right)T_{u+v}f.
```
Set $`b=\overline{c_0}\sum_{i\in I}\overline{v_i}\,u_i`$. By the [Weil data](../definitions/grh_weil_data.md), $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$, so its finite adelic image $`c_0`$ lies in $`\widehat{\mathcal O}_E`$. Because CM conjugation preserves integrality at every finite place and $`\widehat{\mathcal O}_E`$ is a subring of $`\mathbb A_{E,f}`$, we have $`\overline{c_0}\in\widehat{\mathcal O}_E`$ and $`\overline{v_i},u_i\in\widehat{\mathcal O}_E`$ for every $`i\in I`$, and therefore $`b\in\widehat{\mathcal O}_E`$. Applying [self-duality of the integral finite adeles under the Weil character](grh_forall_psi0_mul_eq_one_iff.md) to $`b\in\widehat{\mathcal O}_E`$ and evaluating at the integral adele $`1\in\widehat{\mathcal O}_E`$ yields $`\psi_0(b)=\psi_0(b\cdot 1)=1`$. Hence
```math
T_{e_Cy}(T_{e_Cz}f)=T_{e_Cy+e_Cz}f=T_{e_C(y+z)}f
```
for every $`z\in M`$.

Since $`T_{e_Cy}`$ is a continuous $`\mathbb C`$-linear endomorphism of the complex Banach space $`\mathcal S(V)`$, [applying a continuous linear map to the finite Heisenberg projection](grh_map_proj_on.md) with $`L=T_{e_Cy}`$ and $`F(z)=T_{e_C(y+z)}f`$ gives
```math
T_{e_Cy}(P^S_Vf)=\int_M T_{e_C(y+z)}f\,d\mu(z).
```
Because $`M=\widehat{\mathcal O}_E^I`$ is an open (hence Borel measurable) additive subgroup of $`\mathbb A_{E,f}^I`$ and $`y\in M`$, translation $`z\mapsto y+z`$ maps $`M`$ bijectively onto itself and preserves the additive Haar measure $`\mu`$, so
```math
\int_M T_{e_C(y+z)}f\,d\mu(z)=\int_M T_{e_Cz}f\,d\mu(z).
```
Applying [the continuous linear map formula](grh_map_proj_on.md) to the identity map $`L=\mathrm{id}_{\mathcal S(V)}`$ identifies this integral with $`P^S_Vf`$, yielding $`T_{e_Cy}(P^S_Vf)=P^S_Vf`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L122-L124)

```lean
lemma finHeisOp_projOn {y} (hy : y ∈ stdLattice E n) f :
  V.finHeisOp (idem S.conjClosure • y) (V.projOn S f) = V.projOn S f :=
  by rw [@map_projOn, setIntegral_add_mem, ← V.map_projOn 1] <;> aesop
```
