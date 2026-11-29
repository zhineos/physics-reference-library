# Henderson–Oitmaa–Ashley (1992): fcc third-order coefficients from weighted triangle traces

**Source:** J. A. Henderson, J. Oitmaa, M. C. B. Ashley, PRB **46**, 6328 (1992) [`HendersonOitmaaAshley1992`], Appendix B, p. 6335.

**Their series:** \(-\beta F/N=\ln z_0+\sum_r(\beta t)^r z_0^{-r}F_r\), with \(F_r=\sum f_{rpml}(y)(\beta U)^{p-r}x^m w^l\), \(x=e^{\beta\mu}\), \(y=e^{\beta h}\) and \(w=e^{-\beta U}\). The ten nonzero fcc entries \((p,m,l;f_{3pml}(1))\) are \((1,2,0;-96)\), \((1,2,1;96)\), \((1,4,1;96)\), \((1,4,2;-96)\), \((2,2,0;96)\), \((2,4,1;-96)\), \((3,1,0;16)\), \((3,2,0;-16)\), \((3,4,1;16)\) and \((3,5,2;-16)\). Hence
\[
F_3=16x-16x^2+\frac{96x^2}{\beta U}+O\big((\beta U)^{-2}\big)+O(w).
\]

**Prediction from the weighted triangle traces:** the projected third moment and the virtual-doublon cross trace of the doublon-free sector are proportional to \(C_3=\operatorname{Tr}h^3\), with grand-canonical coefficients \(A=(x+y-x^2-y^2)/z_0^3\) and \(B=2xy/z_0^3\). On the fcc lattice with \(h=-t\), \(C_3/N=-48t^3\). The traces give \((\beta t)^3[8A+48B/(\beta U)]\), with \(A=2x(1-x)/z_0^3\) and \(B=2x^2/z_0^3\) at zero field, which is identical to \(z_0^{-3}F_3\).

**Sign convention:** the paper prints its hopping term with \(+t\). However, the table's own \(U\to0\) limit equals the free-fermion triangle term \(-16s\,x(1-x)(1+x)^3\) only for actual hopping \(h=st\) with \(s=-1\). The tabulated coefficients therefore correspond to \(h=-t\).

```python
from decimal import Decimal as D, getcontext
getcontext().prec = 60
tab = [(1,2,0,-96),(1,2,1,96),(1,4,1,96),(1,4,2,-96),(2,2,0,96),(2,4,1,-96),
       (3,1,0,16),(3,2,0,-16),(3,4,1,16),(3,5,2,-16)]
def F3(x, u):
    w = (-u).exp()
    return sum(D(f) * u**(p-3) * x**m * w**l for p, m, l, f in tab)
for xs in ("0.3", "0.5", "2"):
    x = D(xs)
    print(xs, float(F3(x, D("1e-20"))), float(16*x*(1-x)*(1+x)**3))  # equal => h = -t
```

Output on 29 Nov 2026: `0.3 7.38192 7.38192`, `0.5 13.5 13.5` and `2 -864.0 -864.0`.

**Status:** the leading coefficients agree exactly. The \(U\to0\) check settles the sign convention, which the printed Hamiltonian leaves ambiguous.
