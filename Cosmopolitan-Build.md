[Cosmopolitan libc](https://justine.lol/cosmopolitan/) "makes C a build-anywhere run-anywhere language".

This is very appealing for us. Cosmopolitan also [supports](https://justine.lol/cosmopolitan/functions.html) a reasonable set of POSIX system calls - even on non-POSIX platforms. So we can write POSIXy C++ and release a single binary for many platforms and hardware architectures.

It takes some disk space and compute overhead to do this locally, so I wouldn't necessarily recommend it for development. But for releases, there is a manually-operated GitHub action that does what we need.