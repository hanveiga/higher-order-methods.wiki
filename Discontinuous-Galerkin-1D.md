Implementation details and results of nodal DG 1D.

Solving linear advection PDE:      

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/ad1d.png)

where f(u) = **a**u, **a** a real number.

For the first case we let **u_0 = sin(pi*x)**

The following shows the solutions at t=1 using different orders for the basis polynomials, compared to the real solution:

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/sanitycheck.png)

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/sinadvord3.gif)    
Example of advection of the sin fct, polynomials of order 3

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/riemannshock8.gif)     
Example of advection of the 1d riemann problem, polynomials of order 3
There's a problem with the BC :<

Full implementation is on the code and more details can be on "Nodal Discontinuous Galerkin Methods" by Jan S. Hesthaven.            

**Polynomial basis:** Jacobi polynomials     
**Time integration:** Runge Kutta 4th order         
**Flux:** Central or Upwind        