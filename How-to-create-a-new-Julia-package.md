# PkgTemplates

PkgTemplates is a Julia package for creating new Julia packages in an easy, repeatable, and customizable way.

## Package installation

The first time you use PkgTemplates in your environment, you need to install it.

```julia
julia> add PkgTemplates
```

## Module load

In order to use the module within the interactive `julia` environment, you can load it into the current scope:

```julia
julia> using PkgTemplates
```

## Package definition

Once the `PkgTemplates` have been loaded, you have to use its `Template` function to define a new package template.

The simplest template requires no arguments. You should have configured Git (at least) `user.name`, `user.email` and `github.user` set up globally with `git config --global`.

```julia
julia> t = Template()
```

In addition, some of the template information (`user`, `host`, `license`, `authors`, `dir`, `julia_version`, `ssh`, `dev`, `manifest` and `plugins`) can be customized.

### Plugins

Plugins are one of the the strengths of PkgTemplates's customization. 

**Gridap.jl** project use `TravisCI` (to generate the required files for Continuous Integration with TraviCI), and `Codecov` (to create the required files to code coverage measurement). `GithubPages` can be also used to integrate the  automated documentation generation.

## Package generation

To generate an already defined package, one can apply the `generate` function to the previously defined package.

```
julia> generate("MyPkg", t)
```
# Gridap.jl recommended template

```julia
julia> add PkgTemplates
julia> using PkgTemplates
julia> t = Template(;
           license="MIT",
           authors=["Your name", "Large Scale Scientific Computing"],
           julia_version=v"1.1",
           dir="~/code",
           ssh=true,
           plugins=[
               TravisCI(),
               Codecov(),
               GitHubPages(),
           ],
       )
julia> generate("MyPkg", t)
```

