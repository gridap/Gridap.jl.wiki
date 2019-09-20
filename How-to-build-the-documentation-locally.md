The documentation generation system of [Gridap.jl](https://gridap.github.io/Gridap.jl/stable/) relies in [Documenter.jl](https://juliadocs.github.io/Documenter.jl/stable/) julia package. 

Assuming that your local **Gridap** clone is hosted in `$GRIDAP_DIR` directory. The documentation source code is located in `$GRIDAP_DIR/docs`. 

The documentation directory (`$GRIDAP_DIR/docs`) is itself a julia project. It contains its own `Project.toml` file, a `make.jl` julia file and some more content under `$GRIDAP_DIR/docs/src` directory.

Assuming also that you already has a julia version available in your local machine, to generate the **Gridap** documentation locally, you only have write down the following commands in your shell:

```shell
$ cd $GRIDAP_DIR
$ julia --project=docs/ -e 'using Pkg;                             # (1)
                            Pkg.develop(PackageSpec(path=pwd()));  # (2)
                            Pkg.instantiate();                     # (3)
                            include("docs/make.jl")'               # (4)
```

The first command sets your current directory to `$GRIDAP_DIR`.

The second command calls julia and generates the documentation in `$GRIDAP_DIR/docs/build` directory. In particular

1. Use the julia package manager (`Pkg`) in the current REPL session.
2. Make **Gridap** project available for development.
3. Resolve and install all required dependencies.
3. Generate the documentation.

After that process, you should be able to dive into your locally generated **Gridap** documentation. 

Please, open `$GRIDAP_DIR/docs/build/index.html`, using your preferred browser, to start exploring the docs.
