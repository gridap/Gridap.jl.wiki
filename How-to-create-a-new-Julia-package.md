# Create a julia package template

[PkgTemplates](https://invenia.github.io/PkgTemplates.jl/stable/) is a Julia
package for creating new Julia packages in an easy, repeatable, and customizable
way. We provide here a short outline of the usage of this package with some remarks
**referred to version** `v.0.7.6`.

**NOTE:** [PkgTemplates](https://invenia.github.io/PkgTemplates.jl/stable/)
usage has significantly varied compared to versions older than `v.0.7`. You can
review the main changes at [Migrating To PkgTemplates 0.7+](https://invenia.github.io/PkgTemplates.jl/stable/migrating/).

## Package installation and usage

Read carefully the [User guide](https://invenia.github.io/PkgTemplates.jl/stable/user/),
especially the sections
[Template](https://invenia.github.io/PkgTemplates.jl/stable/user/#Template-1)
and [Plugins](https://invenia.github.io/PkgTemplates.jl/stable/user/#Plugins-1).

## Gridap.jl recommended template

```julia
    julia> import Pkg; Pkg.add("PkgTemplates")
    julia> using PkgTemplates
    julia> t = Template(;
            user="gridap",
            authors=["Your name <your-email>", "Large Scale Scientific Computing"],
            dir=pwd(),
            julia=v"1.1",
            plugins=[
                License(; name="MIT", path=nothing, destination="LICENSE.md"),
                CompatHelper(),
                Codecov(),
                TravisCI(),
                Documenter{TravisCI}(),
                Git(;
                    ignore=["*.jl.*.cov",
                            "*.jl.cov",
                            "*.jl.mem",
                            "*.code-workspace",
                            ".DS_Store",
                            "docs/build/",
                            "Manifest.toml",
                            "tmp/"],
                    ssh=true
                ),
            ],
        )
    julia> t("myPkg")
```

### OBSERVATIONS

1. The above configuration will create a package named `mypkg` on the `pwd()`
   folder with a *standard MIT license* (not the gridap one).
2. The user field of the template must be set to the organisation name. For
   instance, for Gridap packages to be published in the Gridap organisation we
   must set `user="gridap"`. It becomes clear why in point 3.
3. The above configuration *also* initialises a `git` repository at the `mypkg`
   folder. If you change directory to `mypkg` and run `git remote -v`, you
   should see that `origin`'s remote URL is set to
   `git@github.com:gridap/mypkg.jl.git` (ready to be published).

To use `github-ci` instead of `travis-ci`, substitute

```julia
    TravisCI(),
    Documenter{TravisCI}(),
```

by

```julia
    GitHubActions(;
        osx=false,
        windows=false,
        extra_versions=["1.4"],
    ),
    Documenter{GitHubActions}(),
```

## Posterior modifications
As the package `PkgTemplates` does not provide the recommended configuration of `TravisCI` (by the Gridap community). Once created the project with the previous template, modify `.travis.yml` as following:

```yml
# Documentation: http://docs.travis-ci.com/user/languages/julia/
language: julia
os:
  - linux
julia:
  - 1.0
  - 1.3
notifications:
  email:
    on_success: never
    on_failure: always
after_success:
  - julia -e 'using Pkg; Pkg.add("Coverage"); using Coverage; Codecov.submit(process_folder())'
jobs:
  include:
    - stage: Documentation
      julia: 1.3
      script: julia --project=docs -e '
          using Pkg;
          Pkg.develop(PackageSpec(path=pwd()));
          Pkg.instantiate();
          include("docs/make.jl");'
      after_success: skip
```

## Create a documentation template

[Documenter](https://juliadocs.github.io/Documenter.jl/stable) is a julia package for building documentation of julia projects.

Official [Documenter](https://juliadocs.github.io/Documenter.jl/stable) web page contains enough and clear information on how to create and develop documentation for julia projects. 

In this section we only enumerate the required steps to create from scratch a [Documenter] project in order to enable automatic documentation deployment for GitHub hosted projects using TravisCI.

1. Setup the folder structure ([+info](https://juliadocs.github.io/Documenter.jl/stable/man/guide/#Setting-up-the-Folder-Structure-1)) 
2. Create a TravisCI account ([+info](https://travis-ci.com/signin)) and accept to install it from GitHub([+info](https://github.com/settings/installations)).
3. Create a pair of SSH keys ([+info](https://juliadocs.github.io/Documenter.jl/stable/man/hosting/#SSH-Deploy-Keys-1)). Configure TravisCI and GitHub integration adding this keys to `settings`.
4. Configure TravisCI to add a new job to create the documentation ([+info](https://juliadocs.github.io/Documenter.jl/stable/man/hosting/#.travis.yml-Configuration-1)).
5. Edit the `make.jl` julia file to enable automatic deployment throught GitHub Pages (`gh-pages` branch) ([+info](https://juliadocs.github.io/Documenter.jl/stable/man/hosting/#The-deploydocs-Function-1))