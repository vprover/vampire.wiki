# Dependencies
Vampire has no external dependencies, but since early 2025 it includes a few separately-developed components as [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules). These are:
- [CaDiCaL](https://github.com/arminbiere/cadical), a SAT solver.
- [VIRAS](https://github.com/joe-hauns/viras/), a quantifier-elimination method.
- [Z3](https://github.com/Z3Prover/z3), an SMT solver.

CaDiCaL and VIRAS are integral to Vampire, but Z3 is optional - see "Adding Z3" below.

# Build
Vampire is built with the help of [CMake](https://cmake.org).
CMake does not run any build commands directly: instead, it can generate a number of different [output formats](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html), such as UNIX Makefiles.
If you are completely new to CMake, there is a [tutorial](https://cmake.org/cmake/help/latest/guide/user-interaction/index.html) for end-users.

A typical build on a UNIX-like system might look like this:
```shellsession
# ensure you are in the Vampire source directory
$ cd vampire
# make a fresh directory for the build files
$ mkdir build && cd build

# configure and generate build files
$ cmake ..
-- The C compiler identification is GNU 9.3.0
-- The CXX compiler identification is GNU 9.3.0
<snip>
-- Configuring done
-- Generating done
-- Build files have been written to: /tmp/build

# build Vampire
$ make
<snip>

# You now have a Vampire binary in bin/
$
```

# Adding Z3
Vampire can optionally link to a fixed version of the external Z3 library.

To do this, you should do the following *before* a Vampire build as above. If you have already built Vampire without Z3, make a new build directory.

```shellsession
$ cd vampire
# check out a specific version of Z3
$ git submodule update --init
$ cd z3

# following is a Z3 build - refer to z3/README-CMake.md
$ mkdir z3/build && cd z3/build
# configure single-threaded Z3 release build
$ cmake .. -DZ3_SINGLE_THREADED=1 -DCMAKE_BUILD_TYPE=Release
<snip>

# build Z3
$ make
<snip>

# you should now have some libz3.* files in z3/build
$

# now go and build Vampire as before!
```

Vampire's build system detects the presence or absence of `vampire/z3/build` and configures a Z3 or no-Z3 build accordingly.

Advanced use cases primarily for developers are [covered elsewhere](https://github.com/vprover/vampire/wiki/Building-with-CMake).