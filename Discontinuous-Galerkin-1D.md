Implementation details and results of nodal DG 1D.

Solving linear advection PDE:      

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/ad1d.png)

where f(u) = **a**u, **a** a real number.

For the first case we let **u_0 = sin(pi*x)**

The following shows the global L2-error at t=0.5 using different order N for the basis polynomials and number of elements K:

| N\K | 2 |  4 | 8 | 10 | 16 | 20 | 40 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|3 | 0.03 | 8.7e-4 | 6.11e-5 | 2.92e-5 | 6.71e-6 | 3.35e-6 | 4.12e-7|
|5 | 3.67e-5| 5.95e-8| 2.90e-10 | 2.50e-10 | 3.27e-8 | 1.15e-6 | 13092.67 |
|7 | 7.17e-9| 8.77e-13 | 1.88e-12 |7.08e-11 | 7.03e-6 | 0.05 | 7.12e+23|


![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/sinadvord3.gif)    
Example of advection of the sin fct, polynomials of order 3

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/riemannshock8.gif)     
Example of advection of the 1d riemann problem, polynomials of order 3
There's a problem with the BC :<

Full implementation is on the code and more details can be on "Nodal Discontinuous Galerkin Methods" by Jan S. Hesthaven.            

**Polynomial basis:** Jacobi polynomials     
**Time integration:** Runge Kutta 4th order         
**Flux:** Central or Upwind        