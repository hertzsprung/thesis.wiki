## Motivation

* Dynamical cores have several desirable properties [Staniforth & Thuburn 2012](https://doi.org/10.1002/qj.958)
  * conservation of mass, energy and angular momentum
  * accurate balance and adjustment
  * absence of computational modes
  * no spurious vorticity
  * better than first-order convergence
  * lack of grid imprinting
  
### Meshes

* Many of these desirable properties are satisfied straightforwardly on latitude-longitude meshes, but such meshes hinder scalability on parallel computers (TODO: Matt Norman disagrees, says this is an orthogonal issue) ... they severely constrain the maximum time-step for Eulerian methods, or require communication between non-neighbouring computers for semi-Lagrangian methods.  These problems are getting worse with finer horizontal mesh spacing.
* Alternative, quasi-uniform meshes avoid these scalability/time-step limitations, but it is less straightforward to obtain all the desirable properties
* Of these alternatives, there is no consensus on which is preferable.  Many operational centres are hedging their bets by deferring this decision and developing numerical methods that are suitable for many types of mesh.

* UK Met Office is moving away from lat-lon, likely 
* DWD ICON is icosahedral
* ECMWF FVM is octahedral