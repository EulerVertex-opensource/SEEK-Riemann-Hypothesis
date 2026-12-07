---
type: lemma
title: "A unitary radical correction in the dilation group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_dilation_group, grh_radical_elem, grh_u_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Reduction.radicalElem_spec"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "26-38"
  statement_hash: "14c7231f9942"
  proof_hash: "987cdc6fc964"
---

## Statement

Let $`n`$ be a finite index set, let $`R`$ be a commutative ring with involution, and write $`M=\mathrm{Mat}_{n\times n}(R)`$. Write $`A^*`$ for conjugate transpose and $`I`$ for the identity matrix. For $`J,T\in M`$, let $`\mathcal R_J(T)`$ be the [radical element](../definitions/grh_radical_elem.md)
```math
\mathcal R_J(T)=I+2(T-T^*-T^*JT)J.
```
Let $`U(J)=\{g\in\mathrm{GL}_n(R):g^*Jg=J\}`$. For $`a\in M`$, let $`\mathrm{Dil}_J(a)`$ be the [dilation subgroup](../definitions/grh_dilation_group.md), the subgroup of $`U(J)\times R^\times`$ consisting of pairs $`(g,\lambda)`$ such that $`ga=\lambda a`$ and $`w^*Jgv=w^*Jv`$ for every $`v,w\in M`$ with $`a^*Jv=a^*Jw=0`$.

Let $`J,a,y,e\in M`$ and $`u\in U(J)`$. Suppose $`(u,1)\in\mathrm{Dil}_J(a)`$ and $`J^*=J`$. Assume that $`J`$ is invertible, and let $`b,s\in M`$ and let $`r:M\to M`$ be any function. Assume
```math
a^*Ja=0,\qquad a^*Jy=0,\qquad ye+2bs a^*J=I.
```
Then there exist $`c,d\in M`$ such that, on setting $`x=\mathcal R_J((a r(d)-y r(c))s a^*)`$, one has $`x^*Jx=J`$, the element $`x\in U(J)`$ satisfies $`(x,1)\in\mathrm{Dil}_J(a)`$, and, as a matrix identity,
```math
xu=\mathcal R_J\!\left((y(c-r(c))-a(d-r(d)))s a^*\right).
```
Here $`x`$ is regarded as the [element](../definitions/grh_u_of.md) of $`U(J)`$ with underlying matrix $`x`$, which exists because $`J`$ is invertible and $`x^*Jx=J`$.

## Proof

Identify $`u`$ with its underlying matrix and define $`A^\dagger=J^{-1}A^*J`$. Since $`J^*=J`$, this adjoint is involutive and reverses products. In particular, $`u^\dagger u=I`$. Define $`\mathcal E(S)=I+2(S-S^\dagger-S^\dagger S)`$. For $`S=TJ`$, one has $`S^\dagger=T^*J`$ and $`S^\dagger S=T^*JTJ`$, so $`\mathcal R_J(T)=\mathcal E(TJ)`$.

Set $`F=a^*J`$, $`D=u-I`$, $`L=bsF`$, and $`B=L^\dagger=a(bs)^*J`$. The dilation-group condition gives $`ua=a`$. The Gram identity of $`u`$ then gives $`Fu=(ua)^*Ju=a^*J=F`$. Thus $`FD=LD=0`$ and, by taking adjoints, $`D^\dagger B=0`$. Also $`FB=LB=0`$ because $`Fa=0`$. The splitting identity gives $`I-2L=ye`$ and $`I-2B=(ye)^\dagger`$. Using the pairing condition with $`v=w=y`$, which is allowed because $`Fy=0`$, gives $`y^*JDy=0`$. Consequently,
```math
(I-2B)D(I-2L)=J^{-1}e^*y^*JDye=0.
```
This yields $`D(I-2L)=2BD(I-2L)`$. Multiplying on the left by $`D^\dagger`$ gives $`D^\dagger D(I-2L)=0`$. Expanding $`u^\dagger u=I`$ gives $`D^\dagger D=-D-D^\dagger`$, so $`D(I-2L)=-D^\dagger(I-2L)`$. Substituting this on the right of $`D(I-2L)=2BD(I-2L)`$ and expanding gives
```math
D=2DL-2BD^\dagger+4BD^\dagger L.
```

Choose $`c=e(D-Bu)b`$ and set $`Q=ycsF`$. Since $`FD=FB=0`$, one has $`L(D-Bu)=0`$. Using $`ye=I-2L`$ now gives $`Q=(D-Bu)L`$, hence $`Q^\dagger=B(D^\dagger-u^\dagger L)`$. In the expansion of $`Q^\dagger Q`$, the terms involving $`D^\dagger B`$, $`LD`$, and $`LB`$ vanish. Therefore $`Q^\dagger Q=BD^\dagger DL`$, and
```math
\begin{aligned}
Q-Q^\dagger-Q^\dagger Q
&=DL-BD^\dagger+B(u^\dagger-u-D^\dagger D)L\\
&=DL-BD^\dagger+2BD^\dagger L.
\end{aligned}
```
The second equality uses $`u=I+D`$ and $`D^\dagger D=-D-D^\dagger`$. Comparing with the formula for $`D`$ gives $`u=\mathcal E(Q)`$.

For a matrix $`W`$ with $`FW=0`$, put $`S=WF`$. Then $`S^\dagger=aW^*J`$ and $`W^*Ja=(FW)^*=0`$. If $`S_i=W_iF`$ are two matrices of this form, then $`S_1S_2=0`$ by $`FW_2=0`$, and $`S_1S_2^\dagger=0`$ by $`Fa=0`$. Taking adjoints of $`S_2S_1=0`$ gives $`S_1^\dagger S_2^\dagger=0`$. Thus in a product of three factors of the form $`S_i`$ or $`S_i^\dagger`$, at least one adjacent pair vanishes. Indeed, the only type of pair that can survive has an adjointed factor followed by an unadjointed factor, and two consecutive pairs cannot both have this type.

In $`\mathcal E(S)^\dagger\mathcal E(S)`$, the sum of the corrections from the two factors is $`-4S^\dagger S`$. Their product reduces to $`4(S^\dagger-S)(S-S^\dagger)=4S^\dagger S`$ by the vanishing identities. Hence $`\mathcal E(S)^\dagger\mathcal E(S)=I`$, or equivalently $`\mathcal E(S)^*J\mathcal E(S)=J`$. Since $`J`$ is invertible, this gives an element of $`U(J)`$ with underlying matrix $`\mathcal E(S)`$. Both $`S`$ and $`S^\dagger`$ annihilate $`a`$, so $`\mathcal E(S)a=a`$. If $`Fv=Fw=0`$, then $`Sv=0`$ and $`w^*JS^\dagger v=w^*JaW^*Jv=0`$, since $`w^*Ja=(Fw)^*=0`$. It follows that $`w^*J\mathcal E(S)v=w^*Jv`$. These are the two defining conditions for the resulting unitary element paired with $`1`$ to lie in the dilation group.

For $`P,Q`$ of the same form as $`S`$, the product of the corrections in $`\mathcal E(P)`$ and $`\mathcal E(Q)`$ reduces to $`-4P^\dagger Q`$. The mixed terms in $`\mathcal E(P+Q)`$ are $`-2P^\dagger Q-2Q^\dagger P`$. Subtracting these expressions gives
```math
\mathcal E(P)\mathcal E(Q)=\mathcal E(P+Q)+2(Q^\dagger P-P^\dagger Q).
```

Now choose $`d=-(yr(c)s)^*Jy c`$ and put $`P=(a r(d)-y r(c))sF`$. Both $`P`$ and $`Q=ycsF`$ have the required form because $`Fa=Fy=0`$. The term involving $`a r(d)s`$ in the coefficient of $`P`$ gives zero in $`P^\dagger Q`$ by $`a^*Jy=0`$. Thus
```math
H:=P^\dagger Q=-a(yr(c)s)^*Jy c sF=a d sF.
```
Since $`H=P^\dagger Q`$ and $`H^\dagger=Q^\dagger P`$, every term involving $`H`$ or $`H^\dagger`$ in the expansion of $`(P+Q-H)^\dagger(P+Q-H)`$ is a product of at least three factors from $`P,Q,P^\dagger,Q^\dagger`$ and vanishes. Hence the quadratic term is the same as for $`P+Q`$, and the product formula gives
```math
\mathcal E(P)\mathcal E(Q)=\mathcal E(P+Q)+2(H^\dagger-H)=\mathcal E(P+Q-H).
```
Finally, $`x=\mathcal E(P)`$ has the required Gram identity and dilation-group membership. Since $`u=\mathcal E(Q)`$ and $`P+Q-H=(y(c-r(c))-a(d-r(d)))sF`$, the identity $`\mathcal R_J(T)=\mathcal E(TJ)`$ gives the stated value of $`xu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L26-L38)

```lean
/-- Let J be hermitian invertible, aᴴJa = aᴴJy = 0, ye + 2bsaᴴJ = 1, (u, 1) ∈ `dilationGroup` a, r
any map. For some c, d, x = ex((a·r(d) − y·r(c))saᴴ) is unitary, (x, 1) ∈ `dilationGroup` a, xu =
ex((y(c − r(c)) − a(d − r(d)))saᴴ), ex = `Reduction.radicalElem`. -/
lemma radicalElem_spec {u : U J} (hu : (u, 1) ∈ dilationGroup a) (hJ : Jᴴ = J) (hJ' : IsUnit J) b s
  (r : _ → _) (ha : aᴴ * (J * a) = 0) (hy : aᴴ * (J * y) = 0) (h : y * e + 2 * b * s * aᴴ * J = 1) :
  ∃ c d, let x := radicalElem J ((a * r d - y * r c) * s * aᴴ)
  ∃ h, (U.of hJ' x h, 1) ∈ dilationGroup a ∧ x * u =
    radicalElem J ((y * (c - r c) - a * (d - r d)) * s * aᴴ) :=
  have R {w} (g : aᴴ * (J * w) = 0) (z : Matrix n n R) := by simpa [← eq_sub_iff_add_eq, hJ, hu.1]
    using congr(($h, $g, $gᴴ, $(u.2), $(u.2) * a, ($(u.2) * a)ᴴ, $hᴴ) <• z)
  let c := e * (u - 1 - a * (b * s)ᴴ * J * u) * b
  have : u = radicalElem J (y * c * s * aᴴ) := hJ'.mul_left_cancel (hJ'.mul_right_cancel (by
    linear_combination (norm := (simp [c, R ha]; grind))
      (e - 2 * c * s * aᴴ * J)ᴴ * hu.2 _ _ hy hy * e * J))
  ⟨c, -(y * r c * s)ᴴ * J * y * c, by simp +contextual [dilationGroup, Subgroup.ofDiv, *]; grind
    [R hy 1]⟩
```
