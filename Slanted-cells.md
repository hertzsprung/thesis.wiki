## Motivation

* using TF coordinate transforms, horizontal pressure gradients traditionally calculated in the computational domain, and this becomes inaccurate over steep slopes
  * metric terms, lack of cancellation ([Gary 1973](https://doi.org/10.1175/1520-0469(1973)030<0223:EOTEIT>2.0.CO;2);
[Mahrer 1984](https://doi.org/10.1175/1520-0493(1984)112<0918:AINAOT>2.0.CO;2);
Dempsey and Davis 1998;
[Steppeler et al. 2002](https://doi.org/10.1175/1520-0493(2002)130<2143:NAMUAZ>2.0.CO;2))
  * causes spurious circulations ([Fast 2003](https://doi.org/10.1175/1520-0434(2003)018<1192:FOVCUT>2.0.CO;2))
  * improvements to pressure gradient calculations:
    * [Mahrer 1984](https://doi.org/10.1175/1520-0493(1984)112<0918:AINAOT>2.0.CO;2)
    * [Shchepetkin and McWilliams 2003](https://doi.org/10.1029/2001JC001047) for the ocean
    * [Klemp 2011](https://doi.org/10.1175/MWR-D-10-05046.1)
    * [Zaengl 2012](https://doi.org/10.1175/MWR-D-12-00049.1) instead computes horizontal pressure gradients in the physical domain, but this means calculation is no longer compact
  * resting atmosphere tests help to isolate numerical errors associated with pressure gradient calculations
    * [Klemp 2011](https://doi.org/10.1175/MWR-D-10-05046.1) is the one we use
    * [Zaengl et al. 2004a](https://doi.org/10.1127/0941-2948/2004/0013-0069) does a model intercomparison
    * [Zaengl 2012](https://doi.org/10.1175/MWR-D-12-00049.1)
    * [Zaengl et al. 2004b](https://doi.org/10.1007/s00703-003-0056-5) semi-realistic, Alpine Inn Valley
* small cell problem (let's assume that we've already discussed this in a previous chapter)
* not all meshes are straightforward to construct:
  * SLEVE TF coordinate transform is non-monotonic if parameter values are poorly chosen (is this true of STF, too?)
  * cut cells are not so straightforward to construct (level set method)

We seek a type of mesh that
* is more accurate pressure gradients than terrain-following methods
* avoids the severe time-step constraints associated with arbitrarily small cut cells
* is straightforward to construct
