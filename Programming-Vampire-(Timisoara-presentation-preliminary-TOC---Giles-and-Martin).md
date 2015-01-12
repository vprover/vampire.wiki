
Code overview
--------------------
- directory structure
	- look for "explanation" or add one / one per directory

	- root: Makefile, vampire.cpp, (other targets - mostly unmaintained/broken, but see vtest.cpp), Forwards.hpp, Global.cpp
	- directories = namespaces 
		- don't overuse
		- don't embed
	- Core: Shell, Lib, Kernel
	- Main mode: Saturation, InstGen, Tabulation
	- Functionality: Indexing, Inferences, SAT, DP, CASC
	- Helpers: Test, UnitTests, 
	- Other: API, Program, Parse, (Solving, Translator), VUtils

- Makefile
	- targets: vampire_dbg, vampire_rel, vampire, vampire_dbg_static...
	- each flag and branch combination has its own subdir for *.o files
	- automatically generated version.hpp (uses git to "decorate" version by comming hash / branch name?)
	- main supplied macros: VDEBUG, CHECK_LEAKS, USE_SYSTEM_ALLOCATION

- vampire.cpp
	- main entry point
	- parses options
	- there are several "modes"

- Shell::Options
	- How to get the value of an option
	- How to add a new option

- Shell, other
	- Preprocessing
	- Output
	- BFNT
	- Statistics
	- UIHelper

- Debug
	- Assertions -- see below
	- Tracing: CALL("Class:method") -- use in every (non-trivial) funtion

- Lib
	Allocator and memory
	- CLASS_NAME(...), USE_ALLOCATOR*(...), BYPASSING_ALLOCATOR, ...
	- (see also wiki on github)	
	- Allocator can be turned off; e.g. for valgrinding
	
	Utility classes and data sturcutures
	- Stack, DArray, ...
	
	Iterators
	- convetions, macro
	
	SmartPointers

	Environment

	TimeCounter and Timer

- Kernel 
	- Terms
	- Literals are terms
	- Term sharing
	- Units are clauses or formulas
	- Sorts, Theory
	- Ordering, Selection, Grounding, Substitution
	- MainLoop

- Saturation
	- SaturationAlgorithm
	- Discount, Otter, LRS
	- Clause containers
	- Splitter (big section on how AVATAR works)

- InstGen, see also Kernel/Grounder and Indexing/GroundingIndex

- Tabulation

- SAT
	- Current organisation briefly
	- New idea of organisation
	- Omit details

- Indexing
	- IndexManger
	- Kinds of index in use
	- Term vs Literal index
	- SubstitutionTree vs CodeTree
	- Usage i.e. TermQueryResultIterator

- Inferences
	- InferenceEngine - Forward, Backward, Immediate
	- Forward: 
	- Backward: 
	- Immediate: 

- Proofs
	- Clause.inference
	- Kernel/InferenceStore
	- Shell/UIHelper

- CASC, brief overview of CASCMode

- UnitTests

-------------------

Common programming idioms
	- static tempstruct (careful with recursion! not threadsafe -- but so far, we are single-threaded)
	- 

Workflow
	- debugging
	- testing (random tests on Condor)
	- vtest target for unit tests ( /UnitTests)
	- profiling (valgrind and kcachegring)
	- coverage
	- spidering?

Git
	- for tutorials see ...
	- start by "git clone ... " (how to find the repository adress on github)
	- Branches (lightweight in git, use of many [esp. private / repository-local] branches encouraged)
	- common commands: "git status", "git log", "git checkout -b", "gitk --all &", "git commit -am ..."

Github
	- https://github.com/easychair/vampire/
	- Pull requests
	- merge vs rebase 
	
	Wiki:
		- easily accesible place for sharing metainfo among the developers
		- currently a bit unpolished
		- but: "Attempted to use global new operator, thus bypassing Allocator!" error message, "Vampire under Cygwin", "Links to old documentation by Krystof", ...
	
	Issues:
		- currently two (half forgotten) bugreports and two feature requests
	
using STL?
	- currently discouraged (we have our own library, problems with Allocator)
	- custom allocator solution (see STLAllocator.hpp) and how vstring is defined

C++11
	- needs reasonably new gcc
	
	- http://en.wikipedia.org/wiki/C%2B%2B11
	- explicit overrides
	- move semantics?
	- lambdas for "functional style programming" (see also Meta)

Platforms
	- unix (make, gcc, git)
	- mac (use macports / Homebrew (http://brew.sh/) to get gcc, etc.; currently not compiling with clang)
	- Windows = cygwin (there is wiki)


Assertions
	- the main tool for "defensive programming" 
	- use as often as you can
	- avoid code with side effects in assertions (unless generally needed: ALWAYS, NEVER)
	- for more complex code use #ifdef VDEBUG or the DEBUG_CODE macro
	- see Assert.cpp for details
	- ASS, ASS_EQ, ASS_GE, ...
	
	- no warnings in _dbg (release has some, that's OK)

Editors / IDE's
	- emacs, eclipse (seems OK on mac), (netbeans on windows)
	- compile on the command line
	
	- integrated debugging ?

	- tracing module helps, "printf - debugging", (simple logging per module basis is up to you)

Comments
	- write comments
	(file / class - level comment mostly missing, but would be useful!)
	- doxygen style (what does that mean? link to tutorial / cheatsheet)

Namespaces & Headers
	- Forwards.hpp
	- using directive ("using namespace ..."  / using declaration "using Lib::Stack" / full qualification in headers?





