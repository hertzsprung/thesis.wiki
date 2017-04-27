* Dynamical cores have several desirable numerical properties ([Staniforth & Thuburn 2012](https://doi.org/10.1002/qj.958))
  * conservation of mass, energy and angular momentum
  * accurate balance and adjustment
  * absence of computational modes
  * no spurious vorticity
  * better than first-order convergence
  * lack of grid imprinting

* Dynamical cores also have desirable computational properties
  * Time-to-solution (affected by time-step constraints)
  * Scalability (affected by halo size amongst other aspects)

Chris Eldred has a bunch more desirable properties from [his PDEs on the Sphere talk](https://www.dropbox.com/sh/7cd92ln6k3yxzki/AACtnG2vbWaPistfV19leFKia/Thursday/Session1?dl=0&preview=eldred.pdes2017.pdf).
  
1. Numerical models of the atmosphere and ocean are using increasingly fine horizontal mesh spacing, giving rise to several difficulties:
    * lat-lon meshes hinder computational scalability or constrain max time-steps
    * finer meshes resolve small-scale steep slopes that can degrade the quality of terrain-following meshes and increase advection and pressure gradient errors
    * uniform fine mesh spacing increases compute time and storage
2. This has motivated research into different approaches to meshing:
    * spherical, quasi-uniform horizontal meshes such as cubed-sphere meshes and icosahedral meshes
    * alternative vertical meshes such as cut cell meshes
    * mesh refinement and mesh adaptivity
3. But these alternative approaches come with their own difficulties:
    * it's less straightforward to obtain desirable properties on quasi-uniform meshes compared to lat-lon meshes ([Staniforth & Thuburn 2012](https://doi.org/10.1002/qj.958))
    * cut cell meshes can suffer from the small cell problem ([Klein et al. 2009](https://doi.org/10.1098/rsta.2009.0174)) and can reduce advection accuracy ([Steppeler & Klemp 2017](https://doi.org/10.1175/MWR-D-16-0308.1))
    * the Charney--Phillips vertical staggering is popular for models using structured meshes, but no Charney--Phillips formulation exists for arbitrary meshes that can arise from mesh refinement or mesh adaptivity

This PhD develops
1. an advection scheme that is accurate on many types of horizontal and vertical mesh.  The advection scheme conserves mass, is second-order convergent and does not produce grid imprinting.
2. a new type of vertical mesh that improves mesh quality compared to terrain-following meshes and cut cell meshes.  The mesh enables longer time-steps compared to cut cell meshes and improves the accuracy of hydrostatic balance compared to terrain-following meshes.
3. a generalisation of the Charney--Phillips vertical staggering that is suitable for arbitrary meshes

In addition, the PhD uses variants of the same numerical model to enable like-for-like comparisons across different types of mesh, different advection schemes and different staggerings of variables.
