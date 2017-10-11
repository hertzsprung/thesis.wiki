## Motivation

* using TF coordinate transforms, horizontal pressure gradients traditionally calculated in the computational domain, and this becomes inaccurate over steep slopes
  * metric terms, lack of cancellation ([Gary 1973](https://doi.org/10.1175/1520-0469(1973)030<0223:EOTEIT>2.0.CO;2); [Steppeler et al. 2002](https://doi.org/10.1175/1520-0493(2002)130<2143:NAMUAZ>2.0.CO;2))
  * causes spurious circulations ([Fast 2003](https://doi.org/10.1175/1520-0434(2003)018<1192:FOVCUT>2.0.CO;2))
* small cell problem (let's assume that we've already discussed this in a previous chapter)
* not all meshes are straightforward to construct:
  * SLEVE TF coordinate transform is non-monotonic if parameter values are poorly chosen (is this true of STF, too?)
  * cut cells are not so straightforward to construct (level set method)

We seek a type of mesh that
* is more accurate pressure gradients than terrain-following methods
* avoids the severe time-step constraints associated with arbitrarily small cut cells
* is straightforward to construct
