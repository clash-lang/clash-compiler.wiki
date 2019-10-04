# Git, Cabal, and GitHub

All development takes place on Github, so familiarity with `git` is helpful.

* Download and install [git](https://git-scm.com/downloads).
* Download and install [cabal-install-2.4 or cabal-install-head](https://launchpad.net/~hvr/+archive/ubuntu/ghc).

# Hacking

Install prerequisites:

```
$ sudo apt install build-essential g++-multilib iverilog
```

Download sources:
```
$ git clone https://github.com/clash-lang/clash-compiler.git
```

Go to clash-compiler dir:
```
$ cd clash-compiler
```

Pull also the necessary submodules (like `clash-prelude`):
```
git submodule update --init
```

Run:
```
$ cabal new-build all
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

__NB:__ The functions/commands mentioned above only work for single module designs.

Try to run VHDL and (System)Verilog generation on some of the files in the `tests/shouldwork` directory.

# Running the testsuite

1. Install [ghdl 0.31](http://sourceforge.net/projects/ghdl-updates/) or [ghdl dev](https://ghdl.readthedocs.io/en/latest/getting/LLVM.html) for your platform.
    * Ubuntu 16.04 users can download Debian packages [here](https://www.dropbox.com/sh/m7970aftogf9tco/AABqhGZvaSku11kDQqe1xLM4a?dl=0). Install with:
      * `dpkg -i gnat-4.8-base_4.8.2-8ubuntu3_amd64.deb`
      * `dpkg -i libgnat-4.8_4.8.2-8ubuntu3_amd64.deb`
      * `dpkg -i ghdl_0.31-1pgavin2~trusty2_amd64.deb`
    * Others: Build from source using the LLVM backend: https://ghdl.readthedocs.io/en/latest/getting/LLVM.html
      * Also see: https://github.com/clash-lang/clash-compiler/issues/136#issuecomment-451936704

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
3. Install __modelsim__; there is a free version available from Intel/Altera: https://www.altera.com/products/design-software/model---simulation/modelsim-altera-software.html
   At the moment, there is no __modelsim__ for OS X, which means that if you use OS X you will have to disable the SystemVerilog tests in the testsuite as those tests need __modelsim__.

4. Run the testsuite:
   
   ```
   $ cabal new-run -- clash-testsuite
   ```
   
   Note that if you didn't install ModelSim, you need to run with the SystemVerilog tests disabled:

   ```
   $ cabal new-run --fdisable-sv-tests -- clash-testsuite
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
   $ cabal new-build all
   $ cabal new-run -- clash-testsuite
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
   $ cabal new-build all
   $ cabal new-run -- clash-testsuite
   ... ensure the testsuite passes ...
   $ git push --force
   ```