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
         1. consolidate globals (move (almost) all non-const globals to `_PyRuntimeState`)
         2. interpreter isolation (move most of those globals down to `PyInterpreterState`)
      b. solve big blockers
         1. "objects exposed by C-API"
         2. "per-interpreter vs. shared memory allocators"
      c. add new C-API function/config for creating subinterpreters
   2. move the GIL to `PyInterpreterState`
* expose multiple interpreters via stdlib
   1. minimal stdlib module (or via concurrent.futures)
   2. mechanism for basic communication (and maybe simple sharing)
* multi-interpreter support in extension modules
```

The above is the essential work.  There is plenty of opportunity to optimize and expand once the foundation is complete.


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
* consolidate globals
   * [x] ...
   * [ ] (**not trivial**) deal with `_PyArgs_Parser`
   * [ ] ...
* interpreter isolation
   * [x] ...
   * [ ] (**not trivial**) address memory allocation API guarantees about the GIL
   * [ ] ...

### Immortal Objects

(This is mostly Eddie Elizondo's project.)

* [x] [PEP 683](https://peps.python.org/pep-0683/)
* [x] initial python-dev discussion
* [ ] final-ish edits (**Eddie**)
* [ ] final round of python-dev discussion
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

* [x] add per-interpreter module state (PEP 384)
* [x] add per-interpreter init/fini (PEP 489)
* [x] fix module state deficiencies (PEPs ...)
* [x] document how to implement support (PEP 630)
* [ ] determine how to help large extensions (e.g. numpy)
* [ ] ...


## Other

### Subinterpreter Bugs

* ...