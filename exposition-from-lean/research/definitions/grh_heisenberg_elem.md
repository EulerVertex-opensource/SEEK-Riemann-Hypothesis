---
type: definition
title: "Heisenberg element at a given floor"
status: draft
depends_on: [grh_u_of, grh_eichler_map, grh_shape_2, grh_bessel_index, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "TraceOne.heisenbergElem"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "123-125"
  statement_hash: "2e775a9135ae"
  proof_hash: "c347426279eb"
uses_definitions: [grh_incl_matrix]
---

## Statement

Let $`A`$ be a commutative ring with involution $`b\mapsto\bar b`$ and a chosen element $`\tau\in A`$ satisfying $`\tau+\bar\tau=1`$. Let $`\mathfrak s`$ be a [shape](grh_shape_2.md), consisting of a natural number $`\varrho`$, a finite set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`I=I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$ for its [Bessel index set](grh_bessel_index.md). The first and last summands index the basis vectors $`e_{j+1}`$ and $`e^*_{j+1}`$, respectively, for $`0\le j<\varrho`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and let
```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix}
```
be its [split Gram matrix](grh_split_gram.md). Fix $`a\in\{0,\dots,\varrho-1\}`$ and assume that $`J_T`$ is Hermitian and invertible. The [floor](grh_floor_of.md) $`\mathrm{fl}`$ takes value $`j`$ on the indices of $`e_{j+1}`$ and $`e^*_{j+1}`$, value $`\varrho+1`$ on the indices in $`\kappa`$, and value $`\varrho`$ on the index of $`z`$. Put $`I_a=\{i\in I:a+1\le\mathrm{fl}(i)\}`$.

For an input pair $`(v,\beta)`$ with $`v:I_a\to A`$ and $`\beta\in A`$ satisfying $`\bar\beta=-\beta`$, let $`\tilde v\in A^I`$ be the extension of $`v`$ by zero outside $`I_a`$. Write $`x=e_{a+1}`$, $`h(y,y')=y^{\mathrm H}J_Ty'`$, and $`\sigma=\tau h(\tilde v,\tilde v)-\beta`$, where $`{}^{\mathrm H}`$ denotes conjugate transpose. We write $`\nu_a(v,\beta)`$ for the Heisenberg element, the member of $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^{\mathrm H}J_Tg=J_T\}`$ with underlying matrix
```math
M=I_I-x(\tilde v^{\mathrm H}J_T)+(\tilde v-\sigma x)(x^{\mathrm H}J_T),
```
where $`I_I`$ is the identity matrix on $`A^I`$ and the column–row products are outer products. Thus $`M`$ acts on $`y\in A^I`$ by $`My=y-h(\tilde v,y)x+h(x,y)(\tilde v-\sigma x)`$. In particular, it sends $`e^*_{a+1}`$ to $`e^*_{a+1}+\tilde v+(\beta-\tau h(\tilde v,\tilde v))e_{a+1}`$. The invertibility of $`J_T`$ and the equality $`M^{\mathrm H}J_TM=J_T`$ make $`M`$ an [element](grh_u_of.md) of $`U(J_T)`$, an invertible matrix preserving $`J_T`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L123-L125)

```lean
/-- The isometry ν(v, β) of floor a: the Eichler transformation with e*_{a+1} ↦ e*_{a+1} + v +
(β − τh(v,v))e_{a+1}, for β skew and v projected to V_{a+1}. -/
def TraceOne.heisenbergElem := let v := inclMatrix A (↑) *ᵥ p.1; U.of H.2
    (eichlerMap T.splitGram (Pi.single (inl a) 1) (-v) (τ * star v ⬝ᵥ T.splitGram *ᵥ v - p.2))
    (by apply (exists_unitary_eq_eichlerMap ..).elim fun e ↦ (· ▸ e.2) <;> simp [v]; grind)
```
