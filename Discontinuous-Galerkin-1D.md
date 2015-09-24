Implementation details and results of nodal DG 1D.

Solving linear advection PDE:      

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/ad1d.png)

where f(u) = **a**u, **a** a real number.

For the first case we let **u_0 = sin(pi*x)**

The following shows the global L2-error at t=0.5 using different order N for the basis polynomials and number of elements K:

| N\K | 2 |  4 | 8 | 10 |
|---|:---:|:---:|:---:|:---:|
|3 | 0.029 | 8.7e-04 | 6.11e-05 | 2.92e-05 | 6.71e-06 | 3.35e-06 | 4.12e-07|
|5 | 3.67e-05| 5.95e-08| 2.90e-10 | 2.50e-10 | 3.27e-08 | 1.15e-06 | 13092.67 |
|7 | 7.17e-09| 8.77e-13 | 1.88e-12 |7.08e-11 | 7.03e-06 | 0.05 | 7.12e+23|

| N\K | 16 | 20 | 40 |
|---|:---:|:---:|:---:|
|3 | 6.71e-06 | 3.35e-06 | 4.12e-07|
|5 | 3.27e-08 | 1.15e-06 | 13092.67 |
|7 | 7.03e-06 | 0.05 | 7.12e+23|



![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/sinadvord3.gif)    
Example of advection of the sin fct, polynomials of order 3

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/riemannshock8.gif)     
Example of advection of the 1d riemann problem, polynomials of order 3
There's a problem with the BC :<

Full implementation is on the code and more details can be on "Nodal Discontinuous Galerkin Methods" by Jan S. Hesthaven.            

**Polynomial basis:** Jacobi polynomials     
**Time integration:** Runge Kutta 4th order         
**Flux:** Central or Upwind        