Welcome to ***IRAD*** wiki!
======

Info about our application development support tools and utilities
------

***

**_IRAD_** is a utility toolkit that provides highly reusable software application development facilities. Applications using _IRAD_ have software constructs for creating a software suite that can be readily integrated into standard software development environments. _IRAD_ itself provides a suite of utilities that are useful for developing serial and parallel applications in the Unix environment.

Some of the utilities provided by the toolkit are:

* **Profiling:** Instrumentation based profiling at the function level supporting parallel applications and using PAPI (when available).
+ **MPI wrapper:** Object oriented, templated convenience classes for MPI parallel applications. Includes mechanisms for communicating complex, user-defined types with Pack/UnPack.
+ **Command line handling:** Convenience class for command line interfacing. Automatically generates usage and help messages.
+ **Unix system tools:** Utilities that interact with the Unix system, including TCP Client/Server wrapper classes, filesystem inspection and navigation, runtime loading of dynamic objects, and a stream object for Unix file descriptors.
+ **Application templates:** Uses much of the above functionality to provide a shell of a serial or MPI parallel application which can be populated for rapid application development of integratible applications with built-in user interfaces, testing, and profiling.

Featuring also:
* Base _CMake_ files
+ Base _CTest_ files
+ Example/model documentation
+ Built-in support for unit testing
+ No TPL dependencies

***

Navigation links
---

[Licensing](Licensing)
[Members](Members)
[Related](https://sourceforge.net/p/openmultiphys/wiki/Consortium%20for%20Open%20Multiphysics/)
[Funding](Funding)