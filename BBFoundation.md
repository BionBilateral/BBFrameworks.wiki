BBFoundation provides a number of convenience categories and functions on various Foundation classes.

- [BBFoundationDebugging.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBFoundation/BBFoundationDebugging.h), provides a replacement for NSLog that removes itself from release builds along with convenience logging macros for objects and primitives
- [BBFoundationFunctions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBFoundation/BBFoundationFunctions.h), provides a function to ensure a block is called on the main thread, dispatching synchronously if not already on the main thread
