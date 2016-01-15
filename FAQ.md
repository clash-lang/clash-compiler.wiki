# Questions:
* [How do I run and install `clash` using `stack`?](#how-do-i-run-and-install-clash-using-stack)
* [How do I run the _development_ version of `clash`?](#how-do-i-run-the-development-version-of-clash)
* [How do I run `clash` within a `cabal` sandbox?](#how-do-i-run-clash-within-a-cabal-sandbox)

## How do I run and install `clash` using `stack`?

__NB: The following commands should _not_ be run in a directory containing a `stack.yaml` file__

You can _globally_ install `clash` using `stack` by:
```
$ stack setup --resolver=nightly
$ stack install --resolver=nightly clash-ghc
Run from outside a project, using implicit global project config
Using resolver: nightly specified on command line
Selected resolver: nightly-2015-11-23
...
Copied executables to /Users/baaijcpr/.local/bin:
- clash
```
What you should remember are: 
* The selected resolver, in the above case: `nightly-2015-11-23`
* The location of the `clash` executable, which in the above case is: `/Users/baaijcpr/.local/bin`

Now, given the situation where:
* The code you want to compile is in: `./foo/bar`
* The module containing the `topEntity` function is: `Baz.hs`

To subsequently run in interactive mode do:
```
$ cd foo/bar
$ stack exec --resolver=nightly-2015-11-23 -- /Users/baaijcpr/.local/bin/clash --interactive Baz.hs
clash> :vhdl
``` 

To run in batch mode do:
```
$ cd foo/bar
$ stack exec --resolver=nightly-2015-11-23 -- /Users/baaijcpr/.local/bin/clash --vhdl Baz.hs
```

## How do I run the _development_ version of `clash`?

__NB: The following instructions assume you have already installed a released version of `clash`__

* Download and install [git](https://git-scm.com/downloads).
* Download and install [stack](https://github.com/commercialhaskell/stack#readme).
* Clone the clash repository:

  ```
  $ git clone https://github.com/clash-lang/clash-compiler.git
  $ cd clash-compiler
  ``` 

* Install `clash` in the `clash-compiler` directory:

  ```
  $ stack build
  ```

Now, given the situation where:
* You are currently in the `./clash-compiler` directory.
* The code you want to compile is in the `../foo/bar` directory.
* The module containing the `topEntity` function is `Baz.hs`.

To run in interactive mode do:
```
$ stack exec -- clash --interactive
clash> :cd ../foo/bar
clash> :l Baz.hs
clash> :vhdl
```

To run in batch mode do:
```
$ stack exec -- clash --vhdl -i../foo/bar ../foo/bar/Baz.hs
```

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