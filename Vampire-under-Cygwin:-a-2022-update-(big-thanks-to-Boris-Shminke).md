Here is the more or less complete list of steps
to build and run Vampire in a CASC mode on Cygwin:
* installed Cygwin packages: gcc-core, gcc-g++, make, cmake, python3
(needed only for Z3), cygrunsrv (needed only run Vampire with
semaphores)
* run Cygwin as administrator and run /usr/bin/cygserver-config (for
more details see
https://www.cygwin.com/cygwin-ug-net/using-cygserver.html)
* then run Cygwin normally for the following steps
** build Z3
** build Vampire with Z3
** run Vampire with --mode casc