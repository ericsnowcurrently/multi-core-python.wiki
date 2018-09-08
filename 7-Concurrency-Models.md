The various concurrency models in Python have strengths and weaknesses/deficiencies.  There's also a meaningful gap that subinterpreters can fill.

[Threads]()  
[Multiprocessing]()  
[IPC / Sockets]()  
[Subinterpreters]()

## Threads

...

Strengths:
* ...

Weaknesses:
* greatly impacted by the GIL
* easy to cause problems that are hard to debug (e.g. race conditions)

Use Cases:
*

Other observations:
* coming from other languages, folks reach for threads
* in data science (e.g. Dask), threshold where MPI (distributed) makes more sense than threads in ~3?

## Multiprocessing

* fork
* COW ("Copy-on-Write")
* pickle
...

Strengths:
* ...

Weaknesses:
* leads to higher devops costs
* large data + MP -> expensive serialization
* fork start -> much undefined behavior (e.g. combine fork/threads)
* fork + threads/FDs/etc. don't mix well
* Copy-On-Write benefits are mostly eliminated due to refcounting
* ...

Use Cases:
*

Other observations:
* to folks coming from other languages, multiprocessing seems like overkill/bad
* in data science, multiprocessing doesn't really factor in (they either use threads or MPI)

## IPC / Sockets

...

Strengths:
* ...

Weaknesses:
* ...

Use Cases:
*

Other observations:
* ...

## Subinterpreters

* CSP

Strengths:
* ...

Weaknesses:
* ...

Use Cases:
*

Other observations:
* ...



* \<Use cases vs multiprocessing>
