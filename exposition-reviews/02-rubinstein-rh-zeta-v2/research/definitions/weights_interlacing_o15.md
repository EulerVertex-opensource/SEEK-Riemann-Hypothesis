---
type: definition
title: "Definition (O15: weights, and the interlacing condition)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Definition O15, p. 179"
depends_on: [algebraic_modular_forms_o14]
tags: [part-iii, objects]
---

# Definition (O15: weights, and the interlacing condition)

Transcribed from the source:

We cite the classification of the irreducible unitary representations of $U(r_1)$ (H. Weyl; [Wey25]; from memory). In such a representation the diagonal matrices $\mathrm{diag}(g_1,\dots,g_{r_1})$ have a common basis of eigenvectors, with eigenvalues $g_1^{\nu_1}\cdots g_{r_1}^{\nu_{r_1}}$ for lists of integers $\nu$. The list that is largest in the lexicographic order is the *highest weight*; it satisfies $\lambda_1\ge\dots\ge\lambda_{r_1}$, it determines the representation, and every such list occurs. In Example (1) it is $(\lambda_1)$; in Example (2) it is $(a+a',a')$. Multiplying a representation by $\det(g)^{a'}$ adds $a'$ to every $\lambda_i$. The *shifted weight* is the strictly decreasing list $\lambda^\circ_i=\lambda_i+\frac{r_1+1}2-i$; its entries lie in $\mathbb Z$ for $r_1$ odd and in $\mathbb Z+\frac12$ for $r_1$ even. The representation has dimension $\prod_{i<j}(\lambda^\circ_i-\lambda^\circ_j)/\prod_{j<r_1}j!$ (Weyl's dimension formula; Part II, §6.6); in Example (2) this is $a+1$. A *weight* for $\mathsf X$ is a choice of such a list $\lambda(\tau)$ at each $\tau\in\Phi$. Its representation of $U_\infty$ is the product of the corresponding representations $\rho_\tau$ of the factors: the space $W_\rho$ has as a basis the tuples $(w_\tau)_\tau$ of basis vectors of the spaces $W_{\rho_\tau}$, and $(g_\tau)_\tau$ acts by the Kronecker product of the matrices $\rho_\tau(g_\tau)$. The *branching rule* (Weyl; from memory): the representation of $U(r_1-1)$ with shifted weight $\psi$ occurs in the restriction of the representation of $U(r_1)$ with shifted weight $\xi$ exactly when the two lists *interlace*, $\xi_0>\psi_0>\xi_1>\dots>\psi_{r_1-2}>\xi_{r_1-1}$, and then it occurs once. (For example the representation of $U(3)$ with highest weight $(4,2,0)$, of dimension $27$, restricts to the sum of the nine representations of $U(2)$ with highest weights $(\lambda'_1,\lambda'_2)$, $4\ge\lambda'_1\ge2\ge\lambda'_2\ge0$, whose dimensions add up to $27$; script `o3_lattice.py`.) For a number $y$ and an integer $l\ge1$ write $\mathrm{bl}(y,l)$ for the list of $l$ numbers in arithmetic progression with step $1$ and middle point $y$.
