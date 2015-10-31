#Git and GitHub

All development takes place on Github, so familiarity with `git` is helpful.

#Hacking

Download sources:
```
$ git clone https://github.com/clash-lang/clash-compiler.git
$ git clone https://github.com/clash-lang/clash-prelude.git
$ git clone https://github.com/clash-lang/ghc-tcplugins-extra.git
$ git clone https://github.com/clash-lang/ghc-typelits-extra.git
$ git clone https://github.com/clash-lang/ghc-typelits-natnormalise.git
```

Go to clash-compiler dir:
```
$ cd clash-compiler
```

Run:
```
$ cabal sandbox init
$ cabal sandbox add-source clash-lib
$ cabal sandbox add-source clash-vhdl
$ cabal sandbox add-source clash-verilog
$ cabal sandbox add-source clash-systemverilog
$ cabal sandbox add-source clash-ghc
$ cabal sandbox add-source ../clash-prelude
$ cabal sandbox add-source ../ghc-tcplugins-extra
$ cabal sandbox add-source ../ghc-typelits-extra
$ cabal sandbox add-source ../ghc-typelits-natnormalise
$ cabal install clash-ghc
```

Then to work interactively with the CLaSH compiler, run:
```
$ ./clash-dev
```

Once loaded in GHCi, use the functions:

```
genVHDL <FILENAME>
genSystemVerilog <FILENAME>
genVerilog <FILENAME>
```

To generate VHDL and (System)Verilog respectively.
__NB:__ Only works for single module designs.

Run VHDL and ,(System)Verilog generation on files in the `tests/shouldwork` directory.

# Running the testsuite

1. Install [ghdl](http://sourceforge.net/projects/ghdl-updates/) for your platform.
2. Install [iverilog](http://iverilog.wikia.com/wiki/Installation_Guide). Make sure the package you install comes with a version of the `vvp` program that supports the `-N` option.

   Some installation suggestions:
   * Ubuntu:

     ```
     $ sudo add-apt-repository ppa:team-electronics/ppa
     $ sudo apt-get update
     $ sudo apt-get install iverilog-daily
     ```

   * OS X:
     ```
     $ brew install icarus-verilog --HEAD
     ```
3. Build the testsuite:

   ```
   $ cabal sandbox add-source testsuite
   $ cabal install clash-testsuite
   ```
4. Run the testsuite:
   
   ```
   $ cabal exec clash-testsuite
   ```

# Supplying patches

Patches are only accepted through GitHub pull requests.

1. Following the [Hacking](#hacking) and [Running the testsuite](#running-the-testsuite) sections above.
2. Go to the [clash-compiler](https://github.com/clash-lang/clash-compiler/) GitHub repository page, and click on _Fork_.
   <img src=https://help.github.com/assets/images/help/repository/fork_button.jpg height=50 />
   
   This will create a new _remote_ `git` repository.
3. Add your forked repository as a new remote:

   ```
   $ git remote add <GITHUB_USERNAME> git@github.com:<GITHUB_USERNAME>/clash-compiler.git
   ```
4. Create a new branch in which you will be working on your patch:

   ```
   $ git checkout -b <BRANCH_NAME>
   ```
5. Start hacking.
6. Commit changes sensibly!

   ```
   $ git add -p
   ... add small changes ...
   $ git commit
   ... sensible commit message for small change ...
   $ git add -p
   ... small changes ...
   $ git commit
   
   etc.
   ```
7. Push to _your_ remote GitHub repository:
   
   ```
   $ git push -u <GITHUB_USERNAME> <BRANCH_NAME>
   ```
8. Hack some more
9. Commit and push some more:

   ```
   $ git add -p
   $ git commit
   $ git add -p
   $ git commit
   $ git push
   ```
10. Sync with central repository:
   
   ```
   $ git pull --rebase origin master
   ```
   
   Fix any conflicts that might arise.

   Then push to _your_ remote repository.

   ```
   $ git push
   ```

   If the above complains do:

   ```
   $ git push --force
   ```
11. Make sure the testsuite passes:

   ```
   $ cabal exec clash-testsuite
   ```
12. Create a pull request:
   
   * Go to `https://github.com/<GITHUB_USERNAME>/clash-compiler`
   * Select the \<BRANCH_NAME\> <img src=https://help.github.com/assets/images/help/branch/pick-your-branch.png height=150 />
   * Click the __Compare & review__ button <img src=https://help.github.com/assets/images/help/pull_requests/pull-request-start-review-button.png height=100 />
   * Click the __Create pull request__ button.

     <img src=https://help.github.com/assets/images/help/pull_requests/pull-request-review-page.png width=600 />
13. Updating the pull request:

   * Once you've created a pull request, any changes to your branch will automatically be added to the pull request.
   * To push your updated changes to your branch, always do:
   
   ```
   $ git pull --rebase origin master
   ... fix any conflicts ...
   $ cabal install clash-ghc clash-testsuite
   $ cabal exec clash-testsuite
   ... ensure the testsuite passes ...
   $ git push --force
   ```