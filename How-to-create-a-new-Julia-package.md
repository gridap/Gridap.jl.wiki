# Create a julia package template

[PkgTemplates](https://invenia.github.io/PkgTemplates.jl/stable/) is a Julia package for creating new Julia packages in an easy, repeatable, and customizable way.

We provide here a short outline of the usage of this package. For more info, see the [official package documentation](https://invenia.github.io/PkgTemplates.jl/stable/).

## Package installation

The first time you use PkgTemplates in your environment, you need to install it.

```julia
# Type ] to enter in pgk mode
pkg> add PkgTemplates
```

If you have installed PkgTemplates some time ago, it is a good idea to update it.

```julia
pkg> up PkgTemplates
```

## Module load

In order to use the module within the interactive `julia` environment, you can load it into the current scope:

```julia
julia> using PkgTemplates
```

## Package definition

Once PkgTemplates have been loaded, you have to use its `Template` function to define a new package template.

The simplest template requires no arguments. You should have configured Git (at least) `user.name`, `user.email` and `github.user` set up globally with `git config --global`.

```julia
julia> t = Template()
```

In addition, some of the template information (`user`, `host`, `license`, `authors`, `dir`, `julia_version`, `ssh`, `dev`, `manifest` and `plugins`) can be customized.

To see all options of function `Template`, use the Julia help mode:

```julia
# Type ? to enter help mode
help?> Template
```

### Plugins

Plugins are one of the the strengths of PkgTemplates's customization. 

**Gridap.jl** project use `TravisCI` (to generate the required files for Continuous Integration with TraviCI), and `Codecov` (to create the required files to code coverage measurement). `GithubPages` can be also used to integrate the  automated documentation generation.

## Package generation

To generate an already defined package, one can apply the `generate` function to a previously defined package.

```julia
julia> generate("MyPkg", t)
```
# Gridap.jl recommended template

```julia
julia> using PkgTemplates
julia> t = Template(;
           license="MIT",
           authors=["Your name", "Large Scale Scientific Computing"],
           julia_version=v"1.1",
           dir=pwd(),
           ssh=true,
           plugins=[
               TravisCI(),
               Codecov(),
               GitHubPages(),
           ],
       )
julia> generate("MyPkg", t)
```

# Create a documentation template

[Documenter](https://juliadocs.github.io/Documenter.jl/stable) is a julia package for building documentation of julia projects.

Official [Documenter](https://juliadocs.github.io/Documenter.jl/stable) web page contains enough and clear information on how to create and develop documentation for julia projects. 

In this section we only enumerate the required steps to create from scratch a [Documenter] project in order to enable automatic documentation deployment for GitHub hosted projects using TravisCI.

1. Setup the folder structure ([+info](https://juliadocs.github.io/Documenter.jl/stable/man/guide/#Setting-up-the-Folder-Structure-1)) 
2. Create a TravisCI account ([+info](https://travis-ci.com/signin)) and accept to install it from GitHub([+info](https://github.com/settings/installations)).
3. Create a pair of SSH keys ([+info](https://juliadocs.github.io/Documenter.jl/stable/man/hosting/#SSH-Deploy-Keys-1)). Configure TravisCI and GitHub integration adding this keys to `settings`.
4. Configure TravisCI to add a new job to create the documentation ([+info](https://juliadocs.github.io/Documenter.jl/stable/man/hosting/#.travis.yml-Configuration-1)).
5. Edit the `make.jl` julia file to enable automatic deployment throught GitHub Pages (`gh-pages` branch) ([+info](https://juliadocs.github.io/Documenter.jl/stable/man/hosting/#The-deploydocs-Function-1))

# Posterior modifications
As the package `PkgTemplates` does not provide the recommended configuration of `TravisCI` (by the Gridap community). Once created the project with the previous template the CI configuration can be customized with the recommended modifications on the `.travis.yml` as following:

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