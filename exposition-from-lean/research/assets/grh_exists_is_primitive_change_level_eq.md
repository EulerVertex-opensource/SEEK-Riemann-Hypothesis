---
type: lemma
title: "Every Dirichlet character of nonzero modulus is induced by a primitive character"
status: draft
source:
  kind: note
  location: "Appendix A, item A.26 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "exists_isPrimitive_changeLevel_eq"
  module: "Lib.General.NumberTheory.ZeroSymmetry"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/ZeroSymmetry.lean"
  lines: "21-23"
---

## Statement

Let $`N\in\mathbb N`$ satisfy $`N\ne 0`$, and let $`\chi`$ be a complex-valued Dirichlet character modulo $`N`$. There exist $`M\in\mathbb N`$, a divisibility witness $`f:M\mid N`$, and a complex-valued Dirichlet character $`\psi`$ modulo $`M`$ such that $`M\ne 0`$, $`\mathrm{conductor}(\psi)=M`$, and

```math
{\mathrm{infl}^{\mathrm{Dir}}}_{f}(\psi)=\chi.
```

Here change of level composes the character on units with the reduction map $`(\mathbb Z/N\mathbb Z)^\times\to(\mathbb Z/M\mathbb Z)^\times`$ and extends it by zero on nonunits modulo $`N`$.

## Proof

**Characters and inflation.** For $`K>0`$, write $`U_K=(\mathbb Z/K\mathbb Z)^\times`$. A complex Dirichlet character $`\eta`$ modulo $`K`$ restricts to a homomorphism $`U_K\to\mathbb C^\times`$, since $`\eta(u)\eta(u^{-1})=1`$ for $`u\in U_K`$. Conversely, such a homomorphism extends uniquely to a Dirichlet character by assigning zero to nonunits. The extension is multiplicative because a product in a commutative ring can be a unit only if both factors are units. For $`K=1`$, the sole residue $`0=1`$ is a unit.

For $`d\mid K`$, let $`\pi_{K,d}\colon U_K\to U_d`$ be reduction. The lift along a witness $`g:d\mid K`$ precomposes the restriction to units with $`\pi_{K,d}`$ and extends it by zero on nonunits. Thus the lift depends only on $`d`$ and $`K`$, and lifting from a modulus to itself is the identity. For $`g:d\mid M`$, $`f:M\mid K`$, and their composite witness $`h:d\mid K`$, the identity $`\pi_{M,d}\circ\pi_{K,M}=\pi_{K,d}`$ gives equality on units. Both sides vanish on nonunits, so

```math
{\mathrm{infl}^{\mathrm{Dir}}}_{f}
 \bigl({\mathrm{infl}^{\mathrm{Dir}}}_{g}(\eta)\bigr)
={\mathrm{infl}^{\mathrm{Dir}}}_{h}(\eta).
```

**Surjectivity of reduction.** For $`d\mid K`$ with $`K>0`$, we have $`d>0`$. Given $`u\in U_d`$, choose an integer representative $`x`$ with $`\gcd(x,d)=1`$. Set

```math
P=\prod_{\substack{p\mid K,\ p\nmid x\\p\text{ prime}}}p,
\qquad y=x+Pd,
```

with empty product $`1`$. If $`p\mid K`$ and $`p\nmid x`$, then $`p\mid P`$ and $`y\equiv x\not\equiv0\pmod p`$. If $`p\mid K`$ and $`p\mid x`$, then $`p\nmid d`$ by coprimality and $`p\nmid P`$ by construction, so $`y\equiv Pd\not\equiv0\pmod p`$. Thus $`\gcd(y,K)=1`$. By Bézout's identity, $`y\bmod K`$ is a unit, and it reduces to $`u`$ since $`y\equiv x\pmod d`$. Equal inflations therefore give equal values on all units modulo $`d`$, and both original characters vanish on nonunits. This proves injectivity of inflation.

**Construction at the conductor.** For a complex Dirichlet character $`\eta`$ modulo $`K>0`$, put

```math
S(\eta)=
\left\{d\in\mathbb N\,\middle|\,
\begin{aligned}
&\text{there exist a witness }g:d\mid K\text{ and a complex Dirichlet}\\
&\text{character }\eta_0\text{ modulo }d\text{ with }
{\mathrm{infl}^{\mathrm{Dir}}}_{g}(\eta_0)=\eta
\end{aligned}
\right\}.
```

The identity lift gives $`K\in S(\eta)`$.

In the pinned [Mathlib definitions](https://github.com/leanprover-community/mathlib4/blob/56a005855ea17e0b0958f73ec801ae140b0a1679/Mathlib/NumberTheory/DirichletCharacter/Basic.lean), `changeLevel` composes with reduction on units and extends by zero, as $`\mathrm{infl}^{\mathrm{Dir}}`$ does. The definitions of `FactorsThrough` and `conductorSet` give exactly $`S(\eta)`$, with the equality in `FactorsThrough` written in the reverse direction. The conductor is the infimum of this set and hence its least element, since $`S(\eta)`$ is a nonempty subset of $`\mathbb N`$.

Take $`N\ne0`$ and $`\chi`$ as in the statement and set $`M=\mathrm{conductor}(\chi)`$. The [conductor-divisibility and nonvanishing results](https://github.com/leanprover-community/mathlib4/blob/56a005855ea17e0b0958f73ec801ae140b0a1679/Mathlib/NumberTheory/DirichletCharacter/Basic.lean) apply to $`N`$ and $`\chi`$ and give $`M\mid N`$ and $`M\ne0`$, so $`M>0`$. Since $`M=\min S(\chi)`$, membership $`M\in S(\chi)`$ gives a witness $`g:M\mid N`$ and a character $`\psi`$ modulo $`M`$ whose lift along $`g`$ is $`\chi`$. For any witness $`f:M\mid N`$, independence from the witness gives the same equality along $`f`$, and injectivity gives uniqueness of $`\psi`$.

The [formalization of this lemma](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/ZeroSymmetry.lean) uses `primitiveCharacter` applied to $`\chi`$ as the associated character $`\mathrm{prim}(\chi)`$. In the [Mathlib revision pinned by the formalization](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/lake-manifest.json), the [definition of `primitiveCharacter`](https://github.com/leanprover-community/mathlib4/blob/56a005855ea17e0b0958f73ec801ae140b0a1679/Mathlib/NumberTheory/DirichletCharacter/Basic.lean) applies `Classical.choose` to the choice specification of `factorsThrough_conductor` applied to $`\chi`$. Write $`h_*:M\mid N`$ for the first choice from this existential factorization. Its specification gives a character $`\eta_0`$ modulo $`M`$ with $`\chi={\mathrm{infl}^{\mathrm{Dir}}}_{h_*}(\eta_0)`$. The definition makes $`\mathrm{prim}(\chi)`$ the choice from this second existential, whose choice specification gives

```math
\chi={\mathrm{infl}^{\mathrm{Dir}}}_{h_*}(\mathrm{prim}(\chi)).
```

Mathlib takes the symmetry of this equality in `changeLevel_primitiveCharacter`. Because the lift is independent of the witness, the equality holds along $`f`$, and injectivity identifies $`\mathrm{prim}(\chi)`$ with $`\psi`$. In particular,

```math
{\mathrm{infl}^{\mathrm{Dir}}}_{f}(\mathrm{prim}(\chi))=\chi.
```

**Primitivity.** Every $`d\in S(\mathrm{prim}(\chi))`$ also lies in $`S(\chi)`$, since lifting from $`d`$ to $`M`$ and then along $`f`$ gives a lift from $`d`$ to $`N`$. Thus every such $`d`$ is at least $`M`$. The identity lift gives $`M\in S(\mathrm{prim}(\chi))`$, so

```math
\mathrm{conductor}(\mathrm{prim}(\chi))
=\min S(\mathrm{prim}(\chi))=M.
```

Thus $`\mathrm{prim}(\chi)`$ is primitive. The witnesses $`M`$, $`f`$, and $`\psi=\mathrm{prim}(\chi)`$ give the asserted existence.

**Classical uniqueness.** For $`d\mid K`$, the inflation of $`\eta_0`$ modulo $`d`$ agrees with $`\eta_0`$ on integers coprime to $`K`$ and vanishes on the others. On integers it is thus the product of $`\eta_0`$ with the principal character modulo $`K`$, which is $`1`$ on the units and $`0`$ elsewhere. Also, $`S(\eta)`$ consists of positive divisors of $`K`$ and contains $`K`$, so $`\min S(\eta)=K`$ is equivalent to having no proper inducing divisor.

For $`d\mid K`$, membership $`d\in S(\eta)`$ is equivalent to $`\eta`$ taking the value $`1`$ on $`\ker\pi_{K,d}`$. Inflation gives this value directly. Conversely, if $`\eta`$ is $`1`$ on the kernel, assign to $`u\in U_d`$ the value of $`\eta`$ on any preimage. A preimage exists by surjectivity, and any two preimages differ by a kernel element, so the value is well defined. These values define a homomorphism by multiplicativity. Its extension by zero modulo $`d`$ lifts to $`\eta`$.

Take $`d_1,d_2\in S(\chi)`$ and let $`d=\gcd(d_1,d_2)`$ and $`L=\mathrm{lcm}(d_1,d_2)`$. Both divide $`N`$. For $`u\in\ker\pi_{N,d}`$, take an integer representative $`z=1+kd`$. Choose $`r,s\in\mathbb Z`$ with $`rd_1+sd_2=d`$. Then $`x_0=1+ksd_2=z-krd_1`$ is congruent to $`z`$ modulo $`d_1`$ and to $`1`$ modulo $`d_2`$. Because $`z`$ is coprime to $`N`$, these congruences imply that no prime dividing $`L`$ divides $`x_0`$. Thus $`x_0\bmod L`$ is a unit and lifts to some $`v\in U_N`$ by surjectivity of $`\pi_{N,L}`$. Since $`\chi`$ is induced from $`d_1`$ and $`u,v`$ have the same reduction there, $`\chi(u)=\chi(v)`$. Since $`\chi`$ is also induced from $`d_2`$ and $`v`$ reduces to $`1`$ there, $`\chi(v)=1`$. The kernel criterion gives $`d\in S(\chi)`$.

If a primitive character $`\eta`$ modulo $`d\mid N`$ induces $`\chi`$, then $`d\in S(\chi)`$, so $`\gcd(d,M)\in S(\chi)`$. Minimality of $`M`$ forces $`\gcd(d,M)=M`$, hence $`M\mid d`$. By transitivity, both the lift of $`\mathrm{prim}(\chi)`$ to $`d`$ and $`\eta`$ lift to $`\chi`$ modulo $`N`$. Injectivity of the lift from $`d`$ to $`N`$ gives equality at $`d`$. Thus $`M\in S(\eta)`$, forcing $`d=M`$ by primitivity. Injectivity for the lift from $`M`$ to $`N`$ gives $`\eta=\mathrm{prim}(\chi)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/ZeroSymmetry.lean#L21-L23)

```lean
lemma exists_isPrimitive_changeLevel_eq : ∃ M f ψ, NeZero M ∧ IsPrimitive ψ ∧
  changeLevel (f : M ∣ N) ψ = χ := ⟨_,
  _, _, ⟨χ.conductor_ne_zero⟩, χ.primitiveCharacter_isPrimitive, χ.changeLevel_primitiveCharacter⟩
```
