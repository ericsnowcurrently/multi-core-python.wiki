
#### process-global resources

* (open) file descriptors
* environment variables
* signals
* ...

#### should be per-interpreter?

* memory allocators / arenas (also have a global one?)
* C-level object caches
* freelists
* static types

----

How are process global resources handled in other runtimes that support multiple runtimes in a single process?