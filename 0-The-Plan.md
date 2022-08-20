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
* per-interpreter vs. shared memory allocators - solved by using mimalloc (a thread-safe, performant allocator)
* impact on extension maintainers - solved with docs and by working directly with numpy, cython, etc.

### Current Status Report (2022-08-17)

<details>
   <summary>expand</summary>

...

Recently completed:

* ...

In process:

* (Eric) PEP 684 - moving the global runtime config to `_PyRuntimeState`, pending discussion with Victor
* (Eddie) PEP 683 - in final round of discussion
* (Eric) mimalloc - need to contact msvc team
* mimalloc - need status updates on the other 2 blockers
* isolating extension modules
* moving globals to _PyRuntimeState

Upcoming:

* (Eric) PEP 684 - implement new API, config, & capabilities/restrictions
* (Eric) PEP 684 - needs an update and final(?) round of discussion
* (Eric) PEP 683 - update C-API docs with clarifications about ref counts (in 3.11 too?)
* (Eric) explore concurrent.futures alternative to PEP 554
* (Eric) PEP 554 - needs a serious update and maybe a significant change
* (Eric) open dialog with numpy/cython/etc. (new discourse channel)

Other:

* we really need to enable the c-analyzer CI check
* stdlib extension modules can be fixed now, per [PEP 687](https://peps.python.org/pep-0687/)
* this includes multi-phase init, heap types, and not using `_Py_IDENTIFIER`

-- remaining global variables --

(Note: the total # of remaining globals dropped significantly recently because we cleaned up the c-analyzer whitelist a bit and moved the `PyModuleDef` and `_PyArg_Parser` globals to the ignore list.)

```
$ py3 Tools/c-analyzer/table-file.py Tools/c-analyzer/cpython/globals-to-fix.tsv
 --------------------------------------------------
  (271)       global objects to fix in core code
          92      exported builtin types (C-API)
   (16)           other exported builtin types
          16          Not in a .h file:
           2      private static builtin types
           8      static builtin structseq
         134      builtin exception types
           8      singletons
    (5)           cached - initialized once
           1          manually cached PyUnicodeObject
           1          holds strings
           3          other
    (6)           other
           4          initialized once
           2          state
 --------------------------------------------------
  (109)       global non-objects to fix in core code
   (46)           initialized/set once
           1          pre-allocated buffer
          31          during init
           2          set by embedders during init
          12          lazy
   (20)           unlikely to change after init (or main thread)
          11          through C-API
           4          REPL
           5          handling C argv
   (43)           state
          15          allocator
           2          pre-allocated memory
           2          local buffer
           2          linked list
          22          other
 --------------------------------------------------
   (58)       global objects to fix in builtin modules
          45      static types
   (13)           other
           1          statically initializd pointer to static type
           6          initialized once
           6          state
 --------------------------------------------------
   (21)       global non-objects to fix in builtin modules
           6      initialized once
          15      state
 --------------------------------------------------
  (207)       global objects to fix in extension modules
          55      static types
   (21)           non-static types - initialized once
           6          heap types
          15          exception types
   (95)           cached - initialized once
          11          _Py_IDENTIFIER (global)
          68          _Py_IDENTIFIER (local)
           3          manually cached PyUnicodeOjbect
          13          other - during module init
   (36)           other
          21          initialized once
          15          state
 --------------------------------------------------
   (53)       global non-objects to fix in extension modules
   (24)           initialized once
           2          pre-allocated buffer
          22          other
          29      state
 --------------------------------------------------
(total: 719)
```

Analysis:
* the total, 719, includes variables in core code, builtin modules, and stdlib extension modules
* there would be 459 globals left to resolve, once all the extension modules are multi-interpreter-compatible (PEP 687)
* of those 459, 297 are static types (including all the builtin exceptions) and 8 are singletons, all of which will become immortal
* that leaves 162 globals, of which there are 24 objects and 130 non-objects
* of the non-objects, 15 relate to the allocator (addressed with mimalloc) and 57 basically never change
* that leaves us with 58 non-object globals holding some sort of mutable state, none of which are all that tricky

</details>


## Major Projects

```
* per-interpreter GIL (Eric, et al)
* prerequisites for per-interpreter GIL
   * immortal objects (Eddie Elizondo) - solves "objects exposed by C-API"
   * incorporate mimalloc (Christian Heimes) - solves "per-interpreter vs. shared memory allocators"
* expose multiple interpreters via stdlib (Eric, et al)
* multi-interpreter support in extension modules (Petr, et al)
```

### Per-interpreter GIL

(See [PEP 684](https://peps.python.org/pep-0684/).)

* PEP 684
   * [x] write and publish
   * [x] initial python-dev discussion
   * [ ] final-ish edits
   * [ ] final round of python-dev discussion
   * [ ] submit to steering council
   * [ ] impl - move the global runtime config to `_PyRuntimeState` [gh-91120](https://github.com/python/cpython/issues/91120) [PR](https://github.com/python/cpython/pull/31771)
   * [ ] impl - split out interpreter config
   * [ ] impl - new API
   * [ ] impl - restrictions
   * [ ] impl - add new API
* runtime improvements
   * [x] clean up init (PEPs 432, 587)
   * [x] add `_PyRuntimeState`
   * [x] ... (lots of stuff already done)
   * [ ] ...
* tooling
   * [x] ... (lots of stuff already done)
   * [x] add Tools/c-analyzer
   * [ ] deal with the excluded files (in Tools/c-analyzer/cpython/_parser.py)
   * [ ] deal with globals that should have been found but weren't (in Tools/c-analyzer/cpython/globals-to-fix.tsv)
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
   * [ ] ...
* interpreter isolation
   * [x] ... (lots of stuff already done)
   * [ ] (**not trivial**) address memory allocator API guarantees about the GIL
   * [x] add per-interpreter state for static builtin types
   * [x] make tp_subclasses per-interpreter for static builtin types
   * [x] make tp_weaklist per-interpreter for static builtin types
   * [x] (**not trivial**) deal with `_PyArgs_Parser`
   * [ ] deal with `_Py_IDENTIFIER()` in extension modules
   * port builtin modules (see Modules/config.c)
      * [x] _abc, _ast, _codecs, _collections, _functools, _imp
      * [ ] ? _io
      * [x] _locale, _operator, _signal, _sre, _stat, _string, _symtable, _thread, _tokenize
      * [ ] ? _tracemalloc
      * [x] _warnings, _weakref, atexit
      * [ ] ? builtins
      * [x] errno, faulthandler, gc, itertools, marshal, posix, pwd
      * [ ] ? sys
      * [x] time
   * port stdlib extension modules (see [PEP 687](https://peps.python.org/pep-0687/) and [gh-84258](https://github.com/python/cpython/issues/84258))
      * [ ] _asyncio
      * [x] _bisect, _blake2, _bz2, _contextvars, _crypt, _csv
      * [ ] _ctypes
      * [ ] _curses
      * [x] _curses_panel
      * [ ] _datetime
      * [x] _dbm
      * [ ] _decimal
      * [ ] _elementtree
      * [x] _gdbm, _hashlib, _heapq, _json, _lsprof, _lzna, _multibytecodec, _multiprocessing, _opcode
      * [ ] _pickle
      * [x] _posixshmem, _posixsubprocess, _queue, _random, _scproxy, _sqlite, _ssl, _statistics, _struct
      * [ ] _tkinter
      * [x] _typing, _uuid, _winapi, _zoneinfo, array, audioop, binascii, cmath, fcntl, grp, math, md5, mmap, nis
      * [ ] ossaudiodev
      * [x] pyexpat
      * [ ] readline
      * [x] resource, select, sha1, sha256, sha3, sha512
      * [ ] socket
      * [x] spwd, syslog, termios, unicodedata, zlib
   * port test modules (maybe)
      * [x] _ctypes_test
      * [ ] _testbuffer
      * [ ] _testcapi
      * [ ] _testmultiphase
      * [ ] _testimportmultiple
      * [ ] _testinternalcapi
      * [ ] _xxsubinterpreters
      * [x] xxlimited, xxlimited_35, xxmodule, xxsubtype
   * isolate stdlib extension modules (ported but still have globals)
      * [ ] _lsprof (rotatingtree.c)
      * [ ] _multibytecodec
      * [ ] _ssl
      * [ ] _zoneinfo
      * [ ] array
      * [ ] nis
      * [ ] pyexpat
      * [ ] syslog
   * isolate test modules
      * [ ] xxlimited_35
      * [ ] xxmodule
      * [ ] xxsubtype
   * [ ] ...
   * [ ] 💥**move the GIL to PyInterpreterState**💥

### Immortal Objects

(This is mostly Eddie Elizondo's project.)

* [x] [PEP 683](https://peps.python.org/pep-0683/)
* [x] initial python-dev discussion
* [x] final-ish edits (**Eddie**)
* [x] start final round of python-dev discussion
* [ ] PEP: submit to steering council
* [ ] implementation (mostly complete)
* [ ] update C-API docs with clarifications about ref counts (in 3.11 too?)

### mimalloc

(This is mostly Christian Heimes' project.)

* [ ] ? PEP
* [x] working implementation
* [x] connect with Daan (mimalloc creator)
* [ ] fix: fails to build with PGO
* [ ] fix: leaking large blocks (**Christian**)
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
* [ ] ? add the PEP 630 info to the C-API docs
* [ ] determine how to help large extensions (reach out to numpy, cython)
* [ ] (probably) add some new C-API to solve pain points
* [ ] ...