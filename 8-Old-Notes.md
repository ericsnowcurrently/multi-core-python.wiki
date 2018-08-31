* "interpreters" API
* API resources
* C-API
* interp state
* globals
* PEP 432

## "interpreters" API

### "_interpreter" module (low-level)
(inspired by _threading)

* get_stack_size() -> int
* set_stack_size(size)
* enumerate() -> IDs?
* current() -> ID?
* get_info(id)
* create() -> ID?
* run(id, target, args=(), kwargs=None)
* destroy(id)

### "interpreter" module (high-level)
(inspired by threading)

* active_count() -> int
* current_subinterpreter() -> Interpreter
* get_ident() -> ID
* enumerate() -> list of Interpreter
* main_interpreter() -> Interpreter
* settrace(func)
* running -> SubinterpreterExecution
* stack_size(size=None)

`class Interpreter()`
* (classmethod) from_id(cls, id)
* ident -> string
* exitcode -> int        ???
* running -> bool
* is_alive() -> bool
* run(func_or_code, args=(), kwargs=None, name=None) -> SubinterpreterExecution
* join(timeout=None)
* destroy()

`class SubinterpreterExecution(group=None, target=None, name=None, args=(), kwargs=None, *, daemon=None)`
* name -> str
* daemon -> bool
* start()
* run()
* join(timeout=None)
* is_alive()
* exitcode()

### channels
???

### shared-nothing "thread" concurrency model
???
* built on top of Interpreter?

### C-API
* interpreter (Py_InterpreterState, Py_ThreadState)
* process-global list of (main) interpreters

...
* int PyInterpreter_Current_ID()
* int[] PyInterpreter_Get(char* name)

...
* mode

...
* associate with interpreter?
* PyObject.ob_interp  (*PyInterpreterState)

## API resources

### prior art for interpreter management
(https://docs.python.org/3.5/c-api/init.html)
* "Py_Initialize()
    * Ex()"
* Py_IsInitialized()
* Py_Finalize()
* PyInterpreterState     (see below)
* PyInterpreterState_New()
* PyInterpreterState_Clear()
* PyInterpreterState_Delete()
* Py_NewInterpreter()
* Py_EndInterpreter()
* PyInterpreterState_Head()
* PyInterpreterState_Next()
* PyInterpreterState_ThreadHead()

### prior art for thread management
(https://docs.python.org/3.5/c-api/init.html)
* PyThreadState     (see below)
* PyEval_InitThreads()
* PyEval_ThreadsInitialized()
* PyEval_SaveThread()
* PyEval_RestoreThread()
* PyThreadState_Get()
* PyThreadState_Swap()
* PyEval_ReInitThreads()
* PyGILState_Ensure()
* PyGILState_Release()
* PyGILState_GetThisThreadState()
* PyGILState_Check()
* PyThreadState_New()
* PyThreadState_Clear()
* PyThreadState_Delete()
* PyThreadState_GetDict()
* PyThreadState_SetAsyncExc()
* PyEval_AcquireThread()
* PyEval_ReleaseThread()
* PyEval_AcquireLock()
* PyEval_ReleaseLock()
* PyThreadState_Next()

### prior art for "run"
(https://docs.python.org/3/library/runpy.html)
* runpy.run_module(mod_name, init_globals=None, run_name=None, alter_sys=False)
* runpy.run_path(path_name, init_globals=None, run_name=None)
* runpy._run_module_as_main(mod_name, alter_argv=True)
* runpy._run_module_code(code, init_globals=None, mod_name=None, mod_spec=None, pkg_name=None, script_name=None)
* runpy._run_code(code, run_globals, init_globals=None, mod_name=None, mod_spec=None, pkg_name=None, script_name=None)

(https://docs.python.org/3.5/c-api/veryhigh.html)
* "PyRun_AnyFile()
    * Flags()
    * Ex()
    * ExFlags()"
* "PyRun_SimpleString()
    * Flags()"
* "PyRun_SimpleFile()
    * Ex()
    * ExFlags()"
* "PyRun_InteractiveOne()
    * Flags()"
* "PyRun_InteractiveLoop()
    * Flags()"
* "PyRun_String()
    * Flags()"
* "PyRun_File()
    * Flags()
    * Ex()
    * ExFlags()"

## C-API

### memory management
(https://docs.python.org/3.5/c-api/memory.html)

### reference counting
(https://docs.python.org/3.5/c-api/refcounting.html)
(https://docs.python.org/3.5/c-api/gcsupport.html)
(https://docs.python.org/3.5/c-api/intro.html#objects-types-and-reference-counts)

### import system
(https://docs.python.org/3.5/c-api/import.html)
(https://docs.python.org/3.5/c-api/module.html)
* PyModule_GetState()
* PyModule_GetDef()
* PyModuleDef
* PyModule_Create()
* PyModule_Create2()
* PyModuleDef_Init()
* PyModuleDef_Slot
* PyModule_FromDefAndSpec()
* PyModule_FromDefAndSpec2()
* PyModule_ExecDef()

### other
* Py_AddPendingCall()
    * https://docs.python.org/3.5/c-api/intro.html#embedding-python
    * https://docs.python.org/3.5/extending/index.html

### key types
* everything in https://hg.python.org/cpython/file/default/Include/pystate.h
* enum `PyGILState_STATE`

## interp state


## globals


## PEP 432
