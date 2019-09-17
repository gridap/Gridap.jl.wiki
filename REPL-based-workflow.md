## Intro

This is a recommended workflow in order to boost productivity, when writing julia code using a conventional text editor (e.g., vim, emacs, gedit) and executing it via the Julia REPL (Read, Evaluate, and Print Loop).

## The Golden rule

The golden rule of the workflow is very simple: **DO NOT CLOSE THE JULIA REPL UNTIL IT IS STRICTLY NEEDED**. Each time you close the REPL most of the just-in-time (JIT) compiled code will be deleted. The next time you open the REPL all your code will be JIT-compiled again, causing a significant overhead for large projects.

## A simple scenario

Let us assume that we are coding in a file `code.jl` and we wand to execute it, see results, fix problems, execute it again, etc. The way you **don't want to do this** is using the Unix command line as follows:

```
$ julia code.jl #Execute code. Then, see results, edit code
$ julia code.jl #Execute code. Then, see results, edit code
# etc.
```

**The proper way to to this** is to open the Julia REPL only once and include code as many times as you want.
```
$ julia # Open REPL
julia> include("code.jl") #Execute code. Then, see results, edit code
julia> include("code.jl") #Execute code. Then, see results, edit code
# etc
```

In this way, most of the code will be JIT-compiled only the first time you include it, boosting your development workflow. In many cases it is recommended to enclose all the code in the file `code.jl` in a module. With this, we isolate each execution of the code.

## Working with a (large) project