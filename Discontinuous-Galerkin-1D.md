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
![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/l2norm_t05.png)

| N\k | 2 | 4| 8 | 10 | 16 | 20 | 40 |
|----|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 3 | 3.97e-02 | 1.64e-03 | 2.72e-04 | 1.53e-04 | 3.94e-05 | 2.07e-05 | 2.70e-06|
| 5 | 3.50e-04 | 1.01e-05 | 2.56e-07 | 6.34e-08 | 2.01e-07 | 2.59e-07 | 3.53e-04|
| 7 | 3.83e-06 | 2.15e-08 | 1.94e-09 | 4.14e-09 | 8.43e-08 | 1.14e-06 | 2.63e+03|
| 8 | 1.61e-07 | 8.51e-10 | 1.09e-10 | 5.03e-10 | 5.39e-08 | 1.48e-06 | 1.16e+07|

#Using upwind, T=pi

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/t_pi_upwind.png)

| N\k | 2 | 4| 8 | 10 | 16 | 20 | 40 |
|----|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 8 | 4.16e-07 | 4.00e-10 | 2.85e-11 | 1.12e-11 | 6.74e-13 | 9.57e-13 | 2.50e-10 |
| 3 | 5.15e-03 | 2.77e-03 | 5.79e-04 | 3.05e-04 | 7.03e-05 | 3.36e-05 | 3.15e-06 |
| 5 | 6.01e-05 | 1.51e-05 | 7.17e-07 | 2.39e-07 | 2.10e-08 | 6.39e-09 | 1.47e-10 |
| 7 | 5.56e-07 | 4.00e-08 | 5.39e-10 | 1.30e-10 | 7.31e-12 | 2.93e-12 | 1.92e-12 |

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/sinadvord3.gif)    
Example of advection of the sin fct, polynomials of order 3

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/riemannshock8.gif)     
Example of advection of the 1d riemann problem, polynomials of order 3
There's a problem with the BC :<

Full implementation is on the code and more details can be on "Nodal Discontinuous Galerkin Methods" by Jan S. Hesthaven.            

**Polynomial basis:** Jacobi polynomials     
**Time integration:** Runge Kutta 4th order         
**Flux:** Central or Upwind

# Modal representation ssp5

| N\k | 2 | 4| 8 | 10 | 16 | 20 | 40 | 
|----|:---:|:---:|:---:|:---:|:---:|:---:|:---:| 
| 2 | 9.48e-02 | 1.33e-03 | 7.52e-05 | 4.04e-05 | 2.86e-06 | 1.07e-06 |  
| 3 | 4.44e-03 | 6.90e-04 | 7.01e-05 | 2.45e-05 | 2.58e-06 | 6.03e-07 |  
| 4 | 2.46e-04 | 1.39e-05 | 2.48e-06 | 6.19e-07 | 9.75e-08 | 5.45e-09 |  
| 5 | 4.74e-05 | 3.12e-06 | 2.39e-08 | 6.94e-10 | 1.56e-10 | 9.54e-11 |
![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/t01_convergence_modal.png)

# Nodal ssp5
| N\k | 2 | 4| 8 | 10 | 16 | 20 | 40 | 
|----|:---:|:---:|:---:|:---:|:---:|:---:|:---:| 
| 2 | 2.27e-01 | 2.45e-03 | 4.79e-04 | 1.31e-04 | 2.41e-05 | 1.41e-05 |  
| 3 | 2.03e-02 | 1.74e-03 | 6.52e-05 | 2.43e-05 | 2.83e-06 | 1.02e-06 |  
| 4 | 4.31e-03 | 2.01e-05 | 5.38e-07 | 1.23e-07 | 1.13e-08 | 3.66e-09 |  
| 5 | 1.97e-04 | 3.73e-06 | 6.93e-08 | 1.38e-08 | 6.42e-10 | 1.57e-10 |  

![](https://dl.dropboxusercontent.com/u/7825087/high-order-wiki/t01_convergence_nodal.png)