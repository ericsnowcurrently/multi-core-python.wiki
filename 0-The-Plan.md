> Pull in info from:
> 
> * https://github.com/ericsnowcurrently/multi-core-python/issues/78
> * https://github.com/ericsnowcurrently/multi-core-python/projects/4
> * https://github.com/ericsnowcurrently/multi-core-python/projects/2
> * https://github.com/ericsnowcurrently/multi-core-python/projects/1
> * https://github.com/ericsnowcurrently/multi-core-python/projects/6
> * https://github.com/ericsnowcurrently/multi-core-python/projects/5
> * https://github.com/orgs/python/projects/3/views/1


## High-level Plan

We're aiming for 3.12 (feature freeze [currently May 2023](https://peps.python.org/pep-0693/#schedule)).

```
* per-interpreter GIL
   1. prerequisites (in no particular order)
      a. deal with global variables
         1. tooling (identify globals; CI check)
         2. consolidate globals (move (almost) all non-const globals to `_PyRuntimeState`)
         3. interpreter isolation (move most of those globals down to `PyInterpreterState`)
      b. solve main blockers (see "Main Blockers" below)
      c. add new C-API function/config for creating subinterpreters
   2. 💥move the GIL to PyInterpreterState💥
* expose multiple interpreters via stdlib
   1. minimal stdlib module (or via concurrent.futures)
   2. mechanism for basic communication (and maybe simple sharing)
* multi-interpreter support in extension modules
```

The above is the essential work.  There is plenty of opportunity to optimize and expand once the foundation is complete.

### Main Blockers

These are all discussed in detail in [PEP 684](https://peps.python.org/pep-0684/).

* objects exposed in public C-API - solved with immortal objects
* per-interpreter vs. shared memory allocators - solved by ~using mimalloc (a thread-safe, performant allocator)~ tweaking the constraints and moving the object allocator to the interpreter
* fixing gilstate API - ???
* impact on extension maintainers - solved with docs and by working directly with numpy, cython, etc.

### Current Status Report (2023-02-06)

<details>
   <summary>expand</summary>

...

Recently completed (and milestones reached):

* finished consolidating most remaining globals to `_PyRuntimeState` (except "immortal" objects and globals in stdlib extensions)
* PEP 683 (immortal objects) status update (for final Steering Council approval)
* PEP 554 updates
* finished analysis of runtime state for per-interpreter GIL ([gh-100227](https://github.com/python/cpython/issues/100227#issuecomment-1350127392))
* finished analysis of GILState API
* submitted PEP 684 to Steering Council

In process:

* (Eddie) PEP 683 - final discussions with Steering Council (and then merge)
* (Eric) tooling - add c-analyzer CI check (globals)
* (Eric) PEP 684 - waiting on Steering Council
* (Daan) mimalloc - hooks for valgrind (mostly done), clang ASAN, etc.
* (Dong-hee, Kumar, others) isolating stdlib extension modules
* (Eric) explore concurrent.futures alternative to PEP 554

Blocked:

* (by PEP 684) move allocators from `_PyRuntimeState` to `PyInterpreterState` (has branch, mostly ready)
* (by PEP 684) isolate other global state that's sensitive to a per-interpreter GIL
* (by PEP 684) extension module compatibility check (has PR, mostly ready)
* (by PEP 684) move the GIL to `PyInterpreterState` (has PR)

Upcoming:

* PEP 683 - docs updates
* PEP 683 - make more objects immortal

Other:

* stdlib extension modules can be fixed now, per [PEP 687](https://peps.python.org/pep-0687/)
* this includes multi-phase init, and heap types

-- remaining global variables --

These will be either moved to `_PyRuntimeState`, moved to `PyInterpreterState`, or ignored (marked as safe).  Most that move to `_PyRuntimeState` will eventually be moved to `PyInterpreterState`.

(Note: between immortal objects and isolating stdlib extension modules, there aren't any global variables left to consolidate.)

```
$ python3 Tools/c-analyzer/table-file.py Tools/c-analyzer/cpython/globals-to-fix.tsv
 --------------------------------------------------
  (262)       global objects to fix in core code
          92      exported builtin types (C-API)
          16      other exported builtin types
           4      private static builtin types
           8      static builtin structseq
         134      builtin exception types
           8      singletons
 --------------------------------------------------
   (46)       global objects to fix in builtin modules
          46      static types
 --------------------------------------------------
  (138)       global objects to fix in extension modules
          72      static types
   (15)           non-static types - initialized once
           6          heap types
           9          exception types
   (16)           cached - initialized once
           3          manually cached PyUnicodeOjbect
          13          other - during module init
   (35)           other
          21          initialized once
          14          state
 --------------------------------------------------
   (73)       global non-objects to fix in extension modules
   (45)           initialized once
           2          pre-allocated buffer
          43          other
          28      state
 --------------------------------------------------
(total: 519)
```

Analysis:
* the total, 519, includes variables in core code, builtin modules, and stdlib extension modules
* there would be 310 globals left to resolve, once all the extension modules are multi-interpreter-compatible (PEP 687)
* of those 310, 302 are (mostly static) types (including all the builtin exceptions) and 8 are singletons, all of which will become immortal
* that leaves 0 globals to consolidate
* (state in `_PyRuntimeState` still needs to be isolated, i.e. moved or guarded by locks)

</details>


## Major Projects

```
* per-interpreter GIL (Eric, et al)
* prerequisites for per-interpreter GIL
   * immortal objects (Eddie Elizondo) - solves "objects exposed by C-API"
   * ~incorporate mimalloc (Christian Heimes) - solves "per-interpreter vs. shared memory allocators"~
* expose multiple interpreters via stdlib (Eric, et al)
* multi-interpreter support in extension modules (Petr, et al)
* runtime state improvements, incl. init/fini (Eric, Victor, Nick, et al)
```

### Per-interpreter GIL

(See [PEP 684](https://peps.python.org/pep-0684/).)

#### high-level:

before PEP 684 is accepted:

* port remaining stdlib extensions
* isolate appropriate runtime state to `PyInterpreterState` ([issue](https://github.com/python/cpython/issues/100227))
* fix existing bugs (incl. [gilstate API](https://github.com/python/cpython/issues/59956))
* CI check
* (finish immortal objects impl.)
* PEP 684

after PEP 684 is accepted:

(possibly do all this in a demo branch earlier)

* add locks around some runtime state ([issue](https://github.com/python/cpython/issues/100227))
* isolate some runtime state to `PyInterpreterState` ([issue](https://github.com/python/cpython/issues/100227))
* add new check to `ExtensionFileLoader` (including `PyInterpreterConfig` field, etc.)
* add new public API
* add `PyInterpreterConfig.own_gil`
* resolve GIL-related constraints on allocators API
* **move GIL to `PyInterpreterState`**
* docs

#### detailed TODO list:

* runtime improvements
   * [x] clean up init (PEPs 432, 587)
   * [x] add `_PyRuntimeState`
   * [x] ... (lots of stuff already done)
   * [ ] ~impl - move the global runtime config to `_PyRuntimeState` [gh-91120](https://github.com/python/cpython/issues/91120) [PR](https://github.com/python/cpython/pull/31771)~
   * [ ] ...
* tooling
   * [x] ... (lots of stuff already done)
   * [x] add Tools/c-analyzer
   * [ ] deal with the excluded files (in Tools/c-analyzer/cpython/_parser.py)
   * [x] deal with globals that should have been found but weren't (in Tools/c-analyzer/cpython/globals-to-fix.tsv)
   * [ ] solve bugs with globals in Tools/c-analyzer/cpython/ignored.tsv that should have been auto-ignored
   * [ ] ensure all globals are getting found
   * [ ] improve error message for failed check
   * [ ] improve CLI help
   * [x] enable CI check
   * bonus:
      * [ ] ? explicitly mark actually const globals as const that currently aren't marked (listed in ignored.tsv)
      * [ ] ? support non-GCC, non-linux
      * [ ] ? finish "c-analyzer.py data show" (from Tools/c-analyzer/table-file.py)
      * [ ] ? fix "c-analyzer.py data check" & add to CI
* consolidate globals (see Tools/c-analyzer/cpython/globals-to-fix.tsv)
   * [x] ... (lots of stuff already done)
   * [x] finish consolidating globals to `_PyRuntimeState` (ignoring "immortal" objects, stdlib extensions)
* interpreter isolation
   * [x] ... (lots of stuff already done)
   * [ ] fix `_io` module isolation [[PR](https://github.com/python/cpython/pull/102663)]
   * port modules
      * (`grep -l PyMODINIT_FUNC {Python,Modules}/**/*.c | xargs grep -L PyModuleDef_Init`)
      * builtin modules (see Modules/config.c)
         * [x] _abc, _ast, _codecs, _collections, _functools, _imp
         * [ ] _io [[issue](https://github.com/python/cpython/issues/101819)] [[PR](https://github.com/python/cpython/pull/101948)]
         * [x] _locale, _operator, _signal, _sre, _stat, _string, _symtable, _thread, _tokenize
         * [ ] _tracemalloc
         * [x] _warnings, _weakref, atexit
         * [ ] builtins
         * [x] errno, faulthandler, gc, itertools, marshal, posix, pwd
         * [ ] sys
         * [x] time
      * stdlib extension modules (see [PEP 687](https://peps.python.org/pep-0687/) and [gh-84258](https://github.com/python/cpython/issues/84258))
         * [x] _asyncio
         * [x] _bisect, _blake2, _bz2, _contextvars, _crypt, _csv
         * [ ] _ctypes
         * [ ] _curses [[issue](https://github.com/python/cpython/issues/101714)]
         * [x] _curses_panel
         * [ ] _datetime
         * [x] _dbm
         * [ ] _decimal
         * [x] _gdbm, _hashlib, _heapq, _json, _lsprof, _lzna
         * [ ] _msi
         * [x] _multibytecodec, _multiprocessing, _opcode
         * [ ] _pickle
         * [x] _posixshmem, _posixsubprocess, _queue, _random, _scproxy, _sqlite
         * [ ] _socket
         * [x] _ssl, _statistics, _struct
         * [ ] _tkinter
         * [x] _typing, _uuid, _winapi, _zoneinfo
         * [x] array, audioop, binascii, cmath, fcntl, grp, math, md5, mmap
         * [ ] msvcrt
         * [x] nis
         * [ ] ossaudiodev
         * [x] pyexpat
         * [ ] readline
         * [x] resource, select, sha1, sha256, sha3, sha512
         * [x] spwd, syslog, termios, unicodedata
         * [ ] winreg
         * [ ] winsound
         * [x] zlib
      * test modules (maybe)
         * [x] _ctypes_test
         * [ ] _testbuffer
         * [ ] _testcapi
         * [ ] _testimportmultiple
         * [ ] _testinternalcapi
         * [x] _xxsubinterpreters
         * [ ] _xxtestfuzz
         * [x] xxlimited, xxlimited_35, xxmodule, xxsubtype
   * isolate modules (ported but still have globals)
      * builtin modules
         * [ ] _collections
      * stdlib extension modules
         * [ ] _asyncio
         * [ ] _curses_panel
         * [ ] _elementtree
         * [ ] _lsprof (rotatingtree.c)
         * [ ] _multibytecodec
         * [ ] _ssl
         * [x] _zoneinfo
         * [ ] array
         * [ ] faulthandler ([issue](https://github.com/python/cpython/issues/101509))
         * [ ] nis
         * [ ] pyexpat
         * [x] syslog
         * [ ] tracemalloc ([issue](https://github.com/python/cpython/issues/101520))
      * test modules
         * [ ] _testmultiphase
         * [ ] xxlimited_35
         * [ ] xxmodule
         * [ ] xxsubtype
   * [x] deal with `_Py_IDENTIFIER()` in stdlib extension modules
   * [x] move the allocators (https://github.com/ericsnowcurrently/cpython/tree/per-interpreter-alloc)
   * [x] add per-interpreter state for static builtin types
   * [x] make tp_subclasses per-interpreter for static builtin types
   * [x] make tp_weaklist per-interpreter for static builtin types
   * [x] (**not trivial**) deal with `_PyArgs_Parser`
   * [x] immortalize the singleton objects
   * [x] immortalize the core/builtin static types
   * [x] immortalize interned strings (and global objects in `_PyRuntime.cached_objects`)  [[PR](https://github.com/python/cpython/pull/102887)]
   * [ ] isolate global state in `_PyRuntimeState` (some may make sense regardless of per-interpreter GIL)
      * [x] analyze ([gh-100227](https://github.com/python/cpython/issues/100227#issuecomment-1350127392); fill in the following sub-checklists)
      * [x] keep global (safely): `_PyRuntimeState.cached_objects.interned`  [[PR](https://github.com/python/cpython/pull/102858)]
      * [ ] move state to `PyInterpreterState`
         * [ ] `_PyRuntimeState.faulthandler`  [issue](https://github.com/python/cpython/issues/101509)
         * [ ] `_PyRuntimeState.tracemalloc`  [issue](https://github.com/python/cpython/issues/101520)
         * [ ] ~`_PyRuntimeState.allocators.obj_arena`  (effectively coupled to `_PyRuntime.obmalloc`)~
         * [x] `_PyRuntimeState.obmalloc`  [[issue](https://github.com/python/cpython/issues/101659)] [[PR](https://github.com/python/cpython/pull/101660)]
         * [x] `_PyRuntimeState.signals.default_handler`  (move to module state)
         * [x] `_PyRuntimeState.signals.ignore_handler`  (move to module state)
         * [x] `_PyRuntimeState.imports.lock`
         * [x] `_PyRuntimeState.imports.find_and_load`
         * [x] `_PyRuntimeState.dtoa`
         * [x] `_PyRuntimeState.dict_state.global_version`
         * [x] `_PyRuntimeState.dict_state.next_keys_version`
         * [x] `_PyRuntimeState.func_state.next_version`
         * [x] `_PyRuntimeState.types.next_version_tag`  (special-case for global/immortal types) [[issue](https://github.com/python/cpython/issues/95795)] [[PR](https://github.com/python/cpython/pull/102343)]
         * [x] `_PyRuntimeState.cached_objects.str_replace_inf`
         * [ ] ~(maybe) `_PyRuntimeState.cached_objects.interned` [[PR](https://github.com/python/cpython/pull/102339)]~
         * [x] Objects/object.c - `_Py_RefTotal` (sort of duplicated on runtime state)
      * [ ] (maybe) copy state to `PyInterpreterState` (where coexisting global/interpreter settings make sense)
         * [ ] ...
   * [ ] ...
   * bugs:
      * [ ] [gh-102251](https://github.com/python/cpython/issues/102251): fix refleak in test_imp
* PEP 684
   * [x] write and publish
   * [x] initial python-dev discussion
   * [x] intermediate edits
   * [x] settle on a solution for the allocators
   * [x] decide about distinct per-interpreter GIL compatibility in extensions
   * [x] find a solution for the gilstate API ([gh-59956](https://github.com/python/cpython/issues/59956))
   * [x] address any other non-trivial global state concerns (see [gh-100227](https://github.com/python/cpython/issues/100227#issuecomment-1350127392))
   * [x] final round of python-dev discussion
   * [x] final edits
   * [x] submit to steering council ([issue](https://github.com/python/steering-council/issues/167))
   * pre-implementation
      * [x] add `_PyInterpreterConfig`
      * [x] add `_Py_NewInterpreterFromConfig()`
      * [x] update optional restrictions
      * [ ] ...
   * implementation - [gh-99113](https://github.com/python/cpython/issues/99113) (blocked until PEP 684 is accepted)
      * [x] change private C-API to public
      * [ ] (**not trivial**?) address memory allocator API guarantees about the GIL
      * [ ] add granular locks to protect some of `_PyRuntimeState` (were protected by the GIL)
         * [ ] `_PyRuntimeState.exitfuncs`  (race in `Py_AtExit()`)
         * [ ] `_PyRuntimeState.nexitfuncs`  (race in `Py_AtExit()`)
         * [ ] `_PyRuntimeState.allocators`  ([`PyMem_SetAllocator()`](https://docs.python.org/3/c-api/memory.html#c.PyMem_SetAllocator) with "wrappers"; also when using [mem/obj allocators](https://docs.python.org/3.12/c-api/memory.html#allocator-domains))
         * [ ] `_PyRuntimeState.audit_hook_head`  (race in `PySys_AddAuditHook()`)
         * [ ] `_PyRuntimeState.ceval.perf`
         * [ ] Objects/longobject.c - (long_from_non_binary_base) `log_base_BASE`  (lazy)
         * [ ] Objects/longobject.c - (long_from_non_binary_base) `convwidth_base`  (lazy)
         * [ ] Objects/longobject.c - (long_from_non_binary_base) `convmultmax_base`  (lazy)
         * [ ] (maybe) Objects/object.c - `_Py_RefTotal` (also added to interpreter state)
         * [x] global objects (in `_PyRuntimeState.cached_objects`: interned dict, extensions cache)  [[PR](https://github.com/python/cpython/pull/102858)]
      * [x] add a granular lock for importing extension modules (will protect `_PyRuntimeState.imports.extensions` and `_PyRuntimeState.imports.last_module_index`)  [[branch](https://github.com/ericsnowcurrently/cpython/tree/global-extentions-import-lock)]
      * move state from `_PyRuntimeState` to `PyInterpreterState`
         * [ ] (maybe) allocators
         * [x] `_PyRuntimeState.tstate_current` (thread-local variable)
         * [ ] ...
         * [ ] 💥**the GIL**💥 [PR](https://github.com/python/cpython/pull/99114)
      * [ ] extension module restrictions [gh-98627](https://github.com/python/cpython/issues/98627) [PR](https://github.com/python/cpython/pull/99040)
      * [x] make `PyInterpreterConfig` and `Py_NewInterpreterFromConfig()` public API
      * [ ] add `PyInterpreterConfig.own_gil`
      * [ ] docs additions
      * [ ] ...


#### Remaining Work for beta1 with Time Estimates

<details>
<summary>(expand)</summary>

Estimates are in units of 1 day.  Time waiting for reviews is not included.
A trailing `*` indicates that additional work has already been done (e.g. there's a branch ready).

The current aggregate estimate is about ~64~ 62 days (~35~ 33 days if you leave out the extension modules).

(Estimates on porting are strictly guesses where there isn't a \*.)

```
isolate extension modules (29):

(see [gh-103092](https://github.com/python/cpython/issues/103092))

* ✅1* port _io (builtin)
* 3* port _tracemalloc (builtin)
* 1 port _ctypes
* 1 port _curses
* 1* port _datetime
* 1 port _decimal
* 1 port _msi
* ✅1* port _pickle
* ✅1 port _socket
* 1 ~port _tkinter~
* ✅1 port msvcrt
* 1 ~port ossaudiodev~
* 1 ~port readline~
* ✅1 port winreg
* ✅1 port winsound
* ✅1 isolate _asyncio
* ✅1* isolate _collections (builtin)
* 1 isolate _curses_panel
* ✅1 isolate _elementtree
* 1 ~isolate _lsprof~
* ✅1 isolate _multibytecodec
* ✅1* isolate _ssl
* ✅1 isolate array
* 2* isolate faulthandler (builtin)
* 1 ~isolate nis~
* ✅1 isolate pyexpat

other interpreter isolation (9):

* ✅1 immortalize the singleton objects
* ✅1 immortalize the core/builtin static types
* ✅1* immortalize global objects in `_PyRuntime.cached_objects` and interned strings
* ✅2* move `_PyRuntimeState.obmalloc` to `PyInterpreterState`
* ✅2* move `_PyRuntimeState.types.next_version_tag` to `PyInterpreterState`
* ✅1* move `_PyRuntimeState.cached_objects.interned` to `PyInterpreterState` (or make atomic)
* ✅1* move `_Py_RefTotal` to `PyInterpreterState`

per-interpreter GIL (22-23):

* 3 address memory allocator API guarantees about the GIL (e.g. wrap custom with locks?)
* 2 add a lock for modifying `_PyRuntimeState.allocators`
* 1 add a lock for `_PyRuntimeState.exitfuncs` and `_PyRuntimeState.nexitfuncs`
* 1 add a lock for `_PyRuntimeState.audit_hook_head`
* 1 add a lock for `_PyRuntimeState.ceval.perf`
* 1 add a lock for lazy PyLongObject global state (`log_base_BASE`, `convwidth_base`, `convmultmax_base`)
* 1 (maybe) add a lock for the global part of `_Py_RefTotal`
* 1* ~add a lock for global objects in `_PyRuntime.cached_objects` (interned dict, extensions cache)~
* ✅3* add a lock for importing extension modules
* ✅5 move `_PyRuntimeState.tstate_current` to a thread-local variable
* 2 add `PyInterpreterConfig.own_gil`
* 2* move the GIL to `PyInterpreterState`

other PEP 684 (3):

* ✅1 change private C-API to public
* 2 (maybe) add extra extension module restrictions
```

</details>

#### Remaining Work for 3.12

<details open>
<summary>(expand)</summary>

<BR/>

Per [PEP 693](https://peps.python.org/pep-0693/#schedule), the first release candidate is scheduled for July 31st.  Pretty much all of the following (minus docs) should be done by then.

* [x] [per-interpreter pending calls](https://github.com/python/cpython/issues/104812)  ([PR](https://github.com/python/cpython/pull/104813))
* [x] rename `PyInterpreterConfig.own_gil`  ([PR](https://github.com/python/cpython/pull/105619))
* [x] [address memory allocator API guarantees about the GIL (e.g. wrap custom with locks?)](https://github.com/python/cpython/issues/105766)  ([PR](https://github.com/python/cpython/pull/105619))
* [x] [tp_dict slot of static builtin types is NULL in 3.12, without mention in the changelog or an alternative](https://github.com/python/cpython/issues/105227)  ([PR](https://github.com/python/cpython/pull/105747))
* add granular locks (unlikely races)
   * [x] add a lock for modifying `_PyRuntimeState.allocators`
   * [x] add a lock for `_PyRuntimeState.exitfuncs` and `_PyRuntimeState.nexitfuncs`
   * [x] add a lock for `_PyRuntimeState.audit_hook_head`
   * [ ] ~add a lock for `_PyRuntimeState.ceval.perf`~
   * [ ] ~add a lock for lazy PyLongObject global state (`log_base_BASE`, `convwidth_base`, `convmultmax_base`)~
   * [ ] ~(maybe) add a lock for the global part of `_Py_RefTotal`~
* bugs
   * [x] [Fix Refleak in test_import](https://github.com/python/cpython/issues/102251)
   * [x] [Subinterpreters can load modules without subinterpreter support](https://github.com/python/cpython/issues/104621)
   * [ ] ~[sqlite callback functions can deadlock in Python subinterpreters](https://github.com/python/cpython/issues/101767)~ (not 3.12-specific)
   * [x] [fix interned strings](https://github.com/python/cpython/issues/106931)
* crashes
   * [x] [races during interp init/fini](https://github.com/python/cpython/issues/105699)
   * [ ] ([fixed already?](https://github.com/python/cpython/issues/104341))  [Race condition in subinterpreters during subinterpreter creation on Windows debug build](https://github.com/python/cpython/issues/100711)
   * [ ] ([fixed already?](https://github.com/python/cpython/issues/104341))  [Segmentation fault during the test__xxsubinterpreters test](https://github.com/python/cpython/issues/100981)
   * [ ] ~[`ob_type` not set properly for static types](https://github.com/python/cpython/issues/104614#issuecomment-1583678946)~
   * [ ] ~[allocator called without GIL held](https://github.com/python/cpython/issues/105690)~
* documentation
   * [x] [add entry for `Py_NewInterpreterFromConfig()` and `PyInterpreterConfig`](https://github.com/python/cpython/issues/107305)
   * [x] [update C-API "Sub-interpreter support" section about the consequences of a per-interpreter GIL](https://github.com/python/cpython/issues/107305)
   * [x] [add entry for `Py_mod_multiple_interpreters` module def slot](https://github.com/python/cpython/issues/107306)
   * [x] [add entry for `importlib.util._incompatible_extension_module_restrictions()`](https://github.com/python/cpython/issues/107307)
   * [x] [update refcount-related docs](https://github.com/python/cpython/issues/98154)
   * [x] [update singletons' docs about becoming imortal](https://github.com/python/cpython/pull/105195)
   * [x] [update `ExtensionFileLoader` entry about when imports may fail](https://github.com/python/cpython/issues/107307)
   * [x] [fix `Py_EndInterpreter()` (about holding GIL after)](https://github.com/python/cpython/issues/107305)
   * [ ] ~[clarify constraints on arena allocator](https://github.com/python/cpython/issues/101655)~
   * [ ] [add entries for PyInterpreterID API, etc.](https://github.com/python/cpython/issues/107784)

maybe finish isolating extension modules (see [gh-103092](https://github.com/python/cpython/issues/103092)):

* [ ] add a test  ([issue](https://github.com/python/cpython/issues/104289))
* [ ] port _tracemalloc (builtin)  ([issue](https://github.com/python/cpython/issues/101520))
* [ ] isolate faulthandler (builtin)  ([issue](https://github.com/python/cpython/issues/101509))
* [ ] port _ctypes  ([PR](https://github.com/python/cpython/pull/103612), [PR](https://github.com/python/cpython/pull/103932))
* [ ] port _datetime  ([PR](https://github.com/python/cpython/pull/30522))
* [ ] port _decimal  ([PR](https://github.com/python/cpython/pull/103381))

related:
* [Make the PyGILState API compatible with subinterpreters](https://github.com/python/cpython/issues/59956)
* [PR: Hang non-main threads that attempt to acquire the GIL during finalization](https://github.com/python/cpython/pull/28525)
* [destroy_gil() is not called over multiple Py_Initialize() / Py_Finalize() calls](https://github.com/python/cpython/issues/104324)
* [starting a thread in __del__ hangs at interpreter shutdown](https://github.com/python/cpython/issues/87950)

</details>


### Immortal Objects

(This is mostly Eddie Elizondo's project.  See [gh-84436](https://github.com/python/cpython/issues/84436).)

* [x] [PEP 683](https://peps.python.org/pep-0683/)
* [x] initial implementation (**Eddie**)
* [x] initial python-dev discussion
* [x] saturated refcounts
* [x] final-ish edits (**Eddie**)
* [x] start final round of python-dev discussion
* [x] final impl adjustments for <2% (**Eddie**)
* [x] PEP: submit to steering council (**update: accepted!**)
* implementation
   * [x] finish & merge ([PR](https://github.com/python/cpython/pull/19474))
   * [x] perform and publish final performance impact analysis
   * [ ] update C-API docs with clarifications about ref counts (in 3.11 too?)
   * [x] add immortal check/fix to `tp_dealloc` for relevant types (e.g. singletons, `PyTypeObject`, `int`, `str`)
* [ ] make more objects immortal

### mimalloc

(This is mostly Christian Heimes' project.)

(Note: this is no longer needed for the multi-core Python project, but we'll keep it here for continuity.)

* [ ] ? PEP
* [x] working implementation
* [x] connect with Daan (mimalloc creator)
* [x] fix: fails to build with PGO
* [x] fix: leaking large blocks (**Daan**)
* [ ] fix: integration with memory profilers, especially valgrand, asan (**Daan**)

### Expose Multiple Interpreters via Stdlib

(See [PEP 554](https://peps.python.org/pep-0554/).)

* PEP 554
   * [x] write and publish
   * [x] initial python-dev discussion
   * [ ] simplify (incl. moving "Deferred" section to some other doc)
   * [ ] further python-dev discussion
   * [ ] submit to steering council
* alternative: concurrent.futures
   * [ ] explore
   * [ ] maybe write a PEP
* extension module (low-level)
   * [x] implement interpreter management
   * [x] implement channels
   * [x] merge as `test.support._xxsubinterpreters`
   * [ ] ...
   * [ ] rename to `_interpreters`
* Python module
   * [ ] ...

### Multi-interpreter Support in Extension Modules

* [x] add per-interpreter module state (PEPs 384 & 3121)
* [x] add per-interpreter init/fini (PEP 489)
* [x] fix module state deficiencies (PEPs ...)
* [x] document how to implement support (PEP 630)
* [x] add the PEP 630 info to the C-API docs
* determine how to help large extensions (reach out to numpy, cython)
   * [x] initial discussion with numpy
   * [ ] solve extension-specific process-global resources (https://discuss.python.org/t/20668, https://discuss.python.org/t/20663)
   * [ ] (probably) add some new C-API to solve pain points
* [ ] deal with `_Py_IDENTIFIER()` in external (community) extension modules
* [ ] ...
