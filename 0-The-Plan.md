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
* per-interpreter vs. shared memory allocators - ~solved by using mimalloc (a thread-safe, performant allocator)~
* impact on extension maintainers - solved with docs and by working directly with numpy, cython, etc.

### Current Status Report (2022-11-10)

<details>
   <summary>expand</summary>

...

Recently completed (and milestones reached):

* eliminated core use of `_Py_IDENTIFIER()` (thanks Kumar!)
* PEP 683 (immortal objects) accepted 🥳
* finished allocators analysis (move pymalloc state to interpreter) [branch](https://github.com/ericsnowcurrently/cpython/tree/try-per-interpreter-alloc)
* settled on opt-in for per-interpreter GIL support in extensions
* updated PEP 684 (and started new round of discussion)
* added `_PyInterpreterConfig` with existing settings (now granular) and `_Py_NewInterpreterFromConfg()`
* adjusted the optional per-interpreter restrictions (subprocess -> exec, add daemon threads, default to allowed for plain threads)
* discussion with numpy maintainers (has mostly shifted to one-off consultation) (thanks Petr!)

In process:

* (Eddie) PEP 683 - implementation
* (Eric) tooling - add c-analyzer CI check (globals)
* (Eric) PEP 684 - round 3 of discussions (final round?)
* (Daan) mimalloc - hooks for valgrind (mostly done), clang ASAN, etc.
* (Dong-hee, Kumar, others) isolating stdlib extension modules
* moving globals to `_PyRuntimeState`
   * (Eric) moving the allocators
* (Eric) explore concurrent.futures alternative to PEP 554
* (Eric) PEP 554 - needs a serious update and maybe a significant change

Blocked:

* (by PEP 684) move allocators from `_PyRuntimeState` to `PyInterpreterState` (has branch, mostly ready)
* (by PEP 684) extension module compatibility check (has PR, mostly ready)
* (by PEP 684) move the GIL to `PyInterpreterState` (has PR)

Upcoming:

* PEP 683 - docs updates
* PEP 683 - make more objects immortal
* PEP 684 - submit to steering council (may be delayed due to steering council elections)

Other:

* stdlib extension modules can be fixed now, per [PEP 687](https://peps.python.org/pep-0687/)
* this includes multi-phase init, and heap types

-- remaining global variables --

These will be either moved to `_PyRuntimeState`, moved to `PyInterpreterState`, or ignored (marked as safe).  Most that move to `_PyRuntimeState` will eventually be moved to `PyInterpreterState`.

(Note: the total # of remaining globals dropped significantly recently because we dropped `_Py_IDENTIFER()` usaged and cleaned up the c-analyzer whitelist a bit.)

```
$ python3 Tools/c-analyzer/table-file.py Tools/c-analyzer/cpython/globals-to-fix.tsv
 --------------------------------------------------
  (269)       global objects to fix in core code
          92      exported builtin types (C-API)
   (16)           other exported builtin types
          16          Not in a .h file:
           4      private static builtin types
           8      static builtin structseq
         134      builtin exception types
           8      singletons
    (2)           cached - initialized once
           1          manually cached PyUnicodeObject
           1          other
    (5)           other
           3          initialized once
           2          state
 --------------------------------------------------
  (117)       global non-objects to fix in core code
   (50)           initialized/set once
           1          pre-allocated buffer
          33          during init
           2          set by embedders during init
          14          lazy
   (20)           unlikely to change after init (or main thread)
          11          through C-API
           4          REPL
           5          handling C argv
   (47)           state
          15          allocator
           2          pre-allocated memory
           2          local buffer
           2          linked list
          26          other
 --------------------------------------------------
   (61)       global objects to fix in builtin modules
          46      static types
   (15)           other
           1          statically initializd pointer to static type
           8          initialized once
           6          state
 --------------------------------------------------
   (21)       global non-objects to fix in builtin modules
           6      initialized once
          15      state
 --------------------------------------------------
  (146)       global objects to fix in extension modules
          73      static types
   (21)           non-static types - initialized once
           6          heap types
          15          exception types
   (16)           cached - initialized once
           3          manually cached PyUnicodeOjbect
          13          other - during module init
   (36)           other
          21          initialized once
          15          state
 --------------------------------------------------
   (74)       global non-objects to fix in extension modules
   (45)           initialized once
           2          pre-allocated buffer
          43          other
          29      state
 --------------------------------------------------
(total: 688)
```

Analysis:
* the total, 688, includes variables in core code, builtin modules, and stdlib extension modules
* there would be 468 globals left to resolve, once all the extension modules are multi-interpreter-compatible (PEP 687)
* of those 468, 300 are static types (including all the builtin exceptions) and 8 are singletons, all of which will become immortal
* that leaves 160 globals, of which there are 22 objects and 138 non-objects
* of the non-objects, 15 relate to the allocator (which needs special attention) and 76 basically never change
* that leaves us with 47 non-object globals holding some sort of mutable state, none of which are all that tricky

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

* PEP 684
   * [x] write and publish
   * [x] initial python-dev discussion
   * [x] intermediate edits
   * [x] settle on a solution for the allocators
   * [x] decide about distinct per-interpreter GIL compatibility in extensions
   * [ ] final round of python-dev discussion
   * [ ] final edits
   * [ ] submit to steering council
   * pre-implementation
      * [x] add `_PyInterpreterConfig`
      * [x] add `_Py_NewInterpreterFromConfig()`
      * [x] update optional restrictions
      * [ ] ...
   * implementation - [gh-99113](https://github.com/python/cpython/issues/99113) (blocked until PEP 684 is accepted)
      * [ ] change private C-API to public
      * move state from `_PyRuntimeState` to `PyInterpreterState`
         * [ ] allocators [branch](https://github.com/ericsnowcurrently/cpython/tree/per-interpreter-alloc)
         * [ ] the GIL [PR](https://github.com/python/cpython/pull/99114)
         * [ ] ...
      * [ ] extension module restrictions [gh-98627](https://github.com/python/cpython/issues/98627) [PR](https://github.com/python/cpython/pull/99040)
      * [ ] make `PyInterpreterConfig` and `Py_NewInterpreterFromConfig()` public API
      * [ ] add `PyInterpreterConfig.own_gil`
      * [ ] docs additions
      * [ ] ...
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
   * [ ] enable CI check
   * bonus:
      * [ ] ? explicitly mark actually const globals as const that currently aren't marked (listed in ignored.tsv)
      * [ ] ? support non-GCC, non-linux
      * [ ] ? finish "c-analyzer.py data show" (from Tools/c-analyzer/table-file.py)
      * [ ] ? fix "c-analyzer.py data check" & add to CI
* consolidate globals (see Tools/c-analyzer/cpython/globals-to-fix.tsv)
   * [x] ... (lots of stuff already done)
   * [ ] finish consolidating globals to `_PyRuntimeState`
   * [ ] determine what parts of `_PyRuntimeState` make sense to move to `PyInterpreterState` regardless of a per-interpreter GIL
   * [ ] move those parts
   * [ ] ...
* interpreter isolation
   * [x] ... (lots of stuff already done)
   * port modules
      * (`grep -l PyMODINIT_FUNC {Python,Modules}/**/*.c | xargs grep -L PyModuleDef_Init`)
      * builtin modules (see Modules/config.c)
         * [x] _abc, _ast, _codecs, _collections, _functools, _imp
         * [ ] ? _io
         * [x] _locale, _operator, _signal, _sre, _stat, _string, _symtable, _thread, _tokenize
         * [ ] ? _tracemalloc
         * [x] _warnings, _weakref, atexit
         * [ ] ? builtins
         * [x] errno, faulthandler, gc, itertools, marshal, posix, pwd
         * [ ] ? sys
         * [x] time
      * stdlib extension modules (see [PEP 687](https://peps.python.org/pep-0687/) and [gh-84258](https://github.com/python/cpython/issues/84258))
         * [ ] _asyncio
         * [x] _bisect, _blake2, _bz2, _contextvars, _crypt, _csv
         * [ ] _ctypes
         * [ ] _curses
         * [x] _curses_panel
         * [ ] _datetime
         * [x] _dbm
         * [ ] _decimal
         * [ ] _elementtree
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
         * [ ] _xxsubinterpreters
         * [ ] _xxtestfuzz
         * [x] xxlimited, xxlimited_35, xxmodule, xxsubtype
   * isolate modules (ported but still have globals)
      * stdlib extension modules
         * [ ] _curses_panel
         * [ ] _lsprof (rotatingtree.c)
         * [ ] _multibytecodec
         * [ ] _ssl
         * [ ] _zoneinfo
         * [ ] array
         * [ ] nis
         * [ ] pyexpat
         * [ ] syslog
      * test modules
         * [ ] _testmultiphase
         * [ ] xxlimited_35
         * [ ] xxmodule
         * [ ] xxsubtype
   * [x] deal with `_Py_IDENTIFIER()` in stdlib extension modules
   * [ ] (**not trivial**) address memory allocator API guarantees about the GIL
   * [ ] move the allocators (https://github.com/ericsnowcurrently/cpython/tree/per-interpreter-alloc)
   * [x] add per-interpreter state for static builtin types
   * [x] make tp_subclasses per-interpreter for static builtin types
   * [x] make tp_weaklist per-interpreter for static builtin types
   * [x] (**not trivial**) deal with `_PyArgs_Parser`
   * [ ] move all other relevant state from `_PyRuntimeState` to `PyInterpreterState`
   * [ ] ...
   * [ ] 💥**move the GIL to PyInterpreterState**💥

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
   * [ ] finish & merge ([PR](https://github.com/python/cpython/pull/19474))
   * [ ] perform and publish final performance impact analysis
   * [ ] update C-API docs with clarifications about ref counts (in 3.11 too?)
   * [ ] add immortal check/fix to `tp_dealloc` for relevant types (e.g. singletons, `PyTypeObject`, `int`, `str`)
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
