About libssr-py-feedstock
=========================

Feedstock license: [BSD-3-Clause](https://github.com/conda-forge/libssr-py-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/tjsego/libSSR

Package license: MIT

Summary: A library for stochastic simulation reproducibility

libSSR is an open-source software library designed to enhance the reproducibility of stochastic simulations.
libSSR provides tools that help researchers and developers ensure that their stochastic models yield consistent
and verifiable results across different runs and environments. This capability delivers critical reproducibility
for validation and peer review in computational domains where randomness plays a central role.


Current build status
====================


<table><tr><td>All platforms:</td>
    <td>
      <a href="https://dev.azure.com/conda-forge/feedstock-builds/_build/latest?definitionId=26443&branchName=main">
        <img src="https://dev.azure.com/conda-forge/feedstock-builds/_apis/build/status/libssr-py-feedstock?branchName=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-libssr--py-green.svg)](https://anaconda.org/conda-forge/libssr-py) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/libssr-py.svg)](https://anaconda.org/conda-forge/libssr-py) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/libssr-py.svg)](https://anaconda.org/conda-forge/libssr-py) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/libssr-py.svg)](https://anaconda.org/conda-forge/libssr-py) |

Installing libssr-py
====================

Installing `libssr-py` from the `conda-forge` channel can be achieved by adding `conda-forge` to your channels with:

```
conda config --add channels conda-forge
conda config --set channel_priority strict
```

Once the `conda-forge` channel has been enabled, `libssr-py` can be installed with `conda`:

```
conda install libssr-py
```

or with `mamba`:

```
mamba install libssr-py
```

It is possible to list all of the versions of `libssr-py` available on your platform with `conda`:

```
conda search libssr-py --channel conda-forge
```

or with `mamba`:

```
mamba search libssr-py --channel conda-forge
```

Alternatively, `mamba repoquery` may provide more information:

```
# Search all versions available on your platform:
mamba repoquery search libssr-py --channel conda-forge

# List packages depending on `libssr-py`:
mamba repoquery whoneeds libssr-py --channel conda-forge

# List dependencies of `libssr-py`:
mamba repoquery depends libssr-py --channel conda-forge
```


About conda-forge
=================

[![Powered by
NumFOCUS](https://img.shields.io/badge/powered%20by-NumFOCUS-orange.svg?style=flat&colorA=E1523D&colorB=007D8A)](https://numfocus.org)

conda-forge is a community-led conda channel of installable packages.
In order to provide high-quality builds, the process has been automated into the
conda-forge GitHub organization. The conda-forge organization contains one repository
for each of the installable packages. Such a repository is known as a *feedstock*.

A feedstock is made up of a conda recipe (the instructions on what and how to build
the package) and the necessary configurations for automatic building using freely
available continuous integration services. Thanks to the awesome service provided by
[Azure](https://azure.microsoft.com/en-us/services/devops/), [GitHub](https://github.com/),
[CircleCI](https://circleci.com/), [AppVeyor](https://www.appveyor.com/),
[Drone](https://cloud.drone.io/welcome), and [TravisCI](https://travis-ci.com/)
it is possible to build and upload installable packages to the
[conda-forge](https://anaconda.org/conda-forge) [anaconda.org](https://anaconda.org/)
channel for Linux, Windows and OSX respectively.

To manage the continuous integration and simplify feedstock maintenance
[conda-smithy](https://github.com/conda-forge/conda-smithy) has been developed.
Using the ``conda-forge.yml`` within this repository, it is possible to re-render all of
this feedstock's supporting files (e.g. the CI configuration files) with ``conda smithy rerender``.

For more information please check the [conda-forge documentation](https://conda-forge.org/docs/).

Terminology
===========

**feedstock** - the conda recipe (raw material), supporting scripts and CI configuration.

**conda-smithy** - the tool which helps orchestrate the feedstock.
                   Its primary use is in the construction of the CI ``.yml`` files
                   and simplify the management of *many* feedstocks.

**conda-forge** - the place where the feedstock and smithy live and work to
                  produce the finished article (built conda distributions)


Updating libssr-py-feedstock
============================

If you would like to improve the libssr-py recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`conda-forge` channel, whereupon the built conda packages will be available for
everybody to install and use from the `conda-forge` channel.
Note that all branches in the conda-forge/libssr-py-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@tjsego](https://github.com/tjsego/)

