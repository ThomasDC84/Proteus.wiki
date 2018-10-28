# Plug-in Manager
This class is based on the observer pattern, see more about this on the [observer pattern page on Wikipedia](https://en.wikipedia.org/wiki/Observer_pattern). It is used to run plug-ins inside Proteus.

## How does it works
The core will create an object from this class and it will load the plug-ins from a table stored on the default database. During the core code execution hooks will be called, there are four of them and they can be called only by the core. the next section will explain them in particular.