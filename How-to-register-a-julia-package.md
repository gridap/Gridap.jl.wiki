## Registration process

The process of registering a Julia package is very easy thanks to the [JuliaRegistrator bot](https://github.com/JuliaRegistries/Registrator.jl).

1. Install the [JuliaRegistrator bot](https://github.com/JuliaRegistries/Registrator.jl) in your github repo/organization. Note: the bot is already installed in the [gridap](https://github.com/gridap) organization.

2. (Optional). Install the [Julia TagBot](https://github.com/apps/julia-tagbot) to automatically generate a release tag in your repo, once a new version is registered. Note: this bot is also already installed in the [gridap](https://github.com/gridap) organization.

3. Prepare your release (see instructions below). At least, edit the version number in the `Project.toml` file with the version you want to register (usually version 0.1.0 for new packages). Commit the changes.

4. Trigger the JuliaRegistrator bot: Open the github page of the commit corresponding the version you want to register. Make a comment to this commit mentioning the JuliaRegistrator bot as follows: `@JuliaRegistrator register()`. See an example [here](https://github.com/gridap/Gridap.jl/commit/32175fc2362f25bfd6f594a63f799b6effec8dd3#commitcomment-35339433). This will automatically create a PR in the Julia registry with an entry corresponding to the version you register.

5. Wait a couple of days until the PR is merged. Be patient.