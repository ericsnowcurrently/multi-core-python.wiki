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

### Current Status Report (2022-08-03)

<details>
   <summary>expand</summary>
...

* (Eric) PEP 384 - needs an update and final(?) round of discussion
* (Eddie) PEP 383 - needs an update and final round of discussion
* (Eric) PEP 554 - needs a serious update and maybe a significant change
* (Eric) mimalloc - need to contact msvc team
* mimalloc - need status updates on the other 2 blockers
* (Eric) tp_subclasses/tp_weaklist will soon be per-interpreter for static builtin types
* (Eric) moving the global runtime config to `_PyRuntimeState`, pending discussion with Victor
* (Eric) starting work on `_PyArgsParser` fixes
* we really need to enable the c-analyzer CI check
* stdlib extension modules can be fixed now, per [PEP 687](https://peps.python.org/pep-0687/)
* this includes multi-phase init, heap types, and not using `_Py_IDENTIFIER`

-- remaining global variables --

```
$ py3 Tools/c-analyzer/table-file.py Tools/c-analyzer/cpython/globals-to-fix.tsv
 --------------------------------------------------
  (328)       global objects to fix in core code
          92      exported builtin types (C-API)
   (15)           other exported builtin types
          15          Not in a .h file:
           2      private static builtin types
           8      static builtin structseq
         134      builtin exception types
           9      singletons
   (61)           cached - initialized once
           1          manually cached PyUnicodeObject
          54          _PyArg_Parser (holds tuple of strings)
           1          holds strings
           5          other
    (7)           other
           5          initialized once
           2          state
 --------------------------------------------------
   (94)       global non-objects to fix in core code
   (29)           initialized/set once
           1          pre-allocated buffer
          13          during init
          15          lazy
   (20)           unlikely to change after init (or main thread)
          11          through C-API
           4          REPL
           5          handling C argv
   (45)           state
          15          allocator
           2          pre-allocated memory
           2          local buffer
           2          linked list
          24          other
 --------------------------------------------------
  (140)       global objects to fix in builtin modules
          22      modules
          49      static types
    (5)           non-static types - initialized once
           3          structseq types
           2          exception types
   (52)           cached - initialized once
          52          _PyArg_Parser
   (12)           other
           6          initialized once
           6          state
 --------------------------------------------------
   (23)       global non-objects to fix in builtin modules
           8      initialized once
          15      state
 --------------------------------------------------
  (540)       global objects to fix in extension modules
          65      modules
          78      static types
   (34)           non-static types - initialized once
           3          structseq types
           6          heap types
          25          exception types
  (317)           cached - initialized once
          18          _Py_IDENTIFIER (global)
         149          _Py_IDENTIFIER (local)
           1          _Py_static_string
          12          manually cached PyUnicodeOjbect
         124          _PyArg_Parser
          13          other - during module init
   (46)           other
          31          initialized once
          15          state
 --------------------------------------------------
   (65)       global non-objects to fix in extension modules
   (36)           initialized once
           2          pre-allocated buffer
          34          other
          29      state
 --------------------------------------------------
(total: 1190)
```

Analysis:
* the total, 1090, includes variables in core code, builtin modules, and stdlib extension modules
* there would be 585 globals left to resolve, once all the extension modules are interpreter-compatible (PEP 687)
* of those 585, 300 are static types (including all the builtin exceptions) and 9 are singletons, all of which will become immortal
* there are also 22 globals holding module objects (in builtin modules)
* of the remaining 254, 106 are uses of argument clinic's `_PyArg_Parser`, which we're working on sorting out
* that leaves 148 globals, of which there are 32 objects and 116 non-objects
* of the non-objects, 15 relate to the allocator (addressed with mimalloc) and 56 basically never change
* that leaves us with 45 non-object globals holding some sort of mutable state, none of which are all that tricky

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
* runtime improvements
   * [x] clean up init (PEPs 432, 587)
   * [x] add `_PyRuntimeState`
   * [x] ...
   * [ ] ...
* tooling
   * [x] ... (lots of stuff already done)
   * [x] add Tools/c-analyzer
   * [x] ...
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
* consolidate globals
   * [x] ... (lots of stuff already done)
   * [ ] ...
* interpreter isolation
   * [x] ... (lots of stuff already done)
   * [ ] (**not trivial**) address memory allocator API guarantees about the GIL
   * [x] add per-interpreter state for static builtin types
   * [x] make tp_subclasses per-interpreter for static builtin types
   * [x] make tp_weaklist per-interpreter for static builtin types
   * [ ] (**not trivial**) deal with `_PyArgs_Parser`
   * [ ] deal with `_Py_IDENTIFIER()` in extension modules
   * [ ] move the global runtime config to `_PyRuntimeState` [gh-91120](https://github.com/python/cpython/issues/91120) [PR](https://github.com/python/cpython/pull/31771)
   * port builtin modules (see Modules/config.c)
      * [x] _abc
      * [x] _ast
      * [x] _codecs
      * [x] _collections
      * [x] _functools
      * [x] _imp (Python/import.c)
      * [ ] ? _io
      * [x] _locale
      * [x] _operator
      * [x] _signal
      * [x] _sre
      * [x] _stat
      * [x] _string (Objects/unicodeobject.c)
      * [x] _symtable
      * [x] _thread
      * [x] _tokenize
      * [ ] ? _tracemalloc
      * [x] _warnings
      * [x] _weakref
      * [x] atexit
      * [ ] ? builtins
      * [x] errno
      * [x] faulthandler
      * [x] gc
      * [x] itertools
      * [x] marshal
      * [x] posix
      * [x] pwd
      * [ ] ? sys
      * [x] time
   * port stdlib extension modules (see [PEP 687](https://peps.python.org/pep-0687/) and [gh-84258](https://github.com/python/cpython/issues/84258))
      * [ ] _asyncio
      * [x] _bisect
      * [x] _blake2
      * [x] _bz2
      * [x] _contextvars
      * [x] _crypt
      * [x] _csv
      * [ ] _ctypes
      * [ ] _curses
      * [x] _curses_panel
      * [ ] _datetime
      * [x] _dbm
      * [ ] _decimal
      * [ ] _elementtree
      * [x] _gdbm
      * [x] _hashlib
      * [x] _heapq
      * [x] _json
      * [x] _lsprof
      * [x] _lzna
      * [x] _multibytecodec
      * [x] _multiprocessing
      * [x] _opcode
      * [ ] _pickle
      * [x] _posixshmem
      * [x] _posixsubprocess
      * [x] _queue
      * [x] _random
      * [x] _scproxy
      * [x] _sqlite
      * [x] _ssl
      * [x] _statistics
      * [x] _struct
      * [ ] _tkinter
      * [x] _typing
      * [x] _uuid
      * [x] _winapi
      * [x] _zoneinfo
      * [x] array
      * [x] audioop
      * [x] binascii
      * [x] cmath
      * [x] fcntl
      * [x] grp
      * [x] math
      * [x] md5
      * [x] mmap
      * [x] nis
      * [ ] ossaudiodev
      * [x] pyexpat
      * [ ] readline
      * [x] resource
      * [x] select
      * [x] sha1
      * [x] sha256
      * [x] sha3
      * [x] sha512
      * [ ] socket
      * [x] spwd
      * [x] syslog
      * [x] termios
      * [x] unicodedata
      * [x] zlib
   * port test modules (maybe)
      * [x] _ctypes_test
      * [ ] _testbuffer
      * [ ] _testcapi
      * [ ] _testmultiphase
      * [ ] _testimportmultiple
      * [ ] _testinternalcapi
      * [ ] _xxsubinterpreters
      * [x] xxlimited
      * [x] xxlimited_35
      * [x] xxmodule
      * [x] xxsubtype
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
   * [ ] simplify
   * [ ] further python-dev discussion
   * [ ] submit to steering council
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