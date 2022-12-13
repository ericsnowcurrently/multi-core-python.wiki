# Topics
* [`_PyRuntimeState`](#breaking-down-pyruntimestate) (+ `PyInterpreterState` and `PyThreadState`)
* TBD: ([Initialization and Finalization](#initialization-and-finalization))
* TBD: ([How the Interpreter Works](#how-the-interpreter-works))
* TBD: ([Embedding](#embedding))

## Breaking Down `pyruntimestate`

The current version of `pystate.h`, which holds the struct definition for `pyruntimestate`, is [here](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h).

All links used are relative to the most recent commit hash of master as of the time of writing to preserve accurate information and line numbers. Most files directly related are location in the [Include/internal directory](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal).

The original motivation for moving pieces of the runtime state into an interpreter state is to more fully support the use of subinterpreters, though most of the changes necessary are beneficial outside of subinterpreter support in order to reduce cognitive load and unify states when working with runtime state as well as to solve some currently open bugs (which are referenced and identify later).

We'll break down all of the pieces of `pyruntimestate` along with the decisions as the where the piece should live (in runtime state, interpreter state, or somewhere in between).


### Initialization Variables
    int initialized;
    int core_initialized;
    PyThreadState *finalizing;

[[ref](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h#L149-L151)]

Location Decision: Runtime


### Interpreters
    struct pyinterpreters {
        PyThread_type_lock mutex;
        PyInterpreterState *head;
        PyInterpreterState *main;
        /* _next_interp_id is an auto-numbered sequence of small
           integers.  It gets initialized in _PyInterpreterState_Init(),
           which is called in Py_Initialize(), and used in
           PyInterpreterState_New().  A negative interpreter ID
           indicates an error occurred.  The main interpreter will
           always have an ID of 0.  Overflow results in a RuntimeError.
           If that becomes a problem later then we can adjust, e.g. by
           using a Python int. */
        int64_t next_id;
    } interpreters;

[[ref](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h#L153-L166)]

Location Decision: Runtime State


### XID Registry
    struct _xidregistry {
        PyThread_type_lock mutex;
        struct _xidregitem *head;
    } xidregistry;

[[ref](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h#L168-L171)]

Location Decision: Runtime State


### Exit Functions
    void (*exitfuncs[NEXITFUNCS])(void);
    int nexitfuncs;

[[ref](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h#L174-L175)]

Location Decision: ?

**Motivations and Notes**

`atexit` module: executed when runtime ends, calling all exit functions that have been defined before runtime clean-up occurs. This should probably make use of (or emulate the same behavior) how pending calls are processed.

`atexit` functions should be called at the end of the process, not the interpreter. They also must be tied to the subinterpreter that owns the objects on which the exit functions must be called.

Related to

- [bpo-6531](https://bugs.python.org/issue6531)

`atexit` should thus be called per interpreter at process finalization.


### Garbage Collector Runtime State
    struct _gc_runtime_state gc;

[[ref](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h#L177)]

Location Decision: Interpreter State

**Motivations and Notes**
If the garbage collector is indeed separate from memory allocation (we need to do some research on this), this can and should be moved to the interpreter state.

`_pyruntime` holds static variables that reference fields at runtime. Access sites must change to be relative to the interpreter.


### Warnings Runtime State
    struct _warnings_runtime_state warnings;

[[ref](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h#L178)]

Location Decision: Runtime state with local tracking

**Motivations and Notes**
There was discourse on how to approach this, landing in two alternatives:
warnings should be specific to an interpreter, or at least tracked on a
per-interpreter level, to protect objects.


### ceval Runtime State
    struct _ceval_runtime_state ceval;

[[ref](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h#L179)]


    struct _ceval_runtime_state {
        int recursion_limit;
        /* Records whether tracing is on for any thread.  Counts the number
           of threads for which tstate->c_tracefunc is non-NULL, so if the
           value is 0, we know we don't have to check this thread's
           c_tracefunc.  This speeds up the if statement in
           PyEval_EvalFrameEx() after fast_next_opcode. */
        int tracing_possible;
        /* This single variable consolidates all requests to break out of
           the fast path in the eval loop. */
        _Py_atomic_int eval_breaker;
        /* Request for dropping the GIL */
        _Py_atomic_int gil_drop_request;
        struct _pending_calls pending;
        struct _gil_runtime_state gil;
    };

[[ref](https://github.com/python/cpython/blob/1896793520a49a6f97ae360c0b288967e56b005e/Include/internal/ceval.h#L30-L45)]

Location Decision: --

**Motivation and Notes**
GIL must move down to interpreter state.

- Recursion Limit - `recursion_limit` ([L31](https://github.com/python/cpython/blob/1896793520a49a6f97ae360c0b288967e56b005e/Include/internal/ceval.h#L31))
  - Move down to interpreter state to support debugging (e.g. setting a `recursion_limit` on the subinterpreter of instance), but is this really necessary? Something we can defer to later without much trouble, at least.
  - Location Decision: Runtime state
- Tracing - `tracing_possible` ([L37](https://github.com/python/cpython/blob/1896793520a49a6f97ae360c0b288967e56b005e/Include/internal/ceval.h#L37))
  - Another good tool for debugging -- this could have both a runtime state setting as well as per-interpreter setting in order to support tracing where needed
  - Location Decision: Runtime and interpreter state
- Eval Breaker - `eval_breaker` ([L40](https://github.com/python/cpython/blob/1896793520a49a6f97ae360c0b288967e56b005e/Include/internal/ceval.h#L40))
  - This is an optimization in the ceval loop. Each iteration of the ceval loop (or possibly something like every nth time, need to double check this), it checks a few different conditions to decide whether to continue or not.
  - Location Decision: Interpreter state

### GIL-state Runtime State
    struct _gilstate_runtime_state gilstate;

[[ref](https://github.com/python/cpython/blob/a9d0b34a5c5d4fdc12bba4f9c1e314e6e132cc65/Include/internal/pystate.h#L180)]

Location Decision: Interpreter state, or runtime state with local tracking.

**Motivations and Notes**
The current `gilstate` allows for use of existing threads.

`gilstate` must still allow locking for communication between subinterpreters. See related BPOs.

Related to:

- [bpo-10915](https://bugs.python.org/issue10915)
- [bpo-15751](https://bugs.python.org/issue15751)
- (possibly another bpo)


## Initialization and Finalization

TBD


## How the Interpreter Works

TBD


## Embedding

TBD

