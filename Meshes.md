## Types of mesh
### Horizontal

At the very least mention:
* lat-lon
* cubed-sphere
* icosahedral
* cite staniforth-thuburn2012 for more exhaustive discussion

### Vertical

Mention
* terrain-following (at least BTF, SLEVE, optimised SLEVE)
* cut cells and some methods to alleviate the small cell problem
* Eta model? step orography
* anything else? chimera? conformal mapping?

## Meshes used in real world models

* Many of these desirable properties are satisfied straightforwardly on latitude-longitude meshes, but such meshes hinder scalability on parallel computers (TODO: Matt Norman disagrees, says this is an orthogonal issue) ... they severely constrain the maximum time-step for Eulerian methods, or require communication between non-neighbouring computers for semi-Lagrangian methods.  These problems are getting worse with finer horizontal mesh spacing.
* Alternative, quasi-uniform meshes avoid these scalability/time-step limitations, but it is less straightforward to obtain all the desirable properties
* Of these alternatives, there is no consensus on which is preferable.  Many operational centres are deferring this decision and developing numerical methods that are suitable for many types of mesh.

* UK Met Office is moving away from lat-lon, likely to a type of cubed-sphere mesh [TODO: citation]
* DWD ICON is icosahedral
* ECMWF FVM is octahedral, but supports any mesh type ([Smolarkiewicz et al. 2016](https://doi.org/10.1016/j.jcp.2016.03.015))
* GEM is ying-yang
* what about spectral models?  

More models, maybe see [Saito 2007](https://doi.org/10.2151/jmsj.85B.271)

* operational models:
  * GRAPES (China) is lat-lon I think ([XueSheng et al. 2007](https://doi.org/10.1007/s11430-007-0124-7))
  * KIM (Korea) is cubed-sphere ([Yi & Park 2017](https://doi.org/10.1016/j.jcp.2017.02.067))
  * NCEP GFS?

* research models:
  * [DYNAMICO](http://www.lmd.polytechnique.fr/~dubos/DYNAMICO/) uses icosahedra, set to replace LMDZ4 which uses lat-lon mesh
  * CAM?
  * FV3?
  * NICAM (Japan)?
  * HOMME?
  * MPAS?
  * WRF?
  * ASAM?