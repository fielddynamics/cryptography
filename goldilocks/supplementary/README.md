# The coupling polynomial

Stephen Nelson · Field Dynamics Research

[Read the eight-page illustrated paper](coupling-polynomial.pdf) · [Download the LaTeX sources, diagrams and Python checks](coupling-polynomial-source.zip)

## Connection to the Goldilocks prime

The paper studies the polynomial $f(K,s)=1+sK+K^2$ at $K=4$. Taking $s=-1$ and letting the argument vary gives the sixth cyclotomic polynomial, $f(X,-1)=X^2-X+1$. At $X=2^{32}$ it gives the field modulus used in the [Goldilocks NTT verifier](../../verify_eprint.py).

$$
f(2^{32},-1)=2^{64}-2^{32}+1.
$$

The paper explains how four-point Walsh–Hadamard transforms, Sierpiński matrices and a signed count arise in the geometric model. The NTT uses roots of unity in a finite field. Its coset-shift results are independent of the physical interpretation in this supplement.

## Reproduce the supplement

Extract the source archive, enter the extracted `coupling-polynomial` directory and run `python3 -B verify.py` with Python 3.10 or later and NumPy installed. The expected output ends with `76 checks passed.` The archive README gives the PDF build instructions.
