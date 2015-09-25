Implementation details and results of nodal DG 1D.

Solving linear advection PDE:      

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/ad1d.png)

where f(u) = **a**u, **a** a real number.

For the first case we let **u_0 = sin(pi*x)**

##L2-error at t=0.1
The following shows the global L2-error at t=0.1 using different order N for the basis polynomials and number of elements K:
![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/l2norm.png)

| N\k | 2 | 4| 8 | 10 | 16 | 20 | 40 |
|----|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 3 | 1.70e-02 | 1.57e-03 | 1.71e-04 | 8.42e-05 | 1.85e-05 | 9.13e-06 | 1.06e-06 |
| 5 | 1.39e-04 | 5.55e-06 | 1.14e-07 | 4.58e-08 | 3.71e-09 | 1.26e-09 | 3.58e-11 |
| 7 | 5.01e-07 | 9.60e-09 | 5.68e-11 | 1.47e-11 | 4.92e-13 | 1.21e-13 | 1.33e-15 |
| 8 | 1.96e-08 | 1.10e-10 | 4.86e-13 | 2.39e-13 | 2.29e-14 | 7.38e-15 | 9.18e-16 |

##L2-error at t=0.5
The following shows the global L2-error at t=0.5 using different order N for the basis polynomials and number of elements K:
![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/l2norm.png)

| N\k | 2 | 4| 8 | 10 | 16 | 20 | 40 |
|----|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 8 | 1.96e-08 | 1.10e-10 | 4.86e-13 | 2.39e-13 | 2.29e-14 | 7.38e-15 | 9.18e-16 |
| 3 | 1.70e-02 | 1.57e-03 | 1.71e-04 | 8.42e-05 | 1.85e-05 | 9.13e-06 | 1.06e-06 |
| 5 | 1.39e-04 | 5.55e-06 | 1.14e-07 | 4.58e-08 | 3.71e-09 | 1.26e-09 | 3.58e-11 |
| 7 | 5.01e-07 | 9.60e-09 | 5.68e-11 | 1.47e-11 | 4.92e-13 | 1.21e-13 | 1.33e-15 |


![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/sinadvord3.gif)    
Example of advection of the sin fct, polynomials of order 3

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/riemannshock8.gif)     
Example of advection of the 1d riemann problem, polynomials of order 3
There's a problem with the BC :<

Full implementation is on the code and more details can be on "Nodal Discontinuous Galerkin Methods" by Jan S. Hesthaven.            

**Polynomial basis:** Jacobi polynomials     
**Time integration:** Runge Kutta 4th order         
**Flux:** Central or Upwind        