---
type: proposition
title: "Norm of the pairing at the end of the chain (conditional)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'The pairing at the end of the chain', (III.72)–(III.75), pp. 81–83"
depends_on: [hook_product_gaussian_norm, determinant_shift_isometry]
uses_definitions: [end_of_chain_pairing_inputs]
tags: [part-iii, size, conditional]
---

# Norm of the pairing at the end of the chain (conditional)

Let integer weights $\lambda_1\ge\dots\ge\lambda_\Psi$ and $\sigma_1\ge\dots\ge\sigma_\psi$ ($\Psi=\psi+1$) interlace, $\lambda_i\ge\sigma_i\ge\lambda_{i+1}$, with $\lambda_\Psi=\sigma_\psi$; $a_i=\sigma_i-\lambda_{i+1}$, $b_i=\lambda_i-\sigma_i$, $d_0=\sum a_i$, $\ell=\lambda_1-d_0$, $\Gamma=\lambda_1-\lambda_\Psi+\Psi$, $d_1=\sum_{i\le\psi}\min(\lambda_i-\lambda_{i+1},d_0)$. With $\xi=\prod_iD_i^{a_i}(D_i')^{b_i}$ and $\kappa=\|\xi\|_G^2/\|p_{\lambda'}\|_G^2$: $C\xi=p_{\sigma'}$, $C^*p_{\sigma'}=\xi/\kappa$, $CC^*=I/\kappa$ in the normalised norms, $\kappa\le\Gamma^{\Psi(\Psi-1)/2}$, and the integer $\vartheta$ of the source satisfies $|\vartheta|\le\Gamma^{\psi d_1}$. Under the inputs, the squared pairing on unit vectors is bounded by

$$
\exp\Big(-\sum_\rho\ell_\rho\log\mathcal T+\sum_\rho\big(2\psi d_{1,\rho}+\Psi(\Psi-1)/2\big)\log\Gamma_\rho\Big).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**The pairing at the end of the chain.** *This passage is conditional: the form of the last map, its level factor and the form of the final functional are inputs from the source, marked below.* Here the rank decreases from $\Psi=\psi+1$ to $\psi$, with $\psi\ge1$. The last map of the chain goes from polynomials of weight $\lambda$ on $\Psi$ by $\Psi$ matrices (the space $W_{\lambda'}$, in the notation $W_\nu$ above) to polynomials of weight $\sigma$ on $\psi$ by $\psi$ matrices (the space $W_{\sigma'}$); $\mathcal T$ is the level of Part II, §6.7. We give the calculation at one place. Let $\lambda_1\ge\cdots\ge\lambda_\Psi$ and $\sigma_1\ge\cdots\ge\sigma_\psi$ be the integer weights, with $\lambda_i\ge\sigma_i\ge\lambda_{i+1}$ and $\lambda_\Psi=\sigma_\psi$. Subtract their common last entry to get polynomial degrees $\lambda'_i,\sigma'_i$. In the polynomial spaces used above, divide each Gaussian norm by the Gaussian norm of the corresponding highest polynomial, $p_{\lambda'}$ or $p_{\sigma'}$. Set
$$
a_i=\sigma_i-\lambda_{i+1},\quad b_i=\lambda_i-\sigma_i,\quad
d_0=\sum_{i=1}^\psi a_i,\quad
\ell=\sum_{i=1}^\Psi\lambda_i-\sum_{i=1}^\psi\sigma_i=\lambda_1-d_0 . \tag{III.72}
$$
 The exponent $\ell$ uses the original integer weights.

Write the matrix of variables as its first $\psi$ rows and a last row $(z_1,\ldots,z_\psi)$, omitting its last column, whose degree is zero. Let $C$ extract the coefficient of $z_1^{b_1}\cdots z_\psi^{b_\psi}$ and project it orthogonally on the target weight space. Let $D_i$ be the upper left $i$ by $i$ minor and let $D_i'$ be that minor with row $i$ replaced by the last row. Put
$$
\xi=\prod_{i=1}^\psi D_i^{a_i}(D_i')^{b_i},\qquad
\kappa=\frac{\|\xi\|_G^2}{\|p_{\lambda'}\|_G^2}. \tag{III.73}
$$
 Then $C\xi=p_{\sigma'}$. Indeed the exponent $b_\psi$ forces every factor $D'_\psi$ to use $z_\psi$. Descending induction forces each $D'_i$ to contribute $z_iD_{i-1}$, with $D_0=1$. The remaining product is $p_{\sigma'}$.

The next identity is needed for the norm of $C$: $C^*p_{\sigma'}=\xi/\kappa$. The operator $C$ commutes with unitary substitutions on the first $\psi$ rows, as does its adjoint. Such an intertwiner also commutes with complex invertible row substitutions: differentiate on the unitary group and take complex linear combinations, since skew-Hermitian matrices span all matrices over $\mathbb C$. Thus $C^*p_{\sigma'}$ has row degrees $\sigma'_i$ in the first $\psi$ rows and is invariant under adding an earlier row to a later one among them. (Rows are meant here, where the definition of $W_\nu$ used columns: this step uses that $p_{\sigma'}$ has row degrees $\sigma'_i$ and is unchanged when an earlier row is added to a later one, as well as the corresponding properties for columns.) There is at most one such polynomial up to scalar in the weight space of the domain. Indeed, where the leading minors are nonzero, these row operations and the allowed column operations reduce the upper $\psi$ by $\psi$ matrix to a diagonal matrix. On this slice row and column degrees force a single monomial, $\prod_i X_{ii}^{\sigma'_i}z_i^{b_i}$. Polynomial identity extends uniqueness to all matrices. The polynomial $\xi$ has these properties, and pairing with $\xi$ gives the asserted scalar. The unitary row translates of $p_{\sigma'}$ span the target. To see this, any nonzero invariant orthogonal complement would contain a vector of lexicographically largest row degree among its diagonal torus weights. Adding an earlier row to a later one fixes this vector, since every nonconstant term of the substitution raises that weight. Reduction to a diagonal matrix as above now identifies this vector with a multiple of $p_{\sigma'}$. It could not lie in the complement. It follows by equivariance that $CC^*=I/\kappa$ on the target.

*The integral normalisation is an input from the source.* There the map is $\vartheta\kappa C$ (Lean: `brStd`, with the constant `brConst`), where $\vartheta$ is the following nonzero integer. For each $i\le\psi$ take all integers $v$ from $\lambda_{i+1}$ to $\min(\lambda_i,\lambda_{i+1}+d_0)$, omitting $\sigma_i$. Multiply $v-i-(\sigma_j-j)$ over these $i,v$ and over $1\le j\le\psi$. Interlacing gives $v-i>\sigma_j-j$ for $i<j$ and the reverse inequality for $i>j$. The omission excludes zero when $i=j$. Put $\Gamma=\lambda_1-\lambda_\Psi+\Psi$ and $d_1=\sum_{i=1}^\psi\min(\lambda_i-\lambda_{i+1},d_0)$. Each factor has absolute value at most $\Gamma$ and there are $\psi d_1$ of them. What the source shows to be integral is the transposed map $\vartheta\kappa C^*$ (Lean: `BranchMap`); the map $\vartheta\kappa C$ itself can have denominators. A map and its adjoint have the same norm, so the statements about norms here are not affected. By $CC^*=I/\kappa$, the squared norm of either map is $\vartheta^2\kappa$.

One can also bound $\kappa$ by the Gaussian calculation above. The two polynomials in its ratio, $\xi$ and $p_{\lambda'}$, have identical column degrees, and both are unchanged when a multiple of an earlier column is added to a later column. So both lie in $W_{\lambda'}$, the argument by $X=QR$ applies to both, and their radial factors cancel. Equal column degrees alone would not be enough. Every minor of a unitary matrix has absolute value at most one. In addition, the Gaussian hook formula and the radial moments give
$$
\kappa\le\left(\int_{U(\Psi)} |p_{\lambda'}(U)|^2\,dU\right)^{-1}
=\frac{1}{H(\lambda')}\prod_{i=1}^\Psi
\frac{(\lambda'_i+\Psi-i)!}{(\Psi-i)!}
\le\prod_{i=1}^\Psi {\lambda'_i+\Psi-i\choose \Psi-i}
\le \Gamma^{\Psi(\Psi-1)/2}. \tag{III.74}
$$
 The middle bound uses the row factorial lower bound for $H(\lambda')$.

*The level factor is taken from the source, not derived here* (Lean: `brAt`). At level $\mathcal T$ the map has the additional scalar $\varpi^{-\ell}$ with $|\varpi|^2=\mathcal T$ in orthonormal coordinates. Its squared norm is consequently $\mathcal T^{-\ell}\vartheta^2\kappa$. Factors at independent places multiply. Taking logarithms, the full bound is
$$
-\sum_\rho \ell_\rho\log\mathcal T+
\sum_\rho\bigl(2\psi d_{1,\rho}+\Psi(\Psi-1)/2\bigr)\log \Gamma_\rho . \tag{III.75}
$$
 The final functional pairs these images with the target by a weighted sum over lattice classes, with reciprocal stabilizer orders as weights. That it has this form is an input from the source. Cauchy--Schwarz for this finite sum gives precisely the same bound for the squared pairing on unit vectors. Here unit vectors are tuples indexed by the classes, of norm one in the weighted class norms $\sum_pw(p)\|f_p\|^2$ of the paragraph on sums over classes, with $w(p)$ the reciprocal stabilizer order; and the squared pairing is the squared absolute value of the sum over the classes $p$ of $w(p)$ times the inner product of the image of $f_p$ with the $p$th entry of the second tuple (Lean: `sum_pair_le`).

*What this proves, and what it assumes:* it proves that $CC^*=I/\kappa$ in the normalised norms, so that $\vartheta\kappa C$ and its adjoint have squared norm $\vartheta^2\kappa$, that $|\vartheta|\le\Gamma^{\psi d_1}$ and $\kappa\le\Gamma^{\Psi(\Psi-1)/2}$, and the displayed bound for the squared pairing; it assumes interlacing of the two weights with a common last entry, that the last map of the construction is $\vartheta\kappa C$ up to the level factor, that this factor is $\varpi^{-\ell}$, and that the final functional is the weighted sum over classes, and it does not substitute the actual weights into $\ell$ and $d_1$.
