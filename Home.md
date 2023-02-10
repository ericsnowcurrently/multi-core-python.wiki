## Past Discussion

* (2012) Nick Coghlan blog: [Volunteer developed free-threaded cross platform virtual machines?](http://www.curiousefficiency.org/posts/2012/07/volunteer-supported-free-threaded-cross.html)
* (2015) Eric Snow on python-ideas: [solving multi-core Python](https://mail.python.org/pipermail/python-ideas/2015-June/034177.html)
* (2016) Eric Snow blog: [Solving Multi-Core Python](http://ericsnowcurrently.blogspot.com/2016/09/solving-mutli-core-python.html)
* (2017) Eric Snow on python-ideas: [Exposing CPython's subinterpreter C-API in the stdlib.](https://mail.python.org/pipermail/python-ideas/2017-May/045771.html)
* (2018) Eric Snow at language summit: [Subinterpreter support for Python](https://lwn.net/Articles/754162/)

## Potentially Interested Parties

* parallel programming folks (incl. scientific, numerical)
  + Dask
  + multiprocessing
* other Python implementors (incl. micropython, numba)
* Trent Nelson (PyParallel)
* folks that benefit from isolated threads (& opt-in sharing) in-process
  + web (e.g. mod_wsgi)
  + async web (e.g. HTTP/2, Django Channels)
* Sarah Mount (python-csp)
* folks interested in alternate concurrency model to threading, async

## Notable Resources

* ...
* https://pythondev.readthedocs.io/subinterpreters.html
* https://vstinner.github.io/isolate-subinterpreters.html
* ...