Implementation details and results of nodal DG 1D.

Solving linear advection PDE: 

$$\frac{\partial u}{\partial t} + \frac{\partial f(u)}{\partial x} = 0$$

where f(u) = **a**u, **a** a real number.

For the first case we let **u_0 = sin(pi*x)**

The following shows the solutions at t=1 using different orders for the basis polynomials, compared to the real solution:








Full implementation is on the code and more details can be on "Nodal Discontinuous Galerkin Methods" by Jan S. Hesthaven.            

**Polynomial basis:** Jacobi polynomials     
**Time integration:** Runge Kutta 4th order         
**Flux:** Central or Upwind        
