# Questions:
* [How do I run and install `clash` using `stack`](#how-do-i-run-and-install-clash-using-stack)
* [How do I run `clash` within a `cabal` sandbox?](#how-do-i-run-clash-within-a-cabal-sandbox)

## How do I run and install `clash` using `stack`?
You can _globally_ install `clash` using `stack` by:
*

## How do I run `clash` within a `cabal` sandbox?

Given the situation where:
* Your sandbox dir is: `./.cabal-sandbox`
* The code you want to compile is in: `./foo/bar`
* The module containing the `topEntity` function is: `Baz.hs`

To run in interactive mode do:
```
$ cabal exec clash -- --interactive
clash> :cd foo/bar
clash> :l Baz.hs
clash> :vhdl
```

To run in batch mode do:
```
$ cabal exec clash -- -ifoo/bar --vhdl foo/bar/Baz.hs
```