# Partially solved

This index records the cases for which the project manuscripts give an answer to the question as posed. *Partially solved* describes the scope claimed in those manuscripts. Litt’s own pages list [Problem 1](https://www.problemsilike.com/1) and [Problem 13](https://www.problemsilike.com/13) as open.

## Problem 1. Denominators of ordinary differential equations

**Zero-initial Painlevé II.** For each rational parameter $A$, let $y_A$ be the unique power series satisfying

$$
y_A''=2y_A^3+t y_A+A,\qquad y_A(0)=y_A'(0)=0.
$$

The manuscript gives the following classification.

| Parameter | Solution | Denominators |
| --- | --- | --- |
| $A\in3\mathbb Z$ | Rational and regular at the origin | Supported on finitely many primes |
| $A\in\mathbb Q\setminus3\mathbb Z$ | Transcendental | For a positive-density set of primes $p$, a denominator occurs by degree $p+1$ |

Here is how the denominator estimate answers the finite-window question. Write $M_p/p\to\infty$. Eventually $M_p\ge p+1$, so in the second row infinitely many primes already fail the integrality test within that window. In the first row, expansion of a rational function regular at zero gives integral coefficients outside a fixed finite set of primes. Thus the finite-denominator and superlinear-window implications both hold for this initial-value family. The rational solutions at integral parameters have a classical description. The manuscript’s arithmetic contribution is the first-obstruction polynomial and the resulting prime progressions. [Proof and prior work](https://github.com/FDmd233/litt-problem-1/blob/main/paper/main.tex) · [Exact coefficient checks](https://github.com/FDmd233/litt-problem-1/blob/main/verification/verify_pii_obstruction.py)

**Arbitrary-order Liouvillian solutions.** Suppose the rational ODE is ordinary at the rational initial jet and its solution is Liouvillian over the complex rational function field. The research draft claims that finite denominator-prime support implies algebraicity. Its proof audit identifies the affine-witness lemma and descent of constants as steps still requiring specialist verification. This result concerns the finite-denominator hypothesis. [Manuscript](https://github.com/FDmd233/litt-problem-1/blob/main/liouvillian/main.tex) · [Proof audit](https://github.com/FDmd233/litt-problem-1/blob/main/liouvillian/PROOF_AUDIT.md)

A separate draft treats the stronger finite-window question for a balanced cyclic family at its distinguished ordinary centre. The family, rational initial jets, classification test and outstanding review are specified in the [balanced cyclic proof collection](https://github.com/FDmd233/litt-problem-1/tree/main/research/balanced-cyclic).

## Problem 13. Exceptional convolution Tannaka groups

Litt asks for a subvariety $X$ of an abelian variety whose intersection complex has a prescribed simple Tannaka group. Two preprints give constructions for two of the four requested types.

| Group and representation | Subvariety | Proof |
| --- | --- | --- |
| $G_2$, dimension 7 | Normal theta surface in the Prym threefold of a shifted cyclic triple cover of an elliptic curve | [Manuscript, including specialization](https://github.com/FDmd233/litt-problem-13-g2/blob/main/Litt_Problem_13_G2_complete.tex) |
| $F_4$, dimension 26 | Image of the Fano surface of a smooth cubic threefold with a marked Eckardt point in an abelian fourfold | [Manuscript](https://github.com/FDmd233/litt-problem-13-f4/blob/main/Litt_Problem_13_F4.tex) · [Albert Hessian calculation](https://github.com/FDmd233/litt-problem-13-f4/blob/main/verification/verify_albert_hessian.py) |

Both manuscripts identify the full convolution Tannaka pair. The finite Hessian computation checks one lemma in the second construction. The other requested types are $E_7$ and $E_8$. [Original question and discussion](https://www.problemsilike.com/13)
