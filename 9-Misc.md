

## Old "interpreters" API Notes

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